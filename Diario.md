---
tags: [biblia/diario]
---
# 🗓️ Diario · Biblia

> [!abstract] Estado
> 📖 Versiones: 🟣 NTV base · 🟢 TLA · 🔵 RV1960 · 🟤 RV1909 · 🧠 126 versículos · 🎓 5 enseñanzas en 4 temas + La Palabra de Dios (674 capítulos) · 📚 530 relatos y parábolas · 📖 Biblias completas en `Fuentes/` · Índice: [[index_Biblia|Biblia]]

## 📅 2026-10-19

- 🏗️ Se creó la carpeta y se almacenó la RV1960 en `Fuentes/RV1960/`.
- 🟢 Lista de versículos para memorizar reconstruida en TLA, con emojis → [[Versículos para memorizar (TLA)]].
- 🔥 Serie G «Vivir en el Espíritu» (22 versículos) y su nota de enseñanza → [[Vivir en el Espíritu]].
- 📚 Relatos y parábolas organizados y enlazados a sus capítulos → [[Relatos del Antiguo Testamento]] · [[Relatos del Nuevo Testamento]] · [[Parábolas]].
- 🗂️ Carpeta reorganizada, [[Plan de memorización]] de 63 semanas, índices [[index_TLA|Índice TLA]] y [[index_RV1960|Índice RV1960]], y red de enlaces para el grafo.

## 📅 2026-10-22

- 🍇 Nueva enseñanza [[El fruto del Espíritu]]: los nueve aspectos con versículos TLA, una historia bíblica para cada uno y preguntas.
- 📖 20 capítulos TLA nuevos descargados (hay 309 en total).
- ✍️ La enseñanza se reescribió para leerse completa en la misma nota: cada versículo con su explicación y cada historia contada, con el pasaje desplegable.
- 🗂️ Enseñanzas organizadas por tema: cada tema tiene su carpeta y su nota principal. Primer tema: [[index_El Espíritu Santo|El Espíritu Santo]].
- 🔥 [[Vivir en el Espíritu]] reescrita en el mismo formato: siete pasos con versículos explicados, una historia por paso (huesos secos, Pentecostés, Nicodemo, Jesús en el desierto, Esteban, la iglesia que ora) y preguntas. 3 capítulos TLA nuevos (312 en total).
- 🖨️ Ajuste para exportar a PDF: se ve igual que en Obsidian, los títulos no quedan solos al final de la hoja, los diagramas salen completos y los pasajes desplegables se imprimen abiertos. Cada historia muestra su cita en el título.

- 🎁 Nueva enseñanza [[Los dones del Espíritu]] en el tema [[index_El Espíritu Santo|El Espíritu Santo]]: qué es un don, cinco claves, las listas de la Biblia, cinco grupos de dones con su historia, el contraste de Simón el mago, el amor de 1 Corintios 13, dones y fruto, cómo descubrir el don propio y los temas en que las iglesias no coinciden. 7 capítulos TLA nuevos (319 en total).

## 📅 2026-11-03

