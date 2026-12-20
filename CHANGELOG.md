# Changelog

Registro de versiones de ListGenerator. La versión se muestra en el header de la app (junto al nombre) y vive en `frontend/src/app/version.ts`.

Convención: empezamos en **0.1**; el decimal sube de 1 en 1 con cada tanda de cambios (0.1 → 0.2 → 0.3 … → 0.10 → 0.11 …), sin saltar nunca a 1.0 hasta que se decida explícitamente.

## 0.65 — 2026-12-20

- Mis Listas: reorganizadas las tarjetas para que los botones no se salgan del marco. La fecha de última edición pasa arriba a la derecha (frente al nombre del juego, formato corto `dd/MM/yy · HH:mm`, con la fecha completa al pasar el ratón) y el pie queda solo para los botones.
- "Cargar / Editar" es ahora la acción principal (rellena y más ancha); "Duplicar" y "Eliminar" quedan como secundarias.
- En tarjetas estrechas (mínimo de la rejilla, móvil) "Cargar / Editar" ocupa una fila entera y "Duplicar"/"Eliminar" se reparten la de abajo a partes iguales (container query sobre la propia tarjeta).

## 0.64 — 2026-12-20

- Mis Listas: nuevo botón "Duplicar" en cada lista guardada. Crea al momento una copia completa (battalias, comandantes y unidades) llamada "Nombre (copia)" —o "(copia 2)", "(copia 3)"... si ya existe— que aparece la primera de la rejilla y se puede cargar y editar por separado.

## 0.63 — 2026-10-16

- Nuevo `start.sh` en la raíz: instala dependencias si faltan, regenera el catálogo (`build:static`) y arranca el frontend (`./start.sh`; `./start.sh --data-only` solo regenera los datos).

- Regla especial "Primer Fuego" renombrada a "Primer Disparo" en español (Pike & Shotte: Suecos/Alemanes, Mosquetes Destacados, Partida de Asalto...).
- Francia: Mosqueteros Comandados ahora también pueden ser Pequeña (−8), además de Grande (+8, máx. 1).
- Nota: Grande/Pequeña para Piqueros y Mosqueteros Franceses, Tercios Españoles y Mosqueteros Veteranos Españoles ya estaban en la 0.62; en local hay que regenerar el catálogo (`npm run build:static` en `backend/`) para verlos.

## 0.62 — 2026-10-16

- Pike & Shotte (todas las facciones): las opciones Grande/Pequeña ahora también cambian los atributos, según el reglamento ("Unit Size"): Grande = +1 Disparo (solo si tiene armas a distancia), +2 Cuerpo a Cuerpo, +1 Aguante; Pequeña = -1 / -2 / -1. Antes solo cambiaban los puntos. Se calcula automáticamente a partir del perfil de cada unidad (`applySizeStats` en `thirtyYearsWar.ts`).
- Ejército Francés: nuevas opciones por analogía con Imperial/Sajón. Grande (+6) en toda la infantería combinada (Guardia Veterana, Guardia de Piqueros y Mosqueteros, Piqueros y Mosqueteros Franceses) y en Guardia de Piqueros y Piqueros Mercenarios; Élite (4+) +6 (máx. 1) en Piqueros y Mosqueteros Franceses y Piqueros Mercenarios; Alabardas +2 (máx. 1) en Piqueros Mercenarios; Pequeña (-8) en todos los mosqueteros (Guardia, Veteranos, Mercenarios); Grande (+8, máx. 1) en Mosqueteros Comandados; nueva unidad Galloper Gun (21 pts, máx. 1 por battalia).
- Ejército Español: Grande (+6) en todos los tercios (Élite, Veteranos, Españoles) y en Piqueros Españoles/Mercenarios; Élite (4+) +6 (máx. 1) en Tercios Veteranos, Tercios Españoles y ambos tipos de piqueros; Alabardas +2 (máx. 1) en ambos piqueros; Pequeña (-8) en todos los mosqueteros (Élite, Veteranos, Mercenarios); nueva unidad Galloper Gun (21 pts, máx. 1 por battalia).
- Imperial y Sueco: se revisaron contra el reglamento y ya tenían todas las opciones del libro (Grande, Pequeña, Élite, Tenaz, Alabardas, Guardia, Escoceses, Petardo, Vida de Wallenstein...).

## 0.61 — 2026-10-16

- Editor de datos: las opciones de cada unidad pasan a una sola línea compacta (descripción, Δ puntos, máx. por ejército, máx. por battalia, valores propios y borrar) con cabecera común, en vez de un bloque grande por opción.
- Las restricciones más comunes (máximo por ejército / por battalia) se editan ahora con campos numéricos en unidades y opciones. El JSON queda solo como "Otras restricciones" plegado en cada unidad (proporciones, grupos...); las claves que no se editan se conservan al guardar.

## 0.60 — 2026-10-16

- Mi Lista: cada battalia/brigada (y "Sin asignar") se puede minimizar/expandir con su flecha (con resumen de nº de unidades y puntos en la cabecera), más botones "Minimizar todo / Expandir todo".
- Mi Lista: las battalias/brigadas se pueden reordenar con las flechas ▲▼ de su cabecera (el orden se respeta en el PDF).
- Mi Lista: selección múltiple de unidades (casilla en cada fila y en la cabecera para marcar todas) con barra para moverlas juntas a una battalia/brigada o a "Sin asignar"; arrastrar una fila marcada arrastra todas las marcadas.
- Mi Lista: las unidades y comandantes se arrastran desde cualquier punto de la fila (no solo desde el icono). En táctil hace falta una pulsación larga breve para no confundirlo con el scroll.
- Ahora se puede guardar la lista aunque queden unidades sin asignar (exportar a PDF sigue exigiéndolo).
- Nueva sección "Datos" (visible con sesión iniciada): editor de datos maestros de todos los ejércitos de todos los juegos (comandantes, unidades, opciones y restricciones). Las ediciones se guardan en Firestore (colección `catalogOverrides`, una versión completa por facción e idioma), se aplican solo a ejércitos NUEVOS (las listas guardadas llevan su propia copia de las unidades) y se pueden restaurar al original. Requiere publicar el `firestore.rules` actualizado.
- Exportar PDF rediseñado: tipografía más pequeña y sobria, membrete con puntos, bloque de cada battalia/brigada con barra granate, mando y subtotal de puntos; tablas con líneas finas. Cada battalia/brigada se mantiene entera en una página (salta a la siguiente si no cabe) y solo se divide si es más larga que una página.
- Pike & Shotte: Mosqueteros de Élite Españoles con Disparo 3 (antes 2).
- Pike & Shotte: el General en Jefe cuenta como líder de la battalia en la que se coloque (ya no avisa de "falta líder" y no caben dos líderes juntos).

