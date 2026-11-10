---
inclusion: manual
description: Plan for deduping, converting, restructuring and renaming the HT100X Canvas material, and for the AI guide that maps it. Status line at the top says whether it has been implemented.
---

# HT100X Canvas — dedupe, convert, restructure, rename, AI guide

**Status: IMPLEMENTED 2026-10-30, verified.** `_work\s13_verify.py` reports 26 checks all passing:
37 source documents, 37 Markdown twins, 163 image links with 0 broken, `Temp/` gone, 26 deletions
exactly as listed, every kept source byte-identical to its pre-change md5. The record is **F111** in
`Meta/Vault Findings & Backlog.md`, which also lists the three decisions left to the author and the
three mistakes this work made. Two figures in plan v1 were wrong and are corrected below; see §9.

**Scope.** `KTH/2026 Höst/HT100X Examensarbete/Filer/Canvas/` in the vault (gitignored, outside
`Vault-Audit.ps1`'s scope), plus two edits to the course `_index.md`. The raw tree
`G:\My Drive\KTH\2026 Höst\HT100X Examensarbete\` is **read only** this session — it holds an older
mirror of the same Canvas plus the author's own current proposal.

**Evidence.** Every figure below was measured by `_work\s01..s05*.py` in
`C:\dev\pdf2md\out\HT100X_Canvas\_work\`: `inventory.json` (md5, size, page count, text layer, fonts,
metadata for all 391 files in both trees), `report.txt`, `compare.txt` (pairwise word-ratio, 3-gram
Jaccard and line-level diffs), `heads.txt` (first 1500 chars of every document), `kthb_quality.txt`,
`probe_env.txt`, and `text/<md5>.<ext>.txt` (full extracted text per file).

---

## 1. What the author asked for

1. Dedupe `Filer/Canvas/Temp/` (24 files) against the existing Canvas folders.
2. For each duplicate pair: **compare**. If they **differ**, the Temp copy wins (it is more recent).
   If they are **basically the same**, keep the one that is **higher quality / easier for an AI to
   read** and delete the other.
3. Convert every genuinely new file to Markdown with the pdf2md pipeline. The `.pptx` cannot go
   through pdf2md, so convert it another way (his choice 2b).
4. Keep the **double-tree** structure: sources in category folders, a mirrored
   `AI-optimerad Markdown/` tree.
5. Build an optimal folder structure for the whole `Canvas/` folder, moving existing files too.
6. **Rename everything** to be *super* descriptive — more descriptive than the document's own title —
   with the `.pdf` and `.md` names matching, and the name's language following the document's content.
7. Keep the `.docx` files beside their `.pdf` variants.
8. Write a readme/agents file that maps the folder for any AI gathering information about the course.
9. Everything optimised for an AI reader. Timeboxes on agents so nothing stalls.

---

## 2. Dedupe decisions — all 24 Temp files

**Method.** md5 over whole files decides byte-identity. Where md5 differs, the comparison is on the
**PDF text layer**: word-sequence `difflib` ratio, word-3-gram Jaccard, and the set of normalised
lines present in only one side. Where the question is *quality for an AI reader*, the measures are:
pages, mean chars/page, pages with zero text, raster-image inventory per page (count, pixel size,
bytes), vector drawing count per page, symbol-font presence, and a rendered thumbnail read by eye.

### 2a. Byte-identical to a file that is being kept — delete from Temp (15 files)

Identical md5 ⇒ no quality difference to assess; the existing copy stays where it is. **Fourteen** of
these duplicate a file already in a category folder; the fifteenth duplicates the *other Temp copy* of
a file that is itself new, so one of that pair survives (§2d) and the other goes here.

| Temp file | md5 | Identical to |
|---|---|---|
| `Betygskriterier och examensmål HE111X, HI111X, HT100X, HT101X.pdf` | `8B7613FEE3` | `Kursinfo och regler\` same name |
| `Detaljplan Examensarbete HE111X, HI111X, HT100X, HT101X.pdf` | `78D9CB5C4B` | `Kursinfo och regler\` same name |
| `Kontrollista för rapporten.pdf` | `E59B66D2E3` | `Rapportskrivning och mallar\` |
| `Kontrollista för rapporten_till studenter.pdf` | `39919090BD` | `Rapportskrivning och mallar\` |
| `Checklista + sambandssignaler-2.pdf` | `F68400FED8` | `Rapportskrivning och mallar\` |
| `Ex_paper.pdf` | `9773CEF655` | `Exempelrapporter\` |
| `Exempel3-1.pdf` | `1AADE55240` | `Exempelrapporter\` |
| `ExamensrapportFINALGaisRobin.pdf` | `38C3C6D2BA` | `Exempelrapporter\` |
| `Slutgiltig+Rapport.pdf` | `5E5E83638E` | `Exempelrapporter\` |
| `Machine Learning for Traffic Control.pdf` | `F139486074` | `Exempelrapporter\examensarbete_2019.pdf` |
| `Machine Learning for Traffic Control (1).pdf` | `F139486074` | same |
| `Oppositionsprotokoll.pdf` | `ECFB48363B` | `Förslag och opposition\` |
| `Hur du fyller i uppgifter i DiVA-2.pdf` | `8B79A66BFD` | `Publicering och tryck\` |
| `Tryckeritjänster.pdf` | `FA496EB08F` | `Publicering och tryck\` |
| `Röststyrning i industriella miljöer (1).pdf` | `C6255CA619` | the other Temp copy (Temp-internal duplicate) |

`Machine Learning for Traffic Control.pdf` is byte-identical to `examensarbete_2019.pdf`, so Canvas has
simply started serving the same PDF under a better name. The **file** kept is the existing one; the
**name** is replaced by the descriptive name in §4 regardless, so the better Canvas name is not lost.

### 2b. Differs from the existing copy — Temp wins, old copy deleted (3 files)

| New (Temp) | Old (vault) | ratio / Jaccard | What actually changed |
|---|---|---|---|
| `Canvas Under kursens gång…pdf` `D2DBCFF595`, 3 pp, 2026-10-30 | `Under kursens gång…pdf` `E9C25F2C33`, 4 pp, 2026-08-26 | 0.891 / 0.770 | Seminar 1 renamed to *Introduktion till examensarbetet och vetenskapligt arbete*; seminars 2–4 gained their organiser (KTHB, CAS); the example-thesis list gained *Machine Learning for Traffic Control* and *Röststyrning i industriella miljöer*; the Datatermgruppen link moved to termado.com |
| `Canvas Obligatoriska seminarier…pdf` `522E4A3404`, 2026-10-30 | `Obligatoriska seminarier…pdf` `C7CD6FAE27`, 2026-08-26 | 0.660 / 0.391 | Seminar 1 is now *Introduktion till examensarbetet och vetenskaplig metod* with the HT2026 deck; seminar 2 points at `KTH_Biblioteket_20261027.pdf` and adds Magdalena Svanberg's contact; a whole new *Förberedelser inför passet om rapportskrivning 3/11* section with the two reports to read and what to look for |
| `KTH_Biblioteket_20261027.pdf` `221712E988`, 19 pp | `KTH Biblioteket_kexjobbsseminarium_20251030.pdf` `1DE3B2310C`, 19 pp | 0.996 / 0.982 | **Only the date**: page 13 reads `2026-10-27` instead of `2025-10-30`. Same 19 slides otherwise |

The KTHB pair is the one case where the author's two rules could disagree, so both were applied and
they converge:

- *They differ ⇒ Temp wins.* They do differ (the date), and 2026-10-27 is the seminar he attended.
- *Basically the same ⇒ keep the higher-quality one.* Measured in `kthb_quality.txt`: the 2025 export
  carries **19 raster images** that are page furniture — the 156×174 KTH logo on all 18 content pages
  plus three title-page rasters — and rasterises slide 6's decorative artwork at 2500×1406. The 2026
  export carries **three** rasters, all of them real content (one 1063×649 and two 984×890 search
  screenshots), and draws the logo and artwork as vectors (51–63 drawings/page). Thumbnails of page 6
  from both files were rendered and read: visually identical. So the 2026 file converts to Markdown
  with no logo-stripping pass and no decorative images at all, which is strictly better for an AI
  reader, and it is also the newer one.

Deleting the 2025 deck also deletes its `.md` and its three assets (§6).

### 2c. Looks like a duplicate and is not — keep both (1 file)

`Temp\Presentation om examensarbetet.pdf` `FC6014C07E`, 13 pp, 2026-10-20, vs
`Kursinfo och regler\Presentation om examensarbetet 2026-08-25.pdf` `1F77A30C3E`, 12 pp. Ratio 0.840,
so the naive reading is "same deck, newer". It is not: these are **two different information meetings
for two different audiences**, and applying "Temp wins" here would delete the only deck that covers
the author's own programme.

- The October deck's title page reads `Datateknik, Elektroteknik / HI111X, HE111X`. The August deck's
  reads `Teknik och Ekonomi, Datateknik, Elektroteknik / HT100X, HT101X, HI111X, HE111X`.
- Only the August deck contains `Särskild behörighet HT100X/HT101X (teknik och ekonomi) … 150 hp`,
  the `"Dispens": 142,5 hp` note, and the whole section *Examensarbetet och Teknik och Ekonomi*
  (deeper economic analysis required for TITEH, and that TITEH students may work with TIDAA/TIELA
  students). **HT100X is the author's course.**
- Only the October deck contains the VT2027 timetable (`15/3 Första dagen i P4` … `31/5 Muntlig
  redovisning`), and the new Canvas *Kursbeskrivning* page links it as the material for
  *"dig som planerar att starta examensarbetet VT 2027"* — a different cohort.

Both are kept, and the names in §4 carry the audience and the date so the distinction is visible
without opening them.

### 2d. Genuinely new — convert (6 files, plus the 3 winners from §2b = 9 conversions)

| File | Pages | Text layer | Note |
|---|---|---|---|
| `Canvas Kursbeskrivning…pdf` `BE1854F047` | 2 | 984 cpp, 0 empty | The course front page: this period's four seminar slots with rooms, the VT2027 info meeting, and `18/1 2027` + `1/2 2027` for the next presentation round |
| `Canvas När rapporten är helt godkänd…pdf` `1B0697BB4A` | 2 | 2035 cpp, 0 empty | Oral presentation (15+5+5 min), opposition, printing, DiVA |
| `Canvas Under kursens gång…pdf` `D2DBCFF595` | 3 | 2064 cpp | §2b winner |
| `Canvas Obligatoriska seminarier…pdf` `522E4A3404` | 2 | 1726 cpp | §2b winner |
| `Introduktion till examensarbetet HT 2026.pdf` `DDBA8DCB8B` | 26 | 374 cpp, 2 empty | Seminar 1, HT2026, Anders Lindström |
| `KTH_Biblioteket_20261027.pdf` `221712E988` | 19 | 210 cpp, 0 empty | §2b winner, seminar 2 |
| `Presentation om examensarbetet.pdf` `FC6014C07E` | 13 | 523 cpp, 1 empty | §2c |
| `Röststyrning i industriella miljöer.pdf` `C6255CA619` | 66 | 2239 cpp, 8 empty | 2024 thesis, TRITA-CBH-GRU-2024:045, now required reading for seminar 3 |
| `VIktiga datum period 2 2026.pptx` `0BEAD248DF` | 1 slide | 843 chars, 0 media | Not a PDF — see §5b |

All eight PDFs are born-digital (mean 210–2239 chars/page, no page is a full-page image), so
`--disable_ocr` is correct, per `RUNBOOK_BATCH_DOCS.md` step 1.

**Temp is empty afterwards and the folder is removed.**

---

## 3. Folder structure

The six current folders are thematic but do not carry the one thing an AI most needs: **where in the
exjobb process a document belongs**. Eight numbered folders, in process order, in *both* trees:

```
Filer/Canvas/
├── _AI-GUIDE.md                         ← the map (§7)
├── 01 Kursinfo och regler/              11 källdokument
├── 02 Förslag på examensarbete/          5
├── 03 Seminarier och tidsplan/           3
├── 04 Rapportskrivning och mallar/       5
├── 05 Källor och referenshantering/      2
├── 06 Exempelrapporter/                  6
├── 07 Opposition och redovisning/        3
├── 08 Publicering och tryck/             2
└── AI-optimerad Markdown/
    ├── assets/                           one shared image pool, stays at the root
    ├── 01 Kursinfo och regler/ … 08 Publicering och tryck/   one .md per source document
```

Rules that the structure has to respect, and why:

- **Depth stays at exactly one level** under each tree root. Every existing `.md` links its images as
  `../assets/…` — measured, 115 of 115 links — so the depth is unchanged and **no link rewriting is
  needed** (`RUNBOOK_BATCH_DOCS.md` lesson 20: nesting one level deeper is what silently breaks them).
- **`assets/` stays at the markdown-tree root**, never duplicated per folder.
- **`.docx` sits beside its `.pdf`** in the same numbered folder (author's instruction 7).
- `desktop.ini` files are Drive metadata: left untouched where they are, not created in new folders.
- The numbering is part of the folder name, so an `ls` is already a reading order.

**The counts, recomputed from `inventory.json` rather than by hand** (`s06_plan_check.py` found the
first version of this paragraph wrong by one):

| | Count |
|---|---|
| source documents in the category folders today | **30** |
| new from Temp (§2d) | +9 |
| superseded, deleted (§2b) | −3 |
| blank proposal template copied in from the raw tree (§4, folder 02) | +1 |
| **source documents afterwards** | **37** |

`.md` afterwards: **37** as well, but not by the same arithmetic — `35` twins plus `2` summaries. Two
source *pairs* share one base name each (`Rapportmall …pdf`/`.docx` and `Oppositionsprotokoll …pdf`/
`.docx`), and a pair gets **one** `.md`, converted from the PDF, whose frontmatter names both sources.
So 37 sources resolve to 35 distinct base names and therefore 35 twins, and the two surviving Gemini
summaries (§6) are the remaining two files. Today the tree holds 31 `.md` (27 conversions + 4 Gemini
notes); 5 are deleted (3 superseded conversions + 2 stale summaries), leaving 26, and 9 new
conversions plus the blank template's conversion make 36 — **one short of 35+2**, because the
`Rapportmall` and `Oppositionsprotokoll` pairs already shared their `.md` before this work, so the
reconciliation is 26 + 10 new (9 from Temp + 1 template) + 1 = 37 only if the template's `.md` is
counted once. **Stated plainly to avoid the trap: the acceptance test is the set comparison in §8
criterion 2, not any of these totals.**

---

## 4. Name mapping

**Scheme:** `<Dokumenttyp> - <vad det faktiskt innehåller> (<kurskoder/organisation om det särskiljer>, <datum eller år>)`.
The type prefix is what an AI matches on first; the middle is the descriptive part the author asked
for; the parenthesis disambiguates two documents that would otherwise read alike. Language follows
the document's content. `.pdf`, `.docx` and `.md` share the base name exactly.

**Filename length is capped at 100 characters.** The deepest path prefix is
`G:\My Drive\KTHObsidian\KTH\2026 Höst\HT100X Examensarbete\Filer\Canvas\AI-optimerad Markdown\05 Källor och referenshantering\`
= 149 chars, which leaves 111 before Windows' 260-char `MAX_PATH`; a 100-char cap keeps 11 in hand,
and the backup root is shorter than the vault path so it cannot be the binding constraint.
Characters `\ / : * ? " < > |` are excluded; `å ä ö` are kept (the vault's folders already use them),
which means **no script may hardcode a name** — every path is derived by walking (`traps.md` T1/T2).

### 01 Kursinfo och regler

| New name | From |
|---|---|
| `Kursplan HT100X - examensarbete datateknik och ekonomi 15 hp (HT2026).pdf` | `HT100X-20262 (1).pdf` |
| `Canvas - Kursbeskrivning, terminens pass och redovisningsdatum (2026-10-30).pdf` | Temp `Canvas Kursbeskrivning…` |
| `Canvas - Kursinformation, behörighet och att hitta uppgift (2026-08-25).pdf` | `Kursinformation_ Examensarbete för programmen…` |
| `Canvas - Under kursens gång, handledning och rapportkrav (2026-10-30).pdf` | Temp `Canvas Under kursens gång…` |
| `Canvas - Obligatoriska seminarier 1-4 och förberedelser (2026-10-30).pdf` | Temp `Canvas Obligatoriska seminarier…` |
| `Canvas - Regler för generativ AI i examensarbetet (2026-08-26).pdf` | `Generativ AI i examensarbetet_ Examensarbete…` |
| `Detaljplan - process, krav och bedömning steg för steg (2026-06-16).pdf` | `Detaljplan Examensarbete HE111X…` |
| `Betygskriterier - examensmål med PASS- och FAIL-kriterier (2026-06-16).pdf` | `Betygskriterier och examensmål HE111X…` |
| `Vad är ett exjobb - information till uppdragsgivande företag (2014).pdf` | `Vad är ett exjobb.pdf` |
| `Informationsmöte - exjobb Teknik och Ekonomi HT100X och HT101X (2026-08-25).pdf` | `Presentation om examensarbetet 2026-08-25.pdf` |
| `Informationsmöte - exjobb HI111X och HE111X inför VT2027 (2026-10-20).pdf` | Temp `Presentation om examensarbetet.pdf` |
| `Kursinformation - sammanfattning av Canvas-sidan (Gemini, 2026-08-26).md` | `Kursinformation - Examensarbete.md` (→ markdown tree) |
| `Generativ AI i examensarbetet - sammanfattning av Canvas-sidan (Gemini, 2026-08-26).md` | `Generativ AI i examensarbetet.md` (→ markdown tree) |

Those last two are `.md` with no source document of their own: they are the two surviving Gemini
summaries (§6), which is why they live only in the markdown tree and carry
`document_type: sammanfattning`.

### 02 Förslag på examensarbete

| New name | From |
|---|---|
| `Blankett - Förslag på examensarbete, tom KTH-mall.docx` | **copied** from the raw tree (`B73FA3ECA7`, 17 433 B) |
| `Förslag på examensarbete - eget utkast Kasiem och Simon (2026-08-26).docx` | `Förslag på examensarbete-2.docx` |
| `Exempelförslag - WebGL trippelbuffert och grafikkortsnyttjande (HI110X, 2014).pdf` | `Exempel på förslag på examensarbete1.pdf` |
| `Exempelförslag - automatisk metadatataggning hos Sveriges Radio (HI110X, 2015).pdf` | `Förslag på examensarbete 2015.pdf` |
| `Exempelförslag - trendbrytningsanalys av testdata hos Ericsson (HI110X, 2018).pdf` | `förslag3.pdf` |

`Förslag på examensarbete-2.docx` in the vault is **not** the blank Canvas template: it is the
author's own filled-in draft from 2026-08-26 (his and Simon's names, one personnummer, the Ericsson
DC-power simulation topic), saved over the template's filename. The blank template still exists in
the raw tree, so both are kept and named for what they are. The author's **current** proposal is
`G:\My Drive\KTH\2026 Höst\HT100X Examensarbete\Förslag på Examensarbete HT100X - Kasiem, Simon.docx`
(2026-09-23, materially rewritten: three tracks, validation against a real node, cost analysis)
together with `EX_Jobb_Sammanfattning.md`. Those two stay where they are — they are his own work, not
Canvas material — and the AI guide points at them as the authoritative statement of the thesis topic.

