# 🛠️ Cómo usar las herramientas

Scripts que generan y mantienen el contenido de la carpeta `Biblia/`. Se ejecutan desde esta carpeta con `python3 -I`.

| Archivo | Qué hace |
|---|---|
| `fetch.py <refs.txt> <salida.json>` | Descarga pasajes sueltos en TLA desde BibleGateway. `refs.txt` lleva citas separadas por `\|`. |
| `chapters.py "<carpeta Fuentes/TLA>" refs.txt refs_espiritu.txt` | Descarga los capítulos completos TLA de todas las citas de `relatos.py` y de los archivos de citas. Omite los que ya existen. |
| `relatos.py` | Datos de los relatos y parábolas (sección, título, cita, nota). Editar aquí para añadir relatos. |
| `relnote.py ..` | Regenera las tres notas de `Relatos y parábolas/` a partir de `relatos.py`. |
| `nav.py "../Fuentes/TLA"` | Ajusta la navegación anterior/siguiente de los capítulos para enlazar solo a los que existen (evita nodos fantasma en el grafo). Ejecutar después de `chapters.py`. |
| `importar_versiones.py <data/es___spa___spa> ../Fuentes [TLA NVI NTV DHH RV1960]` | Genera las Biblias completas (una nota por capítulo + `index_<VER>`) desde los JSON del repo [bible-data-es-spa](https://github.com/mrk214/bible-data-es-spa). Primero clonar el repo fuera de la bóveda: `git clone --depth 1 https://github.com/mrk214/bible-data-es-spa`. Borra y regenera las notas de capítulo; después correr `backlinks.py ..`. |
| `importar_beblia.py <archivo.xml> ../Fuentes <VER> [--modernizar]` | Genera una Biblia completa desde un XML del repo [Beblia](https://github.com/Beblia/Holy-Bible-XML-Format), con el mismo formato que las demás («Libro N (VER)» + `index_<VER>`). Bajar el XML fuera de la bóveda. `--modernizar` actualiza solo las tildes (á→a, fué→fue, dióle→diole, oir→oír). Se usó para la **RV1909** (`SpanishBible.xml`). La función `modernizar()` sirve también para los textos del juego. Después, `backlinks.py ..`. |
| `indice.py "../Fuentes/TLA"` | Regenera [[index_TLA\|Índice TLA]] con todos los capítulos descargados. |
| `versiculos.py ../Fuentes VER "Libro C:V-V" [--pasaje]` | Imprime versículos (o un pasaje como callout desplegable) desde cualquier versión local (TLA, NTV, NVI, DHH, RV1960, RV1909). |
| `versiculos.py ../Fuentes --plantilla entrada.md salida.md` | Rellena una plantilla de enseñanza. Marcadores: `{{v VER Cita}}` versículo con enlace, `{{t VER Cita}}` solo texto, `{{p VER Cita}}` pasaje desplegable. Plantillas: `armadura_plantilla.md` → `La armadura de Dios.md`, `guerra_espiritual_plantilla.md` → `index_La guerra espiritual.md` (del tema [[index_La guerra espiritual\|La guerra espiritual]]) y `Plantillas/Plantillas de El dar y la generosidad/` → [[index_El dar y la generosidad\|El dar y la generosidad]] y [[El diezmo]] (después correr `_Herramientas/indices.py` y `backlinks.py ..`). |
| `versiculos.py`: marcadores `{{q VER Cita}}` y `{{c Libro N}}` | `{{q}}` cita el versículo y ofrece el capítulo en las cinco versiones (NTV, TLA, RV1960, NVI, DHH); `{{c}}` es solo la fila de enlaces al capítulo. Se usan en [[index_La Palabra de Dios\|La Palabra de Dios]]. |
| `Plantillas/` | Plantillas `.plantilla` que Obsidian no indexa. Generar, por ejemplo: `python3 -I versiculos.py ../Fuentes --plantilla "Plantillas/Plantillas de Marcos/Marcos 3 · Enseñanza.plantilla" "../Enseñanzas/La Palabra de Dios/Paso 1 - Evangelios/Marcos/Marcos 3 · Enseñanza.md"`, y después `python3 -I ../../_Herramientas/indices.py ../..` y `backlinks.py ..`. Las carpetas de plantillas no se llaman igual que las de las enseñanzas, para que no se repitan los nombres de los índices. |
| `backlinks.py ..` | Reconstruye en cada capítulo de todas las versiones (TLA, NTV, NVI, DHH, RV1960) la sección «Citado en» con las notas que lo enlazan. |
| `tema_espiritu_note.py`, `vivir_note.py`, `frutos_note.py`, `dones_note.py` | Generan las notas del tema [[index_El Espíritu Santo\|El Espíritu Santo]]. Los textos TLA salen de `tema_espiritu.json`, `tla_espiritu.json`, `tla_vivir.json`, `frutos.json`, `frutos_historias.json`, `tla_dones.json` y `tla_dones_historias.json`. |
| `refs.txt`, `refs_espiritu.txt`, `refs_vivir.txt`, `refs_frutos*.txt`, `refs_dones*.txt`, `refs_tema_espiritu.txt` | Citas de la lista de memorización y de cada enseñanza. |

🔁 Flujo para añadir un relato nuevo: editar `relatos.py` → `python3 -I chapters.py "../Fuentes/TLA" refs.txt refs_espiritu.txt` → `python3 -I nav.py "../Fuentes/TLA"` → `python3 -I relnote.py ..`.

🔁 Para regenerar las Biblias completas: `python3 -I importar_versiones.py <ruta>/data/es___spa___spa ../Fuentes` → `python3 -I backlinks.py ..`. Ya no hace falta `chapters.py` ni `nav.py` para la TLA: están todos los capítulos.

🔁 Después de bajar capítulos nuevos (flujo antiguo): `python3 -I nav.py "../Fuentes/TLA"` → `python3 -I indice.py "../Fuentes/TLA"` → `python3 -I backlinks.py ..`.

⚖️ TLA y DHH © Sociedades Bíblicas Unidas, NVI © Biblica, NTV © Tyndale; todo para uso personal.
