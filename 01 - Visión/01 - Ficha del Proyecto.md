# Ficha del Proyecto

## Descripción de la sección

Esta ficha identifica el proyecto de forma rápida. Debe permitir que alguien que nunca haya visto el videojuego entienda qué proyecto es y cuál es su estado actual.

## Información general

| Campo                        | Información                                                        |
| ---------------------------- | ------------------------------------------------------------------ |
| **Nombre del proyecto**      | Court Kings (provisional)                                          |
| **Nombre clave**             | Volleyball                                                         |
| **Versión del GDD**          | 0.1.0                                                              |
| **Estado del proyecto**      | Concepto                                                           |
| **Equipo**                   | Bryan Navarrete (diseño y código), Eduardo Gamboa (música y audio) |
| **Responsable del proyecto** | Bryan Navarrete                                                    |
| **Fecha de inicio**          | 26/11/2026                                                         |
| **Última actualización**     | 2026-11-30                                                         |
| **Repositorio**              | Pendiente (se define al crear el proyecto de Unity)                |

Responsables de QA y arte: pendiente.

## Identidad del videojuego

**Género principal:**  
[[01 - Géneros#Deportes|Deportes]]

**Subgéneros:**  
Ninguno por ahora. Ver [[02 - Subgéneros y Combinaciones]].

**Biblioteca de clasificación:** [[00 - Biblioteca de Clasificación]]

**Plataforma objetivo:**  
Principal: móviles (Android e iOS), con publicación en tiendas. Secundaria: PC, más adelante. Ver [[03 - Plataformas y Consolas]].

**Modo de juego:**  
[[05 - Modos de Juego#Competitivo|Competitivo]] por equipos, 2v2. Todos los modos son por parejas; cada jugador humano se acompaña de un compañero IA. Modos, en orden de implementación:
1. **Offline:** el jugador y su compañero IA contra un equipo de IA.
2. **Multijugador:** partidas contra un amigo; cada jugador con su compañero IA, cada quien desde su propio teléfono, por red. Ver [[05 - Modos de Juego#Multijugador en línea|Multijugador en línea]].
3. **Casual:** partidas por red contra personas de otros países, sin clasificación.
4. **Competitivo, llamado "Reyes de las Canchas":** partidas por red contra personas de otros países, con clasificación.
5. **Multijugador de 4 humanos (futuro):** cuatro humanos forman las dos parejas, sin importar el género de los personajes.

Multijugador es el primer modo de red que se construye, y sirve para probar la conexión y la sincronización antes de añadir desconocidos. El orden de Casual y Reyes de las Canchas, y sus reglas de clasificación, están pendientes de definir.

Fuera del alcance inicial (futuro): cambiar de personaje durante el partido, y escalar el juego a voleibol de sala 2v2 y a más variantes (formato y tamaño de equipo por definir).

**Perspectiva:**  
3D, [[04 - Perspectivas y Cámaras#Tercera persona|tercera persona]] con [[04 - Perspectivas y Cámaras#Cámara dinámica|cámara dinámica]] que sigue al personaje controlado. Pantalla horizontal.

**Clasificaciones y etiquetas adicionales:**  
[[06 - Clasificaciones y Etiquetas|Competitivo]], Offline, Multijugador, Casual, Reyes de las Canchas, +13.

**Tecnología principal:**  
Unity (URP), C#. Nuevo Input System (touch y teclado/mando).

## Elevator Pitch

> [!example] ¿Qué es?
> Describe el videojuego en **una o dos frases**. Debe explicar quién juega, qué hace y qué lo hace interesante.

**Respuesta:**  
Court Kings es un juego de voleibol de playa 3D, 2v2 y lo más fiel posible al deporte real, para móviles Android e iOS. Controlas a un jugador en tercera persona con un compañero IA, juegas contra la IA o retas a un amigo desde tu teléfono, y solo se vende lo cosmético: nadie gana por pagar.

## Estado actual

- [x] Concepto definido
- [ ] Alcance inicial definido
- [ ] Mecánica principal definida
- [ ] Prototipo funcional
- [ ] Vertical slice
- [ ] Producción
- [ ] Pruebas
- [ ] Versión final

## Criterio de éxito del proyecto

Sin fecha de entrega por ahora. Hitos, en orden:
1. **Núcleo:** set a 15 puntos con 2 de diferencia, jugable en móvil, jugador + compañero IA contra equipo IA, con las reglas aplicadas (puntos, saque, rotación, 3 toques, balón fuera).
2. **Multijugador:** un humano con su compañero IA contra un amigo con su compañero IA, cada uno en su teléfono.
3. **Casual y Reyes de las Canchas:** partidas por red contra jugadores de otros países, sin y con clasificación.
4. **Publicación:** cumplir los requisitos de Google Play y App Store y lanzar con cosméticos.
5. **Futuro:** Multijugador de 4 humanos, cambio de personaje durante el partido, voleibol de sala 2v2 y más variantes.

## Tareas pendientes de producción y cumplimiento

Hay que ejecutarlas antes de publicar. Pasarlas al [[04 - Backlog del Proyecto]].
- Clasificación por edad en Google Play (IARC) y App Store; objetivo: mantener +13.
- Política de privacidad y declaración de datos recogidos (cuentas, red).
- Configurar compras dentro de la app (cosméticos y pase de temporada) según las reglas de cada tienda.
- Cuentas de desarrollador de Google Play y App Store (coste y titular: pendiente).

## Riesgos

- **Tiendas:** un rechazo o una clasificación de edad superior a +13 por privacidad o compras obligaría a rediseñar.
- **Realismo contra rendimiento:** realismo en físicas, animaciones y reglas en "todos los dispositivos móviles" puede no caber en gama baja. Ver [[04 - Pilares de Diseño]].
- **Anuncios:** descartados (decidido 2026-12-02); el juego no tendrá anuncios.
- **Juego por red:** Multijugador, Casual y Reyes de las Canchas requieren servidor, emparejamiento y sincronización entre teléfonos; es el mayor riesgo técnico del proyecto.
- **Jugar contra desconocidos:** Casual y Reyes de las Canchas exponen a jugadores +13 a otros jugadores. Afectan la clasificación por edad, la privacidad, la moderación (nombres, comunicación) y requieren sistema anti-trampas y clasificación justa.


> **Navegación:** [[00 - Índice]] · ← [[00 - Índice]] · [[02 - Visión del Juego]] →
