# Pilares de Diseño

## Descripción de la sección

Los pilares son los principios que deben mantenerse durante todo el desarrollo. Cuando dos ideas entren en conflicto, los pilares ayudan a decidir cuál encaja mejor con la identidad del juego.

## Pilar 1 — Realismo jugable

**Descripción:**  
Físicas, animaciones y reglas lo más oficiales posible, hasta donde no estropeen la jugabilidad ni el rendimiento móvil.

**¿Cómo se refleja en el juego?**
- Reglas oficiales de voleibol de playa aplicadas con rigor: 3 toques por lado, saque y rotación, balón dentro/fuera. La excepción es el set a 15 puntos con 2 de diferencia, que se prueba por ahora.
- Animaciones de recibo, colocación, salto y remate basadas en el movimiento real; los golpes se anticipan visualmente.
- Física del balón determinista y barata en móvil: trayectorias creíbles, sin simulación pesada.
- Las reglas y el tamaño de equipo (playa 2v2 ahora; sala y más variantes después) son datos configurables, no valores fijos en el código, para escalar sin reescribir.
- Si lo oficial entorpece el control táctil, gana lo jugable. Si un efecto realista baja del rendimiento mínimo, se recorta el efecto.

## Pilar 2 — El 2v2 es de equipo

**Descripción:**  
Jugar en pareja es la base: tu compañero, sea IA o (a futuro) otro humano, importa tanto como el rival.

**¿Cómo se refleja en el juego?**
- El compañero IA cubre su zona, recibe, pasa y deja jugar al humano, en vez de perseguir el balón.
- Cada punto se juega en secuencia de 3 toques con el compañero; se premia la coordinación.
- Todos los modos (Offline, Multijugador, Casual, Reyes de las Canchas y Multijugador de 4) usan las mismas reglas y comandos: humano, IA y jugador remoto emiten los mismos.
- Una característica que solo funcione en 1v1 se descarta.

## Pilar 3 — Tú eres el personaje que controlas

**Descripción:**  
El jugador se identifica con un personaje concreto en tercera persona.

**¿Cómo se refleja en el juego?**
- La cámara sigue al personaje controlado.
- Personajes y caras 3D con estilo a medio camino entre realista y estilizado, lo bastante expresivos para verse bien en pantalla pequeña. Presentaciones enfocadas al jugador controlado.
- Controles táctiles horizontales: joystick a la izquierda para moverse y botones a la derecha. En ajustes se puede invertir la disposición (zurdos u otras preferencias).
- Al sonar el silbato, el jugador tiene 8 segundos para sacar. Al sacar, los controles cambian para adaptarse a los tipos de saque del voleibol.
- Todos los personajes comparten el mismo rig humanoide, de modo que cambiar un modelo sea cambiar una referencia. Las parejas pueden formarse sin importar el género de los personajes.
- Bailes (emotes) y celebraciones refuerzan la identidad del personaje.

## Pilar 4 — Monetización justa

**Descripción:**  
Todo lo que se vende es estético; ningún pago cambia el resultado de un punto.

**¿Cómo se refleja en el juego?**
- Solo se venden cosméticos, efectos, animaciones especiales y bailes, y el pase de temporada solo da contenido estético. Estadísticas, física e IA son idénticas para todos.
- Los cosméticos no alteran el *hitbox*, el alcance, la velocidad ni la visibilidad del balón.
- Si hay anuncios (sin decidir), nunca interrumpen un punto ni el partido.
- Sin loot boxes aleatorias.

## Reglas de decisión

Antes de incorporar una característica importante, preguntar:

- ¿Refuerza uno de nuestros pilares?
- ¿Mejora la experiencia principal?
- ¿Justifica el costo de desarrollo?
- ¿Complica innecesariamente otro sistema?
- ¿Se juega bien con los pulgares en una pantalla táctil horizontal?
- ¿Mantiene el rendimiento mínimo en un móvil de gama media?
- ¿Da ventaja competitiva a quien paga? Si sí, se descarta.
- ¿Respeta que primero se termina Offline y después se construye la red (Multijugador, Casual, Reyes de las Canchas)?
- ¿Es más oficial sin perder jugabilidad? Si no, gana la jugabilidad.

> [!warning] Evitar
> Convertir los pilares en frases genéricas como “que sea divertido”. Deben describir decisiones concretas de diseño.


> **Navegación:** [[00 - Índice]] · ← [[03 - Público y Plataforma]] · [[01 - Jugabilidad]] →
