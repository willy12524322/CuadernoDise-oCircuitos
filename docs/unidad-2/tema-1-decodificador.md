# Tema 1 · Decodificador

[⬅️ Unidad 2](../unidad-2.md) · [Tema 2 · Codificador ➡️](tema-2-codificador.md)

---

## 🎯 Idea central

Un **decodificador** recibe un **número** en binario y enciende **una sola línea**, la que corresponde a ese número.

Es como el ascensor: marcas el piso 2 y se ilumina **solo** el botón 2.

## 1. Decodificador 2 a 4

| B | A | Número | Y0 | Y1 | Y2 | Y3 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | **1** | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | **1** | 0 | 0 |
| 1 | 0 | 2 | 0 | 0 | **1** | 0 |
| 1 | 1 | 3 | 0 | 0 | 0 | **1** |

- Entra el 2 (`10`) → se enciende solo **Y2**.
- **n entradas → 2ⁿ salidas.** Siempre hay **una sola** salida activa.

![Decodificador 2 a 4](../../assets/unidad-2/02-decodificador.png)

## 2. Cada salida es un minitérmino

| Salida | Vale 1 solo cuando… | Expresión | Minitérmino |
|:-:|:-:|:-:|:-:|
| Y0 | B = 0 y A = 0 | `B'·A'` | m0 |
| Y1 | B = 0 y A = 1 | `B'·A` | m1 |
| Y2 | B = 1 y A = 0 | `B·A'` | m2 |
| Y3 | B = 1 y A = 1 | `B·A` | m3 |

Recuerda de las formas canónicas que **toda función es una OR de minitérminos**. El decodificador ya los entrega hechos; solo falta unir con una OR los que necesito.

> ### Decodificador + OR = cualquier función lógica

## 3. El integrado 74LS138 (decodificador 3 a 8)

Tiene 3 entradas de datos (A, B, C), 8 salidas (Y0' a Y7') y 3 entradas de habilitación (G1, G2A', G2B').

- **Salidas ACTIVAS EN BAJO:** la elegida vale **0** y las demás valen **1**.
- El apóstrofo (`Y2'`) indica **activo en bajo**.

Ejemplo con entrada `CBA = 010` (el 2):

| Y0' | Y1' | **Y2'** | Y3' | Y4' | Y5' | Y6' | Y7' |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 1 | **0** | 1 | 1 | 1 | 1 | 1 |

![Integrado 74LS138](../../assets/unidad-2/03-74ls138.png)

## 4. Las habilitaciones: el interruptor general

El 74LS138 trabaja **solo si** `G1 = 1` y `G2A' = 0` y `G2B' = 0`.

| G1 | G2A' | G2B' | Estado | Salidas |
|:-:|:-:|:-:|---|---|
| 1 | 0 | 0 | **Habilitado** | Decodifica: una en 0 |
| 0 | x | x | Deshabilitado | Todas en 1 |
| x | 1 | x | Deshabilitado | Todas en 1 |
| x | x | 1 | Deshabilitado | Todas en 1 |

*x = no importa.*

Internamente la habilitación es una **AND de 3 entradas** que enciende o apaga todo el chip: `E = G1 · G2A · G2B` (con G2A y G2B ya complementadas).

> ⚠️ **Entradas flotantes:** en TTL una entrada sin conectar se lee como **1**. Si dejas `G2A'` flotante, el chip queda **deshabilitado** y parecerá que no funciona.

![Habilitaciones del 74LS138](../../assets/unidad-2/04-habilitaciones.png)

---

## 📝 Resumen

- Decodificador = **número → una línea**.
- Cada salida es un **minitérmino**.
- 74LS138: 3 a 8, **activo en bajo**, con habilitaciones `G1`, `G2A'`, `G2B'`.
- Entrada flotante en TTL = 1.

[⬅️ Unidad 2](../unidad-2.md) · [Tema 2 · Codificador ➡️](tema-2-codificador.md)
