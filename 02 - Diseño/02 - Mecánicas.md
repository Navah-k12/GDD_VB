# Mecánicas

## Descripción de la sección

Una mecánica es una regla o interacción mediante la cual el jugador puede actuar dentro del sistema del juego.

Documenta cada mecánica con suficiente detalle para que otro integrante pueda implementarla.

## Plantilla de mecánica

### Nombre de la mecánica

**Propósito:**  
¿Qué aporta a la experiencia?

**Activación:**  
¿Qué debe hacer el jugador?

**Reglas:**  
¿Qué puede y qué no puede ocurrir?

**Entrada:**  
¿Qué botón, gesto o acción la activa?

**Estado inicial:**

**Estado final:**

**Recursos utilizados:**

**Recompensa:**

**Penalización:**

**Interacciones con otras mecánicas:**

**Casos límite:**  
¿Qué ocurre en situaciones poco comunes?

## Mecánicas principales

> Los números son valores de partida y se guardan en el `RulesetSO` o en un `ActionTuningSO`. El detalle de reglas de arbitraje está en [[07 - Reglas y Estados del Juego]]; los botones, en [[04 - Controles]].

### Mecánica 01 — Movimiento

**Propósito:** posicionarse bajo el balón y cubrir la cancha; la posición decide la calidad del golpe.

**Activación:** mover el joystick (o WASD/stick en PC).

**Reglas:**
- Velocidad máxima igual para todos los personajes (4,5 m/s; aceleración y frenado visibles, para dar peso). Sin estadísticas por personaje en la primera versión.
- Se mueve solo dentro de su mitad de cancha más la zona libre alrededor; puede salir de la cancha para jugar un balón (se permite en playa), pero no pisar la mitad rival por debajo de la red (invadir pasando por debajo de la red es falta solo si estorba al rival).
- Durante el saque, el movimiento se limita a la zona de saque (ver Mecánica 02).

**Entrada:** joystick virtual izquierdo (por defecto; invertible para zurdos).

**Estado inicial:** parado (idle). **Estado final:** parado o en acción (salto, golpe, zambullida).

**Recursos utilizados:** ninguno (sin barra de energía ni cansancio; para mantener el 2v2 sin factores ocultos).

**Recompensa:** llegar bien posicionado da golpe de calidad alta (ver Reglas comunes de golpe).

**Penalización:** llegar tarde da golpe de calidad baja o impide el golpe.

**Interacciones:** Recibir (03), Volear (04), Rematar (05), Compañero IA (07), Cámara.

**Casos límite:** si dos jugadores del mismo equipo coinciden en el mismo balón, tiene prioridad el que pulsó primero un botón de golpe; en empate, el humano. Los jugadores no se atraviesan: se empujan con colisión suave.

### Mecánica 02 — Saque

**Propósito:** iniciar cada punto; da identidad al control táctil (los controles cambian).

**Activación:** suena el silbato; el jugador de saque tiene **8 segundos** para sacar. El cronómetro se muestra en pantalla.

**Reglas:**
- Saca el equipo que ganó el punto anterior. Al inicio del set, el saque lo decide un sorteo de moneda (en red lo decide el servidor).
- Dentro del equipo, los dos jugadores alternan el saque cada vez que su equipo recupera el saque (regla oficial de playa). El primero en sacar en cada equipo es el que se haya fijado antes del set (el humano).
- Si saca la IA (compañero o rival), saca sola dentro de 3-6 s y el humano no controla el saque.
- El saque se hace desde detrás de la línea de fondo, entre las líneas laterales prolongadas. El jugador puede mover al personaje a lo largo de esa zona antes de sacar.
- El balón debe cruzar la red dentro de las antenas y caer dentro de la cancha rival. Si toca la red y cae en el campo rival, **es válido** (regla actual de playa).
- No se puede pisar la cancha o la línea de fondo antes de golpear el balón.
- **Si se agotan los 8 s sin sacar, se pierde el punto** (el valor oficial es 5 s; en este juego son 8 s). Un aviso (cronómetro en rojo y tic) se activa cuando quedan **3 s**.

**Tipos de saque:**

| Tipo | Cómo se hace | Velocidad / riesgo |
|---|---|---|
| **Por abajo** (underhand) | Sin salto; golpe con el puño o la palma bajo la cintura | Lento, seguro; para principiantes y tutorial |
| **Flotante** (float, de pie) | El balón se lanza, el golpe es seco y sin giro; trayectoria inestable | Velocidad media; riesgo medio; recepción más difícil |
| **De salto** (jump serve, potente) | Lanzamiento + carrera + salto; golpe fuerte con efecto | Alta velocidad, riesgo alto de fallar |