## 0.59 — 2026-10-03

- "Mis Listas" vuelve a un estilo sobrio, coherente con el resto de la app (pergamino, bordes y acentos estándar); se conserva el marco interior doble de las tarjetas. Eliminados el tablero oscuro, la cinta, el sello de lacre, las rotaciones y la animación de la 0.58.
- Modal de guardar lista: el botón decía "Exportar"; ahora dice "Guardar" (o "Actualizar" si se está editando una lista ya guardada).
- Portada: tarjetas de juego algo más grandes (contenedor de 960px a 1120px; 1240px se probó y era demasiado).

## 0.58 — 2026-10-03

- "Mis Listas", rediseño intensificado ("mesa de guerra"): la página pasa a un tablero oscuro de cuero/tinta con título grabado en Cinzel (mayúsculas, espaciado, filete dorado con rombo) sobre el que se reparten "despachos" de pergamino con marco doble, sombra profunda y animación de reparto escalonada al entrar (respeta `prefers-reduced-motion`).
- Cada despacho: cinta con el nombre del juego colgando del borde (cola de golondrina, color por juego), reglamento como sello de tinta rotado, y un sello de lacre con los puntos totales cuyo anillo muestra el % del límite usado (rojo vivo si se supera). Botón "Cargar" relleno con el color del juego; "Eliminar" discreto.
- Buscador, estados vacíos, botones y modal de borrado adaptados al nuevo estilo.
- Versión anterior (0.57) guardada en el tag de git `v0.57`; para volver: `git checkout v0.57 -- frontend/src/app/features/my-lists`.

## 0.57 — 2026-10-02

- "Mis Listas": quitado el logo del juego en cada tarjeta (quedaba raro); solo se muestra el nombre del juego en texto.
- Logo de la portada: el `clamp()` anterior solo tenía en cuenta el ancho de ventana (18vw), así que en portátiles normales (pantalla ancha pero no muy alta) el logo salía enorme (~245px) y el paso 1 (elegir juego) quedaba fuera de la vista sin hacer scroll. Ahora el tamaño también se limita por alto de ventana (`min(14vw, 18vh)`), así se queda compacto en pantallas bajas y puede crecer más en pantallas altas y estrechas (móvil vertical).

## 0.56 — 2026-10-02

- Rediseño a fondo de "Mis Listas": la tabla plana de 8 columnas (con scroll horizontal en móvil) se sustituye por una rejilla de tarjetas tipo "legajo de campaña", una por lista guardada. Cada tarjeta lleva una cinta de color por juego (bronce para Pike & Shotte, azul casaca para Black Powder, verde bosque para French Indian War), el nombre de la lista en tipografía de cabecera (Cinzel), una pastilla con el reglamento y una barra de progreso de puntos (en rojo si se supera el límite).
- Buscador por nombre/facción/juego/conflicto/reglamento, que solo aparece cuando hay más de 3 listas guardadas (para no añadir ruido si hay pocas).
- El `confirm()` nativo del navegador al eliminar una lista se sustituye por un modal propio, coherente con el resto de la app.
- Estado vacío mejorado: si no hay listas guardadas, se ofrece un enlace directo para crear la primera; si el buscador no encuentra nada, se ofrece quitar el filtro.
- Corregido: la página no centraba su contenido ni tenía márgenes laterales en pantallas anchas (solo tenía un `max-width` sin `margin:auto` ni `padding`); y el enlace "volver" y el botón de "iniciar sesión" se renderizaban sin estilo porque reusaban nombres de clase definidos únicamente en otro componente (los estilos de Angular no se heredan entre componentes). Ambos corregidos.
- Los mapas de logos/iconos de juego y facción (antes duplicados dentro de `home.ts`) se extraen a un módulo compartido `core/game-assets.ts`, reutilizado también desde "Mis Listas".

## 0.55 — 2026-10-02

- Logo de la portada más grande: altura con `clamp(170px, 18vw, 280px)` en vez de un fijo de 150px, así crece con el ancho de pantalla (hasta 280px en escritorio) sin quedar nunca más pequeño que antes en móvil. Assets `logo-hero.png`/`@2x` regenerados a mayor resolución (350x350 / 700x700) para que no se pixele al verse más grande.

## 0.54 — 2026-10-02

- Logo de la portada (`frontend/public/img/logo-hero.png`/`@2x`) sustituido por el nuevo sello circular ilustrado que aportó el usuario (los 3 soldados con las hojas de ejército y el rótulo "Army List Generator"). La imagen original traía un fondo "a cuadros" simulando transparencia pero en realidad eran píxeles sólidos sin canal alfa; se limpió con flood-fill desde las esquinas para dejarlo con transparencia real antes de integrarlo.

## 0.53 — 2026-10-02

- Orden por defecto de las unidades en "Mi Lista": ahora se insertan ordenadas por coste (mayor arriba, menor abajo) en vez de por categoría/Aguante. El reordenado manual por arrastre sigue funcionando igual una vez añadidas.
- "Mis Listas": la tabla ahora muestra también Juego, Conflicto y Reglamento de cada lista guardada (antes solo Facción), para poder identificarlas bien cuando hay varios reglamentos por nación. Las listas guardadas antes de este cambio muestran un guion en esas columnas nuevas.
- Al guardar una lista nueva, el nombre por defecto pasa a ser "{Facción} {fecha dd-mm-aaaa}" (p.ej. "Francia 02-10-2026") en vez de solo el nombre de la facción; el usuario puede seguir renombrándola como quiera.

## 0.52 — 2026-07-16

