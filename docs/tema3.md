[Regresar al índice](Temas-Unidad2.md)

# Flip-flops y disparo por flanco

**Diseño de Circuitos · Unidad 2 · Semana 8**

> Esta semana no hubo clase teórica: el tema se construyó con la **práctica 007**, una investigación guiada con hojas de datos de Texas Instruments y el texto base. Por eso esta página reúne la teoría que salió de ahí.

---

## 1. Del latch al flip-flop

**Pregunta guía:** ¿por qué un latch no basta cuando muchos elementos de memoria comparten el mismo reloj?

### Latch: sensible al nivel

Un latch D es **transparente**: mientras `EN = 1`, la salida `Q` copia a `D` todo el tiempo, como si hubiera un cable directo. Solo cuando `EN = 0` conserva el último valor.

### Flip-flop: sensible al flanco

Un flip-flop solo mira su entrada en el **instante** en que el reloj cambia de nivel:

- **Flanco de subida (↑):** el reloj pasa de 0 a 1.
- **Flanco de bajada (↓):** el reloj pasa de 1 a 0.

Fuera de ese instante la salida se mantiene, aunque `D` cambie.

```
CLK    ___┌────────┐________┌────────┐___
          ↑        ↓        ↑        ↓
   flanco de    flanco de
   subida       bajada
```

| Característica | Latch D | Flip-flop D |
|---|---|---|
| **¿Cuándo cambia `Q`?** | Durante todo el tiempo con `EN = 1` | Solo en el flanco activo del reloj |
| **Símbolo de la entrada de control** | `EN`, **sin** triángulo | **Triángulo** (indicador dinámico) en `CLK` |
| **Nombre de la entrada** | Habilitación (`EN`, `G` o `C`) | Reloj (`CLK` o `CK`) |
| **Ventaja** | Más simple; sirve para retener datos de un bus | Todos los flip-flops cambian a la vez, una sola vez por ciclo |
| **Limitación** | Con `EN` activa puede cambiar varias veces y aparecen carreras | Más compuertas; exige respetar *setup* y *hold*; tiene una `f_max` |

**Cómo leer el símbolo:**

| En el símbolo del flip-flop… | Significa |
|---|---|
| Triángulo en `CLK`, **sin** círculo | Dispara en flanco de **subida** (ej. 74LS74A) |
| Triángulo en `CLK`, **con** círculo | Dispara en flanco de **bajada** (ej. 74LS112A) |
| Círculo en `PRE'` o `CLR'` | Entrada activa en nivel bajo |

### ¿Por qué el flanco hace predecible al sistema?

Con un latch, la ventana en la que la salida puede cambiar dura **todo el pulso** del reloj, y en ese tiempo un dato puede atravesar varias etapas seguidas (en un registro de desplazamiento, por ejemplo). Con un flip-flop la ventana se reduce a un instante: cada elemento cambia **exactamente una vez por ciclo** y con el valor que tenía su entrada **antes** del flanco. Esa es la base del diseño síncrono.

---

## 2. Tablas y ecuaciones características

La **tabla característica** responde: *¿qué hace el flip-flop con estas entradas?* Indica `Q(t+1)`, el estado que queda **después del flanco activo**, en función del estado actual `Q`.

### Flip-flop D

| D | Q(t+1) | Operación |
|:-:|:-:|---|
| 0 | 0 | Poner a 0 (reset) |
| 1 | 1 | Poner a 1 (set) |

Solo «retrasa» el dato hasta el siguiente flanco. Para mantener el estado hay que volver a aplicar en `D` el valor de `Q`.

### Flip-flop JK

| J | K | Q(t+1) | Operación |
|:-:|:-:|:-:|---|
| 0 | 0 | Q | Mantener |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Q' | **Conmutar (toggle)** |

### Flip-flop T

| T | Q(t+1) | Operación |
|:-:|:-:|---|
| 0 | Q | Mantener |
| 1 | Q' | Conmutar (toggle) |