**Orden de implementación (solo para el prototipo, no cambia el diseño):** implementar primero "por abajo" y "flotante"; "de salto" después.

**Entrada (resumen):** al empezar el saque, los controles cambian a modo saque (ver [[04 - Controles]]): joystick = apuntar al punto de destino en la cancha rival; botones = elegir tipo; el botón principal inicia el lanzamiento y, con el temporizador (barra de tiempo), define la potencia y precisión al soltarlo.

**Estado inicial:** estado `Saque`, jugador en la zona de saque, balón en la mano. **Estado final:** balón en vuelo (inicia el rally) o falta.

**Recursos utilizados:** tiempo (8 s).

**Recompensa:** saque directo que no se recibe (*ace*): punto, con efecto visual.

**Penalización:** saque a la red (que no cruza), fuera, o falta de tiempo: punto del rival. Un saque potente mal temporizado aumenta la dispersión.

**Interacciones:** Recibir (03), Estados del partido, Controles, IA.

**Casos límite:**
- Si el jugador pausa en Offline, el cronómetro se pausa. En red, no se puede pausar (PENDIENTE: política de desconexión).
- Si el balón se cae de la mano del jugador por no golpearlo tras el lanzamiento: falta y punto para el rival (oficial: se puede dejar caer y repetir lanzamiento solo una vez, y no aplicamos esa excepción).
- Si el jugador cambia el tipo de saque tras el lanzamiento: no permitido.

### Reglas comunes de golpe (Recibir, Volear, Rematar)

Las tres acciones de golpe son mecánicas separadas, cada una con su botón. Comparten estas reglas (los números son valores de partida):

- **Un botón, una acción.** El juego no cambia el tipo de golpe según el contexto: el tipo de golpe es el del botón pulsado.
- **Alcance:** el balón debe estar dentro del radio de la acción (ver cada mecánica). Alcance idéntico para todos los personajes.
- **Calidad del golpe** (0-1) = función de: distancia entre jugador y punto ideal de contacto, *timing* de la pulsación respecto al contacto y adecuación del botón a la situación del balón (ver Casos límite de cada mecánica). Calidad alta → destino exacto; baja → dispersión del destino (cono) y menor potencia.
- **Dirección:** la marca el joystick en el instante del golpe, relativa a la cámara. Sin joystick: hacia el compañero (primer toque) o hacia el centro de la cancha rival (tercer toque).
- Las trayectorias salen de un modelo balístico determinista (sin física compleja de Unity) con parámetros de ruleset: gravedad, rozamiento, rebote.
- Se pueden hacer como máximo **3 toques por equipo**; el bloqueo cuenta como toque en playa (ver [[07 - Reglas y Estados del Juego]]).
- **Reclamo del balón:** pulsar cualquiera de los tres botones con el balón a alcance reclama el balón frente al compañero.
- Pulsar un botón de golpe sin balón a alcance: animación de fallo, sin penalización de reglas (en Rematar, el personaje salta y cae; ver Mecánica 05).
- **Botón equivocado para la situación** (por ejemplo, Volear con un balón rápido y bajo, o Rematar con un balón que no está a la altura del remate): el balón sale con **menos fuerza y menos precisión** (la calidad baja según cuánto no corresponde el botón). No hay falta (decidido).

### Mecánica 03 — Recibir (antebrazos)

**Propósito:** controlar el primer toque tras el saque o el remate rival, y salvar balones bajos; es la base de la defensa.

**Activación:** pulsar **Recibir** con el balón en el radio de alcance (hasta 1,2 m de altura, alrededor del personaje).

**Reglas:**
- Golpe de antebrazos con trayectoria alta y controlada; pensado para balones por debajo de la cadera o rápidos.
- Se usa normalmente como primer toque, pero puede ser el segundo o tercer toque si el jugador lo elige.
- La dirección la marca el joystick; sin joystick, el balón va hacia el compañero (zona de colocación).
- Funciona en el suelo; no se combina con el salto (en el aire, ver Rematar y Bloqueo).

**Entrada:** botón **Recibir** (derecha, abajo; es el botón grande). **Estado inicial:** balón en juego y a alcance. **Estado final:** balón en dirección a destino; el contador de toques aumenta.

**Recursos utilizados:** contador de toques del equipo (máx. 3).

**Recompensa:** recibo perfecto: balón preciso a la zona de colocación; efecto visual y sonido.

**Penalización:** golpe tardío o lejano: dispersión; pulsar sin balón a alcance: animación de fallo.

**Interacciones:** Movimiento (01), Volear (04), Zambullida (08), Compañero IA (07), Cámara.

