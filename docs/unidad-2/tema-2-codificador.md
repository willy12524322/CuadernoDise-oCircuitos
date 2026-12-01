# Tema 2 · Codificador

[⬅️ Tema 1 · Decodificador](tema-1-decodificador.md) · [Unidad 2](../unidad-2.md) · [Tema 3 · MUX y DEMUX ➡️](tema-3-mux-demux.md)

---

## 🎯 Idea central

El **codificador** es lo inverso del decodificador: recibe **una línea activa** y entrega su **número** en binario. Es el teclado: presionas la tecla 2 y sale `10`.

## 1. Codificador simple de 4 líneas

| Línea activa | B | A |
|:-:|:-:|:-:|
| I0 | 0 | 0 |
| I1 | 0 | 1 |
| I2 | 1 | 0 |
| I3 | 1 | 1 |

### ¿Y si presiono dos teclas a la vez?

El codificador simple **da un código sin sentido**: no sabe cuál elegir. Hay que decidir una regla, y esa regla se llama **prioridad**.

![Codificador](../../assets/unidad-2/05-codificador.png)

## 2. Codificador con prioridad · 74LS148

Codificador de **8 a 3** con estas reglas:

| Regla | Detalle |
|---|---|
| **Prioridad** | Si hay dos teclas, gana la de número **mayor** |
| **Entradas activas en bajo** | La tecla presionada pone su entrada (`I0'` a `I7'`) en **0** |
| **Salida invertida** | El número sale invertido: tecla 6 (`110`) → sale `001` |
| **GS'** | `GS' = 0` significa «hay una tecla presionada» |

Las salidas son `A2'`, `A1'` y `A0'` (también activas en bajo).

![Codificador de prioridad 74LS148](../../assets/unidad-2/06-codificador-prioridad-74ls148.png)

### ✍️ En parejas: presiono 3 y 6 a la vez

¿Qué sale en `A2'A1'A0'`?

1. Gana la de número **mayor**: la **6**.
2. 6 en binario es `110`.
3. La salida sale **invertida**: `001`.

**Respuesta: `A2'A1'A0' = 001`** (y `GS' = 0`).

> Respuesta propuesta por mí, aplicando las reglas de la diapositiva. Verifícala en el simulador.

---

## 📝 Resumen

- Codificador = **línea → número**.
- El simple falla con dos entradas activas; el de **prioridad** resuelve el empate.
- 74LS148: gana el mayor, todo activo en bajo, la salida sale invertida, `GS'` avisa que hay una tecla.

[⬅️ Tema 1 · Decodificador](tema-1-decodificador.md) · [Unidad 2](../unidad-2.md) · [Tema 3 · MUX y DEMUX ➡️](tema-3-mux-demux.md)
