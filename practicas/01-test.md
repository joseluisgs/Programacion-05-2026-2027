- [Práctica 1: Test de conocimientos](#práctica-1-test-de-conocimientos)
  - [Bloque 1: Herencia y fundamentos (preguntas 1-7)](#bloque-1-herencia-y-fundamentos-preguntas-1-7)
  - [Bloque 2: Modificadores, jerarquías cerradas y exhaustividad (preguntas 8-15)](#bloque-2-modificadores-jerarquías-cerradas-y-exhaustividad-preguntas-8-15)
  - [Bloque 3: Tipos de datos (preguntas 16-21)](#bloque-3-tipos-de-datos-preguntas-16-21)
  - [Bloque 4: Interfaces (preguntas 22-28)](#bloque-4-interfaces-preguntas-22-28)
  - [Bloque 5: Polimorfismo y pattern matching (preguntas 29-35)](#bloque-5-polimorfismo-y-pattern-matching-preguntas-29-35)
  - [Bloque 6: Diseño: herencia frente a composición y SOLID (preguntas 36-43)](#bloque-6-diseño-herencia-frente-a-composición-y-solid-preguntas-36-43)
  - [Bloque 7: Tipos union y `Result` frente a excepciones (preguntas 44-50)](#bloque-7-tipos-union-y-result-frente-a-excepciones-preguntas-44-50)



# Práctica 1: Test de conocimientos

**Instrucciones:** Lee atentamente cada pregunta y selecciona la opción que consideres correcta.

---

### Bloque 1: Herencia y fundamentos (preguntas 1-7)

1.  **¿Qué concepto fundamental permite crear nuevas clases a partir de una clase existente, obteniendo sus miembros y pudiendo modificar su comportamiento?**
    a) Polimorfismo
    b) Encapsulación
    c) Herencia
    d) Composición

2.  **En el contexto de la herencia, ¿cómo se denomina a la clase de la que se hereda?**
    a) Clase derivada
    b) Subclase
    c) Clase base
    d) Clase anidada

3.  **¿Qué tipo de herencia soporta C# para clases, donde una clase derivada solo puede heredar de una única clase base?**
    a) Herencia múltiple
    b) Herencia de interfaz
    c) Herencia simple
    d) Herencia compleja

4.  **La palabra clave `base` permite acceder a los miembros de la clase base desde la clase derivada. ¿Cuál de las siguientes es una de sus utilidades principales?**
    a) Definir un nuevo constructor sin invocar el de la base.
    b) Declarar un método abstracto.
    c) Invocar explícitamente el constructor de la clase base.
    d) Ocultar un miembro de la clase base.

5.  **Según el orden de ejecución de la inicialización en la herencia, ¿qué sucede inmediatamente después de inicializar los campos y propiedades de la clase base?**
    a) Se ejecuta el constructor de la clase derivada.
    b) Se inicializan los campos de la clase derivada.
    c) Se ejecuta el constructor de la clase base.
    d) Se llama al método sobrescrito.

6.  **¿Qué elemento se ejecuta antes que el constructor correspondiente en el proceso de inicialización de un objeto?**
    a) Los métodos virtuales.
    b) Los inicializadores en declaración de campos.
    c) Las propiedades estáticas.
    d) Los métodos abstractos.

7.  **Los miembros `static` declarados en una clase base:**
    a) Se heredan y pueden sobrescribirse en la clase derivada con `override`.
    b) Pertenecen a la clase donde se declaran y no participan en el polimorfismo; usarlos desde la derivada no significa que la derivada los tenga.
    c) Se copian en cada una de las instancias de la clase derivada.
    d) Solo existen si la clase derivada los vuelve a declarar.

### Bloque 2: Modificadores, jerarquías cerradas y exhaustividad (preguntas 8-15)

8.  **¿Qué modificador de herencia permite que un método de la clase base pueda ser sobrescrito en las clases derivadas?**
    a) `abstract`
    b) `virtual`
    c) `new`
    d) `protected`

9.  **Si una clase derivada desea redefinir el comportamiento de un método `virtual` o `abstract` heredado, ¿qué modificador debe usar?**
    a) `new`
    b) `sealed`
    c) `override`
    d) `protected`

10. **¿Qué modificador se utiliza para indicar que una clase o método no tiene implementación en la clase base y debe ser implementado obligatoriamente en las clases derivadas?**
    a) `virtual`
    b) `override`
    c) `sealed`
    d) `abstract`