**Casos límite:**
- Balón por encima de la cabeza al pulsar Recibir: golpe permitido con calidad reducida (ver pregunta abierta).
- El balón nunca se puede atrapar ni lanzar (mantenido): si la calidad es muy baja se produce un golpe "sucio" con trayectoria errática, no una falta.
- Balón golpeado por ambos jugadores a la vez: se acepta uno (el reclamo más temprano) y no hay doble falta.

### Mecánica 04 — Volear (colocar, dedos)

**Propósito:** preparar el ataque; entregar un balón alto y preciso al rematador.

**Activación:** pulsar **Volear** con el balón en el radio de alcance (balón a altura de la cabeza o más, hasta 2,0 m).

**Reglas:**
- Golpe de dedos con máxima precisión de destino; potencia baja o media.
- Normalmente es el segundo toque, pero puede usarse en cualquier toque.
- Dirección: la marca el joystick; sin joystick, el balón va hacia la zona de remate cerca de la red.
- **Finta (dink):** Volear con el personaje en el aire cerca de la red lanza el balón por encima del bloqueo hacia una zona libre del campo rival, con poca fuerza.
- Doble toque: el mismo jugador no puede golpear dos veces seguidas (excepto tras un bloqueo; ver Reglas).

**Entrada:** botón **Volear** (derecha, a la izquierda del botón Recibir). **Estado inicial:** balón a alcance y a altura de colocación. **Estado final:** balón en dirección a destino; el contador de toques aumenta.

**Recursos utilizados:** contador de toques del equipo.

**Recompensa:** colocación perfecta: el rematador recibe un balón de calidad alta; efecto visual.

**Penalización:** colocación tardía o con el balón demasiado bajo y rápido: dispersión; pulsar sin balón a alcance: animación de fallo.

**Interacciones:** Recibir (03), Rematar (05), Compañero IA (07), Movimiento (01).

**Casos límite:** Volear con un balón rápido y bajo (por ejemplo un saque potente): PENDIENTE (ver pregunta abierta de la propuesta; en el voleibol real es una falta de "retención" en la mayoría de casos). Un volea del humano al mismo balón que ya reclamó el compañero IA: gana quien pulsó antes.

### Mecánica 05 — Rematar

**Propósito:** ganar el punto; el golpe más fuerte y decisivo.

**Activación:** pulsar **Rematar** cuando el balón está en el radio de remate (hasta 2,6 m de altura con salto, a 1,0 m del jugador).

**Reglas:**
- Al pulsar **Rematar** en el suelo, el personaje salta con una breve carrera y golpea el balón en el aire (salto automático). Si el jugador ya está en el aire por **Saltar**, pulsar **Rematar** golpea en el aire.
- El golpe es fuerte y baja hacia el campo rival; la dirección la marca el joystick (sin joystick, hacia el centro del campo rival).
- **Barra de fuerza (decidido):** al rematar aparece una barra que sube y baja de forma continua. El porcentaje de la barra en el instante del golpe es la **fuerza** del remate (0 a 100 %). Velocidad de la barra y si el jugador la detiene con una segunda pulsación de **Rematar** o se lee solo en el instante del contacto: PENDIENTE (se prueba en el prototipo).
- La calidad depende del *timing* entre el salto y el balón: demasiado pronto o tarde dispersa el golpe o lo envía a la red.
- Tocar la red con el cuerpo al rematar: falta (punto para el rival).

**Entrada:** botón **Rematar** (derecha, arriba). **Estado inicial:** balón a alcance de remate. **Estado final:** balón en dirección al campo rival; el personaje cae al suelo (aterrizaje de 0,4 s).

**Recursos utilizados:** contador de toques (suele ser el tercer toque) y tiempo de salto (no se puede cancelar).

**Recompensa:** remate perfecto: punto directo o balón muy difícil de defender; efecto visual y sonido.

**Penalización:** timing errado: el remate sale a la red o fuera, y el personaje queda fuera de posición durante el aterrizaje. Pulsar **Rematar** sin balón a alcance: el personaje salta y cae; queda 0,4 s sin poder moverse.

**Interacciones:** Volear (04), Bloqueo (06), Movimiento (01), Compañero IA (07), Cámara.

**Casos límite:** si el rival bloquea el remate, el contador de toques del equipo atacante se reinicia al cruzar el balón (ver Bloqueo). Rematar el segundo toque (remate directo de segundo toque) está permitido.

### Mecánica 06 — Bloqueo

**Propósito:** defensa en la red; da profundidad al remate.

**Activación:** pulsar **Saltar** cerca de la red cuando el rival tiene el balón en su tercer toque o lo envía hacia la red.

