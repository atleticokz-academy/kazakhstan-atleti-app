# PROGRESO · nota de relevo

**Última actualización:** 2026-12-26 · **Por:** Claude Code

## 🎯 Objetivo actual
Mejoras de Marketing hechas con Codex: publicadas en `main` (2026-11-16). Marketing es interno: NO familias, matrículas ni CRM.

## ✅ Hecho
- Portada nueva publicada en `main` (dirección "B · Foto completa"; enlace «Primer acceso» oculto con `hidden` en `#cvfirst`).
- Chat (`index.html`, ~líneas 1776-1870):
  - Causa probable del fallo: `firestore.rules` no tenía reglas para `chats` ni `chatmsgs` (y solo Dirección podía leer `staff`, así que el resto veía «No hay más usuarios»).
  - Añadidas a `firestore.rules`: los bloques `match /chats` y `match /chatmsgs`, y la lectura de `staff` para todo el staff. **Hay que pegarlos a mano en la consola de Firebase** (Firestore → Reglas); no se publican solos.
  - Si leer el chat falla, la app lo reintenta sola (2 s, 4 s… hasta 1 min); antes se quedaba muerto hasta recargar.
  - Mis mensajes muestran 🕓 mientras se envían y ✓ cuando ya están en el servidor (`includeMetadataChanges`).
  - Mensajes indexados por conversación (`chatIndex`, se rehace en `chatPaint`); antes se recorría todo por cada chat.
  - Abrir un chat privado usa `set(...,{merge:true})` y ya no machaca el existente.
  - Si no se puede leer `staff`, la lista de personas sale de los perfiles y los chats.
- Probado en Chrome con una base de datos falsa (script `chattest.js` en la carpeta temporal): reintento, ✓/🕓, no leídos, lista de personas.

## 🔄 En curso
- Marketing (paquete de Codex `marketing.patch`, aplicado sin conflictos): objetivos con responsable y próxima revisión; campañas con responsable, presupuesto, gasto real, moneda y coste por inscrito; validaciones (el formulario no se cierra si hay datos malos); Stats compara solo con el mes anterior; etiquetas del Panel más claras. `cxForm` tiene un 6º argumento opcional `validate`.
- Probado: `node comprobar-marketing.cjs` de Codex pasa; prueba visual con datos inventados en ordenador y móvil (campaña antigua, gasto 0, 0 inscritos, validación de moneda).
- Corregido: en `firestore.rules` del repo, los bloques del chat estaban fuera del cierre del servicio (fallo mío con los saltos de línea CRLF). Las reglas de la consola no estaban afectadas.

## 📌 Cómo funcionan los tics
- Tics: ✓ gris = enviado · ✓✓ gris = recibido en un aparato · ✓✓ verde = leído (en grupos, cuando lo han recibido o leído todos). Se guardan en `chats/{id}.rec[correo] = {e, l}`, con la hora del propio mensaje. Funciones `chatRec`, `chatTick`, `chatSeenT`. El «no leído» ya se sincroniza entre aparatos.
- No hace falta tocar reglas: los miembros ya pueden actualizar su chat.