11. **En el contexto de la herencia, si se utiliza el modificador `new` en un método de la clase derivada, ¿qué acción se realiza?**
    a) Sobrescribe el método de la clase base.
    b) Extiende el método de la clase base.
    c) Oculta el miembro de la base, creando uno nuevo con el mismo nombre.
    d) Hace que el método sea abstracto.

12. **¿Cuál es la función principal del modificador `sealed` aplicado a una clase?**
    a) Indicar que la clase es abstracta.
    b) Permitir que la clase pueda ser sobrescrita.
    c) Impedir que la clase sea heredada.
    d) Ocultar los miembros de la clase base.

13. **En C# 15, ¿cuál es la diferencia fundamental entre `sealed` y `closed` aplicados a una clase base?**
    a) `sealed` impide heredar de la clase en ningún ensamblado; `closed` permite heredar, pero solo desde el mismo ensamblado.
    b) Ambos impiden heredar por completo: `closed` es solo un sinónimo introducido para unificar la sintaxis.
    c) `sealed` se aplica a structs y `closed` a records.
    d) `closed` solo tiene sentido en interfaces, donde cierra sus implementaciones.

14. **Sobre la palabra clave `closed` de C# 15, ¿cuál de las siguientes afirmaciones es correcta?**
    a) Puede combinarse con `abstract` para dejar la intención explícita.
    b) No es transitiva: una subclase de una clase `closed` no es `closed` a menos que lo declares tú.
    c) Se puede aplicar también a interfaces para cerrarlas al resto de proyectos.
    d) Permite crear instancias de la clase desde cualquier ensamblado.

15. **Si tienes una jerarquía cerrada (o un tipo `union`) y escribes un `switch` que no cubre todos los casos permitidos, ¿qué ocurre?**
    a) El programa compila y salta una excepción en tiempo de ejecución.
    b) El compilador emite el error CS8509: el `switch` no cubre todos los valores.
    c) El compilador añade automáticamente un brazo `default` con un aviso.
    d) El compilador solo avisa si se activa `TreatWarningsAsErrors` en el `.csproj`.

### Bloque 3: Tipos de datos (preguntas 16-21)

16. **En C#, ¿de qué única clase base derivan directa o indirectamente todos los tipos (propios y del sistema)?**
    a) `Type`
    b) `System`
    c) `object`
    d) `BaseClass`

17. **¿Qué función de la clase `object` permite obtener una representación textual de un objeto?**
    a) `GetHashCode()`
    b) `GetType()`
    c) `Equals()`
    d) `ToString()`

18. **¿Cuál es la principal diferencia entre `object` y `dynamic`?**
    a) `object` admite cualquier valor, pero obliga a convertirlo explícitamente; `dynamic` delega la comprobación de tipos al tiempo de ejecución.
    b) `dynamic` solo admite tipos de valor, mientras que `object` solo admite tipos de referencia.
    c) `object` es una palabra clave introducida en C# 15 y `dynamic` en C# 14.
    d) Ambos obligan a realizar un cast antes de acceder a cualquier miembro.

19. **El tipo `class` en C# es un tipo de:**
    a) Valor, y no permite herencia.
    b) Referencia, y no permite herencia.
    c) Referencia, y permite herencia.
    d) Valor, y permite herencia.

20. **El tipo `struct` en C# se almacena típicamente en la pila (*stack*). ¿Qué característica de herencia lo define?**
    a) Permite herencia simple.
    b) Permite herencia múltiple.
    c) No permite herencia.
    d) Es la clase base de todos los tipos.

21. **¿Qué tipo de dato está diseñado en C# principalmente para manejar datos inmutables y proporciona igualdad basada en valores?**
    a) `struct`
    b) `class`
    c) `object`
    d) `record`

### Bloque 4: Interfaces (preguntas 22-28)

22. **¿Qué es esencialmente una `interface` en C#?**
    a) Una clase abstracta que puede contener campos.
    b) Un tipo de valor que no permite herencia.
    c) Un contrato que define miembros, pero no su implementación (en general).
    d) Un objeto que se puede instanciar directamente.

23. **En las interfaces, ¿qué tipo de miembro no pueden contener?**
    a) Métodos
    b) Propiedades
    c) Campos
    d) Indexadores

24. **¿Qué característica de diseño permite una clase que implementa varias interfaces?**
    a) Herencia simple de clases.
    b) Polimorfismo múltiple.
    c) El patrón God Object.
    d) Acoplamiento fuerte.