- Logo de French Indian War (`img/FIWLogo.png`): recentrado dentro de su lienzo 1200x800 (estaba desplazado hacia arriba, con mucho más margen vacío debajo que encima).
- Logo de Black Powder (`img/BPlogo.png`): el texto en script dorado "Black Powder" ampliado un 20% para que se lea mejor a tamaño pequeño (poca definición antes), manteniendo el mismo centro y sin invadir la ilustración del arcabuz de debajo.

## 0.51 — 2026-07-16

- Iconos de las pestañas del catálogo (Mando/Infantería/Caballería/Artillería) sustituidos por las siluetas que aportó el usuario (`img/official.png`, `infantry.png`, `cavalry.png`, `artillery.png`), en vez de los iconos "pixel art" dibujados a mano anteriores. Se aplican como `mask-image` (no `<img>`) para que su color siga el mismo estado que el texto del botón (marrón apagado en reposo, granate al pasar el ratón, crema sobre fondo granate cuando la pestaña está activa).

## 0.50 — 2026-07-15

- Primera tanda de la revisión/rediseño general pedida por el usuario (alcance: todo el programa, prioridad "belleza/pulido visual", modularización y eficiencia según margen):
  - Eliminados los componentes `faction-list`/`game-list`/`conflict-list` (confirmados como código muerto: no están en `app.routes.ts` desde que el selector unificado de `home` los sustituyó).
  - Extraída una capa de tokens de diseño (`styles.scss`): colores, radios de borde y sombras que antes estaban repetidos como literales hexadecimales sueltos en `header.scss`/`home.scss`/`faction-detail.scss`/`my-lists.scss` ahora viven en variables CSS (`--color-*`, `--radius-*`, `--shadow-*`, `--transition-*`). Mismos valores de siempre (no cambia la identidad pergamino/militar), pero centralizados.
  - Pulido visual: foco de teclado visible (`:focus-visible`), scrollbar a juego con el tema, sombra de reposo sutil en tarjetas/paneles, estado "pulsado" en los botones principales (añadir unidad, exportar PDF, guardar lista), cabecera con un ligero degradado en vez de un negro plano.
  - Dividido `backend/src/db/data/napoleonicWarsCustom.ts` (3145 líneas, el fichero más grande del proyecto) en `backend/src/db/data/napoleonic/{shared,british,french,prussian,austrian,russian,index}.ts`, uno por nación. Mismo contenido exacto, verificado regenerando el catálogo estático y comparándolo byte a byte contra la versión anterior (sin diferencias).

## 0.49 — 2026-07-15

- Corregida la terminología en Epic Pike & Shotte: "Corazas" → "Coraceros" (Ejércitos Imperial, Sueco, Francés y Español).

## 0.48 — 2026-07-15

- Bandera de Austria (Guerras Napoleónicas) sustituida por el arte que aportó el usuario (`img/factions/NAP/austria.png`, escudo imperial con águila bicéfala sobre franjas negro/dorado), reescalada a 400x267 para mantener el mismo tamaño que el resto de banderas.

## 0.47 — 2026-07-15

- Facciones reordenadas por importancia histórica en su conflicto:
  - Guerras Napoleónicas: Francia, Gran Bretaña, Rusia, Prusia, Austria, Portugal (antes: Portugal, Gran Bretaña, Francia, Prusia, Austria, Rusia).
  - Guerra de los Treinta Años (Epic Pike & Shotte) y Guerra Franco-India ya estaban en este orden (Imperial/Sueco/Francés/Español e Ingleses/Franceses); sin cambios.

## 0.46 — 2026-07-15

- Normalizados los tamaños de los iconos de facción por categoría: los 4 escudos de Epic Pike & Shotte ya estaban a 500x500; las 7 banderas de Black Powder Napoleónicas y las 2 de French Indian War se han igualado a 400x267.
- `nap-austria.png` era el único icono napoleónico con forma de escudo (400x400, cuadrado) en vez de bandera rectangular como sus 6 hermanos: se ha recompuesto (águila bicéfala recortada sobre fondo dorado a pantalla completa, mismo estilo que Rusia/Prusia) para que coincida en tamaño y formato.
- `fiw-british.png` y `fiw-french.png` se han reescalado de su resolución original (1599x1066 y 1152x768, misma proporción 3:2) a 400x267 para unificar peso y tamaño de archivo con el resto de banderas.

## 0.45 — 2026-07-15

- Austria y Prusia (Black Powder) reciben su reglamento "Clash of Eagles", ya disponible junto a sus Reglas Personalizadas.
  - Austria: 12 unidades (Infantería de Línea, Grenz, Jäger, Granadero; Dragones, Chevauleger, Húsares, Ulanos, Coraceros; Artillería de Brigada/Posición/Caballería) y comandantes 0/25/50. El libro distingue estadísticas "Standard"/"Large" para varias unidades (no solo puntos); se ha simplificado usando una sola línea de estadísticas por unidad más las opciones universales Pequeña/Grande, a ajustar si hace falta más adelante.
  - Prusia (solo aportó la 27ª División a la campaña): 10 unidades (Mosquetero, Fusilero, Jäger, Mosquetero/Fusilero de la Guardia; Dragones, Húsares; Artillería a Pie/Caballo/Pesada) y comandantes 0/25/50.
  - En ambas, igual que en Francia y Rusia, se han dejado fuera las unidades muy pequeñas o de nicho para mantener el catálogo manejable.
- Con esto, las 4 naciones acordadas (Francia, Austria, Prusia, Rusia) ya tienen su roster de "Clash of Eagles" completo. Queda pendiente que el usuario aporte los datos de "Waterloo" (Gran Bretaña, Francia, Prusia, Austria), cuyo hueco ya está preparado en el selector ("Próximamente").

## 0.44 — 2026-07-15