## 🎨 v53 (Claude, hilo de mejoras con Figma y Canva)
- Sistema visual en Figma: https://www.figma.com/design/HP4fMhBKNvVWXZPoJUfNRS
- Iconos de línea `icn(nombre,tamaño)` y `emptyState(icono,título,texto)`, definidos en `<head>` porque el primer render ocurre antes del script principal.
- Tarjeta de Marketing con `mkCounts().rrss` (ya no «Próxima fase").
- Bienvenida de 4 pasos (`#wl`), una vez por persona (`localStorage kz_wl1_<correo>`); se repite desde el perfil.
- Vídeos de bienvenida y post-partido en la carpeta del proyecto `videos/`: aún NO están en la app.

## 💰 v54 (Claude, hilo de la app): ahorro sin pagar
- **Datos en el aparato por defecto** (persistencia de Firestore, caché sin límite). Se borra al cerrar sesión; se puede desactivar en el perfil (ordenador compartido). `localStorage kz_offline = "0"` lo apaga.
- **Descarga solo lo que cambia** en `players`, `events`, `tasks`, `medical`: `kzSync(col, ok, ko)`. Cada escritura con `.set()` sin opciones añade `upd` (hora del servidor) automáticamente. Una vez por semana se descarga todo. **Borrar en esas colecciones: usar `kzDel(ruta)`** (deja `{_del:true}`), nunca `.delete()`, o los demás aparatos no se enteran.
- **Nadie pisa a nadie**: `DocumentReference.set()` está envuelto; si hay una versión anterior conocida, guarda con transacción solo lo que cambió esta persona (`kzMerge`). Las listas de objetos con `id` se mezclan por elemento. Si falla, guarda como antes.
- **Chat 7 días**: no se muestran ni se cargan mensajes de más de 7 días y se borran de la nube (regla nueva en `firestore.rules`).
- **Enlaces** (Drive, YouTube, Forms…) en eventos y tareas: campo `links:[{n,u}]`.
- **Copia completa** (perfil de Dirección): JSON + Excel con una hoja por apartado.
- Reglas: hay que pegar el `firestore.rules` del repo en Firebase (borrado de chat y marcas `_del`).

## ✅ v71 (rama `tareas-tablero-v71`, SIN publicar): tablero de tareas
- Referencia: vídeo «proceso de tareas interfaz» (Descargas). Coordinación › Semana › «Tareas del staff»: Por hacer / En curso / Hecho, por estado o por persona; se arrastra con ratón o manteniendo pulsado el dedo (230 ms).
- Código: bloque «v71 · TABLERO DE TAREAS» (`tk*`). Datos en `coord/tk` (sin cambiar reglas). Los acuerdos de reuniones salen como tarjetas y se guardan en su reunión.
- Coordinación y Dirección crean y mueven todo; el entrenador ve y mueve solo las suyas (límite en la app, no en las reglas). Médica, Marketing y las demás áreas no lo tienen: haría falta cambiar las reglas de Firebase.
- También sale en Pendiente para ti, avisos, perfil, buscador y resumen semanal.
- `tkMiasPend` va junto a `CX_KEYS` porque Inicio se dibuja antes. Las clases `.tkb`, `.tkc` y `.tkf` son de la biblioteca de ejercicios: no usarlas aquí. `render` espera mientras se arrastra o se escribe una tarea.
- Probado con datos inventados: 86/86 pantallas en seis tamaños, 4 idiomas, ratón, dedo simulado y teclado. Falta: iPhone/iPad reales.

## 👥 v70 (publicada en `main` el 2026-12-26): panel de personas
- Referencia: vídeo «usuarios interfaz» (Descargas). Una pastilla con las caras del equipo crece hasta ser un panel; el contenido se enfoca por orden y el botón pasa por «Guardando» y «Hecho» en verde.
- Componente `pn*` (bloque «v70 · PANEL DE PERSONAS»): `pnPill` (pastilla), `pnOpen`/`pnShut` (panel), `pnH` (cambio de altura), `pnStag` (enfoque), `pnMenu` (áreas de una persona). Usos: `acceso` (Usuarios y permisos), `chat` y `grupo`.
- El campo de accesos busca y, si el correo es nuevo, pide nombre y contraseña. Dirección ya no puede quitarse Dirección a sí misma; quitar un acceso y salir de un grupo piden una segunda pulsación.
- El menú del perfil es el mismo (`acctMenu`) en móvil, tablet y ordenador. Las ventanas normales se abren desde el punto pulsado.
- Probado con datos inventados: 84/84 pantallas en seis tamaños y los paneles en es/en/ru/kk. Falta: crear una cuenta real y verlo en iPhone/iPad.

## 🗂 v69 (publicada en `main` el 2026-12-26): archivos en abanico y versión tablet
- Referencia: vídeo «ARCHIVOS INTERFAZ» (Descargas). Tarjeta blanca con tres hojas apiladas que se abren al pasar el ratón y botón «···». En táctil se abre la que queda en el centro de la pantalla y «···» está siempre visible.
- Componente: `arcC` (tarjeta), `arcS` (hojas), `arcG` (rejilla), `arcMn` (menú «···», acciones en `ARC`), `arcPic`/`arcDoc` (dibujos por tipo). Está en Marketing (Contenido, Marca y día del calendario), Documentos de los jugadores (`jdFold` abre la carpeta), Sesiones tipo, Usar una plantilla, Exportar y Mi formación.
- Las hojas son dibujos: los archivos siguen en Yandex y no hay miniaturas reales.
- Tablet: `uiMode="tab"`, clase `body.tab`, `isTab()`; menú fijo a la izquierda y «Más» solo con las pantallas extra. Quien entra desde una tablet pasa una vez a esta versión (`kz_tab1`); se cambia en el menú de usuario o en la portada.
- De paso: las iniciales de jugadores sin foto no se veían (blanco sobre blanco) y la cabecera en ruso se salía 16 px a 1280.
- Probado con datos inventados: 84/84 pantallas en 744, 1024 y 1366 (tablet), 360 y 390 (móvil) y 1280 (ordenador), y en/ru/kk en las de archivos. Falta: iPad e iPhone reales.

## 📱 v68 (publicada en `main` el 2026-12-26): repaso del móvil
- Causa de «se van los botones» (reproducida en la v67): al cambiar de pestaña el contenido animado sobresalía por la derecha, la página se ensanchaba de 390 a 412 px y `#tabs` bajaba 48 px. Arreglo: `overflow-x:clip` en `html` y `body`. No quitarlo.
- Zoom: en móvil todos los campos van a 16 px (con menos, el iPhone amplía al escribir). `viewport-fit=cover` y zonas seguras.
- Barra de abajo sin deslizar: con más de 5 áreas, 4 fijas y «Más» (`tbMas`, `masOpen`, `MASX`). `tbMas` va junto a `tabMark` porque hace falta en el primer dibujado; si se mueve más abajo, la app no carga datos.
- `render` espera si hay un dedo en pantalla o la página se está deslizando, y conserva la posición (bloque «v68 · MÓVIL»).
- Coordinación y Residencia usan `nv2` (4 botones y subpantallas), también en ordenador.
- Probado con datos inventados: 8 usuarios, 390/360/1280 px, 4 idiomas, 84 comprobaciones. SIN probar en iPhone real.

## v65 (publicada en `main` el 2026-12-24)
- v66 (publicada en `main` el 2026-12-24): aspecto formal. Letra IBM Plex Sans, marino/gris, rojo solo para acciones y avisos, esquinas de 4-8 px, sin degradados. Los emojis del código se pintan como iconos de línea (`EMI`/`emT` al final de `index.html`); añadir ahí los nuevos. Marketing conserva su portada.
- v67 (publicada en `main` el 2026-12-25): buscador general (lupa de la cabecera o Cmd/Ctrl+K; `gs*`, respeta permisos, entiende cirílico y acentos), resumen semanal solo para Dirección (`#resumen`, `vResumen`) e informe trimestral en PDF de una hoja (`infPdf`; en la ficha 360 y en Evaluación). El «PDF para la familia» sigue aparte.
- **Una sola forma de elegir equipo:** fila fija `#tmrow` bajo la cabecera (`renderYears`, `tmCfg`, `tmSync`, `tmSet`). `tmAll` = «Todos», `year` = equipo; se guardan en `kz_tmall` y `kz_year`. `tmCfg()` decide por pantalla: null / one / all. Quitados los demás selectores (no añadir otros; los de los formularios se quedan).
- **Menú de dos niveles** `nv2` en Scouting (Campo, Captación, Análisis, Más) y Entrenamiento (`EQG`: Planificación, Partidos, Jugadores, Recursos).
- **Barra de abajo en móvil:** `applyMode` saca `#tabs` de la cabecera sticky y la cuelga de `<body>`. Causa probable de que desapareciera en iPhone; FALTA confirmarlo en un iPhone real.
- Probado con datos inventados a 360, 390 y 1280 px, en es/en/ru/kk, sin errores.

## v64 (publicada en `main` el 2026-12-24)
- La app es solo de High Performance 2012-2015, un equipo por año. En partidos internos (`propios`) solo salen HP12-HP15; un partido antiguo contra el filial conserva su rival al editarlo. Los partidos `filial` del calendario ya se descartaban (`calFrom`, `calMatches`) y no se borran de la web del calendario.

## 🌍 v63 (publicada en `main` el 2026-12-24)
- Mapa de Scouting = bola del mundo táctil: un dedo o ratón gira (con impulso), dos dedos o pellizco en trackpad acercan, botones + / − / centrar, flechas del teclado. La rueda normal sigue moviendo la página.
- `mpDraw` proyecta sobre esfera real (`mpLL`/`mpXY` = grados ↔ plano, `MPR` radio). Continentes `MPW` hechos a mano (aproximados), nombres `MPC` con `Intl.DisplayNames` y `MPKK` en kazajo.
- `mpCam.u` = la persona ha movido el mapa: los repintados no lo recolocan. Gestos en `mpG`, `mpMove`, `mpEnd`, `mpZoom`, `mpFly`.
- Probado con gestos simulados a 390/820/1280 px y 4 idiomas. SIN probar en un iPhone real.

## 🗓️ v62 (publicada en `main` el 2026-12-22)
- Reglas de `partes` y `jugdocs` publicadas en Firebase el 2026-12-22 (las activas son iguales a `firestore.rules`, con menos comentarios). Lectura comprobada con Dirección.
- Calendario visual en Inicio de todos y en Entrenamiento (`dvCal`), exportación `.ics` (`icsTxt`, archivo: no se actualiza solo), pasar lista (`vLista`), partidos y plan prepartido (`vPart`, `vPre`, en `e.pre`).
- Lesiones entrenador ↔ médico: `partes/{id}` (`parNuevo`, `parMed`, `parInfo`). El entrenador ve la lesión en sencillo, la fase y qué puede hacer; el informe completo, solo Médica y Dirección.
- Evaluación trimestral en `pf/ev_<gen>_<trimestre>` con PDF (`evPdf`). Documentos con caducidad: `jugdocs` (solo fechas y enlace, no archivos).
- Metodología y Tests físicos pasan a Coordinación. Área nueva `coordinacion` (se guarda siempre junto a `tecnico`); `coE()` decide quién edita. El límite entrenador/coordinador está en la app, no en las reglas.
- Scouting: mapa 3D en canvas (`mpDraw`, `mpModel`; un bloque = un jugador, altura = nivel), tarjetas (`scCards`), campo en perspectiva (`p3At`, `p3Svg`), menús (`dd`).
- Movimiento: `mvGo` (View Transitions; si tarda más de 140 ms cambia sin animar). Carga con escudo: `#spl`, `splOn`, `splOff`. Con «reducir movimiento» no se anima.
- Notificaciones: un dibujo por tipo (`NTY`) y un color por familia (`NFAM`: partidos y torneos, entrenamiento, médica, marketing, gestión). Rojo solo en lo urgente. Un tipo nuevo se añade en `NTY` y en `ntTipo`. Ahora también avisa de torneos.
- Probado con datos inventados: 8 tipos de usuario, móvil/820/1280 px, 4 idiomas. El PDF de evaluación se genera bien. SIN probar: iPhone real, entrada real con contraseña, `.ics` en un móvil, reglas con usuarios que no son Dirección.

## 🏠 v61 (publicada en `main` el 2026-12-22): «Mi día» y kazajo
- Inicio: `miDia()` = `miAgenda(d)` (hoy y mañana por horas) + `miPend()` (pendientes; usa `ntItems()`). Se repinta solo si cambia algo.
- Pantalla nueva `#ajustes` (solo Dirección): usuarios, permisos y copia. `genSummary()` está ahora en Generación.
- Kazajo (`kk`): el bloque final de `index.html` lo genera `node ../kazajo/unir.js`. NO editarlo a mano: corregir en `kazajo/unir.js` (lista C) o en `kk-N.json` y volver a ejecutarlo desde esta carpeta.
- Los textos nuevos deben llevar `{en,ru,kk}` en `I18N`. Fechas en kazajo: función propia (Chrome no las trae).
- Probado sin conexión a datos reales: 7 tipos de usuario, 15 pantallas y 68 pestañas en kazajo a 375 px. Falta: iPhone, PDF en kazajo y revisión de una persona nativa.

## 💾 v60 (publicada en `main` el 2026-12-22): copia completa y acceso
- Una sola copia (`exportJson`→`bkRun`, lista `CP_COLS`) desde Exportar y desde el perfil. Lee del servidor; si falla un área no crea archivo. JSON + Excel. Fuera: `chats`, `chatmsgs`, `formacion`, `publico`.
- Restaurar (`restoreJson`→`bkPut`): «Recuperar lo que falta» o «Sustituir por la copia». No restaura staff, perfiles, leido ni almsol; `log` y `almmov` solo añaden. Admite los dos formatos antiguos.
- Fecha de la última copia en `settings/copia`; aviso en Inicio (Dirección) a los 7 días. No es automática: hay que pulsar el botón.
- Acceso: «He olvidado mi contraseña» (`#cvforgot`) y errores reales (`authErr`). Los correos de Firebase no llegaron al buzón del club (@atleticodemadrid.com); a Gmail sí.
- Al crear colecciones nuevas, añadirlas a `CP_COLS`.

## 🔗 v59 (publicada en `main` de los dos repos el 2026-12-22): app y web unidas
- App → web: al guardar, `calPub()` copia los partidos a `publico/calendario` (sin logística, lista `CAL_PUB`); la web lo lee por REST sin clave (`leerDatos()`). Si falla, la web usa `data.json`.
- Calendario de Claude → `data.json` → app: `calUnir()` mezcla partido a partido; si cambió en los dos, vale la app. **Misma función en los dos repos: cambiar las dos.**
- El calendario de Claude NO recibe lo de la app. Sitio principal para poner partidos: la app.
- Orden al publicar: 1) pegar `firestore.rules` en Firebase (bloque nuevo `publico`), 2) subir los dos repos, 3) abrir la app con Dirección o Técnico.
- Prueba: `muestras/calendario-prueba/` (`sin-app.html` simula que la app no responde).

