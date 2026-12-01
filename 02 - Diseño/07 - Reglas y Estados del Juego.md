# Reglas y Estados del Juego

## Descripción de la sección

Define las reglas globales y los estados que puede atravesar el videojuego.

> Todos los valores numéricos son datos del `RulesetSO`. Reglas basadas en voleibol de playa oficial (FIVB), simplificadas donde se indica. Los valores de partida se ajustan en el prototipo; lo marcado PENDIENTE no está definido.

## Estados principales

**Estados de la aplicación:**
- Menú principal
- Carga (incluye búsqueda de partida en modos de red)
- Jugando (contiene la máquina de estados del partido)
- Pausa (solo Offline; en red PENDIENTE)
- Victoria
- Derrota
- Créditos
- Game Over: **no aplica** (no hay vidas ni continuaciones).

**Estados del partido (dentro de "Jugando"):**

| Estado | Descripción |
|---|---|
| `PreMatch` | Presentación de equipos (enfocada al jugador controlado), sorteo de saque |
| `PointStart` | Los equipos van a sus posiciones; se muestra el marcador |
| `Serve` | Suena el silbato; el cronómetro de 8 s corre (aviso a los 3 s restantes); controles en modo Saque |
| `Rally` | Balón en juego: toques, bloqueo, defensa; controles en modo Rally (Recibir, Volear, Rematar, Saltar, Zambullida) |
| `PointEnd` | El árbitro indica el punto o la falta; se muestra el motivo; celebración y repetición breve |
| `SideSwitch` | Cambio de lado cuando toca (cada 5 puntos totales); transición de cámara y marcador |
| `SetEnd` | Se alcanzó la condición de victoria; se muestra el resultado |
| `MatchEnd` | Resumen, XP, rango; vuelta al menú o revancha |

## Transiciones

| Estado origen | Evento | Estado destino | Condición |
|---|---|---|---|
| Menú principal | Elegir modo y empezar | Carga | Offline: siempre. Red: conexión disponible (y cuenta en Casual y Reyes de las Canchas; Multijugador entra como invitado) |
| Carga | Escena y ruleset listos | Jugando (`PreMatch`) | Offline: siempre. Red: ambos jugadores listos |
| Carga | Falla de conexión o no hay rival | Menú principal | Tiempo de espera agotado (PENDIENTE) |
| `PreMatch` | Termina la presentación (o se omite) | `PointStart` | Sorteo de saque realizado |
| `PointStart` | Equipos colocados | `Serve` | Todos en posición (máx. 3 s) |
| `Serve` | Balón golpeado por el sacador | `Rally` | El saque es legal |
| `Serve` | 8 s sin sacar | `PointEnd` | Punto para el equipo receptor (falta de tiempo) |
| `Serve` | Saque ilegal (pisar línea, balón cae de la mano) | `PointEnd` | Punto para el receptor |
| `Rally` | Falta o balón muerto | `PointEnd` | `RallyReferee` decide ganador y motivo |
| `PointEnd` | Fin de la celebración | `SetEnd` | Un equipo cumple 15 con 2 de diferencia |
| `PointEnd` | Fin de la celebración | `SideSwitch` | Suma de puntos del set múltiplo de 5 (5, 10, 15, 20, ...) y el set no terminó |
| `PointEnd` | Fin de la celebración | `PointStart` | Ni cambio de lado ni fin de set |
| `SideSwitch` | Transición terminada | `PointStart` | — |
| `SetEnd` | Pantalla de resultado | `MatchEnd` | `setsToWinMatch` = 1 (si fuera >1, vuelve a `PointStart` del siguiente set) |
| `MatchEnd` | Victoria del equipo del jugador | Victoria | — |
| `MatchEnd` | Derrota | Derrota | — |
| Victoria / Derrota | Volver al menú o revancha | Menú principal / Carga | Revancha: ambos aceptan en red |
| Jugando | Botón de pausa | Pausa | Offline: congela todo, incluido el cronómetro de 8 s. En red PENDIENTE |
| Pausa | Reanudar | Jugando | — |
| Pausa | Abandonar | Derrota | Cuenta como derrota; en Competitivo, con penalización (PENDIENTE) |
| Jugando (red) | Desconexión prolongada | Victoria / Derrota | Más de 40 s sin conexión: victoria por abandono para el otro equipo |
| Menú principal | Créditos | Créditos | — |

## Reglas globales

1. **Marcador por rally** (*rally point*): cada rally da un punto al ganador, saque o no.
2. **Set a 15 puntos con 2 de diferencia** (dato del ruleset). Un solo set por partido. **No hay tope de puntos:** el set sigue hasta que un equipo gane con 2 de diferencia.
3. **Equipo:** 2 jugadores por lado; el humano controla uno y su compañero es IA.
4. **Saque:**
   - Saca el equipo que ganó el último punto.
   - Primer saque del set por sorteo.
   - Los dos jugadores de un equipo alternan el saque: al ganar el saque, saca el jugador que **no** sacó la última vez (regla oficial).
   - Suena el silbato y el sacador tiene **8 s** (oficial: 5 s). Si se agota el tiempo, **se pierde el punto**; a los 3 s restantes hay un aviso.
   - Tipos de saque: por abajo, flotante y de salto (ver Mecánica 02).
   - Se saca desde detrás de la línea de fondo, entre las prolongaciones de las líneas laterales.
   - El saque que toca la red y cae dentro del campo rival es válido.
   - Falta de saque: balón fuera o a la red sin cruzar, pisar la línea antes del golpe, pasar de 8 s, balón que cae de la mano.
