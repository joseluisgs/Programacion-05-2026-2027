- [2. Modelado de jerarquías y abstracción](#2-modelado-de-jerarquías-y-abstracción)
  - [2.1. Clases abstractas y métodos abstractos](#21-clases-abstractas-y-métodos-abstractos)
    - [Conceptos clave](#conceptos-clave)
  - [2.2. Métodos virtuales y redefinición](#22-métodos-virtuales-y-redefinición)
    - [Métodos virtuales (`virtual` y `override`)](#métodos-virtuales-virtual-y-override)
    - [Ocultación con `new` (no es sobrescritura)](#ocultación-con-new-no-es-sobrescritura)
    - [Tipos de retorno covariantes](#tipos-de-retorno-covariantes)
  - [2.3. Jerarquías cerradas: `sealed` y `closed`](#23-jerarquías-cerradas-sealed-y-closed)
    - [¿Qué es una jerarquía cerrada?](#qué-es-una-jerarquía-cerrada)
    - [¿Para qué se usa este patrón?](#para-qué-se-usa-este-patrón)
    - [Ejemplo: modelando los tipos de un vehículo](#ejemplo-modelando-los-tipos-de-un-vehículo)
    - [Manejo exhaustivo con `switch` y pattern matching](#manejo-exhaustivo-con-switch-y-pattern-matching)
    - [`sealed` frente a `closed` en C# 15](#sealed-frente-a-closed-en-c-15)
  - [2.4. Herencia en la práctica: excepciones personalizadas](#24-herencia-en-la-práctica-excepciones-personalizadas)
    - [¿Por qué crear excepciones propias?](#por-qué-crear-excepciones-propias)
    - [Ejemplo de implementación](#ejemplo-de-implementación)
  - [2.5. Matiz del profesor: ¿cuándo cerrar una jerarquía?](#25-matiz-del-profesor-cuándo-cerrar-una-jerarquía)
  - [¿Qué viene después?](#qué-viene-después)
  - [Buenas prácticas](#buenas-prácticas)



# 2. Modelado de jerarquías y abstracción

> 💡 **Punto de partida:** ¿Quién decide cuántas caras puede tener un cubo de Rubik? Nadie puede inventar una cara nueva: el conjunto está cerrado de fábrica. En un programa pasa igual: hay jerarquías que deben poder ampliarse (los tipos de un mensaje de WhatsApp pueden crecer) y otras que no (los tipos de una factura). En este punto aprenderás a diseñar esas jerarquías con abstracción… y, en C# 15, a decirle al compilador «aquí no se añade nadie más».

En este punto verás cómo diseñar jerarquías de clases robustas y coherentes: usar la abstracción para definir plantillas generales, la herencia para concretar comportamientos específicos y el cierre de jerarquías para controlar quién puede extenderlas.

**Objetivos de aprendizaje:**

- Definir clases abstractas y métodos abstractos, y distinguirlos de los métodos virtuales
- Distinguir la sobrescritura (`override`) de la ocultación (`new`) sin confundirlas en el examen
- Cerrar una jerarquía con `sealed` y, en C# 15, con `closed`, sabiendo qué diferencia hay entre ambos
- Aprovechar la exhaustividad del `switch` sobre jerarquías cerradas
- Crear excepciones personalizadas heredando de `Exception`
- Decidir cuándo conviene cerrar una jerarquía y cuándo dejarla abierta

## 2.1. Clases abstractas y métodos abstractos

Una **clase abstracta** es una clase que no se puede instanciar (no se pueden crear objetos de ella directamente) y que está diseñada para ser una clase base para otras clases. Se utiliza para definir una interfaz común y un comportamiento compartido que deben implementar sus clases derivadas.

Un **método abstracto** es un método declarado en una clase abstracta que no tiene implementación en esa clase. Las clases derivadas que no sean abstractas están obligadas a proporcionar una implementación para todos los métodos abstractos heredados.

### Conceptos clave

Estas son las ideas que tienes que llevarte de aquí:

- Una clase con al menos un método abstracto **debe** marcarse como abstracta.
- Sirven como "contrato" o "plantilla" para las subclases.
- Permiten centralizar lógica común mientras delegan los detalles específicos a los hijos.

> 📝 **Nota:** Una clase abstracta es como un formulario en blanco: no lo usas tal cual (no puedes instanciarlo), pero obliga a quien lo rellene (las subclases) a cumplir una estructura común.

## 2.2. Métodos virtuales y redefinición

A diferencia de los métodos abstractos, los **métodos virtuales** tienen una implementación en la clase base, pero permiten que las clases derivadas los modifiquen. Esta es la pieza que hace posible el polimorfismo que veremos en el punto 5.

### Métodos virtuales (`virtual` y `override`)

- **`virtual`**: Indica en la clase base que este método *puede* ser sobrescrito.
- **`override`**: Se usa en la clase derivada para proporcionar la nueva lógica.

### Ocultación con `new` (no es sobrescritura)

Si definimos un método en la hija con el mismo nombre que el padre pero sin usar `override` (usando `new`), estamos **ocultando** el método del padre. La diferencia es sutil pero crítica: el polimorfismo dejará de funcionar para ese método.

> ⚠️ **Advertencia:** Usar `new` cuando querías `override` es uno de los errores más silenciosos de C#: el programa compila y funciona… hasta que llamas por referencia de tipo base y se ejecuta el método del padre. Si quieres polimorfismo, usa `virtual` + `override`.

### Tipos de retorno covariantes

Desde C# 9.0, un método sobrescrito puede devolver un tipo más específico que el método de la clase base. Esto mejora la expresividad y seguridad del código. Vemos un ejemplo en el que la fábrica `Creador` promete devolver un `Animal`, pero la implementación concreta perfecciona esa promesa devolviendo un `Perro`:

```csharp
public abstract class Creador
{
    public abstract Animal Crear();
}

public class CreadorDePerros : Creador
{
    // Devuelve Perro en lugar de Animal
    public override Perro Crear() => new Perro(); 
}
```

## 2.3. Jerarquías cerradas: `sealed` y `closed`

Hasta ahora la herencia estaba abierta: cualquiera podía añadir una clase hija. Pero hay veces que el conjunto de tipos lo decides tú y no quiere que nadie lo amplíe. A ese diseño se le llama **jerarquía cerrada**.

### ¿Qué es una jerarquía cerrada?

Una **jerarquía cerrada** es un diseño donde controlamos exactamente qué clases pueden heredar de una base. En C#, esto se logra marcando las clases finales como `sealed` o, desde C# 15, la base como `closed`.

### ¿Para qué se usa este patrón?

1.  **Seguridad**: Evitas que otros programadores extiendan clases que no están preparadas para ello.
2.  **Rendimiento**: El compilador puede optimizar mejor las llamadas a métodos en clases selladas.
3.  **Claridad**: Define un conjunto finito de posibilidades, ideal para el modelado de dominio.
4.  **Exhaustividad**: El compilador sabe cuántos tipos hay y puede comprobar que tu `switch` los cubre todos.

### Ejemplo: modelando los tipos de un vehículo

El caso típico: tienes una base abstracta y un número fijo de clases concretas que la implementan. Cada una de ellas se marca como `sealed` para que nadie, desde ningún sitio, pueda añadir una quinta por sorpresa:

```csharp
public abstract class Vehiculo { }

public sealed class Coche : Vehiculo { }
public sealed class Moto : Vehiculo { }
public sealed class Camion : Vehiculo { }
```

📌 **Ejemplo real:** en DAWBank los tipos de cuenta (corriente, ahorro, depósito) son un conjunto cerrado: si alguien pudiera añadir un quinto tipo desde otro ensamblado, el `switch` que calcula los intereses dejaría de estar completo y el banco pagaría de más… o de menos.

### Manejo exhaustivo con `switch` y pattern matching

Al tener una jerarquía sellada, podemos usar `switch` para gestionar todos los tipos posibles de forma segura. Fíjate en que cada brazo corresponde a uno de los tipos permitidos:

```csharp
public void DescribirVehiculo(Vehiculo vehiculo)
{
    switch (vehiculo)
    {
        case Coche coche:
            Console.WriteLine("Es un coche.");
            break;
        case Moto moto:
            Console.WriteLine("Es una moto.");
            break;
        case Camion camion:
            Console.WriteLine("Es un camión.");
            break;
        default:
            throw new ArgumentException("Tipo de vehículo desconocido.");
    }
}
```

¿Y si quieres que nadie pueda extender la base ni siquiera dentro de tu ensamblado? Tienes dos opciones:

- **Clases separadas (`internal sealed`):** uso de modificadores para limitar la herencia al ensamblado actual.
- **Clases anidadas (*inner*):** definir las clases derivadas dentro de la base para una cohesión total.

### `sealed` frente a `closed` en C# 15

Aquí viene lo nuevo. Hasta C# 14 solo existía `sealed`, que es total: **nadie** puede heredar de la clase, en ningún ensamblado. C# 15 añade `closed`, que es un punto intermedio: **la clase sí puede heredarse, pero solo desde el mismo ensamblado**. Así el autor de la librería conserva el control de su jerarquía sin tener que cerrarla del todo.

```csharp
// Ensamblado 1 (tu biblioteca): la jerarquía se cierra aquí
public closed class Vehiculo { }          // implícitamente abstracta: no se instancia

public class Coche : Vehiculo { }         // ✅ mismo ensamblado
public class Moto : Vehiculo { }          // ✅ mismo ensamblado

// Ensamblado 2 (otro proyecto):
public class Patinete : Vehiculo { }      // ❌ error: 'Vehiculo' es cerrada
```

Las reglas de `closed` son cortas y hay que conocerlas bien:

- Es **implícitamente abstracta**: no puedes crear instancias de ella, y tampoco puedes escribir `abstract` junto a `closed` (es un error de compilación).
- No puede combinarse con `sealed` ni con `static` (una clase cerrada ya tiene el sentido contrario).
- **No es transitiva**: una clase que hereda de una `closed` no es `closed` a menos que lo declares tú. El compilador solo conoce como conjunto cerrado los **descendientes directos**.
- `closed` es una **palabra contextual**: sigue pudiendo usarse como identificador (`@closed` si hace falta).

La gran recompensa es la **exhaustividad**: como todos los descendientes directos están en tu ensamblado, el compilador sabe cuántos son y comprueba que tu `switch` los cubra todos. Sin brazo `default`, y sin sorpresas:

```csharp
public static string DescribirVehiculo(Vehiculo vehiculo) => vehiculo switch
{
    Coche => "Es un coche.",
    Moto => "Es una moto.",
    Camion => "Es un camión.",
    // Sin default: Vehiculo es closed y aquí están todos los directos
};
```

Si mañana añades una cuarta clase, el compilador avisará en **todos** los `switch` que la tengan que cubrir (error CS8509): en lugar de descubrir el caso olvidado en producción, lo descubres al compilar.

> 📝 **Nota — ¿y las interfaces?** En C# 15 no existe `closed` para interfaces: una interface sigue siendo abierta para cualquier implementación. Es una posibilidad que se está estudiando para futuras versiones, junto con las uniones de tipos que veremos en el punto 6.

> 💡 **Consejo:** ¿Cuándo usar cada uno? Si la jerarquía es tuya y no quieres que crezca **jamás**, usa `sealed` en la base. Si quieres que solo **tu ensamblado** pueda ampliarla (y así ganar exhaustividad en los `switch`), usa `closed`. Si cualquiera puede extenderla, déjala abierta.

La siguiente tabla resume las diferencias:

| Aspecto | `sealed` | `closed` (C# 15) |
| :--- | :--- | :--- |
| **¿Se puede heredar de la clase?** | No, en ningún ensamblado | Sí, pero solo desde el mismo ensamblado |
| **¿Se puede instanciar?** | Sí, si no es abstracta | No: es implícitamente abstracta |
| **¿Quién añade subclases?** | Nadie | Solo tu ensamblado |
| **¿Es transitivo?** | No aplica (no hay subclases) | No: la subclase no hereda `closed` |
| **`switch` exhaustivo** | Sí, si cubres todos los tipos | Sí, si cubres todos los descendientes directos |
| **Disponible desde** | Siempre | C# 15 |

## 2.4. Herencia en la práctica: excepciones personalizadas

La herencia también se usa para algo muy práctico: crear tus propios errores. En el punto 6 de la UD04 vimos cómo lanzar y capturar excepciones; aquí vamos a fabricar las nuestras.

### ¿Por qué crear excepciones propias?

Crear tus propias clases de excepción (heredando de `Exception`) permite:
- Capturar errores específicos de tu aplicación de forma diferenciada.
- Añadir información extra al objeto de error.
- Mejorar la legibilidad del bloque `catch`.

### Ejemplo de implementación

Vamos a crear una excepción `EdadInvalidaException` que no solo lanza un mensaje, sino que **guarda la edad intentada** para poder informar de ella después. Fíjate en el constructor que llama a `base` con el mensaje:

```csharp
public class EdadInvalidaException : Exception
{
    public int EdadIntento { get; }
    public EdadInvalidaException(int edad) 
        : base($"La edad {edad} no es válida.") 
    {
        EdadIntento = edad;
    }
}

public void RegistrarUsuario(string nombre, int edad)
{
    if (edad < 0 || edad > 120)
    {
        throw new EdadInvalidaException(edad);
    }
    // Lógica de registro...
}
```

>💡 **Truco:** Al capturarla, puedes recuperar el dato extra: `catch (EdadInvalidaException e) { Console.WriteLine($"Se intentó registrar con {e.EdadIntento}"); }`.

## 2.5. Matiz del profesor: ¿cuándo cerrar una jerarquía?

El uso de `sealed` no es solo por seguridad, sino por **diseño semántico**. Cierra una jerarquía cuando el conjunto de casos está completo y lo sabes:

-   **Clase abstracta**: Es una "promesa" de comportamiento.
-   **Clase sellada**: Es el "punto final". Indica que la lógica es completa y no debe ser alterada.
-   **Clase cerrada (`closed`)**: Es el "control de acceso": la lógica puede crecer, pero solo si tú dices que sí.

```mermaid
graph LR
    A["Animal (abstract)"] --> B["Mamífero (virtual)"]
    B --> C["Humano (sealed)"]
    style A fill:#2196F3,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#4CAF50,color:#fff
```

📌 Ejemplo real: Netflix cierra la jerarquía de sus planes de suscripción (Estándar, Premium…) porque el catálogo de planes es un acuerdo comercial, no algo que un desarrollador deba ampliar a su aire.

---

**Resumen del punto:**

| Concepto | Descripción |
| :--- | :--- |
| **Clase abstracta** | No se instancia; define la plantilla de las subclases |
| **Método abstracto** | Sin implementación; la hija obligada a escribirla |
| **`virtual` / `override`** | Sobrescritura real: el polimorfismo ejecuta el método de la hija |
| **`new`** | Ocultación: NO es sobrescritura; el polimorfismo no interviene |
| **Covarianza** | El `override` puede devolver un tipo más específico que el padre |
| **`sealed`** | Cierra la herencia para todos: nadie puede derivar de la clase |
| **`closed`** (C# 15) | Solo tu ensamblado puede derivar; implícitamente abstracta y no transitiva |
| **Exhaustividad** | El `switch` cubre todos los tipos de una jerarquía cerrada, sin `default` |
| **Excepciones propias** | Clases que heredan de `Exception` para modelar errores de tu dominio |

## ¿Qué viene después?

En el siguiente punto veremos el tipado y los datos: `object`, `struct`, `class` y `record`, y por qué `object` —la clase base de todas— es la puerta de entrada a las uniones de tipos del punto 6.

## Buenas prácticas

- [ ] Marcar `abstract` toda clase con al menos un método abstracto
- [ ] Usar `virtual` + `override` para polimorfismo real, nunca `new` por descuido
- [ ] Sellar (`sealed`) las hojas de la jerarquía que no deben crecer
- [ ] Usar `closed` (C# 15) cuando solo tu ensamblado deba ampliar la jerarquía
- [ ] Aprovechar la exhaustividad del `switch` y eliminar el `default` innecesario
- [ ] Crear excepciones propias heredando de `Exception` cuando el error forme parte de tu dominio
