#### Cuestionario de investigación y desarrollo: programación avanzada orientada a objetos (POO)

- [Cuestionario de investigación y desarrollo: programación avanzada orientada a objetos (POO)](#cuestionario-de-investigación-y-desarrollo-programación-avanzada-orientada-a-objetos-poo)
  - [I. Herencia, jerarquías cerradas y tipos de datos (preguntas 1-5)](#i-herencia-jerarquías-cerradas-y-tipos-de-datos-preguntas-1-5)
  - [II. Interfaces y polimorfismo (preguntas 6-10)](#ii-interfaces-y-polimorfismo-preguntas-6-10)
  - [III. Diseño: composición y SOLID (preguntas 11-15)](#iii-diseño-composición-y-solid-preguntas-11-15)
  - [IV. Uniones, `Result` y otros aspectos de C# (preguntas 16-20)](#iv-uniones-result-y-otros-aspectos-de-c-preguntas-16-20)

**Instrucciones:** Lee cada pregunta con atención y proporciona una respuesta detallada, justificando tus afirmaciones con los conceptos aprendidos.

---

##### I. Herencia, jerarquías cerradas y tipos de datos (preguntas 1-5)

**1. La cadena de inicialización en herencia**
Diseñe un conjunto de clases que demuestre el orden exacto de inicialización en una jerarquía. Utilice `Console.WriteLine` en los inicializadores de campos y en los cuerpos de los constructores de la clase base y de la derivada, y experimente sobrescribiendo una propiedad `virtual` que se use durante la inicialización de la base. Describa y justifique la secuencia de ejecución y explique qué valor prevalece finalmente en la propiedad sobrescrita.

**2. Jerarquía cerrada: `sealed`, `closed` y manejo exhaustivo**
Implemente una jerarquía cerrada para modelar un dominio con un conjunto fijo de tipos (por ejemplo, los tipos de un vehículo o los estados de un pedido), declarando la base como `closed` en C# 15 y comparándola con el `sealed` clásico. Escriba un `switch` con pattern matching sin brazo `default`, añada después un tipo nuevo a la jerarquía y justifique qué error de compilación aparece (CS8509), qué diferencias hay entre `sealed` y `closed` (ensamblado, transitividad e instanciación) y por qué mejora la seguridad y la mantenibilidad del código.

**3. `object` y `dynamic`: por qué no bastan**
Parta de un `object[]` que contenga un texto, un número y un booleano, y recórralo convirtiendo cada elemento a `string`; después repita el ejercicio con `dynamic`. Compare el comportamiento de ambas aproximaciones en tiempo de ejecución y razone por qué, cuando el conjunto de posibilidades lo conoce quien diseña el programa, el mejor sitio para declararlo es el propio tipo y no una colección heterogénea.

**4. Excepciones personalizadas con la herencia**
Cree una excepción propia `EdadInvalidaException` que herede de `Exception` y que, además del mensaje, guarde la edad intentada en una propiedad. Implemente un método que la lance cuando la edad esté fuera de rango y un bloque `catch` que recupere ese dato extra. Explique por qué crear tus propias excepciones mejora la legibilidad del `catch` frente a capturar `Exception` genérica y en qué casos conviene hacerlo.

**5. Clases y métodos abstractos como contrato**
Defina una clase base abstracta con al menos un método `abstract` y una subclase concreta que lo implemente. Explique qué obliga la palabra clave `abstract` (clase no instanciable, métodos sin implementación que las hijas concretas deben escribir), qué la diferencia de un método `virtual` con `override`, y por qué una clase con al menos un método abstracto debe marcarse como abstracta.

##### II. Interfaces y polimorfismo (preguntas 6-10)

**6. Herencia: ocultación (`new`) frente a sobrescritura (`override`)**
Investigue la diferencia fundamental entre el modificador `new` (ocultación) y el modificador `override` (sobrescritura) al redefinir un método `virtual` de una clase base. Defina dos clases derivadas —una con `override` y otra con `new`—, guarde instancias de ambas en una colección del tipo base, itere sobre ella invocando el método y explique qué método se ejecuta en cada caso y por qué el uso de `new` rompe el polimorfismo esperado en tiempo de ejecución.

**7. Conflicto de interfaces con implementación por defecto**
A partir de C# 8, las interfaces pueden proporcionar implementaciones por defecto para sus miembros. Defina dos interfaces que declaren el mismo método con la misma firma pero con implementaciones por defecto distintas, cree una clase que implemente ambas e intente llamar al método desde una referencia del tipo de la clase. Explique por qué el compilador produce un error de ambigüedad y demuestre la solución mediante la implementación explícita y el alias de interface, describiendo cómo cambia la forma de invocar ese método.

**8. Polimorfismo, *vtable* y ligadura dinámica**
Investigue el papel de la tabla de métodos virtuales (*vtable*) en el entorno de ejecución. Explique cómo se utiliza para garantizar que, en tiempo de ejecución, el método ejecutado corresponde al tipo real del objeto y no al tipo de la referencia, y cómo se relaciona la palabra clave `virtual` de la clase base con la construcción de esa tabla.

**9. Diferencias de igualdad en tipos especiales (`class`, `struct`, `record`)**
Compare los tipos `class`, `struct` y `record` en C# respecto a la herencia, el almacenamiento (heap frente a stack) y la inmutabilidad, y desarrolle código que demuestre experimentalmente la diferencia en la igualdad (`Equals()` o `==`) entre dos instancias con los mismos valores: una de una `class` y una de un `record`. Explique por qué los `record` son ideales para datos inmutables y cómo su igualdad por valor simplifica su uso en colecciones o comparaciones de estado.

**10. Conversión segura y colecciones polimórficas**
Analice las tres formas de trabajar con el tipo concreto de un objeto en una jerarquía: el operador `is`, el operador `as` y el cast explícito. Muestre un ejemplo en el que cada una sea la elección correcta, y justifique por qué conviene guardar instancias de distintas subclases en una colección declarada con el tipo base en lugar de mantener colecciones separadas por tipo.

##### III. Diseño: composición y SOLID (preguntas 11-15)

**11. Diseño: herencia frente a composición (acoplamiento fuerte)**
Analice la afirmación «la composición es generalmente preferible a la herencia en el diseño moderno». Diseñe una estructura donde el uso forzado de herencia para modelar una relación «tiene un» (HAS-A) genere acoplamiento fuerte (por ejemplo, hacer que una clase `Coche` herede de `Motor`) y refactorice la solución aplicando composición con interfaces. Justifique por qué el diseño original era frágil y cómo la composición facilita las pruebas unitarias y el cambio de comportamiento en tiempo de ejecución.

**12. Principio de Sustitución de Liskov (LSP) y Segregación de Interfaces (ISP)**
Implemente el ejemplo clásico de violación del LSP con la jerarquía `Pajaro` y `Pinguino`, mostrando cómo el subtipo rompe la expectativa de la clase base, y refactorice la solución aplicando el LSP junto con el ISP. Explique cómo el uso de interfaces pequeñas y especializadas permite que cada clase implemente solo el comportamiento que necesita, separando las capacidades de «volar» y «nadar».

**13. Principio de Inversión de Dependencias (DIP)**
Cree una clase de alto nivel (por ejemplo, `ProcesadorDePedidos`) que en un diseño inicial dependa directamente de una clase concreta de bajo nivel, y refactorícela para que dependa de una interfaz, inyectando la implementación a través del constructor. Justifique cómo el diseño refactorizado cumple el DIP y por qué facilita las pruebas unitarias y el cambio del sistema de persistencia sin modificar el código de la clase de alto nivel.

**14. Principio Abierto/Cerrado (OCP) y diseño extensible**
Implemente una solución mal diseñada de cálculo de área con un `switch` sobre tipos de figuras, demostrando que añadir una figura obliga a modificar el método existente, y refactorícela usando una interfaz con polimorfismo. Explique por qué la refactorización deja el código cerrado para la modificación y abierto para la extensión, y cuál es el papel del polimorfismo en el OCP.

**15. Principio de Responsabilidad Única (SRP)**
Analice una clase de su proyecto o de los ejemplos de la unidad que acumule varias responsabilidades (por ejemplo, consultar datos, validarlos y formatear la salida). Proponga cómo separarla en clases pequeñas, cada una con una sola razón para cambiar, y razone qué se gana en testeabilidad, mantenibilidad y reutilización al aplicar el SRP.

##### IV. Uniones, `Result` y otros aspectos de C# (preguntas 16-20)

**16. Tipos union: declaración, conversiones y exhaustividad**
Declare una unión con la palabra clave `union` (por ejemplo, `public union Mensaje(Texto, Foto, Video);`) y demuestre que cada tipo de caso se asigna a la unión sin cast, gracias a la conversión implícita. Escriba un `switch` de expresión sin brazo `default`, añada un cuarto tipo de caso y observe el error CS8509 en todos los `switch`. Analice además qué ocurre con los tipos de caso anulables y el brazo `null` (CS8655), y por qué los brazos `_` o `var` desactivan la red de seguridad de la exhaustividad.

**17. Excepciones: úsalas solo para lo excepcional**
Diferencie el error de negocio esperado del fallo excepcional y aplique la regla «excepción = excepcional» a una tabla de situaciones: base de datos caída, índice fuera de rango, saldo insuficiente, IBAN inexistente y cantidad negativa. Justifique en cada caso el mecanismo elegido, argumentando los costes de lanzar excepciones (captura de pila, control de flujo que salta por la pila y repetición de `try`/`catch` en cada llamante) frente a devolver los errores como datos.

**18. `Result` como dato y adaptación al dominio**
Modele los desenlaces de una transferencia bancaria como un tipo `union` (por ejemplo, `ResultadoTransferencia(TransferenciaRealizada, SinSaldo, CuentaInexistente)`) y reescriba el servicio devolviendo ese resultado en lugar de lanzar excepciones. Compare la firma `ResultadoTransferencia Transferir(...)` con el `void Transferir(...)` anterior, y explique qué gana el programa: una firma que cuenta la historia completa, un `switch` sin `default` que el compilador vigila y un flujo lineal legible.

**19. Repositorio, validador y servicio con `Result`**
Monte la cadena completa de DAWBank: un repositorio `ICuentasRepository` que devuelve `Cuenta?`, un validador que devuelve `Resultado` con códigos de error del dominio (`TITULAR_VACIO`, `SALDO_NEGATIVO`...) y un servicio que combine ambos con primary constructor. Explique por qué el `null` del repositorio es un dato perdido que no dice por qué falló, en qué punto exacto se traduce en un `Error` con código, y cómo el flujo «validar, consultar, operar, devolver» con *early returns* termina en un controlador con `switch` exhaustivo sin `default`.

**20. Paso de parámetros: `ref`, `out` e `in`**
Compare el paso de parámetros sin modificador, con `ref`, con `out` y con `in`, tanto para tipos de valor como para clases y arrays. Dé un ejemplo de cada uno en el que sea la elección correcta —incluyendo el caso de `int.TryParse` y la trampa de reasignar con `new` sin `ref`— e indique qué problema ocurre si se usa la forma equivocada, como esperar que un método modifique un valor que se ha pasado por valor o reasignar una variable `out` antes de salir del método.
