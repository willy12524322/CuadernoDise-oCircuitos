# Tema 3 · Multiplexor (MUX) y demultiplexor (DEMUX)

[⬅️ Tema 2 · Codificador](tema-2-codificador.md) · [Unidad 2](../unidad-2.md) · [Tema 4 · Display de 7 segmentos ➡️](tema-4-display-7-segmentos.md)

---

## 🎯 Idea central

Son la pareja que **encamina datos**:

| Bloque | Qué hace | Ejemplo cotidiano |
|---|---|---|
| **MUX** | Varias entradas → **una** salida | Selector de canales del televisor |
| **DEMUX** | Una entrada → **varias** salidas | El cartero con una carta: la dirección elige el buzón |

## 1. Multiplexor 4:1

Las **selecciones** `S1S0` dicen cuál entrada pasa a la salida `Y`.

| S1 | S0 | Sale por Y |
|:-:|:-:|:-:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

**Ejemplo:** `S1S0 = 10` e `I3I2I1I0 = 0110` → `Y = I2 = 1`.

**Circuitos integrados:** **74LS153** (dos MUX 4:1) y **74LS151** (MUX 8:1).

![Multiplexor 4:1](../../assets/unidad-2/07-mux-4a1.png)

## 2. Demultiplexor 1:4

El dato `D` entra por un solo cable y las selecciones `S1S0` eligen a cuál salida llega.

Con `S1S0 = 10` (salida 2):

| D | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | **1** | 0 |

- Solo **Y2** copia el dato `D`.
- Y0, Y1 e Y3 quedan **fijas en 0**: no reciben el dato.

![Demultiplexor 1:4](../../assets/unidad-2/08-demux-1a4.png)

## 3. Un decodificador con habilitación es un DEMUX

Compara las dos tablas:

| **Decodificador con entrada fija en 2** | | | | | **DEMUX con selección en 2** | | | | |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **E** | Y0 | Y1 | Y2 | Y3 | **D** | Y0 | Y1 | Y2 | Y3 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | **1** | 0 | 1 | 0 | 0 | **1** | 0 |

**¡Son la misma tabla!** La habilitación `E` hace el papel del dato `D`.

| Decodificador | DEMUX |
|---|---|
| Habilitación `E` | Dato `D` |
| Entradas A, B, C | Selecciones |

```mermaid
flowchart LR
    D(("Dato")) --> E["Habilitación G1"]
    S(("Selección<br/>A, B, C")) --> DEC["74LS138"]
    E --> DEC
    DEC --> Y["Solo la salida<br/>elegida copia el dato"]
```

![Decodificador con habilitación = DEMUX](../../assets/unidad-2/09-decodificador-es-demux.png)

## 4. El 74LS138 como DEMUX en la práctica

La señal de datos entra por `G1` y las selecciones eligen la salida. Con la salida 2 seleccionada:

| Señal en G1 | Estado del chip | Y2' (seleccionada) | Demás salidas |
|:-:|---|:-:|:-:|
| 1 | Habilitado | **0** | 1 |
| 0 | Deshabilitado | **1** | 1 |

- `Y2'` cambia al ritmo de `G1`; las demás nunca cambian.
- **LED:** ánodo a 5 V con 330 Ω, cátodo a la salida.
- El LED enciende cuando la salida vale **0**.
- Si en `G1` entra una señal de **1 Hz**, solo el LED seleccionado **parpadea**.

![74LS138 como DEMUX](../../assets/unidad-2/10-74ls138-como-demux.png)

---

## 📝 Resumen

- **MUX:** las selecciones eligen **qué entrada** pasa. **DEMUX:** las selecciones eligen **a qué salida** va el dato.
- 74LS153 = dos MUX 4:1 · 74LS151 = MUX 8:1.
- **Decodificador con habilitación = DEMUX**: dato → habilitación, selección → entradas A, B, C.

[⬅️ Tema 2 · Codificador](tema-2-codificador.md) · [Unidad 2](../unidad-2.md) · [Tema 4 · Display de 7 segmentos ➡️](tema-4-display-7-segmentos.md)
