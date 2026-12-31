- [12. Resumen y conclusiones UD05](#12-resumen-y-conclusiones-ud05)
  - [12.1. Mapa conceptual de la unidad](#121-mapa-conceptual-de-la-unidad)
  - [12.2. Conceptos clave](#122-conceptos-clave)
    - [Herencia y jerarquías](#herencia-y-jerarquías)
    - [Tipado y datos](#tipado-y-datos)
    - [Interfaces](#interfaces)
    - [Polimorfismo](#polimorfismo)
    - [Tipos union](#tipos-union)
    - [Arquitectura y diseño](#arquitectura-y-diseño)
    - [Otros aspectos de C#](#otros-aspectos-de-c)
  - [12.3. Errores comunes a evitar](#123-errores-comunes-a-evitar)
  - [12.4. Checklist de supervivencia](#124-checklist-de-supervivencia)
  - [12.5. Glosario de términos](#125-glosario-de-términos)
  - [12.6. Ejercicios de repaso](#126-ejercicios-de-repaso)
  - [12.7. ¿Qué viene después?](#127-qué-viene-después)
  - [12.8. Mapa de conexiones entre temas](#128-mapa-de-conexiones-entre-temas)
  - [Buenas prácticas](#buenas-prácticas)



# 12. Resumen y conclusiones UD05

> 💡 **Punto de partida:** Has pasado de crear clases sueltas a diseñar sistemas completos: jerarquías cerradas, interfaces, polimorfismo, uniones, `Result` y una arquitectura por capas. Este resumen es tu mapa para repasarlo todo antes del examen.

**Objetivos de aprendizaje:**

- Repasar los conceptos fundamentales de la unidad
- Consolidar el vocabulario técnico de la POO avanzada
- Tener una referencia rápida para el examen

## 12.1. Mapa conceptual de la unidad

Este diagrama resume los once temas de la unidad y la idea principal de cada uno:

```mermaid
graph TD
    UD05["UD05: POO avanzada"] --> T1["1. Herencia"]
    UD05 --> T2["2. Jerarquías y abstracción"]
    UD05 --> T3["3. Tipado y datos"]
    UD05 --> T4["4. Interfaces"]
    UD05 --> T5["5. Polimorfismo"]
    UD05 --> T6["6. Tipos union"]
    UD05 --> T7["7. Herencia vs composición"]
    UD05 --> T8["8. Principios SOLID"]
    UD05 --> T9["9. Result vs excepciones"]
    UD05 --> T10["10. Repositorio y servicios"]
    UD05 --> T11["11. Otros aspectos de C#"]

    T1 --> A1["base, virtual, override, sealed"]
    T2 --> A2["abstract, closed, exhaustividad"]
    T3 --> A3["object, struct, class, record"]
    T4 --> A4["Contrato e implementación múltiple"]
    T5 --> A5["is, as, pattern matching"]
    T6 --> A6["union, CS8509, brazo null"]
    T7 --> A7["IS-A frente a HAS-A"]
    T8 --> A8["SRP, OCP, LSP, ISP, DIP"]
    T9 --> A9["Excepción solo excepcional"]
    T10 --> A10["null traducido a error tipado"]
    T11 --> A11["ref, out, in y .csproj"]

    style UD05 fill:#2196F3,color:#fff
    style T1 fill:#4CAF50,color:#fff
    style T2 fill:#4CAF50,color:#fff
    style T3 fill:#4CAF50,color:#fff
    style T4 fill:#4CAF50,color:#fff
    style T5 fill:#4CAF50,color:#fff
    style T6 fill:#4CAF50,color:#fff
    style T7 fill:#4CAF50,color:#fff
    style T8 fill:#4CAF50,color:#fff
    style T9 fill:#4CAF50,color:#fff
    style T10 fill:#4CAF50,color:#fff
    style T11 fill:#4CAF50,color:#fff
    style A1 fill:#607D8B,color:#fff
    style A2 fill:#607D8B,color:#fff
    style A3 fill:#607D8B,color:#fff
    style A4 fill:#607D8B,color:#fff
    style A5 fill:#607D8B,color:#fff
    style A6 fill:#607D8B,color:#fff
    style A7 fill:#607D8B,color:#fff
    style A8 fill:#607D8B,color:#fff
    style A9 fill:#607D8B,color:#fff
    style A10 fill:#607D8B,color:#fff
    style A11 fill:#607D8B,color:#fff
```

## 12.2. Conceptos clave

Repasamos lo esencial tema a tema. Cada bloque es una ficha de repaso rápido.

### Herencia y jerarquías

- **Herencia (`:`):** la hija reutiliza miembros `public` y `protected`; en C# solo se hereda de una clase
- **Constructores:** no se heredan; se encadenan con `base(...)` y los inicializadores se ejecutan de la base a la derivada
- **`virtual` / `override` / `abstract`:** el padre permite, el hijo redefine o el padre obliga a definir
- **`protected`:** visible para la clase y sus hijas; **`sealed`:** cierra la herencia
- **Clases abstractas:** molde incompleto que no se instancia
- **Ocultación con `new`:** ocultar no es sobrescribir; quién se ejecuta depende del tipo estático
- **Jerarquías cerradas:** `sealed` (C#) y `closed` (C# 15) declaran «aquí no entra nadie más»
- **Exhaustividad:** `switch` sin `default`; si falta un caso → error **CS8509**
- **Excepciones personalizadas:** heredar de `Exception` para nombrar los fallos del dominio

📌 **Ejemplo real:** Los tipos de una cuenta bancaria (corriente, ahorro, depósito) forman una jerarquía cerrada: si la entidad añade uno nuevo, el compilador repasa todos los `switch` contigo.

### Tipado y datos

- **`object`:** raíz de toda la jerarquía de tipos; cualquier valor cabe en él (con *boxing*)
- **`struct` / `class` / `record`:** por valor, por referencia e inmutable con igualdad por valor
- **`dynamic`:** el tipo se resuelve en tiempo de ejecución; potente pero ciego para el compilador
- **Regla práctica:** usa `object` cuando el conjunto de tipos lo conoces tú, y `dynamic` solo en integraciones puntuales

📌 **Ejemplo real:** Un formulario que guarda respuestas de tipo desconocido (texto, número, fecha) puede usar `object`; si además delegas en un script externo, `dynamic` resuelve las llamadas en runtime.

### Interfaces

- **Interface:** contrato de *qué se puede hacer*, sin decir *cómo*; una clase puede implementar **varias**
- **Implementación por defecto:** desde C# 8, los métodos de interfaz pueden traer cuerpo
- **Conflicto de firmas:** se resuelve con implementación explícita y alias de interfaz
- **Herencia e interfaces juntos:** la herencia reutiliza, las interfaces desacoplan
- **DIP:** se programa contra interfaces, nunca contra clases concretas

📌 **Ejemplo real:** Netflix define `IReproducible`: tanto un capítulo como un tráiler se reproducen, pero cada uno a su manera, y el reproductor no sabe qué tipo tiene delante.

### Polimorfismo

- **Sobrescritura:** una variable de tipo base contiene un objeto derivado y se ejecuta la versión real
- **Polimorfismo con interfaces:** el mismo mensaje para objetos que no comparten ancestro
- **Casting seguro:** `is` comprueba, `as` convierte devolviendo `null`, el cast explícito lanza excepción si falla
- **Pattern matching:** comprobación y conversión de tipo en una sola expresión
- **Colecciones polimórficas:** una lista de `Animal` contiene `Perro` y `Gato` y todos responden a `HacerSonido()`

📌 **Ejemplo real:** Glovo reparte pedidos con un `IEntregable`: bicicleta, moto o a pie; la app calcula el tiempo estimado sin preguntar nunca qué vehículo es.

### Tipos union

- **Problema:** `object` y `dynamic` no dicen qué tipos caben ni obligan a tratarlos todos
- **`union`:** declara «este valor es uno de estos tipos»: `public union Mensaje(Texto, Foto, Video);`
- **Lowering:** el compilador genera un *struct* con `Value` (`object?`); los tipos por valor se cajan
- **Conversiones implícitas:** cada tipo de caso se asigna a la unión sin conversión explícita
- **Exhaustividad:** el `switch` debe cubrir todos los casos (CS8509); con casos anulables usa el brazo `null` (CS8655)
- **Elección:** unión para «¿cuál de estos es?», `closed` si hay lógica común, interface si hay comportamiento compartido

📌 **Ejemplo real:** Un chat modela cada mensaje como unión: el servidor distingue texto, imagen o audio para procesarlo, sin `if` encadenados ni tipos perdidos en `object`.

### Arquitectura y diseño

- **`IS-A` frente a `HAS-A`:** herencia cuando la clase *es una* variación; composición cuando *tiene* objetos de otras
- **Regla de oro:** prefiere composición; la herencia solo cuando la relación es real y estable
- **SOLID:** una clase una razón para cambiar (**S**), abierto a extensión y cerrado a modificación (**O**), subclases sustituyen a la base (**L**), interfaces pequeñas (**I**) y depende de abstracciones (**D**)
- **Excepciones solo para lo excepcional:** infraestructura caída, bugs, imposible de manejar
- **Errores de negocio como datos:** saldo insuficiente o cuenta inexistente son desenlaces conocidos → una `union` los modela y el compilador obliga a tratarlos
- **Patrón repositorio:** contrato (interfaz) + implementaciones (SQL y memoria) + consumidor que pide la interfaz
- **Del `null` al error tipado:** el servicio traduce «no encontrado» en un `CuentaError` con código; los errores de negocio viven en `Errors/` como jerarquía `abstract` + `sealed`
- **Todo tipado, de punta a punta:** ni strings de éxito ni excepciones por lo esperado; el error es parte del dominio de la operación y las excepciones se quedan solo para lo excepcional
- **Controlador exhaustivo:** `switch` sobre `Result` sin `default`; si falta un caso, error CS8509

📌 **Ejemplo real:** Un banco real te devuelve códigos de error («SALDO_INSUFICIENTE»), no una excepción cruda: el error es un dato que el sistema interpreta y la API traduce a un código HTTP.

### Otros aspectos de C#

- **`ref`:** el parámetro entra y sale por referencia; **`out`:** solo sale; **`in`:** solo lectura
- **Clase o array:** `ref`/`out`/`in` protegen la variable, no el contenido del objeto
- **Propiedades:** acceso controlado con `get`, `set` e `init`; la encapsulación de la UD04 en acción
- **`.csproj`:** `LangVersion`, `Nullable`, `TreatWarningsAsErrors` e `ImplicitUsings` marcan la calidad del proyecto
- **Compilación condicional:** `#if` con símbolos definidos en el `.csproj` para variantes de desarrollo y producción

📌 **Ejemplo real:** El `.csproj` de todos los proyectos del curso exige nulos estrictos y trata los avisos como errores: el código que llega limpio a producción empieza en la compilación.

## 12.3. Errores comunes a evitar

| Error | Por qué está mal | Cómo evitarlo |
| :--- | :--- | :--- |
| **Heredar «por si acaso»** | Jerarquías rígidas y difíciles de mantener | Composición para «tiene un»; herencia solo para «es un» |
| **Usar `new` creyendo que sobrescribe** | Ocultar no cambia el comportamiento polimórfico | `override` para redefinir; `new` solo para ocultar a propósito |
| **Poner `default` en un `switch` exhaustivo** | El compilador deja de avisarte de los casos que falten | Sin `default`; si falta un caso, que salga CS8509 |
| **Métodos que devuelven `object` o `dynamic` sin control** | Pierdes tipado y seguridad | Usa tipos concretos o una `union` cuando el conjunto lo conoces |
| **Interfaces gigante** | Todas las implementaciones arrastran métodos que no usan (ISP) | Interfaces pequeñas y específicas |
| **Depender de clases concretas** | El código no se puede testear ni cambiar (DIP) | Pide interfaces en el constructor |
| **Lanzar excepción por un error de negocio** | Control de flujo caro y firma que no dice nada | Devuelve `Result` con error tipado |
| **Devolver `null` desde un servicio** | El `null` no explica nada y rompe en runtime | Traduce el `null` a `Error` con código en la capa que lo detecta |
| **Capturar `Exception` genérica primero** | Se come los errores específicos | Ordena de lo específico a lo genérico |
| **Olvidar `Console.OutputEncoding`** | Los emojis de la consola se rompen | Actívalo tras los `using`, antes del primer código |

## 12.4. Checklist de supervivencia

Antes de dar por cerrado el tema, asegúrate de poder responder **SÍ** a estas preguntas:

- [ ] ¿Explico la diferencia entre herencia (`IS-A`) y composición (`HAS-A`) y cuándo usar cada una?
- [ ] ¿Sé encadenar constructores con `base(...)` y ordeno bien los inicializadores?
- [ ] ¿Diferencio `virtual`, `override`, `abstract`, `new` y `sealed`?
- [ ] ¿Sé qué es una jerarquía cerrada y por qué `closed` obliga al compilador a ser exhaustivo?
- [ ] ¿Conozco los errores CS8509 y CS8655 y sé cómo resolverlos?
- [ ] ¿Distingo `object` de `dynamic` y sé cuándo usar cada uno?
- [ ] ¿Implemento interfaces múltiples y resuelvo conflictos con implementación explícita?
- [ ] ¿Aplico polimorfismo con `is`, `as` y pattern matching sin casts peligrosos?
- [ ] ¿Declaro una `union` y escribo un `switch` exhaustivo sobre ella?
- [ ] ¿Defiendo la regla «excepciones solo para lo excepcional» con un ejemplo?
- [ ] ¿Declaro los cinco principios SOLID con una frase cada uno?
- [ ] ¿Monto un repositorio con interfaz, un validador y un servicio que devuelvan `Result`?
- [ ] ¿Conozco la diferencia entre `ref`, `out` e `in`?
- [ ] ¿Sé qué propiedades debe tener un `.csproj` de calidad?

> 🔧 **Truco mnemotécnico:**
> - **AEHP** = Abstracción, Encapsulamiento, Herencia, Polimorfismo
> - **SOLID** = Solo una cosa, Otra cosa nueva, Las subclases, Interfaces pequeñas, Depende de abstracciones
> - **`ref` entra y sale, `out` solo sale, `in` solo lee**
> - **Excepción = excepcional; `Result` = negocio**

## 12.5. Glosario de términos

| Término | Definición |
| :--- | :--- |
| **Herencia** | Relación «es un»: la hija reutiliza miembros de la base |
| **`base`** | Acceso desde la derivada a miembros de la clase base |
| **`virtual` / `override`** | Permitir y redefinir un método para polimorfismo |
| **`abstract`** | Miembro sin cuerpo que las hijas deben implementar |
| **`sealed`** | Modificador que impide heredar o sobrescribir |
| **`closed`** | Jerarquía cerrada de C# 15 para exhaustividad |
| **Clase abstracta** | Molde incompleto que no se puede instanciar |
| **Interface** | Contrato de comportamiento que una clase puede implementar |
| **Polimorfismo** | Un mismo mensaje con respuestas distintas según el objeto |
| **Casting** | Conversión de tipos; `is` comprueba y `as` convierte sin excepción |
| **Pattern matching** | Comprobación y extracción de tipos en una sola expresión |
| **Boxing** | Empaquetar un tipo por valor en un `object` |
| **Tipo unión** | Valor que puede ser uno de varios tipos de caso cerrados |
| **Exhaustividad** | Cubrir todos los casos de un conjunto cerrado en un `switch` |
| **Composición** | Relación «tiene un»: la clase se monta con otras |
| **SRP** | Responsabilidad única: una razón para cambiar por clase |
| **DIP** | Inversión de dependencias: depende de abstracciones |
| **Excepción** | Objeto que describe un fallo excepcional de ejecución |
| **`Result`** | Unión que modela como datos el éxito (tipos con su dato) y el error (jerarquía `Errors/`) |
| **Jerarquía de errores** | `abstract record XError(Codigo, Mensaje)` con hojas `sealed` en `Errors/`, una por fallo de negocio |
| **Patrón repositorio** | Contrato de acceso a datos con implementaciones intercambiables |
| **Validador** | Componente que devuelve los errores de un dominio como datos |
| **`ref` / `out` / `in`** | Modificadores de paso de parámetros por referencia |

## 12.6. Ejercicios de repaso

1. **Modela una jerarquía** `Animal` abstracta con `HacerSonido()` y dos hijas; usa `override` y comprueba el polimorfismo desde una lista de `Animal`.
2. **Cierra una jerarquía** con `sealed` y vuelve a cerrarla con `closed` en C# 15; elimina un caso de un `switch` y anota el error CS8509 que aparece.
3. **Declara una `union`** `FormaPago(Tarjeta, Bizum, Efectivo)` y escribe un `switch` exhaustivo que muestre el mensaje de cada caso, sin `default`.
4. **De dos formas** de modelar un pedido, decide entre herencia y composición y justifica la elección con la regla `IS-A`/`HAS-A`.
5. **Aplica SOLID** a una clase que hace cinco cosas: divídela por responsabilidades y explica qué principio has aplicado en cada cambio.
6. **Implementa la misma transferencia** dos veces: una con excepciones personalizadas y otra con una unión de dominio; compara las firmas resultantes.
7. **Monta la cadena DAWBank** (repositorio en memoria, validador, servicio y controlador) y añade un código de error nuevo sin tocar el `switch` del controlador.
8. **Escribe un `switch` exhaustivo** sobre la jerarquía de alumnos de la práctica 6 (ordinario y libre) y comprueba el error CS8509 al quitar un caso.
9. **Compara `ref`, `out` e `in`** en un método que calcule el área de un rectángulo; explica por qué en un `struct` `in` protege todo y en una clase solo la variable.
10. **Revisa el `.csproj`** de un proyecto antiguo: ajusta `LangVersion`, `Nullable` y `TreatWarningsAsErrors` y corrige los avisos que aparezcan.

## 12.7. ¿Qué viene después?

En la **UD06: Programación genérica y funcional** cerrarás el círculo de `Result`: los genéricos te permitirán declarar **una sola vez** un `Result<T>` que devuelva el dato y el error juntos, sin crear una unión por entidad.

| Tema de la UD actual | Se usa en la siguiente UD para |
| :--- | :--- |
| Tipos union y `Result` | Declarar `Result<T>` genérico y reutilizarlo en todas las entidades |
| Interfaces y DIP | Escribir repositorios y servicios genéricos `IRepository<T>` |
| Herencia y polimorfismo | Componer colecciones genéricas de cualquier tipo |
| Patrón repositorio | Ampliarlo con EF Core y bases de datos reales |
| Excepciones y `Result` | Elegir el mecanismo de error adecuado en cada capa |
| `.csproj` y calidad | Mantener la compilación limpia en proyectos grandes |

## 12.8. Mapa de conexiones entre temas

```mermaid
graph LR
    UD01["UD01:<br/>Introducción"] --> UD02["UD02:<br/>Estructurada<br/>y Modular"]
    UD02 --> UD03["UD03:<br/>Almacenamiento<br/>Estático"]
    UD03 --> UD04["UD04:<br/>POO"]
    UD04 --> UD05["UD05:<br/>POO<br/>Avanzada"]
    UD05 --> UD06["UD06:<br/>Genérica<br/>y Funcional"]
    UD06 --> UD07["UD07:<br/>Colecciones<br/>Dinámicas"]
    UD07 --> UD08["UD08:<br/>Ficheros"]
    UD08 --> UD09["UD09:<br/>Bases de<br/>Datos"]
    UD09 --> UD10["UD10:<br/>BDOO"]
    UD10 --> UD11["UD11:<br/>Interfaces<br/>Gráficas"]
    style UD01 fill:#4CAF50,color:#fff
    style UD02 fill:#4CAF50,color:#fff
    style UD03 fill:#2196F3,color:#fff
    style UD04 fill:#FF9800,color:#fff
    style UD05 fill:#FF9800,color:#fff
    style UD06 fill:#9C27B0,color:#fff
    style UD07 fill:#9C27B0,color:#fff
    style UD08 fill:#f44336,color:#fff
    style UD09 fill:#f44336,color:#fff
    style UD10 fill:#f44336,color:#fff
    style UD11 fill:#607D8B,color:#fff
```

## Buenas prácticas

- [ ] Repasar los conceptos clave antes de empezar la práctica
- [ ] Seguir el patrón Análisis → Diseño (en papel) → Codificación
- [ ] Preferir composición a herencia y interfaces a clases concretas
- [ ] Reservar las excepciones para lo excepcional y devolver `Result` para el negocio
- [ ] Usar el resumen como referencia rápida durante el examen
- [ ] Practicar los ejercicios de repaso hasta dominarlos