- Francia (Black Powder) recibe su reglamento "Clash of Eagles", ya disponible junto a sus Reglas Personalizadas (habilitado el hueco que estaba "Próximamente"): 28 unidades (línea, ligera, granaderos/voltigeurs combinados, Vieja/Media/Joven Guardia, contingentes extranjeros bajo mando francés: Portugueses/Españoles, Rheinbund, Legión del Vístula, Ulanos Polacos, Cazadores de Wurtemberg, Chevauleger Bávaro; caballería de línea y de la Guardia; artillería de línea y de la Guardia) y 5 niveles de comandante (0/25/50 estándar + 35/60 para el Comandante Divisional de la Guardia). Se dejan fuera, a petición del usuario, las unidades muy pequeñas o de nicho (Dragones Desmontados, Marines/Ingenieros de la Guardia, Velites, Mamelucos, Gendarmes d'Elite, Guardias de Honor Italianos, artillería regimental).

## 0.43 — 2026-07-15

- Rusia (Black Powder) sustituida por completo: su roster (comandantes, infantería, caballería, artillería) ahora viene del suplemento oficial "A Clash of Eagles" en vez del "Manual del General". Excluidos del catálogo, a petición del usuario: Partisans y Mounted Jager. Granadero y Granadero Combinado se mantienen como dos unidades distintas.
- Nuevo: una misma nación puede tener varios reglamentos seleccionables. Esquema ampliado (`group_code`, `ruleset_name_en/es`, `available`) para que el Paso 3 del selector muestre una única tarjeta por nación y el Paso 4 liste todos sus reglamentos disponibles.
- Preparado el hueco para Francia/Prusia/Austria: junto a sus "Reglas Personalizadas" ya existentes, aparecen ya (deshabilitadas, "Próximamente") las variantes "Clash of Eagles" (pendientes de rellenar, un ejército a la vez) y "Waterloo" (pendiente de que el usuario aporte los datos). Gran Bretaña solo tendrá Waterloo (el libro de Rusia no cubre su ejército); Rusia solo tiene Clash of Eagles (sustituye del todo a la personalizada anterior).

## 0.42 — 2026-07-15

- Actualizados los escudos de las 4 facciones de Epic Pike & Shotte (Imperial, Sueco, Francés, Español) con el nuevo arte de más detalle que pasó el usuario.

## 0.41 — 2026-07-15

- Rehecho el paso de reglamento tras el feedback de que la etiqueta dentro de la tarjeta de facción quedaba descuadrada: ahora, al elegir facción, aparece un nuevo paso 4 "Elige el reglamento" debajo (mismo patrón visual que los pasos 1-3), con la opción de reglamento de esa facción para confirmar antes de entrar al generador de listas.
- Las tarjetas de facción del paso 3 vuelven a ser limpias, sin ninguna etiqueta dentro.
- Epic Pike & Shotte: el paso 4 dice "Reglamento Oficial Pike & Shotte" para Sueco/Imperial (en vez del genérico "Reglamento Oficial").
- French Indian War sigue sin este paso: al elegir facción se entra directo al generador, como antes.

## 0.40 — 2026-07-15

- Quitado el checkbox "Incluir facciones personalizadas": ahora se muestran siempre todas las facciones de un conflicto, cada una con una etiqueta ("Reglamento Oficial" / "Reglas Personalizadas") que indica de qué lista viene.
- Epic Pike & Shotte: Ejército Sueco e Imperial quedan marcados como Reglamento Oficial; Ejército Español y Francés como Reglas Personalizadas (antes los 4 estaban marcados como oficiales solo para que el checkbox no los ocultara).
- Black Powder (Guerras Napoleónicas): quitados los 5 andamiajes "oficiales" vacíos (Francia Imperial, Gran Bretaña, Prusia, Austria, Rusia) que no tenían comandantes ni unidades y duplicaban a su versión con reglas personalizadas ya cargada — ahora cada nación aparece una sola vez, con Reglas Personalizadas. Portugal se mantiene visible con su andamiaje vacío (todavía no hay reglas personalizadas para ella).
- French Indian War no lleva esta etiqueta: cada facción solo tiene una lista, así que no aporta información nueva.

## 0.39 — 2026-07-08

- Iconos de la barra de pestañas del catálogo rehechos en "pixel art" (rejilla 16x16, varios colores fijos tipo insignia): bicornio con escarapela para Mando, mosquete para Infantería, cabeza de caballo para Caballería y cañón sobre rueda para Artillería. Sustituyen a los iconos de línea simples de la versión anterior.

## 0.38 — 2026-07-08

- Iconos en la barra de pestañas del catálogo: una estrella para Mando, una bota para Infantería, una herradura para Caballería y un cañón para Artillería, a la izquierda del nombre de cada pestaña.

## 0.37 — 2026-07-08

- La columna "Puntos" también se centra ahora (antes iba alineada a la derecha), tanto en la tabla de "Mi Lista" como en la exportación a PDF, para quedar en línea con el resto de columnas numéricas.

## 0.36 — 2026-07-08

- Corregido el desalineado de "Aguante" en las fichas de "Unidades Disponibles": la rejilla de estadísticas solo tenía 5 columnas definidas para los 7 datos que ya mostraba (Movimiento, Armamento, Alcance, CaC, Disparo, Moral, Aguante), así que Aguante se salía a una segunda fila descuadrada. Ahora tiene 7 columnas y todo queda en línea.
- Nuevo icono en la pestaña del navegador: el emblema de mosquetes cruzados y bicornio (el mismo de la portada), en vez del icono por defecto de Angular.
- "Unidades Disponibles" ahora tiene una barra de pestañas fija (Mando/Infantería/Caballería/Artillería) en la parte de arriba del panel: cualquier categoría se alcanza con un clic, sin tener que hacer scroll hasta abajo primero. Sustituye al desplegable nativo anterior.
- Fichas de unidad más compactas: menos relleno y márgenes en cada tarjeta, para que quepan más unidades en pantalla sin necesidad de scroll.

## 0.35 — 2026-07-08

- Tabla de "Mi Lista" menos apretada: Movimiento, Peanas, CaC, Disparo, Moral y Aguante ahora centrados, y "Cuerpo a Cuerpo" se abrevia a "CaC" (Hand-to-Hand a "H2H" en inglés) para ganar espacio.
- Añadido el alcance de las armas (en pulgadas) a todas las unidades con disparo de los 3 juegos, con las tablas que pasó el usuario: Pistolas/armas arrojadizas 6", Mosquetes de ánima lisa 18", Mosquetes de ánima rayada 24", Artillería a caballo/ligera 36", Artillería a pie 48" (común); y para Epic Pike & Shotte: Pistolas/arrojadizas 6", Carabinas 12", Mosquetes/Chispas/Arcos 18", Artillería Ligera 24", Media 36", Pesada y de Asedio 48". Nueva columna "Alcance" junto al Armamento, también afectada por el botón de recortar distancias.
- Unidades sin disparo (picas, espadachines, caballería solo cuerpo a cuerpo) se quedan sin alcance de arma, como corresponde.

## 0.34 — 2026-07-08 (rama `feature/firebase-lists`)

- Añadido el alcance de movimiento (en pulgadas) a todas las unidades y comandantes de los 3 juegos (French Indian War, Epic Pike & Shotte y Black Powder Napoleónicas), con la tabla de valores que pasó el usuario: 12"/18"/12" (Infantería/Caballería/Artillería) y 36"/48" (Comandante a pie/a caballo) en general, con una tabla propia y más granular para Epic Pike & Shotte (Infantería 6", Caballería 9", Caballería Ligera 12", artillería según su tipo de 0" a 6", Comandantes 18"/27"). Cuando la tabla original no aclaraba si un comandante genérico iba a pie o a caballo, se ha asumido a caballo (a pie en el caso del Oficial de French Indian War) — fácil de corregir si no es correcto.
- Nuevo botón "Recortar distancias (1/3)" justo debajo de la barra de puntos/exportar: alterna entre el movimiento original y un recorte de un tercio (2/3, redondeando hacia arriba). Afecta a la columna "Movimiento" de "Mi Lista", a las fichas del catálogo y a la exportación a PDF.
- El alcance de las armas todavía no se ha añadido (pendiente de que el usuario pase esos datos).