## ⚽ v58 (publicada en `main` el 2026-12-21): elegir partido como en la web del calendario
- Coordinación → Partidos → «+ Partido» abre `calMatch()`: país, club con buscador y escudo, año y letra del rival, campo o región, hora/fecha por confirmar, competición, resultado, equipación, árbitro, directo y nota. Torneo y vacaciones siguen con `calForm()`.
- `clubes.json` (países, clubes, regiones) sale de `kz-calendar`; si cambia, subir `C` en `sw.js`. Los escudos se leen de `kz-calendar/crests.json`.
- Los equipos B no salen en la app (`calFrom` los quita), pero se conservan.

## 🛠️ v57 (publicada en `main` el 2026-12-21): 3 fallos
- **Lista básica** `basicos/lista` (nombre, equipo, puesto, dorsal): Médica, Almacén y Marketing la reciben en `players` porque no pueden leer las fichas. La actualiza sola `basPush()` desde aparatos de Dirección, Scouting o Cuerpo técnico. **Hay que pegar `firestore.rules` en Firebase** (bloque `/basicos`) y que Dirección abra la app una vez.
- **Un solo calendario**: `trainingsOn()` une el horario de campos con las sesiones (`evs`). Si la hora no cuadra, sale en Choques. La sesión nueva coge hora y campo del horario.
- **Convocatoria**: `convSt()` marca a los no disponibles (sin diagnóstico) y pregunta antes de convocarlos.

