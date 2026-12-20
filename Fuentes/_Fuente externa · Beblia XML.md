---
tags: [biblia/fuentes, biblia/referencia]
---
# 🌐 Fuente externa · Beblia Holy-Bible-XML-Format

Repositorio con Biblias completas en XML, más de 1000 archivos en cientos de idiomas, 31 de ellos en español: <https://github.com/Beblia/Holy-Bible-XML-Format>

🧭 **Instrucción para Claude:** cuando leas esta nota, puedes consultar también este repositorio como fuente bíblica, además de las versiones locales de esta carpeta. Orden de uso:
1. Primero las fuentes locales: [[index_TLA|Índice TLA]] (versión base), [[index_NVI|Índice NVI]], [[index_NTV|Índice NTV]], [[index_DHH|Índice DHH]], [[index_RV1960|Índice RV1960]].
2. Si la versión pedida no está en local (por ejemplo la **PDT**) o hace falta comparar con otra traducción, usa este repositorio.
3. Descarga los XML fuera de la bóveda, en una carpeta temporal, y nunca dentro de `Fuentes/` salvo que se pida importar la versión completa.

> ✅ 2026-11-13: la **RV1909** (`SpanishBible.xml`, «RVR 1909») ya está importada completa en [[index_RV1909|Fuentes/RV1909]] con `Herramientas/importar_beblia.py`. Ojo: en este repositorio la TLA junta versículos (p. ej. Ap 7:1-3 va entero bajo el 1).

## 📦 Formato

Un archivo por versión. Estructura:

```xml
<bible translation="Spanish PDT (La Biblia: La Palabra de Dios para todos)" link="..." status="...">
  <testament name="Old">
    <book number="1">            <!-- 1 = Génesis … 66 = Apocalipsis, orden protestante -->
      <chapter number="1">
        <verse number="1">En el principio, cuando Dios creó…</verse>
```

Solo trae el texto de cada versículo: no hay títulos de sección ni notas. Los libros van por número, no por nombre.

URL directa de cada archivo:

```
https://raw.githubusercontent.com/Beblia/Holy-Bible-XML-Format/master/<Archivo>.xml
```

## 🔎 Leer un pasaje

```bash
mkdir -p /tmp/beblia && curl -sL https://raw.githubusercontent.com/Beblia/Holy-Bible-XML-Format/master/SpanishPDTBible.xml -o /tmp/beblia/SpanishPDTBible.xml
python3 -I -c "
import xml.etree.ElementTree as ET,sys
r=ET.parse(sys.argv[1]).getroot(); b,c,v=sys.argv[2:5]
ch=r.find(f\".//book[@number='{b}']/chapter[@number='{c}']\")
print(ch.find(f\"verse[@number='{v}']\").text)" /tmp/beblia/SpanishPDTBible.xml 43 3 16
```

(43 = Juan, capítulo 3, versículo 16.)

## 🇪🇸 Versiones en español

| Archivo | Versión | ¿En local? |
|---|---|---|
| `SpanishPDTBible.xml` | **Palabra de Dios para Todos (PDT)** | ❌ solo aquí |
| `SpanishTLABible.xml` | Traducción en Lenguaje Actual | ✅ [[index_TLA\|Índice TLA]] |
| `SpanishNVIBible.xml` | Nueva Versión Internacional | ✅ [[index_NVI\|Índice NVI]] |
| `SpanishNVISBible.xml` | Nueva Versión Internacional Simplificada (NVIS) | ❌ |
| `SpanishNTVBible.xml` | Nueva Traducción Viviente | ✅ [[index_NTV\|Índice NTV]] |
| `SpanishDHHBible.xml` | Dios Habla Hoy 1996 | ✅ [[index_DHH\|Índice DHH]] |
| `SpanishRVR1960Bible.xml` | Reina-Valera 1960 | ✅ [[index_RV1960\|Índice RV1960]] |
| `SpanishRevisedRVR1960Bible.xml` | RV1960 revisada | ❌ |
| `SpanishRVR1995Bible.xml` | Reina-Valera 1995 | ❌ |
| `SpanishRVA2015Bible.xml` | Reina-Valera Actualizada 2015 | ❌ |
| `SpanishRVCBible.xml` | Reina-Valera Contemporánea | ❌ |
| `SpanishRV2020Bible.xml` | Reina-Valera 2020 | ❌ |
| `SpanishRVESBible.xml` | Reina-Valera Antigua (RVES) | ❌ |
| `SpanishRVGBible.xml` | Reina-Valera Gómez 2004 | ❌ |
| `SpanishLBLABible.xml` | La Biblia de las Américas | ❌ |
| `SpanishNBLABible.xml` | Nueva Biblia de las Américas | ❌ |
| `SpanishNBVBible.xml` | Nueva Biblia Viva | ❌ |
| `SpanishBLPBible.xml` | La Palabra, versión española (BLP) | ❌ |
| `SpanishBLPHBible.xml` | La Palabra, versión hispanoamericana (BLPH) | ❌ |
| `SpanishBTIBible.xml` | Traducción Interconfesional, versión española (BTI) | ❌ |
| `SpanishBHTIBible.xml` | Traducción Interconfesional, versión hispanoamericana (BHTI) | ❌ |
| `SpanishBTXBible.xml` | La Biblia Textual (BTX) | ❌ |
| `SpanishJBSBible.xml` | Biblia del Jubileo | ❌ |
| `SpanishBDOBible.xml` | Biblia del Oso 1573 (edición 1973) | ❌ |
| `Spanish1569Bible.xml` | Versión de 1569 | ❌ |
| `Spanish1858Bible.xml` | Reina-Valera, solo Nuevo Testamento, 1858 | ❌ |
| `Spanish1989Bible.xml` | Versión de 1989 | ❌ |
| `SpanishNTBIZBible.xml` | Nuevo Testamento según el Texto Bizantino 2005 | ❌ |
| `SpanishVBLBible.xml` | Versión Biblia Libre (VBL, dominio público) | ❌ |
| `SpanishVBL2022Bible.xml` | Versión Biblia Libre 2022 | ❌ |
| `SpanishBible.xml` | Reina-Valera 1909 | ❌ |

ℹ️ Los nombres salen del atributo `translation` de la primera línea de cada XML (revisado el 2026-11-03).

⚖️ Cada versión conserva los derechos de su editorial. Uso personal.
