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

En este punto aprenderás a montar el caso práctico completo de la parte de arquitectura: **DAWBank capa a capa** — repositorio, validadores, servicio y controlador — usando la unión `Result` que anunciamos en el punto 9. Cada capa hablará con la anterior devolviendo datos y errores **como datos**, sin excepciones para lo que es un fallo esperado.

**Objetivos de aprendizaje:**

- Aplicar el patrón repositorio con una interfaz y dos implementaciones (SQL y memoria)
- Explicar por qué el `null` es un dato perdido y convertirlo en un error tipado (`CuentaError`)
- Diseñar validadores que devuelven `Result` con la jerarquía de errores del dominio (`Errors/`)
- Construir un servicio que combine repositorio y validadores y devuelva `Result`
- Escribir un controlador con `switch` exhaustivo sobre `Result`, sin `default`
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
        -ICuentasRepository repository
        +CuentasController(repository)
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
    /// (búsqueda secuencial por IBAN).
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

// 2. Implementación en memoria (la que no toca la base de datos)
public class CuentasRepositoryMemoria : ICuentasRepository
{
    // Arrays puros (UD03): sin colecciones dinámicas
    private Cuenta[] _cuentas = new Cuenta[10];
    private int _total;

    // Sin coincidencia devolvemos null: de aquí sale el Cuenta?
    public Cuenta? ObtenerPorIban(string iban)
    {
        for (var i = 0; i < _total; i++)
            if (_cuentas[i].Iban == iban)
                return _cuentas[i];

        return null;
    }

    public void Guardar(Cuenta cuenta)
    {
        for (var i = 0; i < _total; i++)
            if (_cuentas[i].Iban == cuenta.Iban)
            {
                _cuentas[i] = cuenta;   // actualización
                return;
            }

        if (_total == _cuentas.Length)
            Array.Resize(ref _cuentas, _cuentas.Length + 10);   // acordeón de la UD03

        _cuentas[_total++] = cuenta;    // alta
    }
}
```

Y por último el consumidor. Con **primary constructor** el parámetro del constructor se usa directamente como campo: ni `private readonly` ni asignaciones a mano. Recuerda que el consumidor pide **la interfaz**, eso es el DIP (Inversión de Dependencias) y la inyección de dependencias del punto 8.

```csharp
namespace DAWBank.Controllers;

// El consumidor pide la INTERFAZ, nunca la clase concreta.
public class CuentasController(ICuentasRepository repository)
{
    public Cuenta? Consultar(string iban) => repository.ObtenerPorIban(iban);
}
```

La pieza final es el ensamblaje: en un solo sitio decidimos qué implementación usa toda la aplicación. Producción y las pruebas en memoria usan **la misma línea de código**, solo cambia el objeto que se inyecta.

```csharp
// Entorno de producción:
ICuentasRepository repositoryProduccion = new CuentasRepositorySql();
var controllerProd = new CuentasController(repositoryProduccion);