## 0.33 — 2026-07-08 (rama `feature/firebase-lists`)

- Añadidas fechas a los conflictos (igual que en Guerra Franco-India): "Guerra de los Treinta Años (1618–1648)" y "Guerras Napoleónicas (1803–1815)".
- Las facciones de "Epic Pike & Shotte" (Español, Imperial, Francés y Sueco) son ahora todas oficiales: las 4 aparecen por defecto sin necesidad de activar "Incluir facciones personalizadas".

## 0.32 — 2026-07-08 (rama `feature/firebase-lists`)

- Nombre de la app cambiado de "List Generator" a "Army List Generator" (cabecera, pestaña del navegador, pie del PDF exportado).
- Retirado de momento el juego "Pike & Shotte" (versión llana, sin Epic) del catálogo. Los datos no se han borrado, solo se ha quitado del listado.
- Rusia tiene ahora también una entrada oficial (andamiaje vacío) en Guerras Napoleónicas, igual que el resto de naciones: aparece en la lista aunque no se active "Incluir facciones personalizadas", y ese botón lleva a la versión con reglas completas cuando el checkbox está activo.
- Prueba: color distinto (bronce/dorado) para las tarjetas de facción en la página principal, para diferenciarlas del resto.

## 0.31 — 2026-07-08 (rama `feature/firebase-lists`)

- El idioma ya no ocupa su propia fila (que sumaba altura a la cabecera): ahora se superpone en la esquina superior derecha, a la misma altura que el borde de arriba del banner, sin dejar hueco extra por encima. En móvil se mantiene como fila propia para no pisar el texto de la marca.

## 0.30 — 2026-07-08 (rama `feature/firebase-lists`)

- Cabecera: fondo cambiado de marrón a un gris casi negro, márgenes arriba/abajo del banner reducidos al mínimo, y la fila de idioma bajada un poco (ya no pegada al borde superior). Añadida la etiqueta "Idioma" junto a las banderas.

## 0.29 — 2026-07-08 (rama `feature/firebase-lists`)

- Reducida la fila de idioma de la cabecera (menos padding, banderas más pequeñas) y algo menos de aire en la fila principal: se veía demasiado grande.

## 0.28 — 2026-07-08 (rama `feature/firebase-lists`)

- Cabecera reorganizada en un único marco: fila fina arriba a la derecha solo con el idioma, y fila principal en grid de 3 columnas (marca a la izquierda, banner realmente centrado, botones de cuenta a la derecha) en vez de flexbox de space-between.
- "Mis Listas", "Iniciar sesión" y "Cerrar sesión" comparten ahora exactamente el mismo tamaño de botón (mismo padding/alto/tipografía), antes no coincidían.

## 0.27 — 2026-07-08 (rama `feature/firebase-lists`)

- Rediseñada la cabecera en 2 franjas: una tira fina superior de "utilidad" (idioma a la izquierda, "Mis Listas" + sesión a la derecha) separada de la barra principal (marca + banner ilustrado), en vez de intentar meter todo en una sola fila. "Mis Listas" ahora tiene tratamiento de botón sólido para destacar más.
- Arreglada "Mis Listas": la tabla usaba una fila de CSS grid independiente por fila, así que la cabecera y los datos podían desalinearse según el contenido (los botones de Cargar/Eliminar). Ahora es una tabla HTML real, con columnas siempre alineadas.

## 0.26 — 2026-07-08 (rama `feature/firebase-lists`)

- Arreglado "Mis Listas" al no cargar nada: la consulta a Firestore combinaba `where` + `orderBy` sobre campos distintos, lo que exige un índice compuesto que un proyecto nuevo no tiene creado. Se ordena ahora en el propio código en vez de pedírselo a Firestore.
- `frontend/src/environments/firebase-config.ts` reescrito con la configuración real del proyecto (`army-list-generator`), con la estructura correcta (exports) en vez del snippet en bruto de la consola de Firebase.
- `package.json` fijado en las versiones compatibles conocidas (`@angular/build` en línea con el resto de Angular 22, `jspdf`/`jspdf-autotable` en el par verificado) tras varias idas y vueltas con `npm audit fix --force`.

## 0.25 — 2026-07-08 (rama `feature/firebase-lists`)

