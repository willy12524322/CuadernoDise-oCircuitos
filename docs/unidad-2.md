# Unidad 2 · Bloques funcionales: selección y codificación de datos

> **Diseño de Circuitos** · Ing. Luis Darío Sinche Cueva, Mg.
> Universidad Nacional de Loja · Computación · 2.º ciclo, paralelo A

[⬅️ Volver al índice](../README.md)

---

## 🧭 De qué trata esta unidad

En la unidad anterior diseñábamos cada circuito **compuerta por compuerta**: tabla de verdad, simplificación, cableado. Aquí damos un paso más: usamos **bloques funcionales** ya hechos (decodificadores, codificadores, multiplexores…) y cambiamos *«pensar el circuito»* por *«conectar la tabla»*.

La pregunta que guía la unidad es práctica: **¿cuándo conviene un bloque y cuándo conviene seguir con compuertas?**

> Resultado de aprendizaje **R1**: diseñar circuitos combinacionales con bloques funcionales (decodificador, codificador, MUX, DEMUX y BCD a 7 segmentos) y decidir cuándo convienen frente a las compuertas.

---

## 🌍 Cuatro situaciones cotidianas

Cada una es uno de los bloques de la unidad:

| Situación | La pregunta | Bloque |
|---|---|---|
| ⌨️ **Teclado** | Presiono la tecla 5. ¿Cómo sabe el sistema que fue la 5? | Codificador |
| 🛗 **Ascensor** | Llega el número 3. ¿Cómo se enciende solo el botón 3? | Decodificador |
| 📺 **Televisor** | Hay 4 canales. ¿Cómo llega solo uno a la pantalla? | Multiplexor (MUX) |
| ✉️ **Correo** | Una carta, varios buzones. ¿Cómo llega a uno solo? | Demultiplexor (DEMUX) |

## 🔀 Cuatro bloques, dos parejas

```mermaid
flowchart LR
    subgraph P1["Convertir representaciones"]
        DEC["Decodificador<br/>número → línea"]
        COD["Codificador<br/>línea → número"]
    end
    subgraph P2["Encaminar datos"]
        MUX["MUX<br/>varias → una"]
        DEM["DEMUX<br/>una → varias"]
    end
    DEC <-->|"hacen lo contrario"| COD
    MUX <-->|"hacen lo contrario"| DEM
```

![Cuatro bloques, dos parejas](../assets/unidad-2/01-cuatro-bloques.png)

**En cada pareja, un bloque hace lo contrario del otro.**

---

## 📚 Temas de la unidad

| # | Tema | Qué vas a encontrar | Archivo |
|:-:|---|---|:-:|
| 1 | **Decodificador** | Número → una línea · cada salida es un minitérmino · el 74LS138 y sus habilitaciones | [📄 Abrir](unidad-2/tema-1-decodificador.md) |
| 2 | **Codificador** | Línea → número · el problema de dos teclas a la vez · codificador con prioridad 74LS148 | [📄 Abrir](unidad-2/tema-2-codificador.md) |
| 3 | **Multiplexor y demultiplexor** | MUX 4:1 · DEMUX 1:4 · por qué un decodificador con habilitación es un DEMUX | [📄 Abrir](unidad-2/tema-3-mux-demux.md) |
| 4 | **Display de 7 segmentos** | BCD a 7 segmentos · ánodo común vs cátodo común · cálculo de resistencias | [📄 Abrir](unidad-2/tema-4-display-7-segmentos.md) |
| 5 | **Una función, cuatro formas** | Compuertas, MUX 8:1, MUX 4:1 y 74LS138 + NAND · cuál conviene | [📄 Abrir](unidad-2/tema-5-implementar-funciones.md) |

---

## 🧰 Circuitos integrados de la unidad

| Integrado | Qué es |
|:-:|---|
| **74LS138** | Decodificador 3 a 8, salidas activas en bajo, 3 habilitaciones |
| **74LS148** | Codificador de prioridad 8 a 3, entradas y salidas activas en bajo |
| **74LS153** | Dos MUX 4:1 |
| **74LS151** | MUX 8:1 |
| **74LS47** | BCD a 7 segmentos para display de **ánodo común** |
| **74LS48 · CD4511** | BCD a 7 segmentos para display de **cátodo común** |

---

## 📝 Resumen de la unidad

| Bloque | Idea clave |
|---|---|
| **Decodificador** | n entradas → 2ⁿ salidas; siempre **una** activa; cada salida es un minitérmino |
| **Codificador** | Lo inverso; si hay dos entradas activas necesita **prioridad** |
| **MUX** | Las selecciones eligen cuál entrada pasa a la salida |
| **DEMUX** | Las selecciones eligen a cuál salida llega el dato |
| **Decodificador + habilitación** | Es un DEMUX: la habilitación hace de dato |
| **7 segmentos** | Número en BCD → segmentos que dibujan el dígito |
| **Implementar funciones** | Con bloques se *copia la tabla* en vez de simplificar |

## 🧪 Práctica de la unidad

| Práctica | Qué se hizo | Archivo |
|---|---|:-:|
| **APE 05** · Codificación, decodificación y encaminamiento de datos | Tecla → 74LS148 → 74LS47 → display en protoboard, y 74LS138 (DEMUX) y 74LS153 (MUX) en simulación | [📄 Abrir](unidad-2/practica-ape-05-codificacion-decodificacion.md) |

---

[⬅️ Volver al índice](../README.md)