// Entorno de pruebas en memoria:
ICuentasRepository repositoryTest = new CuentasRepositoryMemoria();
var controllerTest = new CuentasController(repositoryTest);
```

📌 **Ejemplo real:** Cualquier API bancaria real (Santander, BBVA, Revolut) guarda sus cuentas en SQL, pero sus pruebas no tocan esa base de datos: prueban la lógica con una implementación en memoria. La interfaz es lo que permite ese doble uso sin reescribir una línea de negocio.

> 💡 **Punto clave — el porqué de la interfaz, en una frase:** el servicio no sabe si le has inyectado memoria o SQL: solo sabe que cumple `ICuentasRepository`, y mientras lo cumpla, **su lógica es correcta**. Por eso el constructor pide la interfaz (DIP del punto 8) y por eso el código queda **testeable**: más adelante podrás inyectar en el constructor un **doble de prueba** —un repositorio falso que devuelve lo que tú quieras— y comprobar el servicio **sin montar una base de datos**, que es exactamente lo que hace la industria. No es burocracia: es lo que convierte una clase en algo que se puede verificar por separado. (Los tests en sí llegan más adelante; aquí solo nos importa el *porqué*.)

> 📝 **Nota:** Las carpetas siguen la estructura estándar de los proyectos: el contrato y las implementaciones en `Repositories/`, la lógica de negocio en `Services/` (llega en el 10.4) y las validaciones en `Validators/`. Los modelos (`Cuenta`, `TipoCuenta`) viven en `Models/`, los errores de negocio en `Errors/` y las uniones `Result` en `Result/`.

**Conclusión:** Este es el motivo real por el que estudiamos interfaces. No es para dibujar figuras geométricas, es para poder cambiar la base de datos de tu aplicación sin tener que reescribir todo el código de tu controlador. Eso es **desacoplamiento**.

## 10.2. El problema del `null`

El repositorio devuelve `Cuenta?` , y devuelve `null` cuando no hay coincidencia. Es el patrón real de C#, y está bien… hasta que te das cuenta de lo que significa ese `null`.

El problema es que `null` **no dice por qué**. Puede ser «la cuenta no existe», pero también «la consulta falló», «el IBAN venía mal formado» o «hay un bug en la implementación SQL». El `null` es un sobre en blanco: alguien deja de entregar información y quien lo recibe tiene que adivinar.

Y hay dos formas de pagarlo:

```csharp
// ❌ MALO: olvidar la comprobación
Cuenta cuenta = repository.ObtenerPorIban(iban);   // CS8600: conversión posiblemente nula
Console.WriteLine(cuenta.Titular);           // 💥 NullReferenceException en producción

// ❌ PEOR AÚN: comprobar y callar — el programa sigue, pero nadie sabe por qué
Cuenta? cuenta = repository.ObtenerPorIban(iban);
if (cuenta is not null)
{
    // ... aquí pasa algo; si es null, silencio total y sin explicación
}

// ✅ BUENO: convertir el null en un error con código, en la capa que lo detecta
if (repository.ObtenerPorIban(iban) is null)
    return new CuentaError.CuentaInexistente(iban);   // la jerarquía Errors/ del punto 9
```

Con la gestión estricta de nulos habilitada (la llevan todos los proyectos del curso), el primer fragmento ni siquiera compila limpio: el compilador ya te avisa. El peligro real es el segundo, porque `if` correcto, flujo correcto… y una decisión de negocio oculta en un silencio.

> ⚠️ **Advertencia:** Un `null` olvidado no es un error de compilación, es una **bomba de relojería**: revienta en producción, en el peor momento y con el usuario delante. Y si lo «arreglas» con el operador `!` para callar al compilador, empeoras el problema: estás mintiéndole al tipo.

> 💡 **Analogía:** Preguntar por una cuenta en el repositorio es como preguntar en el registro civil por una persona. `null` es un «no consta»: ¿no consta porque no existe, porque llegó ayer o porque buscaron mal? Un `CuentaError` con código es un certificado negativo con el motivo estampado: dice exactamente qué ha pasado.

En el siguiente apartado damos el salto: en vez de que cada capa adivine con `null`, **cada capa declara sus resultados**.

## 10.3. Validadores que devuelven `Result`

Si el `null` no explica nada, la solución es que quien conoce el problema lo diga con palabras. Quien conoce los posibles fallos al abrir una cuenta es el **validador**, así que es él quien los declara.

Para eso usamos lo que anunciamos en el punto 9: los errores de negocio se agrupan en **una jerarquía** dentro de `Errors/`, y el éxito son **tipos** (nunca strings). Primero la jerarquía completa de DAWBank — fíjate en que cada error concreto lleva sus datos, su código y su mensaje:

```csharp
namespace DAWBank.Errors;

