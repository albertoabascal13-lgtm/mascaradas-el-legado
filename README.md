# Mascaradas: El Legado

**Sigue la ronda de las mascaradas de invierno de Zamora antes de que El Olvido las apague.**

Juego de plataformas y acción en 2D sobre las mascaradas de invierno de la provincia de Zamora. Está escrito en HTML y Canvas puro, en un solo archivo y sin dependencias.

Esta es la versión 2.0, un remake completo del juego original: los gráficos, el combate, los niveles y la historia están rehechos desde cero.

![Pantalla de título](capturas/00-titulo.png)

## Jugar

- **En el navegador:** <https://albertoabascal13-lgtm.github.io/mascaradas-el-legado/>
- **En itch.io:** pendiente de publicar
- **En local:** descarga `index.html` y ábrelo con doble clic. No necesita servidor ni conexión a internet.

## De qué va

De San Esteban a Carnaval, en los pueblos de Zamora salen las máscaras: diablos, zangarrones, carochos, visparras, tafarrones. Recorren las calles, piden el aguinaldo y espantan lo malo del año. Pero este invierno los cencerros suenan menos: hay pueblos donde nadie se acuerda de sacar la careta. Los viejos lo llaman por su nombre: **El Olvido**.

Eres un mozo de Aliste en su primer año de máscara. Ponte la careta, cuélgate los cencerros, coge las tenazas y sigue la ronda por trece rincones de la provincia hasta la plaza de la catedral.

## La ronda

| # | Nivel | Jefe |
|---|---|---|
| 1 | Aliste | La Helada |
| 2 | El robledal | La Sombra |
| 3 | Sierra de la Culebra | El Lobo de la Culebra |
| 4 | Sanabria | La Campana de Lucerna |
| 5 | Tábara | La Cabeza Parlante |
| 6 | Pozuelo | El Ramo |
| 7 | El Scriptorium | La Bestia del Beato |
| 8 | Sayago | El Berrueco |
| 9 | Almeida | El Verraco |
| 10 | La plaza | El Diablo Mayor |
| 11 | El Cerro de la Ermita | La Falsa Madama |
| 12 | Las Aceñas | El Barquero |
| 13 | La Ciudad | El Olvido |

![El Cerro de la Ermita](capturas/11-cerro-de-la-ermita.png)

## Qué trae

- **13 niveles** inspirados en lugares reales de la provincia, cada uno con su mascarada, su ambiente sonoro y sus sustos.
- **13 jefes** sacados de leyendas y paisajes de Zamora, con fases y retrato propio.
- **Personajes con diálogo y retrato animado**, muchos redibujados a partir de fotografías de mascaradas reales: los Carochos, la Filandorra, el Birria y los danzantes, los Zangarrones de Sanzoles y de Montamarta, el Tafarrón, la Vaca Bayona, el Diablo de Ferreras y otros.
- **El legado:** lo que haces por cada pueblo decide quién acude contigo a la batalla final en la ciudad.
- **Un diario de 17 fichas** con la historia real de cada tradición, y una pantalla de **fuentes** con los trabajos en que se basa cada una.
- **13 pliegos de cordel** escondidos, uno por nivel.
- **Tres cinemáticas** hechas con el propio motor del juego.
- **Luz de lumbre** en los niveles de noche: las hogueras proyectan la sombra de los personajes, les iluminan el lado que mira al fuego y dan brillo a las llamas. La tecla **V** la activa y la desactiva.
- Combate con tres armas (tenazas, palo de vejigas y ceniza), remates, golpes arriba y abajo, rodada y la **cencerrada** con el brío lleno.
- **Tres rondas de dificultad** con nombres del folklore: Filandón, Obisparra y Antruejo.
- Guardado automático en cada hoguera, y un **código de partida** para llevarla a otro navegador o aparato.
- Teclado, mando y botones táctiles. Teclas reasignables y opciones de temblor, destellos, volumen por canal, tamaño de botones y escala de pantalla.