## 🌐 v56 (2026-12-21): Marketing > Galería de fotos (globo)
- `galeria.html` = el globo, con 160 imágenes DIBUJADAS de ejemplo (sin fotos reales). `galOpen()` la abre en una capa `#galov` (fetch + srcdoc, para no pisar la caché de `index.html` en `sw.js`).
- Si se cambia `galeria.html`, subir el número en `fetch("galeria.html?v=2")`; si no, los móviles siguen viendo la antigua.
- `galeria.html` es pública en GitHub Pages: NO meter ahí fotos de menores. Las reales deben cargarse con sesión iniciada y autorización de imagen firmada.
- Atrás paso a paso: foto → cuadrícula → globo → Marketing. `kzBack()` en `galeria.html`; el gesto del móvil va por `galPush()` + `popstate` en `index.html`.
- Probado en navegador a 390x844 y 1280x800, en español y ruso. Falta iPhone real.

## 📱 v55 (publicada en `main` el 2026-12-21): interfaz móvil nueva
- Solo afecta a `body.mob`. Cabecera con «Atlético Kazakhstan» y pastilla de usuario (`#ubtn`); el panel es `acctMenu()` (`.um2`) con perfil, notificaciones, idioma, versión, manual y cerrar sesión. En móvil la campana y los idiomas ya no salen en la cabecera: el número de avisos va en la pastilla (`data-n`).
- Menú inferior deslizable con iconos de color (`.tc`, script justo después de `</header>`) y cuadro activo `#tabmark` (`tabMark()`, al final de `render()`).
- Corregido: las pestañas de Médica (`.cxseg`) ensanchaban la página en móvil.
- Probar sin datos reales: desde esta carpeta, `node ../herramientas/crear-app-prueba.js` y abrir `../muestras/app-prueba/index.html`.
- Probado a 390x844 y 375x667 en navegador, y cabecera de ordenador a 1280. Falta iPhone real y con sesión real.

## 💬 v52 (Claude, hilo de la app)
- En pantallas anchas, fuera de la pestaña Chat, el chat sale como barra lateral a la izquierda (`#chdock`, código «CHAT EN BARRA LATERAL»). Se pliega con ⟨; si no cabe, botón 💬 abajo a la izquierda que la abre por encima. En móvil no cambia nada.
- El botón rojo flotante («Informe de partido», apuntar rápido a un jugador visto en un partido) solo sale en las pantallas de Scouting.

## ⏭️ Siguiente
- Probar la portada y el chat en un móvil real.

## 🧠 Decisiones tomadas
- Desde v52 el `firestore.rules` del repo es el archivo COMPLETO (las 30 colecciones, incluido el bloque de chat). Se puede pegar entero en Firebase.
- Servidor local: Python no está instalado; se usa un mini servidor Node (`node serve.js <carpeta> 8765`).

## ⚠️ Problemas / dudas abiertas
- No sabemos qué reglas hay publicadas ahora en Firebase. Para comprobarlo: Perfil → «Comprobar conexión» → fila «Leer chat».
- Se cargan todos los mensajes de la historia; si un día hay miles, convendrá limitarlos (necesita un índice en Firebase).
