# Batch 0001 — Archival File Explorer & GEDCOM 5.5.1 Inspector

An interactive archival file explorer, **GEDCOM 5.5.1** structure inspector, and media light-table showcasing the transformation of **Batch 0001 (1964 Egyptian Genealogy Archive)** across two folders:

- **`كيفاش كانو`** — Original raw (`brut`) MacFamilyTree 10.4 GEDCOM exports and low-resolution 1964 newspaper microfilm obituary scans.
- **`كيفاش رديتهم`** — Fully transformed, reference-standard **GEDCOM 5.5.1 / MacFamilyTree 11.3** archives enriched with verbatim Arabic transcriptions, verified historical biographies, WGS84 / DMS / GeoNames coordinates, 5× restored high-resolution obituary scans, generated 1964 vintage Survey-of-Egypt cartographic plates, and enhanced authentic Wikimedia Commons historical regional photographs.

---

## Key Features

### 1. Two-Folder File Explorer
- Side-by-side browsing of **`كيفاش رديتهم`** (Improved) and **`كيفاش كانو`** (Original Raw) in a collapsible file tree with instant folder filtering and full-text search across filenames, Arabic names, places, and notes.
- Folder gallery view presenting GEDCOM cards and image thumbnails together.

### 2. Highlighted GEDCOM 5.5.1 Preview & Structure Inspector
Selecting any `.ged` file opens a 4-tab genealogical workbench:
- **Structure & Family Tree:** Displays `HEAD` archival metadata (software version, historical title, methodological date warnings, boilerplate count), interactive `INDI` / `FAM` / `OBJE` jump rail, clickable Family Group cards (`HUSB` / `WIFE` / `CHIL`), and full Individual dossiers with event timelines, clickable OpenStreetMap coordinate chips, verbatim 1964 Arabic obituary transcriptions, and linked media thumbnails.
- **GEDCOM Syntax:** Color-coded, level-indented GEDCOM 5.5.1 code inspector (`0`/`1`/`2`/`3` hierarchy, clickable `@ID@` cross-references, record-type filters `HEAD`/`INDI`/`FAM`/`OBJE`/`LABL`, live line filter, copy button, and boilerplate-removed summary on raw files).
- **Coordinates & Media:** Complete table of verified WGS84, DMS (`_COR`), and GeoNames (`_GEO`) coordinates alongside large preview cards for every linked `OBJE` media file.
- **Compare Raw vs Improved:** Side-by-side comparison for each of the 10 families showing line reduction (removing ~5,500 lines of MacFamilyTree `_STF`/`_STE` boilerplate per file), added GPS coordinates, linked media, and synchronized raw vs. improved syntax.

### 3. Archival Light-Table Image Previewer
- Smooth mouse-wheel zoom, click-and-drag pan, `Fit` / `200%` presets, 90° rotation, dark/light table toggle, and sibling filmstrip navigation (`←` / `→`).
- **Interactive Before / After Split Slider:** Drag across any of the 8 restored obituary scans to compare the original low-resolution microfilm scan (`كيفاش كانو`) directly against the 5× restored high-resolution scan (`كيفاش رديتهم`).

---

## Archive Contents (10 Egyptian Families — April 1964)

| # | Family Folder | Individuals | Families | Verified GPS | Restored Scans & Maps |
|---|---|---|---|---|---|
| 1 | `شحاته عازر ١٩٦٤` | 9 | 4 | 2 | Heliopolis 1964 map + archival photo |
| 2 | `شوقى بكير ١٩٦٤` | 4 | 1 | 4 | Giza & Cairo 1964 map + archival photos |
| 3 | `صبرى اسرائيل مدنى ١٩٦٤` | 16 | 9 | 7 | Restored obituary + Egypt map (Heliopolis, El-Raml, Diarb Negm, Aswan High Dam) + 3 archival photos |
| 4 | `صموئيل نسيم مسيحة ١٩٦٤` | 3 | 2 | 2 | Restored memorial notice + Shubra & Atfih map + archival photo |
| 5 | `ضياء الجمبلاطى ١٩٦٤` | 6 | 1 | 5 | Shubra & Diarb Negm map + archival photo |
| 6 | `عائشة حلمى ١٩٦٤` | 7 | 3 | 7 | Restored memorial notice + Lazoghly & Abbasiya map + archival photo |
| 7 | `عادلة بكير ١٩٦٤` | 17 | 9 | 12 | 2 restored scans + full stitched obituary + Tahrir & Ramses St map + archival photo |
| 8 | `عبد الحميد بكير ١٩٦٤` | 4 | 1 | 4 | Restored obituary + Ramses St & Cairo map + archival photo |
| 9 | `عبد الحميد محمد على ١٩٦٤` | 20 | 7 | 17 | Restored obituary + Egypt map (Al-Munira, Giza, Alexandria, Talkha, Minya) + 4 archival photos |
| 10 | `عبد الحميد محمد على ١٩٦٤(٢)` | 4 | 2 | 2 | Restored condolence notice + Old Cairo & Al-Munira map + archival photo |

---

## Running Locally

Open `index.html` directly in any modern browser, or serve locally over HTTP:

```bash
python -m http.server 5500
# Then visit http://localhost:5500
```

## Project Files

- `index.html` — Single-file bilingual archival file explorer, GEDCOM 5.5.1 parser/inspector, and image light-table.
- `archive_explorer_data.js` — Pre-indexed manifest of both archive folders, GEDCOM contents, image dimensions, and Before/After pairings.
- `كيفاش كانو/` — Original raw GEDCOM exports and low-resolution obituary scans.
- `كيفاش رديتهم/` — Transformed GEDCOM 5.5.1 files, restored scans, 1964 cartographic maps, historical regional photos, and `README_BATCH_REPORT.md`.