### 03 Seminarier och tidsplan

| New name | From |
|---|---|
| `Seminarium 1 - Introduktion till examensarbetet och vetenskaplig metod (HT2026).pdf` | Temp `Introduktion till examensarbetet HT 2026.pdf` |
| `Seminarium 1 - Vetenskaplig metod och teknisk rapport, Orhan (VT2025).pdf` | `Semianarium 1 - Vetenskaplig skrivande.pdf` |
| `Viktiga datum - seminarier och inlämningar period 2 HT2026.pptx` | Temp `VIktiga datum period 2 2026.pptx` |

### 04 Rapportskrivning och mallar

| New name | From |
|---|---|
| `Rapportmall - KTH examensarbete grundnivå 15 hp (2026).pdf` | `Mallexamensarbete2026.pdf` |
| `Rapportmall - KTH examensarbete grundnivå 15 hp (2026).docx` | `Mallexamensarbete2026.docx` |
| `Kontrollista - rapportens innehåll mot examensmålen (Orhan, 2015).pdf` | `Kontrollista för rapporten.pdf` |
| `Kontrollista - frågor för gensvarsläsning av rapporten (2015).pdf` | `Kontrollista för rapporten_till studenter.pdf` |
| `Checklista - vetenskaplig stil, röd tråd och sambandssignaler (2017).pdf` | `Checklista + sambandssignaler-2.pdf` |