- Añadido inicio de sesión con Google (Firebase Authentication) y guardado/carga/edición/borrado de listas (Firebase Firestore). Se puede seguir navegando y construyendo listas sin iniciar sesión; solo guardar requiere sesión (aviso visible en la pantalla de facción cuando no has iniciado sesión).
- Nuevo botón "Guardar lista" junto a "Exportar a PDF" en la pantalla de facción (mismo bloqueo que el PDF si quedan unidades sin asignar a battalia/brigada). Guardar una lista ya guardada la actualiza en vez de duplicarla.
- Nueva página "Mis Listas" (enlace en la cabecera): lista tus listas guardadas con puntos/facción/fecha, y permite cargarlas para seguir editándolas o eliminarlas.
- Reglas de seguridad de Firestore (`firestore.rules`) para que cada usuario solo pueda leer/editar/borrar sus propias listas.
- Requiere configuración manual de un proyecto de Firebase (no se puede hacer desde aquí): ver `FIREBASE_SETUP.md` en la raíz del repo para los pasos completos. Hasta que se complete esa configuración, la app funciona igual que antes pero sin guardado.
- Este trabajo vive en la rama `feature/firebase-lists`, no en `main`. `main` sigue en la versión 0.24 (con etiqueta `v0.24`) para poder volver atrás sin más que cambiar de rama si esto no convence.

## 0.24 — 2026-07-08

- Arreglado que en móvil las facciones de Black Powder (forzadas a una sola fila en escritorio) se amontonaran unas encima de otras: por debajo de 640px de ancho vuelven a repartirse en varias filas, igual que el resto de conflictos.
- Arreglado el arrastre de unidades/comandantes entre brigadas en móvil: antes cualquier toque sobre la fila se interpretaba como un intento de arrastre y bloqueaba el scroll normal. Ahora el arrastre solo se activa tocando el icono "⠿" (drag handle), así el resto de la fila deja pasar el scroll táctil con normalidad.

## 0.23 — 2026-07-08

- Facciones de Black Powder ahora siempre en una sola fila (antes se repartían en dos según el ancho), tanto con 5 facciones oficiales como con las 6 que aparecen al incluir personalizadas.

## 0.22 — 2026-07-08

- French Indian War ahora usa "Brigada" en vez de "Battalia" para su unidad de mando (igual que Black Powder).

## 0.21 — 2026-07-08

- French Indian War: primer contenido jugable. Guerra Franco-India cargada como conflicto único (el juego lo selecciona solo, sin pedírselo al usuario) con dos facciones independientes, Ingleses y Franceses, cada una con las 10 unidades de la tabla aportada (Infantería Regular/Ligera/de Élite, Milicia, Colonos, Hombres de Frontera, Partida de Guerra India, Caballería Regular, Milicia a Caballo, Artillería) y un Oficial genérico (Valor de Mando 8, 0 puntos) para poder liderar la fuerza.
- Este juego no tiene "varias battalias": se crea una única automáticamente y las unidades añadidas van directas ahí, sin que haga falta crearla ni seleccionarla a mano (solo aplica a French Indian War).
- Ampliado el selector de tamaño de unidad: ahora una unidad puede cambiar también sus estadísticas de combate (peanas, C. a C., Disparo, Aguante) al elegir un tamaño más pequeño, no solo los puntos (hasta ahora solo cambiaban los puntos, como en Black Powder). Se ve reflejado en el catálogo, en "Mi Lista" y en el PDF exportado. Añadido también un tercer tamaño "Mediana" para unidades con tres variantes.
- Iconos de facción para Ingleses/Franceses de French Indian War añadidos al selector.

- Logo principal recortado en origen (eliminado el margen transparente sobrante, sobre todo abajo) y fijado en la pantalla de inicio por altura (150px) en vez de por ancho, para que ocupe menos espacio vertical.
- Reducido el hueco entre el logo y la frase "Elige tu juego, conflicto y facción..." y compactados los espaciados de toda la pantalla de selección (pasos, tarjetas de conflicto/facción, iconos de facción, checkbox de reglas personalizadas) para que la pantalla completa quepa mejor en 1080p.

## 0.19 — 2026-07-08

- Banner de escritorio recortado por arriba y por abajo (se pierde algo de las banderas y sombreros de las puntas) en vez de escalado entero: vuelve a la altura anterior (100px) pero mucho más ancho (724px, aspect-ratio ~7.24:1), con look "cinemático" alargado. La cabecera recupera su altura anterior en escritorio.

## 0.18 — 2026-07-08

- Reprocesado el logo con la nueva versión de fondo transparente subida por el usuario (confirmado a nivel de canal alfa: esquinas totalmente transparentes, solo el emblema opaco).
- Logos de cada juego (Pike & Shotte, Epic P&S, Black Powder, French Indian War) regenerados a mayor resolución (900×600 → 1200×800) para que no se vean borrosos en pantallas de alta densidad (Retina/HiDPI).

## 0.17 — 2026-07-08

- Banner de escritorio ensanchado de 420px a 760px (se veía muy vacío en pantallas de ordenador). Al mantener el aspect-ratio real de la imagen, también crece de alto (100px → 180px), así que la cabecera es algo más alta en escritorio. Añadido un escalón intermedio (420px) entre 640-900px de ancho de ventana para no pasar bruscamente del banner grande al de móvil.
- El banner de móvil ahora usa la imagen específica para móvil que subió el usuario (`banner-mobile.png`, recorte propio, no solo el banner de escritorio reducido).

## 0.16 — 2026-07-08

- El logo subido por el usuario (mosquete cruzado + bicornio + laurel + "Army List Generator") sustituye al texto "List Generator" en el centro de la página principal. Se mantiene el `<h1>` semánticamente (con `alt` para accesibilidad/SEO), pero visualmente ahora es la imagen; se quitó la línea decorativa que acompañaba al texto porque el propio logo ya hace ese papel.


## 0.15 — 2026-07-08

- Revertido el zoom al pasar el ratón por los logos de juego (`.game-card:hover .game-logo { transform: scale(...) }`): recortaba/distorsionaba visualmente el logo. Se mantiene el efecto de elevación + sombra de la tarjeta, que no toca la imagen.
- Banner de cabecera colocado: se recortaron los márgenes negros de la ilustración subida por el usuario y se generó en dos tamaños (420×100px escritorio, 300×71px móvil, con versión @2x para pantallas retina), centrado entre el nombre de la app y el selector de idioma.
- Selector de idioma: ahora son dos banderas (España/Reino Unido) en vez de botones de texto "ES"/"EN" — ocupan menos espacio. Mantienen accesibilidad vía `title`/`aria-label`.