/// <summary>Raíz de los errores de negocio de DAWBank.</summary>
public closed record CuentaError(string Codigo, string Mensaje)
{
    // --- Errores del validador (Fase 2) ---
    public sealed record TitularVacio
        : CuentaError("TITULAR_VACIO", "El titular no puede estar vacío.");

    public sealed record SaldoNegativo(decimal Saldo)
        : CuentaError("SALDO_NEGATIVO", "El saldo inicial no puede ser negativo.");

    public sealed record IbanInvalido(string Iban)
        : CuentaError("IBAN_INVALIDO", "El IBAN debe empezar por 'ES'.");

    // --- Errores del servicio (10.4) ---
    public sealed record CuentaExiste(string Iban)
        : CuentaError("CUENTA_EXISTE", $"Ya existe una cuenta con el IBAN {Iban}.");

    public sealed record CuentaInexistente(string Iban)
        : CuentaError("CUENTA_NO_ENCONTRADA", $"No existe ninguna cuenta con el IBAN {Iban}.");

    public sealed record CantidadInvalida(decimal Cantidad)
        : CuentaError("CANTIDAD_INVALIDA", "La cantidad debe ser positiva.");

    public sealed record SinSaldo(decimal Disponible, decimal Solicitado)
        : CuentaError("SALDO_INSUFICIENTE",
            $"Saldo insuficiente: hay {Disponible} € y se intentan transferir {Solicitado} €.");

    public sealed record MismaCuenta(string Iban)
        : CuentaError("MISMA_CUENTA", "La cuenta origen y la destino no pueden ser la misma.");
}
```

Y las uniones, en su propia carpeta `Result/`. Necesitamos **dos**: una para las operaciones que no tienen dato que transportar (el validador) y otra para las que devuelven la cuenta (el servicio).

```csharp
namespace DAWBank.Result;

using DAWBank.Errors;
using DAWBank.Models;

/// <summary>Éxito sin datos que transportar: un marcador, jamás un string.</summary>
public record Exito;

/// <summary>Operación SIN dato: o va bien o falla uno de los errores de DAWBank.</summary>
public union Result(Exito, CuentaError);

/// <summary>Operación CON dato: devuelve la cuenta, o falla uno de los errores de DAWBank.</summary>
public union ResultCuenta(Cuenta, CuentaError);
```

> 📝 **Nota — las tres carpetas:** los **errores** viven en `Errors/` (`CuentaError.cs`, namespace `DAWBank.Errors`) y las **uniones** en `Result/` (`Result.cs`, namespace `DAWBank.Result`) — nunca en `Models/`. `CuentaError` no es un modelo de negocio ni `Result` tampoco: son piezas de comunicación entre capas, y el alumno debe verlas aparte. Fíjate en que **sin genéricos cada forma de éxito necesita su unión** (`Result` y `ResultCuenta`): en la UD06, `Result<T>` unificará las dos. Y si una operación no tiene nada que transportar, en lugar del marcador `Exito` puedes usar el **`bool` como caso de éxito** (punto 9.6): `true` es el éxito y el error siempre va por su canal.

Con el tipo en la mano, el contrato del validador se declara solo:

```csharp
namespace DAWBank.Validators;

using DAWBank.Result;

/// <summary>Valida los datos de apertura de una cuenta antes de tocar el repositorio.</summary>
public interface IValidadorApertura
{
    /// <summary>Devuelve un Exito si los datos son válidos o el CuentaError que corresponda.</summary>
    Result Validar(string iban, string titular, decimal saldoInicial);
}
```

Y su implementación. Cada regla rota del dominio se traduce en **un tipo de error** con su código: el validador es el catálogo de errores posibles de la apertura.

```csharp
namespace DAWBank.Validators;

using DAWBank.Errors;
using DAWBank.Result;

public class ValidadorAperturaCuenta : IValidadorApertura
{
    public Result Validar(string iban, string titular, decimal saldoInicial)
    {
        if (string.IsNullOrWhiteSpace(titular))
            return new CuentaError.TitularVacio();

        if (saldoInicial < 0)
            return new CuentaError.SaldoNegativo(saldoInicial);

        // Validación simplificada con fines didácticos: en un proyecto real
        // comprobarías longitud, dígitos de control (mod 97) y banco emisor.
        if (string.IsNullOrWhiteSpace(iban) || !iban.StartsWith("ES"))
            return new CuentaError.IbanInvalido(iban);

        return new Exito();
    }
}
```

Dos detalles de C# 15 en un solo archivo:

- Cada `return new CuentaError.Xxx()` funciona porque la unión tiene **conversión implícita** desde sus tipos de caso (punto 6): un `CuentaError` «cabe» en un `Result`.
- El validador **no lanza excepciones** por lo esperado: devuelve el error como dato. Las excepciones se reservan para lo que no tiene sentido recuperar (fallo de la base de datos, configuración rota…) y viven en `Exceptions/`.

> 💡 **Consejo:** Para el examen, memoriza el flujo del servicio en cuatro palabras: **validar → consultar → operar → devolver**. Si un paso falla, devuelves el `CuentaError` ahí mismo (un *early return*) y el resto del flujo ni se entera.

> 📝 **Nota:** Este validador no necesita inyección de dependencias, así que no lleva primary constructor: solo tiene sentido usarlo (y es obligatorio en este curso) cuando la clase recibe dependencias por el constructor, como el servicio del siguiente apartado.

## 10.4. El servicio: repositorio + validadores → `Result`

Llegamos a la capa que une todo. El servicio recibe el repositorio y el validador por **primary constructor** y es responsable de traducir lo que pasa en las entrañas del sistema a un `ResultCuenta` que cualquiera pueda entender.

El flujo es siempre el mismo; cada paso puede cortarlo con un `CuentaError`:

```mermaid
graph TD
    A[Petición: Abrir o Transferir] --> B[Validar datos]
    B -->|CuentaError| F[Devolver el CuentaError]
    B -->|Exito| C[Consultar el repositorio]
    C -->|null| E[CuentaError con código]
    C -->|Cuenta| D[Operar y guardar]
    D --> G[Devolver la Cuenta]
    style A fill:#2196F3,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#4CAF50,color:#fff
