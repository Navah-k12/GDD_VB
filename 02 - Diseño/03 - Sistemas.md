# Sistemas del Juego

## Descripción de la sección

Los sistemas son conjuntos de reglas y componentes que trabajan juntos: combate, inventario, IA, diálogo, progresión, economía, misiones, etc.

## Inventario de sistemas

| Sistema | Propósito | Dependencias | Estado |
|---|---|---|---|
| Ruleset (datos de reglas) | Definir reglas y formato como datos (`RulesetSO`) | Ninguna | Propuesto |
| Reglas del partido (`MatchRules`, C# puro) | Marcador, saque, cambio de lado, fin de set | Ruleset | Propuesto |
| Máquina de estados del punto/partido | Orquestar silbato, saque, rally, punto, fin | Reglas del partido | Propuesto |
| Contacto y árbitro (`RallyReferee`, C# puro) | Contar toques, detectar faltas, dentro/fuera | Ruleset, Balón | Propuesto |
| Balón y trayectorias | Física determinista y barata | Ruleset | Propuesto |
| Comandos de entrada (`PlayerCommand`) | Interfaz común humano/IA/remoto | Input System | Propuesto |
| Entrada y contextos (táctil/teclado/mando) | Capturar y cambiar esquema (saque/rally) | Nuevo Input System | Propuesto |
| IA de equipo | Compañero y rival | Comandos, Reglas | Propuesto |
| Cámara de tercera persona | Seguir al personaje controlado | Estado del partido | Propuesto |
| Marcador y UI de partido | Puntos, cronómetro de saque, faltas | Reglas del partido | Propuesto |
| Animación de personajes | Golpes, saque, salto, emotes en un rig compartido | Comandos, Balón | Propuesto |
| Clasificación (Reyes de las Canchas) | Rango tras partidas competitivas | Red, Cuentas | PENDIENTE |
| Cuentas | Identidad del jugador para red, clasificación y compras | Red | Multijugador no exige cuenta (invitado); Casual y Reyes de las Canchas, sí |
| Red y emparejamiento | Multijugador, Casual, Competitivo | Reglas, Comandos | Después de Offline |
| Cosméticos e inventario cosmético | Equipar aspecto, emotes, animaciones | Economía | Propuesto |
| Moneda del juego | Recurso de cuenta para la tienda | Economía | Una sola moneda, ganable y comprable (detalles pendientes) |
| Tienda y pase de temporada | Vender cosméticos | Economía, Tiendas | Propuesto |

## Sistemas principales

### Ruleset (datos de reglas)

**Objetivo:** que reglas, formato y tamaño de equipo sean datos y no código, para escalar a sala y otras variantes.

**Entradas:** asset `RulesetSO` elegido por modo.

**Procesamiento / reglas:** el `RulesetSO` contiene (nombres provisionales; los valores son de partida):
- `playersPerTeam` = 2 (playa).
- `pointsToWinSet` = 15, `minPointLead` = 2, `pointCap` = ninguno (decidido: sin tope).
- `setsToWinMatch` = 1.
- `sideSwitchEveryPoints` = 5 (decidido; 0 = sin cambio de lado).
- `serveTimeSeconds` = 8, `serveWarningSecondsLeft` = 3 (decididos); agotar el tiempo = pierde el punto.
- `maxTouchesPerSide` = 3, `blockCountsAsTouch` = true.
- `usesRotation` = false (playa); en sala sería true con posiciones/zonas.
- `serveAlternatesWithinTeam` = true.
- `netHeightMeters` = 2,43 (decidido: igual para todos), `courtLengthMeters` = 16, `courtWidthMeters` = 8.
- `serveTouchingNetIsValid` = true.
- `useAntennas` = true.
- `allowSecondTouchBySamePlayerAfterBlock` = true.
- `wrongButtonPolicy` (valores: `ReducedQuality`, `NoEffect`; valor decidido: `ReducedQuality`, el balón sale con menos fuerza y precisión, sin falta).
- `spikePowerBar`: `oscillationSpeed`, `minPower`, `maxPower` (la fuerza del remate = porcentaje de la barra en el instante del golpe; valores de partida a ajustar en el prototipo).
- `ballPhysics` (gravedad, rozamiento, rebote): referencia a otro `BallPhysicsSO`.

**Salidas:** valores leídos por `MatchRules`, `RallyReferee`, UI.

**Estados posibles:** inmutable durante el partido; en red se acuerda y fija en el servidor al comenzar.

**Dependencias:** ninguna.

**Interacciones:** todos los sistemas de reglas.

**Datos que necesita:** ninguno. **Datos que genera:** un identificador de ruleset para guardar en el historial de partidas.

**Riesgos:** inflar el ruleset con campos que nadie usa; mitigación: solo campos que usan las reglas de playa 2v2 hoy.

**Criterios de aceptación:** cambiar `pointsToWinSet` de 15 a 21 sin tocar código cambia el fin de set; un test unitario lo verifica.

### Reglas del partido (`MatchRules`, C# puro)

**Objetivo:** calcular el marcador, el servidor, el cambio de lado y el fin de set.

**Entradas:** eventos de punto (`PointScored(team)`), `RulesetSO`.

**Procesamiento / reglas:** ver [[07 - Reglas y Estados del Juego]] (puntos por rally, servidor, cambio de lado, victoria).

**Salidas:** marcador, equipo al saque, jugador al saque, evento `SwitchSides`, evento `SetEnded(winner)`.

**Estados posibles:** `NotStarted`, `InProgress`, `SetFinished`.

**Dependencias:** Ruleset. **Interacciones:** máquina de estados, UI, clasificación.

**Datos que necesita:** ruleset, orden de saque inicial. **Datos que genera:** historial de puntos (para repeticiones y resultados de red).

**Riesgos:** desincronización en red; mitigación: autoridad del servidor sobre el marcador (después de Offline).

**Criterios de aceptación:** tests unitarios (sin Unity): 15-0, 15-13, 14-14 → 16-14, 15-14 no termina, 20-20 sigue y termina en 22-20 (sin tope), cambio de lado con total 5, 10, 15, 20..., alternancia de saque dentro del equipo.

### Contacto y árbitro (`RallyReferee`, C# puro)

**Objetivo:** decidir qué ocurre con cada contacto y quién gana el punto.

**Entradas:** eventos `BallContact(player, type, time)` con `type` ∈ {`Receive`, `Set`, `Spike`, `Block`, `Dive`, `Serve`}, `BallLanded(position)`, `BallNetContact`, `PlayerNetContact`, `ServeTimeout`.

**Procesamiento / reglas:** cuenta toques por lado, detecta cuarto toque, doble toque, balón dentro/fuera (la línea cuenta como dentro), red, antenas, invasión, falta de saque. El tipo de contacto es el del botón pulsado; el árbitro no lo infiere. Aplica la política de botón equivocado según `wrongButtonPolicy`. Ver [[07 - Reglas y Estados del Juego]].

**Salidas:** `RallyResult { winnerTeam, reason }` con motivo (texto para mostrar al jugador).

**Estados posibles:** `WaitingServe`, `InRally`, `Resolved`.

**Dependencias:** Ruleset, Balón. **Interacciones:** MatchRules, UI, audio (silbato).

**Datos que necesita:** posiciones y líneas de cancha (del ruleset). **Datos que genera:** motivo del punto.

**Riesgos:** casos límite de física (balón sobre la línea, toque simultáneo al bloquear); mitigación: tolerancias en el ruleset y lista de casos probados.

**Criterios de aceptación:** una tabla de ≥20 escenarios (ver casos especiales de [[07 - Reglas y Estados del Juego]]) con tests unitarios que pasan.

### Balón y trayectorias

**Objetivo:** trayectorias creíbles, deterministas y baratas en móvil.

**Entradas:** golpes (tipo, posición, dirección, potencia, calidad), `BallPhysicsSO`.

**Procesamiento / reglas:** integración balística propia con paso fijo (60 Hz), gravedad, rozamiento de aire, rebote en arena (amortiguación alta), choque con red y suelo. Sin `Rigidbody` complejo ni colisiones del motor para el balón (a validar).

**Salidas:** posición del balón por frame y eventos (red, suelo, antena).

**Estados posibles:** `OnHand`, `InFlight`, `Landed`, `Dead`.

**Dependencias:** Ruleset. **Interacciones:** Contacto y árbitro, Animación, red (determinismo).

**Datos que necesita:** parámetros físicos. **Datos que genera:** punto de caída predicho (para el indicador y la IA).

**Riesgos:** diferencias de resultado entre dispositivos; mitigación: mismo paso fijo y punto flotante controlado. Realismo contra rendimiento: consultar al humano si hay conflicto (AGENTS.md).

**Criterios de aceptación:** la misma secuencia de golpes produce la misma trayectoria en dos ejecuciones; 60 pasos de simulación por segundo sin asignaciones de memoria por frame.

### Comandos de entrada e interfaz común

**Objetivo:** que humano, IA y jugador remoto emitan los mismos comandos.

**Entradas:** Input System, IA, red (después).

**Procesamiento / reglas:** estructura `PlayerCommand { Move(vector2), Jump, Receive, Set, Spike, Dive, ServeStart, ServeRelease, ServeAim(vector2), ServeType, Emote }`. El personaje solo consume comandos. `Receive`, `Set` y `Spike` son comandos distintos (no existe un comando `Hit` contextual). *Nota para AGENTS.md (regla técnica 2 usa "mover, saltar, golpear"): actualizar a "mover, saltar, recibir, volear, rematar, zambullirse" cuando se apruebe esta propuesta.*

**Salidas:** acciones del personaje. **Dependencias:** ninguna. **Datos que genera:** cola de comandos con marca de tiempo (útil para red y repetición).

**Riesgos:** latencia en red (después). **Criterios de aceptación:** una IA y un humano controlan el mismo prefab de personaje sin cambiar código.

### IA de equipo

**Objetivo:** compañero que cubre su zona y rivales con distintos niveles.

**Entradas:** estado del balón (posición, velocidad, punto de caída predicho), posiciones de jugadores, marcador.

**Procesamiento / reglas:** ver Mecánica 07. Niveles de dificultad: Fácil / Media / Difícil que modifican **solo** tiempo de reacción (300/200/120 ms), error de dispersión del golpe, elección de remate y, en Fácil, una baja probabilidad de elegir un botón equivocado, no velocidad ni salto.

**Salidas:** `PlayerCommand`. **Estados posibles:** `ColocarseEnZona`, `IrAlBalón`, `Golpear`, `Reposicionar`, `Sacar`.

**Dependencias:** Balón, Comandos, Ruleset. **Interacciones:** Cámara (ninguna), Dificultad.

**Riesgos:** IA que persigue el balón en vez de jugar en equipo; mitigación: asignación de rol por toque. **Criterios de aceptación:** en 20 rallies de prueba el compañero IA no choca con el humano ni deja caer un balón fácil a su alcance.

### Cámara de tercera persona

**Objetivo:** seguir al personaje controlado sin perder el balón ni la cancha.

**Entradas:** posición del personaje controlado, posición del balón, estado del partido.

**Procesamiento / reglas:** [[04 - Perspectivas y Cámaras#Tercera persona|tercera persona]] con [[04 - Perspectivas y Cámaras#Cámara dinámica|cámara dinámica]]: sigue al personaje, se orienta hacia la red, y se aleja un poco para incluir el balón. En el saque se coloca detrás del jugador mirando hacia la cancha rival. En el cambio de lado se reorienta con una transición corta.

**Estados posibles:** `Saque`, `Rally`, `Celebración`, `Repetición`. **Riesgos:** pérdida de visibilidad del balón; mitigación: indicador de punto de caída. **Criterios de aceptación:** el personaje y el balón son visibles el 95 % del rally (a medir).

### Marcador y UI de partido

**Objetivo:** mostrar puntos, quién saca, cronómetro de saque, toques usados y motivo de la falta.

**Entradas:** eventos de `MatchRules` y `RallyReferee`. **Salidas:** elementos de UI. **Criterios de aceptación:** el cronómetro de 8 s es visible y legible en un móvil de 5,5″, y el aviso de los 3 s restantes es claramente distinto.

### Animación de personajes

**Objetivo:** movimientos creíbles de recibo, colocación, salto, remate, saque, zambullida y emotes con un único rig humanoide compartido. **Entradas:** comandos y estado del balón. **Reglas:** cada comando (`Receive`, `Set`, `Spike`) tiene su animación; el golpe anticipa visualmente (movimiento previo, ~150 ms) y el contacto coincide con el evento de golpe (marca de animación). **Riesgos:** retardo entre pulsación y contacto; mitigación: ventana de timing y ajuste. **Criterios de aceptación:** el contacto del balón ocurre dentro de ±1 frame del evento de animación.

## Plantilla de sistema

### Nombre

**Objetivo:**

**Entradas:**

**Procesamiento / reglas:**

**Salidas:**

**Estados posibles:**

**Dependencias:**

**Interacciones:**

**Datos que necesita:**

**Datos que genera:**

**Riesgos:**

**Criterios de aceptación:**

## Relaciones entre sistemas

`Ruleset → MatchRules / RallyReferee / Balón / IA` · `Input / IA / red → PlayerCommand → Personaje → Contacto con el balón → RallyReferee → MatchRules → Marcador y UI / Cámara / Audio`.

- La lógica de reglas (Ruleset, MatchRules, RallyReferee) es C# puro, sin `MonoBehaviour`, y se prueba con Unity Test Framework.
- La parte visual (personajes, cámara, UI) solo reacciona a eventos de la lógica.
- La red (después de Offline) sincroniza `PlayerCommand` y deja la autoridad del marcador en el servidor. Multijugador no exige cuenta (se entra como invitado); Casual y Reyes de las Canchas sí.
- Progresión y economía consumen el resultado del partido ([[05 - Progresión]], [[06 - Economía y Recursos]]).

> **Navegación:** [[00 - Índice]] · ← [[02 - Mecánicas]] · [[04 - Controles]] →