## 0.14 — 2026-07-08

- Donde una unidad puede ser Pequeña o Grande, ahora es un selector excluyente (Normal / Pequeña / Grande) en vez de dos checkboxes sueltos: ya no se pueden marcar las dos tallas a la vez. Se aplica automáticamente a cualquier unidad de cualquier ejército/conflicto que tenga esas opciones (se detectan por código, no hace falta configurarlo unidad a unidad). El resto de opciones de la unidad se siguen mostrando como checkboxes normales debajo.

## 0.13 — 2026-07-08

- Arreglado el build ("Could not resolve img/bg-parchment.jpg"): el fondo de hoja envejecida se referenciaba desde `styles.scss` con una ruta que solo existe en los assets ya copiados (`public/img/...`), pero el bundler de Angular resuelve los `url()` de las hojas de estilo globales contra archivos reales en disco relativos al propio `.scss`. Corregido apuntando a la ruta real (`../public/img/bg-parchment.jpg`) para que el build lo encuentre, lo procese y lo sirva bien tanto en local como en GitHub Pages.

## 0.12 — 2026-07-08

- Restaurado el ejército Español de la Guerra de los 30 Años (se había quitado por un malentendido: la petición era sobre España en Black Powder, no en Pike & Shotte).
- Fondo de la app: se sustituye el degradado + ruido SVG sintético por la textura de hoja envejecida real subida por el usuario (`FONDO_HOJA.jpg`), con un ligero tinte encima para mantener el contraste del texto uniforme.
- "List Generator" se escribe ahora separado (antes "ListGenerator") en el título de la cabecera, en la pestaña del navegador (antes decía literalmente "Frontend", sin corregir) y en el pie del PDF exportado.
- Cabecera: reservado un hueco fijo para un futuro banner, centrado entre el nombre de la app y el selector de idioma. Tamaños objetivo de las imágenes (cuando se suban): **480×48px** en escritorio, **320×48px** en móvil (con `flex-wrap`, el banner pasa a su propia fila debajo de marca/idioma en pantallas ≤640px). De momento el hueco está vacío (sin imagen todavía) para no romper el build de producción con una referencia a un archivo inexistente.

## 0.11 — 2026-07-08

- Lavado de cara visual con un aire más histórico: tipografía Cinzel (títulos, estilo "placa/inscripción") + EB Garamond (texto, tipo de imprenta clásico de los siglos XVI-XIX), y un fondo de página tipo papel envejecido (manchas suaves + grano fino, generado con CSS/SVG, sin imágenes externas). Cambio sobrio: misma paleta de colores de siempre, solo se eleva la tipografía y la textura de fondo.
- Añadidas las opciones de reglas nacionales de Black Powder Napoleónicas para las 4 facciones personalizadas con roster completo (Francia, Prusia, Austria, Gran Bretaña), aplicadas unidad por unidad según su categoría (infantería/caballería/artillería) o, cuando así se indicó, a unidades concretas (p.ej. "Tenaces" solo en Vieja y Media Guardia francesas, o las opciones de artillería solo en la Real/KGL británica). Se excluyen automáticamente las opciones que serían redundantes (p.ej. no se ofrece "Élite" a una unidad que ya es Élite de base, ni "Poco Fiables" a una que ya lo es). No se han modelado los rasgos de comandante (p.ej. "Inspirador" francés) porque el modelo de datos actual no soporta opciones sobre comandantes.



## 0.10 — 2026-07-08

- Arreglado: el Valor de Mando del líder aparecía duplicado en el PDF (el nombre del comandante ya lo incluía como texto, y encima se añadía otra vez en la cabecera). Ahora el nombre no lleva el número de Valor de Mando; se muestra una sola vez, en el campo dedicado.
- No se puede añadir más de un líder de brigada/battalia a la misma brigada/battalia, sea cual sea su tarifa de Valor de Mando (antes solo se comprobaba un código concreto, así que las 3 tarifas de Black Powder —códigos distintos— se colaban como si fueran comandantes diferentes). Se ha introducido un campo `role` en los comandantes (`army_general` / `battalia_leader`) para que esta y otras restricciones futuras no dependan de códigos concretos.
- Reaplicada la bandera de Suecia (30 años) con la imagen actualizada por el usuario.
- Rusia ya tiene bandera propia, y su nombre ya no lleva el sufijo "(Reglas Personalizadas)" (se llama simplemente "Rusia" / "Russia", igual que el resto de facciones).
- Eliminado (de momento) el ejército Español de la Guerra de los 30 Años.
- Al añadir una unidad, se inserta automáticamente en su posición ordenada por defecto dentro de "Mi Lista": primero por tipo (Infantería, luego Caballería, luego Artillería — los comandantes ya iban aparte, por encima), y dentro de cada tipo por Aguante ascendente. El reordenado manual por arrastre sigue funcionando con normalidad después de añadir.
- Nuevo aviso: si una battalia/brigada tiene unidades pero no tiene ningún líder asignado, se muestra un mensaje pidiendo que se le añada uno.

## 0.9 — 2026-07-08

- Arrastrar unidades y comandantes ahora funciona agarrando cualquier punto de la fila, no solo el icono ⠿.
- No se puede exportar a PDF mientras queden unidades sin asignar a una Battalia/Brigada (botón deshabilitado con explicación al pasar el ratón).
- Rediseño de la cabecera del PDF: se quita la caja de color y el borde grueso de la barra de cada Battalia/Brigada (ahora solo texto + una línea fina de separación, más sobrio), se añade el Valor de Mando junto al nombre del comandante, se usa una tipografía serif en toda la hoja para un aire más "manual militar/documento formal", y se reajustan los anchos de columna para que las cabeceras (Unidad, Tipo, Peanas, Armamento, CaC, Disparo, Moral, Aguante, Reglas Especiales, Puntos) quepan en una sola línea — "Cuerpo a Cuerpo" pasa a abreviarse como "CaC" en el PDF.
- La agrupación de unidades ya no se llama "Battalia" en Black Powder: se llama "Brigada" (en Pike & Shotte/Guerra de los 30 Años se mantiene "Battalia", que es el término histórico correcto para esa época). El término se adapta automáticamente según el juego.
- Selector de facciones: cuando una nación tiene versión oficial (vacía) y versión personalizada (Francia, Gran Bretaña, Prusia, Austria), ya no aparecen dos botones casi iguales. Aparece un único botón con el nombre/escudo oficial; si "Incluir facciones personalizadas" está activado, el click lleva directo a las reglas personalizadas, y si no hay personalizada disponible, lleva a la oficial. Rusia (que no tiene versión oficial) se sigue mostrando como su propia entrada.

