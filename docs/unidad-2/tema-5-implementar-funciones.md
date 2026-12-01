# Tema 5 · Una función, cuatro formas

[⬅️ Tema 4 · Display de 7 segmentos](tema-4-display-7-segmentos.md) · [Unidad 2](../unidad-2.md)

---

## 🎯 Idea central

Una misma función se puede construir de **cuatro maneras** distintas. Con bloques funcionales ya no se piensa *«cómo simplifico»* sino *«cómo conecto la tabla»*.

## La función de ejemplo

```text
F(A,B,C) = Σm(1, 2, 6, 7)
```

*«F vale 1 en las filas 1, 2, 6 y 7».*

| Fila | A | B | C | F |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | **1** |
| 2 | 0 | 1 | 0 | **1** |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 0 |
| 5 | 1 | 0 | 1 | 0 |
| 6 | 1 | 1 | 0 | **1** |
| 7 | 1 | 1 | 1 | **1** |

---

## Forma 1 · Compuertas (lo que ya sabemos)

| A \ BC | 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| **0** | 0 | **1** | 0 | **1** |
| **1** | 0 | 0 | **1** | **1** |

- Filas 6 y 7 → `AB`.
- Filas 2 y 6 → `BC'`.
- Fila 1 sola → `A'B'C`.

### `F = AB + BC' + A'B'C`

Hay que **simplificar primero**, y luego armar ANDs + OR + inversores: **varios integrados y mucho cableado**.

---

## Forma 2 · MUX 8:1 como lector de tablas

`A, B, C` van a las **selecciones** y eligen la **fila**. En cada entrada se pone el valor de `F` de esa fila: es **copiar la columna F** de la tabla.

| Fila (ABC) | F | Entrada del MUX |
|:-:|:-:|:-:|
| 0 | 0 | I0 = 0 (GND) |
| 1 | 1 | I1 = 1 (5 V) |
| 2 | 1 | I2 = 1 (5 V) |
| 3 | 0 | I3 = 0 (GND) |
| 4 | 0 | I4 = 0 (GND) |
| 5 | 0 | I5 = 0 (GND) |
| 6 | 1 | I6 = 1 (5 V) |
| 7 | 1 | I7 = 1 (5 V) |

**Comprobación:** `ABC = 110` → fila 6 → pasa `I6 = 1` → `F = 1` ✓. **No hay que simplificar nada.**

![MUX 8:1 como lector de tablas](../../assets/unidad-2/13-mux-8a1-lector-de-tablas.png)

---

## Forma 3 · MUX 4:1 con variable residual

**Problema:** hay 3 variables pero solo 2 selecciones. **Solución:** `A, B` seleccionan una **pareja de filas** y `C` entra por los datos.

| AB | Filas | F con C=0 | F con C=1 | F se comporta… | Entrada |
|:-:|:-:|:-:|:-:|---|:-:|
| 00 | 0 y 1 | 0 | 1 | igual a C | **I0 = C** |
| 01 | 2 y 3 | 1 | 0 | al revés de C | **I1 = C'** |
| 10 | 4 y 5 | 0 | 0 | siempre 0 | **I2 = 0** |
| 11 | 6 y 7 | 1 | 1 | siempre 1 | **I3 = 1** |

**Comprobación:** `ABC = 011` → `AB = 01` elige `I1 = C'` → `C = 1` → `F = 0` ✓.

Cada entrada solo puede ser **0, 1, C o C'**, así que basta **un inversor**. Esto es lo que se monta en la práctica.

![MUX 4:1 con variable residual](../../assets/unidad-2/14-mux-4a1-variable-residual.png)

---

## Forma 4 · 74LS138 + una NAND

El 138 entrega los 8 minitérminos; necesito `m1, m2, m6, m7`. Tomo las salidas `Y1', Y2', Y6', Y7'`, que son **activas en bajo** (la activa vale 0).

`F = 1` si **alguna** de las cuatro vale 0 → eso es una **NAND**:

### `F = NAND(Y1', Y2', Y6', Y7')`

| ABC | Salida en 0 | NAND | F |
|:-:|:-:|:-:|:-:|
| 011 (fila 3) | Y3' (no entra) | 1,1,1,1 → 0 | 0 ✓ |
| 110 (fila 6) | Y6' | …,0,… → 1 | 1 ✓ |

Esa NAND necesita **4 entradas** (por ejemplo un 7420, dato mío; verifica en la hoja de datos).

![74LS138 + NAND](../../assets/unidad-2/15-74ls138-mas-nand.png)

---

## ⚖️ ¿Cuál conviene?

| Forma | ¿Simplificar? | Integrados | Si la función cambia… |
|---|:-:|:-:|---|
| **1 · Compuertas** | Sí | 3 o más | Rediseñar todo |
| **2 · MUX 8:1** | No | 1 | Cambiar cables de datos |
| **3 · MUX 4:1** | No | 1 + inversor | Cambiar cables de datos |
| **4 · 138 + NAND** | No | 2 | Cambiar qué salidas entran a la NAND |

> Los bloques funcionales cambian **«pensar el circuito»** por **«conectar la tabla»**.

![¿Cuál conviene?](../../assets/unidad-2/16-comparativa.png)

---

## 📝 Resumen

- Una misma función se resuelve con compuertas, MUX 8:1, MUX 4:1 o 74LS138 + NAND.
- Con los bloques **no se simplifica**: se copia la tabla.
- Si la función cambia, con bloques basta **recablear datos**; con compuertas hay que **rediseñar**.

[⬅️ Tema 4 · Display de 7 segmentos](tema-4-display-7-segmentos.md) · [Unidad 2](../unidad-2.md)
