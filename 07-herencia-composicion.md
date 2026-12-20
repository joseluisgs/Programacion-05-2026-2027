- [7. Herencia frente a composición](#7-herencia-frente-a-composición)
  - [7.1. Conceptos fundamentales](#71-conceptos-fundamentales)
    - [Herencia (`IS-A` o "es un")](#herencia-is-a-o-es-un)
    - [Composición (`HAS-A` o "tiene un")](#composición-has-a-o-tiene-un)
  - [7.2. Pros y contras de la herencia](#72-pros-y-contras-de-la-herencia)
  - [7.3. Pros y contras de la composición](#73-pros-y-contras-de-la-composición)
  - [7.4. ¿Por qué la composición suele ser preferible en el diseño moderno?](#74-por-qué-la-composición-suele-ser-preferible-en-el-diseño-moderno)
    - [Herencia puede ser un antipatrón cuando:](#herencia-puede-ser-un-antipatrón-cuando)
  - [7.5. Ejemplo comparativo y con interfaces](#75-ejemplo-comparativo-y-con-interfaces)
    - [Ejemplo de herencia (IS-A):](#ejemplo-de-herencia-is-a)
    - [Ejemplo de composición (HAS-A):](#ejemplo-de-composición-has-a)
  - [7.6. Relación entre composición e interfaces](#76-relación-entre-composición-e-interfaces)
  - [¿Qué viene después?](#qué-viene-después)
  - [Buenas prácticas](#buenas-prácticas)



# 7. Herencia frente a composición

> 💡 **Punto de partida:** En la UD04 modelamos un banco con herencia y todo encajaba. Pero, ¿y si un coche *tuviera* un motor en lugar de *ser* un motor? ¿Y si muchas de las herencias de tu código en realidad eran «tiene un» disfrazadas de «es un»? En este tema resolvemos la duda de diseño que más se repite en los exámenes y en la vida real: **¿heredar o componer?**

En este punto aprenderás a distinguir los dos tipos de relación entre clases que existen en la POO —la herencia (`IS-A`) y la composición (`HAS-A`)—, a valorar sus pros y contras, y a tomar la decisión de diseño correcta en cada caso.

**Objetivos de aprendizaje:**

- Diferenciar una relación de herencia (`IS-A`) de una de composición (`HAS-A`)
- Valorar los pros y contras de cada mecanismo antes de usarlo
- Aplicar la regla «prefiere composición a herencia» y saber cuándo la herencia sí es la buena
- Construir un ejemplo comparativo con interfaces que combine ambos mecanismos

## 7.1. Conceptos fundamentales

**Herencia** y **Composición** son los dos principales mecanismos para organizar y reutilizar código en la programación orientada a objetos.
Ambos tienen propósitos distintos y diferentes implicaciones en el mantenimiento, evolución y robustez de tus aplicaciones.

```mermaid
classDiagram
    class Animal { +Comer() }
    class Perro { +Ladrar() }
    Animal <|-- Perro : ES UN (Herencia)

    class Motor { +Encender() }
    class Coche { -Motor motor +Arrancar() }
    Coche *-- Motor : TIENE UN (Composición)
```

📌 **Ejemplo real:** En Glovo, un pedido *tiene* un repartidor, un restaurante y una lista de productos (composición); no *es* un repartidor. Si mañana cambian la forma de asignar repartidores, solo tocan esa parte y el resto del pedido no se entera.

### Herencia (`IS-A` o "es un")

- Una clase *hereda* de otra, adquiriendo sus métodos y propiedades.
- Se utiliza para modelar una relación de “tipo”, donde la subclase es una versión especial de la clase base.
- Ejemplo típico: Un `Perro` herede de `Animal` porque un perro **es** un animal.

### Composición (`HAS-A` o "tiene un")

- Una clase *contiene* instancias de otras clases.
- Se utiliza para modelar relaciones de “parte”, donde una clase contiene o utiliza otra como funcionalidad interna.
- Ejemplo típico: Un `Coche` tiene un `Motor`, no es un motor, sino que utiliza uno para funcionar.

## 7.2. Pros y contras de la herencia

**Ventajas:**
- Fomenta la **reutilización de código**: las subclases pueden usar o sobrescribir métodos y propiedades de la base.
- Permite **polimorfismo**: puedes trabajar con objetos de la clase base y ejecutar métodos sobrescritos de las derivadas.
- Organiza el código en jerarquías lógicas y facilita la extensión de comportamientos.

**Desventajas (y por qué puede ser un anti-patrón):**
- **Acoplamiento fuerte**: las subclases dependen internamente de la implementación de la clase base. Si algo cambia en la base, puede romper muchas derivadas.
- Puede llevar a **jerarquías poco flexibles y difíciles de mantener**, sobre todo si la herencia se utiliza demasiado y sin criterio claro.
- **Frágil para evolución**: pequeño cambio en la base, grandes problemas en toda la jerarquía.
- **Herencia inapropiada**: si la relación no es realmente un IS-A y se fuerza la herencia, tendrás métodos o propiedades sin sentido en la subclase (por ejemplo, hacer que un `Auto` herede de `Motor`).
- **Violación del principio de sustitución de Liskov** si la subclase no puede comportarse como la base (por diseño o por lógica de negocio).
- Añade **complejidad innecesaria** y puede producir el anti-patrón conocido como **God Object** o **jerarquía profunda**.

## 7.3. Pros y contras de la composición

**Ventajas:**
- **Desacoplamiento**: las clases utilizan otras clases por sus interfaces, pueden cambiar fácilmente la implementación.
- Promueve la **flexibilidad y extensibilidad**: puedes componer objetos complejos a partir de objetos más simples.
- Facilita la **prueba unitaria y la reutilización**.
- Es base fundamental de la **inyección de dependencias**: puedes inyectar distintos objetos que cumplan la misma interface sin modificar la clase principal.
- Permite **cambiar comportamientos en tiempo de ejecución de forma muy sencilla**.

**Desventajas:**
- A veces requiere **más código de "pegado"** (constructores, setters).
- Si no se implementa bien, puede llevar a objetos muy fragmentados y difíciles de manejar.
- La lógica para establecer las relaciones entre componentes suele ser responsabilidad de otro módulo o patrón (como el **dependency injection container**).

## 7.4. ¿Por qué la composición suele ser preferible en el diseño moderno?

Actualmente, la composición es el patrón recomendado por la mayoría de expertos en diseño OO por:
- Su flexibilidad, desacoplamiento y extensibilidad.
- Facilita el uso de **principios SOLID**, especialmente el principio de inversión de dependencias.
- Permite cambiar e inyectar colaboradores fácilmente mediante **interfaces**, favoreciendo la evolución y el testeo.

### Herencia puede ser un antipatrón cuando:
- Se utiliza para reutilizar código “rápido”, en vez de definir una verdadera relación IS-A.
- Se crean jerarquías profundas y arduas de mantener.
- Las subclases se ven obligadas a heredar métodos o propiedades que no tienen sentido para su dominio.

**Regla de oro:**
“Prefiere composición a herencia”, sobre todo cuando no existe una relación clara y real de tipo entre clases.

## 7.5. Ejemplo comparativo y con interfaces

### Ejemplo de herencia (IS-A):

Míralo en código: una clase base `Animal` con un sonido genérico y una `Perro` que sobrescribe ese sonido. Fíjate en que `Perro` sigue siendo un `Animal` de verdad.

```csharp
public class Animal
{
    public virtual void HacerSonido() => Console.WriteLine("Sonido genérico");
}

public class Perro : Animal
{
    public override void HacerSonido() => Console.WriteLine("Guau guau!");
}
```

```mermaid
classDiagram
    class Animal { +HacerSonido() }
    class Perro { +HacerSonido() }
    Animal <|-- Perro
```

### Ejemplo de composición (HAS-A):

Ahora la misma idea sin herencia: `Coche` no hereda de `Motor`, lo lleva dentro y le pide que haga su trabajo.

```csharp
public class Motor
{
    public void Encender() => Console.WriteLine("Motor encendido");
}
public class Coche
{
    private Motor motor;
    public Coche(Motor motor)
    {
        this.motor = motor; // Inyección de dependencia
    }
    public void Arrancar() => motor.Encender();
}
```

```mermaid
classDiagram
    class Motor { +Encender() }
    class Coche { -Motor motor 
    +Arrancar() }
    Coche *-- Motor
```

Así, `Coche` puede recibir **distintos motores** con el mismo tipo (por ejemplo, a través de una interface):

```csharp
public interface IMotor
{
    void Encender();
}

public class MotorGasolina : IMotor
{
    public void Encender() => Console.WriteLine("Motor gasolina encendido");
}

public class MotorElectrico : IMotor
{
    public void Encender() => Console.WriteLine("Motor eléctrico encendido");
}

public class Coche
{
    private IMotor motor;
    public Coche(IMotor motor)
    {
        this.motor = motor; // Inyección de dependencia por interface
    }
    public void Arrancar() => motor.Encender();
}
```

```mermaid
classDiagram
    class IMotor { 
        <<interface>> 
        +Encender() 
    }
    class MotorGasolina { +Encender() }
    class MotorElectrico { +Encender() }
    class Coche { 
        -IMotor motor 
        +Arrancar() }
    IMotor <|.. MotorGasolina
    IMotor <|.. MotorElectrico
    Coche o-- IMotor
```

```csharp
Coche coche1 = new Coche(new MotorGasolina());
Coche coche2 = new Coche(new MotorElectrico());
coche1.Arrancar(); // Motor gasolina encendido
coche2.Arrancar(); // Motor eléctrico encendido
```
Esto hace al `Coche` **totalmente desacoplado** de la implementación concreta del motor.

## 7.6. Relación entre composición e interfaces

- Las interfaces permiten abstraer el comportamiento de los componentes, haciendo que la composición sea aún más poderosa.
- Es la base de muchos patrones de diseño (como **Strategy**, **Decorator** o **Adapter**).
- La combinación de interfaces y composición permite construir aplicaciones modulares y fácilmente extensibles.

---

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Herencia (`IS-A`)** | La subclase *es una* variación de la base: reutiliza y especializa. |
| **Composición (`HAS-A`)** | La clase *tiene* objetos de otras: se monta con partes intercambiables. |
| **Regla de oro** | Prefiere composición; usa herencia solo cuando la relación `IS-A` es real y estable. |

## ¿Qué viene después?

En el siguiente punto veremos los principios SOLID, la brújula que guía estas decisiones de diseño.

## Buenas prácticas

- [ ] Distinguir en un diagrama si una flecha es `IS-A` (herencia) o `HAS-A` (composición)
- [ ] Explicar por qué la herencia profunda y la jerarquía rígida son un antipatrón
- [ ] Preferir la composición cuando la relación no sea de «ser una variación de»
- [ ] Combinar composición con interfaces para intercambiar implementaciones (DIP)
