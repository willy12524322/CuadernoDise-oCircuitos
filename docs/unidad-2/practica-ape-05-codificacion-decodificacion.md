# Práctica APE 05 · Codificación, decodificación y encaminamiento de datos

[⬅️ Unidad 2](../unidad-2.md)

> **Diseño de Circuitos** · Ing. Luis Darío Sinche Cueva, Mg. · 2.º ciclo, paralelo A · Equipo 3
> Vista general de lo que se hizo en el laboratorio. La teoría de cada bloque está en los [temas de la unidad](../unidad-2.md).

---

## 🎯 ¿Qué se hizo?

Dos cosas:

1. **Montaje físico en protoboard:** una tecla se codifica con el **74LS148** y el número aparece en un **display de 7 segmentos** gracias al **74LS47**.
2. **Simulación en Multisim:** el **74LS138** como demultiplexor y el **74LS153** como multiplexor.

## 🧩 Integrados usados

| Integrado | Para qué |
|:-:|---|
| **74LS148** | Codificador de prioridad (la tecla → un código) |
| **74LS04** | Inversores |
| **74LS47** | Decodificador BCD a 7 segmentos |
| **74LS138** | Demultiplexor (simulación) |
| **74LS153** | Multiplexor (simulación) |

La protoboard se alimentó con los pines **5V y GND de la placa Arduino UNO**, usada solo como fuente.

---

## 🔧 Parte 1 · Montaje en protoboard

El circuito completo, de izquierda a derecha: cuatro pulsadores, 74LS148, 74LS04, 74LS47, el LED «tecla» y el display.

![Montaje completo en la protoboard](../../assets/unidad-2/ape05-04-montaje-protoboard.png)

```mermaid
flowchart LR
    T["4 teclas"] --> E["74LS148"] --> I["74LS04"] --> D["74LS47"] --> S["Display"]
    E -- "GS'" --> L["LED «tecla»"]
```

Se montó **por etapas**, comprobando cada una antes de pasar a la siguiente: alimentación → display con el 74LS47 → codificador → circuito completo.

### Funcionamiento

![Pruebas por tecla](../../assets/unidad-2/ape05-05-pruebas-por-tecla.jpg)

| Tecla | Display | LED «tecla» |
|:-:|:-:|:-:|
| Ninguna | 0 | Apagado |
| T0 | 0 | Encendido |
| T1 | 1 | Encendido |
| T2 | 2 | Encendido |
| T3 | 3 | Encendido |
| T1 y T3 juntas | 3 | Encendido |
| T0 y T2 juntas | 2 | Encendido |

Lo que se observó:

- Cada tecla mostró **su número** en el display.
- Con dos teclas a la vez, **gana la de mayor número**.
- Sin tecla y con T0 el display marca lo mismo (0); el **LED «tecla»** es lo que permite distinguirlos.

---

## 💻 Parte 2 · Simulación en Multisim

Los circuitos se simularon antes de montarlos. En la simulación se usaron **ocho teclas** (0 a 7) en lugar de cuatro.

![Circuito completo simulado en Multisim](../../assets/unidad-2/ape05-01-circuito-completo-multisim.png)

### 74LS138 como demultiplexor

Un reloj de **1 Hz** entra por una habilitación del 74LS138 y el código de la tecla elige la salida. Resultado: **solo parpadea el LED de la tecla presionada**, y ninguno si no hay tecla.

![74LS138 como demultiplexor](../../assets/unidad-2/ape05-02-demux-74ls138-multisim.png)

### 74LS153 como multiplexor

Se usaron las dos mitades del integrado:

- **Mitad 1:** implementa la función `F(A,B,C) = Σm(1, 2, 6, 7)` con `A` y `B` como selección, y entradas de datos `C`, `C'`, `0` y `1`. La salida coincidió con la tabla de verdad en las 8 combinaciones.
- **Mitad 2:** selector de cuatro fuentes (0, 1, reloj de 1 Hz y reloj de 4 Hz).

![74LS153 como multiplexor](../../assets/unidad-2/ape05-03-mux-74ls153-multisim.png)

> ⚠️ **Detalle que costó una corrección:** en el 74LS153 el fabricante llama «B» al pin 2, que es la selección de **mayor peso**. Al principio las teclas `A` y `B` estaban intercambiadas y la función salía distinta; se corrigió intercambiándolas.

---

## ✅ En resumen

- El circuito físico funcionó en cada etapa, sin fallas.
- En simulación, el 74LS138 y el 74LS153 se comportaron como demultiplexor y multiplexor, y el MUX implementó la función pedida.

[⬅️ Unidad 2](../unidad-2.md)
