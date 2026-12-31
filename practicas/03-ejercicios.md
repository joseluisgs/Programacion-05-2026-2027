## Ejercicios de programación avanzada orientada a objetos (POO)

- [Ejercicios de programación avanzada orientada a objetos (POO)](#ejercicios-de-programación-avanzada-orientada-a-objetos-poo)
  - [Herencia](#herencia)
    - [1. Mundo animal.](#1-mundo-animal)
    - [2. Vehículos.](#2-vehículos)
    - [3. Ítems de biblioteca.](#3-ítems-de-biblioteca)
    - [4. Currantes.](#4-currantes)
    - [5. Cuentas bancarias.](#5-cuentas-bancarias)
  - [Clases abstractas e interfaces](#clases-abstractas-e-interfaces)
    - [6. Animales.](#6-animales)
    - [7. Currando otra vez.](#7-currando-otra-vez)
  - [Polimorfismo](#polimorfismo)
    - [8. Animales.](#8-animales)
    - [9. Biblioteca.](#9-biblioteca)
- [Ejercicios adicionales para investigación y práctica avanzada](#ejercicios-adicionales-para-investigación-y-práctica-avanzada)
  - [10. Aplicación del principio abierto/cerrado (OCP)](#10-aplicación-del-principio-abiertocerrado-ocp)
  - [11. Composición y diseño desacoplado (DIP)](#11-composición-y-diseño-desacoplado-dip)
  - [12. Jerarquía sellada con registros (`record`)](#12-jerarquía-sellada-con-registros-record)
- [Ejercicios nuevos: tipos union, `Result` y C# 15](#ejercicios-nuevos-tipos-union-result-y-c-15)
  - [13. Tipos union en una app de mensajes](#13-tipos-union-en-una-app-de-mensajes)
  - [14. Jerarquía cerrada con `closed` (C# 15)](#14-jerarquía-cerrada-con-closed-c-15)
  - [15. La misma operación con excepciones y con `Result`](#15-la-misma-operación-con-excepciones-y-con-result)
  - [16. Unión de dominio granular frente a jerarquía de errores](#16-unión-de-dominio-granular-frente-a-jerarquía-de-errores)
  - [17. CRUD completo: repositorio, validador y servicio](#17-crud-completo-repositorio-validador-y-servicio)
  - [18. Paso de parámetros: `ref`, `out` e `in`](#18-paso-de-parámetros-ref-out-e-in)
  - [19. Un `.csproj` de calidad](#19-un-csproj-de-calidad)


### Herencia

#### 1. Mundo animal.
Vamos a realizar una estructura de clases en la que queden reflejados los dos tipos de animales domésticos principales: perros y gatos.

**Requisitos Comunes:**
Todos los animales deben tener un nombre, una raza, un peso y un color.

**Métodos Comunes:**
Los métodos `vacunar`, `comer` y `dormir` son comunes para todos los animales.

**Especializaciones y Polimorfismo:**
Los métodos `hacerRuido` y `hacerCaso` serán sobreescritos en las especializaciones:
*   **Perros:** `hacerRuido` será un ladrido. `hacerCaso` será un método *boolean* que devolverá *true* el 90% de las veces. Tendrán un método particular: `sacarPaseo`.
*   **Gatos:** `hacerRuido` será un maullido. `hacerCaso` será un 5% de las veces. Tendrán un método particular: `toserBolaPelo`.

#### 2. Vehículos.
Usando como base la clase realizada en el ejercicio anterior, renómbrala como `Vehículo`. Se deben definir tres tipos de vehículos: turismos, camiones y motocicletas.

**Especializaciones:**
*   **Turismos:** Interesa saber: número de plazas y el método propio `tipodeUso` (profesional o particular).
*   **Camiones:** Atributo peso máximo autorizado y el método `esMercanciaPeligrosa` (tipo *boolean*).
*   **Motos:** Atributo cilindrada y el método `necesitaCarnet` (tipo *boolean*; a partir de 125 CC necesita carnet).

#### 3. Ítems de biblioteca.
Debemos definir la clase `Ficha` diseñada para manipular objetos de una biblioteca (libros, revistas, DVD, etc.).

**Clase Base (`Ficha`):**
Todos estos objetos pueden tener en común un número que los identifique y un título. La clase debe contener esa información y los métodos para manejarla.

**Clases Derivadas:**
*   **Libro:** Tendrá las características de `Ficha` más autor y editorial.
*   **Revistas:** Tendrán información particular como: número de la revista y año de publicación.
*   **DVD:** Necesitarán saber: director, año y tipo (“película”, “documental”, etc...).

Define la clase base y clases derivadas necesarias, así como los métodos que creas convenientes.

#### 4. Currantes.
Tenemos tres tipos de trabajadores en nuestra empresa: Fijos, PorHoras y AComisión.

**Clase Base (`Trabajador`):**
Podría interesar hacer una clase general `Trabajador` que sirva de base para los tres tipos, ya que existen atributos comunes (nombre, apellidos).

**Clases Derivadas y Atributos Específicos:**
*   **Fijos:** nombre, apellidos y sueldo.
*   **PorHoras:** nombre, apellidos, horas, sueldohora.
*   **AComision:** nombre, apellidos, ventas y porcentaje.

Crea las clases que creas necesarias.

#### 5. Cuentas bancarias.
Heredando de una clase "cuenta" (realizada en ejercicios anteriores), vamos a crear dos nuevas clases derivadas: `CuentaAhorro` y `CuentaCorriente`.

**Clases Derivadas y Requisitos:**
*   **CuentaAhorro:** Tienen una cuota de mantenimiento y un interés anual. Se deben implementar métodos que permitan saber el saldo nuevo si aplicamos ese interés y que resten al saldo la cuota de mantenimiento cuando sea necesario.
*   **CuentaCorriente:** Nos permite hacer transacciones y movimientos de cuenta (por ejemplo domiciliaciones). Tenemos que manejar la siguiente información: porcentaje cobrado por transacción, el número de transacciones y las transacciones en sí (día, mes y año de la transacción, concepto e importe). Para esta última clase, quizás haga falta definir una nueva clase `Transacción`.

### Clases abstractas e interfaces

#### 6. Animales.
Sobre el ejercicio de animales domésticos (Ejercicio 1), realiza las siguientes variaciones:

**Requisitos de Abstracción:**
Los métodos `comer`, `dormir` y `hacerRuido` deben ser obligatorios para cualquier nuevo animal doméstico que se añada.

**Experimentación:**
Crea la clase `Elefante` que herede de la anterior y que incluya los métodos obligatorios (el elefante barrita).

**Análisis de Diseño:**
Realiza el ejercicio en dos supuestos:
1.  La clase `Animal` no se instancie nunca (usa clases abstractas).
2.  La clase `Animal` sí se pueda instanciar (usa métodos virtuales).

#### 7. Currando otra vez.
Para el ejercicio cuatro (Currantes), diseña el método `calculaSalario` que será obligatorio para cualquier currante que se añada.

**Nuevo Tipo y Abstracción:**
Incluye un nuevo tipo de currante: `Becario`, que debe implementar `calculaSalario` (devolverá 100, siempre).

**Análisis de Diseño y Atributos Comunes:**
Diseña el ejercicio en el supuesto de que haga falta instanciar la clase base y en el supuesto que no. En cualquier caso, los currantes `PorHoras` y `Becarios` tendrán un valor común: `TIEMPO`.

### Polimorfismo

#### 8. Animales.
Usando la estructura de clases de animales domésticos (Ejercicio 1 y 6), vamos a diseñar una simulación de un parque.

**Simulación:**
En este parque, dividido en sectores, solo cabe un animal doméstico por sector.
*   Cada 10 segundos aparece un animal nuevo que se sitúa en una posición libre del parque; si no hubiera, el animal se va.
*   Cada 2 segundos los animales del parque hacen algunas de las acciones habituales: `comer`, `dormir` o `hacerRuido`, al azar.
*   Cada 15 segundos un animal cambia de posición a otra adyacente. Si no hay hueco libre no se mueve.
*   Cada 20 segundos alguno de los animales abandona el parque con una probabilidad del 50%.

#### 9. Biblioteca.
Define la estructura necesaria que permita manejar los datos de una biblioteca. En dicha biblioteca tendremos libros, DVD’s y revistas (tal y como se definieron en el ejercicio 3).

**Diseño de Menú:**
Diseña el siguiente menú para interactuar con la colección de ítems:
1.  Añadir ítem (preguntará qué tipo de ítem es y lo añadirá con sus datos a la biblioteca).
2.  Buscar ítem.
3.  Eliminar ítem.
4.  Listado de la biblioteca.
5.  Salir.

***

## Ejercicios adicionales para investigación y práctica avanzada

Los siguientes ejercicios están diseñados para complementar la práctica de los conceptos de Herencia, Interfaces, Polimorfismo, Composición y Principios SOLID (como se describe en las fuentes).

### 10. Aplicación del principio abierto/cerrado (OCP)
El Principio Abierto/Cerrado (OCP) establece que las entidades de software deben estar abiertas para extensión, pero cerradas para modificación.

**Tarea:**
Modele un sistema de cálculo de impuestos donde la lógica de la clase principal (`CalculadoraImpuestos`) no deba modificarse cuando se añada un nuevo tipo de impuesto.

**Implementación Requerida:**
1.  Defina una interfaz `IImpuesto` que contenga el método `CalcularImpuesto()`.
2.  Implemente dos clases concretas: `ImpuestoIVA` e `ImpuestoIRPF`, que implementen la interfaz.
3.  Cree la clase `CalculadoraImpuestos` con un método `CalcularTotal(IImpuesto impuesto, decimal baseImponible)`.
4.  Demuestre que al agregar un tercer tipo de impuesto (`ImpuestoEcologico`), solo necesita crear una nueva clase derivada sin modificar `CalculadoraImpuestos`.

**Análisis:**
Explique cómo el uso del polimorfismo y las interfaces permite a la `CalculadoraImpuestos` estar cerrada a modificaciones, satisfaciendo el OCP.

### 11. Composición y diseño desacoplado (DIP)

La composición es generalmente preferible a la herencia para modelar una relación "Tiene un" (`HAS-A`), ya que reduce el acoplamiento fuerte y facilita el Principio de Inversión de Dependencias (DIP).

**Tarea:**
Diseñe un sistema de mensajería donde la clase de alto nivel (`GestorNotificaciones`) no dependa de implementaciones concretas de bajo nivel.

**Implementación Requerida:**
1.  Defina una interfaz `IMensajero` (la abstracción).
2.  Implemente dos clases concretas de mensajería: `MensajeroEmail` y `MensajeroSMS` (las implementaciones concretas).
3.  Cree la clase `GestorNotificaciones` (el módulo de alto nivel). Asegúrese de que reciba la implementación de `IMensajero` a través del constructor (Inyección de Dependencias).
4.  Muestre cómo se puede cambiar el tipo de mensajería utilizado por `GestorNotificaciones` en tiempo de ejecución (inyectando Email o SMS) sin modificar la lógica interna del gestor.

**Análisis:**
Justifique cómo el uso de interfaces y la inyección por composición cumple con el DIP, ya que el módulo de alto nivel depende de una abstracción (`IMensajero`) y no de detalles concretos.

### 12. Jerarquía sellada con registros (`record`)

C# soporta la Jerarquía Sellada para definir un conjunto cerrado de tipos derivados, y los tipos `record` son ideales para modelar datos inmutables y proporcionar igualdad basada en valores.

**Tarea:**
Modele los posibles resultados de una operación de API utilizando una Jerarquía Sellada, aprovechando los `record` para definir los estados de datos inmutables.

**Implementación Requerida:**
1.  Defina una clase base abstracta (`ResultOperacion`).
2.  Defina las siguientes clases derivadas utilizando el tipo `record` y marcándolas como `sealed`:
    *   `Exito` (contiene el resultado o datos).
    *   `Error` (contiene un mensaje de error y un código de estado).
    *   `NoEncontrado`.
3.  Implemente una función que devuelva un `ResultOperacion`.
4.  Utilice una expresión `switch` con *pattern matching* para consumir el resultado de la operación.

**Análisis:**
Explique cómo esta combinación de `sealed` y `record` asegura el **control exhaustivo**. Si se intentara añadir un nuevo tipo de resultado (`Timeout`) y se olvidara actualizar el `switch`, ¿qué beneficio de seguridad proporciona la jerarquía sellada al compilador?


## Ejercicios nuevos: tipos union, `Result` y C# 15

Los siguientes ejercicios cubren las partes nuevas de la unidad: **tipos union** (punto 6), **jerarquías cerradas con `closed`** (punto 2), **`Result` frente a excepciones** (punto 9), **repositorio y servicios** (punto 10) y **los aspectos de C# del punto 11**.

### 13. Tipos union en una app de mensajes

**Tarea:**
Modela los mensajes de una aplicación de chat con un tipo `union` de C# 15, en lugar de usar `object` o una jerarquía de clases.

**Implementación requerida:**
1.  Declara `public union Mensaje(Texto, Foto, Video);` con sus tipos de caso (usa `record` para cada uno y añade los datos propios de cada caso: autor y contenido en `Texto`, resolución en `Foto`, duración en `Video`).
2.  Escribe un método que reciba un `Mensaje` y muestre por consola cómo se procesa cada caso con una expresión `switch` **sin brazo `default`**.
3.  Añade un cuarto caso (por ejemplo, `Audio`) y observa qué error da el compilador hasta que actualices el `switch`.

**Análisis:**
Explica qué le aporta el programa al tipo de retorno respecto al uso de `object`, qué error mostraría el compilador si falta un caso (CS8509) y por qué una `interface` no encajaría aquí si los casos no comparten comportamiento.

### 14. Jerarquía cerrada con `closed` (C# 15)

**Tarea:**
Modela el mismo dominio dos veces: con `sealed` (la forma clásica) y con `closed` (la novedad de C# 15).

**Implementación requerida:**
1.  Define una jerarquía de tipos de cuenta (o de vehículos) con clase base, subclases `sealed` y un `switch` exhaustivo sobre el tipo base.
2.  Reescribe la misma jerarquía usando la jerarquía `closed` de C# 15.
3.  Intenta añadir un tipo nuevo fuera de la jerarquía y anota qué error produce en cada versión.

**Análisis:**
Compara ambas formas: qué garantías da cada una, en qué se diferencian respecto a la exhaustividad del `switch` y qué gana el código al declarar el conjunto como cerrado.

### 15. La misma operación con excepciones y con `Result`

**Tarea:**
Implementa la misma operación de negocio dos veces: una con excepciones y otra con un resultado tipado.

**Implementación requerida:**
1.  Escribe un método `Retirar(saldo, cantidad)` (o el equivalente en tu dominio) que lance excepciones personalizadas cuando el saldo es insuficiente o la cantidad no es válida, y llámalo con `try/catch`.
2.  Reescribe el MISMO método devolviendo una unión de dominio con un caso por desenlace (por ejemplo, `RetiroRealizado`, `SinSaldo`, `CantidadInvalida`), y consume el resultado con un `switch` sin `default`.
3.  No olvides el matiz: si dentro del método fallara una dependencia (p. ej. la base de datos), esa seguiría siendo excepción.

**Análisis:**
Compara las firmas resultantes, el trabajo de cada llamante y lo que descubre el compilador en cada versión. Aplica la regla: «excepción = excepcional; `Result` = negocio».

### 16. Unión de dominio granular frente a jerarquía de errores

**Tarea:**
Compara las dos formas de modelar resultados que vimos en los puntos 9 y 10.

**Implementación requerida:**
1.  Reutiliza la unión granular del ejercicio anterior y escríbela también: si es `public union ResultRetiro(RetiroRealizado, SinSaldo, CantidadInvalida);`, los tres son casos planos de la unión.
2.  Reescribe los errores agrupándolos en **una jerarquía** en su carpeta `Errors/`: `public abstract record RetiroError(string Codigo, string Mensaje)` con `SinSaldo` y `CantidadInvalida` como `sealed` anidados, y deja la unión solo con el caso de éxito y la raíz del error (`public union ResultRetiro(RetiroRealizado, RetiroError);`), con un `record Exito;` vacío donde no haya dato que transportar.
3.  Propaga el resultado de un validador a un servicio y de ahí a un controlador en las DOS variantes.

**Análisis:**
Explica qué gana cada versión: la unión plana documenta el dominio de una capa, pero la jerarquía **reutiliza el error en todas las capas** y permite un solo brazo en el `switch` (y abrirlo con `case RetiroError.SinSaldo s` cuando necesites los datos). Recuerda que, sin genéricos, cada forma de éxito necesita su unión; en la unidad siguiente, `Result<T>` lo unifica todo.

### 17. CRUD completo: repositorio, validador y servicio

**Tarea:**
Monta la cadena completa de una entidad (alumnos, libros, productos…), igual que harás en las prácticas 5 y 6.

**Implementación requerida:**
1.  Interfaz de repositorio con las operaciones CRUD, donde `Obtener` devuelve `Entidad?` (`null` si no existe), más una implementación en memoria.
2.  Validador que devuelve `Result` con códigos de error del dominio.
3.  Servicio con **primary constructor** que combine repositorio y validador, traduzca cada `null` en un `Error` con código y devuelva siempre `Result`.
4.  Consumidor con `switch` exhaustivo sin `default`.

**Análisis:**
Justifica por qué el `null` del repositorio no debe cruzar fronteras y qué ganas respecto a devolver excepciones desde el servicio.

### 18. Paso de parámetros: `ref`, `out` e `in`

**Tarea:**
Domina los tres modificadores de parámetros del punto 11.

**Implementación requerida:**
1.  Escribe un método que reciba un `struct` por valor, con `ref` y con `in`, y demuestra la diferencia (si el struct se modifica dentro o no).
2.  Repite el experimento con una clase: comprueba que `in` protege la variable, pero no el contenido del objeto.
3.  Usa `out` en un método que "fabrica" un resultado (p. ej. `TryParse`) y compáralo con devolver un valor directamente.

**Análisis:**
Razona cuándo se usa cada modificador y por qué `in` es interesante en structs grandes (rendimiento: se evita la copia).

### 19. Un `.csproj` de calidad

**Tarea:**
Convierte un proyecto descuidado en un proyecto con estándares de calidad.

**Implementación requerida:**
1.  Parte de un `.csproj` mínimo y añade `Nullable`, `TreatWarningsAsErrors`, `ImplicitUsings` y `LangVersion` (C# 15), explicando qué aporta cada propiedad.
2.  Compila y corrige los avisos que aparezcan hasta dejar la compilación en cero.
3.  Añade una compilación condicional con `#if` (por ejemplo, un bloque de depuración solo en `DEBUG`) y comprueba que desaparece en una publicación.

**Análisis:**
Explica por qué tratar los avisos como errores evita fallos en producción y cómo la gestión estricta de nulos cambia la forma en que escribes el código.
