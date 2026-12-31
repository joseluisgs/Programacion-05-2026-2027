- [Práctica 5: DAWBank completo](#práctica-5-dawbank-completo)
  - [Fase 1 — El dominio y el repositorio](#fase-1-el-dominio-y-el-repositorio)
  - [Fase 2 — Validadores](#fase-2-validadores)
  - [Fase 3 — Versión con excepciones](#fase-3-versión-con-excepciones)
  - [Fase 4 — Versión con `Result`](#fase-4-versión-con-result)
  - [Fase 5 — Operaciones completas](#fase-5-operaciones-completas)
  - [Ampliación opcional](#ampliación-opcional)
  - [Criterios de evaluación](#criterios-de-evaluación)
  - [Buenas prácticas](#buenas-prácticas)



# Práctica 5: DAWBank completo

En la UD04 dejaste montado DAWBank con excepciones: un `Banco` que lanzaba errores cada vez que algo no cuadraba y una vista que los capturaba con `try/catch`. En esta práctica vas a **reconstruir ese mismo banco entero, capa a capa**, con la arquitectura de la UD05: modelo `record`, patrón repositorio, validadores, servicio y controlador, y con la unión `Result` del punto 9 y la jerarquía de errores de `Errors/` en lugar de excepciones para lo que es un fallo esperado.

Lo harás **por fases y en dos tiempos**: primero una versión con excepciones —el puente con la UD04— y después la misma lógica reescrita con `Result`, para que puedas compararlas con las tuyas. Al final tendrás un DAWBank completo, capa a capa.

> 💡 **Consejo:** No te saltes fases: cada una apoya en la anterior. Sin repositorio no hay servicio, sin `Result` no hay controlador exhaustivo y sin servicio no hay nada que comprobar. Y recuerda el límite de esta unidad: **aquí no hay genéricos** — `Result<T>` llega en la UD06.

📌 **Ejemplo real:** Cualquier API bancaria real (Santander, BBVA, Revolut) guarda sus cuentas en SQL, pero sus tests no tocan esa base de datos: prueban la lógica con un repositorio en memoria, exactamente como harás tú en la Fase 1. La interfaz es lo que permite ese doble uso sin reescribir una línea de negocio.

## Fase 1 — El dominio y el repositorio

**Objetivos:**

- Modelar el dominio de DAWBank con `record` (datos inmutables) y `enum` (tipos de cuenta).
- Definir el contrato `ICuentasRepository` y su primera implementación: en memoria.
- Ensamblar una consola mínima que use el repositorio **por interfaz**, nunca por clase concreta.

**Requisitos:**

- `Models/Cuenta.cs` con el enum `TipoCuenta` (`Corriente`, `Ahorro`, `Deposito`) y el registro `record class Cuenta(string Iban, string Titular, decimal Saldo, TipoCuenta Tipo)`.
- `Repositories/ICuentasRepository.cs` con dos métodos: `Cuenta? ObtenerPorIban(string iban)` — que devuelve `null` cuando no hay coincidencia — y `void Guardar(Cuenta cuenta)` (alta o actualización por IBAN).
- `Repositories/CuentasRepositoryMemoria.cs`: una lista interna con *upsert* por IBAN.
- Consola mínima en `Program.cs`: siembra dos cuentas, consulta una por IBAN y muestra el resultado; como mínimo, un menú con dos opciones (consultar y salir).
- Gestión estricta de nulos activada: el tipo `Cuenta?` del contrato es la señal de que «puede no haber cuenta».

Antes de escribir nada, fija el modelo. Es el mismo que usan los puntos 9 y 10 de la unidad, y aquí es donde debemos hacer una aclaración importante.

> 📝 **Nota:** Este modelo **no es** el de la práctica 14-DAWBank de la UD04. Allí `Cuenta` era una clase con `Id`, `Estado`, `FechaCreacion` y la clave era el id autonumérico; aquí usamos **el modelo de la UD05** —`TipoCuenta` y `record class Cuenta(Iban, Titular, Saldo, Tipo)`— porque es el que fijan los puntos 9 y 10: la cuenta se identifica por su **IBAN** y es **inmutable**: cuando el saldo cambia, no se muta la cuenta, se guarda **otra instancia** con `with`. Es una evolución, no un capricho. Tampoco hacen falta el singleton del `Banco` ni Serilog de la UD04: el repositorio sustituye al array del banco y la trazabilidad queda fuera del alcance de esta práctica.

El modelo completo, en `Models/Cuenta.cs`:

```csharp
namespace DAWBank.Models;

/// <summary>Tipo de cuenta bancaria.</summary>
public enum TipoCuenta { Corriente, Ahorro, Deposito }

/// <summary>
/// Cuenta bancaria identificada por su IBAN. Es un <c>record</c>: un dato
/// inmutable — si el saldo cambia, se guarda OTRA instancia con <c>with</c>.
/// </summary>
/// <param name="Iban">IBAN de la cuenta (clave única).</param>
/// <param name="Titular">Nombre del titular.</param>
/// <param name="Saldo">Saldo actual en euros.</param>
/// <param name="Tipo">Tipo de cuenta.</param>
public record class Cuenta(string Iban, string Titular, decimal Saldo, TipoCuenta Tipo);
```

Con el modelo listo llega el contrato del patrón repositorio. Fíjate en que `ObtenerPorIban` devuelve `Cuenta?`: el propio tipo ya avisa de que puede «no haber cuenta», y ese `null` será el que traduzcamos a un error con código en la Fase 4.

```csharp
using DAWBank.Models;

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

La primera implementación es la de mentira —en memoria—, que es la que usarás en las demos y para probar sin base de datos. Es intercambiable con cualquier otra porque cumple el mismo contrato.

```csharp
using DAWBank.Models;

namespace DAWBank.Repositories;

/// <summary>Implementación en memoria: la que no toca la base de datos.</summary>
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

Por último, la consola mínima que ensambla la cadena. Recuerda la regla del curso: `Console.OutputEncoding` va **tras los `using` y los comentarios, y antes del primer código ejecutable**, o los emojis de la salida se verán como caracteres raros.

```csharp
using DAWBank.Models;
using DAWBank.Repositories;

// ============================================================
// DAWBank — consola mínima de la Fase 1
// ============================================================

Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.WriteLine("=== DAWBank (Fase 1) ===\n");

// En producción usaríamos new CuentasRepositorySql(); aquí, el repositorio en memoria
ICuentasRepository repository = new CuentasRepositoryMemoria();

// Semilla: dos cuentas de prueba (el alta es un upsert por IBAN)
repository.Guardar(new Cuenta("ES9121000418450200051332", "Ana", 1200m, TipoCuenta.Corriente));
repository.Guardar(new Cuenta("ES9121000418450200051333", "Luis", 300m, TipoCuenta.Ahorro));

// Consulta: el tipo Cuenta? obliga a preguntar por el null
Cuenta? cuenta = repository.ObtenerPorIban("ES9121000418450200051332");
Console.WriteLine(cuenta is null
    ? "No existe ninguna cuenta con ese IBAN."
    : $"{cuenta.Titular} · {cuenta.Tipo} · {cuenta.Saldo} €");
```

Amplía después ese `Program.cs` con el menú mínimo que piden los requisitos (consultar y salir). Deja el camino ya marcado para las siguientes fases: esta es la estructura completa a la que vas llegando.

```
DAWBank/
├── Program.cs                        ← consola mínima (Fase 1) y ensamblaje final (Fase 5)
├── Models/
│   └── Cuenta.cs                     ← record class Cuenta + enum TipoCuenta
├── Errors/                           ← ¡SU PROPIA CARPETA! La jerarquía de errores
│   └── CuentaError.cs                ← abstract + sealed anidados (Fase 2)
├── Result/                           ← ¡SU PROPIA CARPETA! No es un modelo
│   └── Result.cs                     ← Exito, Result y ResultCuenta (Fases 2, 4 y 5)
├── Repositories/
│   ├── ICuentasRepository.cs         ← el contrato
│   └── CuentasRepositoryMemoria.cs   ← la implementación en memoria
├── Validators/
│   ├── IValidadorApertura.cs         ← Fase 2
│   └── ValidadorAperturaCuenta.cs    ← Fase 2
├── Exceptions/                       ← Fase 3
│   ├── CuentaInexistenteException.cs
│   └── SaldoInsuficienteException.cs
├── Services/
│   ├── ICuentasService.cs             ← el contrato del servicio (DIP)
│   └── CuentasService.cs             ← Fases 3, 4 y 5
├── Controllers/
│   └── CuentasController.cs          ← Fase 4
```

> 💡 **Truco:** Como el programa pide la **interfaz** (`ICuentasRepository`) y no la clase, podrás cambiar de memoria a SQL **sin tocar ni una línea** del servicio. Eso es el DIP (Principio de Inversión de Dependencias) del punto 8.

## Fase 2 — Validadores

**Objetivos:**

- Introducir la jerarquía de errores (`Errors/`) y las uniones `Result` / `ResultCuenta` (`Result/`), sin genéricos.
- Construir un validador que devuelva `Result` con los **tipos de error del dominio**.

**Requisitos:**

- `Errors/CuentaError.cs` (namespace `DAWBank.Errors`, **nunca** en `Models/`) con `public abstract record CuentaError(string Codigo, string Mensaje)` y, como `sealed` anidados, `TitularVacio`, `SaldoNegativo(decimal Saldo)` e `IbanInvalido(string Iban)`.
- `Result/Result.cs` (namespace `DAWBank.Result`, **nunca** en `Models/`) con `public record Exito;` (marcador vacío, **jamás un string**) y `public union Result(Exito, CuentaError);`.
- `Validators/IValidadorApertura.cs` con un único método: `Result Validar(string iban, string titular, decimal saldoInicial)`.
- `Validators/ValidadorAperturaCuenta.cs` que traduce cada regla rota en **un tipo de error** con su código: `TITULAR_VACIO`, `SALDO_NEGATIVO` e `IBAN_INVALIDO`.
- Ningún `throw` en el validador: los errores de negocio son **datos tipados**, no excepciones.

Si el `null` del repositorio no explica nada, la solución es que cada capa declare sus resultados. Para eso usamos lo que anunciamos en el punto 9: **los errores van en `Errors/` como jerarquía** (`abstract` + `sealed`, cada uno con sus datos, su código y su mensaje) y **el éxito son clases**. Ojo: **sin genéricos** — un `Result` sin dato no trae la `Cuenta`; eso llegará con `Result<T>` en la UD06.

```csharp
// Errors/CuentaError.cs → namespace DAWBank.Errors
/// <summary>Raíz de los errores de negocio de DAWBank.</summary>
public abstract record CuentaError(string Codigo, string Mensaje)
{
    public sealed record TitularVacio
        : CuentaError("TITULAR_VACIO", "El titular no puede estar vacío.");

    public sealed record SaldoNegativo(decimal Saldo)
        : CuentaError("SALDO_NEGATIVO", "El saldo inicial no puede ser negativo.");

    public sealed record IbanInvalido(string Iban)
        : CuentaError("IBAN_INVALIDO", "El IBAN debe empezar por 'ES'.");
}
```

```csharp
// Result/Result.cs → namespace DAWBank.Result
/// <summary>Éxito sin datos que transportar: un marcador, jamás un string.</summary>
public record Exito;

/// <summary>Operación SIN dato: o va bien o falla uno de los errores de DAWBank.</summary>
public union Result(Exito, CuentaError);
```

Fíjate en que cada error lleva **tres cosas**: sus datos (`Saldo`, `Iban`), su `Codigo` para que el programa distinga el fallo sin leer textos y su `Mensaje` para el usuario. Con el tipo en la mano, el contrato del validador se declara solo.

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

Y su implementación. Cada regla rota del dominio se traduce en **un tipo de error** con su código: el validador es el **catálogo de errores posibles de la apertura**.

```csharp
namespace DAWBank.Validators;

using DAWBank.Errors;
using DAWBank.Result;

/// <summary>
/// Catálogo de errores posibles al ABRIR una cuenta: cada regla del dominio
/// que se rompa sale aquí con su tipo y su código, nunca con una excepción.
/// </summary>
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

El catálogo de errores de la apertura queda así, con un matiz importante que conviene tener claro desde ya:

| Código | Tipo en `Errors/` | Regla rota | Quién lo devuelve |
| :--- | :--- | :--- | :--- |
| `TITULAR_VACIO` | `CuentaError.TitularVacio` | El titular está vacío o es solo blanco | Validador |
| `SALDO_NEGATIVO` | `CuentaError.SaldoNegativo` | El saldo inicial es negativo | Validador |
| `IBAN_INVALIDO` | `CuentaError.IbanInvalido` | El IBAN está vacío o no empieza por `ES` | Validador |
| `CUENTA_EXISTE` | `CuentaError.CuentaExiste` | Ya hay una cuenta con ese IBAN | **Servicio** (Fase 5) |

> 📝 **Nota:** `CUENTA_EXISTE` está en el catálogo de la apertura, pero lo devuelve el **servicio**, no el validador: para saber si el IBAN ya está ocupado hace falta consultar el repositorio, y el validador solo valida **datos sueltos** —nunca toca el almacén—. Es la misma decisión que en el punto 10.

> 📝 **Nota:** Este validador no necesita inyección de dependencias —solo recibe tres parámetros en su método—, así que no lleva primary constructor: en este curso esa regla se aplica a las clases que **reciben dependencias por el constructor**, como el servicio de las siguientes fases.

## Fase 3 — Versión con excepciones

**Objetivos:**

- Reconstruir sobre el repositorio un servicio con las **excepciones personalizadas** de la UD04.
- Practicar el `try/catch` en el llamador y ver con ojos críticos lo que cuesta mantenerlo.

**Requisitos:**

- `Exceptions/CuentaInexistenteException.cs` y `Exceptions/SaldoInsuficienteException.cs`, ambas heredando de `Exception` y guardando los datos del fallo (`Iban`; `Disponible` y `Solicitado`).
- `Services/ICuentasService.cs` con las operaciones del servicio: en esta fase basta con `void Transferir(...)`. La implementación se declara **`: ICuentasService`** y el llamador pide la **interfaz**, nunca la clase concreta.
- `Services/CuentasService.cs` con un método `void Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)` que **lance** esas excepciones.
- Un llamador que envuelva la llamada en `try` con un `catch` **por cada tipo** de excepción que el servicio pueda lanzar.

Esta fase es un puente deliberado con la UD04: vamos a montar la transferencia **con excepciones personalizadas**, igual que las que fabricaste en el punto 2.4 de esta unidad, para tenerla de cara a cara con la versión con `Result` de la Fase 4. Empieza por las excepciones del dominio.

```csharp
namespace DAWBank.Exceptions;

/// <summary>Excepción de dominio: la cuenta pedida no existe.</summary>
public class CuentaInexistenteException : Exception
{
    /// <summary>IBAN que se buscó y no se encontró.</summary>
    public string Iban { get; }

    /// <summary>Crea la excepción con el IBAN no encontrado.</summary>
    public CuentaInexistenteException(string iban)
        : base($"La cuenta {iban} no existe.")
    {
        Iban = iban;
    }
}

/// <summary>Excepción de dominio: no hay saldo suficiente para la operación.</summary>
public class SaldoInsuficienteException : Exception
{
    /// <summary>Saldo disponible en la cuenta origen.</summary>
    public decimal Disponible { get; }

    /// <summary>Cantidad solicitada.</summary>
    public decimal Solicitado { get; }

    /// <summary>Crea la excepción con los dos importes en conflicto.</summary>
    public SaldoInsuficienteException(decimal disponible, decimal solicitado)
        : base($"Saldo insuficiente: hay {disponible} y se intentaron transferir {solicitado}.")
    {
        Disponible = disponible;
        Solicitado = solicitado;
    }
}
```

El contrato primero — el llamador habla con la interfaz, no con la clase (DIP):

```csharp
namespace DAWBank.Services;

/// <summary>Contrato del servicio de cuentas: el resto del programa solo conoce ESTE tipo.</summary>
public interface ICuentasService
{
    /// <summary>Transfiere dinero entre dos cuentas existentes; lanza excepción si algo falla.</summary>
    void Transferir(string ibanOrigen, string ibanDestino, decimal cantidad);
}
```

Ahora el servicio. La firma es `void`: no devuelve nada, solo «promete» que, si algo falla, salta una excepción. Fíjate en que recibe el repositorio por **primary constructor** y pide la **interfaz**, nunca la clase concreta.

```csharp
using DAWBank.Exceptions;
using DAWBank.Models;
using DAWBank.Repositories;

namespace DAWBank.Services;

/// <summary>
/// Versión CON EXCEPCIONES (puente con la UD04): la firma <c>void</c> no cuenta
/// nada y los desenlaces de negocio saltan por la pila hasta el llamador.
/// </summary>
public class CuentasService(ICuentasRepository repository) : ICuentasService
{
    /// <summary>Transfiere dinero entre dos cuentas existentes; lanza excepción si algo falla.</summary>
    public void Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)
    {
        Cuenta origen = repository.ObtenerPorIban(ibanOrigen)
            ?? throw new CuentaInexistenteException(ibanOrigen);

        if (origen.Saldo < cantidad)
        {
            throw new SaldoInsuficienteException(origen.Saldo, cantidad);
        }

        Cuenta destino = repository.ObtenerPorIban(ibanDestino)
            ?? throw new CuentaInexistenteException(ibanDestino);

        repository.Guardar(origen with { Saldo = origen.Saldo - cantidad });
        repository.Guardar(destino with { Saldo = destino.Saldo + cantidad });
    }
}
```

Y este es el llamador: para estar seguro de no dejarnos nada, debe envolver la llamada en un `try` con un `catch` por cada tipo de excepción que el servicio pueda lanzar.

```csharp
try
{
    servicio.Transferir(ibanOrigen, ibanDestino, 500m);
    Console.WriteLine("Transferencia realizada.");
}
catch (CuentaInexistenteException e)
{
    Console.WriteLine($"No existe la cuenta {e.Iban}.");
}
catch (SaldoInsuficienteException e)
{
    Console.WriteLine($"Saldo insuficiente: hay {e.Disponible} € y pediste {e.Solicitado} €.");
}
```

Funciona… y es exactamente lo que hiciste en la UD04. Pero míralo con ojos críticos: la lista de problemas es larga.

- **La firma no cuenta nada.** `void Transferir(...)` solo dice «devuelve nada»; para saber que puede terminar mal hay que leer el cuerpo.
- **El compilador no obliga a capturar nada.** Si olvidas un `catch`, el programa compila perfecto y el error aparece en tiempo de ejecución.
- **Cada llamante repite el mismo `try`/`catch`.** Diez llamantes, diez parejas de `catch` que hay que mantener al día.
- **El control de flujo salta por la pila.** La excepción interrumpe el método a mitad y viaja hacia arriba hasta encontrar un `catch`.

> ⚠️ **Advertencia:** «Saldo insuficiente» **no es excepcional**: pasa miles de veces al día en cualquier banco. Si tu `catch` aparece en los registros del servidor cada cinco minutos, estás usando una alarma de incendios para avisar de que «la tienda abre a las diez».

> 💡 **Consejo:** **Excepción = excepcional.** Úsala para fallos de infraestructura y errores de programación —la base de datos caída, un bug nuestro—. Si dudas, pregúntate: «¿esto lo espero a diario en producción?»: si la respuesta es sí, no es una excepción, es un resultado. Lo comprobamos en la siguiente fase.

## Fase 4 — Versión con `Result`

**Objetivos:**

- Reescribir **el mismo servicio** devolviendo `union ResultCuenta(Cuenta, CuentaError)`.
- Traducir el `null` del repositorio en un `CuentaError` concreto.
- Escribir un controlador con `switch` **exhaustivo sin `default`** (CS8509).

**Requisitos:**

- Añadir en `Result/Result.cs` la unión `public union ResultCuenta(Cuenta, CuentaError);`: **el éxito es la clase `Cuenta`**, no un string.
- El método `Transferir` pasa de `void` a `ResultCuenta`: mismas reglas, mismos pasos, solo cambia cómo se comunica el fallo; devuelve la **cuenta origen actualizada** como éxito. `ICuentasService` se actualiza con la firma nueva (el contrato evoluciona con la implementación).
- El `null` de `ObtenerPorIban` se traduce en `new CuentaError.CuentaInexistente(iban)` **en la capa que lo detecta**; el servicio no devuelve jamás `null`.
- `Controllers/CuentasController.cs` con un único `Mostrar(ResultCuenta)` que cubra `Cuenta` y `CuentaError` **sin brazo `default`**.
- Nada de `try/catch` en esta versión: los errores de negocio viajan como valores tipados.

Ahora reescribe **el MISMO servicio** de la Fase 3, con la misma lógica de arriba abajo, pero con dos cambios decisivos: la firma **devuelve** `ResultCuenta` en lugar de `void`, y en lugar de `throw` hace `return` con el error tipado que corresponda.

```csharp
using DAWBank.Errors;
using DAWBank.Models;
using DAWBank.Repositories;
using DAWBank.Result;

namespace DAWBank.Services;

/// <summary>
/// Versión con <c>Result</c>: MISMA lógica que la Fase 3, pero la firma cuenta
/// la historia — devuelve <c>Cuenta</c> o <c>CuentaError</c>, nunca null ni excepciones.
/// </summary>
public class CuentasService(ICuentasRepository repository) : ICuentasService
{
    /// <summary>Transfiere dinero entre dos cuentas existentes y devuelve la cuenta origen actualizada.</summary>
    public ResultCuenta Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)
    {
        // 1. ¿Existe la cuenta de origen? AQUÍ el null se convierte en un error EXPLÍCITO
        Cuenta? origen = repository.ObtenerPorIban(ibanOrigen);
        if (origen is null)
            return new CuentaError.CuentaInexistente(ibanOrigen);

        // 2. ¿La cantidad es válida?
        if (cantidad <= 0)
            return new CuentaError.CantidadInvalida(cantidad);

        // 3. ¿Hay saldo suficiente?
        if (origen.Saldo < cantidad)
            return new CuentaError.SinSaldo(origen.Saldo, cantidad);

        // 4. ¿Existe la cuenta de destino?
        Cuenta? destino = repository.ObtenerPorIban(ibanDestino);
        if (destino is null)
            return new CuentaError.CuentaInexistente(ibanDestino);

        // 5. Operar: Cuenta es un record, así que guardamos copias con `with`
        var origenActualizada = origen with { Saldo = origen.Saldo - cantidad };
        repository.Guardar(origenActualizada);
        repository.Guardar(destino with { Saldo = destino.Saldo + cantidad });

        // 6. Éxito: la CLASE con el dato, nunca un string
        return origenActualizada;   // conversión implícita: Cuenta cabe en ResultCuenta
    }
}
```

Párate en el paso 1: **el `null` del repositorio ya no se propaga**. Quien lo detecta lo traduce en un `CuentaError` concreto, y a partir de ahí todo el programa habla el mismo idioma, **todo tipado**: `Cuenta` cuando va bien, `CuentaError` cuando falla. El `null` es un dato perdido; el `ResultCuenta` lo hace explícito.

> 📝 **Nota — el error es parte del dominio:** `CuentaError.SinSaldo` **no interrumpe nada**: viaja por el mismo camino que el éxito, se guarda en una variable, se comprueba con `is` y se devuelve por la firma. La jerarquía de excepciones de la Fase 3 era práctica para aprender jerarquías; aquí el error es un **estado más de la operación** —parte del dominio— y las excepciones se quedan solo para lo excepcional de verdad.

El controlador es la capa que **habla con el usuario**: recibe un `ResultCuenta` del servicio y lo traduce a salida. Y aquí la exhaustividad del punto 6 cobra todo su sentido: el `switch` cubre `Cuenta` y `CuentaError` **sin `default`**, así que el compilador comprueba por ti que no se escapa ningún caso.

```csharp
using DAWBank.Errors;
using DAWBank.Models;
using DAWBank.Result;
using DAWBank.Services;

namespace DAWBank.Controllers;

/// <summary>Traduce el <c>ResultCuenta</c> del servicio a salida de consola.</summary>
public class CuentasController(ICuentasService servicio)
{
    /// <summary>Pide una transferencia y muestra su resultado en pantalla.</summary>
    public void Transferir(string origen, string destino, decimal cantidad) =>
        Mostrar(servicio.Transferir(origen, destino, cantidad));

    // El switch exhaustivo vive en un único sitio para TODAS las operaciones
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
            // Sin default: si mañana añades un caso a la unión → error CS8509
        }
    }
}
```

También podrías escribirlo como *switch expression*, el estilo preferido del curso cuando el `switch` devuelve un valor, abriendo la jerarquía cuando necesites distinguir errores:

```csharp
string mensaje = resultado switch
{
    Cuenta cuenta                    => $"✅ {cuenta.Titular} · {cuenta.Saldo} €",
    CuentaError.SinSaldo s           => $"❌ Sin saldo: hay {s.Disponible} € y pediste {s.Solicitado} €",
    CuentaError error                => $"❌ [{error.Codigo}] {error.Mensaje}",
    // Sin default: si falta un caso → error CS8509, como en el punto 6
};
```

> 💡 **Truco:** Prueba a añadir un **error** nuevo a la jerarquía —por ejemplo, `CuentaBloqueada`— y vuelve a compilar: los `switch` que llevan el brazo raíz `CuentaError` **siguen compilando**. En cambio, si añades un **caso** nuevo a la unión `ResultCuenta`, todos los `switch` de la unión fallarán a la vez hasta que los completes. Esa es la diferencia entre error y caso, en carne propia.

Con las dos versiones sobre la mesa, esta es la comparación directa que te pide el enunciado:

| Situación | Fase 3 (excepción) | Fase 4 (`Result`) |
| :--- | :--- | :--- |
| **Firma del método** | `void Transferir(...)`: no revela nada | `ResultCuenta Transferir(...)`: la firma es la historia |
| **Compilador** | No obliga a capturar nada | Obliga a tratar todos los casos (CS8509) |
| **Control de flujo** | Salta por la pila hasta el `catch` | Valor devuelto; flujo lineal con *early return* |
| **Cada llamante** | Repite `try`/`catch` por cada tipo | Recibe un dato tipado y lo trata con un `switch` |
| **¿Qué modela?** | Lo excepcional: infraestructura y bugs | Desenlaces de negocio que el dominio contempla |

📌 **Ejemplo real:** Cuando haces una transferencia en la app de tu banco y hay un problema, la API **te devuelve códigos de error** como `SALDO_INSUFICIENTE` o `CUENTA_NO_EXISTE`, no una excepción cruda. El banco modela sus errores como **datos** porque son respuestas previstas que su sistema —y el tuyo— tienen que procesar a diario.

## Fase 5 — Operaciones completas

**Objetivos:**

- Completar el servicio con las cuatro operaciones del dominio: `AbrirCuenta`, `Ingresar`, `Retirar` y `Transferir`.
- Integrar el validador de la Fase 2 mediante inyección de dependencias con primary constructor.

**Requisitos:**

- Añadir en `Result/Result.cs` la unión `public union ResultCuenta(Cuenta, CuentaError);` — **el éxito es la clase `Cuenta`**, no un string.
- Los cuatro métodos devuelven `ResultCuenta`: ninguno devuelve `null` ni lanza excepción por un fallo esperado. **Amplía `ICuentasService`** con `AbrirCuenta`, `Ingresar`, `Retirar` y `Transferir`: es el contrato que el controlador consumirá.
- `AbrirCuenta` sigue el flujo **validar → consultar → operar → devolver** y propaga el `CuentaError` del validador tal cual (conversión implícita a `ResultCuenta`).
- Añade a la jerarquía `CuentaError` los tipos `CuentaExiste`, `CuentaInexistente`, `CantidadInvalida`, `SinSaldo` y `MismaCuenta` (con sus códigos).
- El controlador gana un método por operación, todos delegando en el mismo `Mostrar` exhaustivo.

Llegamos a la capa que une todo. El servicio recibe el repositorio y el validador por **primary constructor** y es responsable de traduir lo que pasa en las entrañas del sistema a un `ResultCuenta` que cualquiera pueda entender. El flujo es siempre el mismo; cada paso puede cortarlo con un `CuentaError`.

```mermaid
graph TD
    A["Petición: Abrir, Ingresar, Retirar o Transferir"] --> B["Validar los datos"]
    B -->|"CuentaError"| F["Devolver el CuentaError"]
    B -->|"Exito"| C["Consultar el repositorio"]
    C -->|"null"| E["CuentaInexistente"]
    C -->|"Cuenta"| D["Operar y guardar"]
    D --> G["Devolver la Cuenta"]
    style A fill:#2196F3,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#4CAF50,color:#fff
```

`AbrirCuenta` es la primera que usa el validador: su constructor gana la segunda dependencia, y de paso propagamos el error de validación sin traducirlo —el validador ya habla el mismo idioma.

```csharp
using DAWBank.Errors;
using DAWBank.Models;
using DAWBank.Repositories;
using DAWBank.Result;
using DAWBank.Validators;

namespace DAWBank.Services;

/// <summary>
/// Lógica de negocio de DAWBank: combina repositorio y validador y SIEMPRE
/// devuelve un <c>ResultCuenta</c>; nunca null ni excepciones por fallos esperados.
/// </summary>
public class CuentasService(ICuentasRepository repository, IValidadorApertura validador) : ICuentasService
{
    /// <summary>Abre una cuenta nueva si los datos son válidos y el IBAN está libre.</summary>
    public ResultCuenta AbrirCuenta(string iban, string titular, decimal saldoInicial, TipoCuenta tipo)
    {
        // 1. Validar: devolvemos el MISMO error tipado que salió del validador
        Result validacion = validador.Validar(iban, titular, saldoInicial);
        if (validacion is CuentaError error)
        {
            return error;   // CuentaError cabe en ResultCuenta por conversión implícita
        }

        // 2. ¿Existe ya? AQUÍ el null del repositorio se vuelve un error EXPLÍCITO
        if (repository.ObtenerPorIban(iban) is not null)
        {
            return new CuentaError.CuentaExiste(iban);
        }

        // 3. Operar
        var cuenta = new Cuenta(iban, titular, saldoInicial, tipo);
        repository.Guardar(cuenta);

        // 4. Éxito: la CLASE con el dato, nunca un string
        return cuenta;
    }
}
```

> 💡 **Truco:** `if (validacion is CuentaError error) return error;` es pattern matching aplicado a la unión: te devuelve el error ya tipado en **una sola línea**, sin anidamientos ni `switch` completos solo para propagarlo.

Las operaciones de dinero siguen el mismo guion, con las comprobaciones baratas antes que las caras y un *early return* por cada fallo. Añádelas al mismo servicio.

```csharp
    /// <summary>Ingresa dinero en una cuenta existente y devuelve la cuenta actualizada.</summary>
    public ResultCuenta Ingresar(string iban, decimal cantidad)
    {
        Cuenta? cuenta = repository.ObtenerPorIban(iban);
        if (cuenta is null)
            return new CuentaError.CuentaInexistente(iban);

        if (cantidad <= 0)
            return new CuentaError.CantidadInvalida(cantidad);

        var actualizada = cuenta with { Saldo = cuenta.Saldo + cantidad };
        repository.Guardar(actualizada);
        return actualizada;
    }

    /// <summary>Retira dinero de una cuenta existente, si hay saldo suficiente.</summary>
    public ResultCuenta Retirar(string iban, decimal cantidad)
    {
        Cuenta? cuenta = repository.ObtenerPorIban(iban);
        if (cuenta is null)
            return new CuentaError.CuentaInexistente(iban);

        if (cantidad <= 0)
            return new CuentaError.CantidadInvalida(cantidad);

        if (cuenta.Saldo < cantidad)
            return new CuentaError.SinSaldo(cuenta.Saldo, cantidad);

        var actualizada = cuenta with { Saldo = cuenta.Saldo - cantidad };
        repository.Guardar(actualizada);
        return actualizada;
    }
```

`Transferir` ya la escribiste en la Fase 4: solo falta añadirle la regla de la UD04 de «no transferir de una cuenta a sí misma» y propaga el resto de errores igual que el resto.

```csharp
    /// <summary>Transfiere dinero entre dos cuentas distintas y existentes.</summary>
    public ResultCuenta Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)
    {
        if (ibanOrigen == ibanDestino)
            return new CuentaError.MismaCuenta(ibanOrigen);

        // … el resto de comprobaciones de la Fase 4 (origen, cantidad, saldo, destino)
    }
```

El catálogo de errores queda cerrado y documentado en un solo sitio —`Errors/CuentaError.cs`—, que es donde tiene que vivir:

| Código | Tipo en `Errors/` | Quién lo devuelve | Cuándo |
| :--- | :--- | :--- | :--- |
| `TITULAR_VACIO` | `TitularVacio` | Validador | El titular está vacío |
| `SALDO_NEGATIVO` | `SaldoNegativo` | Validador | El saldo inicial es negativo |
| `IBAN_INVALIDO` | `IbanInvalido` | Validador | El IBAN está vacío o no empieza por `ES` |
| `CUENTA_EXISTE` | `CuentaExiste` | Servicio | El IBAN ya está ocupado |
| `CUENTA_NO_ENCONTRADA` | `CuentaInexistente` | Servicio | El repositorio devolvió `null` |
| `CANTIDAD_INVALIDA` | `CantidadInvalida` | Servicio | La cantidad es menor o igual que cero |
| `SALDO_INSUFICIENTE` | `SinSaldo` | Servicio | No hay saldo para retirar o transferir |
| `MISMA_CUENTA` | `MismaCuenta` | Servicio | Origen y destino son el mismo IBAN |

> 💡 **Consejo:** Para el examen, memoriza el flujo del servicio en cuatro palabras: **validar → consultar → operar → devolver**. Si un paso falla, devuelves el `CuentaError` ahí mismo y el resto del flujo ni se entera.

El controlador solo gana un método por operación, todos delegando en el mismo `Mostrar` exhaustivo de la Fase 4 —ese `switch` sigue siendo el único sitio que traduce resultados a pantalla:

```csharp
    public void Abrir(string iban, string titular, decimal saldo, TipoCuenta tipo) =>
        Mostrar(servicio.AbrirCuenta(iban, titular, saldo, tipo));

    public void Ingresar(string iban, decimal cantidad) =>
        Mostrar(servicio.Ingresar(iban, cantidad));

    public void Retirar(string iban, decimal cantidad) =>
        Mostrar(servicio.Retirar(iban, cantidad));
```

Y este es el `Program.cs` que ensambla toda la cadena DAWBank. Fíjate en que **en un solo sitio** decidimos qué implementación del repositorio usa la aplicación: producción y las pruebas en memoria usan la misma línea de código, solo cambia el objeto que se inyecta.

```csharp
using DAWBank.Controllers;
using DAWBank.Models;
using DAWBank.Repositories;
using DAWBank.Services;
using DAWBank.Validators;

// ============================================================
// DAWBank — ensamblaje de toda la cadena con Result
// ============================================================

Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.WriteLine("=== DAWBank ===\n");

// En producción: new CuentasRepositorySql(); aquí: el repositorio en memoria
ICuentasRepository repository = new CuentasRepositoryMemoria();
// Se crea la clase real AQUÍ y se inyecta como interfaz: composition root
ICuentasService servicio = new CuentasService(repository, new ValidadorAperturaCuenta());
var controlador = new CuentasController(servicio);

controlador.Abrir("ES9121000418450200051332", "Ana", 100m, TipoCuenta.Corriente);
controlador.Abrir("ES9121000418450200051332", "Luis", 50m, TipoCuenta.Ahorro);   // ❌ CUENTA_EXISTE
controlador.Ingresar("ES9121000418450200051332", 50m);
controlador.Retirar("ES9121000418450200051332", 999m);                            // ❌ SALDO_INSUFICIENTE
controlador.Transferir("ES9121000418450200051332", "ES9121000418450200051333", 30m);
controlador.Transferir("ES9121000418450200051332", "ES9121000418450200051332", 10m); // ❌ MISMA_CUENTA
```

Nada de `try/catch`, nada de excepciones por lo esperado: cada operación termina con una `Cuenta` o con un `CuentaError` perfectamente identificable — **todo tipado, de punta a punta**.



## Ampliación opcional

Si terminas antes de tiempo o quieres subir la nota, elige una (o las tres). Todas son posibles **sin reescribir lo anterior**: eso es precisamente lo que aporta la arquitectura por capas.

**Menú interactivo.** Sustituye las llamadas en guion del `Program.cs` por un menú en bucle con las cuatro operaciones —abrir, ingresar, retirar, transferir— más consultar y listar, con lectura segura de números (coma o punto) como en la práctica de la UD04. Cada opción solo tiene que llamar al controlador y dejar que `Mostrar` pinte el resultado: **no hace falta ningún `try/catch`** para los errores de negocio.

**Transferencias con comisión.** Aplica una comisión del 1 % —con un mínimo de 0,10 €— cobrada a la cuenta origen: suma una regla nueva al servicio y un **tipo de error** propio, por ejemplo `CuentaError.ComisionInsuficiente` (`COMISION_INSUFICIENTE`), cuando el saldo no cubra la cantidad más la comisión. Fíjate en que, aunque añades un **error** nuevo a la jerarquía, el `switch` del controlador que lleva el brazo raíz `CuentaError` sigue compilando sin tocarlo: solo rompería si añadieras un **caso** nuevo a la unión `ResultCuenta`. Esa es la diferencia entre error y caso, en carne propia.

## Criterios de evaluación

Esta es la rúbrica con la que se revisará la práctica. Marca cada punto cuando lo tengas comprobado:

| # | Criterio | Cómo se verifica |
| :--- | :--- | :--- |
| 1 | Dominio con `record class Cuenta(Iban, Titular, Saldo, Tipo)` y `enum TipoCuenta` | La cuenta es inmutable; el saldo cambia guardando otra instancia con `with` |
| 2 | `ICuentasRepository` con `ObtenerPorIban` (`Cuenta?`) y `Guardar` | Implementación en memoria con *upsert* por IBAN |
| 3 | `IValidadorApertura` devuelve `Result` y los errores viven en `Errors/CuentaError` | `TitularVacio`, `SaldoNegativo` e `IbanInvalido` sin ningún `throw` |
| 4 | Versión con excepciones y `try/catch` en el llamador | `CuentaInexistenteException` y `SaldoInsuficienteException` con sus datos |
| 5 | Servicio con `ResultCuenta`; el `null` se traduce en un `CuentaError` | `CuentaInexistente` en el servicio; nunca un `null` devuelto |
| 6 | `switch` exhaustivo sin `default` en el controlador | Quitar un brazo hace fallar la compilación con CS8509 |
| 7 | `AbrirCuenta`, `Ingresar`, `Retirar` y `Transferir` devuelven `ResultCuenta` | Ninguna operación lanza excepción por un fallo esperado; el éxito es la `Cuenta`, nunca un string |
| 8 | DIP completo: `ICuentasService` en el controlador, `ICuentasRepository` e `IValidadorApertura` en el servicio | Las clases concretas se crean **solo en el `Program`** y se inyectan como interfaz |

## Buenas prácticas

- [ ] Pedir siempre la interfaz en el constructor (DIP): `ICuentasRepository` e `IValidadorApertura` en el servicio, `ICuentasService` en el controlador — nunca la clase concreta
- [ ] Crear las clases concretas en un **único sitio** (el `Program`) e inyectarlas ahí como interfaz: composition root
- [ ] Usar primary constructor en las clases que reciben dependencias: servicios y controladores
- [ ] Convertir cada `null` del repositorio en un error de la jerarquía `Errors/`, en la capa que lo detecta
- [ ] Declarar los errores de negocio como jerarquía `abstract` + `sealed` en `Errors/`: es quien conoce las reglas del dominio
- [ ] Devolver `Result`/`ResultCuenta` desde servicios y validadores, con el éxito como **clase**; reservar las excepciones de `Exceptions/` para lo irrecoverable
- [ ] Escribir el `switch` sin brazo `default` para conservar la exhaustividad (CS8509)
- [ ] Primero el diseño en papel —capas, algoritmos y códigos de error—, luego el IDE
