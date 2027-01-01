- [9. Result frente a excepciones](#9-result-frente-a-excepciones)
  - [9.1. Las excepciones: úsalas para lo excepcional](#91-las-excepciones-úsala-para-lo-excepcional)
  - [9.2. La misma transferencia con excepciones](#92-la-misma-transferencia-con-excepciones)
  - [9.3. Los errores del dominio son datos](#93-los-errores-del-dominio-son-datos)
  - [9.4. La misma transferencia con `Result`](#94-la-misma-transferencia-con-result)
  - [9.5. Excepción frente a `Result`: cuándo usar cada uno](#95-excepción-frente-a-result-cuándo-usar-cada-uno)
  - [9.6. Los errores van en su jerarquía](#96-los-errores-van-en-su-jerarquía)
  - [¿Qué viene después?](#qué-viene-despues)
  - [Buenas prácticas](#buenas-prácticas)



# 9. Result frente a excepciones

> 💡 **Punto de partida:** Ana quiere transferir 500 € y solo tiene 120 € en la cuenta. ¿Lanzamos una excepción… o le devolvemos un resultado? Piensa en lo que pasaría si el banco lanzara una excepción cada vez que un cajero detecta saldo insuficiente: esa excepción saltaría miles de veces al día, en toda la red de oficinas… y el programa seguiría funcionando igual. Entonces, ¿de verdad es una excepción?

En este punto aplicaremos los **tipos union** del punto 6 a un problema real de diseño: modelar los resultados de una operación bancaria. Veremos la misma transferencia implementada **dos veces**, primero con excepciones y después con `Result`, y aprenderemos a decidir cuándo corresponde cada mecanismo.

**Objetivos de aprendizaje:**

- Distinguir un error de negocio esperado de un fallo excepcional
- Implementar una transferencia bancaria con excepciones personalizadas y analizar sus problemas
- Modelar los desenlaces de un dominio como datos con una unión de C# 15
- Agrupar los errores de negocio en una jerarquía `closed` + `sealed` dentro de la carpeta `Errors/`
- Escribir servicios que devuelven `Result` y `switch` exhaustivos sin `default`
- Elegir entre excepción y `Result` según la regla «excepcional frente a esperado»

## 9.1. Las excepciones: úsalas para lo excepcional

En el punto 6 de la UD04 aprendiste a lanzar y capturar excepciones, y en el punto 2.4 de esta unidad creamos nuestras propias heredando de `Exception`. Repasemos la idea central: una excepción es un **evento anormal que interrumpe el flujo normal del programa**; quien la lanza detiene su ejecución y el error viaja por la pila hasta que alguien lo captura — o hasta que el programa se cae.

Eso está muy bien… para lo que es de verdad **excepcional**. La regla del profesor es corta:

> 💡 **Consejo:** Una excepción se lanza cuando **nadie puede continuar razonablemente** sin resolver el problema: el servidor de base de datos está caído, hay un bug, falta un fichero imprescindible. Si el programa **puede** seguir —y además el fallo se espera a diario—, eso no es una excepción: es un resultado.

La tabla `situación → mecanismo` te la puedes llevar al examen:

| Situación | ¿Qué es en realidad? | Mecanismo |
| :--- | :--- | :--- |
| **La base de datos está caída al guardar** | Fallo de infraestructura; nadie puede continuar | Excepción |
| **Índice fuera de rango en un bucle** | Error de programación (bug) | Excepción |
| **Llega `null` donde se exige un valor** | Error de programación | Excepción (`ArgumentNullException`) |
| **Saldo insuficiente en una transferencia** | Desenlace esperado del negocio; pasa miles de veces al día | **Resultado** (9.4) |
| **El IBAN no existe** | El usuario se equivocó al escribirlo | **Resultado** (9.4) |
| **Cantidad negativa en una transferencia** | Dato inválido que el validador debe informar | **Resultado** (9.4) |

📌 **Ejemplo real:** Netflix, cuando un servidor del CDN se cae, lanza y captura excepciones de infraestructura: nadie puede «seguir leyendo el vídeo» con ese servidor roto. Pero cuando eliges un plan que no admite más dispositivos, la app **te devuelve un aviso con un código**, no una excepción: es un desenlace previsto por el negocio que la interfaz debe mostrar.

> ⚠️ **Advertencia:** Abusar de las excepciones para controlar el flujo de negocio es un error de diseño clásico. Si tu `catch` aparece miles de veces al día en los registros del servidor, estás usando una alarma de incendios para avisar de que «la tienda abre a las diez». Además, construir y propagar una excepción es **caro** (captura la pila de llamadas) y hace el flujo difícil de leer.

> 📝 **Nota:** Nada de lo anterior dice que las excepciones sean «malas». Son una herramienta excelente… para su caso: lo que el llamante **no puede manejar razonablemente**. Los errores que el llamante **sí** maneja todos los días —leerlos, informarlos, reintentarlos— merecen otra cosa: convertirse en **datos**.

## 9.2. La misma transferencia con excepciones

Vamos a montar el dominio de **DAWBank** primero, porque las dos versiones del punto compartirán exactamente los mismos tipos: una enumeración de tipos de cuenta, un registro `Cuenta` y un mini almacén en memoria.

```csharp
public enum TipoCuenta { Corriente, Ahorro, Deposito }

public record class Cuenta(string Iban, string Titular, decimal Saldo, TipoCuenta Tipo);

// Mini almacén en memoria: lo usan las DOS versiones de este punto
public class CuentasEnMemoria
{
    // Arrays puros (UD03): sin colecciones dinámicas
    private readonly Cuenta[] _cuentas = new Cuenta[10];
    private int _total;

    public void Alta(Cuenta cuenta) => _cuentas[_total++] = cuenta;

    public Cuenta? Buscar(string iban)
    {
        for (var i = 0; i < _total; i++)
            if (_cuentas[i].Iban == iban)
                return _cuentas[i];

        return null;   // no hay coincidencia
    }

    public void Guardar(Cuenta cuenta)
    {
        for (var i = 0; i < _total; i++)
            if (_cuentas[i].Iban == cuenta.Iban)
            {
                _cuentas[i] = cuenta;   // actualización
                return;
            }

        _cuentas[_total++] = cuenta;    // alta (hasta 10; para crecer, el acordeón de la UD03)
    }
}
```

Con el dominio listo, escribimos la primera versión: **con excepciones personalizadas**, igual que las que fabricamos en el punto 2.4. Fíjate en que la firma es `void`: no devuelve nada, solo «promete» que, si algo falla, salta una excepción.

```csharp
// Exceptions/CuentaInexistenteException.cs → namespace DAWBank.Exceptions
// Excepciones personalizadas del dominio (vistas en el punto 2.4)
public class CuentaInexistenteException : Exception
{
    public string Iban { get; }

    public CuentaInexistenteException(string iban)
        : base($"La cuenta {iban} no existe.")
    {
        Iban = iban;
    }
}

public class SaldoInsuficienteException : Exception
{
    public decimal Disponible { get; }
    public decimal Solicitado { get; }

    public SaldoInsuficienteException(decimal disponible, decimal solicitado)
        : base($"Saldo insuficiente: hay {disponible} y se intentaron transferir {solicitado}.")
    {
        Disponible = disponible;
        Solicitado = solicitado;
    }
}

public class TransferenciaService(CuentasEnMemoria cuentas)
{
    public void Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)
    {
        Cuenta origen = cuentas.Buscar(ibanOrigen)
            ?? throw new CuentaInexistenteException(ibanOrigen);
        Cuenta destino = cuentas.Buscar(ibanDestino)
            ?? throw new CuentaInexistenteException(ibanDestino);

        if (origen.Saldo < cantidad)
        {
            throw new SaldoInsuficienteException(origen.Saldo, cantidad);
        }

        cuentas.Guardar(origen with { Saldo = origen.Saldo - cantidad });
        cuentas.Guardar(destino with { Saldo = destino.Saldo + cantidad });
    }
}
```

Y este es el llamador: para estar seguro de no dejarnos nada, debe envolver la llamada en un `try` con un `catch` por cada tipo de excepción que el servicio pueda lanzar.

```csharp
var banco = new CuentasEnMemoria();
banco.Alta(new Cuenta("ES9121000418450200051332", "Ana", 1200m, TipoCuenta.Corriente));
banco.Alta(new Cuenta("ES9121000418450200051333", "Luis", 300m, TipoCuenta.Ahorro));

var servicio = new TransferenciaService(banco);

try
{
    servicio.Transferir("ES9121000418450200051332", "ES9121000418450200051333", 500m);
    Console.WriteLine("Transferencia realizada.");
}
catch (CuentaInexistenteException e)
{
    Console.WriteLine($"No existe la cuenta {e.Iban}.");
}
catch (SaldoInsuficienteException e)
{
    Console.WriteLine($"Saldo insuficiente: hay {e.Disponible} € y pediste {e.Solicitado} €.");
}
```

Funciona, pero mira la versión con ojos críticos. La lista de problemas es larga:

- **La firma no cuenta nada.** `void Transferir(...)` solo dice «devuelve nada»; no revela que puede terminar de varias formas concretas y conocidas. Para saberlo hay que leer el cuerpo… o el manual.
- **El compilador no obliga a capturar nada.** Si olvidas un `catch`, el programa compila perfecto y el error aparece en tiempo de ejecución —o peor, en producción.
- **El control de flujo salta por la pila.** La excepción interrumpe el método a mitad y viaja hacia arriba hasta encontrar un `catch`; el flujo real es difícil de seguir leyendo el código de arriba abajo, y construir la excepción (con su pila de llamadas) tiene coste.
- **Cada llamante repite el mismo `try`/`catch`.** Diez llamantes, diez parejas de `catch` que hay que mantener al día; si el servicio añade una excepción nueva, hay que revisarlos todos a mano.
- **Los datos del error viajan «en la excepción».** El saldo disponible está ahí, pero solo quien captura puede verlo; el resto del programa no sabe ni que existía esa posibilidad.

> 💡 **Analogía:** Es como un mensajero que, si no encuentra a nadie en casa, **grita** en vez de dejar una nota: el grito recorre toda la escalera hasta que alguien lo oye, y quien lo oye no sabía que tenía que esperar un grito.

## 9.3. Los errores del dominio son datos

Llegamos al argumento central del punto. Antes de decidir nada, separemos dos cosas que suenan parecido pero no lo son:

- **Error de negocio esperado:** un desenlace que el dominio contempla de antemano, que quien diseña conoce y que el llamante tiene que manejar (mostrar un mensaje, ofrecer un reintento…). «Saldo insuficiente» es el ejemplo perfecto: no es un fallo, es una **respuesta**.
- **Fallo excepcional:** algo que no estaba previsto y que impide seguir: la base de datos caída, un bug nuestro, un fichero de configuración ausente. Nadie puede «continuar normalmente» con eso dentro.

Piénsalo desde el punto de vista del **diseñador** de DAWBank. Tú decides qué puede salir mal en una transferencia y el conjunto es **cerrado y conocido**:

1. Todo va bien: se realiza la transferencia.
2. No existe la cuenta de origen o de destino.
3. No hay saldo suficiente.

Ese «un caso correcto + unos posibles errores» es exactamente lo que modela una **unión** del punto 6: cada desenlace es un caso del tipo, y el compilador obliga a tratarlos todos. Y fíjate que la idea ya te suena de dos sitios: es el mismo espíritu que las jerarquías `closed` del punto 2 («el conjunto lo defino yo y el compilador lo vigila») y las uniones del punto 6 («valor que es uno de estos tipos, con exhaustividad CS8509»).

📌 **Ejemplo real:** Cuando haces una transferencia en la app de tu banco y hay un problema, la API **te devuelve códigos de error** como `SALDO_INSUFICIENTE` o `CUENTA_NO_EXISTE` (con su mensaje y sus datos), no una excepción cruda. El banco modela sus errores como **datos** porque son respuestas previstas que su sistema —y el tuyo— tienen que procesar a diario.

```mermaid
graph LR
    subgraph S1["Con excepción: el control salta"]
        A1["Llamar Transferir()"] --> A2{"¿Puede fallar?"}
        A2 -->|Sí| A3["throw SaldoInsuficienteException"]
        A3 --> A4["Salta hasta el catch más cercano"]
        A2 -->|No| A5["void: no devuelve nada"]
    end
    subgraph S2["Con Result: el fallo es un valor"]
        B1["Llamar Transferir()"] --> B2{"¿Puede fallar?"}
        B2 -->|Sí| B3["Devuelve SinSaldo(disponible, solicitado)"]
        B2 -->|No| B4["Devuelve TransferenciaRealizada(saldo nuevo)"]
    end
    style A1 fill:#2196F3,color:#fff
    style A2 fill:#607D8B,color:#fff
    style A3 fill:#f44336,color:#fff
    style A4 fill:#f44336,color:#fff
    style A5 fill:#4CAF50,color:#fff
    style B1 fill:#2196F3,color:#fff
    style B2 fill:#607D8B,color:#fff
    style B3 fill:#FF9800,color:#fff
    style B4 fill:#4CAF50,color:#fff
```

> 📝 **Nota:** La izquierda es lo que hicimos en 9.2: el error **detiene** el flujo y hay que ir a buscarlo. La derecha es lo que vamos a hacer en 9.4: el error **vuelve** por el mismo camino que el éxito, como un valor más, y el flujo sigue su curso.

## 9.4. La misma transferencia con `Result`

Ahora la misma transferencia, pero modelando cada desenlace como **un caso de una unión de C# 15**. Cada tipo de caso lleva los datos que ese desenlace necesita, ni más ni menos:

```csharp
// Errors/SinSaldo.cs, Errors/CuentaInexistente.cs → namespace DAWBank.Errors
// Cada error lleva SUS datos: el que falla es quien los necesita
public record class SinSaldo(decimal Disponible, decimal Solicitado);
public record class CuentaInexistente(string Iban);

// Result/ResultTransferencia.cs → namespace DAWBank.Result
// El éxito es una clase con su dato, no un string
public record class TransferenciaRealizada(decimal SaldoNuevo);

// La unión: el resultado de una transferencia ES uno de estos tres
public union ResultTransferencia(TransferenciaRealizada, SinSaldo, CuentaInexistente);
```

> 📝 **Nota — las tres carpetas del resultado:** el **éxito** y la **unión** viven en `Result/`, los **errores** en `Errors/` y las **excepciones** en `Exceptions/`. Son tres cosas distintas y el alumno debe verlas separadas: `Result` comunica desenlaces, `Errors` describe qué puede fallar y `Exceptions` se reserva para lo excepcional de verdad.

El servicio es idéntico al de 9.2 en su lógica, con dos cambios decisivos: la firma **devuelve** `ResultTransferencia` en lugar de `void`, y en lugar de `throw` hace `return` con el caso que corresponda. Usamos el mismo primary constructor con el almacén que antes.

```csharp
public class TransferenciaService(CuentasEnMemoria cuentas)
{
    public ResultTransferencia Transferir(string ibanOrigen, string ibanDestino, decimal cantidad)
    {
        Cuenta? origen = cuentas.Buscar(ibanOrigen);
        if (origen is null)
        {
            return new CuentaInexistente(ibanOrigen);   // conversión implícita a la unión (6.4)
        }

        Cuenta? destino = cuentas.Buscar(ibanDestino);
        if (destino is null)
        {
            return new CuentaInexistente(ibanDestino);
        }

        if (origen.Saldo < cantidad)
        {
            return new SinSaldo(origen.Saldo, cantidad);
        }

        cuentas.Guardar(origen with { Saldo = origen.Saldo - cantidad });
        cuentas.Guardar(destino with { Saldo = destino.Saldo + cantidad });

        return new TransferenciaRealizada(origen.Saldo - cantidad);
    }
}
```

Y este es el llamador. La diferencia con el `try`/`catch` de 9.2 es brutal: no hay saltos, no hay capturas, y el `switch` **sin brazo `default`** obliga al compilador a comprobar que tratamos los tres desenlaces.

```csharp
var banco = new CuentasEnMemoria();
banco.Alta(new Cuenta("ES9121000418450200051332", "Ana", 1200m, TipoCuenta.Corriente));
banco.Alta(new Cuenta("ES9121000418450200051333", "Luis", 300m, TipoCuenta.Ahorro));

var servicio = new TransferenciaService(banco);

ResultTransferencia resultado =
    servicio.Transferir("ES9121000418450200051332", "ES9121000418450200051333", 500m);

string mensaje = resultado switch
{
    TransferenciaRealizada ok    => $"Hecho. Saldo nuevo: {ok.SaldoNuevo} €",
    SinSaldo sin                 => $"Sin saldo: hay {sin.Disponible} € y pediste {sin.Solicitado} €",
    CuentaInexistente noExiste   => $"La cuenta {noExiste.Iban} no existe",
    // Sin default: si mañana añades un cuarto caso, este switch deja de compilar (CS8509)
};

Console.WriteLine(mensaje);
```

Fíjate en lo que te está contando la firma: `ResultTransferencia Transferir(...)`. **El tipo ya dice la historia completa** —«esta operación termina bien o con uno de estos tres desenlaces»— sin que nadie tenga que leer el cuerpo ni el manual. Y si borras el brazo `SinSaldo` del `switch`, el compilador te lo grita en tiempo de compilación con **CS8509**, igual que en el punto 6.

> 💡 **Truco:** Prueba a añadir un cuarto tipo de caso a la unión —por ejemplo, `CuentaBloqueada`— y vuelve a compilar: todos los `switch` de `ResultTransferencia` fallarán a la vez hasta que los completes. Esa propagación automática del cambio es la misma exhaustividad de las jerarquías `closed`.

## 9.5. Excepción frente a `Result`: cuándo usar cada uno

Ya tienes las dos versiones de la misma transferencia. Llegó el momento de la comparación directa: qué ofrece cada mecanismo y para qué modela.

| Situación | Excepción | `Result` |
| :--- | :--- | :--- |
| **Firma del método** | `void Transferir(...)`: no revela nada | `ResultTransferencia Transferir(...)`: la firma es la historia |
| **Compilador** | No obliga a capturar nada; todo es tiempo de ejecución | Obliga a tratar todos los casos (CS8509) |
| **Control de flujo** | Salta por la pila hasta el `catch` | Valor devuelto; flujo lineal y legible |
| **Coste** | Caro: captura de pila y construcción del error | Un `switch` sobre un valor |
| **Cada llamante** | Repite `try`/`catch` por cada tipo de error | Recibe un dato y lo trata con un `switch` |
| **¿Qué modela?** | Lo excepcional: infraestructura y bugs | Desenlaces de negocio que el dominio contempla |

La regla del profesor, en un bloque para el examen:

> 💡 **Consejo:** **Excepción = excepcional.** Úsala para fallos de infraestructura y errores de programación, cosas que el llamante no puede manejar razonablemente y que deben «burbujear» hasta arriba. **`Result` = todo desenlace que el dominio contempla** y que quien llama va a tener que manejar. Si dudas, pregúntate: «¿esto lo espero a diario en producción?» — si la respuesta es sí, no es una excepción.

> 📝 **Nota:** A veces las dos conviven en el mismo método, y está bien: el servicio devuelve `Result` para los desenlaces de negocio, pero si la base de datos está caída **dentro** del servicio, esa infraestructura rota sigue lanzando una excepción —aunque el método devuelva `Result`—. No cambiamos de mecanismo por capricho: cambiamos porque cambia la **naturaleza** del fallo. La excepción, en ese caso, es la correcta: nadie puede continuar con la base de datos caída.

📌 **Ejemplo real:** Piensa en Glovo: cuando un restaurante está cerrado, la app te lo muestra con un **estado** («cerrado ahora mismo») y te sugiere alternativas: es un desenlace previsto. Pero si el servidor de pagos se cae, el pago **falla con una excepción** que el sistema debe reintentar y alertar: nadie puede «seguir cobrando» con ese servidor roto.

## 9.6. Los errores van en su jerarquía

En 9.4 modelamos los tres desenlaces como casos **planos** de la unión. Funciona… hasta que el dominio crece: DAWBank ya tiene media docena de errores y cada operación nueva añade más. Si seguimos listando errores en la unión, el tipo se convierte en un desplegable infinito y cada servicio repite los mismos casos una y otra vez.

La solución ya la conoces: **una jerarquía**. Los errores se van a su propia carpeta `Errors/`, con una clase **`closed`** como raíz y cada error concreto como `sealed` anidado — el mismo esquema de las jerarquías del punto 2, aplicado a los fallos:

```csharp
// Errors/CuentaError.cs → namespace DAWBank.Errors
public closed record CuentaError(string Codigo, string Mensaje)
{
    public sealed record CuentaInexistente(string Iban)
        : CuentaError("CUENTA_NO_ENCONTRADA", $"La cuenta {Iban} no existe.");

    public sealed record SinSaldo(decimal Disponible, decimal Solicitado)
        : CuentaError("SALDO_INSUFICIENTE",
            $"Saldo insuficiente: hay {Disponible} € y se intentan transferir {Solicitado} €.");
}
```

Cada error concreto lleva **tres cosas**: sus **datos** (el IBAN, los dos importes), su **código** para el programa y su **mensaje** para el usuario. El tipo ya es el código: `CuentaError.SinSaldo` no se confunde con `CuentaError.CuentaInexistente` ni de lejos.

> 💡 **Consejo — ¿por qué `closed` y no `abstract` en la raíz?:** las dos cosas impiden instanciar la raíz, pero **no hacen lo mismo con el `switch`**. Está comprobado compilando:
>
> | Raíz | `switch` sin `_` ni `default` | Qué te dice el compilador |
> | :--- | :--- | :--- |
> | **`closed`** + todas las hojas mapeadas | ✅ compila (0 avisos) | nada: el conjunto está cerrado y lo tienes cubierto |
> | **`closed`** + una hoja nueva sin mapear | ❌ **CS8509** | **«el patrón `SinSaldo` no está incluido»**: te nombra exactamente el error que falta |
> | **`abstract`** + todas las hojas mapeadas | ❌ **CS8509** | «el patrón `_` no está incluido»: el compilador no puede garantizar el conjunto (cualquier ensamblado podría añadir una subclase) y te pide un cajón |
>
> De ahí sale el atajo clásico: poner `_ => 500` para que compile… y **tragarse los errores nuevos**, que caen en ese cajón de basura sin que nadie se entere. Con `closed` no hace falta: el compilador **te dice qué hoja falta** y la mapeas donde toca. Y ojo, `closed` es **implícitamente abstracta** (no se instancia), así que no pierdes nada respecto a `abstract`; la única diferencia es que **solo tu ensamblado puede ampliar el catálogo**, que es justo lo que queremos en un catálogo de errores de dominio.

Y la unión deja de listar errores: se queda con **los casos de éxito y la raíz del error**.

```csharp
// Result/ResultTransferencia.cs → namespace DAWBank.Result
public union ResultTransferencia(TransferenciaRealizada, CuentaError);
```

Fíjate en las tres piezas de este diseño:

- **El éxito son clases, nunca strings.** `TransferenciaRealizada(decimal SaldoNuevo)` lleva el dato del desenlace correcto. Si la operación no tiene nada que transportar, usas un `record Exito` **vacío** como caso de éxito — o directamente el `bool`, que es lo que viene a continuación.
- **El fracaso es la jerarquía.** Un solo caso en la unión para todos los errores posibles.
- **Un solo brazo** en el consumidor para todos los errores, y un brazo por cada caso de éxito:

```csharp
string mensaje = resultado switch
{
    TransferenciaRealizada ok => $"Hecho. Saldo nuevo: {ok.SaldoNuevo} €",
    CuentaError e             => $"[{e.Codigo}] {e.Mensaje}",   // UN brazo para toda la jerarquía
    // Sin default: si mañana añades un caso a la unión, CS8509
};
```

> 📝 **Nota — operaciones sin valor: el `bool`.** Cuando la operación no tiene nada que transportar —un `Borrar`, un `Transferir`, un `Guardar`…—, no hace falta declarar ni un `record Exito` ni ningún tipo nuevo: puedes usar **el propio `bool` como caso de éxito**. El éxito es `true`, el error siempre va por **su** canal, y **cero tipos nuevos**:

```csharp
// Una unión que lleva bool en vez de Exito: cero tipos nuevos
public union Result(bool, AlumnoError);

static string Borrar(Alumno? alumno)
{
    if (alumno is null)
        return Formato(new AlumnoError.NoEncontrado(0));   // el error, por su canal

    Result r = true;                                       // éxito: conversión implícita
    return Formato(r);
}

static string Formato(Result r) => r switch
{
    bool ok => ok ? "Borrado" : "No existía: nada que borrar",   // false NO es un error
    AlumnoError e => $"[{e.Codigo}] {e.Mensaje}",                // UN brazo para la jerarquía
};
```

> ⚠️ **Advertencia — `false` no es un error:** el éxito es `true` y el error **siempre** se devuelve como error (`return new AlumnoError.NoEncontrado(id);`). Un `return false;` **no significa fallo**: significa «operación completada, resultado negativo» (p. ej. «no existía nada que borrar»). Si confundes los dos canales, el `switch` exhaustivo **no te protege**: el error no está donde lo buscas.

Y cuando necesites reaccionar **distinto según el error** —por ejemplo, para loguear—, abres la jerarquía en un `switch` de sentencias y el compilador sigue vigilando los `sealed`:

```csharp
switch (resultado)
{
    case TransferenciaRealizada ok:
        Console.WriteLine($"Hecho. Saldo nuevo: {ok.SaldoNuevo} €");
        break;
    case CuentaError.SinSaldo s:
        Console.WriteLine($"Sin saldo: hay {s.Disponible} € y pediste {s.Solicitado} €");
        break;
    case CuentaError.CuentaInexistente no:
        Console.WriteLine($"La cuenta {no.Iban} no existe");
        break;
}
```

> 📝 **Nota — esto es un ROP camuflado:** acabamos de montar a mano lo que las librerías de programación funcional llaman *Railway Oriented Programming*: una vía de éxito y una de error que nunca se cruzan. En la UD06 verás cómo `Result<T>` elimina la repetición de uniones con genéricos, y más adelante encontrarás librerías como CSharpFunctionalExtensions que te dan `Result<T, E>` hecho; el motivo de hacerlo **aquí a mano** es que entiendas qué hay dentro antes de usarlas.

> 💡 **Consejo:** Para el examen, el esquema completo es: **`Exceptions/`** para lo excepcional (infraestructura, bugs), **`Errors/`** con la jerarquía `closed` + `sealed` para los fallos de negocio, y **`Result/`** con la unión de éxitos + raíz del error. Tres carpetas, tres responsabilidades.

---

**Resumen del punto:**

| Concepto | Descripción |
| :--- | :--- |
| **Excepción** | Mecanismo para lo excepcional: infraestructura caída, bugs, imposible de continuar |
| **Error de negocio** | Desenlace esperado y conocido que el llamante maneja a diario: no es excepcional |
| **Regla del profesor** | Excepción = excepcional; `Result` = todo desenlace que el dominio contempla |
| **`ResultTransferencia`** | Unión de C# 15: casos de éxito + raíz del error, sin listar los errores uno a uno |
| **Firma que cuenta la historia** | `ResultTransferencia Transferir(...)` revela todos los desenlaces posibles |
| **`switch` sin `default`** | Exhaustividad: si falta un caso → error CS8509 en tiempo de compilación |
| **Las dos, juntas** | Un método devuelve `Result` para el negocio y lanza excepción si falla la infraestructura |
| **Errores en jerarquía** | `Errors/` con raíz `closed` y hojas `sealed`: un solo caso en la unión, un solo brazo en el `switch` |
| **Tres carpetas** | `Exceptions/` lo excepcional · `Errors/` errores de negocio · `Result/` éxitos y uniones |

## ¿Qué viene después?

En el siguiente punto montaremos la pieza completa: un **repositorio** de cuentas, unos **validadores** y un **servicio** que devuelve `Result`. El repositorio devolverá `null` cuando una cuenta no exista —porque es un dato, no un error— y el servicio será quien lo transforme en el error de dominio correspondiente, cerrando así la cadena «datos → dominio → resultado».

## Buenas prácticas

- [ ] Lanzar excepciones solo para lo excepcional: fallos de infraestructura y errores de programación
- [ ] Devolver `Result` para todos los desenlaces que el dominio contempla y el llamante maneja
- [ ] Declarar un caso de la unión por cada desenlace posible, con los datos que ese desenlace necesita
- [ ] Escribir el `switch` sin brazo `default` para conservar la exhaustividad (CS8509)
- [ ] Leer la firma del método antes que el cuerpo: si la firma no cuenta los errores, hay un problema de diseño
- [ ] No usar excepciones para errores que aparecerán miles de veces al día en los registros del servidor

