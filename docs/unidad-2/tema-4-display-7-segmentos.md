# Tema 4 · Decodificador BCD a 7 segmentos

[⬅️ Tema 3 · MUX y DEMUX](tema-3-mux-demux.md) · [Unidad 2](../unidad-2.md) · [Tema 5 · Implementar funciones ➡️](tema-5-implementar-funciones.md)

---

## 🎯 Idea central

Entra un número en **BCD** (4 bits) y se encienden los **segmentos** que dibujan ese dígito. Es un decodificador especial: en vez de una línea por número, cada salida controla un segmento (`a` a `g`).

```text
      a
     ───
  f │   │ b
     ─g─
  e │   │ c
     ───
      d
```

**Circuitos integrados:** 74LS47 · 74LS48 · CD4511.

## 1. Tabla de verdad (1 = segmento encendido)

| N | DCBA | a | b | c | d | e | f | g |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0000 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0001 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0010 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0011 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0100 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0101 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |

![BCD a 7 segmentos](../../assets/unidad-2/11-bcd-a-7-segmentos.png)

<details>
<summary>Complemento mío: dígitos 6 al 9</summary>

Las diapositivas muestran la tabla hasta el 5. Siguiendo el mismo criterio (1 = segmento encendido), los restantes quedan así. Algunos decodificadores dibujan el 6 y el 9 con o sin «cola», así que verifica contra la hoja de datos de tu chip.

| N | DCBA | a | b | c | d | e | f | g |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 6 | 0110 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0111 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1000 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1001 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

</details>

## 2. Ánodo común vs cátodo común

| | **Ánodo común** | **Cátodo común** |
|---|---|---|
| El común va a… | **+5 V** | **GND** |
| El segmento enciende con… | **0** | **1** |
| Decodificador | **74LS47** | **74LS48 / CD4511** |

Elegir mal la pareja display-decodificador es un error clásico: todo se ve **invertido**.

![Ánodo común vs cátodo común](../../assets/unidad-2/12-anodo-catodo-comun.png)

## 3. Resistencia limitadora

```text
R = (5 V − 2 V) / 10 mA ≈ 300 Ω  →  se usa 330 Ω
```

> ⚠️ **Una resistencia por segmento (7 en total), nunca una sola en el común.** Con una sola, el brillo de cada segmento cambia según cuántos estén encendidos.

---

## 📝 Resumen

- BCD (4 bits) → 7 salidas, una por segmento.
- **74LS47** para ánodo común (enciende con 0) · **74LS48 / CD4511** para cátodo común (enciende con 1).
- Resistencia de **330 Ω** en cada segmento.

[⬅️ Tema 3 · MUX y DEMUX](tema-3-mux-demux.md) · [Unidad 2](../unidad-2.md) · [Tema 5 · Implementar funciones ➡️](tema-5-implementar-funciones.md)