**Reglas:**
- Al saltar en la red, el jugador extiende los brazos por encima; se permite pasar los brazos al campo rival siempre que el rival ya haya golpeado el balón o este esté en dirección a nuestro campo (simplificado a "el balón está en nuestro lado de la red o ya fue golpeado por el rival").
- El toque de bloqueo **cuenta como el primer toque** del equipo (regla de playa). El bloqueador puede golpear a continuación (doble toque permitido solo aquí).
- Si el bloqueo devuelve el balón al campo rival y toca el suelo: punto para el equipo que bloquea ("monster block").
- Tocar la red con el cuerpo al bloquear: falta (punto para el rival).

**Entrada:** botón **Saltar**. **Estado inicial:** en suelo cerca de la red. **Estado final:** en suelo tras la caída (aterrizaje de 0,4 s).

**Recursos utilizados:** tiempo de salto (no se puede cancelar).

**Recompensa:** punto directo o un balón más fácil de defender.

**Penalización:** timing errado: el bloqueo llega tarde y no toca el balón; el jugador queda fuera de posición.

**Interacciones:** Rematar (05), Recibir (03), Red, IA defensiva.

**Casos límite:** balón que roza la red durante el bloqueo: sigue la regla de red (07). Si el bloqueo toca el balón y este sale fuera por el lado propio, el punto es del rival, pues el último toque fue del equipo que bloqueó. **Saltar** lejos de la red sin pulsar **Rematar**: salto sin golpe (sin penalización salvo el aterrizaje).

### Mecánica 07 — Compañero IA (comportamiento de equipo)

**Propósito:** que el 2v2 se sienta de equipo (Pilar 2): la IA cubre su zona y recibe, no persigue al balón.

**Activación:** automática, durante el rally, para el jugador no controlado de cada equipo.

**Reglas:**
- La IA tiene tres roles dinámicos por toque: **receptor** (primer toque, usa Recibir), **colocador** (segundo, usa Volear) y **atacante** (tercero, usa Rematar). Tras el primer toque, el otro jugador asume colocación o ataque según quién esté más cerca de la red.
- El humano puede **reclamar el balón** pulsando Recibir, Volear o Rematar; si el humano está más cerca, la IA le deja el balón.
- La IA emite los mismos comandos que el humano (mover, saltar, recibir, volear, rematar, zambullirse). Su calidad de golpe depende de la dificultad (ver [[05 - Progresión]]).
- La IA elige siempre el botón correcto para la situación en dificultad Media y Difícil; en Fácil puede equivocarse con poca frecuencia (depende de la respuesta a la pregunta abierta).
- La IA no tiene ventajas físicas: misma velocidad, alcance y saltos que el jugador.

**Entrada:** ninguna (IA).

**Estado inicial/final:** `Idle` → `ColocarseEnZona` → `IrAlBalón` → `Golpear` (Recibir / Volear / Rematar) → `Reposicionar`.

**Recursos utilizados:** ninguno.

**Interacciones:** Recibir (03), Volear (04), Rematar (05), Bloqueo (06), Dificultad.

**Casos límite:** si ambos humanos (futuro 4 humanos) están en el mismo equipo, la IA no actúa. Si el humano no se mueve durante un rally, el compañero IA juega los tres toques si es posible (no hay falta por inactividad).

### Mecánica 08 — Zambullida (defensa lejana)

**Propósito:** salvar balones fuera de alcance normal, con riesgo.

**Activación:** pulsar **Zambullida** cuando el balón está fuera del alcance de Recibir pero dentro de 2,5 m.

**Reglas:**
- El personaje se lanza, golpea el balón con calidad baja-media (es un recibo extendido) y queda en el suelo 1 s antes de levantarse, sin poder moverse.
- Solo cuenta como golpe si hay contacto con el balón; si no lo hay, solo hay una animación de fallo.

**Entrada:** botón **Zambullida**. **Recursos utilizados:** tiempo de recuperación. **Penalización:** vulnerabilidad durante la recuperación; calidad baja.

**Casos límite:** zambullirse con el compañero cerca no bloquea al compañero (sin colisión durante la acción).

## Mecánicas secundarias

- **Reclamar balón / llamada** ("¡Mía!"): pulsar un botón de golpe con el balón a alcance cuenta como reclamo; el compañero IA responde con voz corta.
- **Señal de bloqueo del compañero** (futuro): señales de manos antes del saque.
- **Emotes y celebraciones:** al terminar el punto (no durante el rally). Solo cosméticos (ver [[06 - Economía y Recursos]]).
- **Repetición del punto:** tras un punto con ace o bloqueo, se repite 3 s con cámara dedicada.
- **Cambio de personaje durante el partido:** futuro.

> **Navegación:** [[00 - Índice]] · ← [[01 - Jugabilidad]] · [[03 - Sistemas]] →