5. **3 toques por equipo.** Un cuarto toque del mismo equipo es falta. El balón debe cruzar la red por el espacio entre antenas (se aplica la regla de antenas).
6. **Tipo de contacto = botón pulsado.** Recibir (antebrazos), Volear (dedos) y Rematar son acciones separadas; el árbitro registra el tipo de contacto según el botón. Qué ocurre si el botón no corresponde a la situación del balón: PENDIENTE (ver pregunta abierta de la propuesta). Valor de prueba: golpe con calidad reducida, sin falta.
7. **Bloqueo:** el toque de bloqueo cuenta como primer toque del equipo. El bloqueador puede jugar el balón después (único caso en que un jugador toca dos veces seguidas). El bloqueo que devuelve el balón al rival y cae en su campo da punto.
8. **Doble toque:** un jugador no puede tocar el balón dos veces seguidas (excepto después de un bloqueo). Se aplica con tolerancia en el golpe de recibo: el contacto de un mismo golpe se registra como un toque (no se simula el "doble contacto simultáneo" oficial).
9. **Balón dentro/fuera:** si toca la línea, es dentro. Es fuera si cae fuera de las líneas, si toca objetos fuera de la cancha, o si cruza por fuera de las antenas. Se puede jugar un balón que sale por el lado propio si vuelve a la cancha rival sin cruzar fuera de las antenas (simplificado a "se puede salvar un balón fuera de la cancha").
10. **Red:** altura **2,43 m para todos** (decidido). Es falta tocar la red con el cuerpo durante una acción de juego. Es falta pasar el pie completo bajo la red a la mitad contraria si molesta al rival. El balón que toca la red en el rally sigue en juego; cuenta como toque si la toca el equipo (sin penalizar), y si cae en el propio lado es toque.
11. **Invasión:** pasar la mano por encima de la red para golpear el balón del rival antes de que este haga su golpe es falta (excepto en el bloqueo, cuando el rival ya hizo su tercer toque o el balón ya está en nuestro lado).
12. **Cambio de lado:** cada **5 puntos totales** (suma de ambos equipos), decidido. Se aplica en 5, 10, 15, 20, ... mientras el set siga.
13. **Fin del set:** un equipo cumple 15 con 2 de diferencia; el partido termina al instante.
14. **Rotación:** no existe en playa (`usesRotation` = false). Sala y otras variantes la activarán como dato.
15. **Tiempos muertos y cambios de jugador:** no hay en la primera versión.
16. **Árbitro:** el silbato marca el saque; cada falta lleva silbato y motivo. Un árbitro virtual decide, sin apelación.
17. **Autoridad:** la lógica de reglas es C# puro; en red, el servidor decide el punto.
18. **Fair play:** nada comprado altera estas reglas.

## Casos especiales

Documenta excepciones importantes para evitar interpretaciones diferentes durante la implementación. Cada caso tiene una prueba unitaria.

| # | Caso | Resolución |
|---|---|---|
| 1 | El saque no cruza o cae fuera | Punto del equipo receptor |
| 2 | El saque toca la red y cae en el campo rival | Válido, sigue el rally |
| 3 | El saque toca la red y cae en el campo del sacador | Falta; punto del receptor |
| 4 | 8 s sin sacar | Punto del receptor (aviso a los 3 s restantes) |
| 5 | Jugador pisa la línea de fondo al sacar (antes del golpe) | Punto del receptor |
| 6 | El equipo toca el balón 4 veces | Punto del rival |
| 7 | Mismo jugador golpea dos veces seguidas (sin bloqueo) | Punto del rival (doble toque) |
| 8 | El bloqueo toca el balón y el bloqueador lo vuelve a tocar | Válido; el bloqueo cuenta como 1.º toque |
| 9 | El balón cae sobre la línea | Dentro |
| 10 | El balón cae en el suelo fuera de las líneas sin tocar a nadie | Punto para el equipo contrario al último que lo tocó |
| 11 | El balón toca a un jugador y cae fuera | Punto del contrario al último que lo tocó |
| 12 | Un jugador toca la red mientras juega el balón | Falta; punto del rival |
| 13 | Un jugador toca la red sin relación con la jugada | Sin falta (para evitar castigar roces) |
| 14 | El balón cruza fuera de las antenas | Fuera; punto del rival |
| 15 | Dos jugadores del mismo equipo van a por el mismo balón | Gana quien pulsó primero un botón de golpe; no hay falta |
| 16 | Balón contacta con dos equipos a la vez en la red | Se repite el punto (caso muy raro) |
| 17 | Marcador 14-14 (o 20-20, etc.) | Se sigue hasta ventaja de 2; sin tope |
| 18 | Se llega a un múltiplo de 5 puntos totales en el mismo punto que cierra el set | No hay cambio de lado (el set termina) |
| 19 | Saca la IA | El humano no hace nada; la IA saca en 3-6 s |
| 20 | Pausa en Offline durante el saque | El cronómetro se detiene |
| 21 | Desconexión del rival en red | Espera de 40 s para reconectar; pasado ese tiempo, victoria por abandono para el otro equipo. Sin pausa en red |
| 22 | El jugador abandona | Derrota; en Competitivo, penalización (PENDIENTE) |
| 23 | Marcador final | Se guarda en el historial con el ruleset usado |
| 24 | El jugador pulsa un botón de golpe que no corresponde a la situación del balón (por ejemplo, Volear con un balón rápido y bajo) | PENDIENTE (pregunta abierta). Valor de prueba: golpe con calidad reducida, sin falta |
| 25 | El jugador pulsa Recibir, Volear o Rematar sin balón a alcance | Animación de fallo; en Rematar, el personaje salta y cae; sin falta |

> **Navegación:** [[00 - Índice]] · ← [[06 - Economía y Recursos]] · [[01 - Premisa y Trama]] →