25. **A partir de C# 8, ¿qué se puede proporcionar opcionalmente en una interfaz que no era posible anteriormente?**
    a) Campos de instancia.
    b) Implementaciones por defecto para métodos y propiedades.
    c) Constructores.
    d) Modificadores de acceso `private`.

26. **Si se declara una variable de tipo interfaz, ¿qué ventaja fundamental ofrece en términos de diseño de código?**
    a) Permite usar constructores de la interfaz.
    b) Permite programar por contratos y desacoplar el código.
    c) Asegura la herencia simple.
    d) Previene el uso de polimorfismo.

27. **Cuando una clase implementa dos interfaces que declaran el mismo método con la misma firma, ¿qué técnica se puede utilizar para resolver la ambigüedad y seleccionar qué implementación invocar, especialmente si tienen métodos por defecto distintos?**
    a) Usar el modificador `new`.
    b) Implementación explícita y alias de interface.
    c) Declarar el método como `virtual`.
    d) Usar composición.

28. **El Principio de Inversión de Dependencias (DIP) establece que:**
    a) Las clases de alto nivel deben depender de abstracciones (interfaces), no de implementaciones concretas.
    b) Las interfaces deben heredar siempre de clases abstractas.
    c) Los métodos de bajo nivel deben declararse siempre `static`.
    d) Las dependencias deben inyectarse únicamente mediante constructores privados.

### Bloque 5: Polimorfismo y pattern matching (preguntas 29-35)

29. **¿Qué concepto permite que diferentes clases respondan de manera distinta a la misma interfaz o método?**
    a) Encapsulamiento
    b) Abstracción
    c) Delegación
    d) Polimorfismo

30. **En el polimorfismo, ¿qué factor determina el método que se ejecuta en tiempo de ejecución?**
    a) El tipo de la referencia utilizada.
    b) El tipo del parámetro de entrada.
    c) El tipo real del objeto, no el tipo de la referencia.
    d) El método definido en el constructor base.

31. **¿Cuál es la estructura interna utilizada por el entorno de ejecución para resolver el método correcto en tiempo de ejecución en el polimorfismo?**
    a) Tabla de punteros (*pointer table*).
    b) Tabla de métodos virtuales (`vtable`).
    c) Árbol de sintaxis abstracta (AST).
    d) Diccionario de clases.

32. **¿Qué permite el polimorfismo al guardar instancias de distintas subclases en una colección declarada con el tipo base?**
    a) Nada: cada elemento debe convertirse a su tipo concreto antes de guardarlo.
    b) Recorrer la colección y llamar al mismo método, resolviendo en tiempo de ejecución la versión que corresponde a cada objeto.
    c) Que la colección elimine automáticamente los elementos de tipo incorrecto.
    d) Que la clase base deje de ser necesaria para usar la colección.

33. **Cuando se trabaja con polimorfismo, ¿por qué es necesario a veces realizar un *cast* (conversión) de una referencia de un tipo base a un tipo derivado específico?**
    a) Para acceder a los miembros definidos únicamente en la clase derivada.
    b) Para evitar que el método sea sobrescrito.
    c) Para invocar el constructor de la clase base.
    d) Para aplicar la inversión de dependencias.

34. **¿Qué operador se utiliza en C# para intentar una conversión segura a un tipo derivado y devuelve `null` en lugar de lanzar una excepción si la conversión falla?**
    a) `is`
    b) `cast`
    c) `as`
    d) `typeof`

35. **¿Qué operador permite comprobar si un objeto es de un tipo específico antes de realizar una conversión, y que desde C# 7 puede usarse con *pattern matching*?**
    a) `as`
    b) `new`
    c) `this`
    d) `is`

### Bloque 6: Diseño: herencia frente a composición y SOLID (preguntas 36-43)

36. **¿Qué tipo de relación se recomienda modelar con la herencia?**
    a) Tiene un (HAS-A)
    b) Es un (IS-A)
    c) Depende de (DEPENDS-ON)
    d) Se implementa como (IMPLEMENTS)

37. **¿Qué mecanismo de reutilización de código se utiliza para modelar una relación de "parte", donde una clase contiene o utiliza instancias de otras clases para funcionalidad interna?**
    a) Herencia (IS-A)
    b) Delegación (DELEGATES)
    c) Composición (HAS-A)
    d) Sobrescritura (OVERRIDE)

38. **Una de las principales desventajas de la herencia que puede llevar a que sea considerada un anti-patrón es:**
    a) El desacoplamiento fuerte entre clases.
    b) El acoplamiento fuerte; si la base cambia, puede romper muchas derivadas.
    c) La violación del principio de segregación de interfaces.
    d) La facilidad de cambiar comportamientos en tiempo de ejecución.