```

Antes del servicio, el contrato: el controlador —y cualquier otro llamante— debe hablar con **una interfaz**, nunca con la clase concreta. Es el DIP del punto 8 aplicado a la capa de negocio.

```csharp
namespace DAWBank.Services;

using DAWBank.Result;

/// <summary>
/// Contrato del servicio de cuentas: el resto del programa solo conoce ESTE tipo.
/// </summary>
public interface ICuentasService
{
    /// <summary>Abre una cuenta nueva si los datos son válidos y el IBAN está libre.</summary>
    ResultCuenta AbrirCuenta(string iban, string titular, decimal saldoInicial, TipoCuenta tipo);

    /// <summary>Ingresa dinero en una cuenta existente.</summary>
    ResultCuenta Ingresar(string iban, decimal cantidad);

    /// <summary>Retira dinero de una cuenta existente, si hay saldo suficiente.</summary>
    ResultCuenta Retirar(string iban, decimal cantidad);

    /// <summary>Transfiere dinero entre dos cuentas distintas y existentes.</summary>
    ResultCuenta Transferir(string ibanOrigen, string ibanDestino, decimal cantidad);
}
```

La implementación de `AbrirCuenta` sigue ese diagrama paso a paso. Léela con calma: es el corazón del punto.

```csharp
namespace DAWBank.Services;

using DAWBank.Errors;
using DAWBank.Models;
using DAWBank.Result;

