- [10. Repositorio y servicios con `Result`](#10-repositorio-y-servicios-con-result)
  - [10.1. El patrón repositorio](#101-el-patrón-repositorio)
  - [10.2. El problema del `null`](#102-el-problema-del-null)
  - [10.3. Validadores que devuelven `Result`](#103-validadores-que-devuelven-result)
  - [10.4. El servicio: repositorio + validadores → `Result`](#104-el-servicio-repositorio--validadores--result)
  - [10.5. El controlador exhaustivo](#105-el-controlador-exhaustivo)
  - [10.6. Matiz del profesor: ¿y si el repositorio devolviera `Result`?](#106-matiz-del-profesor-y-si-el-repositorio-devolviera-result)
  - [¿Qué viene después?](#qué-viene-después)
  - [Buenas prácticas](#buenas-prácticas)



# 10. Repositorio y servicios con `Result`

> 💡 **Punto de partida:** En DAWBank, ¿qué le devuelves a quien pide una cuenta que no existe: `null`, una excepción… o un resultado que diga exactamente qué pasó?

En este punto aprenderás a montar el caso práctico completo de la parte de arquitectura: **DAWBank capa a capa** — repositorio, validadores, servicio y controlador — usando la unión `Resultado` que anunciamos en el punto 9. Cada capa hablará con la anterior devolviendo datos y errores **como datos**, sin excepciones para lo que es un fallo esperado.

**Objetivos de aprendizaje:**

- Aplicar el patrón repositorio con una interfaz y dos implementaciones (SQL y memoria)
- Explicar por qué el `null` es un dato perdido y convertirlo en un `Error` explícito
- Diseñar validadores que devuelven `Resultado` con códigos de error del dominio
- Construir un servicio que combine repositorio y validadores y devuelva `Resultado`
- Escribir un controlador con `switch` exhaustivo sobre `Resultado`, sin `default`
- Debatir si el repositorio debería devolver también `Result` y qué falta para conseguirlo

## 10.1. El patrón repositorio

El caso de estudio arranca con un problema concreto: queremos guardar cuentas, a veces en una base de datos SQL, pero para **testear** queremos guardarlas en memoria (una lista falsa). Si escribimos el código directamente contra SQL, no podremos testearlo sin montar una base de datos entera.

La solución es el **patrón repositorio**: un contrato (interfaz), dos implementaciones (SQL y memoria) y un consumidor que pide la interfaz, nunca la clase concreta. Así queda en las clases:

```mermaid
classDiagram
    class ICuentasRepository {
        <<interface>>
        +ObtenerPorIban(iban) Cuenta
        +Guardar(cuenta) void
    }

    class CuentasRepositorySql {
        +ObtenerPorIban(iban) Cuenta
        +Guardar(cuenta) void
    }

    class CuentasRepositoryMemoria {
        -List~Cuenta~ cuentas
        +ObtenerPorIban(iban) Cuenta
        +Guardar(cuenta) void
    }

    class CuentasController {
        -ICuentasRepository repo
        +CuentasController(repo)
        +Consultar(iban) Cuenta
    }

    ICuentasRepository <|.. CuentasRepositorySql
    ICuentasRepository <|.. CuentasRepositoryMemoria
    CuentasController --> ICuentasRepository
```

Antes de escribir el contrato, fijemos el modelo de dominio de DAWBank: una cuenta se identifica por su IBAN, tiene titular, saldo y un tipo de cuenta. Es un `record` porque es un dato inmutable (si el saldo cambia, guardamos otra instancia, como verás en el 10.4).

```csharp
namespace DAWBank.Models;

public enum TipoCuenta { Corriente, Ahorro, Deposito }

public record class Cuenta(string Iban, string Titular, decimal Saldo, TipoCuenta Tipo);
```

Con el modelo listo, llega el contrato. Fíjate en que `ObtenerPorIban` devuelve `Cuenta?`: el tipo ya avisa de que puede «no haber cuenta».

```csharp
namespace DAWBank.Repositories;

/// <summary>
/// Contrato de acceso a datos de DAWBank: el resto del programa solo conoce ESTE tipo.
/// </summary>
public interface ICuentasRepository
{
    /// <summary>
    /// Devuelve la cuenta con ese IBAN o <c>null</c> si no existe
    /// (patrón típico de <c>FirstOrDefault</c>).
    /// </summary>
    Cuenta? ObtenerPorIban(string iban);

    /// <summary>Alta o actualización de una cuenta (upsert por IBAN).</summary>
    void Guardar(Cuenta cuenta);
}
```

Ahora las dos implementaciones: la de verdad (SQL, simulada aquí) y la de mentira (memoria), que es la que usaremos en los tests. Las dos cumplen el mismo contrato, así que son intercambiables.

```csharp
namespace DAWBank.Repositories;

// 1. Implementación "de verdad" (SQL), simulada para no atarnos a una base de datos
public class CuentasRepositorySql : ICuentasRepository
{
    public Cuenta? ObtenerPorIban(string iban)
    {
        Console.WriteLine($"[SQL] Buscando la cuenta {iban} en la base de datos...");
        // En un proyecto real: SELECT ... FROM cuentas WHERE iban = @iban
        return null; // Simulado: en esta demo la tabla está vacía
    }

    public void Guardar(Cuenta cuenta)
    {
        Console.WriteLine($"[SQL] Guardando la cuenta {cuenta.Iban} en la base de datos...");
        // En un proyecto real: INSERT o UPDATE
    }
}

// 2. Implementación en memoria (la que usan los tests)
public class CuentasRepositoryMemoria : ICuentasRepository
{
    private readonly List<Cuenta> _cuentas = [];

    // FirstOrDefault devuelve null cuando no hay coincidencia: de aquí sale el Cuenta?
    public Cuenta? ObtenerPorIban(string iban) =>
        _cuentas.FirstOrDefault(c => c.Iban == iban);

    public void Guardar(Cuenta cuenta)
    {
        int indice = _cuentas.FindIndex(c => c.Iban == cuenta.Iban);
        if (indice >= 0)
        {
            _cuentas[indice] = cuenta;   // actualización
        }
        else
        {
            _cuentas.Add(cuenta);        // alta
        }
    }
}
```

Y por último el consumidor. Con **primary constructor** (C# 14) el parámetro del constructor se usa directamente como campo: ni `private readonly` ni asignaciones a mano. Recuerda que el consumidor pide **la interfaz**, eso es el DIP (Inversión de Dependencias) y la inyección de dependencias del punto 8.

```csharp
namespace DAWBank.Controllers;

// El consumidor pide la INTERFAZ, nunca la clase concreta.
public class CuentasController(ICuentasRepository repo)
{
    public Cuenta? Consultar(string iban) => repo.ObtenerPorIban(iban);
}
```

La pieza final es el ensamblaje: en un solo sitio decidimos qué implementación usa toda la aplicación. Producción y tests usan **la misma línea de código**, solo cambia el objeto que se inyecta.

```csharp
// Entorno de producción:
ICuentasRepository repoProduccion = new CuentasRepositorySql();
var controllerProd = new CuentasController(repoProduccion);

// Entorno de tests:
ICuentasRepository repoTest = new CuentasRepositoryMemoria();
var controllerTest = new CuentasController(repoTest);
```

📌 **Ejemplo real:** Cualquier API bancaria real (Santander, BBVA, Revolut) guarda sus cuentas en SQL, pero sus tests no tocan esa base de datos: prueban la lógica con una implementación en memoria o con un SQLite efímero. La interfaz es lo que permite ese doble uso sin reescribir una línea de negocio.

> 📝 **Nota:** Las carpetas siguen la estructura estándar de los proyectos: el contrato y las implementaciones en `Repositories/`, la lógica de negocio en `Services/` (llega en el 10.4) y las validaciones en `Validators/`. Los modelos (`Cuenta`, `TipoCuenta`) viven en `Models/`.

**Conclusión:** Este es el motivo real por el que estudiamos interfaces. No es para dibujar figuras geométricas, es para poder cambiar la base de datos de tu aplicación sin tener que reescribir todo el código de tu controlador. Eso es **desacoplamiento**.

## 10.2. El problema del `null`

El repositorio devuelve `Cuenta?` y `FirstOrDefault` devuelve `null` cuando no hay coincidencia. Es el patrón real de C#, y está bien… hasta que te das cuenta de lo que significa ese `null`.

El problema es que `null` **no dice por qué**. Puede ser «la cuenta no existe», pero también «la consulta falló», «el IBAN venía mal formado» o «hay un bug en la implementación SQL». El `null` es un sobre en blanco: alguien deja de entregar información y quien lo recibe tiene que adivinar.

Y hay dos formas de pagarlo:

```csharp
// ❌ MALO: olvidar la comprobación
Cuenta cuenta = repo.ObtenerPorIban(iban);   // CS8600: conversión posiblemente nula
Console.WriteLine(cuenta.Titular);           // 💥 NullReferenceException en producción

// ❌ PEOR AÚN: comprobar y callar — el programa sigue, pero nadie sabe por qué
Cuenta? cuenta = repo.ObtenerPorIban(iban);
if (cuenta is not null)
{
    // ... aquí pasa algo; si es null, silencio total y sin explicación
}

// ✅ BUENO: convertir el null en un Error con código, en la capa que lo detecta
if (repo.ObtenerPorIban(iban) is null)
    return new Error("CUENTA_NO_ENCONTRADA", $"No existe ninguna cuenta con el IBAN {iban}.");
```

Con la gestión estricta de nulos habilitada (la llevan todos los proyectos del curso), el primer fragmento ni siquiera compila limpio: el compilador ya te avisa. El peligro real es el segundo, porque `if` correcto, flujo correcto… y una decisión de negocio oculta en un silencio.

> ⚠️ **Advertencia:** Un `null` olvidado no es un error de compilación, es una **bomba de relojería**: revienta en producción, en el peor momento y con el usuario delante. Y si lo «arreglas» con el operador `!` para callar al compilador, empeoras el problema: estás mintiéndole al tipo.

> 💡 **Analogía:** Preguntar por una cuenta en el repositorio es como preguntar en el registro civil por una persona. `null` es un «no consta»: ¿no consta porque no existe, porque llegó ayer o porque buscaron mal? Un `Error` con código es un certificado negativo con el motivo estampado: dice exactamente qué ha pasado.

En el siguiente apartado damos el salto: en vez de que cada capa adivine con `null`, **cada capa declara sus resultados**.

## 10.3. Validadores que devuelven `Result`

Si el `null` no explica nada, la solución es que quien conoce el problema lo diga con palabras. Quien conoce los posibles fallos al abrir una cuenta es el **validador**, así que es él quien los declara.

Para eso usamos la variante simple de `Result` que anunciamos en el punto 9: o todo va bien (`Exito`) o hay un error (`Error`), y ambos son **datos** que viajan por el programa.

```csharp
namespace DAWBank.Models;

public record class Exito(string Mensaje);
public record class Error(string Codigo, string Mensaje);

// Unión simple: un Resultado es un Exito O un Error, nunca otro cosa
public union Resultado(Exito, Error);
```

Fíjate en la estructura de `Error`: lleva un `Codigo` (para que el programa y los tests distingan el fallo sin leer textos) y un `Mensaje` (para el usuario). Con el tipo en la mano, el contrato del validador se declara solo:

```csharp
namespace DAWBank.Validators;

/// <summary>Valida los datos de apertura de una cuenta antes de tocar el repositorio.</summary>
public interface IValidadorApertura
{
    /// <summary>Devuelve un Exito si los datos son válidos o un Error con su código.</summary>
    Resultado Validar(string iban, string titular, decimal saldoInicial);
}
```

Y su implementación. Cada regla rota del dominio se traduce en un código de error propio: el validador es el catálogo de errores posibles de la apertura.

```csharp
namespace DAWBank.Validators;

public class ValidadorAperturaCuenta : IValidadorApertura
{
    public Resultado Validar(string iban, string titular, decimal saldoInicial)
    {
        if (string.IsNullOrWhiteSpace(titular))
            return new Error("TITULAR_VACIO", "El titular no puede estar vacío.");

        if (saldoInicial < 0)
            return new Error("SALDO_NEGATIVO", "El saldo inicial no puede ser negativo.");

        // Validación simplificada con fines didácticos: en un proyecto real
        // comprobarías longitud, dígitos de control (mod 97) y banco emisor.
        if (string.IsNullOrWhiteSpace(iban) || !iban.StartsWith("ES"))
            return new Error("IBAN_INVALIDO", "El IBAN debe empezar por 'ES'.");

        return new Exito("Datos de la cuenta válidos.");
    }
}
```

Dos detalles de C# 15 en un solo archivo:

- Cada `return new Error(...)` funciona porque la unión tiene **conversión implícita** desde sus tipos de caso (punto 6): un `Error` «cabe» en un `Resultado`.
- El validador **no lanza excepciones** por lo esperado: devuelve el error como dato. Las excepciones se reservan para lo que no tiene sentido recuperar (fallo de la base de datos, configuración rota…).

> 💡 **Consejo:** Para el examen, memoriza el flujo del servicio en cuatro palabras: **validar → consultar → operar → devolver**. Si un paso falla, devuelves el `Error` ahí mismo (un *early return*) y el resto del flujo ni se entera.

> 📝 **Nota:** Este validador no necesita inyección de dependencias, así que no lleva primary constructor: solo tiene sentido usarlo (y es obligatorio en este curso) cuando la clase recibe dependencias por el constructor, como el servicio del siguiente apartado.

## 10.4. El servicio: repositorio + validadores → `Result`

Llegamos a la capa que une todo. El servicio recibe el repositorio y el validador por **primary constructor** y es responsable de traducir lo que pasa en las entrañas del sistema a un `Resultado` que cualquiera pueda entender.

El flujo es siempre el mismo; cada paso puede cortarlo con un `Error`:

```mermaid
graph TD
    A[Petición: Abrir o Transferir] --> B[Validar datos]
    B -->|Error| F[Devolver Error]
    B -->|Exito| C[Consultar el repositorio]
    C -->|null| E[Error con código]
    C -->|Cuenta| D[Operar y guardar]
    D --> G[Devolver Exito]
    style A fill:#2196F3,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#4CAF50,color:#fff
```

La implementación de `AbrirCuenta` sigue ese diagrama paso a paso. Léela con calma: es el corazón del punto.

```csharp
namespace DAWBank.Services;

/// <summary>
/// Lógica de negocio de DAWBank: combina repositorio y validadores y SIEMPRE
/// devuelve un <see cref="Resultado"/>; nunca null ni excepciones por fallos esperados.
/// </summary>
public class CuentasService(ICuentasRepository repo, IValidadorApertura validador)
{
    /// <summary>Abre una cuenta nueva si los datos son válidos y el IBAN está libre.</summary>
    public Resultado AbrirCuenta(string iban, string titular, decimal saldoInicial, TipoCuenta tipo)
    {
        // 1. Validar: si falla, propagamos el Error tal cual lo devuelve el validador
        Resultado validacion = validador.Validar(iban, titular, saldoInicial);
        if (validacion is Error error) return error;   // Error se convierte en Resultado

        // 2. ¿Existe ya? AQUÍ el null del repositorio se convierte en un Error EXPLÍCITO
        if (repo.ObtenerPorIban(iban) is not null)
            return new Error("CUENTA_EXISTE", $"Ya existe una cuenta con el IBAN {iban}.");

        // 3. Operar
        repo.Guardar(new Cuenta(iban, titular, saldoInicial, tipo));

        // 4. Éxito
        return new Exito($"Cuenta {iban} abierta para {titular}.");
    }
}
```

Párate en la línea 2 del flujo: **el `null` del repositorio ya no se propaga**. Quien lo detecta (el servicio) lo traduce a un `Error` con código y mensaje, y a partir de ahí todo el programa habla el mismo idioma: `Exito` o `Error`. El `null` es un dato perdido; el `Resultado` lo hace explícito.

`Transferir` es más larga porque tiene más puntos de fallo, pero el patrón es idéntico: localizar, comprobar, operar, devolver.

```csharp
// El mismo CuentasService del apartado anterior: solo añadimos el otro método
public class CuentasService(ICuentasRepository repo, IValidadorApertura validador)
{
    /// <summary>Transfiere dinero entre dos cuentas existentes.</summary>
    public Resultado Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)
    {
        // 1. ¿Existe la cuenta de origen? El null, traducido a Error con código
        Cuenta? origen = repo.ObtenerPorIban(ibanOrigen);
        if (origen is null)
            return new Error("CUENTA_NO_ENCONTRADA", $"No existe ninguna cuenta con el IBAN {ibanOrigen}.");

        // 2. ¿La cantidad es válida?
        if (cantidad <= 0)
            return new Error("CANTIDAD_INVALIDA", "La cantidad a transferir debe ser positiva.");

        // 3. ¿Hay saldo suficiente? (la misma situación que en el punto 9,
        //    pero ahora es un error de una capa, no una excepción ni un caso de unión)
        if (origen.Saldo < cantidad)
            return new Error("SALDO_INSUFICIENTE",
                $"Saldo insuficiente: hay {origen.Saldo:C} y se intentan transferir {cantidad:C}.");

        // 4. ¿Existe la cuenta de destino?
        Cuenta? destino = repo.ObtenerPorIban(ibanDestino);
        if (destino is null)
            return new Error("CUENTA_NO_ENCONTRADA", $"No existe ninguna cuenta con el IBAN {ibanDestino}.");

        // 5. Operar: Cuenta es un record (inmutable), así que guardamos copias actualizadas con `with`
        repo.Guardar(origen with { Saldo = origen.Saldo - cantidad });
        repo.Guardar(destino with { Saldo = destino.Saldo + cantidad });

        return new Exito($"Transferidos {cantidad:C} de {ibanOrigen} a {ibanDestino}.");
    }
}
```

> 💡 **Truco:** `if (validacion is Error error) return error;` es pattern matching del punto 6 aplicado a la unión: te devuelve el error ya tipado en **una sola línea**, sin anidamientos ni `switch` completos solo para propagarlo. Sin ese patrón, tendrías que desenvolver el `Resultado` a mano.

> 📝 **Nota:** Observa el orden de los `if`: cada comprobación barata va antes que la operación cara, y cada fallo sale con un `return new Error(...)` (*early return*). El código de éxito queda al final, limpio y fácil de leer: es el principio de guard clauses en su estado más puro.

## 10.5. El controlador exhaustivo

El controlador es la capa que **habla con el usuario**: recibe un `Resultado` del servicio y lo traduce a salida. Y aquí es donde la exhaustividad del punto 6 cobra todo su sentido.

Mira cómo el `switch` cubre `Exito` y `Error` **sin `default`**: el compilador comprueba por ti que no se escapa ningún caso. El día que `Resultado` gana un caso nuevo, este código dejará de compilar hasta que lo trates.

```csharp
namespace DAWBank.Controllers;

/// <summary>Traduce el Resultado del servicio a salida de consola.</summary>
public class CuentasController(CuentasService servicio)
{
    public void Abrir(string iban, string titular, decimal saldo, TipoCuenta tipo) =>
        Mostrar(servicio.AbrirCuenta(iban, titular, saldo, tipo));

    public void Transferir(string origen, string destino, decimal cantidad) =>
        Mostrar(servicio.Transferir(origen, destino, cantidad));

    // El switch exhaustivo vive en un único sitio para todas las operaciones
    private static void Mostrar(Resultado resultado)
    {
        switch (resultado)
        {
            case Exito exito:
                Console.WriteLine($"✅ {exito.Mensaje}");
                break;
            case Error error:
                Console.WriteLine($"❌ [{error.Codigo}] {error.Mensaje}");
                break;
            // Sin default: el compilador exige los dos casos de la unión
        }
    }
}
```

> 📝 **Nota:** En el 10.1 este controlador pedía el repositorio; ahora pide el **servicio**. Es la evolución natural: el controlador ya no necesita saber cómo se guarda nada, solo llamar a la lógica de negocio y mostrar lo que devuelva. En una API web este mismo `switch` se traduciría a códigos HTTP: `Exito` → 200, `Error` → 400 con el código en el cuerpo.

También podrías escribirlo como *switch expression* (el estilo preferido de este curso cuando el `switch` devuelve un valor), con la misma garantía de exhaustividad:

```csharp
string mensaje = resultado switch
{
    Exito exito => $"✅ {exito.Mensaje}",
    Error error => $"❌ [{error.Codigo}] {error.Mensaje}",
    // Sin default: si falta un caso → error CS8509, como en el punto 6
};
```

Y así queda el `Program.cs` completo ensamblando toda la cadena DAWBank. Como usa emojis en consola, recuerda la regla del curso: `Console.OutputEncoding` justo después de los `using`, antes del primer código ejecutable.

```csharp
using DAWBank.Controllers;
using DAWBank.Models;
using DAWBank.Repositories;
using DAWBank.Services;
using DAWBank.Validators;

// ============================================================
// DAWBank — apertura de cuentas y transferencias con Result
// ============================================================

Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.WriteLine("=== DAWBank ===\n");

// En producción usaríamos new CuentasRepositorySql(); aquí, el repo en memoria
ICuentasRepository repo = new CuentasRepositoryMemoria();
var servicio = new CuentasService(repo, new ValidadorAperturaCuenta());
var controlador = new CuentasController(servicio);

controlador.Abrir("ES9121000418450200051332", "Ana", 100m, TipoCuenta.Corriente);
controlador.Abrir("ES9121000418450200051332", "Luis", 50m, TipoCuenta.Ahorro);  // ❌ CUENTA_EXISTE
controlador.Abrir("ES9121000418450200051333", "", 50m, TipoCuenta.Ahorro);      // ❌ TITULAR_VACIO
controlador.Transferir("ES9121000418450200051332", "ES9121000418450200051333", 30m);
controlador.Transferir("ES9121000418450200051332", "ES9121000418450200051333", 999m); // ❌ SALDO_INSUFICIENTE
controlador.Transferir("ES912100041845020005999", "ES9121000418450200051333", 10m);   // ❌ CUENTA_NO_ENCONTRADA
```

Nada de `try/catch`, nada de excepciones por lo esperado: el programa termina con éxito o con un error perfectamente identificable en cada operación.

## 10.6. Matiz del profesor: ¿y si el repositorio devolviera `Result`?

Hasta aquí el repositorio devuelve `Cuenta?` y el servicio traduce el `null` a `Error`. Pero un alumno brillante (ese podrías ser tú) se pregunta: **¿y si el repositorio devolviera `Resultado` directamente?**

Es una pregunta legítima, y la respuesta tiene dos partes:

1. **Hoy, sin genéricos, no se puede bien.** Un `Resultado` simple solo trae `Exito` o `Error`: no hay dónde meter la `Cuenta`. Tendrías que declarar una unión por entidad — `union ResultadoCuenta(Cuenta, Error)`, `union ResultadoTransferencia(...)`, etc. — lo cual es **verboso** y se multiplica con cada tabla del proyecto. O peor: devolver solo `Resultado` y **perder el dato** (la cuenta encontrada), que es justo lo que necesitas para operar.
2. **Con genéricos, sí: `Result<T>`.** En la unidad siguiente veremos cómo un tipo genérico como `Resultado<Cuenta>` permite que el repositorio devuelva **el dato y el error en el mismo sitio**: `Exito<Cuenta>` cuando existe, `Error` cuando no. Ese es el diseño al que tiende la industria.

📌 **Ejemplo real:** Rust consigue esto con `Option<T>` (hay valor o no hay valor) y `Result<T, E>` (éxito o error): quien busca algo devuelve `Some(valor)` o `None`, y el compilador te obliga a tratar los dos. En .NET, librerías como `CSharpFunctionalExtensions` o `FluentResults` replican ese `Result<T>` porque el problema es el mismo en cualquier lenguaje.

> 📝 **Nota:** ¿Y por qué no se usa `Result` en el repositorio *ahora mismo*, aunque sea verboso? Porque en C# el `null` de `FirstOrDefault` es **tolerable dentro de una capa**: el tipo `Cuenta?` ya lo declara y la gestión estricta de nulos vigila su uso. Lo inaceptable es que ese `null` **cruce fronteras** sin explicarse. Por eso la regla práctica es: el repositorio puede devolver `null`, pero el servicio jamás devuelve `null` ni excepciones por lo esperado: devuelve `Resultado`.

Y esto no es solo teoría para el examen: es lo que hace testable el código. Con el repositorio en memoria y los errores como datos, un test escribe y afirma sobre **códigos**, sin montar bases de datos y sin capturar excepciones:

```csharp
[TestFixture]
public class CuentasServiceTests
{
    [Test]
    public void Transferir_SinSaldo_RetornaErrorSaldoInsuficiente()
    {
        // Arrange: repositorio EN MEMORIA, ni una línea de SQL
        var repo = new CuentasRepositoryMemoria();
        repo.Guardar(new Cuenta("ES9121000418450200051332", "Ana", 10m, TipoCuenta.Corriente));
        repo.Guardar(new Cuenta("ES9121000418450200051333", "Luis", 0m, TipoCuenta.Ahorro));
        var servicio = new CuentasService(repo, new ValidadorAperturaCuenta());

        // Act
        var resultado = servicio.Transferir(
            "ES9121000418450200051332", "ES9121000418450200051333", 50m);

        // Assert: no miramos textos, miramos el CÓDIGO de error
        if (resultado is Error error)
        {
            error.Codigo.Should().Be("SALDO_INSUFICIENTE");
        }
        else
        {
            Assert.Fail("Se esperaba un Error, pero llegó un Exito.");
        }
    }
}
```

Fíjate en lo cómodo que es: montas el escenario en memoria, llamas al servicio y afirmas sobre `error.Codigo`. Si mañana cambias el mensaje para el usuario, **el test no se rompe**, porque afirma sobre el código, no sobre el texto. Ese es el motivo de testing que ya explicamos con el patrón repositorio, llevado hasta el final.

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Patrón repositorio** | Contrato (interfaz) + implementaciones (SQL, memoria) + consumidor que pide la interfaz |
| **`Cuenta?` del repositorio** | Devuelve `null` cuando no encuentra: es el patrón real de `FirstOrDefault` |
| **Problema del `null`** | No dice por qué falló; olvidarlo da excepción y comprobarlo en silencio oculta el fallo |
| **Validadores con `Resultado`** | Declaran los códigos de error del dominio (`TITULAR_VACIO`, `SALDO_NEGATIVO`…) |
| **Servicio** | Valida → consulta → opera → devuelve `Exito`/`Error`; aquí el `null` se vuelve `Error` |
| **`switch` exhaustivo** | El controlador cubre `Exito` y `Error` sin `default`; el compilador vigila (CS8509) |
| **Tests con repo en memoria** | Afirman sobre códigos de error, sin SQL ni captura de excepciones |
| **`Result<T>` (adelanto)** | La unión genérica que permitirá que el repositorio devuelva dato y error juntos |

## ¿Qué viene después?

En el punto 11 repasaremos otros aspectos de C#: cómo se pasan los parámetros por referencia con `ref`, `out` e `in`, y cómo configurar nuestro `.csproj` para que los proyectos salgan con la máxima calidad. Después, el resumen cerrará la unidad.

## Buenas prácticas

- [ ] Pedir siempre la interfaz (`ICuentasRepository`) en el constructor (DIP), nunca la clase concreta
- [ ] Convertir cada `null` del repositorio en un `Error` con código en la capa que lo detecta
- [ ] Declarar los códigos de error en el validador: es quien conoce las reglas del dominio
- [ ] Devolver `Resultado` desde servicios y validadores; reservar las excepciones para fallos irrecoverables
- [ ] Escribir el `switch` sin `default` para que el compilador vigile la exhaustividad
- [ ] Testear con el repositorio en memoria afirmando sobre códigos de error, no sobre textos de mensaje
- [ ] Recordar que, con `Result<T>` (unidad siguiente), el repositorio podrá devolver dato y error a la vez