### Ecuaciones características

| Flip-flop | Ecuación |
|:-:|:-:|
| **D** | `Q(t+1) = D` |
| **JK** | `Q(t+1) = J·Q' + K'·Q` |
| **T** | `Q(t+1) = T·Q' + T'·Q = T ⊕ Q` |

Comprobación del JK con `J = K = 1`: `Q(t+1) = 1·Q' + 0·Q = Q'`, o sea, conmuta.

### El problema del latch SR que resuelve el JK

En el latch SR, `S = R = 1` está **prohibido**: las dos salidas valen lo mismo y, al soltar ambas a la vez, el estado final es impredecible. El JK usa la misma idea (J = *set*, K = *reset*) pero **realimenta las salidas**: `J` solo actúa cuando `Q = 0` y `K` solo cuando `Q = 1`. Así, con `J = K = 1` nunca se activan las dos acciones a la vez y el resultado es útil: **conmuta**. El JK **no tiene combinaciones prohibidas**.

---

## 3. Tabla de excitación

Hace la pregunta **al revés**: parte de una transición deseada `Q(t) → Q(t+1)` y dice **qué entradas necesito** para lograrla. `X` significa «no importa».

| Q(t) | Q(t+1) | D | J | K | T |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | X | 0 |
| 0 | 1 | 1 | 1 | X | 1 |
| 1 | 0 | 0 | X | 1 | 1 |
| 1 | 1 | 1 | X | 0 | 0 |

**Cómo se obtiene cada columna:**

- **D:** siempre es igual al estado siguiente.
- **T:** vale 1 solo cuando el estado cambia: `T = Q(t) ⊕ Q(t+1)`.
- **JK:** en cada transición hay **dos operaciones** que llevan al mismo resultado y solo difieren en una entrada; esa entrada queda como `X`. Por ejemplo, para `0 → 0` sirven «mantener» (`J=0, K=0`) y «reset» (`J=0, K=1`), así que `K = X`.

**¿Por qué el JK tiene más X?** Porque es el único con cuatro operaciones distintas (mantener, reset, set y conmutar): 4 `X` de 8 casillas. El D y el T tienen una sola forma de lograr cada transición.

> 🔭 **Para qué sirve:** en el diseño de un circuito secuencial (semana 9) se mira la transición de cada flip-flop en la tabla de estados, se anotan las entradas con esta tabla y de ahí salen, con mapas de Karnaugh, las ecuaciones de entrada. Las `X` permiten agrupar más casillas y obtener ecuaciones más simples.

---

## 4. Entradas asíncronas: PRE' y CLR'

| Entrada | Qué hace |
|:-:|---|
| `PRE'` (*preset*) | Fuerza `Q = 1` |
| `CLR'` (*clear*) | Fuerza `Q = 0` |

- Se llaman **asíncronas** porque actúan **en cuanto se activan**, sin esperar ningún flanco.
- La barra (el apóstrofo `'`) indica que son **activas en nivel bajo**: actúan con un `0`.

**Efecto en el 74LS74A:**

| PRE' | CLR' | Q | Q' | ¿Qué ocurre? |
|:-:|:-:|:-:|:-:|---|
| 0 | 1 | 1 | 0 | **Preset:** `Q = 1` de inmediato, sin importar reloj ni `D` |
| 1 | 0 | 0 | 1 | **Clear:** `Q = 0` de inmediato |
| 0 | 0 | 1 | 1 | ⚠️ **No permitida:** ambas salidas en alto, ya no son complementarias |
| 1 | 1 | `D` en el flanco ↑ | `D'` | Funcionamiento **síncrono** normal |

**¿Por qué no se usa `PRE' = CLR' = 0`?** Las salidas quedan iguales y, cuando ambas vuelven a 1, el estado final depende de cuál suba primero: es impredecible. Se activa **una sola** a la vez.