/// <summary>
/// Lógica de negocio de DAWBank: combina repositorio y validadores y SIEMPRE
/// devuelve un <see cref="ResultCuenta"/>; nunca null ni excepciones por fallos esperados.
/// </summary>
public class CuentasService(ICuentasRepository repository, IValidadorApertura validador) : ICuentasService
{
    /// <summary>Abre una cuenta nueva si los datos son válidos y el IBAN está libre.</summary>
    public ResultCuenta AbrirCuenta(string iban, string titular, decimal saldoInicial, TipoCuenta tipo)
    {
        // 1. Validar: si falla, devolvemos el MISMO error tipado que salió del validador
        Result validacion = validador.Validar(iban, titular, saldoInicial);
        if (validacion is CuentaError error) return error;   // CuentaError cabe en ResultCuenta

        // 2. ¿Existe ya? AQUÍ el null del repositorio se convierte en un error EXPLÍCITO
        if (repository.ObtenerPorIban(iban) is not null)
            return new CuentaError.CuentaExiste(iban);

        // 3. Operar
        var cuenta = new Cuenta(iban, titular, saldoInicial, tipo);
        repository.Guardar(cuenta);

        // 4. Éxito: devolvemos la CLASE con el dato, nunca un string
        return cuenta;   // conversión implícita: Cuenta cabe en ResultCuenta
    }
}
```

Párate en la línea 2 del flujo: **el `null` del repositorio ya no se propaga**. Quien lo detecta (el servicio) lo traduce en un `CuentaError` concreto, y a partir de ahí todo el programa habla el mismo idioma, **todo tipado**: `Cuenta` cuando va bien, `CuentaError` cuando falla. El `null` es un dato perdido; el `ResultCuenta` lo hace explícito.

> 📝 **Nota — el error es parte del dominio:** fíjate en lo que ganamos respecto a la jerarquía de excepciones del punto 2.4: `CuentaError.SinSaldo` **no interrumpe nada**, viaja por el mismo camino que el éxito, se puede guardar en una variable, comprobar con `is`, meter en una unión y devolver por una firma. La excepción que construimos antes era una práctica para aprender jerarquías; aquí el error es un **estado más de la operación** —parte del dominio de la operación o del caso de uso— y las excepciones se quedan **solo** para lo excepcional de verdad (infraestructura caída, bugs).

`Transferir` es más larga porque tiene más puntos de fallo, pero el patrón es idéntico: localizar, comprobar, operar, devolver.

```csharp
// El mismo CuentasService del apartado anterior: solo añadimos el otro método
public class CuentasService(ICuentasRepository repository, IValidadorApertura validador) : ICuentasService
{
    /// <summary>Transfiere dinero entre dos cuentas existentes y devuelve la cuenta origen actualizada.</summary>
    public ResultCuenta Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)
    {
        // 1. ¿Existe la cuenta de origen? El null, traducido a un error tipado
        Cuenta? origen = repository.ObtenerPorIban(ibanOrigen);
        if (origen is null)
            return new CuentaError.CuentaInexistente(ibanOrigen);

        // 2. ¿La cantidad es válida?
        if (cantidad <= 0)
            return new CuentaError.CantidadInvalida(cantidad);

        // 3. ¿Hay saldo suficiente? (la misma situación que en el punto 9,
        //    pero ahora es un error de una capa, tipado y devuelto, no una excepción)
        if (origen.Saldo < cantidad)
            return new CuentaError.SinSaldo(origen.Saldo, cantidad);

        // 4. ¿Existe la cuenta de destino?
        Cuenta? destino = repository.ObtenerPorIban(ibanDestino);
        if (destino is null)
            return new CuentaError.CuentaInexistente(ibanDestino);

        // 5. Operar: Cuenta es un record (inmutable), así que guardamos copias actualizadas con `with`
        var origenActualizada = origen with { Saldo = origen.Saldo - cantidad };
        repository.Guardar(origenActualizada);
        repository.Guardar(destino with { Saldo = destino.Saldo + cantidad });

        // 6. Éxito: la cuenta origen con su nuevo saldo
        return origenActualizada;
    }
}
```

> 💡 **Truco:** `if (validacion is CuentaError error) return error;` es pattern matching del punto 6 aplicado a la unión: te devuelve el error ya tipado en **una sola línea**, sin anidamientos ni `switch` completos solo para propagarlo. Sin ese patrón, tendrías que desenvolver el `Result` a mano.

> 📝 **Nota:** Observa el orden de los `if`: cada comprobación barata va antes que la operación cara, y cada fallo sale con un `return` con el error que corresponda (*early return*). El código de éxito queda al final, limpio y fácil de leer: es el principio de guard clauses en su estado más puro.

## 10.5. El controlador exhaustivo

El controlador es la capa que **habla con el usuario**: recibe un `ResultCuenta` del servicio y lo traduce a salida. Y aquí es donde la exhaustividad del punto 6 cobra todo su sentido.

Mira cómo el `switch` cubre `Cuenta` y `CuentaError` **sin `default`**: el compilador comprueba por ti que no se escapa ningún caso. El día que `ResultCuenta` gana un caso nuevo, este código dejará de compilar hasta que lo trates.

```csharp
namespace DAWBank.Controllers;

using DAWBank.Errors;
using DAWBank.Models;
using DAWBank.Result;
using DAWBank.Services;

/// <summary>Traduce el ResultCuenta del servicio a salida de consola.</summary>
public class CuentasController(ICuentasService servicio)
{
    public void Abrir(string iban, string titular, decimal saldo, TipoCuenta tipo) =>
        Mostrar(servicio.AbrirCuenta(iban, titular, saldo, tipo));

    public void Transferir(string origen, string destino, decimal cantidad) =>
        Mostrar(servicio.Transferir(origen, destino, cantidad));

