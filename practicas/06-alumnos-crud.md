- [Práctica 6: Repositorio de alumnos (CRUD) con dos versiones](#práctica-6-repositorio-de-alumnos-crud-con-dos-versiones)
  - [Fase 1 — El modelo: una jerarquía de alumnos](#fase-1--el-modelo-una-jerarquía-de-alumnos)
  - [Fase 2 — El repositorio con acordeón, tras una interfaz](#fase-2--el-repositorio-con-acordeón-tras-una-interfaz)
  - [Fase 3 — El validador con `Result`](#fase-3--el-validador-con-result)
  - [Fase 4 — Versión A: excepciones](#fase-4--versión-a-excepciones)
  - [Fase 5 — Versión B: `Result`](#fase-5--versión-b-result)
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

- `Alumno` pasa a ser **`closed`** (C# 15: implícitamente abstracto, no se instancia y la jerarquía queda cerrada para fuera del ensamblado): conserva `Id` (`init`, lo pone el repositorio), `Dni` y `NombreCompleto` (`required`) y `Nota`.
- **`AlumnoOrdinario : Alumno`** (`sealed`) añade: `Centro` (el IES donde está matriculado) y `Curso` (1.º / 2.º).
- **`AlumnoLibre : Alumno`** (`sealed`) añade: `Sede` (dónde se examina) y `FechaExamen` (debe ser **posterior a hoy**).
- `AlumnoFactory.DemoData()` devuelve una mezcla de los dos tipos (por ejemplo, 2 ordinarios y 1 libre).
- El menú de **Añadir** pregunta primero el tipo (`1. Ordinario` / `2. Libre`) y después pide los datos que correspondan.
- **Listar e imprimir** deben decidir el formato con un `switch` sobre `Alumno` **sin brazo `default`**: si mañana añades un tercer tipo, el compilador tiene que quejarse (CS8509). ⚠️ Ojo: eso **solo** funciona con `closed` — un `abstract` a secas no lo demuestra, porque cualquier otro ensamblado podría añadir subclases (pruébalo).

Esta es la jerarquía que vas a montar: una base abstracta que no se instancia y dos subclases `sealed` que sí. Fíjate en que cada subclase añade **sus propios datos**, y que el programa seguirá hablando con el tipo Mayor (`Alumno`) hasta que necesite abrir la jerarquía.

```mermaid
classDiagram
    class Alumno {
        <<closed>>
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

Lo que tienes que declarar, en una frase: la base `Alumno` es un **`record closed`** (C# 15) con `Id` (`init`, con valor por defecto 0), `Dni` y `NombreCompleto` (ambos `required`) y `Nota` (con 0 por defecto); después vienen `AlumnoOrdinario` y `AlumnoLibre`, cada uno **`sealed`** y con sus propios campos.

> 📝 **Nota — por qué `closed`:** un alumno «a secas» no existe en el centro: siempre es ordinario o libre. La base `closed` obliga a elegir tipo al crear **y**, además, hace que un `switch` sobre `Alumno` sea **exhaustivo** por compilador (CS8509 si falta un brazo), porque el conjunto de tipos queda cerrado en tu ensamblado. Con un `abstract` a secas eso no ocurre: el compilador no puede garantizar que no existan más subclases.

> 💡 **Truco:** Los `record` conservan el tipo real con `with`: si haces `alumno with { Nota = 9 }` donde `alumno` es de tipo `Alumno` pero el objeto es un `AlumnoLibre`, **el resultado sigue siendo un `AlumnoLibre`** y no pierdes `Sede` ni `FechaExamen`.

## Fase 2 — El repositorio con acordeón, tras una interfaz

**Objetivos:**

- Sustituir el Singleton de la UD04 por una **interfaz** con inyección de dependencias (DIP).
- Conservar el **acordeón** de la UD03/UD04: `Alumno?[]` que crece y encoge.
- Almacenar el **tipo Mayor**: el vector es de `Alumno`, los objetos son de sus subclases.

**Requisitos:**

- Interfaz `IAlumnosRepository` con las operaciones de siempre: `GetAll`, `GetById`, `Save`, `Update`, `Delete` y `TotalAlumnos`.
- `GetById`, `Update` y `Delete` devuelven **`Alumno?`**: `null` = «no hay coincidencia».
- `Update` recibe la **id aparte** (`Update(int id, Alumno alumno)`): si no coincide con la del objeto, `ArgumentException`.
- Implementación con **`Alumno?[]`** y `Configuracion` (la de la UD04): `TamanoInicial = 10`, `IncrementoTamano = 10`, **`PorcentajeExpansion = 80`**, `PorcentajeReduccion = 50`.
- **Expandir** cuando el uso llegue al 80 %; **reducir** por debajo del 50 %, **compactando antes** (el `Array.Resize` no quita los `null`).
- **Borrado lógico** (se anula la posición) y `GetAll()` devolviendo un vector **compacto**, sin huecos.
- Ids correlativos con `with` (el `record` es inmutable).
- Fuera `GetInstance()`: el repositorio se crea una vez y se **inyecta**.

La interfaz, la misma que en el ejemplo `18-RepositorioAlumnado` de la UD04:

```csharp
public interface IAlumnosRepository
{
    Alumno[] GetAll();                 // compacto, sin nulls
    Alumno? GetById(int id);
    Alumno Save(Alumno alumno);        // devuelve el alumno con el id asignado
    Alumno? Update(int id, Alumno alumno); // el id manda: si no coincide con alumno.Id → ArgumentException
    Alumno? Delete(int id);            // devuelve el alumno eliminado (borrado lógico)
    int TotalAlumnos { get; }
}
```

> 📝 **Nota — el `id` de `Update`:** el `id` va aparte y manda sobre el que trae el objeto. Si las ids no coinciden, el llamante se ha equivocado (error de programación, no un caso del negocio), así que se lanza `ArgumentException`: el `null` se reserva para «no hay coincidencia» y no se confunde con un bug. Ojo con la versión B: si esa excepción cae dentro de un `try/catch`, hay que **mapearla a un `AlumnoError`** (`IdIncoherente`, código `ID_INCOHERENTE`) — una excepción nunca se escapa de un servicio que devuelve `Result`. El borrado sigue siendo **lógico** (se anula la posición) y `GetAll` lo compacta.

Dos puntos que conviene tener claros (en el ejemplo de la UD04 **ya están corregidos**; si copias de allí, llévatelos tal cual):

- **El umbral de expansión** se calcula con el **porcentaje de uso** (`TotalAlumnos * 100 / longitud del vector`) y se compara contra `PorcentajeExpansion` (80), nunca contra `IncrementoTamano` (10): comparar contra el incremento hacía que el acordeón se disparara con el primer alumno.
- **`Delete`** guarda el alumno **antes** de anular la posición: si anulas primero, devolverías siempre `null`. Después decrementa el contador, reduce si hace falta y devuelve el alumno guardado.

**Pistas:** reutiliza `ObtenerVectorCompacto`, `RedimensionarSiNecesario` y `ReducirSiNecesario` de tu ejemplo; la regla del acordeón la estudiaste en la UD03 (crear → copiar → reasignar). El repositorio no recibe dependencias por constructor, así que **no** lleva primary constructor.

## Fase 3 — El validador con `Result`

**Objetivos:**

- Reutilizar tu **validador de DNI real** de la UD03 (formato con regex + letra de control con `numero % 23`).
- Añadir las reglas propias de cada tipo de la jerarquía.
- Pasar de `throw` a **devolver** los errores como datos tipados.

**Requisitos:**

- `Errors/AlumnoError.cs` (namespace `AlumnosCrud.Errors`, **nunca** en `Models/`): `public abstract record AlumnoError(string Codigo, string Mensaje)` con un `sealed` anidado por cada regla rota de la tabla de abajo.
- `Result/Result.cs` (namespace `AlumnosCrud.Result`, **nunca** en `Models/`): `public record Exito;` (marcador vacío, **jamás un string**) y `public union Result(Exito, AlumnoError);`.
- `Validators/IValidadorAlumnos.cs` con el contrato del validador (`Result Validate(Alumno alumno)`); la implementación se declara **`: IValidadorAlumnos`** y el servicio pide la **interfaz**, nunca la clase concreta.
- `Result Validate(Alumno alumno)` sin ningún `throw` por lo esperado.
- Se conservan las reglas y constantes de la UD04: nombre entre 3 y 100 caracteres con su regex, nota entre 0 y 10, y `ValidarDniCompleto` con `out char letraEsperada` (ese `out` ahora **aporta**: el mensaje de error puede decirte qué letra debía llevar).
- Reglas nuevas por tipo: si es `AlumnoLibre`, `Sede` no puede estar vacía (`SEDE_OBLIGATORIA`) y `FechaExamen` debe ser futura (`FECHA_INVALIDA`); si es `AlumnoOrdinario`, `Centro` no puede estar vacío (`CENTRO_VACIO`).
- Los códigos, uno por regla, en la tabla de abajo.

Para eso necesitas lo que anunciamos en el punto 9: **los errores van en `Errors/` como jerarquía** —`abstract` + `sealed`, cada uno con sus datos, su código y su mensaje— y **el éxito son clases**. Sin genéricos, la unión `Result` se queda con dos casos: `Exito` (marcador vacío) y la raíz del error.

| Código | Tipo en `Errors/AlumnoError` | Regla rota | Quién lo devuelve |
| :--- | :--- | :--- | :--- |
| `DNI_VACIO` / `DNI_INVALIDO` | `DniVacio` / `DniInvalido` | Formato o letra de control del DNI | Validador |
| `NOMBRE_VACIO` / `NOMBRE_LONGITUD` / `NOMBRE_CARACTERES` | `NombreVacio` / `NombreLongitud` / `NombreCaracteres` | Reglas del nombre completo | Validador |
| `NOTA_INVALIDA` | `NotaInvalida` | Nota fuera de 0-10 | Validador |
| `CENTRO_VACIO` | `CentroVacio` | `AlumnoOrdinario` sin centro | Validador |
| `SEDE_OBLIGATORIA` / `FECHA_INVALIDA` | `SedeObligatoria` / `FechaInvalida` | `AlumnoLibre` sin sede o con fecha pasada | Validador |
| `ALUMNO_NO_ENCONTRADO` | `NoEncontrado` | El repositorio devolvió `null` | Servicio (Fase 4/5) |
| `ALUMNO_DUPLICADO` | `DniDuplicado` | Ya existe un alumno con ese DNI | Servicio (Fase 4/5) |
| `ID_INCOHERENTE` | `IdIncoherente` | `Update` con un `id` que no coincide con el del alumno (la `ArgumentException` del repositorio, traducida) | Servicio (Fase 5) |

> 💡 **Consejo:** Memoriza el catálogo: son el vocabulario de errores de tu dominio. Si mañana añades una regla («el DNI no se repite»), el tipo nuevo se declara **en `Errors/`**, en la jerarquía, que es quien conoce las reglas.

## Fase 4 — Versión A: excepciones

**Objetivos:**

- Reconstruir sobre la interfaz el servicio de la UD04, ahora con la jerarquía y el validador que ya no lanza.
- Practicar el `try/catch` por tipo en el menú y ver qué cuesta mantenerlo.

**Requisitos:**

- `AlumnosService(IAlumnosRepository repository, IValidadorAlumnos validador)` con **primary constructor**, declarada **`: IAlumnosService`**: la interfaz `Services/IAlumnosService.cs` es la que consume el controlador (DIP), nunca la clase concreta.
- Operaciones: `GetAlumnos`, `GetAlumnoById`, `GetAlumnoByDni`, `SaveAlumno`, `UpdateAlumno`, `DeleteAlumno`.
- Excepciones personalizadas: `AlumnoNoEncontradoException`, `ValidacionException` (lleva el `Codigo`) y `DniDuplicadoException`.
- El validador ya **no lanza**: el servicio **traduce** su `AlumnoError` a `ValidacionException`; el `null` del repositorio se convierte en `AlumnoNoEncontradoException`.
- El menú distingue cada excepción con su propio `catch`, reutilizando `OpcionMenu`, `LeerCadenaValidada`, `LeerNotaValida` y `PedirConfirmacion` de tu ejemplo.

La traducción es literalmente una línea — es el puente entre los dos mundos: si el validador devuelve un `AlumnoError`, el servicio **lanza** `ValidacionException` con su `Codigo` y su `Mensaje`.

## Fase 5 — Versión B: `Result`

**Objetivos:**

- Reescribir **el mismo** servicio para que devuelva `ResultAlumno` / `Result`.
- Traducir cada `null` del repositorio en un `AlumnoError` concreto.
- **Mapear las excepciones** que pueda lanzar el repositorio a errores de la jerarquía (`AlumnoError`): una excepción nunca se escapa de un servicio que devuelve `Result`.
- Consumir resultados **y** jerarquía con dos `switch` exhaustivos, sin `default`.

**Requisitos:**

- Copia del proyecto a `AlumnosCrudResult` y registro en el `.slnx` (los dos conviven en la solución). `IAlumnosService` se mantiene: es el contrato que consumen los dos controladores.
- Añadir en `Result/Result.cs` las dos uniones: `public union Result(Exito, AlumnoError);` para lo que no tiene dato y `public union ResultAlumno(Alumno, AlumnoError);` para las lecturas y escrituras — **el éxito es la clase `Alumno`**, nunca un string.
- Todas las operaciones que pueden fallar devuelven `ResultAlumno`; **el listado no falla**: `GetAlumnos()` sigue devolviendo `Alumno[]`, porque una lista vacía no es un error. El validador devuelve `Result`.
- `null` → `new AlumnoError.NoEncontrado(id)`; DNI repetido → `new AlumnoError.DniDuplicado(dni)`; el `AlumnoError` del validador se propaga tal cual.
- `Update` envuelve el repositorio en `try/catch (ArgumentException)` y lo devuelve como `new AlumnoError.IdIncoherente(id)`: **el `catch` traduce, no imprime ni relanza**.
- El consumidor usa `switch` **sin brazo `default`**: uno sobre `ResultAlumno` para pintar el resultado y otro sobre `Alumno` para pintar los datos de cada tipo.
- Nada de genéricos propios.

El guion de cada operación es el mismo que en la versión A (**validar → consultar → operar → devolver**, con `early return`), solo que en vez de lanzar se **devuelve**: si el repositorio devuelve `null` → `new AlumnoError.NoEncontrado(id)`; si el DNI ya existe → `new AlumnoError.DniDuplicado(dni)`; si el validador devuelve un `AlumnoError`, se devuelve tal cual (conversión implícita a `ResultAlumno`). `GetAlumnoById` termina devolviendo el propio `Alumno`.

En `UpdateAlumno`, el `try/catch` envuelve la llamada al repositorio: si este lanza `ArgumentException` (el `id` no coincide con el del alumno), el `catch` **devuelve** `new AlumnoError.IdIncoherente(id)` — traduce, no imprime ni relanza. Esa es la única excepción que puede saltar dentro del servicio, y no se escapa nunca.

Para consumir, dos `switch` **sin brazo `default`**, uno detrás de otro:

- **Sobre `ResultAlumno`**: un brazo para `Alumno` (pinta la ficha) y **un solo brazo** para `AlumnoError` (pinta el código entre corchetes y el mensaje). Si necesitas reaccionar distinto según el error, abres la jerarquía: `case AlumnoError.NoEncontrado no:` y compañía.
- **Sobre `Alumno`**: un brazo por cada tipo de la jerarquía — `AlumnoLibre` (sede y fecha de examen) y `AlumnoOrdinario` (centro y curso).

Si mañana añades un **caso** a la unión, el compilador se queja (CS8509) en los dos; si añades un **error** a la jerarquía, los `switch` con brazo raíz siguen compilando.

| Aspecto | Versión A (excepciones) | Versión B (`Result`) |
| :--- | :--- | :--- |
| **Firma de `GetAlumnoById`** | `Alumno GetAlumnoById(int id)` | `ResultAlumno GetAlumnoById(int id)` |
| **«No existe»** | `throw new AlumnoNoEncontradoException(…)` | `return new AlumnoError.NoEncontrado(id)` |
| **Datos inválidos** | `throw new ValidacionException(codigo, …)` | `return error` (tal cual el validador) |
| **Compilador** | No obliga a capturar nada | Obliga a tratar todos los casos (CS8509) |
| **Cada llamante** | Repite `try/catch` por cada tipo | Recibe un dato tipado y lo trata con un `switch` |
| **¿Qué modela?** | Lo excepcional | Desenlaces que el dominio contempla |

> 📝 **Nota — el precio de no tener genéricos:** sin `Result<T>` necesitamos **dos uniones** (`Result` y `ResultAlumno`) para las dos formas de éxito. En la UD06 lo unificaremos en un solo tipo genérico; de momento, esto es el ROP camuflado a mano.



## Ampliación opcional

Ninguna de estas ampliaciones toca el diseño de las fases anteriores: eso es justo lo que aporta la arquitectura por capas.

- **Añadir un tercer tipo de alumno** (p. ej. `AlumnoErasmus`) y comprobar cómo **CS8509** obliga a actualizar todos los `switch` de la unión y de la jerarquía antes de que compile.
- **Serilog:** trazas en repositorio y servicio, y loguea cada `AlumnoError.Codigo` como hace tu ejemplo de la UD04.
- **Informe completo:** `GenerarInforme` con `Configuracion.NotaAprobado`, los porcentajes, la **ordenación por burbuja** (DNI ascendente, nota descendente) y el desglose ordinarios / libres.
- **NIE y pasaporte:** amplía `ValidarDniCompleto` para aceptar también NIE (`X7234567L`) y pasaporte, como viste en la UD03.
- **Acordeón a medida:** haz configurables `PorcentajeExpansion` y `PorcentajeReduccion` y comprueba en qué momento crece y encoge el vector.

## Criterios de evaluación

| Criterio | Qué se espera |
| :--- | :--- |
| **Modelo** | `Alumno` **`closed`** con `Id init` y `required`; `AlumnoOrdinario` y `AlumnoLibre` `sealed` con sus campos; factory con mezcla de tipos |
| **Jerarquía en el uso** | Menú que pregunta el tipo; listado e impresión con `switch` sin `default` (CS8509 si falta un tipo) |
| **Contrato** | `IAlumnosRepository` con las seis operaciones; `GetById`, `Update` y `Delete` devuelven `Alumno?`; `Update` con id aparte (`ArgumentException` si no coincide) |
| **DIP** | `IAlumnosService` en el controlador, `IAlumnosRepository` e `IValidadorAlumnos` en el servicio; las clases concretas se crean solo en el `Program` y se inyectan como interfaz |
| **Repositorio** | `Alumno?[]` con acordeón: expansión al 80 %, reducción al 50 % con compactación, borrado lógico, `GetAll` compacto, ids con `with` |
| **Validador** | `Errors/AlumnoError` (jerarquía `abstract` + `sealed`) y `Result Validate(Alumno)` sin `throw`; reutiliza el DNI con letra de control; cubre `CENTRO_VACIO`, `SEDE_OBLIGATORIA` y `FECHA_INVALIDA` |
| **Versión A** | Excepciones personalizadas, servicio con primary constructor y menú con `try/catch` por tipo |
| **Versión B** | El mismo servicio devuelve `ResultAlumno`; cada `null` se traduce en un `AlumnoError` concreto; el éxito es la clase `Alumno`; consumidor con `switch` sin `default` |
| **Estilo** | C# 15 (`net11.0`, `LangVersion` 15), `Nullable` estricto, XMLDoc, primary constructors con DI, **sin genéricos propios** |

> ⚠️ **Advertencia:** Penalizan especialmente tres cosas: usar `!` para callar al compilador en lugar de manejar el `null`, meter un `default:` en cualquier `switch` para «cubrir» el caso que falta, y que el servicio devuelva `null` o lance excepciones por errores que el dominio contempla.

## Buenas prácticas

- [ ] Empezar por el papel: jerarquía, flujos y catálogo de códigos de error antes que el IDE
- [ ] Pedir siempre la interfaz en el constructor (DIP): `IAlumnosRepository` e `IValidadorAlumnos` en el servicio, `IAlumnosService` en el controlador — nunca la clase concreta
- [ ] Trabajar con el **tipo Mayor** (`Alumno`) y abrir la jerarquía solo cuando haga falta (con `switch`, no con `if` sueltos)
- [ ] Convertir cada `null` del repositorio en un error de la jerarquía `Errors/` **en la capa que lo detecta**
- [ ] Reutilizar lo que ya sabes: acordeón de la UD03, validador de DNI de la UD03, menús de la UD04
- [ ] Escribir los `switch` sin brazo `default` para conservar la exhaustividad (CS8509)
- [ ] Reservar las excepciones para lo que el llamante **no puede manejar razonablemente**
