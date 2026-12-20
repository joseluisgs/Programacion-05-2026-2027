- [3. Tipado y datos](#3-tipado-y-datos)
  - [3.1. El tipo `object` en C#](#31-el-tipo-object-en-c)
    - [¿Por qué es importante el tipo `object`?](#por-qué-es-importante-el-tipo-object)
    - [Jerarquía universal](#jerarquía-universal)
    - [Ejemplo: la misma variable, dos tipos](#ejemplo-la-misma-variable-dos-tipos)
  - [3.2. Tipos especiales: struct, class, record](#32-tipos-especiales-struct-class-record)
    - [Tabla comparativa definitiva](#tabla-comparativa-definitiva)
    - [Ejemplo](#ejemplo-1)
  - [3.3. object vs dynamic](#33-object-vs-dynamic)
    - [Comparativa: object vs dynamic](#comparativa-object-vs-dynamic)
    - [Uso de `object`](#uso-de-object)
    - [Uso de `dynamic`](#uso-de-dynamic)
  - [3.4. Matiz del profesor: ¿Cuándo usar cada uno?](#34-matiz-del-profesor-cuándo-usar-cada-uno)
  - [¿Qué viene después?](#qué-viene-después)
  - [Buenas prácticas](#buenas-prácticas)



# 3. Tipado y datos

> 💡 **Punto de partida:** ¿Alguna vez te has preguntado cómo hace WhatsApp para enseñarte una lista donde conviven texto, fotos y audios sin que el programa se rompa? En C#, cuando (aún) no sabes qué tipo exacto de dato te va a llegar, la respuesta son `object` y `dynamic`. ¿Cuál de los dos se usa y en qué momento? Eso es exactamente lo que aclara este punto.

En C#, todo es un objeto, pero no todos los objetos son iguales. En esta sección exploraremos la raíz del sistema de tipos, las diferencias fundamentales entre estructuras de datos y cuándo usar tipado dinámico.

**Objetivos de aprendizaje:**

- Explicar por qué `object` es la raíz de todos los tipos en C#
- Diferenciar `class`, `struct` y `record` en cuanto a memoria y semántica de igualdad
- Saber leer la tabla comparativa y elegir el tipo adecuado para cada caso
- Distinguir cuándo compensa `object` (con casting) y cuándo `dynamic` (con comprobación en tiempo de ejecución)

## 3.1. El tipo `object` en C#

El tipo **`System.Object`** (o su alias `object`) es la clase base definitiva de todas las clases en C#. Absolutamente todos los tipos, incluso los primitivos como `int` o `bool`, heredan directa o indirectamente de `object`.

### ¿Por qué es importante el tipo `object`?

1.  **Polimorfismo Universal**: Permite que una variable de tipo `object` pueda almacenar una referencia a cualquier objeto. Esto es útil para crear colecciones que contengan diferentes tipos de datos.
2.  **Jerarquía Universal**: Al ser la raíz de todos los tipos, garantiza una estructura coherente en el lenguaje.
3.  **Métodos Estándar**: Proporciona métodos básicos que toda clase debe tener:
    - `Equals(object)`: Para comparar si dos objetos son iguales.
    - `GetHashCode()`: Para obtener un código hash único del objeto.
    - `ToString()`: Para obtener la representación en texto del objeto (por defecto el nombre del tipo).
    - `GetType()`: Para conocer el tipo exacto en tiempo de ejecución.

### Jerarquía universal

En el siguiente esquema se ve cómo todos los tipos cuelgan de `object`: las cadenas y las clases de usuario por un lado, y los tipos de valor (`ValueType` y todo lo que hereda de él) por otro.

```mermaid
graph TD
    OBJ["object (System.Object)"] --> STR["string"]
    OBJ --> VAL["ValueType"]
    OBJ --> USER["ClaseUsuario"]
    VAL --> INT["int"]
    VAL --> BOOL["bool"]
    VAL --> ST["Structs"]
    style OBJ fill:#2196F3,color:#fff
    style STR fill:#4CAF50,color:#fff
    style VAL fill:#607D8B,color:#fff
    style USER fill:#4CAF50,color:#fff
    style INT fill:#FF9800,color:#fff
    style BOOL fill:#FF9800,color:#fff
    style ST fill:#FF9800,color:#fff
```

### Ejemplo: la misma variable, dos tipos

El siguiente ejemplo muestra la misma variable `object` guardando primero un texto y después un número: para `object`, ambos son "objetos" y solo `GetType()` revela de qué se trata realmente.

```csharp
object obj = "Hola";
Console.WriteLine(obj.GetType()); // Imprime System.String
obj = 10;
Console.WriteLine(obj.GetType()); // Imprime System.Int32
```

📌 **Ejemplo real:** Cuando Instagram pinta tu feed, cada elemento puede ser una foto, un vídeo o un anuncio: el contenedor trabaja con "cualquier cosa" y solo en el momento de pintar comprueba de qué se trata. En C#, `object` hace ese papel: aguanta cualquier objeto, pero para usar sus miembros concretos necesitas un casting.

## 3.2. Tipos especiales: struct, class, record

Aunque todos heredan de `object`, la gestión en memoria y la semántica de uso cambian drásticamente.

- **`class` (Clase)**: Es un tipo de referencia. Se almacena en el **Heap**. La variable contiene la dirección de memoria. La copia de una clase copia la referencia (alias).
- **`struct` (Estructura)**: Es un tipo de valor. Se almacena en el **Stack** (o inline). La copia de un struct crea una copia independiente de todos sus datos.
- **`record` (Registro)**: Introducido en C# 9, puede ser de referencia (`record class`) o valor (`record struct`). Su característica principal es que la igualdad se basa en el contenido de sus propiedades, no en la dirección de memoria.

### Tabla comparativa definitiva

La tabla siguiente resume de un vistazo las diferencias que más importan a la hora de elegir entre los tres tipos.

| Característica | `class` | `struct` | `record` |
| :--- | :--- | :--- | :--- |
| **Tipo de dato** | Referencia (Heap) | Valor (Stack) | Referencia (por defecto) |
| **Igualdad** | Por referencia (Identidad) | Por valor (Contenido) | Por valor (Contenido) |
| **Copia** | Copia de referencia | Copia de valores | Copia de referencia / with |
| **Inmutabilidad** | Opcional | Opcional | Recomendada / Por defecto |
| **Herencia** | Soportada | No soportada | Soportada (record class) |

### Ejemplo

Los tres tipos en su forma más mínima: un `struct` de coordenadas, una `class` con identidad propia y un `record` pensado para comparar por contenido.

```csharp
public struct Punto { public int X, Y; }
public class Vehiculo { public string Matricula { get; set; } }
public record Persona(string Nombre, int Edad);
```

## 3.3. object vs dynamic

C# es un lenguaje de tipado estático, pero permite flexibilidad mediante el uso de `object` y `dynamic`.

### Comparativa: object vs dynamic

- **`object`**: El compilador conoce el tipo base pero no los miembros de la clase real. Es necesario realizar un **casting** para acceder a ellos. La verificación se hace en **tiempo de compilación**.
- **`dynamic`**: El compilador **no** verifica el tipo en tiempo de compilación. Todo se resuelve en **tiempo de ejecución**. Si intentas usar un método que no existe, el programa fallará al ejecutarse.

### Uso de `object`

Con `object` el compilador se pone serio: sin el casting explícito no hay forma de acceder a los miembros concretos del objeto guardado.

```csharp
object obj = "Hola Mundo";
// Console.WriteLine(obj.Length); // Error de compilación: object no tiene Length
Console.WriteLine(((string)obj).Length); // OK: casting explícito
```

### Uso de `dynamic`

Con `dynamic` no hay casting: el compilador se fía y deja la comprobación para cuando el programa ya esté en marcha.

```csharp
dynamic d = "Hola Mundo";
Console.WriteLine(d.Length); // OK: el compilador confía en que existirá en ejecución
```

> ⚠️ **Advertencia:** `dynamic` desactiva la ayuda del compilador: un error de nombres o de tipos que no ves al compilar saldrá en tiempo de ejecución, cuando ya esté en producción. Úsalo solo cuando no te quede otra opción.

## 3.4. Matiz del profesor: ¿Cuándo usar cada uno?

*   Usa **`struct`** para datos pequeños, matemáticos e inmutables.
*   Usa **`class`** para entidades con identidad propia y comportamiento complejo.
*   Usa **`record`** para modelos de datos (DTOs) que viajan por tu arquitectura y necesitan igualdad por valor.
*   Usa **`dynamic`** solo cuando sea estrictamente necesario, como al trabajar con objetos JSON de estructura desconocida o interoperabilidad con otros lenguajes.

---

**Resumen del punto:**

| Concepto | Descripción |
| :--- | :--- |
| **`object`** | Clase raíz de todos los tipos: guarda cualquier objeto, pero para usarlo hace falta casting |
| **`dynamic`** | Tipado dinámico: no se comprueba al compilar, todo se resuelve en tiempo de ejecución |
| **`class`** | Tipo de referencia (Heap): copiar copia la referencia y la igualdad es por identidad |
| **`struct`** | Tipo de valor (Stack): cada copia es independiente de las demás |
| **`record`** | Igualdad por contenido y copia con `with`: ideal para modelos de datos |
| **Jerarquía universal** | Todos los tipos derivan de `object`, incluidos `int` y `bool` |
| **Casting** | Conversión explícita que el compilador exige antes de usar los miembros de un `object` |

> 📝 **Nota:** `object` y `dynamic` sirven para guardar «cualquier cosa», pero no nos dicen qué puede llegar a haber ni el compilador puede comprobarlo. Cuando el conjunto de posibilidades está cerrado, en C# 15 aparecen los **tipos union**, que lo veremos en el punto 6.

## ¿Qué viene después?

En el siguiente punto veremos las interfaces: los contratos que obligan a las clases a cumplir una promesa de comportamiento.

## Buenas prácticas

- [ ] Usar `class` cuando la entidad tenga identidad propia y comportamiento complejo
- [ ] Usar `struct` para datos pequeños, matemáticos e inmutables
- [ ] Usar `record` para modelos de datos (DTOs) que necesiten igualdad por valor
- [ ] Hacer el casting explícito antes de acceder a los miembros de un `object`
- [ ] Reservar `dynamic` para JSON de forma desconocida o interoperabilidad, y nada más
- [ ] Aprovechar los métodos que `object` ofrece a toda clase: `Equals`, `GetHashCode`, `ToString` y `GetType`