    // El switch exhaustivo vive en un único sitio para todas las operaciones
    private static void Mostrar(ResultCuenta resultado)
    {
        switch (resultado)
        {
            case Cuenta cuenta:
                Console.WriteLine($"✅ {cuenta.Titular} · {cuenta.Saldo} €");
                break;
            case CuentaError error:
                // UN solo brazo para TODA la jerarquía de errores
                Console.WriteLine($"❌ [{error.Codigo}] {error.Mensaje}");
                break;
            // Sin default: el compilador exige los dos casos de la unión
        }
    }
}
```

> 📝 **Nota:** En el 10.1 este controlador pedía el repositorio; ahora pide el **servicio**. Es la evolución natural: el controlador ya no necesita saber cómo se guarda nada, solo llamar a la lógica de negocio y mostrar lo que devuelva. En una API web este mismo `switch` se traduciría a códigos HTTP: `Cuenta` → 200, `CuentaError` → 400 con el código en el cuerpo.

Y si necesitas pintar **distinto según el error** —un mensaje, un reintento, una alerta—, abres la jerarquía con patrones sobre los tipos concretos; los `sealed` siguen garantizando que no se te escapa ninguno:

```csharp
string mensaje = resultado switch
{
    Cuenta cuenta                       => $"✅ {cuenta.Titular} · {cuenta.Saldo} €",
    CuentaError.SinSaldo s              => $"❌ Sin saldo: hay {s.Disponible} € y pediste {s.Solicitado} €",
    CuentaError.CuentaInexistente no    => $"❌ La cuenta {no.Iban} no existe",
    CuentaError error                   => $"❌ [{error.Codigo}] {error.Mensaje}",
    // Sin default: si falta un caso → error CS8509, como en el punto 6
};
```

El primer brazo por tipo de éxito, los siguientes por error concreto y **el último `CuentaError` recoge los que no necesitas distinguir**: si mañana añades un error a la jerarquía, este `switch` sigue compilando (el brazo raíz lo cubre); si añades un **caso** a la unión, el compilador se queja.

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

// En producción usaríamos new CuentasRepositorySql(); aquí, el repositorio en memoria
ICuentasRepository repository = new CuentasRepositoryMemoria();

// Y AQUÍ se crea la clase real… pero se inyecta como INTERFAZ: en un solo
// sitio decidimos qué implementación usa toda la aplicación (composition root)
ICuentasService servicio = new CuentasService(repository, new ValidadorAperturaCuenta());
var controlador = new CuentasController(servicio);

controlador.Abrir("ES9121000418450200051332", "Ana", 100m, TipoCuenta.Corriente);
controlador.Abrir("ES9121000418450200051332", "Luis", 50m, TipoCuenta.Ahorro);  // ❌ CUENTA_EXISTE
controlador.Abrir("ES9121000418450200051333", "", 50m, TipoCuenta.Ahorro);      // ❌ TITULAR_VACIO
controlador.Transferir("ES9121000418450200051332", "ES9121000418450200051333", 30m);
controlador.Transferir("ES9121000418450200051332", "ES9121000418450200051333", 999m); // ❌ SALDO_INSUFICIENTE
controlador.Transferir("ES912100041845020005999", "ES9121000418450200051333", 10m);   // ❌ CUENTA_NO_ENCONTRADA
```

Nada de `try/catch`, nada de excepciones por lo esperado: el programa termina con una `Cuenta` o con un `CuentaError` perfectamente identificable en cada operación — **todo tipado, de punta a punta**.

## 10.6. Matiz del profesor: ¿y si el repositorio devolviera `Result`?

Hasta aquí el repositorio devuelve `Cuenta?` y el servicio traduce el `null` a un `CuentaError`. Pero un alumno brillante (ese podrías ser tú) se pregunta: **¿y si el repositorio devolviera `ResultCuenta` directamente?**

Es una pregunta legítima, y la respuesta tiene dos partes:

