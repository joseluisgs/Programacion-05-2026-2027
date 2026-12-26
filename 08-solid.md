- [8. Principios SOLID](#8-principios-solid)
  - [8.1. ¿Qué son los principios SOLID?](#81-qué-son-los-principios-solid)
    - [Síntesis visual](#síntesis-visual)
    - [S - Single responsibility principle (responsabilidad única)](#s---single-responsibility-principle-responsabilidad-única)
    - [O - Open/closed principle (abierto/cerrado)](#o---openclosed-principle-abiertocerrado)
    - [L - Liskov substitution principle (sustitución de liskov)](#l---liskov-substitution-principle-sustitución-de-liskov)
    - [I - Interface segregation principle (segregación de interfaces)](#i---interface-segregation-principle-segregación-de-interfaces)
    - [D - Dependency inversion principle (inversión de dependencias)](#d---dependency-inversion-principle-inversión-de-dependencias)
    - [Síntesis y guía didáctica](#síntesis-y-guía-didáctica)
  - [8.2. Ejemplo completo aplicando SOLID](#82-ejemplo-completo-aplicando-solid)
  - [¿Qué viene después?](#qué-viene-después)
  - [Buenas prácticas](#buenas-prácticas)



# 8. Principios SOLID

> 💡 **Punto de partida:** Has escrito clases, herencia e interfaces… pero ¿cómo decides *dónde* acaba una clase y empieza otra? ¿Por qué añadir un caso nuevo obliga a tocar código que ya funcionaba? Los principios SOLID son las cinco reglas de diseño que usan los equipos profesionales para que su código sobreviva a los años y a los compañeros.

En este punto aprenderás los cinco principios SOLID con su significado, su aplicación práctica y un ejemplo completo donde trabajan juntos.

**Objetivos de aprendizaje:**

- Explicar el significado de cada letra de SOLID
- Reconocer en código real el cumplimiento (o el incumplimiento) de cada principio
- Aplicar los cinco principios en un ejemplo completo de notificaciones
- Recordar la nemotécnica que los resume en una frase

## 8.1. ¿Qué son los principios SOLID?

Los principios **SOLID** son la base del diseño profesional en programación orientada a objetos. Aplicarlos te ayuda a crear sistemas **robustos**, **mantenibles**, **flexibles** y **escalables**.
SOLID es un acrónimo de:
- **S**: Single Responsibility Principle (Responsabilidad Única)
- **O**: Open/Closed Principle (Abierto/Cerrado)
- **L**: Liskov Substitution Principle (Sustitución de Liskov)
- **I**: Interface Segregation Principle (Segregación de Interfaces)
- **D**: Dependency Inversion Principle (Inversión de Dependencias)

📌 **Ejemplo real:** En Netflix, la lógica de recomendaciones, la de facturación y la de reproducción viven en módulos separados: si mañana cambian el algoritmo de recomendaciones, no tocan ni la facturación ni el reproductor. Eso es SRP (y OCP) funcionando en producción.

### Síntesis visual

| Letra | Principio             | Concepto Clave                                        |
| :---: | :-------------------- | :---------------------------------------------------- |
| **S** | Single Responsibility | Una clase, una razón para cambiar.                    |
| **O** | Open/Closed           | Abierto a extensión, cerrado a modificación.          |
| **L** | Liskov Substitution   | Las subclases deben comportarse como sus padres.      |
| **I** | Interface Segregation | Interfaces pequeñas y específicas > Interfaz gigante. |
| **D** | Dependency Inversion  | Depender de abstracciones, no de concreciones.        |

### S - Single responsibility principle (responsabilidad única)

**Teoría:**
Cada clase debe tener **una sola razón para cambiar**, es decir, debe encargarse de una única responsabilidad dentro del sistema. Si una clase gestiona más de un motivo de cambio, será más difícil de mantener y extender.

**Ejemplo MAL diseñado (violando SRP):**

```csharp
public class Reporte
{
    public void Generar()
    {
        Console.WriteLine("Reporte generado");
    }
    public void Imprimir()
    {
        Console.WriteLine("Reporte impreso");
    }
}
```

```mermaid
classDiagram
    class Reporte { +Generar() 
    +Imprimir() }
    note for Reporte "Viola SRP: Generación + Presentación"
```

> Aquí, la clase `Reporte` genera e imprime el reporte – **dos responsabilidades**.

**Ejemplo BIEN diseñado (aplicando SRP):**

```csharp
public class Reporte
{
    public void Generar()
    {
        Console.WriteLine("Reporte generado");
    }
}

public class Impresora
{
    public void Imprimir(Reporte reporte)
    {
        Console.WriteLine("Imprimiendo reporte...");
    }
}
```

```mermaid
classDiagram
    class Reporte { +Generar() }
    class Impresora { +Imprimir(Reporte) }
    Impresora ..> Reporte : usa
```

> Ahora cada clase tiene UNA responsabilidad. `Reporte` solo genera, `Impresora` solo imprime.

### O - Open/closed principle (abierto/cerrado)

**Teoría:**
Las entidades (clases, módulos, funciones) deben estar **abiertas para extensión** pero **cerradas para modificación**. Cuando añades nuevos comportamientos, lo haces **extendiendo** (heredando, agregando), no cambiando el código existente.

**Ejemplo MAL diseñado:**

```csharp
public class CalculadoraDeAreas
{
    public double AreaTotal(object[] figuras)
    {
        double area = 0;
        foreach (var figura in figuras)
        {
            if (figura is Circulo c)
                area += Math.PI * c.Radio * c.Radio;
            else if (figura is Cuadrado cu)
                area += cu.Lado * cu.Lado;
        }
        return area;
    }
}
```

```mermaid
classDiagram
    class CalculadoraDeAreas { +AreaTotal(figuras) }
    note for CalculadoraDeAreas "Viola OCP: hay que modificarla\npara cada nueva figura"
```

> Cada vez que se añade una nueva figura, hay que modificar el método: **violación OCP**.

**Ejemplo BIEN diseñado:**

```csharp
public abstract class Forma
{
    public abstract double Area();
}

public class Circulo : Forma
{
    public double Radio { get; set; }
    public override double Area()
    {
        double a = Math.PI * Radio * Radio;
        Console.WriteLine($"Área círculo: {a}");
        return a;
    }
}

public class Cuadrado : Forma
{
    public double Lado { get; set; }
    public override double Area()
    {
        double a = Lado * Lado;
        Console.WriteLine($"Área cuadrado: {a}");
        return a;
    }
}

// Uso
Forma[] formas = { new Circulo { Radio = 2 }, new Cuadrado { Lado = 3 } };
double areaTotal = 0;
foreach (var forma in formas)
    areaTotal += forma.Area();
Console.WriteLine($"Área total: {areaTotal}");

```

```mermaid
classDiagram
    class Forma { <<abstract>> +Area()* }
    class Circulo { +Area() }
    class Cuadrado { +Area() }
    Forma <|-- Circulo
    Forma <|-- Cuadrado
```

> Ahora puedes añadir nuevas figuras **sin modificar** la clase de cálculo. Esta está **abierta para extensión** pero **cerrada para modificación**.

### L - Liskov substitution principle (sustitución de liskov)

**Teoría:**
Si una clase B es una subclase de A, entonces deberías poder sustituir A por B **sin alterar el funcionamiento** del programa.
Nunca crees una subclase que **rompa las expectativas** del comportamiento de la clase base. Si no puedes garantizar esto, probablemente la herencia no es adecuada o el diseño debe ser revisado.

**Ejemplo que VIOLA Liskov:**

```csharp
public class Pajaro
{
    public virtual void Volar()
    {
        Console.WriteLine("El pájaro vuela");
    }
}

public class Pinguino : Pajaro
{
    public override void Volar()
    {
        throw new NotSupportedException("El pingüino no vuela");
    }
}

// Uso: se debería poder sustituir Pajaro por Pinguino, pero no funciona: no cumple Liskov
Pajaro p = new Pinguino();
try
{
    p.Volar(); // Excepción inesperada
}
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

```mermaid
classDiagram
    class Pajaro { +Volar() }
    class Pinguino { +Volar() "Excepción!" }
    Pajaro <|-- Pinguino
    note for Pinguino "Viola LSP: no puede sustituir al padre"
```

> ¡Un Pinguino no se puede comportar como un Pajaro!
> Hay que replantear el diseño, quizás con interfaces que separen capacidades.

**Solución con interfaces (aplicando Liskov):**

```csharp
public interface IPajaro { }
public interface IPajaroVolador : IPajaro
{
    void Volar();
}

public class Aguila : IPajaroVolador
{
    public void Volar() => Console.WriteLine("El águila vuela");
}

public class Pinguino : IPajaro
{
    public void Nadar() => Console.WriteLine("El pingüino nada");
}

// Ahora verás que no hay violación de Liskov
IPajaroVolador pajaroVolador = new Aguila();
pajaroVolador.Volar(); // Funciona perfectamente, donde se espera un IPajaroVolador se usa un Aguila y no hay violación.

```

```mermaid
classDiagram
    class IPajaro { <<interface>> }
    class IPajaroVolador { <<interface>> +Volar() }
    class Aguila { +Volar() }
    class Pinguino { +Nadar() }
    IPajaro <|-- IPajaroVolador
    IPajaroVolador <|.. Aguila
    IPajaro <|.. Pinguino
```

### I - Interface segregation principle (segregación de interfaces)

**Teoría:**
Ninguna clase debe verse obligada a implementar métodos que no necesita. Es mejor usar **interfaces pequeñas y especializadas** que una grande y generalista.

**MAL diseño (violando ISP):**

```csharp
public interface IMultifuncion
{
    void Imprimir();
    void Escanear();
}

public class ImpresoraSimple : IMultifuncion
{
    public void Imprimir() => Console.WriteLine("Imprimiendo");
    public void Escanear()
    {
        throw new NotSupportedException("No puede escanear");
    }
}
```

```mermaid
classDiagram
    class IMultifuncion { <<interface>> 
    +Imprimir() 
    +Escanear() }
    class ImpresoraSimple { +Imprimir() 
    +Escanear() "Excepción!" }
    IMultifuncion <|.. ImpresoraSimple
```

**BIEN diseñado (aplicando ISP):**

```csharp
public interface IImpresora
{
    void Imprimir();
}
public interface IEscaner
{
    void Escanear();
}

public class Impresora : IImpresora
{
    public void Imprimir() => Console.WriteLine("Imprimiendo documento");
}
public class Multifuncion : IImpresora, IEscaner
{
    public void Imprimir() => Console.WriteLine("Imprimiendo");
    public void Escanear() => Console.WriteLine("Escaneando");
}

var impresora = new Impresora();
impresora.Imprimir(); // "Imprimiendo documento"
var multifuncion = new Multifuncion();
multifuncion.Imprimir(); // "Imprimiendo"
multifuncion.Escanear(); // "Escaneando"

```

```mermaid
classDiagram
    class IImpresora { <<interface>> 
    +Imprimir() }
    class IEscaner { <<interface>> 
    +Escanear() }
    class Impresora { +Imprimir() }
    class Multifuncion { +Imprimir() 
    +Escanear() }
    IImpresora <|.. Impresora
    IImpresora <|.. Multifuncion
    IEscaner <|.. Multifuncion
```

> Ahora cada clase implementa **únicamente** lo que necesita.

### D - Dependency inversion principle (inversión de dependencias)

**Teoría:**
Las clases **no deben depender de implementaciones concretas**, sino de abstracciones (interfaces). Esto permite **facilitar cambios, testear y desacoplar** el sistema.

**MAL diseño (violación DIP):**

```csharp
public class MotorGasolina
{
    public void Encender() => Console.WriteLine("Motor gasolina encendido");
}
public class Automovil
{
    private MotorGasolina motor = new MotorGasolina(); // Acoplamiento fuerte, porque se hace dentro y no puedes cambiar el tipo!!!
    public void Arrancar() => motor.Encender();
}
```

```mermaid
classDiagram
    class Automovil { -MotorGasolina motor }
    class MotorGasolina { +Encender() }
    Automovil --> MotorGasolina : Acoplamiento fuerte
```

> No puedes cambiar el tipo de motor sin modificar el código de `Automovil`. Usa interfaces para desacoplar y cumplir DIP (Dependency Inversion Principle) por construcción.

```mermaid
classDiagram
    class Coche {
        -IMotor motor
        +Arrancar()
    }
    class IMotor {
        <<interface>>
        +Encender()
    }
    class MotorGasolina {
        +Encender()
    }
    class MotorElectrico {
        +Encender()
    }

    Coche --> IMotor : Depende de
    IMotor <|.. MotorGasolina
    IMotor <|.. MotorElectrico
```

**BIEN diseñado (aplicando DIP):**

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
public class Automovil
{
    private IMotor motor;
    public Automovil(IMotor motor)
    {
        this.motor = motor;
    }
    public void Arrancar() => motor.Encender();
}
// Uso:
Automovil auto1 = new Automovil(new MotorGasolina());
Automovil auto2 = new Automovil(new MotorElectrico());
auto1.Arrancar(); // Motor gasolina encendido
auto2.Arrancar(); // Motor eléctrico encendido
```
> Ahora puedes cambiar la dependencia **sin tocar ni una línea** en la clase `Automovil`. Inyectas la dependencia por el constructor y además usas una interface para desacoplar y polimorfismo. Aplicas inyección de dependencias.

### Síntesis y guía didáctica

**Aplicar SOLID en tu diseño OO te permite:**
- Escribir código mantenible y flexible.
- Facilitar la prueba unitaria y la evolución.
- Desacoplar módulos y funciones, facilitando la extensión futura.
- Evitar anti-patrones como el God Object, la jerarquía profunda, la rigidez o la duplicación de lógica.

**Recuerda:**
- **SRP**: Una clase = Una responsabilidad.
- **OCP**: El código se extiende, NO se modifica.
- **LSP**: Los subtipos se pueden usar donde se espera la clase base.
- **ISP**: Interfaces pequeñas y funcionales.
- **DIP**: Depender siempre de abstracciones (interfaces).


## 8.2. Ejemplo completo aplicando SOLID

Vamos a ver los cinco principios trabajando juntos en un sistema de notificaciones sencillo: una interface pequeña, notificadores intercambiables y un usuario que no se entera de qué notificador lleva dentro.

```csharp
public interface INotificador
{
    void Notificar(string mensaje);
}

public class EmailNotificador : INotificador
{
    public void Notificar(string mensaje)
    {
        Console.WriteLine($"Enviando email: {mensaje}");
    }
}

public class SMSNotificador : INotificador
{
    public void Notificar(string mensaje)
    {
        Console.WriteLine($"Enviando SMS: {mensaje}");
    }
}

public class Usuario
{
    private readonly INotificador notificador;

    public Usuario(INotificador notificador)
    {
        this.notificador = notificador;
    }

    public void Registrar(string nombre)
    {
        // Lógica de registro...
        notificador.Notificar($"Usuario {nombre} registrado exitosamente.");
    }
}

public class UsuarioConModificacionDeNotificador
{
    private INotificador notificador;

    public UsuarioConModificacionDeNotificador(INotificador notificador)
    {
        this.notificador = notificador;
    }

    public void CambiarNotificador(INotificador nuevoNotificador)
    {
        this.notificador = nuevoNotificador;
    }

    public void Registrar(string nombre)
    {
        // Lógica de registro...
        notificador.Notificar($"Usuario {nombre} registrado exitosamente.");
    }
}

// Uso
INotificador emailNotificador = new EmailNotificador();
Usuario usuario = new Usuario(emailNotificador);
usuario.Registrar("Juan Pérez");

UsuarioConModificacionDeNotificador usuario2 = new UsuarioConModificacionDeNotificador(emailNotificador);
usuario2.Registrar("Ana Gómez");
usuario2.CambiarNotificador(new SMSNotificador());
usuario2.Registrar("Ana Gómez");

```

```mermaid
classDiagram
    class INotificador { <<interface>> +Notificar() }
    class EmailNotificador { +Notificar() }
    class SMSNotificador { +Notificar() }
    class Usuario { -INotificador notificador +Registrar() }
    INotificador <|.. EmailNotificador
    INotificador <|.. SMSNotificador
    Usuario --> INotificador
```

Análisis de los principios SOLID aplicados:
- **SRP**: `Usuario` solo se encarga de la lógica de registro, `EmailNotificador` y `SMSNotificador` solo de notificar. Cada clase tiene una única responsabilidad.
- **OCP**: Puedes añadir nuevos tipos de notificadores sin modificar `Usuario`. Esto cumple el principio abierto/cerrado ya que `Usuario` está cerrado para modificaciones pero abierto para extensiones.
- **LSP**: Cualquier implementación de `INotificador` puede ser usada en lugar de otra sin alterar el comportamiento esperado de `Usuario`. Esto cumple el principio de sustitución de Liskov y asegura que las clases derivadas pueden sustituir a la base sin problemas.
- **ISP**: `INotificador` es una interfaz pequeña y específica. Las clases que la implementan no están obligadas a implementar métodos que no necesitan. Se puede tener múltiples interfaces si es necesario.
- **DIP**: `Usuario` depende de la abstracción `INotificador`, no de implementaciones concretas. Esto permite cambiar el tipo de notificador sin modificar `Usuario`. De hecho puedes inyectar cualquier implementación de `INotificador`, ver el caso de `UsuarioConModificacionDeNotificador` que permite cambiar el notificador en tiempo de ejecución.


**En conclusión, dominar SOLID es el primer paso hacia el diseño profesional de aplicaciones orientadas a objetos.**

> 💡 **Truco:** Pregunta típica de examen: «¿Qué principio SOLID es más importante?»
> **Respuesta:** Todos son importantes, pero **DIP (Inversión de Dependencia)** es el más transformador. Si aplicas DIP correctamente, los demás principios suelen seguir naturalmente.

```csharp
// EJEMPLO COMPLETO: Sistema de notificaciones con TODOS los principios SOLID
// Aplica: SRP, OCP, LSP, ISP, DIP

// 1. INTERFACES PEQUEÑAS (ISP - Interface Segregation)
public interface IEnviable { void Enviar(string destinatario, string mensaje); }
public interface IRegistrable { void Registrar(string nombre); }

// 2. CONTRATOS ABIERTOS A EXTENSIÓN (OCP - Open/Closed)
public interface INotificador
{
    void Notificar(string mensaje);
}

// 3. RESPONSABILIDAD ÚNICA (SRP - Single Responsibility)
public class EmailService : IEnviable
{
    public void Enviar(string destinatario, string mensaje) => 
        Console.WriteLine($"EMAIL a {destinatario}: {mensaje}");
}

public class SMSService : IEnviable
{
    public void Enviar(string destinatario, string mensaje) => 
        Console.WriteLine($"SMS a {destinatario}: {mensaje}");
}

// 4. INVERSIÓN DE DEPENDENCIA (DIP - Dependency Inversion)
// Dependemos de abstracciones (IEnviable), no de concreciones
public class NotificadorEmail : INotificador
{
    private readonly IEnviable _emailService;
    
    public NotificadorEmail(IEnviable emailService)  // Inyección
    {
        _emailService = emailService;
    }
    
    public void Notificar(string mensaje) => 
        _emailService.Enviar("cliente@email.com", mensaje);
}

// 5. SUSTITUIBLE (LSP - Liskov Substitution)
// Cualquier IEnviable puede sustituirse
public class Usuario
{
    private readonly INotificador _notificador;
    
    public Usuario(INotificador notificador)  // Acepta CUALQUIER notificador
    {
        _notificador = notificador;
    }
    
    public void Registrar(string nombre)
    {
        Console.WriteLine($"Registrando usuario: {nombre}");
        _notificador.Notificar($"Usuario {nombre} registrado");
    }
}

// USO: (Flexible) - Puedo cambiar componentes sin modificar Usuario
var emailService = new EmailService();
var notificador = new NotificadorEmail(emailService);
var usuario = new Usuario(notificador);

usuario.Registrar("Ana");
// Registrando usuario: Ana
// EMAIL a cliente@email.com: Usuario Ana registrado
```

```mermaid
flowchart TB
    subgraph "SOLID en acción"
        subgraph "Usuario (Alto nivel)"
            A["Usuario\n- INotificador"] --> B[¿Qué notificador?]
        end
        
        subgraph "Capa de abstracción"
            B --> C["INotificador\n(Contrato)"]
        end
        
        subgraph "Implementaciones (Bajo nivel)"
            C --> D["NotificadorEmail\n- IEnviable"]
            C --> E["NotificadorSMS\n- IEnviable"]
            C --> F["NotificadorSlack\n- IEnviable"]
        end
    end
    
    style C fill:#2196F3,color:#fff
    style D fill:#4CAF50,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#4CAF50,color:#fff
```

> 💡 **Truco:** Regla nemotécnica SOLID:
> - **S** = **S**olo una cosa (cada clase)
> - **O** = **O**tra cosa nueva = **O**tra clase (extiende, no modifiques)
> - **L** = **L**as subclases en lugar de la clase base (sustitución)
> - **I** = **I**nterfaces pequeñas (no gordas)
> - **D** = **D**epende de abstracciones (no de clases concretas)

> 📝 **Nota:** La diferencia entre un programador junior y uno senior no es saber escribir código, sino saber estructurarlo. SOLID te da las reglas; la experiencia te dice cuándo romperlas.

---

**Resumen del punto:**

| Principio | Regla en una frase |
|-----------|---------------------|
| **S** (SRP) | Una clase, una razón para cambiar. |
| **O** (OCP) | Abierto a extensión, cerrado a modificación. |
| **L** (LSP) | Las subclases sustituyen a la base sin romper nada. |
| **I** (ISP) | Interfaces pequeñas y específicas. |
| **D** (DIP) | Depende de abstracciones, no de concreciones. |

## ¿Qué viene después?

En el siguiente punto veremos cómo modelar los resultados de un dominio con `Result` frente a las excepciones.

## Buenas prácticas

- [ ] Explicar cada letra de SOLID con un ejemplo propio en una frase
- [ ] Detectar una clase con más de una responsabilidad (SRP) y proponer cómo separarla
- [ ] Añadir un caso nuevo sin modificar código existente (OCP)
- [ ] Escribir interfaces pequeñas en lugar de una interfaz gigante (ISP)
- [ ] Pedir siempre abstracciones por constructor, nunca clases concretas (DIP)
