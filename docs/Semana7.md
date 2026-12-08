[Regresar al índice](../README.md)

# Latches y señal de reloj

**Diseño de Circuitos · Unidad 2 · Semana 7**

---

## 1. Punto de partida: ¿qué le falta al circuito combinacional?

En un circuito **combinacional** la salida depende únicamente de la entrada presente:

`Y = f(X)`

No tiene forma de "recordar" lo que pasó antes.

**Ejemplo de clase: el pulsador que alterna**
Queremos que un solo pulsador **encienda** un LED la primera vez que se presiona y lo **apague** la siguiente. Con lógica combinacional es imposible: la entrada (pulsador presionado) es idéntica en ambos casos, pero la salida debe ser distinta. La diferencia la marca *lo que ocurrió antes*.

> **Conclusión:** falta un elemento que guarde el estado anterior. Ese elemento es la **memoria**, y se logra con **realimentación**.

| Circuito | Depende de | Ecuación |
|----------|-----------|----------|
| Combinacional | Solo de la entrada actual | `Y = f(X)` |
| Secuencial | De la entrada y del estado guardado | `Y = f(X, estado)` |

---

## 2. La realimentación como mecanismo de memoria

Si la salida de una compuerta se devuelve a su propia entrada, el circuito puede mantenerse en un valor aunque la entrada original desaparezca.

- Lazo con número **par** de inversiones → estable → **memoria** (dos estados posibles, 1 bit).
- Lazo con número **impar** de inversiones → nunca se estabiliza → **oscilador**.

Las compuertas NOR y NAND sirven para construir estos lazos porque una de sus entradas se comporta como un "interruptor de control":

| Compuerta | Entrada en reposo | Entrada que fuerza la salida |
|-----------|-------------------|------------------------------|
| NOR | `0` (invierte la otra entrada) | `1` → salida `0` |
| NAND | `1` (invierte la otra entrada) | `0` → salida `1` |

---

## 3. Latch SR con compuertas NOR

Dos NOR realimentadas en cruz. Entradas **activas en alto**; reposo: `S = R = 0`.

| S | R | Q siguiente | Acción |
|---|---|-------------|--------|
| 0 | 0 | Q (sin cambio) | Memoria |
| 1 | 0 | 1 | Set |
| 0 | 1 | 0 | Reset |
| 1 | 1 | 0 y Q' = 0 | **Prohibido** |

---

## 4. Latch S'R' con compuertas NAND

Dos NAND realimentadas en cruz. Entradas **activas en bajo**; reposo: `S' = R' = 1`.

| S' | R' | Q siguiente | Acción |
|----|----|-------------|--------|
| 1 | 1 | Q (sin cambio) | Memoria |
| 0 | 1 | 1 | Set |
| 1 | 0 | 0 | Reset |
| 0 | 0 | 1 y Q' = 1 | **Prohibido** |

**Comparación rápida**

| | NOR | NAND |
|---|-----|------|
| Activa con | nivel alto (1) | nivel bajo (0) |
| Reposo | `S = R = 0` | `S' = R' = 1` |
| Prohibido | `S = R = 1` | `S' = R' = 0` |

---

## 5. El estado prohibido

Cuando se activan S y R a la vez:

1. Las dos salidas quedan en el mismo valor, así que **Q y Q' dejan de ser complementarias**.
2. Si ambas entradas se liberan al mismo tiempo, las dos compuertas compiten (**carrera**) y el estado final es **impredecible**.

**Regla de diseño:** nunca permitir que `S` y `R` se activen simultáneamente.

---

## 6. Latch D: se elimina el estado prohibido

Se añade una etapa de control con dos NAND delante del latch S'R', de modo que S' y R' siempre sean opuestos. Solo hay una entrada de datos (**D**) y una de habilitación (**EN**).

| EN | D | Q siguiente | Acción |
|----|---|-------------|--------|
| 0 | x | Q | Retiene |
| 1 | 0 | 0 | Copia D |
| 1 | 1 | 1 | Copia D |

- `EN = 1` → latch **transparente**: Q sigue a D.
- `EN = 0` → latch **opaco**: guarda el último valor.
- Se arma con 4 NAND, o sea un solo CI **74LS00**.

---

## 7. La señal de reloj

Señal cuadrada periódica que marca el ritmo del sistema.

| Parámetro | Fórmula / descripción |
|-----------|----------------------|
| Período `T` | Duración de un ciclo completo |
| Frecuencia `f` | `f = 1 / T` |
| Ciclo de trabajo `D` | `D = (t_H / T) × 100 %` |
| Flanco de subida | Paso de 0 a 1 |
| Flanco de bajada | Paso de 1 a 0 |

### Diagrama de tiempos (ejemplo)

```
        ┌────┐    ┌────┐    ┌────┐
CLK  ───┘    └────┘    └────┘    └───
        ↑         ↑         ↑
     flanco de subida
        |<---- T ---->|
        |<-t_H->|
```

---

## 8. Tiempos que limitan al latch

| Tiempo | Qué significa |
|--------|---------------|
| `t_pd` (propagación) | Retardo entre que cambia la entrada y responde la salida |
| `t_su` (establecimiento) | D debe estar estable **antes** del cambio de EN |
| `t_h` (mantenimiento) | D debe seguir estable **después** del cambio de EN |

Si se violan `t_su` o `t_h`, la salida puede quedar en **metaestabilidad** (valor indeterminado durante un tiempo).

---

## 9. Reloj práctico con el temporizador 555 (astable)

```
t_H = 0,693 · (R1 + R2) · C
t_L = 0,693 · R2 · C
T   = t_H + t_L
f   = 1,44 / [(R1 + 2·R2) · C]
D   = t_H / T
```

**Ejemplo:** R1 = 10 kΩ, R2 = 68 kΩ, C = 10 µF

- `f ≈ 0,99 Hz`
- `D ≈ 53 %`
- El LED parpadea más o menos una vez por segundo.

---

## 10. Guía: trazar el diagrama de tiempos de un latch SR (NOR)

**Pasos**

1. Parte del estado inicial (por ejemplo `Q = 0`).
2. En cada intervalo, mira el par `(S, R)`.
3. Aplica la tabla: `00` mantiene, `10` pone Q en 1, `01` pone Q en 0.
4. Marca como **prohibido** cualquier intervalo con `S = R = 1`.

**Ejemplo resuelto** (Q inicial = 0)

| Intervalo | S | R | Q | Razón |
|-----------|---|---|---|-------|
| 1 | 0 | 0 | 0 | Memoria |
| 2 | 1 | 0 | 1 | Set |
| 3 | 0 | 0 | 1 | Memoria |
| 4 | 0 | 1 | 0 | Reset |
| 5 | 0 | 0 | 0 | Memoria |

---

## 11. Taller en aula

Construcción de diagramas de tiempo y determinación de estados lógicos.

> Agrega aquí tus ejercicios resueltos, capturas o notas del taller.

---

## Resumen 

- Combinacional **no recuerda**; secuencial **sí**, gracias a la realimentación.
- Latch SR: Set, Reset y memoria. **Evitar el estado prohibido.**
- Latch D: una sola entrada de datos + habilitación, **sin estado prohibido**.
- El reloj se describe con `T`, `f` y ciclo de trabajo.
- Hay que respetar `t_su`, `t_h` y considerar `t_pd`.
- El 555 en astable genera el reloj de la práctica.