- 📚 Biblias completas en `Fuentes/`, importadas del repo [bible-data-es-spa](https://github.com/mrk214/bible-data-es-spa) con `importar_versiones.py`: 🟢 TLA (1189 capítulos, reemplaza los 319 bajados de BibleGateway y conserva los enlaces «Citado en»), 🟠 NVI, 🟣 NTV y 🟡 DHH (edición estándar 1994, con deuterocanónicos). Índices: [[index_TLA|Índice TLA]] · [[index_NVI|Índice NVI]] · [[index_NTV|Índice NTV]] · [[index_DHH|Índice DHH]].
- 🔵 RV1960 pasada al mismo formato (1189 notas por capítulo desde el repo) en lugar de las 66 notas por libro sacadas del PDF; el PDF se conserva. Índice: [[index_RV1960|Índice RV1960]].
- ⚠️ La PDT no existe en ese repo; pendiente buscar otra fuente.
- 🌐 Nota [[_Fuente externa · Beblia XML]]: el repo Beblia/Holy-Bible-XML-Format queda como fuente de consulta (31 versiones en español, incluida la PDT).
- 🔢 Detalle: en TLA y DHH la numeración alterna de versículos (p. ej. Salmos) se muestra entre paréntesis.

- 📖 Nuevo criterio de versiones para las enseñanzas: la base es la **NTV**, por su equilibrio. Se usa la **TLA** cuando hace falta más sencillez y la **RV1960** cuando hace falta el término clásico. Si ninguna sirve, se prueban otras versiones con el mismo objetivo: que una persona común entienda.
- ⚔️ Nuevo tema [[index_La guerra espiritual|La guerra espiritual]], con su primera enseñanza: 🛡️ [[La armadura de Dios]] (Efesios 6:10-18). Incluye cuatro claves, una tabla de piezas, siete secciones con versículos explicados, una historia por pieza (Pedro niega a Jesús, Zacarías 3, Felipe y el etíope, el horno de fuego, el criminal en la cruz, las tentaciones de Jesús, Pedro liberado), cómo ponérsela cada día, dos extremos que hay que evitar, preguntas y notas sobre las fuentes.
- 🛠️ Nueva herramienta `Herramientas/versiculos.py`: saca versículos y pasajes de cualquier versión local y rellena plantillas con marcadores `{{v}}`, `{{t}}` y `{{p}}`.
- 🗂️ Toda la bóveda tiene ahora una nota `index_<carpeta>.md` en cada carpeta. Los índices viejos se renombraron, por ejemplo [[index_Biblia|Biblia]], [[index_Enseñanzas|Enseñanzas]], los temas y `_Índice VER` → `index_VER`, y los enlaces se actualizaron. Lo mantiene `_Herramientas/indices.py`.
- 📜 Nuevo tema [[index_La Palabra de Dios|La Palabra de Dios]]: un orden de lectura en 8 pasos que cubre los 66 libros (Evangelios → Hechos → Cartas → Orígenes → Historia de Israel → Poesía y sabiduría en paralelo → Profetas → Apocalipsis), con cómo leer la Biblia y un índice por paso.
- 📖 Piloto **Marcos** completo: [[index_Marcos|resumen del libro]] (quién lo escribió, separando texto, tradición y debate; división; los 16 capítulos con su enseñanza y versículo clave) y 16 enseñanzas por capítulo (sección por sección, con cita, explicación, «en el día a día», preguntas, conexiones y notas).
- 🛠️ `versiculos.py`: nuevos marcadores `{{q}}` (cita y cinco versiones) y `{{c}}` (fila de versiones del capítulo). Plantillas en `Herramientas/Plantillas/`. `indices.py` ahora ordena con orden natural (Marcos 2 antes que Marcos 10).
- 📖 **Paso 1 (Evangelios) completo:** [[index_Juan|Juan]] (21), [[index_Mateo|Mateo]] (28) y [[index_Lucas|Lucas]] (24), cada uno con su resumen en el índice del libro (autoría separando texto / tradición / debate, para quién y por qué, división, los capítulos con su enseñanza y versículo clave) y una enseñanza por capítulo. En total, con Marcos, 89 capítulos. Los libros quedan enlazados en cadena Marcos → Juan → Mateo → Lucas.

## 📅 2026-11-04

- 🔥 **Paso 2 (Hechos) completo:** [[index_Hechos|Hechos]], resumen del libro (autoría con las secciones «nosotros», mapa de 1:8, Pedro y Pablo en paralelo, «¿narra o manda?») y 28 enseñanzas por capítulo. La serie lleva 117 capítulos.

## 📅 2026-11-06

- ✉️ **Paso 3, primera tanda (cartas prácticas) completa:** [[index_Santiago|Santiago]] · [[index_Filipenses|Filipenses]] · [[index_Efesios|Efesios]] · [[index_Colosenses|Colosenses]] · [[index_1 Juan|1 Juan]] · [[index_1 Pedro|1 Pedro]]. Cada carta con su resumen en el índice (autoría en tres niveles, para quién y por qué, división, capítulos con enseñanza y versículo clave) y una enseñanza por capítulo: 29 capítulos. La serie lleva 146. Efesios 6 remite a [[La armadura de Dios]] en lugar de repetirla.
- ✉️ **Paso 3 completo (segunda tanda, cartas de fondo):** [[index_Gálatas|Gálatas]] · [[index_Romanos|Romanos]] · [[index_1 Corintios|1 Corintios]] · [[index_2 Corintios|2 Corintios]] · [[index_1 Tesalonicenses|1 Tesalonicenses]] · [[index_2 Tesalonicenses|2 Tesalonicenses]] · [[index_1 Timoteo|1 Timoteo]] · [[index_2 Timoteo|2 Timoteo]] · [[index_Tito|Tito]] · [[index_Filemón|Filemón]] · [[index_Hebreos|Hebreos]] · [[index_2 Pedro|2 Pedro]] · [[index_2 Juan|2 Juan]] · [[index_3 Juan|3 Juan]] · [[index_Judas|Judas]]. 92 capítulos y 15 resúmenes. Romanos, 1-2 Corintios y Hebreos se repartieron entre varios agentes y sus resúmenes los escribí yo a partir de sus datos. **La serie lleva 238 capítulos: todo el Nuevo Testamento salvo Apocalipsis.**
- 🛠️ Correcciones: Hechos 18 ya no repite el mito de Corinto como «ciudad más inmoral» (esa fama era de la ciudad griega destruida en el 146 a. C.); 1 Pedro 1 enlaza a Profetas por 1:10-11; la fila del tema en [[index_Enseñanzas|Enseñanzas]] tenía barras dobles que rompían los enlaces.

## 📅 2026-11-06 (tarde)

- 🌍 **Paso 4, Génesis completo:** [[index_Génesis|Génesis]] con su resumen (autoría del Pentateuco en tres niveles, para quién y por qué frente a los relatos de Mesopotamia, las diez secciones *toledot*, hilos del libro, «Génesis, la ciencia y la historia») y 50 enseñanzas, escritas por 9 agentes en paralelo. Criterios propios: lecturas de la creación, Adán, el diluvio y las edades sin imponer ninguna; contexto del antiguo Oriente marcado como dato de estudiosos; «narrar no es aprobar»; la maldición de Canaán (9:25) y la marca de Caín explicadas contra su uso racista. **La serie lleva 288 capítulos.**

## 📅 2026-11-08

- ⛺ **Éxodo completo:** [[index_Éxodo|Éxodo]] con su resumen (autoría, «¿Quién es el SEÑOR?» como pregunta del libro, las siete partes, el arco de esclavos del faraón a pueblo de Dios, «Éxodo y la historia») y 40 enseñanzas. Esta vez con solo 5 agentes, a pedido del usuario. El nombre de Dios va a fondo en Éxodo 3; las plagas y el endurecimiento en Éxodo 7-9; los capítulos 35-40 remiten a 25-31 en lugar de repetir. **La serie lleva 328 capítulos.**
- 🐐 **Levítico completo:** [[index_Levítico|Levítico]] con su resumen (dónde empieza tras Éxodo 40, las cinco partes, Hebreos como llave, «¿Por qué los cristianos no cumplen todas estas leyes?») y 27 enseñanzas. Hecho con 3 agentes sobre una **cola compartida**: cada uno tomaba el siguiente capítulo libre, así ninguno quedaba esperando (9 capítulos cada uno). **La serie lleva 355 capítulos.**
- 🏜️ **Números completo:** [[index_Números|Números]] con su resumen (*Bemidbar*, «En el desierto»; las tres partes con el capítulo 14 como quiebre; textos difíciles; los números grandes) y 36 enseñanzas. 4 agentes en cola compartida (8-10 capítulos cada uno). **La serie lleva 391 capítulos.**
- 📜 **Deuteronomio completo y Paso 4 cerrado:** [[index_Deuteronomio|Deuteronomio]] con su resumen (*Devarim* / «segunda ley», autoría con Josías y la forma de tratado, las cinco partes, textos difíciles) y 34 enseñanzas, con 4 agentes en cola. El índice de [[index_Paso 4 - Orígenes|Orígenes]] lleva un cierre que cuenta el Pentateuco como una sola historia. **Paso 4: 187 capítulos. La serie lleva 425 capítulos.** Volví a generar las 34 notas para comprobar que coincidían con sus plantillas (un agente avisó de cambios en disco): todas idénticas.

## 📅 2026-11-09 (pausa)

- ⏸️ **Paso 5 · Historia de Israel en pausa**: 228 de 249 capítulos hechos. Completos Josué, Jueces, Rut, 1-2 Samuel, 1-2 Reyes, 1-2 Crónicas y Esdras, y sus resúmenes, salvo el de Esdras. Faltan Nehemías 3-13, Ester 1-10 y los resúmenes de Esdras, Nehemías y Ester.
- 🔁 Para retomar: `Herramientas/.trabajo_paso5/RETOMAR.md` (carpeta oculta con la cola, los briefs y los scripts).

## 📅 2026-11-12

- ✅ **Paso 5 · Historia de Israel completo**: los 12 libros (Josué a Ester) tienen su resumen y una enseñanza por capítulo, **249 capítulos**. La serie [[index_La Palabra de Dios|La Palabra de Dios]] suma ahora **674 capítulos** (todo el NT menos Apocalipsis, el Pentateuco y la historia de Israel).
- 🔍 Verificación: las 249 notas coinciden con sus plantillas, ninguna tiene marcas sin rellenar, todas tienen preguntas de reflexión y no hay enlaces rotos en Biblia.
- ➡️ Siguiente: [[index_Paso 6 - Poesía y sabiduría|Paso 6 · Poesía y sabiduría]] (Salmos).

## 🧭 Pendientes

- [ ] PDT: disponible en [[_Fuente externa · Beblia XML]]; falta decidir si se importa completa a `Fuentes/`.

- [ ] Nuevas enseñanzas en `Enseñanzas/`.
- [ ] Marcar cada semana el [[Plan de memorización]].
- [ ] Volver a exportar a PDF las notas de relatos.

## 📅 2026-11-11

- 📚 **Relatos y parábolas reconstruidos**: ya no son solo un índice. Cada una de las 143 historias (65 AT, 35 NT, 43 parábolas) tiene 🧭 contexto (personajes, lugar, momento), 📖 el pasaje completo citado en NTV (desplegado) y 💡 una reflexión en palabras sencillas → [[Relatos del Antiguo Testamento]] · [[Relatos del Nuevo Testamento]] · [[Parábolas]].
- 🛠️ Se generan con `Herramientas/relatos_build.py` a partir de `Herramientas/.trabajo_relatos/` (historias.json, prosa/<id>.md, BRIEF.md). Para corregir una historia: editar su `prosa/<id>.md` y volver a correr el script (sobrescribe los 3 documentos).
- ⚠️ Los PDF de relatos (octubre) quedaron desactualizados; los índices originales están en `.trabajo_relatos/respaldo_*.md`.
- ➕ **Ampliación a 216 historias** (65→92 AT, 35→68 NT, 43→56 parábolas): se agregaron 73 tras auditar lo que faltaba (Melquisedec, Agar, Jefté, Nabot, Daniel 1 y 10, Zacarías 3, Zacarías y Gabriel, Marta y María, la adúltera, Judas 9, etc.). El NT tiene ahora una sección «3. Las cartas». La lista vive en `Herramientas/.trabajo_relatos/historias.json`.
- 📖 **Auditoría completa de la NTV (2026-11-12)**: se leyó la NTV por tramos (todos los libros salvo Salmos, Proverbios, Eclesiastés, Cantares, Lamentaciones y Apocalipsis) y se encontraron 343 candidatas; tras unificar paralelos (Evangelios, Reyes/Crónicas) y descartar leyes/listas quedaron 314 nuevas. Total planeado: 530. **Redactadas y publicadas: 444** (AT 272, NT 116, parábolas 56); **quedan 86 sin redactar** (59 parábolas/imágenes de profetas y cartas, 21 de Hechos, 5 de cartas, 1 AT). Para completarlas: correr agentes con `Herramientas/.trabajo_relatos/BRIEF.md` y luego `python3 -I relatos_build.py --parcial`.
- ⚠️ Los documentos no muestran las historias sin prosa; `relatos_build.py --parcial` las omite. El de AT pesa ~2,3 MB.
- ✅ **Completadas las 530 historias** (2026-11-12): 4 fases con un agente cada una redactaron las 86 pendientes (parábolas de profetas y cartas, Hechos 5–25, pasajes de Pablo). AT 273, NT 142, parábolas 115. Los documentos se regeneran con `Herramientas/relatos_build.py`; la prosa está en `Herramientas/.trabajo_relatos/prosa/<id>.md`.

## 📅 2026-11-25

- 🔥 **Ampliada [[Vivir en el Espíritu]]** (ahora en 8 pasos, regenerada con `Herramientas/vivir_note.py`): se añadió la distinción entre *vivir* y *andar* en el Espíritu (*peripatéō* y *stoijéō* en Gálatas 5:16, 25), «orar en el Espíritu en todo momento» (Efesios 6:18; Judas 1:20-21) y el nuevo paso **7. 🧭 La guía diaria** (Salmo 143:10; Hechos 13:2-4; historia de Pablo camino a Macedonia en Hechos 16:6-10). Backlinks actualizados con `backlinks.py`.

## 📅 2026-11-27

- 🌾 **Nuevo tema [[index_El dar y la generosidad|El dar y la generosidad]]** con su primera enseñanza completa: **[[El diezmo]]** (generados con `versiculos.py` desde `Plantillas/Plantillas de El dar y la generosidad/`). Recorre toda la Biblia en 5 etapas (antes de la Ley con Abraham y Jacob, en la Ley de Moisés con sus tres propósitos comunitarios, en los profetas con Malaquías 3 y Amós 4 en contexto, en las enseñanzas de Jesús y en la iglesia del Nuevo Testamento con Hebreos 7, Hechos 4–5 y 2 Corintios 8–9), con historias completas desplegables, las dos posturas cristianas actuales explicadas con respeto y los dos extremos que evitar. Enlazada desde los capítulos de estudio relacionados; índices y backlinks actualizados.


## 📅 2026-11-27

- 🌾 **Nuevo tema [[index_El dar y la generosidad|El dar y la generosidad]]** y su primera enseñanza: **[[El diezmo]]** (plantillas en `Herramientas/Plantillas/Plantillas de El dar y la generosidad/`, generadas con `versiculos.py`). Recorre toda la Biblia en 5 etapas (antes de la Ley con Abraham y Jacob; en la Ley de Moisés con los levitas, el diezmo festivo y el diezmo trienal para pobres; en los profetas y Malaquías 3 en su contexto con Nehemías 13; en Jesús con Mateo 23, el fariseo y la viuda pobre; y en la iglesia del Nuevo Testamento con Hebreos 7, 1 Corintios 9 y 16, 2 Corintios 8–9 y Hechos 4–5), explica con respeto las dos posturas evangélicas actuales sobre el 10 % y advierte contra la manipulación y la tacañería. Enlazada desde las enseñanzas de Génesis 14, Levítico 27, Números 18, Deuteronomio 14, Nehemías 13, Mateo 23, 2 Corintios 9 y Hebreos 7; índices y backlinks regenerados.