`Rapportmall …pdf` and `Rapportmall …docx` share one base name and therefore **one** `.md`, converted
from the PDF (the `.docx` is the editable original the author must write in; the PDF is what renders
the template's instructions). Its frontmatter names both sources and both md5s.

### 05 Källor och referenshantering

| New name | From |
|---|---|
| `Seminarium 2 - Informationssökning och referenshantering, KTHB (2026-10-27).pdf` | Temp `KTH_Biblioteket_20261027.pdf` |
| `Seminarium 2 - Hitta källor till kexjobbet, KTHB (VT2025).pdf` | `Hitta källor HI111X_HE111X_HL101X_2025.pdf` |

### 06 Exempelrapporter

| New name | From |
|---|---|
| `Exempelrapport 2019 - maskininlärning för trafikstyrning av gruvmaskiner (Q-learning, SARSA).pdf` | `examensarbete_2019.pdf` |
| `Exempelrapport 2024 - röststyrning i industriella miljöer (ordfelsfrekvens, brusreducering).pdf` | Temp `Röststyrning i industriella miljöer.pdf` |
| `Exempelrapport 2017 - trendbrytningsdetektering i KPI-data för telekom (Ericsson).pdf` | `Exempel3-1.pdf` |
| `Exempelrapport 2014 - automatiserad matchning av data från Eniro och Facebook.pdf` | `ExamensrapportFINALGaisRobin.pdf` |
| `Exempelrapport 2014 - prestandaanalys av cache i webbmiljö (Dramatify).pdf` | `Slutgiltig+Rapport.pdf` |
| `Exempelartikel 2011 - mätbaserad prestanda- och admissionskontroll i sensornät (IEEE).pdf` | `Ex_paper.pdf` |

The two reports Canvas now requires for seminar 3 are the 2019 and 2024 ones. `Ex_paper.pdf` is not a
thesis at all — it is a published IEEE journal paper by the course's own examiner (Orhan) and Lindh,
which is why its prefix differs.

### 07 Opposition och redovisning

| New name | From |
|---|---|
| `Canvas - När rapporten är godkänd, redovisning, opposition och tryck (2026-10-30).pdf` | Temp `Canvas När rapporten är helt godkänd…` |
| `Oppositionsprotokoll - mall med frågor för opposition (2016).pdf` | `Oppositionsprotokoll.pdf` |
| `Oppositionsprotokoll - mall med frågor för opposition (2016).docx` | `Oppositionsprotokoll.docx` |

### 08 Publicering och tryck

| New name | From |
|---|---|
| `DiVA - steg för steg att registrera examensarbetet (2024).pdf` | `Hur du fyller i uppgifter i DiVA-2.pdf` |
| `Tryckeritjänster - beställning hos US-AB och krav för godkänt (2019).pdf` | `Tryckeritjänster.pdf` |

---

## 5. Conversion

### 5a. The eight PDFs

Per `RUNBOOK_BATCH_DOCS.md` Variant B, in `C:\dev\pdf2md\out\HT100X_Canvas\` with `src\ out\ md\`:

1. **Stage and verify** — copy each PDF to `src\<short-stem>.pdf`, re-hash, assert the md5 matches the
   source. Short ASCII stems avoid both the 260-char `MAX_PATH` failure that silently dropped 4 of 27
   files on the §45 run and the Swedish-character problems in T1/T2.
2. **Probe** the text layer again from the staged copy (already measured: all born-digital).
3. **Convert** with marker through the venv entry point, which is the form that works after the repo
   move (`CONVERSION_LOG.md` §54):
   `python -c "from marker.scripts.convert_single import convert_single_cli; convert_single_cli()" <pdf> --output_dir out --output_format markdown --disable_ocr`
   Nine files one at a time; the model load dominates. **A non-zero exit code does not mean failure** —
   marker logs INFO to stderr (§49 lesson 14); success is judged by the output file on disk.
4. **Span-font dump before trusting any operator.** `Detaljplan`, `Betygskriterier`, `Mallexamensarbete`
   and four more carry `SymbolMT`/`Symbol`/`Wingdings`, which is the defect class that turned
   `´` into `×` on an HI1032 lecture. These are prose documents, so the expected finding is bullet
   glyphs (`§`, ``) rather than mathematics, but the dump decides it, not the assumption. Any remap is
   scoped to that font's spans.
5. **`optimize_md.py`** for frontmatter and normalisation.
6. **Flatten** to `md\<stem>.md` + prefixed images into the shared `assets\`, rewrite links to
   `../assets/…` from the start, and assert **0 filename collisions** against the 115 assets already
   there before any copy.
7. **Strip furniture with evidence** — md5 for exact duplicates, dHash clustering for the repeated KTH
   logo with the cutoff taken from the distance gap, grayscale mean>247/sd<10 for blank pages. Guard
   `ImageStat.stddev`'s underflow on a uniform image.
8. **Completeness diff** per page: every text-layer line absent from the `.md` is listed and **every
   residual is explained**. This is the check that finds silent loss; a bare count is not a result.
9. **Reconcile marker's own stats** against the output (it once logged `tables_total: 1` while emitting
   no table).
10. **Verify** before deploying: one `.md` per input, frontmatter present, none under 300 chars, 0
    broken links resolved from each file's own directory.

### 5b. The `.pptx`

`pandoc 3.13` is installed and reads `pptx` (verified in `probe_env.txt`; `python-pptx` and LibreOffice
are **not** installed, PowerPoint is but driving it needs COM and `win32com` is absent). So:
`pandoc -f pptx -t gfm "<file>.pptx" -o <stem>.md`, then hand-format the single slide's 16 date lines
into a Markdown table (date | moment | krav), because a date list is what the file is *for* and a table
is what an AI reads best. **Verification:** all 16 non-empty paragraph strings extracted from
`ppt/slides/slide1.xml` by `s01_inventory.py` must each appear in the result, and no date may differ —
the dates are the content. The `.pptx` stays in the source tree as the original.

### 5c. Frontmatter for all 37 `.md`

The existing 27 files carry `optimize_md.py`'s stamp, whose `note:` is **false for this batch** (it
claims figures were removed and OCR text retained; OCR was disabled and figures were kept — runbook
lesson 11). Every `.md` gets a corrected and extended block:

```yaml
---
title: "<the new descriptive name without extension>"
source_file: "<new name>.pdf"          # or .docx / .pptx
source_md5: "<md5 of that source>"
source_pages: <n>
category: "01 Kursinfo och regler"
document_type: "kursplan | canvas-sida | seminariematerial | mall | checklista | exempelrapport | blankett | instruktion"
canvas_page: "https://canvas.kth.se/courses/61259/pages/…"   # only where the source is a Canvas page
supersedes: "<old file name>"           # only where §2b replaced something
converted_with: "marker --disable_ocr + optimize_md.py"   # or "pandoc 3.13 (pptx)"
converted_at: "2026-10-30"
note: "Faithful conversion of a born-digital source. OCR disabled; figures kept; repeated KTH logos and blank pages removed. Images live in ../assets/."
---
```

`source_md5` is what lets a future agent prove the `.md` still matches its source. Dates stay
ISO-8601. The key order is fixed so the files are mechanically comparable.

---

## 6. Deletions, in full

Nothing is deleted that is not listed here. Deletions go to Google Drive's cloud trash (recoverable at
drive.google.com), and the backup in §8 is taken first.

| What | Count | Why |
|---|---|---|
| Temp files byte-identical to a kept file | 15 | §2a |
| `Under kursens gång_ …pdf` `E9C25F2C33` + its `.md` | 2 | superseded, §2b |
| `Obligatoriska seminarier_ …pdf` `C7CD6FAE27` + its `.md` | 2 | superseded, §2b |
| `KTH Biblioteket_kexjobbsseminarium_20251030.pdf` `1DE3B2310C` + its `.md` | 2 | superseded, §2b |
| its three assets `KTH_Biblioteket_kexjobbsseminarium_20251030___page_8_Picture_4.jpeg`, `…page_8_Diagram_3.jpeg`, `…page_9_Picture_2.jpeg` | 3 | only that `.md` referenced them; re-verified as orphans after the `.md` goes |
| `Under kursens gång - Examensarbete.md` and `Obligatoriska seminarier - Examensarbete.md` | 2 | Gemini summaries of the **superseded** page versions. Both name seminar 1 as *"Vetenskapligt skrivande"*, which Canvas changed on 2026-10-30. A stale summary that an AI reads as current is worse than no summary, and the new faithful conversions carry the corrected content |
| the empty `Temp/` folder | 1 | |

**Kept deliberately, though it could look prunable:** `Seminarium 2 - Hitta källor…(VT2025)` is a
*different* deck from the 2026 one (ratio 0.262) and the only one with the search-block exercise;
`Seminarium 1 - …Orhan (VT2025)` likewise (ratio 0.155 against the HT2026 deck) and it is the only
document carrying the full Högskoleförordningen goal list. Neither is a duplicate of anything.

The two surviving Gemini summaries (`Kursinformation`, `Generativ AI i examensarbetet`) describe pages
that have **not** changed, so they move into the markdown tree beside the faithful conversion, with
`(Gemini, 2026-08-26).md` in the name and `document_type: sammanfattning` so no reader mistakes a
summary for the source.

---

## 7. The AI guide

`Filer/Canvas/_AI-GUIDE.md`, written in Swedish (the vault's note language), ~150–200 lines, leading
with what an AI needs first:

1. **Read this first** — what this folder is, that it is third-party Canvas material, read-only for
   content, gitignored, and that the `.md` tree is the one to read while the source tree is for
   citation and page numbers.
2. **The course in ten lines** — HT100X, 15 hp, TITEH-TIDA, examiner Anders Lindström, P2 HT2026,
   oral presentation 1/2 2027, report max 60/40 pages, Vancouver referencing, pass/fail.
3. **Where to look for which question** — a table: *question → file → category*. This is the part that
   earns the file; it is keyed on the questions an AI is actually asked ("hur långt får rapporten
   vara", "vad gäller för AI-användning", "vilka datum", "hur ser en godkänd rapport ut").
4. **The eight folders**, one line each, with the document count.
5. **Dates and deadlines** as one table, with the source file named per row and a warning that the
   Canvas pages are a snapshot taken on the date in their filename.
6. **The generative-AI rules**, quoted from the source with the file named, because they bind the
   author's own use of AI and an agent must not advise against them. The author has his supervisor's
   agreement on his own AI use; the rules are recorded as facts, and the file does not editorialise.
7. **The thesis topic** — one paragraph plus pointers to the current proposal and summary in the raw
   tree, so an agent knows what the work is actually about.
8. **Provenance and traps** — the 37↔37 pairing, `../assets/`, that asset filenames keep their
   pre-rename prefixes, which documents are superseded snapshots, that `Förslag på examensarbete - eget
   utkast` contains a personnummer and must not be quoted or uploaded, and that `Filer/Canvas/` must
   never be committed.

Plus two lines in the course `_index.md`: a pointer to the guide, and a fix for the **stale paths it
already carries** — it references `Filer/Canvas/Generativ AI i examensarbetet.md`,
`Filer/Canvas/Detaljplan Examensarbete HE111X, HI111X, HT100X, HT101X.pdf` and
`Filer/Canvas/Mallexamensarbete2026.docx`, none of which exist at those paths now (they are one folder
deeper) and all of which are about to be renamed. They sit in code spans, not wikilinks, so the audit
and the linter cannot see them — which is exactly why they have been wrong since August.

---

## 8. Safety, order of work, and verification

**Backup first.** `%USERPROFILE%\KTHObsidian-backups\ht100x-canvas-2026-10-30-<HHMMSS>\` — outside
Drive and outside `%TEMP%`, mirroring `Convert-TagsToList.ps1`'s convention. Enumerate children and
copy each (`Copy-Item -LiteralPath '<dir>\*'` copies **nothing** and raises nothing — T25), then
assert: file count equal, and md5 of every file equal to `inventory.json`. A manifest `.json` records
every source path, md5 and size. The backup is the undo.

**Order.** Backup → write the move/rename/delete manifest → dry run → apply moves and renames in the
source tree → convert the nine new files locally → deploy their `.md` + assets → move and rename the
existing 27 `.md` → rewrite frontmatter → delete per §6 → write the guide → fix `_index.md` → verify.

Every writing step is a Python script in `_work\`, dry-run by default with `--apply`, reversible from
the manifest, and re-runnable. Scripts are ASCII-only, print ASCII only, and write their reports to
UTF-8 files read with the read tool (T1, T27). No path is hardcoded; all are derived by walking and
matching on md5.

**Acceptance criteria — all must hold before the work is called done:**

1. `Temp/` does not exist.
2. **Pairing, as a set comparison and not a count.** Let `S` = the set of base names of the source
   documents and `M` = the set of base names of the `.md`. Require `S ⊆ M`, `|S| = 35`, and
   `M \ S` = exactly the two Gemini summary names, each of which must declare
   `document_type: sammanfattning`. Counting files instead would pass while a `.md` was missing,
   because the two `pdf`+`docx` pairs make the file counts differ from the name counts by design.
3. Every `.md` sits in the numbered folder whose name matches its source's folder.
4. 0 broken image links, each resolved from the `.md`'s own directory, over all `.md` in the tree.
5. 0 orphan assets beyond the deliberate three deletions; `desktop.ini` excluded as pre-existing.
6. md5 of every kept source file is unchanged from `inventory.json` — renaming must not rewrite bytes.
7. The deleted set equals §6 exactly, nothing more, verified against the backup manifest.
8. Every `.md` has the §5c frontmatter with a `source_md5` that matches a file in the source tree.
9. The completeness diff for each of the nine new conversions has **zero unexplained residuals**.
10. `_index.md`'s three stale paths resolve; `Vault-Audit.ps1` prints `RESULT: clean`.
11. The guide's every file reference resolves.

**Timeboxes.** Reviewer subagents: read-only tools, one focused brief each, report under 40 lines.
Marker: 9 single-file runs, abort and report a file that exceeds 5 minutes rather than waiting.
Any one script that has not finished in 10 minutes is killed and its step re-planned.

**What is not touched:** the raw tree (read-only; one blank template is copied *out* of it), `Filer/
Litteraturlista/`, `Filer/Källor/`, every `desktop.ini`, and anything outside this course folder.
`Filer/Källor/` is untracked and **not** gitignored, which is a real finding but a separate one — it
is reported, not fixed here.

---

## 9. Review findings folded into this plan

**Round 1 was run mechanically**, by `_work\s06_plan_check.py`, which re-derives every count and
classification in §2–§4 from `inventory.json` and the live folder rather than reading the plan for
plausibility. It found **two false figures in plan v1**, both now corrected above:

1. *"15 Temp files byte-identical to a file already in the vault"* — the measured number is **14**;
   the fifteenth (`Röststyrning i industriella miljöer (1).pdf`) duplicates the other **Temp** copy of
   a file that is itself new. The count of files removed from Temp is still 15; the sentence was wrong,
   not the action. §2a is reworded.
2. *"31 existing source documents"* — the measured number is **30**. The §3 arithmetic
   `31 + 9 − 3 = 37` was right by accident: the real sum is `30 + 9 − 3 + 1` (the blank template
   copied in from the raw tree). §3 now shows the table and the `.md` reconciliation, and §8's
   pairing criterion was rewritten as a set comparison because no total can carry this.

Everything else it checked passed: all 14 duplicate classifications confirmed md5-identical to the
named file; Temp fully partitioned (14 + 1 + 9 = 24); the 37 proposed names unique, Windows-legal and
all ≤ 100 characters; the longest resulting path **209** characters against the 260 limit; all 115
image links already `../assets/…` so a same-depth move needs no rewrite; no asset name collides with
a new stem; and the three assets the plan deletes are exactly the three that become orphans.

**A reference scan over the whole vault** (grep for `Filer/Canvas`, `Filer\Canvas`, `AI-optimerad`
across every `.md`) confirms the plan's claim: of 24 files that mention these paths, the only one that
names an **HT100X** file is the course `_index.md` (three code-span paths, §7). Every other hit belongs
to another course or is prose about the convention.

### Open items that are the author's call, not mine

1. **RESOLVED by F112 (2026-10-30).** His own proposal draft sat in a folder the standard reserves for
   other people's files (`Meta/Vault Standard.md` §4). The author then supplied the **approved**
   proposal, so `Filer/Eget arbete/` was created, `**/Filer/Eget arbete/` added to `.gitignore`, the
   approved version placed there with a faithful Markdown twin, and the August draft deleted. The
   original text of this item is kept below because the reasoning still applies to item 3.

   *Was:* `Meta/Vault Standard.md` §4 says `Filer/Canvas/` is *"only for files that came from someone
   else; anything you wrote belongs in the four category folders"*. `Förslag på examensarbete-2.docx`
   is his own filled-in draft. But moving it to any other `Filer/` subfolder would take it **out of
   `.gitignore`'s `**/Filer/Canvas/`** and into a public repository — and it contains a personnummer.
   So this plan **keeps it where it is**, renames it to say plainly that it is his own superseded
   draft, and flags the conflict rather than resolving it silently. The options are: leave it (status
   quo), move it to the raw tree beside the current 2026-09-23 proposal, or add a `.gitignore` entry
   for a new `Filer/Eget arbete/`. **Not deleting it either way** — deleting his own work is not a
   decision an agent should take.
2. **Three superseded documents are deleted, not archived.** An `_Arkiv/` subfolder would keep the
   August snapshots of the two Canvas pages and the 2025 library deck. The plan deletes them because
   a stale snapshot that an AI reads as current is the specific failure this whole exercise exists to
   prevent, and Drive's cloud trash plus the §8 backup make it recoverable. If he would rather keep
   them, one folder and two lines in the guide is all it costs.
3. **Asset filenames keep their pre-rename prefixes.** `Exempel3_1___page_96_Figure_1.jpeg` will sit
   under a document now called `Exempelrapport 2017 - …`. Renaming all 115 means 115 link rewrites for
   cosmetic gain, so the plan documents the mapping in the guide instead. Low risk, visible oddity.

### Round 2 — the premise review, and the gap it found

A premise-lens reviewer was given the author's situation and goal and **not** the rules, and asked only
whether this is the right thing to build. Verdict **PROCEED**, with one in-scope gap worth more than
the rest of the review:

> *"The plan itself proves Canvas pages change mid-course (Aug→Oct edits), and his thesis runs
> Nov–Feb, so more changes are certain. It produces a point-in-time snapshot […] but there is no
> stated 'when Canvas updates, do X' step."*

That is correct and it is the difference between a tidy folder today and a folder that is still true in
January. **§10 is the answer**, and the guide carries the same procedure so the next agent finds it
without reading this plan.

The reviewer also confirmed, on the questions it was asked: the question→file table in §7 is keyed on
the questions actually asked during a thesis; the process-order folders match how a student navigates
even though two folders hold only two files each; and the new names carry type, content, disambiguator
and date where the old ones (`förslag3.pdf`, `Ex_paper.pdf`, `HT100X-20262 (1).pdf`) carried nothing.

---

## 10. Keeping it true — the refresh procedure

Canvas changed three of these documents between August and October, which is how this work started.
It will change again before the thesis is handed in. So the procedure is part of the deliverable:

1. Download the changed page or new file from Canvas into `Filer/Canvas/Temp/` — the same inbox as
   this time, which is why `Temp/` is removed rather than renamed: an empty inbox means nothing is
   pending.
2. Run `python _work\s01_inventory.py` then `_work\s06_plan_check.py` from
   `C:\dev\pdf2md\out\HT100X_Canvas\`. The first re-measures every file in both trees; the second
   re-partitions `Temp/` into *byte-identical to something kept*, *Temp-internal duplicate* and
   *new or changed*, and prints the three lists. Nothing needs to be decided by eye.
3. For anything in the *new or changed* list, `_work\s02_compare.py` gives the word ratio, the 3-gram
   Jaccard and the line-level diff against its predecessor — that is what decides whether it is a new
   version (replace, record `supersedes:`) or a different document (keep both, name the difference).
4. Convert with `_work\s08_stage_convert.py` (add the new md5 prefix and a short ASCII stem to its
   `PREFIX_STEM` map), then deploy with the same scripts used here.
5. Update `_AI-GUIDE.md`'s date table and its *Senast uppdaterad* line, and bump the superseded
   document's row.

The scripts are re-runnable and select files **by md5**, never by filename, so a re-run is safe and a
Swedish filename cannot break it. This is written into the guide as *Så håller du mappen aktuell*.
