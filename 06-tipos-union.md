- [6. Tipos union](#6-tipos-union)
  - [6.1. El problema: `object` y `dynamic` no bastan](#61-el-problema-object-y-dynamic-no-bastan)
  - [6.2. ¿Qué es un tipo unión?](#62-qué-es-un-tipo-unión)
  - [6.3. Declaración con la palabra clave `union`](#63-declaración-con-la-palabra-clave-union)
    - [Qué genera el compilador](#qué-genera-el-compilador)
    - [Los tipos de caso](#los-tipos-de-caso)
  - [6.4. Conversiones implícitas](#64-conversiones-implícitas)
  - [6.5. Pattern matching y exhaustividad](#65-pattern-matching-y-exhaustividad)
    - [El brazo `null`](#el-brazo-null)
  - [6.6. Unión, jerarquía cerrada o interface](#66-unión-jerarquía-cerrada-o-interface)
  - [6.7. Matiz del profesor: ¿cuándo conviene una unión?](#67-matiz-del-profesor-cuándo-conviene-una-unión)
  - [¿Qué viene después?](#qué-viene-después)
  - [Buenas prácticas](#buenas-prácticas)



# 6. Tipos union

> 💡 **Punto de partida:** Pides comida en Glovo y tu pedido está en uno de estos estados: «preparando», «en camino» o «entregado». Tu app tiene un `switch` que trata los tres… hasta que un día el restaurante añade «incidencia» y el `switch` sigue compilando igual, tan tranquilo, sin avisarte de que ya no lo cubre todo. ¿Cómo puede el compilador obligarte a tratar todos los casos — y el día que aparezca uno nuevo, gritarte al compilar?

En este punto verás los **tipos union**, una novedad de C# 15 que permite decir «esta variable vale *uno de estos tipos*» y dejar que el compilador se encargue de que no se te escape ninguno.

**Objetivos de aprendizaje:**

- Explicar qué es un tipo unión y en qué se diferencia de `object`, `dynamic` e `interface`
- Declarar una unión con la palabra clave `union` y saber qué genera el compilador por debajo
- Aplicar las conversiones implícitas de tipos de caso a la unión
- Escribir `switch` exhaustivos sobre uniones y entender los errores CS8509 y CS8655
- Elegir entre `interface`, jerarquía `closed` y `union` según el problema que se plantee

## 6.1. El problema: `object` y `dynamic` no bastan

En el punto 3 vimos que `object` guarda cualquier cosa y que `dynamic` delega la comprobación al tiempo de ejecución. Eso está bien cuando de verdad no sabes qué va a llegar, pero es un problema cuando **sí** lo sabes: tú diseñas el programa, tú conoces el conjunto de posibilidades y, aun así, el compilador no puede ayudarte.

Fíjate en lo que pasa cuando metemos «de todo» en una lista de `object`:

```csharp
// ❌ MALO: el compilador no sabe qué puede haber dentro
object[] mensajes = { "Hola", 42, true };

foreach (object m in mensajes)
{
    string texto = (string)m;  // 💥 InvalidCastException en tiempo de ejecución con el 42
}
```

Con `dynamic` el programa no revienta al castear, pero cambia el problema de sitio: ahora es el tiempo de ejecución quien descubre que `42` no es un texto, y con suerte lo notas en pruebas… o en producción.

> 📝 **Nota:** El patrón de fondo es el mismo que en el punto 2 con las jerarquías `closed`: cuando **tú** conoces el conjunto completo de posibilidades, el mejor sitio para declararlo es **el propio tipo**, y el mejor revisor es el **compilador**. Los tipos union son la respuesta de C# 15 a esa idea, aplicada a los datos.

## 6.2. ¿Qué es un tipo unión?

Un **tipo unión** (*union type*) representa un valor que puede ser **uno de varios tipos de caso**. Tú declaras la lista completa de casos y el compilador garantiza que tu código los trata todos.

Sus características esenciales son:

- **Es cerrado**: los tipos de caso los listas tú en la declaración; nadie puede añadir otro desde fuera.
- **No hay herencia**: una unión no se extiende ni se implementa; compone tipos existentes en un conjunto de alternativas.
- **No añade comportamiento**: a diferencia de `record`, la unión no aporta igualdad, clonación ni deconstrucción; solo responde a «¿de qué tipo es este valor?».
- **Es de valor**: por debajo, una unión declarada con `union` se convierte en un `struct` (lo veremos en el apartado siguiente).

📌 **Ejemplo real:** WhatsApp maneja mensajes que pueden ser texto, foto, vídeo, audio o ubicación. Cada uno de esos tipos ya existe y se procesa a su manera; lo que falta es una forma de decir «un mensaje es *uno de estos cinco*» y que la app esté obligada a tratar los cinco. Eso es exactamente lo que modela un tipo unión.

## 6.3. Declaración con la palabra clave `union`

Declarar una unión es tan sencillo como indicar el nombre y, entre paréntesis, los tipos de caso. Vamos a modelar los mensajes de una app de chat:

```csharp
public record class Texto(string Contenido);
public record class Foto(string Ruta);
public record class Video(string Ruta, int DuracionSegundos);

// La unión: un Mensaje es Texto, Foto o Video
public union Mensaje(Texto, Foto, Video);
```

Con esa única línea ya puedes usar `Mensaje` como tipo en todo tu programa, asignarle cualquiera de los tres casos y escribir `switch` que el compilador compruebe (lo vemos en el 6.5).

### Qué genera el compilador

Debajo del azúcar, `union` genera un `struct` con un constructor por cada tipo de caso y una propiedad `Value` de tipo `object?` que guarda el valor:

```csharp
// Lo que el compilador genera por ti (simplificado)
[Union]
public struct Mensaje : IUnion
{
    public Mensaje(Texto value) => Value = value;
    public Mensaje(Foto value) => Value = value;
    public Mensaje(Video value) => Value = value;

    public object? Value { get; }
}
```

Este diseño tiene dos consecuencias que conviene conocer:

- **Boxing**: si un tipo de caso es un tipo de valor (`int`, `bool`, un `struct`…), al guardarlo en `Value` se **caja**, porque `Value` es una referencia. Es el precio de una única columna de almacenamiento para todos los casos.
- **Restricciones del cuerpo**: si le añades miembros a la unión, no puedes declarar campos de instancia, propiedades automáticas ni eventos tipo campo; y los constructores públicos con un solo parámetro los genera el compilador (los tuyos deben delegar con `this(...)`).

> 💡 **Consejo:** Piensa en la unión como en una **caja con una casilla etiquetada**: la casilla siempre contiene uno de los tipos que declaraste, y la etiqueta la pone el propio valor. Tu trabajo no es gestionar la casilla, sino responder a «¿qué hay dentro?».

### Los tipos de caso

Casi cualquier tipo sirve de caso, siempre que pueda convertirse a `object`:

```csharp
// Un caso puede ser un record, un struct, una interfaz, otro nullable...
public union IntOTexto(int, string);

// Unión con un caso anulable: el valor puede "no tener nada"
public union Lectura(double, bool, string?);
```

> 📝 **Nota:** C# también permite uniones con tipos genéricos (`union Opcion<T>(…)`) y con cuerpo de miembros, pero los genéricos los veremos en la unidad siguiente; aquí nos centramos en uniones de tipos concretos, que son las del 90 % de los casos.

## 6.4. Conversiones implícitas

Desde que existe la unión, cada tipo de caso se puede asignar a ella **sin cast ni conversión explícita**: el compilador genera una conversión implícita para cada caso.

```csharp
// ✅ Conversión implícita: cada caso cabe en la unión
Mensaje m1 = new Foto("viaje.jpg");
Mensaje m2 = new Texto("¿Llegamos pronto?");
Mensaje m3 = new Video("demo.mp4", 42);

// ❌ Error de compilación: string no es un tipo de caso de Mensaje
Mensaje m4 = "hola";
```

Dos matices importantes:

- Si un valor encaja en **dos tipos de caso** por igual, la conversión es ambigua y el compilador lo dice; no elige por ti.
- Si además defines tu propia conversión implícita para ese tipo, **la tuya tiene prioridad** sobre la conversión generada por la unión.

📌 **Ejemplo real:** Es lo mismo que hace un cajero automático cuando acepta «billetes de 5, 10, 20, 50 y 100»: tú metes el billete que tengas y la máquina lo acepta sin que tengas que convertirlo a nada. Lo que **no** acepta es una moneda de 500, igual que `Mensaje` no acepta un `string`.

## 6.5. Pattern matching y exhaustividad

Aquí está la gran recompensa. Cuando haces pattern matching sobre una unión, el compilador **desenvuelve** el valor y comprueba que has cubierto todos los tipos de caso:

```csharp
public static string Descripcion(Mensaje m) => m switch
{
    Texto t => $"Texto: {t.Contenido}",
    Foto f  => $"Foto: {f.Ruta}",
    Video v => $"Vídeo de {v.DuracionSegundos} segundos",
    // Sin default: la unión está declarada con tres casos y aquí están los tres
};
```

El patrón `Foto f` no comprueba si `m` «es una Foto» a nivel de instancia: comprueba si el **contenido** de `Value` es una `Foto` y, si lo es, te lo entrega ya tipado. Por eso no hay cast en ningún sitio.

La exhaustividad funciona así:

- Si **falta un caso**, el compilador lo rechaza con el error **CS8509** («el switch no cubre todos los valores de tipo de caso»).
- Si mañana añades un cuarto tipo de caso (`Audio`), **todos** los `switch` de la unión dejarán de compilar hasta que los completes: el cambio se propaga solo, en el orden contrario al que temías en el punto de partida.

> ⚠️ **Advertencia:** Un brazo `_` o `var` **absorbe** todos los casos, incluidos los futuros, y el compilador deja de avisarte. Si quieres conservar la red de seguridad, usa brazos explícitos para cada caso.

### El brazo `null`

Cuando un tipo de caso es anulable (como `Lectura(double, bool, string?)`), el contenido de la unión puede ser `null` y tu `switch` debe contemplarlo:

```csharp
public union Lectura(double, bool, string?);

static string Describir(Lectura r) => r switch
{
    double d => $"Número: {d}",
    bool b   => $"Booleano: {b}",
    string s => $"Texto: {s}",
    null     => "Sin lectura",   // sin este brazo: error CS8655
};
```

La regla práctica es sencilla: **prefiere el brazo `null` a `_` o `var`**. El `null` declara tu intención y sigue avisándote cuando aparezca un caso nuevo; el `_` lo tapa todo.

> 📝 **Nota:** Este «cubrir todos los casos sin `default`» es exactamente la misma garantía de **exhaustividad** que ofrecen las jerarquías `closed` del punto 2. Cambia la forma (tipos de caso en lugar de subclases), pero la idea de diseño es la misma: el conjunto lo defines tú y el compilador lo vigila.

## 6.6. Unión, jerarquía cerrada o interface

Ya tenemos tres mecanismos para modelar conjuntos cerrados de tipos. ¿Cuál elegir? Esta tabla resume las diferencias:

| Aspecto | `interface` | Jerarquía `closed` | Tipo `union` |
| :--- | :--- | :--- | :--- |
| **Quién añade casos** | Cualquiera | Solo tu ensamblado | Nadie: los listas tú al declararla |
| **Qué modela** | Comportamiento compartido | Subclases con lógica común | Un valor que es uno de varios tipos |
| **Herencia** | Sí, múltiple | Sí, limitada al ensamblado | No: compone, no hereda |
| **Miembros que debes escribir** | Todos los de la interfaz | Los `abstract`/`virtual` que correspondan | Ninguno |
| **Exhaustividad del `switch`** | No | Sí, sobre los descendientes directos | Sí, sobre los tipos de caso |
| **¿Puede crecer el conjunto?** | Sí, sin avisar a nadie | Solo si tu ensamblado lo amplía | No: cambiar la lista es cambiar el tipo |

La guía de decisión, en corto:

- Hay **comportamiento compartido** («todo esto sabe hacer `Calcular()`») → `interface` o clase base.
- Hay **subclases con lógica propia** y solo tu ensamblado debe ampliar el conjunto → jerarquía `closed`.
- Solo necesitas **guardar uno de varios tipos** y responder «¿cuál es?» → tipo `union`.

📌 **Ejemplo real:** Netflix decide sus planes de suscripción como una jerarquía `closed` porque cada plan tiene **comportamiento** (precios, descuentos, límites de dispositivos). En cambio, «el siguiente episodio de una serie puede ser un tráiler, un episodio o un «ya visto»» es un caso de unión: son tipos distintos que solo hay que **distinguir**, sin lógica común que compartir.

## 6.7. Matiz del profesor: ¿cuándo conviene una unión?

La tentación con una novedad es usarla para todo. Antes de sustituir tu `interface` favorita por una unión, pregúntate dos cosas:

- **¿Los casos comparten comportamiento?** Si `Foto` y `Video` necesitan ambos un método `Comprimir()`, eso no es una unión: es una jerarquía o una interface. La unión solo modela «¿cuál de estos tipos es?», no «¿qué hacen en común?».
- **¿El conjunto es realmente cerrado?** Si el lunes pueden aparecer casos nuevos sin que tú los apruebes, una unión te obligará a reabrir la declaración en cada cambio… y eso está bien, porque el cambio es **explícito** y el compilador repasará todos los `switch` contigo.

> 📝 **Nota — adelanto:** En el punto 9 veremos uno de los usos clásicos de las uniones: modelar **errores como datos** con un tipo `Result` («o todo va bien, o hay un error»), en lugar de lanzar excepciones para controlar fallos esperados.

> 💡 **Analogía:** Una unión es como una plaza de parking con plazas numeradas: solo caben los coches que tú hayas señalado, y para saber en cuál está cada uno solo tienes que mirar el número. Una `interface`, en cambio, es un distintivo de «sabe hacer algo» que puede llevar cualquier coche que pase por allí.

---

**Resumen del punto:**

| Concepto | Descripción |
| :--- | :--- |
| **Tipo unión** | Valor que puede ser uno de varios tipos de caso, cerrados por quien declara |
| **Palabra clave `union`** | Declara la unión: `public union Mensaje(Texto, Foto, Video);` |
| **Tipos de caso** | Cualquier tipo que convierta a `object`: clases, structs, interfaces, nullables |
| **`Value` y boxing** | La unión guarda el valor en `object? Value`; los tipos de valor se cajan |
| **Conversión implícita** | Cada tipo de caso se asigna a la unión sin cast |
| **Exhaustividad** | El `switch` debe cubrir todos los casos; si falta uno → error CS8509 |
| **Brazo `null`** | Con casos anulables, usa `null` y no `_` para seguir recibiendo avisos (CS8655) |
| **Unión vs `closed` vs `interface`** | Valor uno-de-varios vs subclases con lógica vs comportamiento compartido |

## ¿Qué viene después?

En el siguiente punto veremos diseño: herencia frente a composición y los principios SOLID. Después, en el punto 9, llegará `Result`, el tipo que en C# 15 puede declararse como una unión para modelar «éxito o error» como datos, sin excepciones.

## Buenas prácticas

- [ ] Declarar una unión cuando el valor es «uno de una lista fija de tipos» y no hay comportamiento compartido
- [ ] Preferir interfaces o clases base cuando los tipos comparten métodos o estado
- [ ] Escribir brazos explícitos por tipo de caso en el `switch`; evitar `_` y `var` si quieres conservar los avisos
- [ ] Usar el brazo `null` cuando algún tipo de caso sea anulable
- [ ] Aprovechar que añadir un caso nuevo obliga al compilador a repasar todos los `switch`
- [ ] Dejar de usar `object` y `dynamic` cuando el conjunto de posibilidades lo conozcas tú