1. **Hoy, sin genéricos, es verboso.** Fíjate en lo que ya nos ha costado: hemos necesitado **dos uniones** (`Result` y `ResultCuenta`) solo para una operación con dato y otra sin él. Si el repositorio devolviera `ResultCuenta`, el validador, el servicio y cada capa nueva necesitarían **su unión por forma de resultado**, y el listado se multiplica con cada tabla del proyecto — `union ResultCuenta(Cuenta, CuentaError)`, `union ResultTransferencia(...)`, etc. O peor: quedarse con `Result` y **perder el dato** (la cuenta encontrada), que es justo lo que necesitas para operar.
2. **Con genéricos, sí: `Result<T>`.** En la unidad siguiente veremos cómo un tipo genérico como `Result<T>` permite que cualquier capa devuelva **el dato y el error en el mismo sitio**: el éxito con la `Cuenta` dentro cuando existe, el error cuando no. Ese es el diseño al que tiende la industria.

📌 **Ejemplo real:** Rust consigue esto con `Option<T>` (hay valor o no hay valor) y `Result<T, E>` (éxito o error): quien busca algo devuelve `Some(valor)` o `None`, y el compilador te obliga a tratar los dos. En .NET, librerías como `CSharpFunctionalExtensions` o `FluentResults` replican ese `Result<T>` porque el problema es el mismo en cualquier lenguaje. Lo que hemos montado a mano aquí —jerarquía de errores + unión + `switch` exhaustivo— es exactamente lo que esas librerías hacen por dentro; montarlo sin ellas es la mejor manera de entenderlas cuando lleguen.

> 📝 **Nota:** ¿Y por qué no se usa `Result` en el repositorio *ahora mismo*, aunque sea verboso? Porque en C# el `null` del repositorio es **tolerable dentro de una capa**: el tipo `Cuenta?` ya lo declara y la gestión estricta de nulos vigila su uso. Lo inaceptable es que ese `null` **cruce fronteras** sin explicarse. Por eso la regla práctica es: el repositorio puede devolver `null`, pero el servicio jamás devuelve `null` ni excepciones por lo esperado: devuelve `ResultCuenta`.

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Patrón repositorio** | Contrato (interfaz) + implementaciones (SQL, memoria) + consumidor que pide la interfaz |
| **`Cuenta?` del repositorio** | Devuelve `null` cuando no encuentra: es el patrón de una búsqueda sin coincidencia |
| **Problema del `null`** | No dice por qué falló; olvidarlo da excepción y comprobarlo en silencio oculta el fallo |
| **Errores tipados en `Errors/`** | Jerarquía `closed CuentaError(Codigo, Mensaje)` con hojas `sealed` que llevan sus datos |
| **Uniones en `Result/`** | `Result(Exito, CuentaError)` sin dato y `ResultCuenta(Cuenta, CuentaError)` con dato |
| **Servicio** | Valida → consulta → opera → devuelve; aquí el `null` se vuelve un `CuentaError` concreto |
| **`switch` exhaustivo** | El controlador cubre `Cuenta` y `CuentaError` sin `default`; el compilador vigila (CS8509) |
| **`Result<T>` (adelanto)** | La unión genérica que permitirá que cualquier capa devuelva dato y error juntos |

## ¿Qué viene después?

En el punto 11 repasaremos otros aspectos de C#: cómo se pasan los parámetros por referencia con `ref`, `out` e `in`, y cómo configurar nuestro `.csproj` para que los proyectos salgan con la máxima calidad. Después, el resumen cerrará la unidad.

## Buenas prácticas

- [ ] Pedir siempre la interfaz en el constructor: `ICuentasRepository` e `IValidadorApertura` en el servicio, `ICuentasService` en el controlador — nunca la clase concreta (DIP)
- [ ] Crear las clases concretas en un **único sitio** (el `Program`) y ahí inyectarlas como interfaz: composition root
- [ ] Convertir cada `null` del repositorio en un error de la jerarquía `Errors/`, en la capa que lo detecta
- [ ] Declarar los errores de negocio como jerarquía `closed` + `sealed` en `Errors/`: es quien conoce las reglas del dominio
- [ ] Mantenerlo **todo tipado**: ni strings de éxito ni excepciones por lo esperado; el error es un valor más de la operación
- [ ] Devolver `Result` desde servicios y validadores; reservar las excepciones para fallos irrecoverables
- [ ] Escribir el `switch` sin `default` para que el compilador vigile la exhaustividad
- [ ] Recordar que, con `Result<T>` (unidad siguiente), el repositorio podrá devolver dato y error a la vez