39. **¿Cuál es una ventaja clave de la composición sobre la herencia?**
    a) Fomenta jerarquías profundas.
    b) Permite un mayor acoplamiento.
    c) Promueve la flexibilidad y el desacoplamiento al utilizar interfaces.
    d) Siempre se traduce en menos código de "pegado".

40. **Según el Principio de Responsabilidad Única (SRP), una clase debe tener:**
    a) Una sola línea de código.
    b) Una sola razón para cambiar.
    c) Un solo método público.
    d) Un solo constructor.

41. **El Principio Abierto/Cerrado (OCP) establece que las entidades de software deben estar:**
    a) Abiertas para modificación y cerradas para extensión.
    b) Cerradas para modificación y abiertas para uso.
    c) Abiertas para extensión pero cerradas para modificación.
    d) Cerradas para extensión y cerradas para modificación.

42. **El Principio de Sustitución de Liskov (LSP) garantiza que:**
    a) Una clase no puede heredar de otra.
    b) Las clases base no deben tener métodos virtuales.
    c) Un subtipo debe poder sustituir a su tipo base sin alterar el funcionamiento.
    d) Todas las clases deben implementar múltiples interfaces.

43. **¿A qué principio SOLID se refiere la recomendación de usar interfaces pequeñas y especializadas en lugar de una interfaz grande y generalista?**
    a) Single Responsibility Principle (SRP)
    b) Dependency Inversion Principle (DIP)
    c) Interface Segregation Principle (ISP)
    d) Open/Closed Principle (OCP)

### Bloque 7: Tipos union y `Result` frente a excepciones (preguntas 44-50)

44. **¿Qué es un tipo `union` en C# 15?**
    a) Una clase que hereda simultáneamente de dos jerarquías.
    b) Un tipo que representa un valor que puede ser uno de varios tipos de caso, cerrados por quien lo declara.
    c) Un alias de `object` con mejor rendimiento.
    d) Una interfaz con implementación por defecto.

45. **Dada la unión `public union Mensaje(Texto, Foto, Video);`, ¿qué ocurre al escribir `Mensaje m = new Foto("viaje.jpg");`?**
    a) Error de compilación: hay que realizar un cast explícito.
    b) Se asigna correctamente: la unión genera una conversión implícita desde cada tipo de caso.
    c) Funciona solo si `Foto` implementa la interfaz `IUnion`.
    d) Funciona solo si `Foto` es un tipo de valor.

46. **En un `switch` de expresión sobre una unión que tiene un tipo de caso anulable, si falta el brazo `null`, ¿qué error emite el compilador?**
    a) CS8509
    b) CS8655
    c) CS0103
    d) Ninguno: el `null` se ignora de forma segura.

47. **Según la regla «excepción = excepcional», ¿cuál de estas situaciones justifica lanzar una excepción?**
    a) El usuario ha dejado vacío el titular de la cuenta.
    b) No hay saldo suficiente para realizar la transferencia.
    c) La base de datos está caída al guardar la transferencia.
    d) El IBAN no empieza por las letras `ES`.

48. **Un método `void Transferir(...)` que lanza excepciones frente a otro con firma `ResultadoTransferencia Transferir(...)`. ¿Qué gana la segunda versión?**
    a) Se ejecuta más rápido, porque construir excepciones es caro para el llamante.
    b) La firma cuenta todos los desenlaces posibles y el compilador obliga a tratarlos con un `switch` sin `default`.
    c) Elimina la necesidad de comprobar nada en tiempo de ejecución.
    d) Que el método ya no puede fallar nunca.

49. **Declarar `public union ResultadoTransferencia(TransferenciaRealizada, SinSaldo, CuentaInexistente);` significa que:**
    a) Cada desenlace del dominio es un caso de la unión con sus datos, y añadir un caso nuevo obliga a actualizar todos los `switch` que lo traten.
    b) La unión sustituye a la herencia en cualquier dominio.
    c) Los errores se lanzan como excepciones de forma implícita.
    d) La unión solo puede tener dos casos: éxito y error.

50. **¿Qué diferencia clave existe entre `ref` y `out` al pasar parámetros a un método?**
    a) `out` obliga al método a asignar el parámetro antes de salir; `ref` exige que la variable llegue ya inicializada.
    b) `ref` solo funciona con tipos de valor y `out` solo con tipos de referencia.
    c) Ambos crean una copia independiente del valor original.
    d) `out` permite modificar el valor original, pero `ref` no.
