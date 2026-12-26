- [Práctica 6: Repositorio de alumnos (CRUD) con dos versiones](#práctica-6-repositorio-de-alumnos-crud-con-dos-versiones)
  - [Fase 1 — El modelo: una jerarquía de alumnos](#fase-1--el-modelo-una-jerarquía-de-alumnos)
  - [Fase 2 — El repositorio con acordeón, tras una interfaz](#fase-2--el-repositorio-con-acordeón-tras-una-interfaz)
  - [Fase 3 — El validador con `Resultado`](#fase-3--el-validador-con-resultado)
  - [Fase 4 — Versión A: excepciones](#fase-4--versión-a-excepciones)
  - [Fase 5 — Versión B: `Result`](#fase-5--versión-b-result)
  - [Fase 6 — Tests](#fase-6--tests)
  - [Ampliación opcional](#ampliación-opcional)
  - [Criterios de evaluación](#criterios-de-evaluación)
  - [Buenas prácticas](#buenas-prácticas)



# Práctica 6: Repositorio de alumnos (CRUD) con dos versiones

En la UD04 montaste el CRUD de alumnado del ejemplo `18-RepositorioAlumnado`: un repositorio con array y acordeón, un servicio con primary constructor y un validador que **lanzaba excepciones**. En esta práctica vas a **partir de ese trabajo y refactorizarlo** hasta convertirlo en un sistema con jerarquía de tipos, patrón repositorio tras interfaz y **dos formas de comunicar los errores**: excepciones (versión A) y `Result` (versión B), para compararlas cara a cara.

No hace falta que empieces de cero: copia tu ejemplo de la UD04 y ve transformándolo fase a fase. Lo que no reutilices, lo escribirás nuevo aquí.

📌 **Ejemplo real:** El portal de matriculación de un centro distingue al **alumno ordinario** (matriculado en un IES, con centro y curso) del **alumno libre** (se examina en una sede, con fecha de examen). Si el DNI no existe, el sistema tiene que responder «no encontrado»… y eso pasa **varias veces al día** con usuarios reales tecleando mal. No es un fallo del servidor: es un desenlace previsto. ¿Excepción o resultado? Esa es la pregunta de esta práctica.

> 💡 **Consejo:** Antes de escribir ni una línea, dibuja en papel dos cosas: (1) la jerarquía `Alumno` con sus dos tipos y qué datos lleva cada uno, y (2) el flujo de cada operación (**validar → consultar → operar → devolver**) marcando en rojo dónde puede fallar. Si no sabes dónde puede fallar, no puedes elegir entre excepción y `Result`.

> 📝 **Nota:** Esta práctica usa **C# 15** (`union`, y si te animas, `closed`): necesitas `TargetFramework` `net11.0` y `LangVersion` `15` en el `.csproj`, junto con la gestión estricta de nulos (`Nullable` `enable`) y `TreatWarningsAsErrors` `true`. **Sin genéricos propios**: `Result<T>` llega en la UD06.

## Fase 1 — El modelo: una jerarquía de alumnos

**Objetivos:**

- Convertir el `record Alumno` de la UD04 en una **clase base abstracta** con dos tipos concretos `sealed`.
- Entrenar el «tipo Mayor»: el programa trabaja con `Alumno` y el objeto real es uno u otro.
- Obligar al compilador a tratar los dos casos: `switch` **sin `default`**.

**Requisitos:**

- `Alumno` pasa a ser **abstracto**: conserva `Id` (`init`, lo pone el repositorio), `Dni` y `NombreCompleto` (`required`) y `Nota`.
- **`AlumnoOrdinario : Alumno`** (`sealed`) añade: `Centro` (el IES donde está matriculado) y `Curso` (1.º / 2.º).
- **`AlumnoLibre : Alumno`** (`sealed`) añade: `Sede` (dónde se examina) y `FechaExamen` (debe ser **posterior a hoy**).
- `AlumnoFactory.DemoData()` devuelve una mezcla de los dos tipos (por ejemplo, 2 ordinarios y 1 libre).
- El menú de **Añadir** pregunta primero el tipo (`1. Ordinario` / `2. Libre`) y después pide los datos que correspondan.
- **Listar e imprimir** deben decidir el formato con un `switch` sobre `Alumno` **sin brazo `default`**: si mañana añades un tercer tipo, el compilador tiene que quejarse (CS8509).

Esta es la jerarquía que vas a montar: una base abstracta que no se instancia y dos subclases `sealed` que sí. Fíjate en que cada subclase añade **sus propios datos**, y que el programa seguirá hablando con el tipo Mayor (`Alumno`) hasta que necesite abrir la jerarquía.

```mermaid
classDiagram
    class Alumno {
        <<abstract>>
        +int Id
        +string Dni
        +string NombreCompleto
        +double Nota
    }

    class AlumnoOrdinario {
        +string Centro
        +string Curso
    }

    class AlumnoLibre {
        +string Sede
        +DateTime FechaExamen
    }

    Alumno <|-- AlumnoOrdinario : es un
    Alumno <|-- AlumnoLibre : es un
```

La base es esta (las dos subclases las declaras tú, con `sealed`):

```csharp
namespace AlumnosCrud.Models;

/// <summary>Alumno: tipo Mayor de la jerarquía. No se instancia: solo sus subclases.</summary>
public abstract record Alumno
{
    public int Id { get; init; } = 0;
    public required string Dni { get; init; }
    public required string NombreCompleto { get; init; }
    public double Nota { get; init; }
}
```

> 📝 **Nota — por qué `abstract`:** un alumno «a secas» no existe en el centro: siempre es ordinario o libre. La base abstracta obliga a elegir tipo al crear y, además, hace que un `switch` sobre `Alumno` sea **exhaustivo** por compilador, porque las subclases son `sealed`.

> 💡 **Truco:** Los `record` conservan el tipo real con `with`: si haces `alumno with { Nota = 9 }` donde `alumno` es de tipo `Alumno` pero el objeto es un `AlumnoLibre`, **el resultado sigue siendo un `AlumnoLibre`** y no pierdes `Sede` ni `FechaExamen`.

## Fase 2 — El repositorio con acordeón, tras una interfaz

**Objetivos:**

- Sustituir el Singleton de la UD04 por una **interfaz** con inyección de dependencias (DIP).
- Conservar el **acordeón** de la UD03/UD04: `Alumno?[]` que crece y encoge.
- Almacenar el **tipo Mayor**: el vector es de `Alumno`, los objetos son de sus subclases.

**Requisitos:**

- Interfaz `IAlumnosRepository` con las operaciones de siempre: `GetAll`, `GetById`, `Save`, `Update`, `Delete` y `TotalAlumnos`.
- `GetById`, `Update` y `Delete` devuelven **`Alumno?`**: `null` = «no hay coincidencia».
- Implementación con **`Alumno?[]`** y `Configuracion` (la de la UD04): `TamanoInicial = 10`, `IncrementoTamano = 10`, **`PorcentajeExpansion = 80`**, `PorcentajeReduccion = 50`.
- **Expandir** cuando el uso llegue al 80 %; **reducir** por debajo del 50 %, **compactando antes** (el `Array.Resize` no quita los `null`).
- **Borrado lógico** (se anula la posición) y `GetAll()` devolviendo un vector **compacto**, sin huecos.
- Ids correlativos con `with` (el `record` es inmutable).
- Fuera `GetInstance()`: el repositorio se crea una vez y se **inyecta**.

La interfaz y los dos puntos donde el ejemplo de la UD04 venían mal (ya corregidos aquí; **no los copies mal de allí**):

```csharp
public interface IAlumnosRepository
{
    Alumno[] GetAll();                 // compacto, sin nulls
    Alumno? GetById(int id);
    Alumno Save(Alumno alumno);        // devuelve el alumno con el id asignado
    Alumno? Update(Alumno alumno);
    Alumno? Delete(int id);            // devuelve el alumno eliminado
    int TotalAlumnos { get; }
}
```

```csharp
// 1) Umbral de expansión: el PORCENTAJE de uso, no el incremento de tamaño
var porcentajeUso = TotalAlumnos * 100 / _listado.Length;
if (porcentajeUso >= Configuracion.PorcentajeExpansion)
    Array.Resize(ref _listado, _listado.Length + Configuracion.IncrementoTamano);
```

```csharp
// 2) Delete: guarda el alumno ANTES de anular la posición
var eliminado = _listado[i];
_listado[i] = null;          // borrado lógico
TotalAlumnos--;
ReducirSiNecesario();
return eliminado;            // si no, devolverías siempre null
```

> 📝 **Nota:** En el ejemplo de la UD04 la expansión se comparaba contra `IncrementoTamano` (10) en vez de `PorcentajeExpansion` (80), y `Delete` devolvía la posición ya anulada. Por eso allí el acordeón se disparaba con el primer alumno y **ningún borrado funcionaba**. Los dos fragmentos de arriba ya vienen corregidos.

**Pistas:** reutiliza `ObtenerVectorCompacto`, `RedimensionarSiNecesario` y `ReducirSiNecesario` de tu ejemplo; la regla del acordeón la estudiaste en la UD03 (crear → copiar → reasignar). El repositorio no recibe dependencias por constructor, así que **no** lleva primary constructor.

## Fase 3 — El validador con `Resultado`

**Objetivos:**

- Reutilizar tu **validador de DNI real** de la UD03 (formato con regex + letra de control con `numero % 23`).
- Añadir las reglas propias de cada tipo de la jerarquía.
- Pasar de `throw` a **devolver** los errores como datos.

**Requisitos:**

- `Resultado Validate(Alumno alumno)` sin ningún `throw` por lo esperado.
- Se conservan las reglas y constantes de la UD04: nombre entre 3 y 100 caracteres con su regex, nota entre 0 y 10, y `ValidarDniCompleto` con `out char letraEsperada` (ese `out` ahora **aporta**: el mensaje de error puede decirte qué letra debía llevar).
- Reglas nuevas por tipo: si es `AlumnoLibre`, `Sede` no puede estar vacía (`SEDE_OBLIGATORIA`) y `FechaExamen` debe ser futura (`FECHA_INVALIDA`); si es `AlumnoOrdinario`, `Centro` no puede estar vacío (`CENTRO_VACIO`).
- Los códigos, uno por regla, en la tabla de abajo.

Para eso necesitas un tipo que transporte el resultado: la variante simple del punto 9, sin genéricos.

```csharp
namespace AlumnosCrud.Models;

// El éxito puede llevar el alumno (las lecturas lo necesitan); sin genéricos
// no hay dónde meterlo mejor: en la UD06 será Resultado<Alumno>
public record class Exito(string Mensaje, Alumno? Alumno = null);
public record class Error(string Codigo, string Mensaje);

// Un Resultado ES un Exito O un Error, nunca otra cosa
public union Resultado(Exito, Error);
```

| Código | Regla rota | Quién lo devuelve |
| :--- | :--- | :--- |
| `DNI_VACIO` / `DNI_INVALIDO` | Formato o letra de control del DNI | Validador |
| `NOMBRE_VACIO` / `NOMBRE_LONGITUD` / `NOMBRE_CARACTERES` | Reglas del nombre completo | Validador |
| `NOTA_INVALIDA` | Nota fuera de 0-10 | Validador |
| `CENTRO_VACIO` | `AlumnoOrdinario` sin centro | Validador |
| `SEDE_OBLIGATORIA` / `FECHA_INVALIDA` | `AlumnoLibre` sin sede o con fecha pasada | Validador |
| `ALUMNO_NO_ENCONTRADO` | El repositorio devolvió `null` | Servicio (Fase 4/5) |
| `ALUMNO_DUPLICADO` | Ya existe un alumno con ese DNI | Servicio (Fase 4/5) |

> 💡 **Consejo:** Memoriza el catálogo: son el vocabulario de errores de tu dominio. Si mañana añades una regla («el DNI no se repite»), el código nuevo se declara **aquí**, en el validador, que es quien conoce las reglas.

## Fase 4 — Versión A: excepciones

**Objetivos:**

- Reconstruir sobre la interfaz el servicio de la UD04, ahora con la jerarquía y el validador que ya no lanza.
- Practicar el `try/catch` por tipo en el menú y ver qué cuesta mantenerlo.

**Requisitos:**

- `AlumnosService(IAlumnosRepository repository, AlumnoValidator validador)` con **primary constructor**.
- Operaciones: `GetAlumnos`, `GetAlumnoById`, `GetAlumnoByDni`, `SaveAlumno`, `UpdateAlumno`, `DeleteAlumno`.
- Excepciones personalizadas: `AlumnoNoEncontradoException`, `ValidacionException` (lleva el `Codigo`) y `DniDuplicadoException`.
- El validador ya **no lanza**: el servicio **traduce** su `Error` a `ValidacionException`; el `null` del repositorio se convierte en `AlumnoNoEncontradoException`.
- El menú distingue cada excepción con su propio `catch`, reutilizando `OpcionMenu`, `LeerCadenaValidada`, `LeerNotaValida` y `PedirConfirmacion` de tu ejemplo.

La traducción es literalmente una línea — es el puente entre los dos mundos:

```csharp
if (validador.Validate(alumno) is Error error)
    throw new ValidacionException(error.Codigo, error.Mensaje);
```

## Fase 5 — Versión B: `Result`

**Objetivos:**

- Reescribir **el mismo** servicio para que devuelva `Resultado`.
- Traducir cada `null` del repositorio en un `Error` con código.
- Consumir resultados **y** jerarquía con dos `switch` exhaustivos, sin `default`.

**Requisitos:**

- Copia del proyecto a `AlumnosCrudResult` y registro en el `.slnx` (los dos conviven en la solución).
- Todas las operaciones que pueden fallar devuelven `Resultado`; **el listado no falla**: `GetAlumnos()` sigue devolviendo `Alumno[]`, porque una lista vacía no es un error.
- `null` → `Error("ALUMNO_NO_ENCONTRADO", …)`; DNI repetido → `Error("ALUMNO_DUPLICADO", …)`; el `Error` del validador se propaga tal cual.
- El consumidor usa `switch` **sin brazo `default`**: uno sobre `Resultado` para pintar el resultado y otro sobre `Alumno` para pintar los datos de cada tipo.
- Nada de genéricos propios.

```csharp
public class AlumnosService(IAlumnosRepository repository, AlumnoValidator validador)
{
    public Resultado GetAlumnoById(int id)
    {
        var alumno = repository.GetById(id);
        if (alumno is null)
            return new Error("ALUMNO_NO_ENCONTRADO", $"No existe ningún alumno con ID {id}.");

        return new Exito("Alumno encontrado.", alumno);
    }

    // … SaveAlumno, UpdateAlumno y DeleteAlumno con el mismo guion:
    // validar → consultar → operar → devolver, con early returns
}
```

```csharp
// Consumidor: exhaustividad sobre el resultado… y sobre la jerarquía
string texto = resultado switch
{
    Exito { Alumno: { } alumno } => FormatearAlumno(alumno),
    Exito exito => exito.Mensaje,
    Error error => $"❌ [{error.Codigo}] {error.Mensaje}",
    // Sin default: si mañana añades un caso, CS8509
};

// Y para pintar al alumno, otro switch sin default sobre la jerarquía
string datos = alumno switch
{
    AlumnoLibre libre => $"Libre · {libre.Sede} · examen {libre.FechaExamen:dd/MM/yyyy}",
    AlumnoOrdinario ord => $"Ordinario · {ord.Centro} · {ord.Curso}",
    // Sin default: faltan tipos y el compilador se queja
};
```

| Aspecto | Versión A (excepciones) | Versión B (`Result`) |
| :--- | :--- | :--- |
| **Firma de `GetAlumnoById`** | `Alumno GetAlumnoById(int id)` | `Resultado GetAlumnoById(int id)` |
| **«No existe»** | `throw new AlumnoNoEncontradoException(…)` | `return new Error("ALUMNO_NO_ENCONTRADO", …)` |
| **Datos inválidos** | `throw new ValidacionException(codigo, …)` | `return error` (tal cual el validador) |
| **Compilador** | No obliga a capturar nada | Obliga a tratar todos los casos (CS8509) |
| **Cada llamante** | Repite `try/catch` por cada tipo | Recibe un dato y lo trata con un `switch` |
| **¿Qué modela?** | Lo excepcional | Desenlaces que el dominio contempla |

> 📝 **Nota — el precio de no tener genéricos:** `Exito` lleva un campo opcional `Alumno` porque, sin `Result<T>`, no hay dónde meter el dato de las lecturas. Es un `Resultado<Alumno>` hecho a mano; en la UD06 lo haremos bien.

## Fase 6 — Tests

**Objetivos:**

- Montar `AlumnosCrudResult.Test` con **NUnit + FluentAssertions**.
- Afirmar sobre **`error.Codigo`**, nunca sobre el texto del mensaje.

**Requisitos:**

- El repositorio en memoria **arranca vacío**: el seed de `AlumnoFactory` se mueve a `Program.cs` para que los tests sean deterministas.
- Un test por cada código del catálogo, con el patrón `Metodo_Condicion_ResultadoEsperado` y secciones AAA comentadas. Como mínimo:
  - `GetAlumnoById_IdInexistente_RetornaErrorAlumnoNoEncontrado`
  - `SaveAlumno_DniRepetido_RetornaErrorAlumnoDuplicado`
  - `Validar_LibreSinSede_RetornaErrorSedeObligatoria`
  - `Validar_DniConLetraIncorrecta_RetornaErrorDniInvalido`
  - `DeleteAlumno_IdInexistente_RetornaErrorAlumnoNoEncontrado`
  - `GetAlumnos_SinDatos_DevuelveVectorVacio` (el listado **no** devuelve error)

```csharp
// Assert: no miramos textos, miramos el CÓDIGO de error
if (resultado is Error error)
    error.Codigo.Should().Be("ALUMNO_NO_ENCONTRADO");
else
    Assert.Fail("Se esperaba un Error, pero llegó un Exito.");
```

## Ampliación opcional

Ninguna de estas ampliaciones toca el diseño de las fases anteriores: eso es justo lo que aporta la arquitectura por capas.

- **Cerrar la jerarquía de verdad:** cambia `abstract` por **`closed`** (C# 15) en `Alumno` y comprueba que sigue sin instanciarse y que el `switch` sigue exigiendo los dos casos.
- **Serilog:** trazas en repositorio y servicio, y loguea cada `Error.Codigo` como hace tu ejemplo de la UD04.
- **Informe completo:** `GenerarInforme` con `Configuracion.NotaAprobado`, los porcentajes, la **ordenación por burbuja** (DNI ascendente, nota descendente) y el desglose ordinarios / libres.
- **NIE y pasaporte:** amplía `ValidarDniCompleto` para aceptar también NIE (`X7234567L`) y pasaporte, como viste en la UD03.
- **Acordeón a medida:** haz configurables `PorcentajeExpansion` y `PorcentajeReduccion` y comprueba en qué momento crece y encoge el vector.
- **Comparación con `List<Alumno>`:** reimplementa el repositorio con `List<T>` y explica, con números, qué gana y qué pierde el acordeón (y por qué la UD07 te lo va a dar hecho).

## Criterios de evaluación

| Criterio | Qué se espera |
| :--- | :--- |
| **Modelo** | `Alumno` abstracto con `Id init` y `required`; `AlumnoOrdinario` y `AlumnoLibre` `sealed` con sus campos; factory con mezcla de tipos |
| **Jerarquía en el uso** | Menú que pregunta el tipo; listado e impresión con `switch` sin `default` (CS8509 si falta un tipo) |
| **Contrato** | `IAlumnosRepository` con las seis operaciones; `GetById`, `Update` y `Delete` devuelven `Alumno?` |
| **Repositorio** | `Alumno?[]` con acordeón: expansión al 80 %, reducción al 50 % con compactación, borrado lógico, `GetAll` compacto, ids con `with` |
| **Validador** | `Resultado Validate(Alumno)` sin `throw`; reutiliza el DNI con letra de control; cubre `CENTRO_VACIO`, `SEDE_OBLIGATORIA` y `FECHA_INVALIDA` |
| **Versión A** | Excepciones personalizadas, servicio con primary constructor y menú con `try/catch` por tipo |
| **Versión B** | El mismo servicio devuelve `Resultado`; cada `null` se traduce en `Error` con código; consumidor con `switch` sin `default` |
| **Tests** | NUnit + FluentAssertions con repositorio en memoria vacío, afirmando sobre `error.Codigo` |
| **Estilo** | C# 15 (`net11.0`, `LangVersion` 15), `Nullable` estricto, XMLDoc, primary constructors con DI, **sin genéricos propios** |

> ⚠️ **Advertencia:** Penalizan especialmente tres cosas: usar `!` para callar al compilador en lugar de manejar el `null`, meter un `default:` en cualquier `switch` para «cubrir» el caso que falta, y que el servicio devuelva `null` o lance excepciones por errores que el dominio contempla.

## Buenas prácticas

- [ ] Empezar por el papel: jerarquía, flujos y catálogo de códigos de error antes que el IDE
- [ ] Pedir siempre la interfaz (`IAlumnosRepository`) en el constructor (DIP), nunca la clase concreta
- [ ] Trabajar con el **tipo Mayor** (`Alumno`) y abrir la jerarquía solo cuando haga falta (con `switch`, no con `if` sueltos)
- [ ] Convertir cada `null` del repositorio en un `Error` con código **en la capa que lo detecta**
- [ ] Reutilizar lo que ya sabes: acordeón de la UD03, validador de DNI de la UD03, menús de la UD04
- [ ] Escribir los `switch` sin brazo `default` para conservar la exhaustividad (CS8509)
- [ ] Afirmar en los tests sobre `error.Codigo`, nunca sobre el texto del mensaje
- [ ] Reservar las excepciones para lo que el llamante **no puede manejar razonablemente**