## Controles

| | Teclado | Mando | Móvil |
|---|---|---|---|
| Moverse | ← → (o A D) | Stick o cruceta | ◀ ▶ |
| Saltar | Espacio | A | ⤒ |
| Golpear · hablar · usar | J (o Z) | X | ✠ |
| Mirar o golpear arriba | ↑ (o W) | Arriba | ▲ |
| Agacharse | ↓ (o S) | Abajo | ▼ |
| Rodar | K (o X, Mayús) | B, LB o RB | ⟳ |
| Cambiar arma | L (o Q) | Y | ⇄ |
| Cencerrada | I (o C, E) | LT o RT | 🔔 |
| Pausa | P o Esc | Start | ⏸ |
| Sonido | M | Select | 🔔 |
| Pantalla completa | F | | ⛶ |
| Luz de lumbre | V | | |

Todas las teclas se pueden cambiar en **Opciones → Cómo se juega → Cambiar las teclas**. Con mando, pulsa cualquier botón una vez al empezar para que el navegador lo detecte.

Golpea junto a los personajes, los letreros y las hogueras para usarlos. Las hogueras curan y guardan la partida.

## Capturas

| | | |
|---|---|---|
| ![Aliste](capturas/01-aliste.png) | ![El robledal](capturas/02-robledal.png) | ![Sierra de la Culebra](capturas/03-sierra-de-la-culebra.png) |
| ![Sanabria](capturas/04-sanabria.png) | ![Tábara](capturas/05-tabara.png) | ![Pozuelo](capturas/06-pozuelo.png) |
| ![El Scriptorium](capturas/07-scriptorium.png) | ![Sayago](capturas/08-sayago.png) | ![Almeida](capturas/09-almeida.png) |
| ![La plaza](capturas/10-la-plaza.png) | ![Las Aceñas](capturas/12-acenas.png) | ![La Ciudad](capturas/13-la-ciudad.png) |

La portada para tiendas está en [`portada-630x500.png`](portada-630x500.png).

## Cómo está hecho

Un único `index.html` de unos 600 KB con todo dentro: motor, gráficos, textos, música y las dos tipografías incrustadas. No usa librerías, ni compilación, ni peticiones de red.

- **Gráficos:** Canvas 2D a 480×270, escalado con pixelado nítido. Todo se dibuja con código; no hay ni una imagen externa.
- **Luz:** capa de oscuridad con lumbres recortadas, sombras proyectadas desde cada hoguera, bordes iluminados calculados desde la silueta de cada personaje y brillo a media resolución.
- **Sonido:** Web Audio API. La música y los efectos se generan en el momento con osciladores, filtros y ruido; no hay archivos de audio.
- **Guardado:** `localStorage`, con partida, récords, pliegos, ajustes y teclas.
- **Mando:** Gamepad API, con disposición estándar y navegación de los menús.

## Créditos y fuentes

Idea, historia y dirección: **alberto_hdez13** (Alberto Hernández Valle), autor de *Leyendas de Zamora* y, con Eduardo Cabrero, de *50 Lugares Mágicos de Zamora*. Desarrollado con ayuda de Claude (Anthropic).

Juego de ficción: personajes, escenarios y leyendas están adaptados con libertad. Dentro del juego, en **Fuentes y agradecimientos**, se citan los trabajos y reportajes en que se basa cada mascarada.

Las tipografías incrustadas son [Pirata One](https://fonts.google.com/specimen/Pirata+One) y [Spectral](https://fonts.google.com/specimen/Spectral), ambas bajo SIL Open Font License 1.1.

## Licencia

© 2026 Alberto Hernández Valle (alberto_hdez13). Todos los derechos reservados.

El juego es gratuito para jugarlo, pero el código, los gráficos, los textos y la música no se pueden copiar, modificar ni redistribuir sin permiso del autor.
