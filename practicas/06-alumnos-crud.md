- [Práctica 6: Repositorio de `Alumnos` (CRUD) con dos versiones](#práctica-6-repositorio-de-alumnos-crud-con-dos-versiones)
  - [Fase 1 — El modelo](#fase-1-el-modelo)
  - [Fase 2 — Repositorio CRUD](#fase-2-repositorio-crud)
  - [Fase 3 — Validador con `Resultado`](#fase-3-validador-con-resultado)
  - [Fase 4 — Versión A: excepciones](#fase-4-versión-a-excepciones)
  - [Fase 5 — Versión B: `Result`](#fase-5-versión-b-result)
  - [Fase 6 — Comparación y tests](#fase-6-comparación-y-tests)
  - [Ampliación opcional (bonus)](#ampliación-opcional-bonus)
  - [Criterios de evaluación](#criterios-de-evaluación)
  - [Buenas prácticas](#buenas-prácticas)



# Práctica 6: Repositorio de `Alumnos` (CRUD) con dos versiones

En la UD04 montaste el CRUD de alumnado del ejemplo `18-RepositorioAlumnado`: un repositorio con array estático, un servicio con primary constructor y un validador que **lanzaba excepciones** cada vez que algo no encajaba. En esta práctica vas a volver a montar ese mismo CRUD, pero implementando cada operación **dos veces**: una **versión A con excepciones personalizadas** y una **versión B con `Result`**, para compararlas cara a cara y decidir tú mismo cuál comunican mejor los errores del dominio.

El repositorio, el validador y el modelo son **compartidos**; solo cambia la capa de servicio y el menú que la consume. Así aíslas la variable que quieres estudiar: *cómo se comunica un error*, no *qué hace el programa*.

📌 **Ejemplo real:** El portal de matriculación de un centro: buscar un alumno por DNI, añadir una matrícula, actualizar una nota o dar de baja. Si el DNI no existe, el sistema tiene que responder «no encontrado»… y eso pasa **varias veces al día** con usuarios reales tecleando mal. No es un fallo del servidor: es un desenlace previsto. ¿Excepción o resultado? Esa es la pregunta de esta práctica.

> 💡 **Consejo:** Antes de escribir ni una línea, dibuja en papel el flujo de cada operación (**validar → consultar → operar → devolver**) y marca en rojo los puntos donde puede fallar. Si no sabes dónde puede fallar, no puedes elegir entre excepción y `Result`.

> 📝 **Nota:** Los `union` son de **C# 15**, así que este ejercicio necesita `TargetFramework` `net11.0` y `LangVersion` `15` en el `.csproj`, junto con la gestión estricta de nulos (`Nullable` `enable` y `TreatWarningsAsErrors` `true`) que usamos en todos los proyectos del curso.

## Fase 1 — El modelo

**Objetivos:**

- Recrear el `record Alumno` del ejemplo de la UD04 con sus cuatro atributos.
- Montar `AlumnoFactory` con los tres alumnos de prueba del ejemplo.
- Dejar lista la estructura de carpetas del proyecto base.

**Requisitos:**

- `Alumno` es un **`record`**: datos inmutables (si cambia la nota, se crea otra instancia con `with`).
- `Id` es `int` con `init` y valor por defecto `0`: **el id lo asigna el repositorio**, no quien crea el alumno.
- `Dni` y `NombreCompleto` son `required`: el compilador obliga a rellenarlos al crear un `Alumno`.
- `Nota` es un `double` entre `0` y `10`.
- `AlumnoFactory.DemoData()` devuelve exactamente los tres alumnos del ejemplo, con DNIs cuya letra de control es correcta.

Empieza por la estructura de carpetas, que es la estándar del curso. Cada capa vive en su sitio: los datos en `Models/`, el acceso a datos en `Repositories/`, las reglas en `Validators/` y la lógica en `Services/`.

```text
AlumnosCrud/
├── AlumnosCrud.slnx
├── AlumnosCrud/                 ← versión A (Fases 1 a 4)
│   ├── AlumnosCrud.csproj
│   ├── Program.cs
│   ├── Models/
│   │   ├── Alumno.cs
│   │   └── Resultado.cs         ← se crea en la Fase 3
│   ├── Factories/
│   │   └── AlumnoFactory.cs
│   ├── Repositories/
│   │   ├── IAlumnosRepository.cs
│   │   └── AlumnosRepositoryMemoria.cs
│   ├── Validators/
│   │   └── AlumnoValidator.cs
│   ├── Exceptions/              ← solo en la versión A
│   │   ├── AlumnoNoEncontradoException.cs
│   │   ├── ValidacionException.cs
│   │   └── DniDuplicadoException.cs
│   └── Services/
│       └── AlumnosService.cs
├── AlumnosCrudResult/           ← copia con la versión B (Fase 5)
└── AlumnosCrudResult.Test/      ← tests (Fase 6)
```

Con el esqueleto listo, escribimos el modelo. Es idéntico al del ejemplo: mismos nombres, mismos tipos, mismas restricciones; solo cambia el `namespace`, que se adapta a tu proyecto.

```csharp
namespace AlumnosCrud.Models;

/// <summary>
///     Representa un alumno en la base de datos.
/// </summary>
public record Alumno
{
    public int Id { get; init; } = 0;
    public required string Dni { get; init; }
    public required string NombreCompleto { get; init; }
    public double Nota { get; init; }
}
```

> ⚠️ **Advertencia:** No le pongas `set` al `Id`. El repositorio es quien lo genera con `alumno with { Id = ... }`; si permites modificarlo después, dos alumnos podrían acabar con el mismo id y `GetById` devolvería el primero que encontrara.

El siguiente paso son los datos de prueba. El ejemplo siembra exactamente estos tres alumnos, y sus DNIs pasan la letra de control (`48612345` → `M`, `87654321` → `X`, `11111111` → `H`), así que el validador de la Fase 3 los aceptará.

```csharp
using AlumnosCrud.Models;

namespace AlumnosCrud.Factories;

/// <summary>
///     Genera datos de prueba para Alumnos.
/// </summary>
public static class AlumnoFactory
{
    /// <summary>
    ///     Genera un conjunto de datos de prueba para Alumnos.
    /// </summary>
    /// <returns>Vector de Alumnos con datos de prueba.</returns>
    public static Alumno[] DemoData() =>
    [
        new Alumno { Dni = "48612345M", NombreCompleto = "Juan Pérez", Nota = 8.50 },
        new Alumno { Dni = "87654321X", NombreCompleto = "Ana García", Nota = 4.25 },
        new Alumno { Dni = "11111111H", NombreCompleto = "Carlos Ruiz", Nota = 10.00 }
    ];
}
```

> 📝 **Nota:** En el ejemplo de la UD04, el repositorio (un Singleton) se siembra a sí mismo desde su propio constructor con `InitDemoAlumnos()`. Aquí **no**: lo sembraremos desde `Program.cs`, para que el repositorio que inyectan los tests arranque **vacío** y los casos de prueba sean deterministas.

## Fase 2 — Repositorio CRUD

**Objetivos:**

- Declarar el contrato `IAlumnosRepository` con exactamente las operaciones CRUD del ejemplo.
- Implementarlo en memoria, con `null` como señal de «no encontrado».
- Entrenar el hábito de pedir **la interfaz**, nunca la clase concreta (DIP).

**Requisitos:**

- Las operaciones son las del ejemplo de la UD04: `GetAll`, `GetById`, `Save`, `Update` y `Delete`, más la propiedad `TotalAlumnos`.
- `GetById`, `Update` y `Delete` devuelven **`Alumno?`**: `null` significa «no hay coincidencia», igual que `FirstOrDefault`.
- `Save` devuelve el alumno **con su `Id` ya asignado**.
- La implementación en memoria usa un `List<Alumno>` y genera ids correlativos.
- Nada de Singleton: el repositorio se crea una vez y se **inyecta** por el constructor.

El contrato es la pieza que estudias en el punto 10.1: un contrato, implementaciones intercambiables (memoria para tests, SQL en producción) y un consumidor que solo conoce la interfaz. Fíjate en que el tipo ya avisa de que puede «no haber alumno».

```csharp
using AlumnosCrud.Models;

namespace AlumnosCrud.Repositories;

/// <summary>
///     Contrato de acceso a datos del alumnado: el resto del programa
///     solo conoce ESTE tipo, nunca la implementación concreta.
/// </summary>
public interface IAlumnosRepository
{
    /// <summary>Devuelve todos los alumnos (sin huecos ni nulls).</summary>
    Alumno[] GetAll();

    /// <summary>
    ///     Devuelve el alumno con ese id o <c>null</c> si no existe
    ///     (patrón típico de <c>FirstOrDefault</c>).
    /// </summary>
    Alumno? GetById(int id);

    /// <summary>Guarda un alumno nuevo y lo devuelve con el id asignado.</summary>
    Alumno Save(Alumno alumno);

    /// <summary>Actualiza un alumno existente; <c>null</c> si no existe.</summary>
    Alumno? Update(Alumno alumno);

    /// <summary>Elimina un alumno por id; <c>null</c> si no existe.</summary>
    Alumno? Delete(int id);

    /// <summary>Número de alumnos guardados.</summary>
    int TotalAlumnos { get; }
}
```

Y esta es la implementación en memoria, la que usarán tanto el programa como los tests. Es deliberadamente simple: sin redimensionado manual de arrays, porque ese fue el aprendizaje de la UD04 y aquí solo estorbaría.

```csharp
using AlumnosCrud.Models;

namespace AlumnosCrud.Repositories;

/// <summary>
///     Implementación en memoria de <see cref="IAlumnosRepository"/>
///     (la que usan los tests: ni una línea de base de datos).
/// </summary>
public class AlumnosRepositoryMemoria : IAlumnosRepository
{
    private readonly List<Alumno> _listado = [];
    private int _idCounter;

    /// <inheritdoc />
    public int TotalAlumnos => _listado.Count;

    /// <inheritdoc />
    public Alumno[] GetAll() => [.. _listado];

    /// <inheritdoc />
    public Alumno? GetById(int id) =>
        _listado.FirstOrDefault(alumno => alumno.Id == id);

    /// <inheritdoc />
    public Alumno Save(Alumno alumno)
    {
        // El id lo pone el repositorio; el record es inmutable, así que usamos `with`
        var nuevoConId = alumno with { Id = ++_idCounter };
        _listado.Add(nuevoConId);
        return nuevoConId;
    }

    /// <inheritdoc />
    public Alumno? Update(Alumno alumno)
    {
        var indice = _listado.FindIndex(a => a.Id == alumno.Id);
        if (indice < 0) return null;   // no existe: el null viaja hasta el servicio

        _listado[indice] = alumno;
        return alumno;
    }

    /// <inheritdoc />
    public Alumno? Delete(int id)
    {
        var indice = _listado.FindIndex(a => a.Id == id);
        if (indice < 0) return null;   // no existe: idem

        var eliminado = _listado[indice];
        _listado.RemoveAt(indice);
        return eliminado;
    }
}
```

> 📝 **Nota — tres adaptaciones respecto al ejemplo:** (1) el ejemplo de la UD04 no tiene interfaz: es una clase `AlumnosRepository` Singleton con `GetInstance()`. Aquí la sustituimos por interfaz + inyección de dependencias, porque es lo que permite testear el servicio sin tocar la implementación real. (2) Ojo con un detalle del ejemplo: su `Delete` marca la posición como `null` **y después** devuelve `_listado[i]`, es decir, devuelve `null` aunque el borrado haya ido bien. Aquí devolvemos el alumno **antes** de borrarlo: si no, la Fase 5 traduciría *siempre* el borrado a `ALUMNO_NO_ENCONTRADO`. (3) El ejemplo solo trae **una** implementación (su array en memoria), así que aquí solo montamos la de memoria: la segunda —una simulada en SQL, como la `CuentasRepositorySql` del punto 10.1— te la deja de bonus.

> 💡 **Truco:** `FirstOrDefault` devuelve `null` cuando no hay coincidencia; de ahí sale el `Alumno?` de la interfaz. No le añadas un `!` para callar al compilador: el `null` es información, y en la Fase 5 lo convertiremos en un `Error` con código.

## Fase 3 — Validador con `Resultado`

**Objetivos:**

- Declarar los tipos `Exito`, `Error` y la unión `Resultado` (variante simple del punto 9.6, con el campo opcional `Alumno` que se justifica abajo).
- Reescribir `AlumnoValidator` para que **devuelva** errores en vez de lanzarlos.
- Traducir cada regla rota del ejemplo en un código de error del dominio.

**Requisitos:**

- `Models/Resultado.cs` declara `Exito(string Mensaje, Alumno? Alumno = null)`, `Error(string Codigo, string Mensaje)` y `public union Resultado(Exito, Error);`.
- `Validate(Alumno)` devuelve `Resultado` y **no lanza ninguna excepción** por lo esperado.
- Los códigos, uno por regla: `DNI_VACIO`, `DNI_INVALIDO`, `NOMBRE_VACIO`, `NOMBRE_LONGITUD`, `NOMBRE_CARACTERES` y `NOTA_INVALIDA`.
- Se conservan **todas** las reglas y constantes del ejemplo: longitud de nombre entre 3 y 100, nota entre 0 y 10, regex de nombre y DNI con letra de control (`TRWAGMYFPDXBNJZSQVHLCKE`).

El validador es quien conoce las reglas del dominio, así que es quien **declara** los errores posibles. Para eso necesita un tipo que los transporte: la unión simple del punto 9.6, sin genéricos (eso llega en la unidad siguiente).

```csharp
namespace AlumnosCrud.Models;

/// <summary>
///     Todo fue bien: lleva un mensaje legible para quien llama y, si la
///     operación es de lectura, el alumno encontrado.
/// </summary>
/// <param name="Mensaje">Mensaje legible para quien llama.</param>
/// <param name="Alumno">
///     Alumno relacionado con el éxito (opcional). Sin genéricos no hay
///     dónde meterlo mejor: en la unidad siguiente será <c>Resultado&lt;Alumno&gt;</c>.
/// </param>
public record class Exito(string Mensaje, Alumno? Alumno = null);

/// <summary>
///     Error de negocio: un código para el programa y los tests,
///     y un mensaje para el usuario.
/// </summary>
/// <param name="Codigo">Código del dominio (p. ej. NOTA_INVALIDA).</param>
/// <param name="Mensaje">Mensaje legible para el usuario.</param>
public record class Error(string Codigo, string Mensaje);

/// <summary>
///     Un Resultado ES un Exito O un Error, nunca otra cosa.
///     La unión tiene conversión implícita desde sus casos.
/// </summary>
public union Resultado(Exito, Error);
```

> 📝 **Nota:** A la variante simple del punto 9.6 le hemos añadido un campo opcional `Alumno` en `Exito`. Es un parche deliberado y está razonado en la Fase 5: sin `Result<T>` no hay dónde meter el dato que devuelven las lecturas.

Con el tipo listo, el validador ya sabe qué devolver: o los datos valen, o llega un `Error` con su código. Cada `return new Error(...)` funciona por la conversión implícita de la unión (punto 6.4).

```csharp
using System.Text.RegularExpressions;
using AlumnosCrud.Models;

namespace AlumnosCrud.Validators;

/// <summary>
///     Validador para objetos Alumno. Devuelve un <see cref="Resultado"/> con el
///     código del dominio cuando una regla se rompe: nunca lanza excepciones
///     por lo que es un error esperado.
/// </summary>
public class AlumnoValidator
{
    // Constantes para los rangos (las mismas del ejemplo de la UD04)
    private const int MinNombreLength = 3;
    private const int MaxNombreLength = 100;
    private const double MinNota = 0;
    private const double MaxNota = 10;

    public static readonly string RegexNombre = @"^[A-Za-zñÑáéíóúÁÉÍÓÚ\s]{3,}$";
    private static readonly string RegexDniFormato = @"^(\d{8})([A-Z])$";

    /// <summary>
    ///     Valida un objeto Alumno antes de tocar el repositorio.
    /// </summary>
    /// <param name="alumno">El objeto Alumno a validar.</param>
    /// <returns>
    ///     Un <c>Exito</c> si todas las reglas pasan, o un <c>Error</c> con su código.
    /// </returns>
    public Resultado Validate(Alumno alumno)
    {
        // --- 1. Validación del DNI ---
        if (string.IsNullOrWhiteSpace(alumno.Dni))
            return new Error("DNI_VACIO", "El DNI no puede estar vacío.");

        if (!ValidarDniCompleto(alumno.Dni))
            return new Error("DNI_INVALIDO", "El DNI no es válido o su formato es incorrecto.");

        // --- 2. Validación del Nombre Completo ---
        if (string.IsNullOrWhiteSpace(alumno.NombreCompleto))
            return new Error("NOMBRE_VACIO", "El nombre completo no puede estar vacío.");

        var longitud = alumno.NombreCompleto.Length;
        if (longitud < MinNombreLength || longitud > MaxNombreLength)
            return new Error("NOMBRE_LONGITUD",
                $"El nombre completo debe tener entre {MinNombreLength} y {MaxNombreLength} caracteres. Tiene {longitud}.");

        if (!Regex.IsMatch(alumno.NombreCompleto, RegexNombre))
            return new Error("NOMBRE_CARACTERES", "El nombre completo contiene caracteres inválidos.");

        // --- 3. Validación de la Nota ---
        if (alumno.Nota < MinNota || alumno.Nota > MaxNota)
            return new Error("NOTA_INVALIDA",
                $"La nota debe estar entre {MinNota} y {MaxNota} (ambos inclusive). Valor proporcionado: {alumno.Nota}.");

        return new Exito("Datos del alumno válidos.");
    }

    /// <summary>
    ///     Valida la lógica completa del DNI: formato (8 dígitos + letra) y letra de control.
    /// </summary>
    /// <param name="dni">El DNI a validar.</param>
    /// <returns><c>true</c> si el DNI es válido; <c>false</c> en caso contrario.</returns>
    private static bool ValidarDniCompleto(string dni)
    {
        const string LetrasDni = "TRWAGMYFPDXBNJZSQVHLCKE";

        var match = Regex.Match(dni, RegexDniFormato);
        if (!match.Success) return false;

        var dniNumero = int.Parse(match.Groups[1].Value);
        var dniLetra = match.Groups[2].Value[0];

        return LetrasDni[dniNumero % 23] == dniLetra;
    }
}
```

> 📝 **Nota:** Este validador no recibe nada por el constructor, así que **no lleva primary constructor**: en este curso ese estilo es obligatorio solo cuando la clase recibe dependencias (como el servicio de las fases siguientes). Es la misma decisión que tomamos en el punto 10.3.

> 📝 **Nota — qué cambia y qué no:** En el ejemplo de la UD04, `Validate` lanzaba `ArgumentException` y `ArgumentOutOfRangeException`. Aquí **las mismas reglas** se comunican como datos: `return new Error(...)`. Los mensajes para el usuario se mantienen; lo que gana el programa es un código que el test puede comprobar sin leer textos.

> 💡 **Consejo:** Memoriza el catálogo de códigos: son el vocabulario de errores de tu dominio. Si mañana añades una regla nueva (por ejemplo, que el DNI no se repita), el código nuevo se declara **aquí**, en el validador, que es quien conoce las reglas.

## Fase 4 — Versión A: excepciones

**Objetivos:**

- Crear tres excepciones personalizadas del dominio heredando de `Exception`.
- Escribir `AlumnosService` con primary constructor que **lanza** esas excepciones.
- Montar la consola con `try`/`catch` por cada excepción, sobre el menú del ejemplo.

**Requisitos:**

- Excepciones: `AlumnoNoEncontradoException`, `ValidacionException` (lleva `Codigo`) y `DniDuplicadoException`.
- El servicio recibe `IAlumnosRepository` y `AlumnoValidator` por **primary constructor** (DI).
- Si el validador devuelve un `Error`, el servicio lo **traduce** a `ValidacionException`: el `null` del repositorio se convierte en `AlumnoNoEncontradoException`.
- La consola distingue cada excepción con su propio `catch` (completa el menú del ejemplo sobre esa base).
- Se conserva el resto del comportamiento del ejemplo: DNI único, búsqueda por id y por DNI, alta, actualización y borrado.

Primero las excepciones. Siguen el estilo del punto 2.4: cada una lleva los datos del fallo y construye su propio mensaje, igual que `CuentaInexistenteException` llevaba el `Iban`.

```csharp
namespace AlumnosCrud.Exceptions;

/// <summary>
///     Lanzada cuando no existe el alumno buscado (por id o por DNI).
/// </summary>
/// <param name="criterio">Criterio de búsqueda que no dio resultado (id o DNI).</param>
public class AlumnoNoEncontradoException(string criterio)
    : base($"Alumno no encontrado ({criterio}).")
{
    /// <summary>Criterio de búsqueda que no dio resultado.</summary>
    public string Criterio { get; } = criterio;
}

/// <summary>
///     Lanzada cuando los datos de un alumno no superan la validación.
/// </summary>
/// <param name="codigo">Código de error del dominio (p. ej. NOTA_INVALIDA).</param>
/// <param name="mensaje">Mensaje legible para quien llama.</param>
public class ValidacionException(string codigo, string mensaje) : base(mensaje)
{
    /// <summary>Código de error del dominio.</summary>
    public string Codigo { get; } = codigo;
}

/// <summary>
///     Lanzada cuando el DNI ya está registrado (el DNI es campo único).
/// </summary>
/// <param name="dni">DNI duplicado.</param>
public class DniDuplicadoException(string dni) : base($"Ya existe un alumno con DNI {dni}.")
{
    /// <summary>DNI duplicado.</summary>
    public string Dni { get; } = dni;
}
```

Ahora el servicio. Es el mismo flujo de la Fase 3 (**validar → consultar → operar → devolver**), pero en lugar de `return new Error(...)` aparece `throw new ...Exception(...)`. Fíjate en la primera línea de `SaveAlumno`: ahí está el puente entre los dos mundos.

```csharp
using AlumnosCrud.Exceptions;
using AlumnosCrud.Models;
using AlumnosCrud.Repositories;
using AlumnosCrud.Validators;

namespace AlumnosCrud.Services;

/// <summary>
///     Versión A del CRUD de alumnado: la lógica de negocio es la misma que en
///     la versión B, pero los desenlaces de error se comunican lanzando
///     excepciones personalizadas.
/// </summary>
/// <param name="repository">Repositorio del alumnado</param>
/// <param name="validador">Validador de alumno</param>
public class AlumnosService(IAlumnosRepository repository, AlumnoValidator validador)
{
    /// <summary>
    ///     Obtiene todos los alumnos.
    /// </summary>
    /// <remarks>El listado nunca falla: una lista vacía no es un error.</remarks>
    /// <returns>Vector con todos los alumnos.</returns>
    public Alumno[] GetAlumnos() => repository.GetAll();

    /// <summary>
    ///     Obtiene un alumno por su ID.
    /// </summary>
    /// <param name="id">ID del alumno</param>
    /// <returns>Alumno encontrado</returns>
    /// <exception cref="AlumnoNoEncontradoException">Si no se encuentra el alumno</exception>
    public Alumno GetAlumnoById(int id) =>
        repository.GetById(id) ?? throw new AlumnoNoEncontradoException($"ID {id}");

    /// <summary>
    ///     Obtiene un alumno por su DNI.
    /// </summary>
    /// <param name="dni">DNI del alumno</param>
    /// <returns>Alumno encontrado</returns>
    /// <exception cref="AlumnoNoEncontradoException">Si no se encuentra el alumno</exception>
    public Alumno GetAlumnoByDni(string dni)
    {
        foreach (var alumno in repository.GetAll())
            if (alumno.Dni.Equals(dni, StringComparison.OrdinalIgnoreCase))
                return alumno;

        throw new AlumnoNoEncontradoException($"DNI {dni}");
    }

    /// <summary>
    ///     Valida y guarda un alumno nuevo.
    /// </summary>
    /// <param name="alumno">Alumno a guardar</param>
    /// <returns>El alumno con la id generada</returns>
    /// <exception cref="ValidacionException">Si los datos no superan la validación</exception>
    /// <exception cref="DniDuplicadoException">Si el DNI ya existe</exception>
    public Alumno SaveAlumno(Alumno alumno)
    {
        // 1. Validar: traducimos el Error del validador a una excepción
        if (validador.Validate(alumno) is Error error)
            throw new ValidacionException(error.Codigo, error.Mensaje);

        // 2. El DNI es campo único: no puede haber dos matrículas con el mismo DNI
        foreach (var existente in repository.GetAll())
            if (existente.Dni.Equals(alumno.Dni, StringComparison.OrdinalIgnoreCase))
                throw new DniDuplicadoException(alumno.Dni);

        // 3. Operar
        return repository.Save(alumno);
    }

    /// <summary>
    ///     Actualiza un alumno existente.
    /// </summary>
    /// <param name="alumno">Alumno con los datos actualizados</param>
    /// <returns>Alumno actualizado</returns>
    /// <exception cref="ValidacionException">Si los datos no superan la validación</exception>
    /// <exception cref="AlumnoNoEncontradoException">Si no existe el alumno</exception>
    public Alumno UpdateAlumno(Alumno alumno)
    {
        if (validador.Validate(alumno) is Error error)
            throw new ValidacionException(error.Codigo, error.Mensaje);

        return repository.Update(alumno) ??
               throw new AlumnoNoEncontradoException($"ID {alumno.Id}");
    }

    /// <summary>
    ///     Elimina un alumno por su ID.
    /// </summary>
    /// <param name="id">ID del alumno</param>
    /// <returns>Alumno eliminado</returns>
    /// <exception cref="AlumnoNoEncontradoException">Si no se encuentra el alumno</exception>
    public Alumno DeleteAlumno(int id) =>
        repository.Delete(id) ?? throw new AlumnoNoEncontradoException($"ID {id}");
}
```

Y este es el consumidor: una opción del menú con `try`/`catch` **por cada tipo** de excepción que el servicio puede lanzar. Fíjate en que `Console.OutputEncoding` va justo después de los `using`, antes del primer código ejecutable, para que los emojis se vean bien en consola.

```csharp
using AlumnosCrud.Exceptions;
using AlumnosCrud.Factories;
using AlumnosCrud.Repositories;
using AlumnosCrud.Services;
using AlumnosCrud.Validators;

// ============================================================
// CRUD de alumnado — Versión A (excepciones)
// ============================================================

Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.WriteLine("=== Gestión de alumnado (versión A) ===\n");

// El repositorio arranca vacío y lo sembramos desde aquí, no desde su constructor
var repository = new AlumnosRepositoryMemoria();
foreach (var alumno in AlumnoFactory.DemoData())
    repository.Save(alumno);

var servicio = new AlumnosService(repository, new AlumnoValidator());

Console.Write("ID del alumno a buscar: ");
var idStr = Console.ReadLine()?.Trim() ?? "0";

try
{
    var alumno = servicio.GetAlumnoById(int.Parse(idStr));
    Console.WriteLine($"👤 ID: {alumno.Id} | DNI: {alumno.Dni} | {alumno.NombreCompleto} | Nota: {alumno.Nota:F2}");
}
catch (AlumnoNoEncontradoException ex)
{
    Console.WriteLine($"❌ ERROR: {ex.Message}");   // ex.Criterio queda para el log
}
catch (ValidacionException ex)
{
    Console.WriteLine($"❌ ERROR [{ex.Codigo}]: {ex.Message}");
}
catch (DniDuplicadoException ex)
{
    Console.WriteLine($"❌ ERROR: {ex.Message}");
}
```

> ⚠️ **Advertencia:** Si olvidas un `catch`, el programa **compila perfecto** y el error aparece en tiempo de ejecución —o peor, en producción. Ese es exactamente el punto débil de la versión A: el compilador no te obliga a tratar nada.

> 📝 **Nota:** El ejemplo de la UD04 lanzaba `KeyNotFoundException` e `InvalidOperationException`, excepciones de la BCL. Aquí las sustituimos por excepciones **del dominio**, para que quien captura sepa qué falló sin leer el mensaje. Y como aquí solo mostramos una opción, el resto del menú del ejemplo (`OpcionMenu`, `MostrarMenu`, `LeerCadenaValidada`, `LeerNotaValida`, `PedirConfirmacion`…) se puede reutilizar tal cual: eso sí, valida la entrada antes de llamar a `int.Parse`, que si no, el `FormatException` se te escapa del `try`.

## Fase 5 — Versión B: `Result`

**Objetivos:**

- Duplicar el proyecto para conservar las dos versiones lado a lado.
- Reescribir el **mismo** `AlumnosService` para que devuelva `Resultado`.
- Traducir cada `null` del repositorio en un `Error` con código.
- Consumir el resultado con un `switch` **exhaustivo y sin `default`** (CS8509).

**Requisitos:**

- Copia la carpeta del proyecto a `AlumnosCrudResult` y añádelo al `.slnx` (el `namespace` puede quedarse igual: son ensamblados distintos).
- Todas las operaciones del servicio **que pueden fallar** devuelven `Resultado`; ninguna lanza excepciones por lo esperado. El listado, no: `GetAlumnos()` devuelve `Alumno[]` directamente, porque una lista vacía no es un error.
- El `null` que devuelven `GetById`, `Update` y `Delete` del repositorio se traduce, **dentro del servicio**, en `new Error("ALUMNO_NO_ENCONTRADO", ...)`.
- El DNI duplicado pasa a `Error("ALUMNO_DUPLICADO", ...)`.
- El consumidor usa `switch` (o *switch expression*) **sin brazo `default`**.
- Nada de genéricos propios: `Result<T>` llega en la unidad siguiente.

Para hacer la copia, basta con duplicar la carpeta del proyecto y registrar el nuevo proyecto en el `.slnx`:

```xml
<Solution>
  <Project Path="AlumnosCrud/AlumnosCrud.csproj" />
  <Project Path="AlumnosCrudResult/AlumnosCrudResult.csproj" />
  <Project Path="AlumnosCrudResult.Test/AlumnosCrudResult.Test.csproj" />
</Solution>
```

El servicio B es idéntico al A en su lógica, con dos cambios decisivos: la firma **devuelve** `Resultado` y, en lugar de `throw`, hace `return` con el caso que corresponda. El primary constructor con la interfaz y el validador se mantiene igual.

```csharp
using AlumnosCrud.Models;
using AlumnosCrud.Repositories;
using AlumnosCrud.Validators;

namespace AlumnosCrud.Services;

/// <summary>
///     Versión B del CRUD de alumnado: la MISMA lógica de negocio que la versión A,
///     pero SIEMPRE devuelve un <see cref="Resultado"/>; nunca null ni excepciones
///     por fallos esperados.
/// </summary>
/// <param name="repository">Repositorio del alumnado</param>
/// <param name="validador">Validador de alumno</param>
public class AlumnosService(IAlumnosRepository repository, AlumnoValidator validador)
{
    /// <summary>
    ///     Obtiene todos los alumnos.
    /// </summary>
    /// <remarks>El listado nunca falla, así que devuelve el dato directamente.</remarks>
    public Alumno[] GetAlumnos() => repository.GetAll();

    /// <summary>
    ///     Obtiene un alumno por su ID. AQUÍ el null del repositorio
    ///     se convierte en un Error EXPLÍCITO.
    /// </summary>
    public Resultado GetAlumnoById(int id)
    {
        var alumno = repository.GetById(id);
        if (alumno is null)
            return new Error("ALUMNO_NO_ENCONTRADO", $"No existe ningún alumno con ID {id}.");

        return new Exito("Alumno encontrado.", alumno);
    }

    /// <summary>
    ///     Obtiene un alumno por su DNI.
    /// </summary>
    public Resultado GetAlumnoByDni(string dni)
    {
        foreach (var alumno in repository.GetAll())
            if (alumno.Dni.Equals(dni, StringComparison.OrdinalIgnoreCase))
                return new Exito("Alumno encontrado.", alumno);

        return new Error("ALUMNO_NO_ENCONTRADO", $"No existe ningún alumno con DNI {dni}.");
    }

    /// <summary>
    ///     Valida y guarda un alumno nuevo.
    /// </summary>
    public Resultado SaveAlumno(Alumno alumno)
    {
        // 1. Validar: propagamos el Error del validador TAL CUAL
        if (validador.Validate(alumno) is Error error)
            return error;

        // 2. El DNI es campo único
        foreach (var existente in repository.GetAll())
            if (existente.Dni.Equals(alumno.Dni, StringComparison.OrdinalIgnoreCase))
                return new Error("ALUMNO_DUPLICADO", $"Ya existe un alumno con DNI {alumno.Dni}.");

        // 3. Operar
        var guardado = repository.Save(alumno);

        // 4. Éxito
        return new Exito($"Alumno {guardado.NombreCompleto} guardado con ID {guardado.Id}.", guardado);
    }

    /// <summary>
    ///     Actualiza un alumno existente.
    /// </summary>
    public Resultado UpdateAlumno(Alumno alumno)
    {
        if (validador.Validate(alumno) is Error error)
            return error;

        var actualizado = repository.Update(alumno);
        if (actualizado is null)
            return new Error("ALUMNO_NO_ENCONTRADO",
                $"No existe ningún alumno con ID {alumno.Id} para actualizar.");

        return new Exito($"Alumno {actualizado.NombreCompleto} actualizado.", actualizado);
    }

    /// <summary>
    ///     Elimina un alumno por su ID.
    /// </summary>
    public Resultado DeleteAlumno(int id)
    {
        var eliminado = repository.Delete(id);
        if (eliminado is null)
            return new Error("ALUMNO_NO_ENCONTRADO",
                $"No existe ningún alumno con ID {id} para eliminar.");

        return new Exito($"Alumno {eliminado.NombreCompleto} eliminado.", eliminado);
    }
}
```

El flujo completo de una operación con creación o actualización queda así: cada paso puede cortarlo con un `Error`, y el código de éxito se queda al final, limpio.

```mermaid
graph TD
    A[SaveAlumno o UpdateAlumno] --> B["1. Validar datos"]
    B -->|Error| F[Devolver Error]
    B -->|Éxito| C["2. Consultar el repositorio"]
    C -->|null| E[Error con código]
    C -->|Alumno| D["3. Operar y guardar"]
    D --> G["4. Devolver Éxito"]
    style A fill:#2196F3,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#607D8B,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#f44336,color:#fff
    style G fill:#4CAF50,color:#fff
```

Por último, el consumidor. Aquí es donde la exhaustividad cobra todo su sentido: el *switch expression* cubre `Exito` y `Error` **sin brazo `default`**, y si mañana añades un caso a la unión, este código deja de compilar con **CS8509**.

```csharp
using AlumnosCrud.Factories;
using AlumnosCrud.Models;
using AlumnosCrud.Repositories;
using AlumnosCrud.Services;
using AlumnosCrud.Validators;

// ============================================================
// CRUD de alumnado — Versión B (Result)
// ============================================================

Console.OutputEncoding = System.Text.Encoding.UTF8;
Console.WriteLine("=== Gestión de alumnado (versión B) ===\n");

var repository = new AlumnosRepositoryMemoria();
foreach (var alumno in AlumnoFactory.DemoData())
    repository.Save(alumno);

var servicio = new AlumnosService(repository, new AlumnoValidator());

Console.Write("ID del alumno a buscar: ");
var idStr = Console.ReadLine()?.Trim() ?? "0";

Resultado resultado = servicio.GetAlumnoById(int.Parse(idStr));

// switch exhaustivo SIN default: si la unión gana un caso nuevo, no compila (CS8509)
string texto = resultado switch
{
    Exito { Alumno: { } alumno } => FormatearAlumno(alumno),
    Exito exito => exito.Mensaje,
    Error error => $"❌ [{error.Codigo}] {error.Mensaje}",
};

Console.WriteLine(texto);

static string FormatearAlumno(Alumno alumno) =>
    $"👤 ID: {alumno.Id}\n💳 DNI: {alumno.Dni}\n📝 Nombre: {alumno.NombreCompleto}\n💯 Nota: {alumno.Nota:F2}";
```

Y en el menú de actualización necesitas el alumno del éxito para construir el registro nuevo; se saca con *pattern matching* y el resultado se vuelve a pasar por el mismo `switch` exhaustivo:

```csharp
// Fragmento dentro de la opción «Actualizar» del menú
Resultado resultado = servicio.GetAlumnoByDni(dni);

if (resultado is Exito { Alumno: { } alumnoAntiguo })
{
    // Pedimos los cambios y construimos el registro propuesto con `with`
    var alumnoNuevo = alumnoAntiguo with { Nota = 7.25 };
    resultado = servicio.UpdateAlumno(alumnoNuevo);
}

// Mismo switch exhaustivo SIN default: si es un Error, ya viene con su código
Console.WriteLine(resultado switch
{
    Exito { Alumno: { } alumno } => FormatearAlumno(alumno),
    Exito exito => exito.Mensaje,
    Error error => $"❌ [{error.Codigo}] {error.Mensaje}",
});
```

> 📝 **Nota — el precio de no tener genéricos:** `Exito` lleva un campo opcional `Alumno` porque, sin `Result<T>`, **no hay dónde meter el dato** que la operación de lectura debe devolver. Es un `Result<Alumno>` hecho a mano y sin genéricos: en la unidad siguiente lo haremos bien con `Resultado<Alumno>`, y el repositorio podrá devolver dato y error a la vez.

> 📝 **Nota — qué se queda igual:** El repositorio y el validador **no se tocan** entre la versión A y la B. Esa es la lección: las capas de abajo hablan de datos, y cada versión decide si traduce esos datos a una excepción o los propaga como `Resultado`.

> ⚠️ **Advertencia:** No pongas un `default:` (o un brazo `catch`) «por si acaso». Matas la exhaustividad y conviertes un error de compilación en un fallo silencioso en producción.

> 💡 **Truco:** Borra el brazo `Exito exito` del *switch* y vuelve a compilar: recibirás **CS8509**. Es el mismo aviso que recibirías si añadieras un cuarto caso a la unión sin actualizar los consumidores.

📌 **Ejemplo real:** Cuando haces un trámite en la app de tu banco o en el portal de matriculación y hay un problema, la API **te devuelve códigos** como `ALUMNO_NO_ENCONTRADO` o `NOTA_INVALIDA`, no una excepción cruda. El sistema modela sus errores como **datos** porque son respuestas previstas que tiene que procesar a diario.

## Fase 6 — Comparación y tests

**Objetivos:**

- Contrastar las dos versiones en una tabla: firma, compilador y control de flujo.
- Montar un proyecto de tests NUnit + FluentAssertions sobre el repositorio en memoria.
- Afirmar sobre **`error.Codigo`**, nunca sobre el texto del mensaje.

**Requisitos:**

- Tabla comparativa con, al menos: firma del método, papel del compilador, control de flujo y coste.
- Proyecto `AlumnosCrudResult.Test` con `NUnit`, `NUnit3TestAdapter`, `NUnit.Analyzers`, `Microsoft.NET.Test.Sdk` y `FluentAssertions`, referenciando al proyecto B y añadido al `.slnx`.
- Un test que busque un id inexistente y verifique que el código de error es `ALUMNO_NO_ENCONTRADO`.

La comparación directa es el corazón de la práctica. Léela con calma: es lo que te llevas al examen.

| Aspecto | Versión A (excepciones) | Versión B (`Result`) |
| :--- | :--- | :--- |
| **Firma de `GetAlumnoById`** | `Alumno GetAlumnoById(int id)` | `Resultado GetAlumnoById(int id)` |
| **Firma de `DeleteAlumno`** | `Alumno DeleteAlumno(int id)` | `Resultado DeleteAlumno(int id)` |
| **«No existe»** | `throw new AlumnoNoEncontradoException(...)` | `return new Error("ALUMNO_NO_ENCONTRADO", ...)` |
| **Datos inválidos** | `throw new ValidacionException(...)` | `return error` (tal cual lo devuelve el validador) |
| **Compilador** | No obliga a capturar nada; todo es tiempo de ejecución | Obliga a tratar todos los casos (CS8509) |
| **Control de flujo** | Salta por la pila hasta el `catch` | Valor devuelto; flujo lineal y legible |
| **Cada llamante** | Repite `try`/`catch` por cada tipo de error | Recibe un dato y lo trata con un `switch` |
| **Coste** | Caro: captura de pila y construcción del error | Un `switch` sobre un valor |
| **¿Qué modela?** | Lo excepcional: fallos que impiden continuar | Desenlaces de negocio que el dominio contempla |

Los dos caminos, en un solo esquema:

```mermaid
graph TD
    A[Petición al servicio] --> B{"¿Cómo se comunica el error?"}
    B -->|Versión A| C[throw excepción personalizada]
    C --> D[Salta por la pila]
    D --> E[catch en el menú]
    B -->|Versión B| G[return Error con código]
    G --> H[switch exhaustivo sin default]
    E --> F[Muestra el error al usuario]
    H --> F
    style A fill:#2196F3,color:#fff
    style B fill:#607D8B,color:#fff
    style C fill:#f44336,color:#fff
    style D fill:#f44336,color:#fff
    style E fill:#FF9800,color:#fff
    style G fill:#4CAF50,color:#fff
    style H fill:#4CAF50,color:#fff
    style F fill:#9C27B0,color:#fff
```

> 💡 **Consejo:** Para el examen, la regla en una frase: **excepción = excepcional; `Result` = todo desenlace que el dominio contempla**. Si dudas, pregúntate «¿esto lo espero a diario en producción?»; si la respuesta es sí, no es una excepción.

Ahora el test. Montas el escenario con el **repositorio en memoria** (ni una línea de base de datos), llamas al servicio y afirmas sobre el **código**: si mañana cambias el mensaje para el usuario, el test no se rompe.

```csharp
using AlumnosCrud.Models;
using AlumnosCrud.Repositories;
using AlumnosCrud.Services;
using AlumnosCrud.Validators;
using FluentAssertions;
using NUnit.Framework;

namespace AlumnosCrudResult.Test.Services;

/// <summary>
///     Tests del servicio con Result usando el repositorio en memoria.
/// </summary>
[TestFixture]
public class AlumnosServiceTests
{
    [Test]
    public void GetAlumnoById_IdInexistente_RetornaErrorAlumnoNoEncontrado()
    {
        // Arrange: repositorio EN MEMORIA, arranca vacío (el seed lo hace Program.cs)
        var repository = new AlumnosRepositoryMemoria();
        var servicio = new AlumnosService(repository, new AlumnoValidator());

        // Act
        Resultado resultado = servicio.GetAlumnoById(999);

        // Assert: no miramos textos, miramos el CÓDIGO de error
        if (resultado is Error error)
        {
            error.Codigo.Should().Be("ALUMNO_NO_ENCONTRADO");
        }
        else
        {
            Assert.Fail("Se esperaba un Error, pero llegó un Exito.");
        }
    }
}
```

Ejecútalo con `dotnet test` desde la carpeta de la solución. Si el test falla, revisa primero dos cosas: que el repositorio arranque **vacío** (el seed vive en `Program.cs`) y que el servicio traduzca **todas** las búsquedas fallidas al mismo código.

> 📝 **Nota:** El patrón `if (resultado is Error error) { ... } else { Assert.Fail(...) }` es el que usamos en el punto 10.6: recorre la unión sin necesidad de `switch` y permite afirmar con FluentAssertions sobre `error.Codigo`.

## Ampliación opcional (bonus)

Estas tres ampliaciones son opcionales y ninguna cambia el diseño de las fases anteriores: todas se apoyan en `IAlumnosRepository`, que es justo lo que exige el DIP.

- **Persistencia en JSON:** crea `AlumnosRepositoryJson : IAlumnosRepository` que guarde y cargue con `System.Text.Json` en `data/alumnos.json`. El servicio **ni se entera**: solo cambia el objeto que se inyecta en el constructor. Aprovecha para comprobar que el mismo test en verde sigue en verde con la implementación nueva.
- **Listado ordenado:** recupera del ejemplo de la UD04 el enum `TipoOrdenamiento` y el método `OrdenarVectorAlumnos` (burbuja: DNI ascendente y nota descendente) y añádelo a `GetAlumnos(TipoOrdenamiento ordenamiento)` en **las dos versiones**.
- **Búsqueda parcial por nombre:** añade `GetByNombreParcial(string texto)` al repositorio (comparación con `StringComparison.OrdinalIgnoreCase`) y, en la versión B, devuélvelo como `Resultado`: `Exito` con los alumnos que coinciden o `Error("SIN_COINCIDENCIAS", ...)` si no hay ninguno.

> 📝 **Nota:** El ejemplo de la UD04 traía además `GenerarInforme()` (aprobados, suspensos y nota media) con la constante `Configuracion.NotaAprobado`. Queda fuera del núcleo de esta práctica porque es una operación **sin desenlace de error**: calcula y devuelve, igual que `GetAlumnos()`.

> 💡 **Consejo:** Si quieres llevar el ejercicio más lejos, añade Serilog como en el ejemplo de la UD04 y registra cada operación y cada `Error.Codigo`: verás en los trazas la diferencia de coste entre construir una excepción y devolver un valor.

## Criterios de evaluación

| Criterio | Qué se espera |
| :--- | :--- |
| **Modelo** | `Alumno` es un `record` con `required` en `Dni` y `NombreCompleto`, `Id` con `init`; `AlumnoFactory` siembra los tres alumnos del ejemplo |
| **Contrato** | `IAlumnosRepository` con `GetAll`, `GetById`, `Save`, `Update` y `Delete`; `GetById`, `Update` y `Delete` devuelven `Alumno?` |
| **Repositorio en memoria** | Arranca vacío, genera ids correlativos y devuelve `null` cuando no hay coincidencia |
| **Validador** | Devuelve `Resultado` con los códigos `DNI_VACIO`, `DNI_INVALIDO`, `NOMBRE_VACIO`, `NOMBRE_LONGITUD`, `NOMBRE_CARACTERES` y `NOTA_INVALIDA` |
| **Versión A** | Excepciones personalizadas, servicio con primary constructor y consola con `try`/`catch` que distingue cada una |
| **Versión B** | El mismo servicio devuelve `Resultado`; **cada** `null` del repositorio se traduce en un `Error` con código |
| **Consumidor** | `switch` (o *switch expression*) sin `default`; si borras un caso, el compilador debe quejarse con CS8509 |
| **Tests** | Proyecto NUnit + FluentAssertions con el repositorio en memoria, afirmando sobre `error.Codigo` |
| **Estilo** | C# 15 con `Nullable` estricto, XMLDoc en clases y métodos públicos, primary constructors con DI, **sin genéricos propios** |

> ⚠️ **Advertencia:** Penalizan especialmente tres cosas: usar `!` para callar al compilador en lugar de manejar el `null`, meter un `default:` en el *switch* para «cubrir» el caso que falta, y que el servicio devuelva `null` o lance excepciones por errores que el dominio contempla.

## Buenas prácticas

- [ ] Pedir siempre la interfaz `IAlumnosRepository` en el constructor (DIP), nunca la clase concreta
- [ ] Convertir cada `null` del repositorio en un `Error` con código **en la capa que lo detecta** (el servicio)
- [ ] Declarar los códigos de error en el validador: es quien conoce las reglas del dominio
- [ ] Escribir el `switch` sin brazo `default` para conservar la exhaustividad (CS8509)
- [ ] Afirmar en los tests sobre `error.Codigo`, nunca sobre el texto del mensaje
- [ ] Reservar las excepciones para lo que el llamante **no puede manejar razonablemente** (infraestructura y bugs)
- [ ] Documentar con XMLDoc y mantener `Nullable` estricto sin apagarlo con `!`
- [ ] Programar en este orden: análisis y algoritmo en papel, diseño de flujos y solo después la codificación