## 0.8 — 2026-07-08

- Nuevo botón "Exportar a PDF" en la pantalla de construcción de listas. Pide un nombre para la lista (se usa como título del documento y como nombre del archivo descargado) y genera un PDF con una tabla por Battalia (Unidad, Tipo, Peanas, Armamento, Cuerpo a Cuerpo, Disparo, Moral, Aguante, Reglas Especiales, Puntos), con un estilo visual (colores, tipografía) inspirado en la hoja de referencia aportada por el usuario y coherente con la paleta ya usada en la app.
- A petición del usuario, la cabecera del PDF no incluye "Army Commander" ni "Command Rating": en su lugar muestra la Facción y el total de puntos (usado / límite).
- Nueva dependencia: `jspdf` (v2.x) + `jspdf-autotable` (generación de PDF 100% en el navegador, sin backend). Se fija `jspdf` en la rama 2.x porque `jspdf-autotable@3.8.4` todavía exige esa versión como peer dependency (jsPDF 3 daba error ERESOLVE). Hace falta ejecutar `npm install` una vez en `frontend/` para descargarlas antes de compilar.

## 0.7 — 2026-07-08

- Quitada (de momento) la facción oficial "España" de Guerras Napoleónicas.
- Añadidas 5 facciones personalizadas de Black Powder Napoleónicas (Gran Bretaña, Francia, Prusia, Austria y Rusia), con roster completo de unidades (armamento, C.C., Disparo, Moral, Resistencia, reglas especiales, puntos), niveles de comandante (Valor de Mando) y opción universal de tamaño Pequeña/Grande por unidad. Se seleccionan junto a las oficiales activando "Incluir facciones personalizadas".
- Rusia se añade solo como facción personalizada (no existe versión oficial) y de momento no tiene escudo — pendiente de que se suba una imagen.
- Alcance reducido conscientemente en esta tanda (se puede ampliar más adelante): no se han incluido los catálogos de mejoras "a la carta" por categoría (Élite/Fiables/Tenaces...), ni rasgos de comandante como "Inspirador" (el modelo de datos actual no soporta opciones a nivel de ejército ni de comandante), ni un número de peanas por unidad (el documento fuente no lo especifica). También se han descartado del roster de Prusia y Austria unas líneas de opciones que mencionaban "artillería real y KGL" (terminología exclusivamente británica), por parecer un error de copiado del bloque de Gran Bretaña en el documento original.
- Cambio de esquema de datos: `bases` pasa a ser opcional en `UnitStatsSeed` (antes era obligatorio), para no inventar números de peanas donde la fuente no los da.

## 0.6 — 2026-07-08

- Arreglado: los textos (i18n) no aparecían en GitHub Pages. El loader de Transloco pedía `/i18n/es.json` con barra inicial, que en una subruta de GitHub Pages se resuelve contra la raíz del dominio en vez de la carpeta del repo. Cambiado a ruta relativa, igual que ya se hizo con los datos del catálogo.

## 0.5 — 2026-07-08

- Escudos nuevos para Guerra de los 30 Años (Imperio, Suecia, Francia, España), sustituyendo los SVG dibujados a mano por las imágenes subidas por el usuario.
- Nuevo conflicto "Guerras Napoleónicas" dentro de Black Powder, con 6 facciones (Francia Imperial, Gran Bretaña, Prusia, Portugal, España, Austria) y sus escudos — de momento sin comandantes ni unidades, a la espera de las tablas de referencia.

## 0.4 — 2026-07-08

- Nuevo juego "French Indian War" (Guerras Franco-Indias) en el selector, como placeholder vacío (igual que Black Powder y Pike & Shotte normal), con el logo aportado por el usuario. Aún sin conflictos ni facciones cargadas.

## 0.3 — 2026-07-08

- El límite de puntos ahora se hace respetar de verdad: no se puede añadir una unidad ni un comandante si su coste supera los puntos restantes (botón deshabilitado, con motivo explicado en el tooltip).
- Francia y España pasan a ser facciones personalizadas (`is_official: false`); el checkbox "Incluir facciones personalizadas" del selector ahora viene activado por defecto para que se vean desde el principio.
- Separado "Pike & Shotte" en dos juegos distintos: **Epic Pike & Shotte** (con todo el contenido actual: Imperio, Suecia, Francia, España) y **Pike & Shotte** normal (placeholder vacío, a la espera de contenido a escala estándar). El selector de juego ahora muestra 3 opciones, con el logo Epic aportado por el usuario.

## 0.2 — 2026-07-08

- Selector Juego → Conflicto → Facción unificado en una sola página (antes eran 3 páginas separadas), con un diseño tipo "línea de tiempo" numerada: cada paso se resuelve inline y se colapsa a un resumen con opción de "Cambiar", revelando el siguiente paso debajo.
- Retoque visual general (fondo con degradado sutil, tarjetas y espaciados más cuidados) para una sensación más profesional y menos vacía.
- Simplificado el rutado: ya no existen páginas intermedias para conflicto/facción; cualquier enlace antiguo redirige al selector.

## 0.1 — 2026-07-08

Estado inicial versionado de la app:

- Pike & Shotte → Guerra de los Treinta Años, con Ejércitos Imperial, Sueco, Francés y Español completos (comandantes, unidades, opciones y restricciones).
- Generador de listas: battalias con drag-and-drop, límite de puntos configurable, validaciones con motivo explicado (máximos por ejército, ratios, no superar en número, etc.).
- Catálogo servido como JSON estático (sin backend en vivo), desplegado en GitHub Pages vía GitHub Actions.
- Selector de facciones con checkbox "Incluir facciones personalizadas".
- i18n ES/EN completo con Transloco.
