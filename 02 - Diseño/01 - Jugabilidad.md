# Jugabilidad

## Descripción de la sección

La jugabilidad explica **qué hace el jugador, qué recibe a cambio y cómo evoluciona la experiencia**.

## Bucle principal de juego

**Bucle del proyecto (un punto):**

`Silbato → Saque (8 s) → Recibir → Volear → Rematar / Bloquear / Defender → Punto → Silbato`

**Bucle del partido:** se repite el bucle del punto hasta llegar a 15 puntos con 2 de diferencia, sin tope de puntos. Cada 5 puntos totales los equipos cambian de lado.

**Bucle de metajuego:** `Jugar partido → Ganar XP de temporada (y clasificación en Reyes de las Canchas) → Desbloquear cosméticos → Personalizar al personaje → Jugar partido`. Ver [[05 - Progresión]] y [[06 - Economía y Recursos]].

## Acciones principales del jugador

| Acción | Propósito | Resultado |
|---|---|---|
| Moverse (joystick) | Posicionarse bajo el balón y cubrir la cancha | El personaje corre por su mitad de cancha y llega a tiempo al balón |
| Sacar | Iniciar el punto con ventaja si el saque es bueno | El balón entra en la cancha rival; un saque flojo facilita la recepción rival |
| Recibir (botón **Recibir**, antebrazos) | Controlar el primer toque o salvar un balón bajo | Balón dirigido al compañero o a la zona de colocación |
| Volear (botón **Volear**, dedos) | Colocar el balón para el remate | Balón alto y preciso para el rematador |
| Rematar (botón **Rematar**) | Ganar el punto | Salto y golpe fuerte hacia el campo rival |
| Saltar (botón **Saltar**) | Bloquear en la red o saltar sin golpear | Brazos arriba; el bloqueo detiene o frena el remate rival |
| Defender (botón **Zambullida**) | Salvar un balón lejano | Balón mantenido en juego, a costa de recuperación lenta |
| Emote / baile | Expresión del personaje | Solo en pausas del juego (tras el punto); sin efecto en el marcador |

## Experiencia segundo a segundo

Los primeros minutos son el tutorial del modo Offline: el jugador aprende en este orden, cada paso dentro de un punto real contra IA fácil: (1) mover al personaje; (2) **Recibir** un saque rival; (3) sacar con saque por abajo; (4) **Volear** y **Rematar** con el compañero IA. Cada botón se introduce iluminado y con un aviso corto en pantalla, que se puede omitir. La cámara sigue al personaje; los golpes se anticipan con la animación y un indicador de punto de caída del balón en la arena. Elegir el botón correcto para cada situación es parte de la habilidad del jugador.

## Experiencia minuto a minuto

Una sesión es un set (5 a 10 minutos aproximadamente, a medir en el prototipo). En él se alternan: ~2-8 s de saque, 5-15 s de rally, ~3-5 s entre puntos con repetición breve del último golpe, cambio de lado cada 5 puntos y pantalla final de set con resumen. El jugador decide en cada rally: ir por el balón o dejárselo al compañero, qué botón usar según la altura y la situación del balón, dónde colocar, y si remata fuerte o hace una finta.

## Experiencia a largo plazo

- Subir en la clasificación de Reyes de las Canchas.
- Completar el pase de temporada (solo cosmético).
- Personalizar al personaje y jugar con amigos (Multijugador).
- Mejorar el dominio de saques, remates, bloqueos y de la elección del golpe correcto (curva de habilidad, sin números que suban).
- PENDIENTE: qué quiere que recuerde el jugador (ver [[02 - Visión del Juego]]).

## Condición de victoria

Un equipo gana el set al llegar a **15 puntos con 2 de diferencia mínima** (dato del ruleset). No hay límite máximo de puntos: el set sigue hasta que un equipo gane con 2 de diferencia. Si el rival abandona o se desconecta, ver [[07 - Reglas y Estados del Juego]].

## Condición de derrota

El equipo rival alcanza la condición de victoria primero. No hay "Game Over" ni vidas. Abandonar una partida de red cuenta como derrota.

## Ritmo

- **Acción:** rally de 3 toques por lado, con picos en remate y bloqueo.
- **Descanso:** entre puntos y en el cambio de lado (breve, sin menús).
- **Desafío:** presión del cronómetro de saque (8 s) y marcadores cerrados (14-14, empates con ventaja).
- **Recompensa:** celebración, emote y repetición tras el punto; XP y cosméticos al terminar el partido.
- Exploración e historia: no aplican en la primera versión.

## Principios de interacción

1. **Un botón por acción de golpe:** Recibir, Volear y Rematar son botones separados. El jugador decide *qué* golpe, *cuándo* y *hacia dónde*; el juego no elige el tipo de golpe por él. Qué ocurre al pulsar el botón equivocado para la situación: PENDIENTE (ver Preguntas abiertas en la propuesta).
2. Humano, IA y jugador remoto emiten los mismos comandos (mover, saltar, recibir, volear, rematar, zambullirse).
3. Cada golpe tiene respuesta inmediata: animación de golpe en menos de 100 ms desde la pulsación, sonido y vibración.
4. El resultado de un punto debe ser explicable: cada falta se muestra con texto y repetición ("Doble toque", "Balón fuera", "Red").
5. Nada que se compre cambia física, alcance ni IA (ver [[04 - Pilares de Diseño]]).
6. El juego ayuda a elegir bien sin decidir por el jugador: el indicador de punto de caída y la altura del balón se leen en pantalla (sin resaltar el botón correcto salvo en el tutorial).

> **Navegación:** [[00 - Índice]] · ← [[04 - Pilares de Diseño]] · [[02 - Mecánicas]] →