**Uso real:** al encender un sistema los flip-flops arrancan en un estado aleatorio. Para que un contador, un registro o una máquina de estados empiece siempre en un estado conocido (por ejemplo `0000`), se conecta `CLR'` a un **circuito de reset de encendido** (una red RC mantiene la línea en 0 unos milisegundos). El mismo principio se usa en el botón de reset de un equipo. `PRE'` se usa cuando el estado inicial debe ser 1.

---

## 5. Circuitos integrados comerciales

Datos tomados de las hojas de datos de Texas Instruments (serie SN74LS, con `VCC = 5 V`, 25 °C):

| Dato | **SN74LS74A** | **SN74LS112A** |
|---|---|---|
| **Tipo** | Flip-flop **D** | Flip-flop **JK** |
| **Flanco activo** | **Subida** (↑) | **Bajada** (↓) |
| **Flip-flops por chip** | 2 independientes | 2 independientes |
| **`PRE'` y `CLR'`** | Sí, activas en bajo | Sí, activas en bajo |
| **Pines** | 14 | 16 |
| **VCC / GND** | pin 14 / pin 7 | pin 16 / pin 8 |
| **Propagación típica** (`t_PLH / t_PHL`) | 13 ns / 25 ns | 15 ns / 15 ns |
| **Setup (`t_su`)** | 20 ns | 20 ns |
| **Hold (`t_h`)** | 5 ns | 0 ns |
| **Frecuencia máxima** | 25 MHz mín. · 33 MHz típ. | 30 MHz mín. · 45 MHz típ. |

### Diagramas de pines (vista superior)

```text
          SN74LS74A (14 pines)
                 +-------+
       1CLR  [ 1 |  \_/  | 14 ]  VCC
       1D    [ 2 |       | 13 ]  2CLR
       1CLK  [ 3 |       | 12 ]  2D
       1PRE  [ 4 |       | 11 ]  2CLK
       1Q    [ 5 |       | 10 ]  2PRE
       1Q'   [ 6 |       |  9 ]  2Q
       GND   [ 7 |       |  8 ]  2Q'
                 +-------+
```

```text
          SN74LS112A (16 pines)
                 +-------+
       1CLK  [ 1 |  \_/  | 16 ]  VCC
       1K    [ 2 |       | 15 ]  1CLR
       1J    [ 3 |       | 14 ]  2CLR
       1PRE  [ 4 |       | 13 ]  2CLK
       1Q    [ 5 |       | 12 ]  2K
       1Q'   [ 6 |       | 11 ]  2J
       2Q'   [ 7 |       | 10 ]  2PRE
       GND   [ 8 |       |  9 ]  2Q
                 +-------+
```

> ⚠️ **No son intercambiables:** cambian el tipo de flip-flop, el flanco, los pines de alimentación, los tiempos y el pin 1 (`1CLR` en uno y `1CLK` en el otro). Conectar uno en lugar del otro podría dañarlo.

---

## 6. Conversión entre tipos de flip-flop

**Método** (igual en los cuatro casos):

1. Escribir la tabla característica del flip-flop que se **quiere** obtener.
2. Para cada fila, mirar la transición `Q(t) → Q(t+1)`.
3. Con la tabla de excitación del flip-flop que se **tiene**, anotar las entradas que producen esa transición.
4. Simplificar con un mapa de Karnaugh o por inspección.

| Se dispone de | Se quiere | Expresión | Idea |
|:-:|:-:|---|---|
| **JK** | **T** | `J = K = T` | Se unen J y K: `T=0` mantiene y `T=1` conmuta |
| **JK** | **D** | `J = D`, `K = D'` | `D=1` hace set y `D=0` hace reset |
| **D** | **T** | `D = T ⊕ Q` | Una XOR entre `T` y `Q`: si `T=0`, `D=Q`; si `T=1`, `D=Q'` |
| **D** | **JK** | `D = J·Q' + K'·Q` | `D` vale la ecuación característica del JK |

