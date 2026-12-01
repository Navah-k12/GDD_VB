# Progresión

## Descripción de la sección

Explica cómo cambia la experiencia desde el inicio hasta el final. La progresión puede afectar al personaje, al mundo, a las habilidades, al contenido o al conocimiento del jugador.

> El usuario no definió progresión salvo la clasificación de Reyes de las Canchas y el pase de temporada cosmético. Todo lo demás es mínimo y provisional. **Principio fijo:** la progresión nunca mejora estadísticas, física ni IA (ver [[04 - Pilares de Diseño]]).

## Progresión general

1. **Inicio:** primer partido Offline con tutorial guiado.
2. **Introducción de sistemas:** el juego presenta saque, Recibir, Volear, Rematar, bloqueo y zambullida dentro del partido.
3. **Desarrollo:** partidos Offline, Multijugador con amigos y Casual; se gana XP de temporada.
4. **Dominio:** Reyes de las Canchas; el jugador sube de rango.
5. **Clímax:** alcanzar el rango más alto de la temporada.
6. **Final:** no hay final. Cada temporada reinicia el pase y (PENDIENTE) parte de la clasificación.

## Progresión del jugador

Lo que aprende el jugador, en este orden:

1. Mover y llegar al balón.
2. **Recibir** y **Volear** con el compañero IA; elegir el botón según la altura del balón.
3. Sacar con saque por abajo y flotante.
4. **Rematar** y reconocer el tiempo de salto.
5. Bloquear (**Saltar** en la red).
6. Saque de salto, finta y estrategia de equipo.

El conocimiento es la progresión real; no hay números que suban.

## Progresión del personaje

El personaje no mejora: el reglamento y las estadísticas son idénticas para todos (coherente con "nunca ventaja competitiva").

- Vida: no aplica.
- Daño: no aplica.
- Habilidades: no hay árbol de habilidades; las técnicas están disponibles desde el inicio.
- Equipo: **solo cosmético** (ropa, accesorios, balón, aspecto de red/cancha si se decide, animaciones especiales, bailes). Ver [[06 - Economía y Recursos]].
- Recursos: no aplica.
- Conocimiento: el del jugador.

## Desbloqueos

| Desbloqueo | Requisito | Efecto |
|---|---|---|
| Modo Multijugador | Haber terminado el tutorial Offline y tener red. No exige cuenta: se entra como invitado con sala por código o enlace | Partidas contra un amigo |
| Modo Casual | Terminar el tutorial Offline. Exige cuenta | Partidas por red sin clasificación |
| Reyes de las Canchas | Jugar 6 partidos Casual. Exige cuenta | Partidas por red con clasificación |
| Dificultad de IA Media y Difícil | Ganar un partido en el nivel anterior | Rivales más exigentes en Offline (sin ventaja de recompensa) |
| Recompensas del pase (niveles) | Ganar XP de temporada jugando | Cosméticos, emotes, animaciones |
| Rangos de clasificación | Ganar puntos de clasificación (PENDIENTE: sistema) | Insignia y marco de perfil (cosméticos) |
| Cosméticos de la tienda | Pago real o moneda del juego (la moneda existe; cómo se consigue: PENDIENTE; ver economía) | Solo estético |

## Curva de dificultad

- Offline: tres niveles de IA (Fácil, Media, Difícil) que cambian solo el tiempo de reacción, la dispersión del golpe, la agresividad del remate y, en Fácil, una baja probabilidad de elegir un botón equivocado. Nunca la velocidad ni el alcance.
- Red: la dificultad la marca el rival humano; el emparejamiento (PENDIENTE) busca rivales de nivel similar.
- Un set a 15 con 2 de diferencia y sin tope mantiene la tensión: el final con empates 14-14 es la cúspide del desafío.

## Curva de aprendizaje

Se introduce un concepto cada partido tutorial: moverse y Recibir → Volear y Rematar → saque por abajo y flotante → bloqueo → saque de salto. No se introduce el siguiente hasta que el jugador complete el actual (acción exitosa 3 veces) o lo omita. Cada botón nuevo se ilumina cuando se presenta. Reglas oficiales (doble toque, red, antenas) se enseñan con el aviso de la falta cuando ocurre.

## Clasificación (Reyes de las Canchas)

- Existe un **rango** por temporada. Por ahora se maneja con la propuesta de abajo. Pendiente de afinar con datos reales: fórmula (por ejemplo Elo/puntos de liga), divisiones, ganancia y pérdida por partido, emparejamiento, penalización por abandono, reinicio por temporada.
- Recomendación: empezar con puntos de clasificación (+25 victoria / −20 derrota) y divisiones (Bronce, Plata, Oro, Platino, Rey), a ajustar con datos.
- Casual no afecta al rango.

> **Navegación:** [[00 - Índice]] · ← [[04 - Controles]] · [[06 - Economía y Recursos]] →
