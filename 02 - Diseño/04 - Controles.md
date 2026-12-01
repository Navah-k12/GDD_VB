# Controles

## Descripción de la sección

Define la relación entre las acciones del jugador y las entradas físicas del dispositivo.

Todo pasa por el Nuevo Input System, con touch y teclado/mando bajo la misma capa y emitiendo los mismos `PlayerCommand`. La disposición táctil es la principal (horizontal, joystick a la izquierda y botones a la derecha); teclado/mando es para PC (después).

## Mapa de controles

Modo **Rally** (mientras se juega el punto). Hay **un botón por acción**: Recibir, Volear, Rematar, Saltar y Zambullida.

| Acción | Teclado | Mouse | Control | Táctil |
|---|---|---|---|---|
| Mover | WASD / flechas | — | Stick izquierdo | Joystick virtual izquierdo (flotante) |
| **Recibir** (antebrazos) | J | — | Botón sur (A / X) | Botón grande "Recibir" (derecha, abajo) |
| **Volear** (colocar, dedos) | K | — | Botón oeste (X / ☐) | Botón "Volear" (derecha, a la izquierda de Recibir) |
| **Rematar** | L | — | Botón norte (Y / △) | Botón "Rematar" (derecha, arriba de Recibir) |
| **Saltar** (bloqueo y salto sin golpe) | Espacio | — | Botón este (B / ◯) | Botón "Saltar" (derecha, a la derecha de Recibir, junto al borde de la pantalla) |
| **Zambullida** | Shift | — | Gatillo derecho | Botón "Zambullida" más pequeño (derecha, abajo-izquierda, junto a Recibir) |
| Emote (solo fuera del rally) | 1–4 | — | D-pad | Botón pequeño de emotes (arriba a la derecha) |
| Menú / Pausa | Esc | — | Start | Botón de pausa (esquina superior) |

**Barra de fuerza del remate:** al pulsar **Rematar** se muestra una barra sobre el personaje que sube y baja; el porcentaje en el instante del golpe define la fuerza (ver [[02 - Mecánicas]]). Cómo se detiene la barra: PENDIENTE.

**Disposición táctil del rally:** los cuatro botones principales forman un rombo bajo el pulgar derecho: **Rematar** (arriba), **Recibir** (abajo, el más grande), **Volear** (izquierda) y **Saltar** (derecha). **Zambullida** queda aparte, más pequeño, abajo a la izquierda del rombo, junto a Recibir, porque es otra acción defensiva y se pulsa cuando el balón está lejos. Razones: Recibir es el botón más usado y va donde el pulgar descansa; Rematar y Volear están a un movimiento corto de pulgar del mismo punto; Saltar está en el extremo derecho porque se usa menos veces seguidas con los otros botones y se evita que se pulse por error al golpear. La posición exacta se valida con pruebas en móvil (ver Principios de control).