```mermaid
flowchart LR
    JK1["JK"] -- "J = K = T" --> T1["T"]
    JK2["JK"] -- "J = D, K = D'" --> D1["D"]
    D2["D"] -- "D = T ⊕ Q" --> T2["T"]
    D3["D"] -- "D = J·Q' + K'·Q" --> JK3["JK"]
```

Las cuatro conversiones se comprobaron **fila por fila en papel** contra las tablas características, y todas coincidieron.

---

## 7. Cuidado con las afirmaciones que suenan bien

En la práctica se auditaron seis afirmaciones generadas por una IA. Tres eran **falsas** y mezclaban conceptos parecidos:

| Afirmación falsa | Qué confunde | Versión correcta |
|---|---|---|
| «Un flip-flop D de flanco de subida copia `D` mientras `CLK = 1`» | **Latch con flip-flop** | Copia `D` solo **en el instante** del flanco y lo mantiene hasta el siguiente |
| «`PRE'` y `CLR'` del 74LS74 solo actúan con el flanco del reloj» | **Entradas síncronas con asíncronas** | Son **asíncronas** y activas en bajo: actúan en cuanto reciben un 0 |
| «En el flip-flop T, para pasar de `Q=1` a `Q=0` se necesita `T=0`» | **Tabla característica con tabla de excitación** | Pasar de 1 a 0 es un cambio de estado: se necesita `T = 1` |

Las verdaderas fueron: el JK conmuta con `J = K = 1`; un T con `T = 1` entrega en `Q` la mitad de la frecuencia del reloj; y un círculo junto al triángulo indica disparo por flanco de **bajada** (solo vale en un flip-flop; en un latch, el círculo indica habilitación activa en bajo).

> ✅ Regla práctica: cada dato se contrasta con la **hoja de datos** del fabricante o con el texto base antes de aceptarlo.

---

## 8. ¿Para qué sirven? (adelanto de lo que viene)

- **Registros:** grupos de flip-flops D que comparten el reloj; cada uno guarda un bit. Los registros de desplazamiento mueven los bits una posición por flanco.
- **Contadores y divisores de frecuencia:** con flip-flops T (o JK con `J = K = 1`) en cascada, cada etapa **divide la frecuencia entre 2**. Un T con `T = 1` entrega `f_Q = f_CLK / 2`.

---

## Resumen express

- **Latch:** sensible al **nivel**, transparente. **Flip-flop:** sensible al **flanco**, cambia una vez por ciclo.
- Triángulo = disparo por flanco; círculo junto al triángulo = flanco de **bajada**.
- Ecuaciones: `D: Q⁺ = D` · `JK: Q⁺ = J·Q' + K'·Q` · `T: Q⁺ = T ⊕ Q`.
- El **JK** no tiene combinación prohibida y tiene 4 `X` en la tabla de excitación.
- Tabla de excitación = «¿qué entradas necesito para esta transición?»; es la herramienta del diseño secuencial.
- `PRE'` y `CLR'`: asíncronas, activas en bajo; **nunca las dos a la vez**.
- **74LS74A** (D, ↑, 14 pines) y **74LS112A** (JK, ↓, 16 pines): no son intercambiables.
- Cualquier tipo se puede obtener de otro con el método de la tabla de excitación.

---

## Bibliografía

- Floyd, T. L. (2006). *Fundamentos de sistemas digitales* (9.ª ed.). Pearson Educación.
- Mano, M. M., y Ciletti, M. D. (2018). *Digital design: With an introduction to the Verilog HDL, VHDL, and SystemVerilog* (6.ª ed.). Pearson.
- Texas Instruments. (1988a). *SN74LS74A: Dual D-type positive-edge-triggered flip-flops with preset and clear (SDLS119)* [Hoja de datos]. https://www.ti.com/lit/ds/symlink/sn74ls74a.pdf
- Texas Instruments. (1988b). *SN74LS112A: Dual J-K negative-edge-triggered flip-flops with preset and clear (SDLS011)* [Hoja de datos]. https://www.ti.com/lit/ds/symlink/sn74ls112a.pdf
