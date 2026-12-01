# Economía y Recursos

## Descripción de la sección

Documenta cualquier recurso cuantificable: dinero, vida, energía, munición, experiencia, materiales, tiempo, puntos, etc.

> Datos del usuario: se venden cosméticos, emotes/bailes y animaciones especiales; hay pase de temporada; **habrá una moneda del juego** (se gana jugando y se compra; nombre y cantidades: PENDIENTE). **Anuncios: no entran en las primeras versiones de prueba** (decidido); su inclusión posterior no está decidida. **Nunca ventaja competitiva; sin loot boxes aleatorias** (aprobado). Todo lo demás, incluidos precios y cantidades, es provisional o PENDIENTE.

## Recursos

**Recursos de partido** (se reinician en cada punto o set, no se guardan):

| Recurso | Obtención | Uso | Límite | Pérdida |
|---|---|---|---|---|
| Puntos del set | Ganar rallies | Decidir el set | 15 con 2 de diferencia, sin tope | No se pierden |
| Toques del equipo | Cada contacto con el balón | Construir el ataque | 3 por posesión (el bloqueo cuenta) | Se reinician al cruzar el balón |
| Tiempo de saque | Silbato del árbitro | Preparar el saque | 8 s (aviso a los 3 s restantes) | Se agota: punto para el rival |

**Recursos de cuenta** (se guardan):

| Recurso | Obtención | Uso | Límite | Pérdida |
|---|---|---|---|---|
| XP de temporada | Terminar partidos (más en Reyes de las Canchas; cantidad PENDIENTE) | Subir niveles del pase de temporada | Tope de nivel por temporada (PENDIENTE) | Termina la temporada (los cosméticos ganados se conservan) |
| Puntos de clasificación | Partidas de Reyes de las Canchas | Rango | Sin tope superior (PENDIENTE) | Se pierden al perder partidos |
| **Moneda del juego** (una sola; decidido) | Jugando, por niveles del pase y comprándola con dinero real (cantidades: PENDIENTE) | Solo comprar cosméticos en la tienda | PENDIENTE | PENDIENTE |
| Nombre de la moneda | PENDIENTE: se define cuando exista la tienda | — | — | — |
| Cosméticos | Tienda, pase, eventos | Personalizar personaje, emotes, animaciones | Sin límite | No se pierden |

## Fuentes y sumideros

**Fuentes:**
- XP de temporada por jugar partidos.
- Recompensas de niveles del pase (cosméticos, emotes, animaciones; moneda del juego: PENDIENTE).
- Compra de cosméticos o de moneda con dinero real (según tienda; configuración de compras PENDIENTE).
- La moneda del juego se gana jugando y por niveles del pase, y también se compra; solo sirve para cosméticos (cantidades: PENDIENTE hasta que exista la tienda).
- Anuncios: **no en las primeras versiones de prueba** (decidido). Posteriormente: sin decidir.

**Sumideros:**
- Comprar cosméticos, emotes y animaciones en la tienda (con moneda del juego o dinero real; qué se paga con qué: PENDIENTE).
- Comprar el pase de temporada (versión de pago, si el pase tiene dos vías; PENDIENTE).
- Perder puntos de clasificación al perder partidas.

## Reglas

1. **Nada que se compre altera física, estadísticas, velocidad, alcance, hitbox, visibilidad del balón ni IA.** Los cosméticos de balón, red o cancha no deben cambiar la visibilidad (se prueba con una lista de verificación antes de publicar cada cosmético).
2. **Sin loot boxes ni objetos aleatorios de pago** (aprobado).
3. **Sin recompensas de partido que dependan de pagar.** Pagar no acelera la subida de rango; el XP de pase sí podría tener un impulso opcional (PENDIENTE; recomendación: no vender impulsos de XP en la primera versión).
4. **Anuncios:** no existen en las primeras versiones de prueba (decidido). Si se incluyen más adelante (sin decidir), solo fuera del partido y nunca interrumpen un punto, un saque ni un cambio de lado (AGENTS.md); su decisión afectará a la clasificación por edad +13 y a la privacidad.
5. Los cosméticos son de la cuenta, no del dispositivo: requiere cuenta (Multijugador se puede jugar como invitado, sin guardar compras entre dispositivos). Los emotes solo se pueden usar fuera del rally.
6. Precios de tienda, cantidades de XP, número de niveles del pase, duración de la temporada y valores de la moneda del juego: PENDIENTE; se guardan como datos (ScriptableObjects o configuración remota), no en el código.
7. Compras: según las reglas de Google Play y App Store (ver tareas en [[01 - Ficha del Proyecto]]).

## Balance

**Qué queremos incentivar:**
- Jugar partidos completos (el XP se da por terminar el partido, no por ganar).
- Jugar en equipo y con amigos.
- Personalizar al personaje.

**Qué queremos evitar:**
- Pay-to-win de cualquier tipo, también indirecto (acceso a mejores matchmaking o hitbox), incluida la moneda del juego.
- Abandonar partidas para evitar perder: penalización en Casual y Competitivo (PENDIENTE).
- Presión de compra durante el partido.
- Farmear partidos con IA para subir el rango (el rango solo cambia en Reyes de las Canchas) o para acumular moneda del juego (a revisar cuando se defina cómo se consigue).

> **Navegación:** [[00 - Índice]] · ← [[05 - Progresión]] · [[07 - Reglas y Estados del Juego]] →
