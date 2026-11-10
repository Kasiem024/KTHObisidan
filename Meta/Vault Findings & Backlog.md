---
tags:
  - meta
description: "Ändringslogg och avvikelsespårning för vaultet (F1–F115): vad som var fel, vad som gjordes och hur det verifierades."
---
# 🧾 Vault Findings & Backlog

Complete record of every issue found in the full read-only audit of **2026-08-17**.
Nothing here is fixed automatically — this is the to-do list. Companion documents:
`Meta/Vault Standard.md` (the rules) and `llms.txt` (the AI entry point).

Scope of the audit: 725 files / 526 Markdown / **501 content notes** (excluding
`.obsidian`, `.trash`, templates, Excalidraw drawings).

Priority key: **P1** = mechanical + safe, do first · **P2** = needs a decision or
touches filenames/links · **P3** = config, workflow, or judgement calls.

---

## 📌 Progress log

### 🗂️ 2026-08-26 (17) — CANVAS-MATERIAL FÖR HI1031 + HI1032

Extended the `Filer/Canvas/` pattern (see the third-party-material finding under P3) from
HT100X to **HI1031** and **HI1032**, now that their Canvas PDFs are converted to AI-optimized
Markdown. Each course's `Filer/Canvas/` was organised into thematic subfolders plus an
`AI-optimerad Markdown/` folder and deployed to both the vault and the raw `G:\My Drive\KTH`
tree. HI1031: `Kursinformation/` + `Tentor/` (5 md). HI1032: `Laborationer/` /
`Föreläsningar och artiklar/` / `Kursinformation/`, keeping the source's own `Gamla Tentor/` +
`Lösningar till boken/` (34 md + 210 images). Gitignored (`**/Filer/Canvas/`) and out of the
audit's scope — audit still **clean** (561 in scope of 702 markdown files). Markdown-lint
hygiene (pinned `markdownlint-cli2@0.18.1`) left only heading-structure rules
(MD001/MD025/MD024), 0 broken image links. `Vault Standard.md`'s "only HT100X has one" line was
corrected to name all three. Conversion tooling and the full record live in the separate
pdf2md repo (`CONVERSION_LOG.md` §48).

### 🧹 2026-08-19 (16) — MARKDOWN LINTING (F52)

Linted all 500 lintable notes: **767 violations → 0**. 745 of those were fixed mechanically
across 213 notes, 10 more by hand in the same pass, and the last 12 needed judgement and were
done separately — see F52 for the per-rule breakdown. The linter's
defaults needed correcting first — MD011's 8 "reversed links" were Templater expressions,
and MD034's auto-fix genuinely **broke the course template** by splitting a `<% %>`
expression out of a URL (caught and repaired). Excalidraw and templates are now excluded
properly; `.markdownlintignore` turned out to be inert, which had silently linted 36 extra
files. The seven subject MOCs were restructured onto the `# → ## → ###` shape the three year
MOCs already used, so all ten now match. Removed 3 orphaned `<!--SR:-->` comments on request:
1265 → 1262 markers, 0 orphans left, every separator count unchanged, build identical.

### 🃏 2026-08-19 (15) — FLASHCARDS + .KIRO (F50, F51 done)

The flashcard separators must **not** be normalised — `;;` and `??` are the reversed forms and
rewriting them would delete half the deck. The real defect was that **34 notes keep their cards
outside a `## Flashcards` heading** and so published raw `::` syntax; my earlier "0 raw syntax"
check had been scoped too narrowly to see them. The transformer now converts cards anywhere in
a note: leaks 34 → 0, callouts 686 → **1,965**. Also fixed 5 notes with `=this.file.name` as
their H1. Both repos gained a `.kiro/` folder with steering, guard hooks and one agent each.
Nothing open.

### 🧹 2026-08-19 (14) — HOUSEKEEPING (F49 done)

Renamed the `Värdekejda` image at source with both references updated, deleted the merged
`wip/flashcards` branch from both remotes, and added `tools/slim-svg.mjs` to the CI build so
the Excalidraw pages shrink ~23% (site ~105 MB → ~90 MB). The slimming under-delivered
against my 40–50% estimate — coordinates averaged only 3.36 decimals, so integers were
needed to reach 18%. Nothing open.

### 🎯 2026-08-19 (13) — EXAM PRIORITY MAP (F48 done)

`Atlas/Tenta-prioritering.md` ranks concepts by how many distinct question sets reference
them, as a worklist for writing `## Tenta-fokus` (42 of 352 have one; 225 exam-referenced
concepts do not). Built as **one** note, not 225 edits, because the `backlinks` panel
already shows each concept's references — what was missing is the ranking. Also corrects a
metric I got wrong earlier: counting occurrences instead of distinct notes turned 4 into
"39". The real range is 1–7. Nothing open.

### ♿ 2026-08-19 (12) — ACCESSIBILITY (F47 done)

Every image on the site published with `alt=""` — 183 images across 61 pages, invisible to
screen readers. All now carry alt text derived from the already-descriptive filenames, with
the course code dropped. Verified 183 `<img>` tags and **0 without alt**. Documented in the
Standard and enforced by a new `imageEmbedWithoutAlt` audit check. `robots.txt` was
considered and dropped: crawlers only honour it at the domain root, and this is a project
site on a subpath. Nothing open.

### 🔌 2026-08-19 (11) — PLUGIN REVIEW (F46 done)

Enumerated the entire Quartz plugin ecosystem from the npm registry: 53 packages carry the
`quartz-plugin` keyword, 50 of them official, and only **2** third-party packages exist at
all. 49 of the scope's 52 are already installed, so there is nothing meaningful left to add.
Nothing installed or enabled, by the owner's decision — including `stacked-pages`, which was
the one genuine candidate. Also corrected the provenance of the "860 themes" figure and
retired a wrong assumption that the course index pages were dead ends. Nothing open.

### 📚 2026-08-19 (10) — DOCS + ENFORCEMENT (F43, F44, F45 done)

The templates were contradicting the Standard: `Begrepp Template.md` used `**Flashcards:**`
as a bold label, so every **new** concept note would have published its cards as raw `::`
syntax. All seven templates rewritten. The Standard's own concept-note section was written
from memory and has been corrected against a measurement of all 352 concept notes
(`Tenta-fokus` is optional at 12%, not standard; bold-first definitions are not house
style). The audit now enforces `description` and the Flashcards-last invariant, which
found 2 real gaps, and a re-check of all 490 descriptions found 5 genuinely bad ones
(citation text, a heading, a dangling clause, a wrap-truncation) now fixed. `llms.txt`,
`README.md` and the Health Report updated; the Quartz repo gained `PROJECT-NOTES.md`.
Nothing open.

### 📈 2026-08-19 (9) — CONTENT DEPTH + SITE POLISH (F40, F41, F42 done)

Every note in scope now carries a `description` (315 → **488 of 506**; the 18 without
are the scope-excluded `excalidraw` notes). Empty `## Kopplat till` sections went
**129 → 29**, with 319 evidence-based links added across 100 notes and the remaining 29
honestly left alone. Site: `recent-notes` and `tag-list` enabled, footer repointed at
own repos, two unused plugins switched off, empty section headings hidden, term order
now fully reverse-chronological. Nothing open.

### 🎴 2026-08-19 (8) — FLASHCARDS + TERM SORT (F38, F39 done)

Flashcards now render as **collapsible callouts** instead of being hidden: 316 of 326
pages, 686 cards, **0 pages left showing raw syntax**. Five different card formats had
to be handled — see **F38**. The explorer term sort turned out to be **broken** rather
than unverified (it is serialized to the browser and referenced enclosing scope plus an
esbuild helper); fixed in **F39**. Nothing open.

### 🌐 2026-08-18 (7) — PUBLISHING: vault made Quartz-safe (F35, F36 done)

Quartz v5 publishing set up at `C:\dev\KTHObsidianQuartz`. A real build (489 files →
1398 output files) revealed three site-only defects, all fixed: the in-body Dataview date
line on **450 notes**, the `_index` page titles on **all 24 courses**, and 4 protocol
`Tid:` fields. Details in **F35**. Then **F36**: 189 math spans across 31 files rewritten
with `\text{}`, taking the KaTeX warning count from **456 to 0**. Nothing open.

### 🎉 2026-08-18 (6) — AUDIT IS CLEAN

`Vault-Audit.ps1` reports **no deviations from the standard** (469 notes in scope).
F9, F24 closed; F10 left in place at the user's request (they will remove those files
themselves). All items were done or parked as of that point; F36 opened later the same
day during the publishing work.

**2026-08-18 (5) — F15, F29 closed. `brokenWikilinks` is now 0.**
Audit baseline is a single deviation: `missingTypeTag 4` (F9-rest, awaiting your decision).

**2026-08-18 (4) — F6, F18, F20, F30 closed; F8 closed as out-of-scope.**
Audit baseline is now **only 2 deviations**, both awaiting your decision:
`brokenWikilinks 13` (F15 — 9 unwritten concept notes) and `missingTypeTag 4`
(F9-rest — the 2026 Höst landing notes). Everything else reports clean.

**2026-08-18 (3) — VISUAL UNIFORMITY + LITERATURE NAMING:** F31, F32 closed (below).

**2026-08-18 (2) — FOLDER SCHEME MIGRATION + FILENAME STANDARD:** F12, F13, F14 closed.
See those items for detail. 278 files moved, 54 renamed, 0 collisions, 0 data loss.

**2026-08-18 — closed:** F1, F2, F3, F4, F5, F7, F16, F17, F21, F27, F28 · F10 (scope
documented), F11, F19, F25 · F9 (14 of 18), F22 (verified clean — 0 mismatches).
Remaining open: F6, F8, F9-rest (4 landing notes), F11-verify (P1) · F15 (P2) ·
F18, F20, F23, F24, F26, F29, F30 (P3).

**Audit movement 2026-08-17 → 2026-08-18:** broken wikilinks 52 → 26 and unique broken
targets 36 → **10** (all known: the CM1005 PDF + 9 unwritten concept notes — **zero
path-based breakage**) · notes missing dates 224 → 44 (all intentional) · missing type
tag 32 → 11 · missing subject 123 → 7 · noH1 238 → **1** · non-conforming folders → **0** ·
casing violations 0 · out-of-vocabulary tags 0 · list-style frontmatter 0.
Every remaining violation is either an out-of-scope file (`Filer/Litteraturlista/`,
Excalidraw drawings) or a listed open item.

**Scope decision (dates, F1):** `created` / `updated` apply to **study notes under
`KTH/` only**. Generated and navigation files — the 24 `_index.md`, the Atlas MOCs,
`Dashboard`, `Vault Health Report`, `index.md`, `README.md` and `Meta/` docs — are
deliberately left without dates (they are not authored study content). This is why the
audit still reports ~43 notes "missing created"; that is expected, not drift.

---

## ✅ Already verified uniform (do not re-litigate)

Confirmed clean on 2026-08-17 — keep it that way:

| Check | Result |
| --- | --- |
| Tag casing violations | 0 |
| Tags outside the controlled vocabulary | 0 |
| Frontmatter tag style | 100 % inline array on 2026-08-17. **Superseded by F105:** the standard is now YAML list form, reported by `inlineStyleTags` |
| Duplicate tags inside a note | 0 |
| Leftover `=dateformat(this.file.…)` expressions | 0 |
| Courses with `_index.md` | 24 / 24 |
| Study notes missing `KTH` / year / course-code / subject tag | 0 (except 4 junk files, see F10) |
| Notes missing an H1 heading | 4 (all non-study, see F20/F21/F24) |

---

## P1 — Mechanical and safe

### F1. ✅ DONE (2026-08-18) — 235 notes had no `created` / `updated` dates

**Resolved:** 184 study notes backfilled (`created`/`updated` seeded from filesystem
dates + body mirror line). Coverage went 267 → 451 notes. Per the scope decision above,
`_index.md` / MOCs / Dashboard / `index.md` / `README.md` / `Meta` docs were
intentionally excluded. Backups: `%TEMP%\kth_f1_backup`.
Two files were skipped for having no frontmatter: `HH1802/Begrepp/Untitled.md` (see F27)
and `HI1031/…/Litteraturlista/FIX_PLAN.md` (see F10).

<details><summary>Original finding</summary>

The date convention was only ~53 % applied: **267 notes had it, 235 did not**
(224 of those study notes). Only notes that previously had the old Dataview
date block were converted.

Breakdown of notes missing dates:

| Location | Count |
| --- | --- |
| 2024 Vår / CM1005 Extern Redovisning | 130 |
| 2026 Vår / HI1029 Algoritmer och Datastrukturer | 25 |
| 2026 Vår / HE1033 Kommunikationsnät | 21 |
| Atlas | 11 |
| 2024 Vår / ME1003 | 6 |
| 2026 Höst / HI1031 | 6 |
| Ericsson | 6 |
| 2026 Höst / HI2002 | 3 |
| (vault root) | 3 |
| Meta | 2 |
| 2024 Höst / HI1024 · 2026 Höst / EN2720 · 2026 Höst / HI1032 | 2 each |
| 13 other courses | 1 each (the `_index.md` files) |

</details>

### F2. ✅ DONE (2026-08-18) — Folder typo `Billagor`

`KTH/2024 Vår/HU1801 Industriell Marknadsföring/Billagor` renamed to `Bilagor`
(folder was empty; no note linked to it, so no links needed updating).

### F3. ✅ DONE (2026-08-18) — 8 MOC links pointed to old, pre-rename filenames

All 8 link targets were updated to the current filenames. The table below is kept as the
historical record of what was repaired (and as a warning for F13):

| In file | Broken link target | Actual current file |
| --- | --- | --- |
| `Atlas/Hårdvara MOC` | `…/HE1026 Digitalteknik/Lektioner/12-02 Föreläsning 14 HE1026` | `2024-12-02 - HE1026 - Föreläsning 14.md` |
| `Atlas/Hårdvara MOC` | `…/HI1025 Operativsystem/Föreläsningar/03-17 HI1025 Föreläsning 1` | `2025-03-17 - HI1025 - Föreläsning 1.md` |
| `Atlas/Ekonomi MOC` | `…/HH1802 …/Lektioner/05-21 Lektion HH1802` | `2024-05-21 - HH1802 - Lektion.md` |
| `Atlas/Ekonomi MOC` | `…/HU1801 …/Lektioner/04-09 Lektion HU1801` | `2024-04-09 - HU1801 - Lektion.md` |
| `Atlas/Ekonomi MOC` | `…/HU1801 …/Lektioner/03-18 Lektion HU1801` | `2024-03-18 - HU1801 - Lektion.md` |
| `Atlas/Databaser MOC` | `…/HI1030 Databasteknik/Föreläsningar/10-27 HI1030 Föreläsning 1` | `2025-10-27 - HI1030 - Föreläsning 1.md` |
| `Atlas/Programmering MOC` | `…/HI1027 …/Föreläsningar/08-26 Föreläsning 1 HI1027` | `2025-08-26 - HI1027 - Föreläsning 1.md` |
| `Atlas/Programmering MOC` | `…/CM1008 …/Föreläsningar/03-26 CM1008 Föreläsning 4` | `2025-03-26 - CM1008 - Föreläsning 4.md` |

**Fixed by:** updating the link targets in the 4 MOC files (Hårdvara, Ekonomi,
Databaser, Programmering).

### F4. ✅ DONE (2026-08-18) — `Atlas/Dashboard.md` had no frontmatter

Added `tags: [MOC, meta]`, matching the 10 MOCs.

### F5. ✅ DONE (2026-08-18) — Dashboard linked to a non-existent Vault Health Report

Created `Atlas/Vault Health Report.md` — a live Dataview health page that flags notes
missing a subject tag, type tag, `KTH` tag or dates, plus orphans, broken links and a
per-course note count. The Dashboard link now resolves, and future drift surfaces
automatically instead of needing a manual audit.

### F6. ✅ DONE (2026-08-18) — links to a PDF that appeared to be missing

The PDF was never missing — it had simply been **renamed twice**, leaving links pointing
at dead names:

1. `Den nya affärsredovisningen Per Arvidson, Thomas Carrington, Gustav Johed 2018.pdf`
2. `Den nya affärsredovisningen CM1005.pdf`
3. `Den Nya Affärsredovisningen 2018 Edition 21.pdf` ← current (per F32)

**22 references across 16 files** were repointed to the current name: 13 `Begrepp` notes,
1 lecture note, and 3 Excalidraw drawings (which referenced both older names in their
text elements *and* their embedded JSON). Page anchors and selection ranges
(`#page=105&selection=27,0,27,10`) and the citation-style aliases were preserved.
Backups: `%TEMP%\kth_f6_backup`. This removed the last cluster of broken links —
`brokenWikilinks` dropped 26 → 13 (the remainder is all F15).
<details><summary>Original finding</summary>

Target: `Den nya affärsredovisningen CM1005.pdf`, referenced from 13 CM1005 notes:
`BAS-kontoplan`, `Dubbel Bokföring`, `Intäkt`, `Utbetalning`, `Utgift`, `Kostnad`,
`T-Konton`, `Inbetalning`, `Inkomst`, `Preliminär Skatt`, `Varutransaktion`,
`Semesterlön`, `Lektioner/02-19 Lektion CM1005`.
**Fix:** add the PDF to the course `PDFs` folder, or convert the links to plain text
citations.

</details>

### F7. ✅ DONE (2026-08-18) — Study note with two H1 headings

`KTH/2026 Vår/HF1012 Matematisk Statistik/Anteckningar/LABA Begrepp 1.md` — the second
heading (`LABA Begrepp - Kategori 1 (Grundläggande)`) was demoted to `##`.
Verified against the pre-edit backup that **both H1s pre-existed** the 2026-08-17 work;
the H1 script correctly skipped this file.
(Remaining multi-H1 files are the OCR/working/Ericsson files in F10/F24 — lower priority.)

### F8. ✅ CLOSED (2026-08-18) — not applicable

`Ericsson/Overview.md`, `Ericsson/Onboarding.md` have frontmatter but no tags. Since
`Ericsson/` is out of scope per `Meta/Vault Standard.md` §6 (work notes, not coursework),
this is not a standard violation. The audit script now excludes `Ericsson/`, so these no
longer appear. Reopen only if you decide work notes should get their own tag vocabulary
(F24).

### F9. ✅ DONE (2026-08-18) — notes with no note-type tag

**Resolved (14 on 2026-08-18):** `tenta` added to the 6 `Instuderingsfrågor…` notes
(HI1024, CM1005, ME1003 ×4); `övrigt` added to the 3 `Generella Anteckningar` notes,
`Instruktioner HE1028`, and `Protokoll 1–4 från Gruppmöte`.
Backups: `%TEMP%\kth_f9_backup`.

**Resolved (last 4) — landing notes merged into `_index.md`:** the four 2026 Höst courses
had both a curated landing note and a generated index, i.e. two hubs per course that
would drift apart. Decision: **merge**. Each `_index.md` now carries the curated
Kursinfo (hp, period, startdatum, examination) inside its `> [!info]` callout, plus
`## 📚 Litteratur` (with ISBNs) and `## 🔗 Länkar` (MOC links), while keeping the five
standard Dataview sections unchanged. The landing notes' subject tags were folded into the
index frontmatter (e.g. `[index, EN2720, KTH, nätverk, säkerhet, year2026]`), which also
makes the course indexes discoverable from the subject MOCs.

6 inbound links were repointed first (4 in `Atlas/2026 MOC`, 2 in `Atlas/Nätverk MOC`),
then the 4 landing notes were deleted — only after verifying every index contained the
merged content and that 0 inbound links remained. Backups:
`%TEMP%\kth_f9_landing_backup`. There is now exactly **one hub per course**.

<details><summary>Original list of 21</summary>

- `2024 Höst/HI1024/Anteckningar/Instuderingsfrågor och Svar TENA HI1024`
- `2024 Vår/CM1005/Anteckningar/Instuderingsfrågor Ten Del C CM1005`
- `2024 Vår/CM1005/Anteckningar/Generella Anteckningar CM1005`
- `2024 Vår/ME1003/Anteckningar/` → `Instuderingsfrågor och Svar Kap 1-7`, `Kap 8-9`,
  `Kap 10-12`, `Kap 14-16`, `Generella Anteckningar ME1003`
- `2025 Vår/HE1028/Anteckningar/Instruktioner HE1028`
- `2025 Vår/CM1008/Anteckningar/Protokoll 1–4 från Gruppmöte` (4 notes)
- `2026 Höst/` landing notes: `HI2002 Routing i IP-nät`, `EN2720 Etisk hackning`,
  `HI1032 Kommunikationssystem`, `HI1031 Distribuerade informationssystem`
  → these should probably be `index`
- the 4 junk files in F10

</details>

### F11. ✅ DONE (2026-08-18) — 12 folder wikilinks that could not resolve

Each of the 4 landing notes had a "📂 Undermappar" list of 4 folder wikilinks (Obsidian
cannot link a folder). Replaced with a cross-link to the course `_index` plus a Dataview
listing of the course's notes — self-maintaining and no longer broken. This accounted for
most of the broken-link drop (43 → 27).
**Verify in Obsidian:** confirm the new Dataview lists render (they are empty until the
2026 Höst courses have notes, which is expected).

### F10. ✅ DONE (2026-08-20) — conversion tooling removed, literature files renamed

**Decision:** leave everything in `Filer/Litteraturlista/` untouched. The user will
delete what they no longer need themselves. **Do not touch these files.**
They are out of scope per `Meta/Vault Standard.md` §6, so they do not affect the audit.
**Update 2026-08-18 (late):** the other agents **moved their pdf2md work out of Google
Drive**. The pipeline is no longer run from inside the vault, but **6 files remain**:

`KTH/2026 Höst/HI1031 …/Filer/Litteraturlista/`
- `CONVERSION_INSTRUCTIONS.md`, `CONVERSION_INSTRUCTIONS_THIS_LAPTOP.md`,
  `CONVERSION_LOG.md`, `FIX_PLAN.md` — process docs for a pipeline that now lives elsewhere
- `Distributed Systems Concepts and Design 2012 Edition 5.opt.md` (3.1 MB)
- `VAULT_CHANGES_CONTEXT.md` — the handoff note written for those agents

`KTH/2026 Höst/HI2002 …/Filer/Litteraturlista/`
- `CCNP and CCIE Enterprise Core ENCOR 350-401.opt.md` (1.9 MB)

**Decision needed now that the work has moved out:**
- The 4 tooling docs + `VAULT_CHANGES_CONTEXT.md` are stale process documentation →
  move them to the external project, or delete them from the vault.
- The 2 `*.opt.md` book conversions are arguably **useful study material** (searchable
  book text). Keep them in `Filer/Litteraturlista/` (already out of scope for the
  standard), or move them out with the rest of the pipeline.
- They are the sole remaining cause of the ~6 raw-audit "violations" (see F30).

⚠️ **History:** three `CONVERSION_*.md` files were deleted in error on 2026-08-17 and
restored by the user from Google Drive trash. Ask before deleting anything here.

<details><summary>Original finding (reclassified from "junk")</summary>

`KTH/2026 Höst/HI1031 …/04 Kursinfo & Tenta/Litteraturlista/`
- `FIX_PLAN.md` (9 KB) — "Fix & Optimization Plan — pdf2md books", status *PREP ONLY*,
  written 2026-08-17. An active working document.
- `CONVERSION_LOG.md` (19 KB) — conversion history and measurements
- `CONVERSION_INSTRUCTIONS_THIS_LAPTOP.md` (12 KB) — annotated plan
- `CONVERSION_INSTRUCTIONS.md` (3 KB)
- (alongside `Distributed Systems … 5th Edition.pdf`, 5.8 MB)

`KTH/2026 Höst/HI2002 …/Litteraturlista/CCNP and CCIE Enterprise Core ENCOR 350-401.ai.md`
— a ~1.95 MB OCR text dump produced by the Text Extractor plugin (5 H1s, no frontmatter).

⚠️ **History:** the three `CONVERSION_*.md` files were deleted in error on 2026-08-17 and
restored by the user from Google Drive trash. Do not delete anything in this folder.

These 6 files are the sole remaining cause of the "missing KTH/year/code/subject" and
several multi-H1 counts. **Partly resolved (2026-08-18):** the preferred option was
implemented — `Meta/Vault Standard.md` §6 now declares `**/Litteraturlista/**` and
`*.ai.md` out of scope, and `Atlas/Vault Health Report.md` excludes them from every
query. **Still open:** decide whether to *move* the tooling docs to `Meta/` (they are
process docs, not course content). Until then they will keep appearing in raw
whole-vault audits that do not apply the exclusions.

</details>

### F11-old. (superseded — see F11 above)

The four 2026 Höst landing notes each linked to their 4 category folders. Fixed.

---

## P2 — Structural: needs a decision, touches filenames/links

### F12. ✅ DONE (2026-08-18) — three competing folder schemes unified

**New standard — exactly 4 category folders, created on demand:**
`Anteckningar/` · `Begrepp/` · `Filer/` (+ `Filer/Litteraturlista/`) · `Föreläsningar/`

What changed:
- `Lektioner/` merged into `Föreläsningar/` (the year-based split is gone; the
  `lektion` / `föreläsning` / `övning` **tag** now carries the distinction).
- `Bilagor/` + `PDFs/` + `Journal/` + `Excalidraw/` merged into `Filer/` — one place
  for all 191 attachments, and notes are cleanly separated from binaries.
- The numbered `01–04` scheme (2026 Höst) was dropped; it was empty scaffolding
  (`01`, `02`, `03` were empty in all 4 courses).
- `Litteraturlista` normalised to `Filer/Litteraturlista/` in all 13 courses that
  have literature.
- **161 empty folders removed**, so a course now only shows folders it actually uses.
- Rationale for no numbering: numbers bake ordering into paths, so re-ordering breaks
  links; with 4 folders alphabetical order is enough.

Result: **0 non-conforming folders** across all 24 courses.
Documented in `Meta/Vault Standard.md` §4 and `llms.txt`.
⚠️ **Note:** the empty-folder sweep also deleted `KTH/Kurs Mapp Mall` (it consisted
only of empty folders — no files lost). It was **recreated** with the new 4-folder
skeleton plus `Filer/Litteraturlista`.

<details><summary>Original finding (three schemes)</summary>
| Scheme | Courses | Folder names |
| --- | --- | --- |
| 2024 (8 courses) | HE1026, HF1005, HF1006, HI1024, CM1005, HH1802, HU1801, ME1003 | `Lektioner`, `Begrepp`, `Anteckningar`, `Bilagor`, `Journal`, `Excalidraw`, `PDFs` |
| 2025 + 2026 Vår (12) | CM1000, HI1027, HI1030, SF1686, CM1008, HE1028, HF1201, HI1025, HE1033, HF1012, HI1029, HI1039 | `Föreläsningar` (instead of `Lektioner`), otherwise as above |
| 2026 Höst (4) | EN2720, HI1031, HI1032, HI2002 | `01 Föreläsningar`, `02 Begrepp & Frågor`, `03 Labb & Projekt`, `04 Kursinfo & Tenta` |

Distinct counts: `Begrepp` 20 · `Anteckningar` 20 · `PDFs` 20 · `Bilagor` 19 ·
`Excalidraw` 13 · `Föreläsningar` 12 · `Journal` 12 · `Lektioner` 8 · numbered set 4 each.

`Lektioner` vs `Föreläsningar` is partly legitimate (lessons vs lectures), but it is
applied by year rather than by content type. **Decision needed:** pick one scheme
(the numbered one from `KTH/Kurs Mapp Mall` is the newest and sorts predictably) and
migrate, or formally document the per-era split as intentional.
⚠️ Renaming folders breaks every path-based wikilink and every `FROM "path"` Dataview
query inside the affected `_index.md` files — must be done together.

</details>

### F13. ✅ DONE (2026-08-18) — one lecture-filename convention

All dated session notes now use **`YYYY-MM-DD - CODE - Type`**
(e.g. `2024-10-28 - HE1026 - Föreläsning`, `2024-04-16 - HH1802 - Lektion`).
- **54 files renamed** from the year-less `MM-DD Type CODE` form.
- **54 H1 headings synced** to the new filenames (they had kept the old titles —
  including the 12 files renamed earlier, whose H1s were already stale).
- **14 inbound links rewritten** across 5 files (MOCs + self-references); done in the
  same pass as the folder move so nothing was left half-updated.
- Verified afterwards: **zero path-based broken links** remain.
Documented in `Meta/Vault Standard.md` §4 ("Note file naming").
**Exempt:** the 12 `*.excalidraw.md` drawings in `Filer/` keep their original
`MM-DD …` names — they are attachments, not session notes.

### F14. ✅ DONE (2026-08-18) — double spaces in filenames

Fixed automatically by the F13 rename (whitespace is collapsed), including
`10-28  Föreläsning HE1026` and `10-29  Föreläsning HE1026`, plus two H1 headings that
also contained double spaces.

### F31. ✅ DONE (2026-08-18) — all 4 folders now exist in every course

The migration created folders on demand, which left some courses showing only 1–2 of the
four. Per user preference for **visual uniformity**, **47 missing folders** were created
so all 24 courses now show `Anteckningar` · `Begrepp` · `Filer` · `Föreläsningar`.
Verified: **0 courses missing any folder**. `Meta/Vault Standard.md` §4 updated to state
that all four always exist, even when empty.

### F32. ✅ DONE (2026-08-18) — one naming convention for all course literature

Determined the dominant format from the existing 28 files, then applied it everywhere.

**Convention: `<Titel> <År> [<Region>] Edition <N> <Författare>`**
Evidence for the choice: year-before-edition **10 files** vs edition-before-year 4;
`Edition N` **8 files** vs `Nth Edition` 6; author last in every file that names one.

**13 files renamed**, e.g.
- `Calculus A Complete Course 9th Edition 2018 Robert A. Adams` → `… 2018 Edition 9 Robert A. Adams`
- `Databases Illuminated 4th Edition 2022 Catherine M. Ricardo` → `… 2022 Edition 4 …`
- `Data Communications and Networking 2013 5th Edition` → `… 2013 Edition 5`
- `Miljöteknik För en Hållbar Utveckling 2a Upplagan` → `… Edition 2`
- `C Programming 2008 Editiion 2 K N King` → typo `Editiion` fixed
- `Operating Systems Three Easy Pieces HI1025` / `Arbete och Teknik … HF1201` → course
  code dropped (the folder already implies the course)
- two `Principles of Marketing …` files had **trailing spaces** removed
- the paired `Distributed Systems … .opt.md` conversion was renamed alongside its PDF

Verified afterwards: **0** files with `Nth Edition`, `Upplagan`, the `Editiion` typo,
trailing spaces, or embedded course codes.

⚠️ **Check your pdf2md pipeline:** 4 filename references were updated inside
`CONVERSION_INSTRUCTIONS.md` and `CONVERSION_INSTRUCTIONS_THIS_LAPTOP.md`, but if any
script **outside** the vault hardcodes the old PDF names it will need updating.
Book conversions (`*.opt.md`, `*.ai.md`) were deliberately **not** text-edited, so the
books' own title pages still read e.g. "5th Edition" — that is book content, not metadata.

**Scope note:** this covered `Filer/Litteraturlista/` (course textbooks). The seminar
reading PDFs in `HF1201/Filer/SEM1–SEM5` are academic articles in author-year citation
style (e.g. `Malmodin et al 2014 - Life Cycle Assesment of ICT.pdf`) and were left alone
— tell me if you want those standardised too.

### F30. ✅ DONE (2026-08-18) — audit is now a permanent script with scope exclusions

Saved as **`Meta/Obsidian Plugins/Scripts/Vault-Audit.ps1`** (no longer a throwaway in
`%TEMP%`). Run it any time:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "Meta\Obsidian Plugins\Scripts\Vault-Audit.ps1"
```

Add `-Detail` to list offending files; `-Root <path>` if auto-detection fails (it walks
up from the script until it finds `KTH/`).

It checks frontmatter, tag casing + vocabulary, duplicate tags, `created`/`updated`,
H1 count, leftover Dataview date syntax, path-derived tags (KTH / year / course code /
type / subject), broken wikilinks, folder conformance, per-course `_index.md`, and
literature filename rules — and it applies the §6 scope exclusions
(`Litteraturlista`, `*.opt.md` / `*.ai.md`, `Ericsson/`, templates, `Kurs Mapp Mall`,
`_index.md`, notes tagged `excalidraw`, and navigation notes for the date checks).

**Baseline after this cleanup: only 2 deviations**, both tracked and awaiting decisions —
`brokenWikilinks 13` (F15) and `missingTypeTag 4` (F9-rest). Everything else is clean, so
any new number is real drift.

### F15. ✅ DONE (2026-08-18) — all broken concept links resolved

**Key finding:** most of these were **not missing notes** — they were links to notes that
already existed under fuller names. Writing new notes would have created duplicates.

**Repointed to existing notes (5 targets):**

| Broken link | Actual existing note |
| --- | --- |
| `Instickssortering` | `Instickssortering (Insertion sort)` |
| `Urvalssortering` | `Urvalssortering (Selection sort)` |
| `IPv4` | `IPv4 och IPv6` |
| `CIDR Notation` | `Subnätning och CIDR` |
| `Big O Notation` + `Tidskomplexitet (Big O) - Snabbguide` | `Tidskomplexitet (Big O)` (the two duplicates collapsed into one link) |

Links use the alias form (`[[Instickssortering (Insertion sort)|Instickssortering]]`) so
the display text stays short.

**Written from scratch (3 notes, HE1033 / nätverk):**
- `Begrepp/RIP.md` — distance vector, hop count, 15-hop limit, RIPv1/v2/ng,
  count-to-infinity + split horizon / route poisoning / hold-down, UDP 520, vs OSPF
- `Begrepp/HTTP.md` — client-server, stateless, TCP 80 / HTTPS 443, methods, status-code
  classes, HTTP/1.0 → 1.1 keep-alive → 2 multiplexing → 3 over QUIC
- `Begrepp/Sliding Window.md` — window mechanics, Stop-and-Wait as $W=1$, Go-Back-N
  $2^k-1$ vs Selective Repeat $2^{k-1}$ (matching the formulas already in
  `ARQ-protokoll`), throughput $\frac{W \cdot L}{RTT}$, TCP receive window

All three follow the house format exactly: frontmatter + `created`/`updated`, H1, date
mirror line, callout with two `> **Label:**` rows, `---`, `## Definition` with the term in
bold, `## Tenta-fokus`, `## Kopplat till`, and `## Flashcards` using the `::` / `(3)::`
delimiters. **Result: `brokenWikilinks` 13 → 0.**

<details><summary>Original finding</summary>
Normal Obsidian "planned notes", listed so they are not forgotten:

| Missing note | Referenced from |
| --- | --- |
| `Urvalssortering` (3×) | HI1029 `Stabilitet (Sortering)`, `Tidskomplexitet (Big O)` |
| `Instickssortering` (2×) | HI1029 `Stabilitet (Sortering)` |
| `RIP` (2×) | HE1033 `OSPF`, `Routing-principer` |
| `Big O Notation` | HI1029 `Tidskomplexitet Begrepp` |
| `Tidskomplexitet (Big O) - Snabbguide` | HI1029 `Tidskomplexitet Begrepp` |
| `IPv4` | HE1033 `Subnätning Begrepp` |
| `CIDR Notation` | HE1033 `Subnätning Begrepp` |
| `HTTP` | HE1033 `OSI-modellen` |
| `Sliding Window` | HE1033 `ARQ-protokoll` |

Note `Stabilitet (Sortering)` links `Instickssortering` and `Urvalssortering` twice each
— deduplicate while writing them.
**Fix:** write the notes, or unlink. (`tool.uv.index` in `Ericsson/EricAI.md` is a false
positive — it is code, not a wikilink.)

</details>

### F29. ✅ DONE (2026-08-18) — health report reviewed and Excalidraw excluded

User confirmed the report renders correctly in Obsidian. Per request, **all Excalidraw
drawings are now excluded** — they are special files, not authored notes. Verified that
all 17 `*.excalidraw.md` files carry `tags: [excalidraw]`, so every query now uses
`FROM "KTH" AND !#excalidraw` plus a `!contains(file.name, ".excalidraw")` guard (which
also catches `CM1008 Lean Canvas Grupp 10.md`, an Excalidraw drawing not named
`*.excalidraw.md`). `*.opt.md` was added to the exclusions at the same time, and the
report now points to `Vault-Audit.ps1` for the same checks outside Obsidian.

---

## P3 — Config, workflow, judgement

### F16. ✅ DONE (2026-08-18) — Linter timestamp rule enabled by user

`created` / `updated` now auto-update on save (Linter → *YAML timestamp*, keys `created`
/ `updated`, format `YYYY-MM-DD`, lint on save). The dynamic + AI-readable date design is
complete: values live in frontmatter, the body mirrors them via Dataview.

### F17. ✅ DONE (2026-08-18) — template folder paths verified after reload

`.obsidian/templates.json` → `Meta/Obsidian Plugins/Templates` and Templater's
`templates_folder` / `user_scripts_folder` → `Meta/Obsidian Plugins/…` survived the
reload (verified by reading the JSON back). Templates are reachable again.

### F18. ✅ DONE (2026-08-18) — `CM1008 Meeting Template` year now dynamic

`year2025` replaced with `year<% tp.date.now("YYYY") %>`. The `CM1008` course tag is kept
deliberately — it is a course-specific template.

### F19. ✅ DONE (2026-08-18) — `Föreläsning Template` course link now resolves

The template now emits a `**Kurs:**` wikilink to the course `_index.md`
(`KTH/<termin>/<kurs>/_index`) instead of a bare course code that matched no note.

### F25. ✅ DONE (2026-08-18) — `README.md` now points to the key entry files

Added frontmatter plus a "Var man börjar" table linking `llms.txt`,
`Meta/Vault Standard.md`, `Meta/Vault Findings & Backlog.md`, `Atlas/Dashboard.md` and
`Atlas/Vault Health Report.md`.

### F20. ✅ DONE (2026-08-18) — `NotebookLM Ideas.md` moved out of the vault root

Now `Meta/NotebookLM Ideas.md` with `tags: [meta, övrigt]`, an H1, and the scratch
content restructured into headed sections (topics + the draft Kiro prompt as a
blockquote). Verified 0 inbound links before removing the root copy. The vault root now
holds only `README.md`, `index.md` and `llms.txt`.

### F21. ✅ DONE (2026-08-18) — `index.md` oddities

Tag normalised from the quoted `"#nograph"` form to plain `nograph` (+ `meta`), and an
`# Index` heading added. **Still open:** decide whether `index.md` or
`Atlas/Dashboard.md` is the canonical entry point — both exist and overlap. `index.md`
is a static tag list; the Dashboard is the live Dataview version. Recommend keeping the
Dashboard and reducing `index.md` to a pointer (or deleting it).

### F27. ✅ DONE (2026-08-18) — empty stray note deleted

`KTH/2024 Vår/HH1802 …/Begrepp/Untitled.md` (0 bytes, created 2026-08-18) deleted with
the user's approval.

### F28. ✅ DONE (2026-08-18) — vault docs polluted their own audits

`Meta/Vault Standard.md` and `Meta/Vault Findings & Backlog.md` quote the syntax they
describe (`=dateformat(this.file.…)`, the `= this.created` mirror, double-bracket link
examples), which made naive audits count them as real violations and broken links.
Literal double-bracket examples have been reworded. **Remaining known false positives**
in any future audit — treat as expected, not drift:
- `leftoverOldDataviewDates` = 1 (`Vault Findings & Backlog.md` quotes the old syntax)
- `mirrorWithoutFrontmatterDates` = 2 (both docs quote the mirror line)

### F29-old. (merged into F29 above — done)

The report's Dataview queries were unverified when written; user confirmed 2026-08-18.

### F22. ✅ DONE (2026-08-18) — subject tags cross-checked, vault is clean

Every note's subject tags were compared against its course's expected subject(s):
**0 mismatches**. The `ekonomi`-in-a-programming-course error on
`Instuderingsfrågor TENA HI1024.md` (fixed 2026-08-17) was the only one.
Re-run this check after bulk tag edits. Reference map (a course may have several):
`programmering`: HI1024, HF1005, CM1008, HI1025, HI1027, HI1029, HI1039, HI1031 ·
`matematik`: HF1006, SF1686, CM1000, HF1012 ·
`ekonomi`: ME1003, CM1005, HU1801, HH1802 ·
`hårdvara`: HE1026, HE1028 ·
`nätverk`: HE1033, HI2002, HI1032, EN2720 ·
`databaser`: HI1030, HI1031 · `säkerhet`: EN2720 · `samhälle`: HF1201.

### F23. ✅ DONE (2026-08-18) — support folders no longer inconsistent

Obsolete after F12/F31: `Journal`, `Bilagor`, `PDFs` and `Excalidraw` no longer exist —
they were merged into `Filer/`, and all 24 courses now have the same four folders.

### F24. ✅ DONE (2026-08-18) — `Ericsson/` confirmed out of scope

User confirmed: `Ericsson/` is work, not coursework, and stays exempt from the vault
standard. It is listed in `Meta/Vault Standard.md` §6 and excluded by both
`Vault-Audit.ps1` and `Atlas/Vault Health Report.md`. The 6 work notes there keep their
own free-form structure; no action needed (closes F8 too).
6 work notes: 4 with no frontmatter (`New Backlog`, `Kiro Loop`, `prompts`, `EricAI`),
2 with frontmatter but no tags (`Overview`, `Onboarding`), 2 missing an H1, several with
multiple H1s. **Decision taken:** `Ericsson/` is now listed as out of scope in
`Meta/Vault Standard.md` §6 (it is work, not study), and the health report excludes it.
**Confirm** this is what you want — the alternative is giving work notes their own tag
vocabulary. Note these files still inflate counts in raw whole-vault audits.

### F25-old. (merged into F25 above — done)

`README.md` was minimal and undated. Resolved 2026-08-18.

### F26. ✅ DONE (2026-08-18) — `KTH/Kurs Mapp Mall` rebuilt to the new scheme

It previously used the numbered `01–04` folders, so every new course inherited a scheme
none of the existing courses used. It now contains exactly
`Anteckningar` · `Begrepp` · `Filer` (+ `Filer/Litteraturlista`) · `Föreläsningar`.

---

### F35. ✅ DONE (2026-08-18) — vault made publish-safe for Quartz v5

Setting up publishing at `C:\dev\KTHObsidianQuartz` (Quartz **v5.0.0**, branch `v5`)
exposed three defects that only showed up in the rendered site. Evidence came from an
actual build of this vault: 489 Markdown files → 1398 output files.

**1. The in-body date line was broken on every page (450 notes).**
The line paired `**Skapad:**` with the Dataview inline expression `= this.created`, and
`**Uppdaterad:**` with `= this.updated`. Quartz does not run Dataview, so it published as
the literal text `= this.created`, and it also leaked into the `og:description`
social-preview tag.
**Removed from all 450 notes** plus `Annotator Template.md`. Quartz reads `created` and
`updated` straight from frontmatter (its `Frontmatter` plugin accepts `updated` as an
alias for the modified date), so dates still display — natively, and correctly.
Obsidian's own Properties panel shows them in-app. `Vault Standard.md` §3 updated.

**2. All 24 course pages were titled `_index`.**
`_index.md` *does* become the folder page in Quartz v5 (it slugifies to `index.html`),
but with no `title:` frontmatter Quartz falls back to the filename. Added
`title: "<CODE Course Name>"` to all 24, derived from the folder name, and to
`Kurs Index Template.md` so new courses comply automatically. `Vault Standard.md` §5
updated to make `title` required on index notes.

**3. Four meeting protocols used a `Tid:` label followed by `= this.created`.**
Replaced with each file's literal `created` date (2025-03-19, -21, -26, -29).

Excluded from the site via `ignorePatterns`: `Litteraturlista` (copyrighted textbooks,
OCR dumps, conversion tooling), `Meta`, `.excalidraw.md` sources, `.trash`,
`Kurs Mapp Mall`. Third-party analytics disabled.

**Fixed in F36:** the 456 KaTeX warnings from Swedish characters inside math mode.

### F36. ✅ DONE (2026-08-18) — Swedish text in math mode wrapped in `\text{}`

The Quartz build emitted **456** `unicodeTextInMathMode` warnings: Swedish economics
formulas were written as bare words inside math mode, e.g.

```text
Balanslikviditet = \frac{Omsattningstillgangar}{Kortfristiga \, Skulder}
```

KaTeX set every letter as an italic single-letter *variable*, which is both ugly and
semantically wrong. Words are now wrapped in `\text{...}`:

```text
\text{Balanslikviditet} = \frac{\text{Omsattningstillgangar}}{\text{Kortfristiga} \, \text{Skulder}}
```

**189 math spans across 31 files** (CM1005, HH1802, ME1003, HI1025). Scope was limited
to math spans containing at least one non-ASCII letter — deliberately, because a blanket
sweep would have wrapped genuine two-letter maths variables like `dx` in the
mathematics courses. LaTeX commands were protected before substitution, so `\frac`,
`\,` and friends are untouched, and single-letter variables (`g`, `P/E`, `R_{E}`,
`q_{v}`) correctly stay in math mode.

Verified: **456 warnings -> 0**, build exit 0, no `katex-error` on any converted page.

Also fixed while here: one genuine KaTeX parse error in
`LABA Uppgift 1 HI1029`, where two display-math blocks were concatenated
(`...\frac{1}{12}n$$$$O(n^4)$$`) and rendered as a red error box.

**Residual, accepted:** formulas whose words are pure ASCII (e.g. WACC's
`Totalt \, Kapital`) still render italic. They produce no warnings, so they were left
alone; extending the sweep to them is a cosmetic follow-up.

### F37. ✅ DONE (2026-08-18) — site polish: PDFs, drawings, descriptions, auto-publish

Quartz-side and vault-side improvements, all verified by a real build:

- **Stopped publishing 83 course PDFs (262 MB).** `Filer/` and `Filer/SEM2/` held
  scanned textbook chapters (`Miljöteknik … Kap 2-5`, `Gulliksson & Holmgren … kap 6.6`,
  `Räkneövningar Frågor Kap 10-12`) and lecturer slide decks. The `Litteraturlista`
  exclusion never covered these. Site went **327.7 MB → 104.9 MB**. The files stay in
  the vault, so Obsidian links still work. Note: 30 of the 83 were referenced by notes,
  so those 30 links are now dead **on the website only**.
- **Excalidraw drawings render instead of 404ing.** Installed and enabled
  `@quartz-community/obsidian-plugin-excalidraw` and stopped excluding
  `*.excalidraw.md`; **18 drawing pages** now build. 7 were already referenced by
  notes and had been broken. The 9 unreferenced PNG auto-exports are excluded as
  redundant (one was 8.1 MB).
- **`description:` frontmatter on 315 `begrepp` notes**, derived from the first
  sentence of each note's `## Definition`. Feeds Quartz search and the
  `og:description` / `meta description` tags, which previously scraped body text.
  37 notes were skipped because they are multi-concept collections with no single
  definition (e.g. `HI1025 Begrepp Föreläsning 4`); 123 non-`begrepp` notes untouched.
- **Publishing is now one push.** `deploy.yml` runs
  `git submodule update --remote --recursive content` and has an hourly `schedule:`
  plus `workflow_dispatch`, so a plain `git push` in the vault publishes on its own —
  no submodule pointer bump, no secrets.
- **Theme:** `hackthebox` (dark-only), so the light/dark toggle is disabled.
- **Three real typos fixed** in ME1003 exam formulas: `Särinäkt`→`Särintäkt` (6),
  `Täckninsgrad`→`Täckningsgrad` (2), `Netoonuvärde`→`Nettonuvärde` (2).
- **Math pass 2:** 89 more spans across 21 files wrapped in `\text{}`, covering the
  ASCII-only formulas F36 left behind (e.g. WACC's `Totalt \, Kapital`). Scoped to
  CM1005 / HH1802 / ME1003 / HU1801 only — a blanket sweep would wrap real
  two-letter variables like `dx` in the maths courses.

**Unverified:** the explorer term sort (`quartz.ts`). The explorer renders
client-side from `contentIndex.json`, so a server-side `sortFn` may have no effect.
Needs eyeballing in a browser; if `2024 Höst` still precedes `2024 Vår`, it did nothing.

### F38. ✅ DONE (2026-08-19) — flashcards render as collapsible callouts

Flashcards are no longer hidden. Each card is rewritten at build time into a
collapsed Obsidian callout, so they became a study feature on the site instead of
noise.

**Implementation:** a local Quartz transformer at
`C:\dev\KTHObsidianQuartz\plugins\flashcards\` (plain ESM, no build step — but the
`package.json` still needs a no-op `build` script or `quartz plugin install`
fails). It uses the `textTransform` hook to rewrite cards into
`> [!question]- Q` / `> A` **before** markdown parsing, at `order: 25` so it runs
ahead of `obsidian-flavored-markdown` (30).

Callouts rather than raw `<details>`: callout bodies are still parsed as markdown,
so LaTeX, wikilinks, bold and **list answers** keep working. Raw HTML bodies would
not be, because `enableInHtmlEmbed` is `false`. Only content under `## Flashcards`
is touched, since Dataview inline fields elsewhere also use `::`.

**Five card forms had to be handled** — the first attempt only did the first one
and left 114 pages showing raw syntax:

1. `Question:: Answer` and `Question;; Answer` — single line.
2. `Question ??` — separator trailing the question line.
3. A **bare** `??` / `||` alone on its own line, with the question on the preceding
   line(s) and the answer (often a markdown list) below. This was the big miss.
4. `DISABLED` / `==DISABLEDFLASHCARD==` standing in for a separator, marking cards
   switched off for review. Structurally identical cards, so they now render like
   any other and the marker is dropped — a reader does not care about review state.
5. The same disabled marker used **inline** in place of `::` on one line.

Also: scheduler-only `<!--SR:...-->` lines are dropped, and `###` subsections
inside the Flashcards section no longer stop the transform.

**Verified:** 326 pages have a Flashcards section → **316 render collapsible
question callouts, 10 sections are genuinely empty (heading only), 0 pages show raw
card syntax**, 686 callouts total. The CSS that used to hide flashcards has been
removed from `quartz/styles/custom.scss`; only the Dataview hiding remains.

The vault is untouched, so the spaced-repetition schedule and its `<!--SR:-->` data
are intact.

### F39. ✅ DONE (2026-08-19) — explorer term sort now survives serialization

The `quartz.ts` sort override from F37 was **broken**, not merely unverified. The
explorer ships the comparator to the browser via `sortFn.toString()`, so it must be
entirely self-contained. The first version referenced a regex, a season lookup table
and a helper function from the enclosing scope — all `undefined` client-side — and
esbuild additionally wrapped the named inner helper in its `__name()` helper, which
also does not exist once the string is rebuilt. It would have thrown.

Everything is now inline inside the function body. Verified from the emitted HTML
that the serialized source contains no `__name` and no free identifiers.

Sorting: newest year first, `Vår` before `Höst` within a year, term folders grouped
above unrelated siblings, everything else folders-first then Swedish collation
(`localeCompare(…, "sv")` so å/ä/ö sort after z).

**Verified (2026-08-19) without a browser.** The client rebuilds the comparator with
`new Function("a","b","return (" + E.sortFn + ")(a, b)")`, reading the serialized
options from the `data-data-fns` attribute — confirmed in the emitted
`public/static/scripts/script-3-*.js`. That runs in **global scope**, which is exactly
why the original version would have thrown rather than just sorting oddly.

Replicating that same path in Node against the real built `index.html` gives:

```text
sortFn present = true · contains __name = false · comparator does not throw
term order:  2026 Vår · 2026 Höst · 2025 Vår · 2025 Höst · 2024 Vår · 2024 Höst
2024 Vår before 2024 Höst = true          (the reported symptom, fixed)
mixed siblings: term folders → plain folders → files
Swedish collation: Anteckningar, Zebra, Åter, Änglar, Övningar
```

**Open design question (not a defect):** the ordering is currently a hybrid — years
descending but seasons ascending within a year — so the current term (2026 Höst) sits
second rather than first. Fully reverse-chronological would put the current term at the
top; fully chronological would read as a study progression. Flagged to the user for a
decision; the change is two lines in `quartz.ts`.

### F40. ✅ DONE (2026-08-19) — every note in scope now has a `description`

Coverage went from 315 to **488 of 506** notes. The 18 without one are exactly the
notes tagged `excalidraw`, which section 6 of the Standard puts out of scope. Before
this, only `begrepp` notes had descriptions, so every lecture, lesson, lab, exam and
index page published with an empty meta description and empty social preview.

The 191 notes had no `## Definition` to harvest, so seven rules were used:

| rule | n | source |
|---|---|---|
| `prose` | 117 | first genuinely prose sentence of the note |
| `index` | 24 | synthesised: `Kursindex för <Course> med …` |
| `exam` | 19 | synthesised from the exam token + course code |
| `lesson` | 9 | synthesised: `Anteckningar från lektion <date> i kursen <code>` |
| `links` | 2 | synthesised for link-collection notes |
| `generic` / `conceptlist` | 2 | fallback / leading concept list |

**Four bugs were caught in the dry run, which is the reason for always dry-running:**

1. The prose rule harvested **Dataview query internals** (`FROM 'KTH/2025 Vår/…'`),
   because only lines *starting* with a fence were skipped, not lines *inside* one.
   This would have published query text as the meta description on all 24 course
   index pages.
2. Length was validated on the raw line, so a line that was mostly wikilink markup
   collapsed to two words after stripping (`Räkningar Excalidraw`). Now validated
   after stripping.
3. Flashcard syntax leaked in (`Throughput (Definition):: Mäter …`). The hint label
   is now dropped and `Term:: Answer` becomes `Term: Answer`, which reads well.
4. `Instuderingsfrågor` notes grabbed a question label as their description. They
   now always use the synthesised exam wording, which is also more uniform.

Verified: 0 duplicate `description` keys, 0 unbalanced quotes, audit clean, and a
live-vault build confirms the text reaches both `<meta name="description">` and
`og:description`.

### F41. ✅ DONE (2026-08-19) — empty `## Kopplat till` sections filled from evidence

Empty sections went **129 → 29**, adding 319 links across 100 notes.

Proposals were never guessed. Each link had to be backed by one of:

- **BOTH** (78) — the note links to it *and* it links back.
- **OUT** (179) — the note already references it in its own body.
- **IN** (62) — that note links here, so the relationship exists but was one-way.

Targets were then filtered to `begrepp` notes only. The first run proposed
`Instuderingsfrågor` question lists and dated lecture notes, which mention a term
without being conceptually related — `AIDA` came out with three question-list links
and no concepts at all.

The remaining **29 notes were deliberately left alone**: they have no concept-level
evidence, being mostly standalone models (`AIDA`, `PESTLE-Analys`,
`Maslows Behovspyramid`, `Bostonmatrisen`). An honestly empty section is better than
a padded one.

### F42. ✅ DONE (2026-08-19) — site polish

- **`recent-notes` enabled** ("Senast uppdaterat", 6 items) — useful on an actively
  updated study vault.
- **`tag-list` enabled**, so the standardised taxonomy is reachable from a page you
  are reading. Tag pages were already being generated but nothing linked to them;
  582 pages now show their tags.
- **Footer** pointed at this vault and the site source instead of Quartz's own GitHub
  and Discord, which were the defaults and looked unintentional.
- **`encrypted-pages` and `cname` disabled** — nothing is encrypted and the site is
  served from a `github.io` subpath, so a `CNAME` file would be wrong. Verified
  neither artifact is emitted any more.
- **Empty section headings hidden** via `custom.scss`. The Standard requires concept
  notes to carry `## Kopplat till` and `## Flashcards`, so an empty section is
  standard-compliant in the vault; it is only noise on the page. Verified against the
  built DOM that a *filled* section can never match the selectors: filled
  `Kopplat till` is followed by `<ul>`, filled `Flashcards` by
  `<blockquote class="callout question">`.
- **Term sort changed to fully reverse-chronological** (see F39), so the term
  currently being studied is always first.

### F43. ✅ DONE (2026-08-19) — templates rewritten; they had been contradicting the standard

The templates were quietly the biggest source of future drift in the vault, and one of
them had a consequence beyond tidiness.

**`Begrepp Template.md` used bold labels, not headings** — `**Definition:**`,
`**Flashcards:**`, `**Relaterade Koncept:**`, plus a stray `---` and no frontmatter
beyond `tags`. Because the published site's card transformer only rewrites content under
a `## Flashcards` **heading**, every *new* concept note would have published its cards as
raw `::` syntax — reintroducing exactly the defect F38 fixed. `Föreläsning Template.md`
likewise used `## Relaterade Begrepp` instead of `## Kopplat till`.

All seven templates now emit `tags` (type-first), `description`, `created` and `updated`,
and the section names the Standard documents. `description` uses a Templater prompt so it
cannot silently be left blank; the course index and meeting templates synthesise theirs.

**The Standard itself was wrong and has been corrected.** The concept-note format section
was written from memory rather than measurement. Measuring all 352 concept notes:

| Claimed | Measured |
| --- | --- |
| `## Tenta-fokus` part of the fixed order | 42 of 352 (12%) — **optional** |
| `## Definition` opens with a bold term | 15 bold vs 304 plain prose — **not** house style |
| no label callouts / `---` rule | newer notes **do** use them — optional |

Genuine invariants, now documented as such: `## Definition` 320, `## Flashcards` 320 and
**last in 320 of 320**, `## Kopplat till` 297, tags type-first in 349 of 352. Concept
*collections* (`HI1025 Begrepp Föreläsning 2`, `SEM4 Begrepp HF1201`) are recorded as a
recognised exception — 32 notes that hold many definitions as flashcards with no
`## Definition` of their own.

### F44. ✅ DONE (2026-08-19) — the audit now enforces what the Standard claims

Two documented rules were going unchecked, so the audit could report "clean" while the
vault drifted. `Vault-Audit.ps1` now also reports:

- `missingDescription` — required on every note in scope, `excalidraw` excepted.
- `emptyDescription` / `malformedDescription` — rejects a description containing card
  delimiters, wikilink brackets, or text lifted out of a Dataview query.
- `flashcardsNotLastSection` — the hard invariant the site depends on.

Turning these on found 2 real gaps (`Meta/NotebookLM Ideas.md`,
`Meta/Obsidian Plugins/Theme Test.md`), fixed by writing descriptions rather than
special-casing the files. Audit is clean at 469 notes in scope.

**A bug in the F40 generator surfaced here.** Its prose rule took a single *line*, but
this vault hard-wraps paragraphs, so a wrapped paragraph was cut at the wrap point.
Auditing all 490 descriptions for ones not ending in terminal punctuation gave 42 hits,
of which **5 were genuinely wrong** and were rewritten by hand:

- `Dubbel Bokföring`, `Semesterlön` — the description was **citation link text**
  ("Den nya affärsredovisningen …, page 38").
- `Sliding Window` — a heading plus list markers.
- `2024-10-29 - HE1026 - Föreläsning` — dangling ("… Boolesk algebra. Alltså").
- `Atlas/Vault Health Report` — cut at a wrap ("… is drift that needs").

The other 37 are fine: complete statements that simply lack a final period, or that end
in a colon introducing a list, or that were correctly ellipsised with `…` (which the
first version of the checker missed, since it only looked for three dots).

### F45. ✅ DONE (2026-08-19) — documentation set brought into line

- **`llms.txt`** — documents `description` as the most reliable one-line summary of a
  note; adds the `meta` type; adds a "How concept notes are structured" section; notes
  that cards appear **only** under `## Flashcards`, so a `::` anywhere else is a Dataview
  inline field; and records the **fifth flashcard form** (a bare `??`/`||` on its own
  line with the question above and the answer below, plus
  `DISABLED` / `==DISABLEDFLASHCARD==`), which an AI would otherwise misread. Corrected
  the `Atlas/` and `Meta/` folder descriptions and added the published-site note.
- **`README.md`** — the entry table now lists the audit script and the templates, and
  there is a "Kontrollera vaultet" section with the command and expected output.
- **`Atlas/Vault Health Report.md`** — two new Dataview checks mirroring the audit: notes
  without a `description`, and `Flashcards` not last.
- **`PROJECT-NOTES.md` in the Quartz repo** (new) — records the site setup where the code
  lives: the submodule-vs-`-d` build trap, the mandatory no-op plugin `build` script, the
  serialised-`sortFn` constraint, the registry override path, all five card forms, the
  deliberate exclusions, which plugins are off and why, and the two `custom.scss` rules.
  Previously this knowledge existed only in this backlog and in commit messages.

### F46. ✅ DONE (2026-08-19) — Quartz plugin ecosystem reviewed; nothing added, by decision

The whole ecosystem was enumerated from the npm registry rather than guessed, so this does
not need re-researching. **It is small and the site already covers essentially all of it:**
53 packages carry the `quartz-plugin` keyword (stable at higher search limits, so a real
total) — 50 in `@quartz-community`, of which **49 of the scope's 52 are installed**, plus
exactly **2** third-party packages in the entire ecosystem.

Nothing was installed or enabled. The reasoning is recorded in
`PROJECT-NOTES.md` in the Quartz repo, in short:

- **Three official packages are missing and should stay missing** — `obsidian-plugin-leaflet`
  (no maps in the vault), `obsidian-plugin-ttrpg-tools-maps` (tabletop RPG), and `runtime`
  (a library for plugin authors, not a feature).
- **Both third-party packages were rejected.** `quartz-plugin-pseudo` renders pseudocode with
  KaTeX and looked plausible for `HI1029 Algoritmer och Datastrukturer`, but the vault has
  **zero** pseudocode blocks. `quartz-navbar` is v0.1.0 from a single maintainer outside the
  official scope, and the sidebar already handles navigation.
- **`stacked-pages` was the one real candidate** — binder-style side-by-side pages, a good fit
  now that 297 notes have a `Kopplat till` section. **The owner decided against enabling it.**
- **Several enabled plugins are inert** because the content does not use them: `canvas-page`,
  `bases-page`, `alias-redirects` and the `mermaid` / `enableYouTubeEmbed` /
  `parseBlockReferences` options (measured: mermaid 0, `.canvas` 0, `.base` 0, footnotes 0,
  block refs 0, YouTube 0, aliases 0). **The owner chose to leave them on**, so this is noted
  to prevent the inertness being mistaken for a misconfiguration later.

Two corrections came out of the review:

1. **The "860 themes" figure needed provenance.** It comes from the `saberzero1/quartz-themes`
   repo table, not from npm — `npm search keywords:quartz-theme` returns exactly 250 results at
   *any* `--searchlimit`, because the registry search endpoint caps there. Recorded so the two
   numbers are not treated as contradictory.
2. **An earlier assumption about course index pages was wrong.** Their bodies are entirely
   Dataview, which the site hides, so they looked like dead ends. In fact `folder-page` emits
   its own listing alongside: the CM1005 `Begrepp` page carries 718 internal links covering all
   112 concepts. The Dataview blocks are redundant on the web, not lost content — **nothing to
   fix.**

### F47. ✅ DONE (2026-08-19) — alt text on every image; the site had none at all

**183 images across 61 pages published with `alt=""`.** Every embed in the vault was a
bare `![[image.png]]`, so every diagram was invisible to anyone using a screen reader —
an accessibility failure on a public site, not a cosmetic issue.

All 183 now carry alt text: `![[Bostonmatrisen ME1003.png|Bostonmatrisen]]`.

The mechanism was verified in the shipped transformer before any bulk edit, rather than
assumed. `obsidian-flavored-markdown` parses the text after the pipe with:

```text
/^(?<alt>(?!^\d*x?\d*$).*?)?(\|?\s*?(?<width>\d+)(x(?<height>\d+))?)?$/
```

so a **non-numeric** value becomes the `alt` attribute while `|300` still means width.
Obsidian renders the same form as the embed's display name, so the change is native to
both tools and nothing had to be converted to standard-markdown image syntax.

Alt text is derived from the filenames, which were already descriptive — all 75 distinct
images, zero named `Pasted image …` or similar. Two judgement calls, both approved:

- **The trailing course code is dropped**: `Bostonmatrisen ME1003.png` → "Bostonmatrisen".
  The page already establishes the course, so reading "ME1003" aloud only adds noise.
- **One typo was corrected.** The file was named `Värdekejda ME1003.png`, misspelling
  *Värdekedja* (the note embedding it is correctly named `Värdekedja.md`). The alt text was
  fixed first, and the **file itself has since been renamed** with its 2 references
  updated — see F49, so filename and alt text now agree.

**Verified:** rebuilt from the live vault — 183 `<img>` tags, **0 without alt**, 0 pages
affected, and 0 pages with unparsed embed syntax. Sample output:
`<img src="…boolesk-algebra-he1026.png" alt="Boolesk Algebra" …>`.

Now enforced: `Vault Standard.md` §4 gained an *Images and embeds* section, and the audit
reports `imageEmbedWithoutAlt`, so new embeds cannot silently regress.

**`robots.txt` was considered and correctly dropped.** It was on the shortlist, and a
vault-root file *would* publish at the site root — verified, since `llms.txt` does exactly
that. But the site is a GitHub Pages **project** site served from
`kasiem024.github.io/KTHObsidianQuartz/`, and crawlers only honour `robots.txt` at the
**domain** root. A file at the project subpath is ignored, so it would have been dead
weight. Controlling crawling here would require a `robots.txt` in the separate
`kasiem024.github.io` user-site repo. `sitemap.xml` is unaffected and still emitted.

### F48. ✅ DONE (2026-08-19) — exam-priority map, and a correction to a bad metric

`Atlas/Tenta-prioritering.md` ranks concepts by how many **distinct** question sets
reference them, as a worklist for which `## Tenta-fokus` to write first. 42 of 352 concept
notes have one; **225 exam-referenced concepts do not.**

**A metric I reported earlier was wrong, and the corrected numbers are much smaller.** The
first pass counted link *occurrences*, not distinct notes, so `Balansräkning` was described
as appearing in "39 exam question sets". It is referenced by **4**. The true range across
the whole vault is **1 to 7**, not 1 to 39. Corrected counts, by distinct source note:

| Distinct question sets | Concepts |
| --- | --- |
| 7 | 3 |
| 6 | 2 |
| 5 | 3 |
| 4 | 13 |
| 3 | 35 |
| 2 | 114 |
| 1 | 94 |

The top of the list is `Intäkt`, `Kostnad` and `Resultaträkning` at 7, then `Aktiebolag`
and `Kassaflödesanalys` at 6. Only ME1003 (122), CM1005 (70) and HH1802 (29) have
meaningful counts; HI1029 and HE1033 have study guides rather than question sets.

**Deliberately built as one note rather than 225 edits.** The obvious approach — writing a
"Förekommer i: …" list into each concept — would have duplicated something the site
already does. The `backlinks` plugin is enabled, so every concept page already lists its
inbound links. Checked on `Balansräkning`: 38 backlinks, of which 4 are question sets. The
references are therefore already visible, just **buried and unranked**. Aggregation and
ranking is the part that genuinely did not exist, and it belongs in one place where it can
be regenerated, not copied into 225 files where it would go stale.

The note is explicit about the metric's weakness: a 1–7 spread is a blunt instrument, 94
concepts sit at exactly 1 and 114 at exactly 2, and it counts *links* rather than content,
so a concept discussed without being linked is invisible to it. It also carries a live
Dataview list for day-to-day use in Obsidian, which sorts by total inbound links — a
different and cruder measure, and labelled as such.

Linked from `index.md` and `Atlas/Dashboard.md` so it is reachable rather than orphaned.

### F49. ✅ DONE (2026-08-19) — housekeeping: filename typo, merged branch, page weight

**The `Värdekejda` image is renamed at source.** F47 had corrected only the alt text. The
file is now `Värdekedja ME1003.png`, moved with `git mv` so history follows it, and both
references updated. One stale mention remains and is **not** worth chasing: an Excalidraw
scene JSON still points at `.../Bilagor/Värdekejda ME1003.png`, but that path broke during
the F31 folder migration long before this rename — `Bilagor` became `Filer`.

**`wip/flashcards` is deleted** from both the remote and locally. It was fully merged into
`v5` at F38. `git branch -d` initially refused because it compares against the
remote-tracking ref, which the remote deletion had just orphaned; `git fetch --prune`
cleared that and the safe delete then worked, so `-D` was never needed.

**Excalidraw pages are ~23% smaller.** `tools/slim-svg.mjs` rounds coordinates in large
inline SVGs to integers, wired into `deploy.yml` between build and upload. HTML goes
82.3 MB → 67.4 MB (18.1%) and the whole site ~105 MB → ~90 MB; the heaviest page drops from
6,796 KB to 5,203 KB.

**This under-delivered against my own estimate and that is worth recording.** I predicted
40–50%. Coordinates average only 3.36 decimal places, so rounding to one decimal saved just
**7.2%** — integers were needed to reach 18%. A visitor still downloads ~5 MB for one of
those pages, so the problem is reduced, not solved. The step is trivially removable.

Safety, each verified with a synthetic fixture rather than assumed: only SVGs over 50 KB are
considered, so UI icons are untouched; only canvases ≥1,000 units across are rounded, and a
small-canvas or `viewBox`-less SVG is skipped and reported; only values |v| ≥ 1 are rounded,
protecting opacities and stroke widths; and structure is compared before/after so the build
fails rather than publishing a mangled drawing. It is idempotent.

**Two of my own verification checks were wrong this round**, both the same mistake:
PowerShell's `-match` is case-insensitive, so a search for `NaN` matched "nan" inside
Swedish words like fi**nan**siering, reporting 243 affected pages. The case-sensitive count
is **0**. The tool's own check uses JavaScript `.test()`, which is case-sensitive and was
never affected. (The earlier F40 "Dataview leak" false positive was the identical error.)

**Note for future local builds:** `content/` is a pinned submodule, so a local
`npx quartz build` can lag the vault badly — during this work it sat at `a44efa6` while the
vault was at `28422ac`, which made alt text appear missing. CI updates the submodule, so
only local builds are affected.

### F50. ✅ DONE (2026-08-19) — flashcards: the answer is "do not normalise", plus a real defect

**Asked whether the flashcards could be made more uniform. Mostly they should not be.** The
four separators look like sloppy variation and are not. From the plugin's own settings in
`.obsidian/plugins/obsidian-spaced-repetition/data.json`:

| Separator | Meaning |
|---|---|
| `::` | single-line, one-directional |
| `;;` | single-line, **reversed** |
| `\|\|` | multi-line, one-directional |
| `??` | multi-line, **reversed** |

A reversed card also generates a back-to-front card, so "normalising" `;;` → `::` would have
silently deleted half the deck. Spacing was already uniform — all 499 single-line cards use
exactly one space after the separator. There was nothing to tidy.

**The real defect was elsewhere: 34 notes hold cards with no `## Flashcards` heading**, up to
189 markers each. They use `## Begrepp`, `## 📝 Ursprungliga Flashcards`, or interleave cards
with prose under chapter headings. Because the build-time transformer only looked under
`## Flashcards`, every one of those pages published **raw `::` syntax**.

**My earlier "0 pages show raw card syntax" was wrong** — that check only inspected pages
containing `id="flashcards"`, so it could not see these 34 by construction. A verification is
only as good as its scope, and this one was never stated.

Fixed on the **transformer** side rather than by restructuring 34 differently-shaped notes:
it now processes the whole note body, skipping frontmatter, fenced blocks, table rows and
blockquotes. Safe because it was checked rather than assumed — the vault contains **zero**
bracketed Dataview inline fields (`[key:: value]`) and no `std::`-style code outside fences.

Three further bugs surfaced while verifying:

- **No blank line between cards** (common in the HI1025 notes) made the answer collector
  swallow the *next* card's question, orphaning its `??` so it printed raw.
- A question line containing `::` was consumed as a single-line card when the following line
  was a bare separator, breaking the multi-line card.
- **Five cards have no answer at all** (`Term (Definition)::` then nothing) in
  `Instuderingsfrågor TENA HI1024`. They now render as plain question text. **This is a
  content gap worth filling.**

**Result: 34 leaking pages → 0. Callout pages 316 → 353. Total callouts 686 → 1,965** — those
notes held roughly 1,280 cards that had never rendered. KaTeX errors 0, images without alt 0.

Also fixed **5 notes that still had `` `=this.file.name` `` as their H1** — HE1028 Generella
Anteckningar, CM1008 Rapport Anteckingar, and SEM2/SEM4/SEM5 Begrepp HF1201 — so those pages
published a literal `=this.file.name` heading. Same defect class as F35, missed then because
that sweep targeted the date mirror specifically. Now enforced by a new
`inlineDataviewExpression` audit check.

### F51. ✅ DONE (2026-08-19) — `.kiro` agent context in both repos

Both repos now carry a `.kiro/` folder, modelled on the layout in `Kana-App` and trimmed to
what each project needs. The point is that hard-won knowledge stops living in chat history.

**Vault** — `steering/` (product, conventions, environment, documentation-standard),
three `preToolUse` hooks, and a read-only `vault-auditor` agent.
**Site** — `steering/` (product, conventions), a destructive-operation hook, and a
`site-builder` agent that knows the submodule trap.

The steering files deliberately **do not restate** the conventions: `Meta/Vault Standard.md`
and `PROJECT-NOTES.md` stay the sources of truth, and steering says how to work rather than
what the rules are.

The hooks encode the mistakes that actually happened: `require-ascii-ps1.sh` blocks a `.ps1`
containing non-ASCII, which PowerShell 5.1 would silently corrupt; `protect-sr-data.sh` blocks
bulk rewrites of `<!--SR:-->` data or separators; `block-destructive.sh` blocks
`reset --hard`, `clean -f`, force push, `branch -D` and recursive deletes. They are a backstop
— a `preToolUse` hook sees the command, not the diff.

**Two exclusions were needed and are easy to miss.** Quartz does **not** skip dot-folders
automatically, only the ones in `ignorePatterns`, so without adding `.kiro` the steering docs
would have been published on the public site. The vault audit also had to exclude it, or the
files would be audited as notes and fail for having no tags. Verified after: 0 published files
matching `.kiro`, page count unchanged at 601, audit clean with `notesInScope` still 470.

### F52. ✅ DONE (2026-08-19) — Markdown linting: 767 → 0

Ran `markdownlint-cli2` over the whole vault and fixed everything mechanical. **767
violations → 12**, and the 12 that remain are a deliberate open question, not a backlog of
mess (see the end of this entry).

Fixed automatically across **213 files**: MD022 blank lines around headings (501), MD031
around code fences (148), MD012 collapsed runs of blank lines (33), MD034 bare URLs wrapped
as autolinks (25), MD047 missing final newline (21), MD009 stray single trailing spaces
(16), MD058 blank lines around a table (1). Fixed by hand: MD040 unlabelled code fences (8)
and MD038 two malformed nested code spans in this file.

**The linter's defaults fight this vault in several places, and taking them at face value
would have done damage.** Each of the following was verified, not assumed:

- **MD011 "reversed link" — 8 hits, all false.** They were Templater expressions:
  `tp.file.folder(true).split('/')[1]` reads as `(text)[url]`. Auto-fixing would have
  rewritten it to `[1]('/')` and broken both templates.
- **MD034's auto-fix did break the course template** — the one thing that got through. The
  URL was `.../kurs/<% CODE %>`, and the fix wrapped only the literal part, producing
  `<https://...kurs/><% CODE %>`. Every new course index would have linked to `.../kurs/`
  with the code stranded outside. Caught by checking the template after the run, and
  repaired so it emits one complete autolink. The 25 existing `_index.md` files were fine,
  since their codes were already substituted.
- **MD025 "multiple top-level headings" — 26 files.** markdownlint counts a frontmatter
  `title:` as the document H1, so the body H1 looked like a second one. That combination is
  required by F35. Set `front_matter_title: ""` rather than disabling the rule.
- **MD036 "emphasis as heading" — 3 hits, all legitimate**, e.g.
  `*Employee N -> worksFor -> 1 Department*`. Rule off.

**Excluding `Meta/.../Templates/` turned out to be better than disabling rules for it**, and
let MD011 stay enabled for real notes — the first config attempt had switched MD011 off
vault-wide to accommodate two template files, weakening a real check everywhere.

Two scoping errors of my own, both caught before they mattered:

1. **`.markdownlintignore` is inert** — markdownlint-cli2 does not read it (cli v1 only). It
   silently linted 536 files instead of 500, pulling in the Excalidraw drawings and
   inflating the count from 767 to 1673. Ignores must live in `.markdownlint-cli2.jsonc`.
2. **One Excalidraw note is identified only by its tag**, not by a `.excalidraw.md` filename
   — `CM1008 Lean Canvas Grupp 10.md`. Ignoring `**/Filer/**` covers it; verified that
   `Filer/` holds only drawings (18) and Litteraturlista files (7), no authored notes.

**Safety, since 213 files were rewritten mechanically.** Before applying, verified that
**zero** of the 501 MD022 headings sat inside a flashcard region, where an inserted blank
line would have split a card; and that MD012 only ever collapses 2+ blank lines to 1, so no
card boundary can disappear. After applying, the spaced-repetition fingerprint was identical
on every measure: 1270 `<!--SR:-->` markers, 1070 `::`, 270 `;;`, 100 `||`, 219 `??`, 13
disabled. A full build then matched the previous one exactly — 601 pages, 353 pages with
callouts, 1965 callouts, 0 leaks, 0 KaTeX errors, 0 images without alt.

**Found and then removed on the author's instruction — 3 orphaned `<!--SR:-->` comments** whose
card text was gone, in `Kassaflödesanalys`, `HE1033 Begrepp Föreläsning 1-3` and `... 6-7` (the
last dated `2000-01-01`, i.e. never actually reviewed). Deleted with the surrounding blank-line
run collapsed back to one. Study-note SR markers went 1265 → **1262**, exactly three, with
**0** orphans left and all four separator counts untouched.

**The last 12 violations, resolved (2026-08-19).**

**MD001 skipped heading levels (10).** The seven *subject* MOCs jumped `# h1` straight to
`#### h4`. Rather than invent a shape, they now follow the pattern the three **year** MOCs
already used — `# h1` → `## h2` → `### h3`:

```text
# Nätverk MOC
prose
## Kurser                      <- inserted; was missing entirely
### #HI1032 Kommunikationssystem
## KTH-relaterat
### #HE1033 Kommunikationsnät
```

That makes all ten MOCs structurally identical instead of two families. The tenth violation
was a plain typo: `2024-02-16 - CM1005 - Lektion` had `### [[Sociala Avgifter]]` while its
sibling section is `## [[Semesterlön]]` — promoted to `##`.

**MD024 duplicate headings (2).** `Nätverk MOC` and `Programmering MOC` each list one course
in both sections. Now that the sections are real `##` parents, the duplicates sit under
*different* parents, so `siblings_only: true` states the rule that actually matters — no
repeated heading **within** one section. No content was merged, because the split between
`## Kurser` and `## KTH-relaterat` is the author's own organisation.

Verified: **lint 0 errors across 493 files**, audit clean, and the build unchanged at 601
pages / 353 with callouts / 1965 callouts / 0 leaks. Quartz de-duplicates the repeated course
anchor as `he1033-kommunikationsnät-1`, so deep links remain unique, and no `<h4>` remains on
any MOC page.

Line endings: 31 files previously had **mixed** CRLF/LF and are now consistently CRLF, which
matches `core.autocrlf=true`. The repository stores LF either way, so the commit shows no
line-ending churn. A `.gitattributes` with `*.md text eol=lf` would make this deterministic
if the mixture ever returns.

### F53. ✅ DONE (2026-08-19) — the checks now run themselves

**The problem was never missing checks — it was that nothing ever ran them.** The audit and
the linter only executed when someone typed the command, so drift accumulated silently
between sweeps. The vault repo had **no CI at all** and the site deployed whatever the build
produced, verified by nobody.

**Two things were quietly broken, and only testing found them.**

1. **`Vault-Audit.ps1` always exited 0** — even when printing `RESULT: deviations found`. A CI
   step calling it would have passed unconditionally: pure theatre. It now exits 1 when not
   clean. Verified: clean → 0, deviations → 1.
2. **The audit cannot pass on a fresh clone.** Two of its checks depend on state git does not
   store: `courseMissingFolder` looks for empty category folders (git stores no empty
   directories) and `brokenWikilinks` resolves links into `Litteraturlista/`, which
   `.gitignore` excludes. On a clone they reported **68 and 49** false failures. Added
   `-ContentOnly`, which skips exactly those two and still covers all **470** notes. Proven
   against a real clone: clean with the switch, 117 failures without it.

**Vault CI** (`.github/workflows/vault-checks.yml`) runs the audit and the linter on every
push. Made cheap deliberately: the repo is **462.9 MB** (262.7 MB of PDFs, 131.9 MB of
`.obsidian/` plugin files, 30.1 MB of Excalidraw drawings) but the checks need only the
**1.45 MB** of Markdown. A blobless sparse checkout takes **8.7 s** instead of 34.7 s, the
audit **2.1 s**, the lint **3.8 s** — about 15 s of work. Runs on `windows-latest` because
`InScope` matches Windows path separators; on Linux those exclusions would silently fail and
the templates would be audited as notes.

**Site CI** (`tools/check-site.mjs`, wired into `deploy.yml` before the upload) verifies the
artifact in ~2 s. Zero-tolerance invariants for raw card syntax, missing alt and KaTeX errors,
plus a comparison against `site-baseline.json` that is **deliberately asymmetric**: counts may
grow freely, but a drop over 5% fails. That is the part that catches defects nobody enumerated
— F50's transformer silently missed 34 notes and ~1,280 cards, which no named check would have
found, but callouts collapsing from 1965 is unmistakable.

**Verified by breaking it on purpose**, because a check that has never failed is not a check:

| Injected fault | Result |
|---|---|
| unmodified build | exit 0 |
| raw card syntax on one page | exit 1, `cardLeakPages 0 → 1` |
| stripped an `alt` attribute | exit 1, `imagesWithoutAlt 0 → 4` |
| deleted 60 pages (10%) | exit 1, "pages fell from 601 to 541" |
| one new broken link | exit 1, "brokenInternalLinks rose 43 → 44" |
| **added 25 pages (growth)** | **exit 0** — growth must not fail |

**Found on the way: 43 broken internal links on the published site.** All are links into PDFs,
and Quartz emits **no** PDFs — the course literature is copyrighted and deliberately
unpublished. They work in Obsidian and 404 for readers. Baselined at 43 rather than fixed, so
the check catches new breakage without demanding these be resolved. Worth revisiting if the
dead links bother readers.

### F54. ✅ DONE (2026-08-19) — `.kiro` deepened: skills, not more docs

Re-read the reference `.kiro` in `Kana-App` properly this time — **808 files**, against the
158 I sampled first. The structural insight was in its own `agent-standards.md`:

> Not reasons to make an agent: "I want it to know about X" — **write a skill; skills are
> auto-discovered.**

Our `.kiro` had steering (the *rules*) and agents, but nowhere for **procedures**. Every sweep
over this vault has re-derived the same steps from scratch. Added `skills/`, in the Agent
Skills open format, with progressive disclosure so detail costs nothing until it is needed:
`SKILL.md` is navigation, `references/` holds the content.

| Skill | Covers |
|---|---|
| `vault-bulk-edit` | Inventory, ASCII `.ps1`, never hardcode Swedish paths, dry run, backup, BOM and line endings, descending line numbers, flashcard-region guard, re-runnability. Plus `references/verification.md` with the exact SR fingerprint, audit, lint and build checks and their current numbers. |
| `add-a-convention` | Standard → audit or lint check → template → Health Report → backlog → fix existing violations, in one change. Includes the CI-reproducibility trap. |
| `verify-the-site` (site repo) | The pinned-submodule trap, `check-site.mjs`, the asymmetric baseline, stripping `<script>/<pre>/<code>`, verifying a dependency bump. |

The four steps in `vault-bulk-edit` about paths and line numbers are all mistakes made in this
vault — the Swedish-path decoding failure alone happened **four separate times**, once
reporting 34 markdown files when there were 529.

Also added `block-secrets.sh` to both repos. The vault is a **public** repository and the site
is public, so key material must never land in the tree. Deliberately narrow: it fires on
`.env`/`.pem`/`id_rsa`, GitHub tokens, AWS keys and PEM private keys, but **not** on study
notes that merely discuss the words "token" or "password" — verified both directions.

Gave `vault-auditor` a numbered workflow and an explicit output format, which its reference's
agent standard requires and mine lacked.

**Corrected an overclaim of my own.** The site README said `block-destructive.sh` blocks
"writes into `content/`". It blocks *shell commands* that write there — both hooks use the
`shell` matcher and never see write-tool payloads. The real guarantee is that neither agent has
the `write` tool at all (`read, grep, glob, shell`). The wording now says so.

Verified: audit clean with `notesInScope` still **470** (of 540 files, up from 536 — the four
new skill docs are correctly out of scope), lint still **493 files / 0 errors**, both agent
JSONs parse, and every hook tested in both directions.

### F55. ✅ DONE (2026-08-20) — third pass over the reference `.kiro`, and the patterns worth keeping

Read the reference `.kiro` in `Kana-App` properly: the parts never opened before — `settings/`,
`plans/` (448 files), `research/`, `debug-reports/`, `ui-review/`, the seven unread hooks, the
agent standards in full, and the `ui-governance` reference set.

**`traps.md` — the highest-signal thing either repo now has.** Their `codebase-traps.md` sets
three entry rules: nothing derivable from general knowledge, **every entry silent**, and no
additions without reproducing them. Our silent failure modes were scattered across three steering
files where they read as background rather than landmines. Now consolidated: **nine** for the
vault, **seven** for the site, each recording the wrong result it actually produced — 243
corrupted pages that did not exist, 34 tracked markdown files that were really 529, 117 false
audit failures on a clean clone, a build reporting 183 alt-less images that had already been fixed.

**"Green" now states its own scope.** Their rule: *an `ALL GREEN` result means nothing was found
by the checks that were listed — it does not mean the UI is good*, enforced with a mandatory
`NOT AUDITED` section. That is exactly the mistake behind F50, where "0 pages leak card syntax"
was true of the pages inspected and false of the vault. `tools/check-site.mjs` now prints a
`NOT CHECKED` block on **every** run — visual layout, mobile, Swedish search, formula legibility as
opposed to absence of errors, drawing readability, prose accuracy, load time — and the site
steering says a pass describes the checks that ran.

**`MANUAL-CHECK.md`** — the checks no script can make, ordered so Priority 1 takes about ten
minutes, marked 📱 / 🖥️ / 📓. Priority 1 leads with the flashcard deck **inside Obsidian**, because
that is the one thing automation can never confirm: the markers can all be present while the
plugin no longer parses them into cards.

**A discovery while writing it.** `Atlas/Dashboard.md` and `Atlas/Vault Health Report.md` are
excluded from the site by `ignorePatterns`, with the reason recorded in the config — Quartz cannot
run Dataview, so they would publish as raw query text. Zero pages emitted for either. They are
Obsidian-only **by design**, so the checklist asks about them under 📓 rather than in a browser.
Checking this is what stopped a checklist item pointing at a page that does not exist.

**`lessons-learned.md`** — their framing: *without this file the skill stays exactly as smart as
the day it was written*. It is for the cases where everything was green and the result was still
wrong, which is a different thing from this backlog. Seeded with six real entries for the vault
and four for the site, each ending in the rule it produced.

**Durable audit reports.** Copied from their `researcher`, which writes its full report to disk and
returns only a summary plus a path. `vault-auditor` now has a `write` tool restricted by
`toolsSettings.write.allowedPaths` to `.kiro/reports/*.md`, with
`hooks/block-write-outside-reports.sh` as a backstop — verified that a write to a note or to the
Standard is refused. Audits become comparable over time instead of evaporating in a conversation.

**`current-state.md`** — a thin version of their `session.json`. Records only what is unfinished
right now, with an explicit rule to clear it when done, because a stale state file is worse than
none. This session's context was compacted twice and the position had to be reconstructed by hand
both times.

**A real bug in what shipped on 2026-08-19.** Their agents load skills with a `skill://` scheme;
mine used `file://`. Corrected in both agent JSONs, which now also load `traps.md`. Added
`.kiro/settings/lsp.json` to the site repo — a TypeScript entry giving real symbol navigation over
`quartz.ts`, `plugins/flashcards/` and `tools/`; the vault gets none, being pure Markdown. Gave
`site-builder` the numbered workflow, error-handling table and output format their agent standard
requires, including a mandatory "what you did not check".

**Deliberately not copied:** `plans/` (448 files of status machine built for multi-agent
orchestration), the parallel-wave and subagent-DAG machinery — though their measurement that
**22.6%** of subagent dispatches silently return nothing is worth remembering — `docs/add-a-feature.md`,
and 262 skill files of Mermaid references, slide templates and canvas fonts.

Verified: audit clean and exit 0 in both modes, lint **493 files / 0 errors** (the new `.kiro`
docs correctly out of scope), both agent JSONs and `lsp.json` parse, every hook tested in both
directions, `check-site` still exit 0 with all nine metrics matching the baseline.

### F56. ✅ DONE (2026-08-20) — 21 notes published raw markdown or a quiz item as their page summary

**Found by delegating a semantic review, which is the only reason it was found at all.** Four
read-only agents each read one course folder and were asked the one question no script here can
answer: are these notes actually any good? One came back with five notes in `HE1033/Begrepp/`
whose `description` was a markdown heading rather than a sentence.

The real count was **21**, in three disguises:

| Disguise | Count | Example |
|---|---|---|
| A `##`/`###` heading | 12 | `ARP.md` → `"### Hur det fungerar 1. En enhet skickar en ARP Request ..."` |
| A `$...$` formula or ordered/bulleted list | 5 | `ARQ-protokoll.md` → `"1. Stop-and-Wait: Skicka ett paket, vänta på ACK."` |
| A flashcard's question **and** its answer | 4 | `Subnätning Begrepp.md` → `"Vad är en Nätmask (Subnet Mask)? En 32-bitars siffra ..."` |

`description` is emitted as `<meta name="description">` and drives search results and social
previews, so all 21 were publishing this on the live site. The worst was
`Subnätning och CIDR.md`: `"### Beräkningsregler 1. Totala adresser: . 2."` — a stripped formula
left a bare period.

Same root cause as the Dataview-harvest near-miss recorded earlier: a generator took the first
content line without checking it was prose.

**The audit already had a `malformedDescription` check, and it passed.** It tested for `::`, `;;`,
`[[` and Dataview keywords — a list built from the defects known at the time, which is why raw
markdown walked straight through it. A green check over the wrong predicate reads exactly like a
green check over the right one.

**Fixed** by rewriting all 21 descriptions from each note's own `## Definition` or heading
structure — nothing invented. `updated` was deliberately **not** bumped: the study content did not
change, and touching it would push 21 notes to the top of the site's recent-notes list as if they
had been freshly studied.

**Check extended** in the same change, to headings, `$` math, leading bullets and ordered lists,
and to a question followed by its answer — the last being the signature that survives the card
separator already having been stripped. Verified in both directions: four deliberately broken
descriptions each produced exit 1 and a `malformedDescription` hit; the clean vault gives exit 0.

**Three enumeration failures worth recording, all the same shape.** The agent found 5 of the 10
cases in its own zone. My follow-up script found 16 of 17 — it tested for bullets but not ordered
lists, so `ARQ-protokoll.md` slipped past and only the stricter audit check caught it. Then a
build sample surfaced the 4 question-and-answer cases, which no delimiter test could see. Each
time the enumeration was exactly as complete as its pattern list, and each time the missing
pattern was invisible until something with a different predicate looked.

A fourth attempt over-reached in the other direction: a detector for "description appears verbatim
in a flashcard line" returned 17 notes, of which 13 were **false positives** — for a `begrepp`
note the definition, the description and the card answer are legitimately the same sentence.
`"När ett företag säljer en produkt till en konsument."` is a good summary, not residue. The
Standard now says so explicitly.

Also fixed: `ike-stabil` → `icke-stabil` in a flashcard question in
`HI1029/Begrepp/Stabilitet (Sortering).md`. That card carries no `<!--SR:-->` marker, so editing
the question side could not orphan a schedule.

Verified: audit `RESULT: clean`, exit 0, `notesInScope=470`; lint 493 files / 0 errors;
`<!--SR:` at 1262 and all four separator counts byte-identical before and after; a fresh build of
the live vault emits 601 pages with **0** raw-markdown and **0** question-and-answer meta
descriptions, and all nine `check-site` metrics match the baseline exactly.

### F57. ✅ DONE (2026-08-20) — every figure in every doc measured against reality

The docs had accumulated hard numbers with no mechanism verifying any of them. This is the
first pass that actually checked, and it was done by **extraction, not by reading**: a script
pulled every numeric claim and every backticked path out of all 40 docs across both repos, and
each was compared against a fresh measurement.

**Corrected — stale figures:**

| Doc | Said | Measured |
|---|---|---|
| `.kiro/steering/product.md` | findings F1–F50, all closed | F1–F56, all closed **except F10** (parked) |
| `llms.txt` | `~500+` notes | ~470 in scope, 539 `.md` on disk |
| `llms.txt`, `Meta/Vault Standard.md` | 34 notes keep cards outside `## Flashcards` | **29** in scope |
| `Meta/Vault Standard.md` | Definition opens bold: 15 vs **304** plain | 15 vs **305** — and 15+304 never summed to the 320 notes that have the section |
| `Meta/Vault Standard.md` | 32 concept collections | **31** |
| `verification.md` | `::` 1070, `;;` 270 | **1071**, **269** by the doc's own regexes |
| `PROJECT-NOTES.md` | 524 notes; dataview 145 of ~170 fences | **507** in publish scope; **141 of 168** |
| `PROJECT-NOTES.md` | math 79, tables 52, callouts 27 | **78**, **51**, **26** |
| `Vault-Audit.ps1` comment | 16 notes | **21** (written hours earlier, already wrong) |

**A mixed scope inside one table.** `verification.md` listed `DISABLEDFLASHCARD` as 13 — the
count *including* `Meta/` — directly beneath a row scoped to study notes only. The study-note
figure is **10**. The same table warns about exactly this trap for `<!--SR:-->` markers, and had
fallen into it one row down. Every row now names the scope, and the table says plainly that the
absolute values are method-dependent and that **unchanged** is what matters, not the number.

**A number I nearly broke by "correcting" it.** Four docs quoted 745, 755, 767 and 220 for the
same lint sweep. Git settled it: commit `ebb5599` auto-fixed **745** violations across **213**
notes, 10 more went by hand in that commit (its message says 755), and `9efe359` closed the last
**12** — total **767**. So 745 was right all along; it simply never said it counted only the
mechanical subset. I changed it to 755, caught it, and reverted. Every one of those figures now
states which subset it is.

**A trap, not a stale number.** The site's size figures (~90 MB, 67.4 MB of HTML, 5,203 KB
heaviest page) describe the *deployed* artifact. `tools/slim-svg.mjs` runs only as a step in
`deploy.yml` and has no npm script, so a local `npx quartz build` measures 105.5 MB / 82.8 MB /
6,796 KB — precisely the "before" numbers, which invites the conclusion that the slimmer broke.
Recorded as site trap **T8** and both figures now labelled.

**All 74 "dead path references" were false positives** from my own extractor: cross-repo
references, generic extensions like `.ps1`, the deliberately-absent `robots.txt`, and two
mentions of `quartz.config.ts` that exist precisely to say *"v5 uses YAML, not
`quartz.config.ts`"*. No doc points at a file that should exist and does not.

**Loop closed.** `Atlas/Vault Health Report.md` gained a Dataview query for non-prose
descriptions, so F56's rule is now visible in Obsidian as well as enforced by the audit — the
"a rule without a check will drift" requirement.

**Confirmed accurate, not changed:** 470 notes in scope, 24 courses, six terms, 352 concept
notes with `## Definition` 320 / `## Flashcards` 320 / `## Kopplat till` 297 / Flashcards-last
320 of 320, `## Tenta-fokus` on 42, 1262 scheduling markers, `||` 100 and `??` 219, 13 Atlas
notes, 105 PDFs / 84 PNGs / 6 JPGs, 601 pages, and all nine `site-baseline.json` metrics.
`Atlas/Tenta-prioritering.md` was already correct and already labels its tables a dated
snapshot with a live query beneath — which is the pattern the rest of the docs should copy.

Verified: audit `RESULT: clean`, exit 0, `notesInScope=470`; lint 493 files / 0 errors; a fresh
build emits 601 pages with `check-site` exit 0 and every metric matching baseline; the claim
extractor re-run reports zero remaining discrepancies.

### F58. ✅ DONE (2026-08-26) — a push failed two CI jobs: stale site baseline + two markdownlint slips

Pushing vault `9169892c` went red in two independent jobs.

**Site `check-site` — `brokenInternalLinks` rose 43 → 87.** The vault roughly doubled since the
baseline was set (601 → 1270 pages, 35373 → 40905 internal links), and the gate fails on any
rise in broken links. The extra links are overwhelmingly into the deliberately-unpublished
`Litteraturlista` PDFs — dead on the site, fine in Obsidian, and counted as real by design — plus
three MOC links to the parked, dot-prefixed `.EN2720`/`.HI2002` course folders (being cleaned up
separately). Re-baselined `site-baseline.json` to the CI build's own numbers, not a local Windows
build whose broken-link count can diverge and set too low a ceiling: **1270 / 442 / 2476 / 183 /
40905 / 87**. Committed on the Quartz `v5` branch. PDF links are not ignored — counting them is the
author's deliberate design.

**Vault `markdownlint` — 3 errors** in the new HI1031/HI1032 notes: two bare URLs (`www.kth.se`,
MD034) and one trailing space (MD009), fixed in the notes (URLs wrapped in backticks, matching the
vault style).

**Prevention, so a red push is caught before it happens rather than after:**

- **Obsidian Linter, on save** — enabled two rules that cannot split or merge a flashcard:
  `trailing-spaces` (preserving intentional two-space breaks) and `line-break-at-document-end`.
  `no-bare-urls` is deliberately left **off**: its fix rewrites to `<url>` autolinks, not the
  backtick style used here.
- **`.git/hooks/pre-push`** — mirrors CI (`markdownlint-cli2 "**/*.md"` +
  `Vault-Audit.ps1 -ContentOnly`) and blocks the push on failure; bypass with
  `git push --no-verify`. Local to the clone, since git does not track hooks.
- **Deliberately not done:** no blanket `markdownlint --fix` in a hook. The blank-line rules
  (MD022/MD031/MD012) can split a card, and a marker-count guard cannot detect a blank line
  inserted *inside* a multi-line card, so they stay report-only via the guard.

**Verified:** `markdownlint-cli2` 0 errors across 583 files; audit `RESULT: clean` (`-ContentOnly`);
the pre-push hook passes on a clean tree and blocks a planted bare-URL file (exit 1);
`site-baseline.json` parses and its diff touches only the five changed metrics.

### F59. ✅ DONE (2026-08-26) — thesis course brought into scope, and a baseline I got wrong

Follow-up to F58, on the same day. Four things, and one correction of my own reasoning.

**The audit could not see the degree project at all.** `HT100X Examensarbete` does not match
`^[A-Z]{2}\d{4}` — KTH ends degree-project codes with an `X` (`HT100X`, `HT101X`, `HI111X`,
`HE111X`). So the most important course of the degree was invisible to `courseMissingIndex`,
`courseMissingFolder`, the path-derived tag checks and the tag vocabulary. Widened to
`[A-Z]{2}[0-9]{3}[0-9X]` in `Meta/Vault Standard.md` and **five** places in `Vault-Audit.ps1`.
`Test-VaultAudit.ps1` gained an `HT100X Testexamensarbete` fixture and two assertions, so the
widened pattern is proven rather than assumed — **40 assertions, 0 failed**. Proven end-to-end
by hiding the real `_index.md` and seeing `courseMissingIndex → HT100X Examensarbete`.

**Three broken MOC links.** `.EN2720` and `.HI2002` had been dot-prefixed to hide them in
Obsidian, which also hid them from the audit's course checks, while the MOC links still pointed
at the undotted paths. The folders were then deleted; the dead entries were removed from
`Atlas/2026 MOC.md` and `Atlas/Nätverk MOC.md`, and `HT100X` added under Period 2.

**A new folder for third-party material.** `Filer/Canvas/` holds the 34 Canvas files — KTH
templates, grading criteria, seminar slides and other students' example theses. Gitignored
(`**/Filer/Canvas/**`), out of the audit's scope, and excluded from the site. Two things went
wrong on the way: flattening it into `Litteraturlista/` made `litHasCourseCode` fire on three
KTH document titles that legitimately contain course codes (`Detaljplan Examensarbete HE111X,
HI111X, HT100X, HT101X`), because the subfolder had been shielding non-literature from
literature naming rules; and my first `.gitignore` line was `Filer/Canvas/`, which git anchors
to the **repository root**, so it matched nothing — `git check-ignore` returned empty and 16 MB
including another student's thesis would have been committed to a public repo. Fixed to
`**/Filer/Canvas/`, verified with `git check-ignore -v`.

**The degree project is unpublished** until examined: a thesis is normally done for a company,
and publishing drafts risks both confidentiality and the plagiarism check flagging against your
own public draft. Pattern deliberately written as `**/HT100X Examensarbete/**` with no Swedish
characters, since a path containing `ö` risks an NFC/NFD mismatch between Windows and CI.

**Where I was wrong, and what it actually was.** I found `site-baseline.json` at 1270 pages,
could not reproduce it — two clean local builds both give exactly 693 — and concluded it had
been measured from a directory holding two builds' output. F58 says plainly that 1270 came
from **the CI build's own log**. I then re-baselined to 693 from a local Windows build and set
`brokenInternalLinks` to 85, calling F58's 87 the safer ceiling.

Reading an actual CI log settled it, and **both numbers were correct measurements of different
things.** Quartz emits a 448-byte redirect stub at each note's *original-cased* path
(`KTH/2026-Höst/.../Replikering.html` — `meta http-equiv="refresh"`, `rel=canonical`,
`robots: noindex`) pointing at the lowercase slug it actually serves. Linux keeps both files;
**NTFS is case-insensitive, so every pair collapses into one.** CI's own artifact listing:
1269 HTML files = **576 mixed-case stubs + 693 real pages**, every stub with a lowercase twin
and none orphaned. A Windows build physically cannot emit 1269, and CI cannot emit 693.

The stubs hold no callouts, no images and no `<a>` links, which is why **every other metric was
byte-identical** between the two builds: 442 / 2476 / 183 / 0 / 0 / 0 / 40892. Including
`brokenInternalLinks`, which CI reports as **85** — the same as local. So F58's stated reason
for preferring the CI figure (that a local broken-link count "can diverge") was not borne out,
and my 87 was two too high, quietly allowing two new broken links through.

**The fix was to change the metric, not the number.** `check-site.mjs` now counts **distinct
case-insensitive routes** rather than raw `.html` files, so both platforms report `pages 693`
and a local build is once again a valid gate. Verified by running the implemented expression
over CI's real 1269 paths: 693 distinct, 576 stubs. Baseline is now
693 / 442 / 2476 / 183 / 0 / 0 / 0 / 40892 / **85**, valid on either platform.

Two smaller defects found on the way and fixed:

- The mtime staleness guard compared max-minus-min, which made it warn on a **verified-clean**
  build: `deploy.yml` runs `slim-svg.mjs` between the build and the check, rewriting 17
  Excalidraw pages and pushing the newest mtime 370 s past the oldest. It would have fired on
  every CI run from then on. Now measured against the **median** with a 5 % minority share, so
  a post-build step touching a handful of files is invisible while a stack of stale pages is
  not.
- `quartz.config.yaml` was briefly left with invalid YAML — `ööst/HT100X Examensarbete/**"` —
  because a Swedish string built by concatenating `[char]0xF6` inside a PowerShell array
  literal split apart. The build emitted 0 pages until it was repaired. The pattern is now
  `**/HT100X Examensarbete/**`, deliberately free of Swedish characters.

**The generalisable lesson: before changing a number, establish what it counts.** Both sides of
this argument were measuring honestly and disagreeing about the unit.

Verified: audit `RESULT: clean`, exit 0 in both modes, `notesInScope=561`; lint **583 files / 0
errors**; self-test **40/40**; a clean local build passes `check-site` with `check-site OK` and
no staleness warning; the implemented page-count expression reproduces CI's own numbers.

### F60. ✅ DONE (2026-08-26) — HI1031 + HI1032 flashcards pruned to course-relevant scope

HI1031's and HI1032's concept notes and per-chapter flashcard decks had been generated to cover
the *whole* course book, not the parts each course actually examines. Pruned them to scope, then
gap-filled the exam-tested topics that were missing. Relevance came from each course's own Canvas
materials (KursPM reading lists, exam question sets, lab briefs); the *content* of new cards came
from the course-book knowledge bases — nothing invented.

**Removed 41 `begrepp`-tagged files** (moved to a backup outside the vault, not deleted):

- **HI1031** — 11 decks (Kap 03, 07, 08, 12–15, 18–21) + 4 concept notes (Byzantinfel, Konsensus,
  Logiska klockor, Replikering). The reading list and every exam question map to chapters
  1, 2, 4, 5, 6, 9, 10, 11, 16, 17.
- **HI1032** — 20 decks (Kap 01, 03–16, 21, 22, 29, 31, 32) + 6 concept notes (Kryptering, CSMA-CA,
  CSMA-CD, Multiplexering, MAC-adress, Ethernet). The written exam (RED1) is strictly transport +
  application layer; the decks kept also cover the LAB1 topics (OSPF, switching/VLAN, network
  management, IPv4 addressing).

**Fixed 6 dead `[[wikilinks]]`** in kept notes (→ `[[Replikering]]` ×4, → `[[Konsensus]]`,
→ `[[MAC-adress]]`); no `## Kopplat till` was emptied, and no note linked to any removed *deck*
(grep = 0).

**Added 25 gap cards** across 9 kept decks, each grounded in the KB (HI1031: *Distributed Systems:
Concepts and Design* 5th ed; HI1032: *Data Communications and Networking* 5th ed) plus the HI1032
lecture for MSS/Path-MTU — mobile agent, SOA, Ajax, hybrid encryption, secure hash, TLS handshake,
dirty read, optimistic/timestamp concurrency (HI1031); MSS/Path-MTU, slow-start vs
congestion-avoidance, Tahoe/Reno, RTO+Karn, BitTorrent, DNS record types + TTL, MIME + Base64/QP,
OID + FCAPS, JPEG/DCT + MPEG spatial/temporal (HI1032). **MVC/MVVM was deliberately not written**:
the HI1031 exam asks it, but it is the applied ASP.NET lab topic, not in the textbook KB, so
inventing it would have broken the "ground new cards in real course literature" rule.

**⚠️ Edition mismatch worth recording.** HI1032's decks are numbered Kap 01–32 (Forouzan *5th* ed,
which the KB also is), but the course now uses the *6th* ed (2022), reading list "kap 9–12".
Relevance was mapped by **topic**, not chapter number; the concepts are edition-stable, so the kept
cards stand.

**Numbers (measured, not computed):** notes in scope 561 → **520**; linted files 583 → **542**;
concept notes 441 → **400**; `## Definition` 356 → **346**; `## Flashcards` 356 → **346**
(last-section invariant 346 of 346); `## Kopplat till` 333 → **323**; `## Tenta-fokus` 42
(unchanged); concept collections 84 → **54**. **Scheduling markers unchanged at 1262** — the
removed files carried **zero** `<!--SR:-->` (grep-verified before removal), so no review schedule
was touched and no separator was converted.

**A measurement trap, per the F58/F59 lesson.** A first vault-wide count read 1274 SR markers, not
1262; the extra 12 are the literal `<!--SR:-->` strings this backlog (10) and `Vault Standard.md`
(2) quote when documenting the syntax. The study-note scope is 1262. Established what the number
counted before touching any doc.

**Verified.** A diff of every edited deck against a pre-edit snapshot showed **additions only**
(0 lines removed → nothing existing altered); files stayed LF / no-BOM. `Vault-Audit.ps1` →
`RESULT: clean`, `notesInScope=520`; markdownlint (`markdownlint-cli2@0.18.1`, `"**/*.md"`) →
**542 files, 0 errors**. Docs synced in the same change: `Vault Standard.md`, both `.kiro/steering/`
docs, `llms.txt`, `README.md`, the `vault-bulk-edit` skill's `verification.md` fingerprint, and the `updated` date on the 15 edited notes; also corrected
`llms.txt`'s course catalog (EN2720/HI2002 gone, HT100X added — F59 changes it had missed).
Backups: `G:\My Drive\_kth_flashcard_prune_backup_20260826`.

**Open, in the Quartz repo (cannot fix from the vault).** Removing 41 published notes drops the
site ~693 → ~652 pages, a ~5.9% fall that exceeds `check-site.mjs`'s 5% drop guard — the next
`main` push will fail the site job until `site-baseline.json` is re-baselined against the new build.

### F61. ✅ DONE (2026-08-27) — cross-course duplicate concept notes consolidated; in-note duplicate cards disabled

The F60 begrepp-overlap scan surfaced two kinds of duplication across the 396 concept notes. Fixed both.

**Cross-course duplicates — 4 concept notes merged into the older course.** `OSI-modellen`, `TCP`,
`UDP` and `DNS` existed as standalone notes in **both** HI1032 Kommunikationssystem (2026 Höst, created
2026-08-24) and HE1033 Kommunikationsnät (2026 Vår, created 2026-05-28). Kept the older, richer HE1033
versions (each already carries `## Tenta-fokus`); removed the HI1032 ones. Merged the only genuinely new
info first, as `## Tenta-fokus` bullets on the HE1033 notes: OSI never replaced TCP/IP (came too late;
session/presentation never fully defined), and DNS recursive-vs-iterative resolution. The bare
`[[OSI-modellen]]` / `[[TCP]]` links in the surviving HI1032 notes (TCP-IP-modellen, Protokollskiktning,
Trevägshandskakning) auto-heal to the HE1033 versions once the same-course file is gone — the full
audit's `brokenWikilinks` check is clean, confirming none dangled.

**In-note duplicate cards disabled, not deleted — reversibly.** 23 flashcards inside 17 surviving
HI1031/HI1032 concept notes duplicated cards already carried by the per-chapter decks, so the
spaced-repetition plugin scheduled each concept twice. Switched off the concept-note copies with the
established `==DISABLEDFLASHCARD==` convention (18 single-line `;;`, 5 multi-line `||`): Obsidian stops
scheduling them, the Quartz flashcard plugin still renders them as ordinary callouts (marker dropped, so
no card-leak and `questionCallouts` is unaffected), and they re-enable by restoring the separator. Deck
copies stay active. Scoped to same-course notes only; HE1033's own lecture decks were left untouched — a
cross-course *card* overlap remains, flagged for later, not in this task's scope.

**Numbers (measured):** notes in scope 520 → **516**; linted files 542 → **538**; concept notes 400 →
**396**; `## Definition` 346 → **342**; `## Flashcards` 346 → **342** (last-section invariant 342 of 342);
`## Kopplat till` 323 → **319**; `## Tenta-fokus` 42 (unchanged). Separator fingerprint (study-note
scope): `::` 1400 → **1399**, `;;` 461 → **440**, `||` 174 → **165**, `??` **219** (unchanged),
`DISABLEDFLASHCARD` 10 → **33**. **Scheduling markers unchanged at 1262** — the 4 removed and 17 disabled
notes carried **zero** `<!--SR:-->` (the 21 backed-up originals measured SR=0), so no review schedule was
touched.

**A snapshot that was slightly off.** `verification.md`'s prior `::` / `;;` snapshot (1373 / 460) proved
~27 / 1 low against a fresh measurement — the true pre-change values were 1400 / 461, and the deltas above
are exact. Per that file's own rule (treat a mismatch as a prompt to re-measure, not proof of damage),
corrected the snapshot rather than the vault; the patterns are method-dependent and flagged as such.

**Verified.** `Vault-Audit.ps1` → `RESULT: clean`, `notesInScope=516`; markdownlint
(`markdownlint-cli2@0.18.1`, `"**/*.md"`) → **538 files, 0 errors**; deltas proven exact against the 21
backed-up originals (`::` 1, `;;` 21, `||` 9 removed; 23 → `DISABLEDFLASHCARD`); 0 BOM, 0 mixed EOL
(HE1033 stayed CRLF, HI103x LF). Docs synced in the same change: `Vault Standard.md`, both
`.kiro/steering/` docs, `llms.txt`, `README.md`, the `vault-bulk-edit` skill's `verification.md`
fingerprint, and `updated: 2026-08-27` on the 19 edited notes. Backups:
`G:\My Drive\_kth_consolidate_backup_20260827`.

**Site (Quartz repo), re-baselined.** Removing the 4 notes took the build 652 → **648** pages, 397 with
callouts, **2233** question callouts (only −8 — the removed notes' cards; the 23 disabled cards still
render), 38241 internal links. `brokenInternalLinks` **fell 74 → 44** (removing the duplicate
TCP/UDP/DNS/OSI notes de-ambiguated the HE1033 cross-links), which trips the 5%-drop guard, so
`site-baseline.json` was re-baselined (`check-site` OK, `test-check-site` 22/0). The vault is pushed
before the baseline so the must-not-rise `brokenInternalLinks` never sees the old vault against it.

**Note added 2026-09-06 (F72).** The concept-note consolidation above stands: one shared
`Begrepp/` note per concept, tagged into the courses that need it, is still the right shape.
**The precedent must not be extended to flashcard decks.** Keeping the only copy of a card in the
older course's `Anteckningar/` deck strands it, because the author stops reviewing a course's deck
the moment the course ends. A card the current course's exam needs belongs in the current course's
own deck even when an older deck already has it. See F72.

### F62. ✅ DONE (2026-08-28) — CI self-test broke on an 8.3 short-name path; MD060 version skew

The audit of 2026-08-28 (`.kiro/reports/2026-08-28-vault-audit.md`) found the vault **content
clean** but two tooling defects. Both fixed here; **no notes touched**.

**Fix A — 8.3 short-name path mismatch failed 6 of 40 self-test assertions, on CI only.** On
`windows-latest` the runner's `$env:TEMP` is `C:\Users\RUNNER~1\...` — an 8.3 short name for
`runneradmin`. `Test-VaultAudit.ps1` builds its throwaway fixture there and passes it as
`-Root`, but `Get-ChildItem` returns each file's `.FullName` in **long** form
(`...\runneradmin\...`). The audit computed `$rel = $f.FullName.Substring($Root.Length+1)` with
a `$Root` three characters too short, so `$seg[0]` came out `min` instead of `KTH`, the
`KTH / <term> / <code>` path gate never matched, and the five path-gated tag checks
(`missingKTHtag`, `missingYearTag`, `missingCourseCode`, `missingTypeTag`, `missingSubjectTag`)
silently skipped every fixture note — failing those 5 plus the `-ContentOnly keeps every other
check` meta-assertion: **34/40 on CI, 40/40 locally** (the local `$env:TEMP` holds no short
name, so the bug was latent). The real vault audit was never affected — the checkout path
`D:\a\...` carries no 8.3 names; only the temp-dir fixture did. Fix: one line in
`Vault-Audit.ps1`, right after `$Root` is determined — `$Root = (Get-Item -LiteralPath
$Root).FullName` — which expands the short name before any `Substring` arithmetic. Recorded as
trap **T10**.

**Fix B — MD060 version skew, 48 local-only lint hits.** Local `markdownlint-cli2` v0.23.2
(markdownlint v0.41.1) has `MD060 table-column-style` **on by default**; CI pins v0.18.1
(markdownlint v0.38.0), which predates the rule — so CI stayed green while a local
`markdownlint-cli2 "**/*.md"` reported **48 issues in 3 files**, self-measured here by toggling
the rule: `Ansoff Tillväxtmatris` in ME1003 (2), `LABA Uppgift 1 HI1029 - Kasiem
Al-Mshabbak.md` (19), and this backlog file (27). Obsidian and its table-editor write
compact/tight tables with inconsistent pipe spacing — exactly what MD060 flags — matching the
vault's existing stance on Obsidian table output (MD029, MD032 already off). Fix:
`"MD060": false` in `.markdownlint.json`, with a documenting row added to the disabled-rules
table in `Meta/Vault Standard.md`.

**Verified (this change).** `Test-VaultAudit.ps1` -> **40 assertions, 0 failed, exit 0**;
`Vault-Audit.ps1` (full, no switches) -> **RESULT: clean**, `notesInScope=516`; local
`markdownlint-cli2 "**/*.md"` (v0.23.2 / v0.41.1) over **538 files** -> **0 issues** (was 48 —
before/after proven on the same file set by re-enabling then disabling the rule). All five
edited files stay UTF-8 **no-BOM, LF**; the two `.ps1`/config touches are pure ASCII. No
`<!--SR:-->` markers or flashcard separators exist in any touched file, so the review schedule
is untouched.

### F63. ✅ DONE (2026-08-28) — cross-course concept notes tagged into HI1031/HI1032; course-index Begrepp queries made tag-aware

Follow-up to F61, at the user's request. F61 consolidated the four cross-course duplicate concept
notes into the older HE1033 (kept there, removed from HI1031/HI1032), which left each shared concept
associated with only one course. Per §2's "a note may carry more than one course code when a concept
is shared" rule, re-associated them by **tag** — no note duplicated or moved — and made the course
indexes surface them.

**Part 1 — tags added to HE1033's 21 concept notes.** All 21 gained `HI1032` (HE1033
Kommunikationsnät and HI1032 Kommunikationssystem are two networking courses over the same material,
confirmed against HI1032's own chapter decks Kap 02/17/18/19/20 and 23–30). Four — `TCP`, `UDP`,
`DNS`, `HTTP` — additionally gained `HI1031`, since HI1031 Distribuerade informationssystem teaches
them too (its Kap 04 Interprocesskommunikation covers sockets and UDP/TCP, Kap 09 Web services covers
HTTP, and Coulouris covers DNS naming). The new code is inserted right after `HE1033` so course codes
stay grouped; subject `nätverk` and everything else untouched. Scope was **standalone concept notes
only** (user's choice): HI1030's Begrepp folder is empty and HI1025/HI1027 hold only
concept-collection decks, so neither contributed; HI1029 (algorithms) and HI1024 have no networking
or distributed-systems concept overlap.

**Part 2 — course-index Begrepp lists made additive.** Each course `_index.md` listed concepts with
`FROM "<folder>" WHERE contains(tags, "begrepp")` — folder-scoped, so a note shared from another
course's folder never showed. Changed to `FROM "<folder>" OR #<CODE>` in all **23** course indexes
and in the index template (`Kurs Index Template.md`), so any begrepp note carrying the course code
appears in that course's index wherever it lives. Purely additive — a course's own notes are
unaffected. Applied vault-wide, not just to HI1031/HI1032, to avoid a second index-query style (a
uniformity regression); documented in `Vault Standard.md` §5.

**Numbers (measured).** 45 content files changed, one line each: 21 HE1033 notes + 23 indexes + 1
template. Notes in scope unchanged at **516** (nothing added or removed). Spaced-repetition
fingerprint **identical** before and after — `<!--SR:-->` **1262**, `::` **1378**, `;;` **440**,
`||` **165**, `??` **219**, `DISABLEDFLASHCARD` **33** — because the edits touch only the frontmatter
`tags:` line and one Dataview `FROM` line, nowhere near a card region. (Separator counts use
`verification.md`'s line-anchored, study-note-scoped patterns, excluding `Meta/` and `.kiro/`; a naive
full-text count runs a few higher — e.g. `::` 1381, `;;` 441 — and is a different measure, so compare
like with like.)

**Verified.** `Vault-Audit.ps1` (full, no switches) → **RESULT: clean**, `notesInScope=516` (extra
course codes are valid vocabulary; the audit only requires the folder's own code and never forbids
more); local `markdownlint-cli2 **/*.md` (v0.23.2) over **538 files** → **0 issues** (the index edits
sit inside a fenced dataview block, so no rule applies). `git diff --stat` = 45 files × 1 line, with
no line-ending rewrite: HE1033's three F15-authored notes (`HTTP`, `RIP`, `Sliding Window`) stayed
**LF**, the other 18 **CRLF**. Dry-run reviewed before applying; every touched file backed up to
`%TEMP%\vault-tag-backup-20260828-132756` with BOM and line endings preserved; the script is
re-runnable (adds only missing tokens). Docs synced in the same change: this entry and
`Vault Standard.md` §5.

**Not done here — publishing.** The index change has **no** effect on the site (Quartz does not run
Dataview; those blocks are hidden), but the added tags do change tag-page membership. Pushing the
vault and bumping the Quartz `content` submodule is a separate step, left for that flow.

**Note added 2026-09-06 (F72).** Tag-based sharing is the right mechanism for `Begrepp/` concept
notes and stays. It is **not** a substitute for a card living in the current course's own
`Anteckningar/` deck. Concretely, and re-measured today: **21** concept notes sitting physically in
`HE1033 Kommunikationsnät/Begrepp/` are tagged for HI1031 or HI1032 — ARP, ARQ-protokoll, BGP,
CSMA-CD och CSMA-CA, DHCP, Dijkstras algoritm, DNS, Ethernet-ramen, HTTP, ICMP, IPv4 och IPv6, LLC
och MAC, MAC-adress, OSI-modellen, OSPF, RIP, Routing-principer, Sliding Window, Subnätning och
CIDR, TCP, UDP. All **33** HE1033 and HI1027 notes are active and **none** carries `nosr`, so
nothing is broken today. Under F72's policy this is harmless either way, because the current
course's decks must carry what they need regardless of what a shared concept note holds.

### F64. ✅ DONE (2026-08-31) — HI1031 + HI1032 review decks scoped by a new `nosr` tag

At the user's request, narrowed the two autumn-2026 courses' *active* review decks so only the
currently relevant cards are scheduled — via a new functional tag `nosr` that the spaced-repetition
plugin ignores. (A first attempt used the `==DISABLEDFLASHCARD==` marker; the user preferred a tag,
so that was reverted with `git checkout` and the separator fingerprint confirmed back to baseline
before this approach.)

**How it works.** obsidian-spaced-repetition adds a note's cards to a deck only when
`topicPath.hasPath && !isAnyTagIgnoredForFlashcards(tags)` (`main.js`). Tagging a note `nosr` and
listing `#nosr` in the plugin setting `flashcardTagsToIgnore` excludes that note's whole card set
from review, while the `::`/`;;`/`||`/`??` separators and any `<!--SR:-->` schedule stay intact and
the cards still render on the published site. Fully reversible by removing the tag.

**New convention, landed in one change (add-a-convention pipeline).** `nosr` joins
`nograph`/`excalidraw` as a functional tag: documented in `Meta/Vault Standard.md` §2; accepted by
`Vault-Audit.ps1` (`$structPat`); surfaced by an informational panel in `Atlas/Vault Health Report.md`.
Templates are unchanged — like `nograph`, `nosr` is applied selectively, not emitted for every note.
The runtime half is the plugin setting `flashcardTagsToIgnore = ["#nosr"]` in
`.obsidian/.../data.json` (reload Obsidian, or set it via Settings -> Spaced Repetition ->
"Flashcard tags to ignore", for it to take effect).

**HI1031 (keep Kap 1, 2, 4, 5).** `nosr` on the 6 per-chapter decks Kap 06, 09, 10, 11, 16, 17.
`Begrepp/Klient-server-modellen` (a Kap 2 concept) left untagged.

**HI1032 (keep only Lab 1 "TCP + Wireshark"-relevant).** Relevance read from `Lab-TCP-Full.md`
(OSI-layer placement, IP/ICMP/ARP, ping/traceroute/TTL, TCP core, HTTP/DNS/FTP). `nosr` on the decks
the lab does not exercise: Kap 17, 20, 27, 28, 30 + `Begrepp/Router`, `Routing`, `Switching`. Kept:
Kap 02, 18, 19, 23, 24, 25, 26 + `Begrepp/TCP-IP-modellen` (Kap 25 is the weakest keep).

**Numbers (measured).** 14 notes tagged, one `tags:` line + `updated: 2026-08-31` each. Notes in
scope unchanged at **516**. **Spaced-repetition fingerprint identical before and after** —
`<!--SR:-->` 1262, `::` 1374, `;;` 440, `||` 165, `??` 219, `DISABLEDFLASHCARD` 33 — because the
edits touch only the frontmatter `tags:` line, never a card region.

**Verified.** `Vault-Audit.ps1` (full) -> **RESULT: clean**, `notesInScope=516`;
`Test-VaultAudit.ps1` -> **40 assertions, 0 failed**; `markdownlint-cli2 "**/*.md"` -> **538 files,
0 issues**; `nosr` present on exactly the 14 notes and their cards remain active (separators intact).
Dry-run reviewed before applying; every touched note backed up (`add-nosr-tag.ps1`, dry-run by
default); `data.json` backed up before the setting edit; files stay UTF-8 no-BOM, LF.

**Activation + not pushed.** The deck filtering takes effect once Obsidian reloads the
`flashcardTagsToIgnore` setting. Nothing committed or pushed — left for the user's flow.

### F65. ✅ DONE (2026-08-31) — 23 `==DISABLEDFLASHCARD==` duplicate cards in HI1031/HI1032 migrated to `nosr`

Follow-on to F64, at the user's request to drop the `==DISABLEDFLASHCARD==` marker entirely. The 17
HI1031/HI1032 concept notes that F61 had switched off with the per-card marker were migrated to the
per-file `nosr` mechanism: each disabled card was **re-enabled to its real separator** and the note
tagged `nosr`, so the plugin excludes the whole note. Same review outcome, cleaner content, and the
cards now render as normal callouts on the site instead of a highlighted `DISABLEDFLASHCARD` string.

**Deterministic restore.** F61 recorded the 23 as **18 single-line `;;` + 5 multi-line `||`**; the
migration re-derived exactly that from the files (5 own-line markers -> `||`, 18 inline -> `;;`) before
writing. A wrong `::`-vs-`;;` guess would be harmless anyway — the notes are `nosr`-excluded and the
site renders both identically — but the split matched the record.

**Scope: HI1031/HI1032 only (17 files).** The marker also appears in **10 ME1003/CM1005 (2024 Vår)
notes**, deliberately **left untouched**. Unlike the HI1031/HI1032 notes (which held only disabled
duplicates, `SR=0`), those files also carry **active cards and live review schedules** — e.g.
`Aktiebolag` has 9 active cards and 10 `<!--SR:-->` markers. Because `nosr` excludes a whole file, it
would pull actively-scheduled economics cards out of review, so it is the wrong tool there. Flagged
for a separate decision (per-card handling, not `nosr`).

**Numbers (measured).** 17 notes changed; `nosr` now on **31** notes across the two courses (14 from
F64 + these 17). Fingerprint: `;;` 440 -> **458** (+18), `||` 165 -> **170** (+5), `DISABLEDFLASHCARD`
33 -> **10** (the 10 untouched economics markers); `::` 1374, `??` 219, `<!--SR:-->` **1262** — all
unchanged. Notes in scope 516.

**Verified.** `Vault-Audit.ps1` -> **RESULT: clean**, `notesInScope=516`; `markdownlint-cli2 "**/*.md"`
-> **538 files, 0 issues**; **0** `==DISABLEDFLASHCARD==` left in HI1031/HI1032; deltas proven against
the 17 pre-edit backups (`%TEMP%\marker-migrate-backup-20260831-141653`); files stay UTF-8 no-BOM, LF,
`updated: 2026-08-31`. Dry-run reviewed before apply (`migrate-markers.ps1`). `verification.md`
fingerprint updated in the same change. Not committed/pushed.

### F66. ✅ DONE (2026-08-31) — 10 ME1003/CM1005 `==DISABLEDFLASHCARD==` cards re-enabled (no tag), marker retired vault-wide

The economics files deferred in F65. Per the user's decision, the marker was removed **without** adding
`nosr` — these notes hold active, scheduled cards and should stay in review, and `nosr` (per-file) would
over-exclude them. Each disabled card was re-enabled to its real separator, preserving its `<!--SR:-->`
schedule; no tag added.

**Separator recovered from the schedule.** The 6 own-line disabled cards each carried **2 SR blocks**,
and in these same files every active multi-line card obeys `||` = 1 block / `??` = 2 blocks, so they were
restored to **`??`** (reversed multi-line). The 4 inline cards (`Fond…`, `Kapitalandelsfond`) had no
schedule and match the file's `Term (Definition):: answer` style, so restored to **`::`**. A wrong
`::`-vs-`;;` guess on the 4 unscheduled cards is harmless (no schedule, renders identically); the 6
scheduled cards' `??` maps their 2 blocks exactly.

**Numbers (measured).** 10 notes changed (6 `??`, 4 `::`), `updated: 2026-08-31`. Fingerprint: `??`
219 -> **225** (+6), `::` 1374 -> **1378** (+4), `DISABLEDFLASHCARD` 10 -> **0**, `;;` 458 / `||` 170
unchanged. **`<!--SR:-->` unchanged at 1262** — the 22 schedule comments in these files were preserved
(script asserted SR count 22 before and after). Notes in scope 516; **no `nosr`** added (0 in the 2024
Vår notes).

**Net result of F64-F66.** `==DISABLEDFLASHCARD==` is now **gone from the whole vault**: HI1031/HI1032
duplicates are excluded via `nosr` (F64/F65); the ME1003/CM1005 markers were cleaned up (F66).

**Correction (2026-08-31, verified in `main.js`).** The flashcard deck is scoped by
`flashcardTags = ["#HI1031","#HI1032"]`: `getTopicPathOfFile` (line 9314) returns an empty path for any
note lacking one of those tags, so its cards are never collected (`hasTopicPaths` gate ~line 32987, load
gate ~line 33539). The ME1003/CM1005 notes carry neither tag, so re-enabling their cards **does not** put
them into review — an earlier claim here that they would show as due/overdue was wrong. F66 was a
content/site cleanup only; those `<!--SR:-->` comments are legacy 2024 data and stay inert unless the deck
scope changes. This also confirms why `nosr` is the right tool: it trims specific chapters *within* the
already-scoped `#HI1031`/`#HI1032` set.

**Verified.** `Vault-Audit.ps1` -> **RESULT: clean**, `notesInScope=516`; `markdownlint-cli2 "**/*.md"`
-> **538 files, 0 issues**; **0** `==DISABLEDFLASHCARD==` under `KTH`; backups
`%TEMP%\econ-marker-backup-...`; files stay UTF-8 no-BOM, EOL preserved. Dry-run reviewed before apply
(`economics-remove-marker.ps1`). `verification.md` fingerprint updated in the same change. Not committed/pushed.

---

### F67. ✅ DONE (2026-09-05) — `Filer/` excluded from Obsidian's tag index; the Health Report was silently reporting 77 false positives

**Reported symptom.** `#include` appeared in the tag pane as if it were a real vault tag. It is not
authored: it comes from a C code listing inside a converted textbook under
`Filer/Litteraturlista/`.

**Measured, whole vault (`Get-TagInventory.ps1`).** 663 `.md` files, **98 of them under a `Filer/`
folder**. Of **70 distinct inline tags, 52 existed only in out-of-scope files** and **0 appeared in
both populations** — which is what made a blanket exclusion safe rather than a guess. The 52:

- **42 × `#page-N-M`** — OCR page anchors from `HTTP_3 explained.md`,
  `What is HTTP_2 … Kinsta.md`, `Tryckeritjänster.md`, `Slutgiltig+Rapport.md`.
- **`#include` × 15**, all in `Data Communications and Networking 2013 Edition 5.md`, inside
  `**bold**` and table cells — so Obsidian indexes them. (The same string in
  `HI1025 Begrepp Övning 1.md` sits in backticks and was never a tag.)
- `#599/UK/AC/QMUL`, `#633/EC`, `#633/EC/US`, `#633/NORTH` — postal-address debris from the
  Coulouris book; being hierarchical, these also plant parent nodes in the tag tree.
- `#AppleTalk`, `#Name`, `#Routing`, `#Zone`, `#fragment`.

**Why the "Excluded files" setting is the only fix, established from Obsidian's own code.** Read out of
`%APPDATA%\obsidian\obsidian-1.13.7.asar`, not from the docs, because the docs are wrong here.
`MetadataCache.getTags()` iterates the file cache under `!this.isUserIgnored(r)`, and the tag pane's
`updateTags()` is built from `getTags()` — so `userIgnoreFilters` **does** filter the tag pane, even
though the setting's own description ("hidden in Search, Graph View, and Unlinked Mentions, less
noticeable in Quick Switcher and link suggestions") never mentions tags. All 18 `isUserIgnored` call
sites were checked: **`resolveLinks` and `getBacklinksForFile` are not among them**, so links, embeds
and backlinks keep working and the drawings still render.

**A filter that matched nothing, for months.** From `updateUserIgnoreFilters`: a string wrapped in
`/…/` becomes `new RegExp(inner, "i")` and matches anywhere in the path; anything else becomes
`new RegExp("^" + escaped, "i")` — an anchored **prefix**. The existing entry `Obsidian Plugins/` was
therefore dead, because the real path is `Meta/Obsidian Plugins/`. Nothing reported it, and the
templates' bogus `year<% tp.date.now("YYYY") %>` tag reached the tag pane as a result. Replaced with
`/Meta\/Obsidian Plugins\//`, which now covers 10 files.

**Applied.** `userIgnoreFilters` gained `/(^|\/)Filer\//` — verified to match **98 of 98** `Filer/`
files with **0** collateral; 112 of 663 `.md` files are now out of the tag index. Two plugin settings
moved with it: spaced repetition's `noteFoldersToIgnore` gained `**/Filer/**`
(`pathMatchesPattern = startsWith || minimatch`, so the glob works), and Omnisearch's `hideExcluded`
went **true → false** so those 98 files stay *findable* — they are downranked rather than hidden. That
trade-off is deliberate: the 78 Canvas labs and old exams under `Filer/Canvas/` are worth searching,
and core Search now skips them.

**The real finding: the Health Report had drifted from the audit.** `Vault-Audit.ps1` excluded
`Filer/Canvas/` and `Litteraturlista/`; the Dataview queries in `Atlas/Vault Health Report.md` excluded
only `Litteraturlista/`. **Dataview never consults `isUserIgnored`** — verified, its `main.js` contains
no reference to it — so the setting could not have fixed this. Replicating each query's declared scope
against the real files:

| Section | Listed | Of which `Filer/` |
|---|---|---|
| utan ämnestagg | 79 | 77 |
| utan typtagg | 78 | 77 |
| utan description | 77 | 77 |
| utan KTH-tagg | 77 | 77 |
| utan created/updated | 77 | 77 |
| utan H1 | 6 | 6 |

Five sections were showing **77 false positives each** while the audit printed `RESULT: clean`. Every
query now carries `!contains(file.folder, "Filer")`. The three tag-presence queries also gained the
audit's course-folder guard `regexmatch("KTH/\d{4} .+/[A-Z]{2}\d{3}[0-9X] .*", file.folder)`, which
removes the two remaining false hits — `KTH/_Kvalitetskoll.md` and `KTH/Generella Anteckningar KTH.md`
sit outside a course folder and the audit deliberately does not check them.

**Enforcement added, per the "a rule without a check will drift" rule.** `Vault-Audit.ps1` gained
`tagIndexNotExcluded`: it parses `.obsidian/app.json`, rebuilds Obsidian's filter semantics, and
reports any `Filer/` file still in the tag index (plus `tagIndexBadFilter` for an unparseable filter or
malformed JSON). A missing or emptied `userIgnoreFilters` reports every file, so deleting the setting
cannot pass silently. `InScope` was also simplified to a single `\\Filer\\` test: the three narrower
rules it replaced covered every file only **by coincidence**, which is not the same as enforcing the
rule — `notesInScope` stayed at **516**, confirming exactly that.

`Test-VaultAudit.ps1` grew to **30 expected buckets / 41 assertions**. The fixture now writes a
rule-breaking `Filer/Skrapad Bok.md` plus an `.obsidian/app.json`, and the violation phase empties
`userIgnoreFilters` so the new check must fire. Without the planted file the check would be vacuous and
would "pass" even if deleted.

**Trap, hit and recorded.** PowerShell's double-quoted strings do **not** process `\\`, so building the
fixture's JSON with `"…\\\\/…"` produced a literal-backslash regex and the test failed on a working
check. Build JSON filter strings from **single-quoted** PowerShell literals.

**`.obsidian/` is no longer wholly read-only.** `.kiro/steering/conventions.md` §4 now carves out
`userIgnoreFilters` as an editable, audited vault convention. A rule the audit reports but nothing is
allowed to repair is the worst of both worlds. `app.json` is tracked in git (217 files under
`.obsidian/` are), so the change propagates to any clone.

**Script library stood up (the second half of this change).** Three read-only scripts in
`Meta/Obsidian Plugins/Scripts/`, indexed in a new `.kiro/steering/scripts.md` so an agent finds them
instead of re-deriving them: `Get-ObsidianExcludes.ps1` (what each filter matches; flags **inert**
filters — the failure mode that hid `Obsidian Plugins/`), `Get-TagInventory.ps1` (the measurement above,
re-runnable), and `Get-SRIntegrity.ps1` (`-Save`/`-Compare` around any sweep). Each is self-contained
rather than sharing a module, deliberately: a dot-sourced library would add a load-order dependency to
the one script CI depends on. Each declares **what it counts** in its header, which is the F58 lesson.

**Scheduling-marker figure restated with its unit.** `Get-SRIntegrity.ps1` reports two scopes because
quoting one without its name is how a wrong number spreads. Today: **studyNotes 1354** `<!--SR:`
(631 files) and **wholeVault 1391** (663 files). The `1262` in F61/F65/F66 was correct for its date and
the same unit as `studyNotes`; the difference is content authored since, not drift, so those entries
stand as written. Incidental confirmation of F66: `==DISABLEDFLASHCARD==` is **0** in study notes and 13
in `Meta/` docs that quote the syntax.

**A whole-vault total cannot prove you changed nothing.** Mid-session the `<!--SR:` count moved
1372 → 1391. That was not this change: a review session landed at 16:32, adding *only*
`<!--SR:!fsrs,…-->` lines with UTC timestamps 14:20–14:31Z to two HI1031 notes, alongside a modified
`.obsidian/workspace-mobile.json`. A concurrent agent was also authoring flashcards in the same course.
Proof that this change touched no note content is `git diff --numstat`, which lists only docs, scripts
and settings files. Recorded in `.kiro/steering/environment.md` under "The vault changes under you,
mid-session", together with the tell that separates a review (schedule lines only) from an authoring
agent (card text).

**Verified.** `Vault-Audit.ps1` → **RESULT: clean**, `notesInScope=516` of 663.
`Test-VaultAudit.ps1` → **41 assertions, 0 failed**. `Get-ObsidianExcludes.ps1` → **clean**, 98/98
covered, 0 inert. `Get-SRIntegrity.ps1 -Compare` → **clean** against the snapshot taken before the doc
edits. `markdownlint-cli2 "**/*.md"` unchanged. No study note modified by this change.

---

### F68. ✅ DONE (2026-09-05) — the audit was inspecting 514 of the 516 notes it reported, and F67's new check would have failed CI

Found while reviewing the script library added in F67. Three separate silent defects, two of
them pre-existing and one introduced by F67 itself.

**1. `(?s)` made the Excalidraw test swallow whole notes.** The skip condition was
`$t -match '(?s)\A---\r?\n.*?excalidraw.*?\r?\n---'`. With `(?s)` the `.` crosses newlines, so
the lazy `.*?` runs from the frontmatter's opening `---` to **any later `---`** — and Markdown
uses `---` as a horizontal rule. Any note that merely *mentions* `excalidraw` before its first
rule was skipped by every content check.

Two notes qualified: **`Meta/Vault Standard.md`** and **`Meta/Vault Findings & Backlog.md`** —
this file. `notesInScope` counted them because it is `$md.Count`, computed before the skip, so
the audit **reported 516 and inspected 514**, printing `RESULT: clean` the whole time. Both were
missing the `description` that section 3 requires of every note in scope; descriptions have now
been added. Fixed by capturing the first frontmatter block once and testing only the capture
group.

**2. `$` does not absorb `\r`, so the new code-stripper skipped every CRLF file.** Auditing those
two docs surfaced 10 findings, every one a quotation artifact: Vault Standard's `# <Concept>`
example counted as a second H1, its `## Flashcards` example tripped the Flashcards-last
invariant, and `[[Other Concept]]` and `![[image.png]]` were read as a broken link and an
alt-less embed. The right fix is that **code is not prose**, so fenced blocks and inline code
spans are now blanked before the H1, H2, image-embed and wikilink checks.

The first version of that stripper closed on `^[ \t]*\1[ \t]*$` and cleared 9 of the 10. In .NET
multiline mode `$` matches immediately *before* the `\n` and leaves a preceding `\r` unmatched,
so the pattern **cannot match a line in a CRLF file**. This vault mixes both conventions:
`Vault Standard.md` is LF (382 bare LFs, 8 of 8 blocks matched) and this backlog is CRLF (2245
CRLFs, **0 of 6** matched). Hence the surviving `multipleH1` on this file, from the
`# Nätverk MOC` example inside a ```` ```text ```` block. Fixed with `\r?$`.

Both are now regression-tested rather than trusted. `Test-VaultAudit.ps1` plants
`af-mentions-excalidraw.md` (prose mention + a later `---`, no description) and asserts
`missingDescription` is exactly **2**, and `ag-crlf-fence.md` (a **CRLF** file whose only extra
`#` line sits inside a fence) and asserts `multipleH1` is exactly **1**. Either regex regressing
now drops one count while everything else still passes. 41 → **43 assertions**.

**3. F67's `tagIndexNotExcluded` would have failed CI on the next push.** The check reads
`.obsidian/app.json`, and `.github/workflows/vault-checks.yml` sparse-checkout excluded
`/.obsidian/`. Reproduced by cloning into `%TEMP%` with the workflow's own patterns and running
the audit there: **exit 1**, `tagIndexNotExcluded 1` on
`KTH/2025 Vår/CM1008 …/Filer/CM1008 Lean Canvas Grupp 10.md` — the one `Filer/` note that
survives the sparse filter, since the 17 `*.excalidraw.md` are excluded by name and
`Filer/Canvas/` and `Litteraturlista/` are gitignored.

Fixed by re-including that single file (`/.obsidian/app.json` after the `!/.obsidian/` line;
later patterns win). Verified in the same scratch clone: **exactly one** file lands under
`.obsidian/`, the working tree stays **1.7 MB**, 565 `.md` are checked out, and the audit with
the new setting is **clean, exit 0**. So the rule is enforced on every push rather than only
locally. Recorded in `add-a-convention` as the counterpart to the `-ContentOnly` rule: a check
reading tracked-but-unusual state needs CI to *check the file out*, not to skip the check.

**Numbers this corrected.** With all 516 notes actually inspected, `Get-NoteStructureCensus.ps1`
(new, see below) reproduces **8 of the 10** figures the docs quote — concept notes 396,
`## Definition` 342, `## Flashcards` 342, `## Kopplat till` 319, `## Tenta-fokus` 42,
Flashcards-last 342 of 342, bold-opening definitions 15, and `notesInScope` 516 matching the
audit exactly. Two were wrong and are now fixed in place: **concept collections 54 → 53**, and
**notes keeping cards outside `## Flashcards` 91 → 62** (`Meta/Vault Standard.md`, `llms.txt`).
The 91 was measured by an unrecoverable method; 62 is defined in the script's header.

**Library additions and wiring.** `Get-NoteStructureCensus.ps1` now owns the structure figures.
`Get-SRIntegrity.ps1` gained the `card_*` family — the per-card-line patterns that
`.kiro/skills/vault-bulk-edit/references/verification.md` used to restate by hand — so there is
one implementation instead of two; `card_multiRev` **225** and `raw_disabled` **0** reproduce
that table exactly, which is what validated the port. `verification.md` §1 now invokes the
script instead of listing regexes. `.kiro/README.md`, both skills, and `.kiro/steering/scripts.md`
cross-reference the library, and `scripts.md` carries a "figures these scripts own" table.
`traps.md` gained **T12** (CRLF `$`), **T13** (`(?s)` frontmatter overrun) and **T14** (Dataview
ignores Obsidian's excluded files), taking it from eleven to fourteen.

**Correction to F67's tag count.** `Get-TagInventory.ps1` shared the CRLF bug in defect 2, so its
fence stripper did nothing on CRLF files and it counted tags out of Dataview query blocks. With
the fix the totals are **69 distinct inline tags, 17 used by real notes** — not 70 and 18. The
figures F67 actually rests on are unchanged: **52** junk tags and **0** appearing in both
populations, so the blanket `Filer/` exclusion was safe either way. `#nosr` was the tag that
vanished; it exists only inside the Health Report's `FROM "KTH" AND #nosr` query, which is a
query, not a tag on that note.

**Verified.** `Vault-Audit.ps1` → **RESULT: clean**, `notesInScope=516` of 666, now genuinely
inspecting all 516. `Test-VaultAudit.ps1` → **43 assertions, 0 failed**.
`Get-NoteStructureCensus.ps1` `notesInScope` = the audit's. CI shape reproduced locally and
clean. `markdownlint-cli2` → **539 files, 0 issues**.

---

### F69. ✅ DONE (2026-09-06) — a flashcard-authoring agent shipped with two false claims, a silent scope change and 15 deleted cards; found by adversarial review, not by any check

**This entry documents a failure of my own work, which is why it is here.** The session that built
`.kiro/agents/flashcard-author.*` and rewrote `HI1031 Begrepp - Kap 02 Systemmodeller.md` reported
the change as verified and clean. Two independent adversarial reviews, run from a brief written in
the same session (`.kiro/reports/2026-09-06-flashcard-agent-adversarial-review-prompt.md`), found
four things the session's own verification had not:

1. **A handover claim about data that never existed.** The session reported preserving one card
   (`**Utelämnandefel** (omission)`) with its `<!--SR:-->` marker byte-identically. That file has
   **0** markers, `git show HEAD:` has 0, and the quoted marker string occurs in exactly one file in
   the vault — the brief that quoted it. Nothing was destroyed; the claim was fabricated.
2. **The card count was 87, not the 88 reported.** Two independent counting methods agree.
3. **`nosr` was added to the note**, removing all 87 cards from review — directly against **F64**,
   which records the author's decision as "HI1031 (keep Kap 1, 2, 4, 5)". Kap 02 was deliberately
   kept. The agent's own prompt forbids exactly this. Left in place pending the author's decision.
4. **15 of the 22 cards the note already had were deleted** by rewriting it from scratch. Nine
   removals are defensible de-duplication (`Begrepp/Klient-server-modellen.md:21`,
   `Begrepp/Peer-to-peer.md`), but `**Arkitekturmodell**` had **no successor anywhere in the vault**.

**Why nothing caught it.** The verification the session ran — marker counts, `git diff --numstat`,
markdownlint, `Vault-Audit.ps1` — is blind to all four. `numstat` reported `251/37` and was read as
"work added" rather than "37 lines removed, from what?". A whole-file `create` of a note with **no**
markers passes every marker check trivially, and the audit accepts `nosr` as a valid functional tag,
so it stayed clean throughout. **A rewrite is a deletion of everything in the file, and no check in
this vault treats it as one.**

**Fixed in the same change.**

- `write-flashcards/SKILL.md` gained **rule 12**: never delete or reword an existing card, and never
  change `nosr`. Rework a deck by *adding*; list proposed removals in the report. Rules renumbered
  12→13, 13→14.
- New hook `block-deck-scope-change.sh` (`write`) blocks a payload that adds `nosr` to a note lacking
  it, or drops it from a note that has it.
- `block-write-outside-course-notes.sh` and `protect-sr-data-write.sh` were **rewritten**. Both
  greped the whole payload, so a `Meta/` write was allowed whenever the card text happened to mention
  an allowed path (exit 0 where 2 was required), and the SR guard resolved its target to the *wrong
  file* when the content named another note first. Both now parse the `path` field only, with escaped
  quotes neutralised, reject `..`, anchor the allowed shape, and **fail closed** on a payload they
  cannot parse. The SR guard compares marker **identity**, not count — 41 markers reshuffled onto new
  questions used to pass.
- `.kiro/README.md`: the claim that `toolsSettings.write.allowedPaths` gives a hard guarantee was
  **wrong and load-bearing for two agents**. Per kiro-cli's Trust Configuration reference,
  `allowedPaths` are auto-approved and `deniedPaths` require approval; the hook is the only
  unconditional stop. `write` was removed from the agent's `allowedTools` (a tool listed there is
  trusted wherever it is pointed) and `shell` set to `denyByDefault: true`.
- Two over-claimed evidence tags in `SKILL.md` downgraded `[measured]` → `[indirect]`: the highlight
  rule (both effect sizes are Siefke; Geraci & Rajaram report `t(51) = 2.85`, no `d`; all of it is
  colour in word lists, not markdown) and the cue-overload rule (fan 3 was the highest level tested,
  and the study reports latency, not accuracy). `evidence.md` §20 no longer implies the compensating
  levers offset the `d = 0.45` premade-card penalty — they are available in both conditions.
- Six card defects corrected against the book: `"var statiska"` → `"relativt statiska"` (line 1061
  says *relatively* static); an unsupported clause removed from the asynchronous-solution card (1562
  states only the first half); a compound benign-failure card split (1642); two AJAX cards that
  restated `Kap 09 Web services.md:30` replaced by one card on the chapter-2 point they missed;
  Swedish/English mixed inside one list card; `Cachning` → `Caching` to match Kap 01.
- `**Arkitekturmodell**` restored as a card, plus one on the goal of an architecture (1037, 1077).

**Numbers (measured).** Kap 02: 87 → **89** cards (44 `::`, 22 `;;`, 23 `||`, 0 `??`), `<!--SR:` **0**
before and after, `cr=0`, no BOM, markdownlint **0 issues**, audit **clean**. Hook tests: **25**
simulated payloads across three write hooks, all with the expected exit code, including path
traversal, a decoy path in the content, marker reshuffling, `strReplace` marker deletion, and a
missing interpreter.

**One reported finding did not hold.** A reviewer flagged F64's "14 notes tagged" against 31 today as
a stale figure. **F65** documents the growth to 31 in the same session, so the record was already
correct — the reviewer had not read the following entry. Kept here because the documentation standard
says to record false positives too.

**Two residual gaps, deliberately not closed.** A hook whose interpreter is missing exits 255, and
any code other than 2 allows the tool, so moving Git for Windows silently disables every guard. The
`cmd /c "… || exit /b 2"` wrapper that converts this to a block was verified in a shell but **not**
against the hook runner, so deploying it risks replacing a working guard with a broken one. And
whether the engine fires these hooks per write is not observable from outside a live session. Both
are recorded in `.kiro/README.md` next to the hook table.

**The lesson, and it is not about flashcards.** Every one of the four findings was visible in a diff
the session could have run against itself. It ran `numstat` and read the number it hoped for. An
agent's report on its own work is not evidence, and "RESULT: clean" answers a different question than
"is what I just wrote true?".

---

## 🤖 AI-friendliness: accepted trade-offs

Deliberate, not bugs — documented so nobody "fixes" them by mistake:

1. **1,265 `<!--SR:…-->` scheduler comments** and **1,338 flashcard delimiters**
   (`::`, `;;`, `??`, `||`) are noise to an AI but drive the active spaced-repetition
   review schedule. **Never strip them in place.** `llms.txt` explains how to read them.
2. **Dataview blocks** in `_index.md` and the MOCs appear as literal code to an AI, and
   also render as raw query text on the published Quartz site. Accepted in exchange for
   live indexes inside Obsidian. The `` `= this.created` `` mirror line that used to sit
   in every note body was **removed in F35** — dates now live only in frontmatter.
3. **Better long-term option (not built):** a non-destructive `ai-export/` pipeline that
   copies notes with SR comments stripped, flashcards rewritten as plain
   `Term: definition` prose, Dataview blocks removed and wikilinks flattened — ideal for
   NotebookLM / RAG while leaving the originals and the review schedule untouched.
   Optionally merge each course's many small `Begrepp` notes into one dense document.

---

## 🔁 How to re-run this audit

The audit scripts lived in `%TEMP%` and are **not persisted** — recreate them, or better,
save them under `Meta/Obsidian Plugins/Scripts/`. Checks to reproduce:

1. Tag casing + vocabulary (case-**sensitive**; PowerShell hashtables are
   case-insensitive by default — use `StringComparer]::Ordinal`).
2. Frontmatter presence / tag style / duplicate tags / `created`+`updated` presence.
3. H1 count per note (0 = missing, >1 = too many).
4. Path-derived expectations: `KTH` + `year<YYYY>` + course code + type + subject.
5. Leftover `this.file.ctime|mtime`.
6. `_index.md` coverage per course folder.
7. Broken wikilinks: resolve each double-bracket target against all file basenames
   **and** relative paths (ignore embeds, i.e. targets preceded by `!`).
8. Folder-name and filename pattern inventories.

Environment gotchas learned the hard way:
- Long **inline** PowerShell sent to the shell gets mangled and can silently match
  nothing. Write a `.ps1` file and run
  `powershell -NoProfile -ExecutionPolicy Bypass -File <script>`.
- PowerShell 5.1 reads `.ps1` as ANSI, so **keep scripts pure ASCII** and read Swedish
  strings (`föreläsning`, `nätverk`, …) from a separate UTF-8 data file.
- Shell stdout capture is unreliable here — write results to a file and read the file.
- Always preserve each file's original BOM and line endings when rewriting.
- The vault is on Google Drive: deletions go to **Google Drive trash**, not the Windows
  Recycle Bin, and untracked files cannot be recovered with git.

### F70. ✅ DONE (2026-09-06) — the spaced-repetition fingerprint was counting only totals, and the Scripts folder's own rules were unchecked

Two gaps found while reviewing the new `flashcard-author` agent, both in the tooling rather
than in a note. Neither would have been visible from the vault: every check reported clean.

**1. `Get-SRIntegrity.ps1` compared vault totals, so three real damage modes passed it.**
The script was the required proof for any sweep, and a total is blind to all of:

- a marker **moved to another card** — copying an `<!--SR:-->` comment onto a reworded or new
  question keeps every count identical and transplants a schedule the old question earned. This
  is the one edit `write-flashcards` SKILL.md rule 11 forbids, and it is what
  `.kiro/hooks/protect-sr-data-write.sh` cannot see either, because that hook also compares
  counts;
- **deck scope**: adding `nosr` to a note removes its whole card set from review (F64) while
  every count stays put. This is not hypothetical — on 2026-09-06 a deck rewrite added `nosr` to
  `HI1031 Begrepp - Kap 02 Systemmodeller.md`, an 87-card note F64 had deliberately **kept** in
  the active deck, and nothing noticed;
- **per file**: 3 markers lost in one note while a phone review adds 3 to another nets to zero.
  `steering/environment.md` already warned that a whole-vault total cannot tell your edit from a
  sync; the script did not implement that warning.

Now recorded in the snapshot and diffed by `-Compare`: per-file card and marker counts, the
`nosr` flag per file, deck-scope totals, and a map from each marker's own text to the card it
sits under. The placement check keys on the marker text, so an ordinary review — which rewrites
the marker — cannot trip it; a typo fix on a carded line can, and says so.

**2. The rules in `.kiro/steering/scripts.md` were documented and unenforced, and rule 1 was
already broken.** Line 1 of `Vault-Audit.ps1` had carried an em dash since the file was created:
3 non-ASCII bytes in a comment, harmless in effect, in the one file whose header tells everyone
else to keep `.ps1` pure ASCII (traps T1). Fixed, and now checked.

**What changed.**

| File | Change |
|---|---|
| `Get-SRIntegrity.ps1` | per-file counts, deck scope, marker-to-card placement, `-SelfTest`; baseline schema 2, old baselines still compare on totals and say so |
| `Test-SRIntegrity.ps1` | **new** — 10 assertions, one planted defect each |
| `Test-ScriptHygiene.ps1` | **new** — checks the folder against scripts.md's own rules |
| `Vault-Audit.ps1` | em dash in line 1 removed; `WHAT THIS COUNTS` header declaring what `notesInScope` means |
| `Test-VaultAudit.ps1` | `WHAT THIS COUNTS` header: its numbers are assertions, not vault facts |
| `Get-TagInventory.ps1` | explicit `exit 0`, so the convention is visible in the file |
| `.kiro/steering/scripts.md` | both new scripts in the table, the four `-Compare` failure modes, refreshed figures |

**My own bug, kept here because it is the useful part.** The first version of the placement map
was keyed by marker text, which **collapsed** 221 of 1433 pairs: the legacy format writes fixed
values, so `<!--SR:!2000-01-01,1,250!2025-05-27,3,270-->` repeats across many cards in the older
notes. Rewritten as a list of pairs, it then reported **1574** pairs against 1421 real ones,
because PowerShell unrolls a returned list and a file with exactly **one** pair arrived as a bare
hashtable whose `.Count` is 2 (its key count). Both were caught only because the script prints
that total next to `raw_srComments` and the two did not reconcile. Assertion 9 in
`Test-SRIntegrity.ps1` is the regression guard for the second one.

**Numbers (measured 2026-09-06).** `notesInScope=516`; `<!--SR:` studyNotes **1369**,
wholeVault **1434**; complete `<!--SR:...-->` comments **1421** in 309 files (the 13-comment gap
is prose in `Meta/` and `.kiro/` that quotes the opening literal without closing it); cards in
the active deck **2186**, excluded by `nosr` **219**, notes tagged `nosr` **32**. The
`<!--SR:` and card figures move on their own — reviews add markers daily — so they are a dated
reading, not an invariant.

**Verified.** `Test-SRIntegrity.ps1` — **10 assertions, 0 failed**, including that a planted
`nosr` fires while every card count holds, and that a plain review does **not** read as a moved
marker. `Test-ScriptHygiene.ps1` — **clean, 12 files, 55 checks**, after it first reported 6
findings (the em dash, two missing headers, a missing `exit 0`, and the two new scripts not yet
indexed) and 1 false positive of its own (`sr-baseline.json` read as a missing
`sr-baseline.js`), which was fixed. `Test-VaultAudit.ps1` — **43 assertions, 0 failed**.
`Vault-Audit.ps1` — **RESULT: clean**. `markdownlint-cli2` — **0 issues**. No note was
touched: `git diff --numstat` names only the Scripts folder, this file and
`.kiro/steering/scripts.md`.

**Not done here.** A duplicate-card detector was considered and rejected for now. The duplicate
found the same day — two new AJAX cards restating an existing `**Ajax**` card in another chapter
note — is a *semantic* overlap with different wording, which an exact-match script would not
catch. It would have reported clean, and a check that claims more than it verified is the failure
mode this entry is about. The cue-count question (how many cards share a leading term) is
mechanical and remains a reasonable candidate.

### F71. ✅ DONE (2026-09-06) — the author's actual goal was nowhere in the vault, so a deck was authored against the wrong specification

**What was wrong.** Nothing in the vault recorded what the author is optimising for. Every doc
described *how* to author study material and none said *what for*, so an agent's only available
target was the chapter. The author stated it plainly on 2026-09-06:

> my goal isn't to learn the chapters and coursebook as a whole, it's to pass the exam.

That is not a preference, it is the specification, and its absence had already produced a
concrete defect. `HI1031 Begrepp - Kap 02 Systemmodeller.md` held **89 cards** covering all of
Coulouris chapter 2. The course publishes its exam questions in
`Filer/Canvas/Tentor/Tentafrågor HI1031 Distribuerade informationssystem.md`, and its chapter 2
section asks exactly **five**: trelagersarkitektur, MVC, middleware, fördelarna med
klient/server, mobil agent. Four of the five sit entirely inside the book's §2.3. Roughly **45
of the 89 cards** came from §2.4 — the interaction, failure and security models — behind which
there is no chapter 2 exam question at all. The deck was correct, well formed, audit-clean, and
testing the wrong thing.

**What was done.** The note was rewritten to **32 cards** in five sections, one per exam
question, each decomposed so the cards jointly reconstruct a complete answer rather than a
definition. The examination form matters to that shaping: the KursPM in the same Canvas folder
states HI1031 is examined by a **muntlig enskild examination** on 21–23 September, so every
question in scope carries its mechanism, its tradeoff and its failure mode, because an oral
examiner asks the follow-up. `nosr` was removed at the author's explicit request — the note had
**0** `<!--SR:-->` markers, so it had never been reviewed once.

The 32nd card was added later the same day, on the author's instruction: the three parts of MVC
existed only in `HI1027 Begrepp inför TEN1.md`, a finished course he no longer reviews, which left
exam question 2 with no card he would ever see. That is the first concrete application of F72's
self-containment rule, which is why the count here is 32 and not the 31 originally recorded.

| Where | Change |
|---|---|
| `.kiro/steering/product.md` | new section "What the author is optimising for" |
| `llms.txt` | the same statement, for external AI tools that never read `.kiro/` |
| `.kiro/skills/write-flashcards/SKILL.md` | exam questions read before the chapter; rule 12's author exception; `Linting: N files` in Verify |
| `HI1031 Begrepp - Kap 02 Systemmodeller.md` | 89 cards → 31, scoped to the five exam questions; `nosr` removed |

The goal is stated in **two** places on purpose. `steering/` is auto-loaded into an agent's
context; `llms.txt` is the entry point for tools that never see `.kiro/`. Neither can rely on
the other, so this is not the doc duplication `documentation-standard.md` warns about.

**Rule 12 was overridden, once, by the author.** `write-flashcards` SKILL.md rule 12 forbids an
agent deleting or rewording an existing card or changing a note's `nosr` tag, and F69 exists
because that rule was broken silently. Here the author instructed both, in as many words
("ignore rule 12 right now", and yes to removing `nosr`). The distinction the rule is actually
protecting is **who decided**, so it now carries a stated exception rather than a quiet one.

**Four things found while checking for duplicates, none of them the deck's own fault.**

1. **The exam asks about MVC and the coursebook never mentions it.** Searched every `.md`, `.txt`
   and `.json` in the vault, `Filer/` included, case-sensitively for `MVC` and
   `Model.{0,3}View.{0,3}Controller`: **zero** hits anywhere in
   `Distributed Systems Concepts and Design 2012 Edition 5.md`. It appears in HI1031 only in the
   KursPM, under the *labs* — "ASP.NET MVC, MVVM-mönstret" in weeks 41–43. So the theory exam
   asks a question its own literature does not answer.
2. **The MVC card already existed, in another course.** `HI1027 Begrepp inför TEN1.md` carries
   "Vilka är de tre delarna i designmönstret MVC?(3)" with review history, in an active note. Per
   F61's precedent the older copy is kept, so the three parts were **not** duplicated into
   HI1031; the new note adds only the request flow and the MVC-versus-treskikt distinction. The
   flow card is the one card in the deck not traceable to a source, is declared as such, and is
   to be checked against the ASP.NET lab material. That HI1027 note also holds the **same MVC
   card twice** (lines 75 and 201), an in-note duplicate F65 did not catch.
3. **The AJAX duplicate F70 predicted is real, and is now gone.** F70 closed with a
   duplicate-card detector rejected as unbuildable, naming "two new AJAX cards restating an
   existing `**Ajax**` card in another chapter note" as the example. That card is in
   `HI1031 Begrepp - Kap 09 Web services.md`; the Kap 02 AJAX card was dropped as out of scope,
   which removes the overlap as a side effect rather than by a check.
4. **`Skiktning` versus `**Protokollskiktning**` in HI1032.** Both are layering. The HI1031 card
   is therefore framed as the layering-versus-tiering *distinction*, which is what the exam
   question needs and is not a cross-course restatement.

**A hook gap.** `.kiro/hooks/block-deck-scope-change.sh` blocks a `create` that drops an
existing `nosr`, but its removal branch tests `CMD = "create"` only — a `strReplace` deleting
`nosr` from the frontmatter passes it untouched. The add branch has no such hole. Not exercised
here (the hooks are wired to the `flashcard-author` agent, and this work was done by the main
agent, which they do not watch) but it is the same class of defect as F70's count-versus-identity
gap: the guard checks one shape of a write and the damage has two.

**Verified.** `Vault-Audit.ps1` — **RESULT: clean**, `notesInScope=516`. `markdownlint-cli2` —
**Linting: 539 files, 0 issues** (the file count is the proof it ran; a scoped glob through
`cmd /c` first reported `Linting: 0 files`, traps T11). Line endings and BOM unchanged: the note
is **LF, no BOM**, 0 carriage returns before and after. Card counts in the new file: `::` 19,
`;;` 2, `||` 11 = **32 cards**; `==` **42**, i.e. exactly one highlighted phrase in each of the
21 single-answer cards and none in the 11 list cards, per SKILL.md rule 5. `<!--SR:` **0** before
and after, so no schedule existed to damage. `git diff --numstat` named only the note and
`llms.txt`.

**Not done, deliberately.** The out-of-scope cards were not relocated to a second note. 45 cards
of §2.4 material would be a deck nobody reviews, which is F64's problem again; they remain
recoverable from git history, and the author can ask for any of them back individually.

### F72. ✅ DONE (2026-09-06) — the skill told agents to skip a card another course already had, which is the opposite of how the author studies

**What was wrong.** `write-flashcards` step 2 instructed an agent to grep the **whole vault** before
adding a card and to skip it if any other note already carried it, and the anti-pattern table said so
in as many words: *"A new card duplicating one in another chapter note or `Begrepp/` — do not add
it."* That is exactly wrong for how the author actually works, which he stated on 2026-09-06:

> i dont actually mind duplicate cards that much. i dont practice old decks at all, once i'm
> done with a course then i drop that whole deck. therefore each deck for a course needs to be
> self contained.

The unit is the `Anteckningar/` flashcard notes — the `<CODE> Begrepp - Kap NN ...` decks he drills
during exam prep. A card whose only copy lives in a finished course's deck is a card he will never
see again, so the old rule quietly moved examinable material out of reach. F61's precedent pointed
the same way: it consolidated four cross-course duplicate **concept notes** onto the older course's
copy, which is right for `Begrepp/` reference material and wrong if applied to a deck.

**The policy now recorded.** A course's `Anteckningar/` decks must, between them, answer that
course's exam questions without depending on any other course's notes. Duplication **across**
courses is acceptable and often required; duplication with a `Begrepp/` note is acceptable, because
`Begrepp/` is shared reference material that happens to carry a card and counts toward
self-containment in neither direction; duplication **within one course's** decks is still waste.
Where two courses run in the same term — HI1031 and HI1032 both do in 2026 Höst — a cross-course
duplicate genuinely is reviewed twice, and that cost is accepted rather than optimised away.

| Where | Change |
|---|---|
| `.kiro/steering/product.md` | new paragraph: a finished course's deck is dropped, so each course's decks must be self-contained. The author's words quoted verbatim |
| `.kiro/skills/write-flashcards/SKILL.md` | step 2 scopes the duplicate grep to the same course's `Anteckningar/` decks; the anti-pattern row narrowed to the same course and an inverse row added (a card omitted because another course has it is now the defect); rule 9's cue-overload limit stated to bind **within** one course |
| `Meta/Vault Findings & Backlog.md` | dated notes on F61 and F63; F71's card count corrected 31 → 32; this entry |
| `README.md`, `.kiro/steering/product.md` | stale backlog range F1–F69 → F1–F72 |
| this file's frontmatter `description` | stale range F1–F67 → F1–F72 |

**The three ranges were set to F1–F72, not the F1–F71 asked for.** This entry lands in the same
change as the fix, so F1–F71 would have been stale the moment it was written — the failure mode
`documentation-standard.md` describes, committed on purpose. The deviation is recorded here rather
than left to be noticed.

**Deliberately not in `Meta/Vault Standard.md`.** Per `.kiro/skills/add-a-convention/SKILL.md` a rule
in the Standard needs a matching check in `Vault-Audit.ps1`, and semantic card duplication cannot be
checked mechanically — F70 considered a duplicate-card detector and rejected it for exactly this
reason: the duplicates that matter are the same fact in different words, which an exact-match script
reports clean. A rule in the Standard with no check drifts, and a check that claims more than it
verifies is worse than none. So this lives in steering (a fact about how the author works) and in the
skill (the authoring consequence), and nobody should re-litigate moving it.

**The author's words are quoted, not paraphrased.** F71 was caused by a goal nobody had written
down; a paraphrase of a policy is the same failure one step later, because the next agent cannot tell
a summary from the rule. Both quotes now sit in `steering/product.md`, dated.

**F63's mechanism re-measured while annotating it.** **21** concept notes physically in
`HE1033 Kommunikationsnät/Begrepp/` are tagged for HI1031 or HI1032 (ARP, BGP, DNS, HTTP,
OSI-modellen, Subnätning och CIDR, Sliding Window, OSPF, TCP, UDP and eleven more). All **33**
HE1033 and HI1027 notes are active and **none** carries `nosr`, so nothing is stranded today. Tag
sharing stays the right mechanism for concept notes; it is not a substitute for the current course's
own deck holding the card.

**Verified.** `markdownlint-cli2` — **Linting: 539 files, 0 issues**, glob passed unquoted through
`cmd /c` so the `Finding:` line resolved (traps T11). `Vault-Audit.ps1` — **RESULT: clean**,
`notesInScope=516`. This file is **CRLF, no BOM**: every write was made by a script that counts CR
and LF in the decoded text and aborts before writing if they differ, and each edit left them equal.
`.kiro/**`, `README.md` and `llms.txt` are **LF, no BOM** and stayed so. `git diff --numstat` against
a baseline taken before the work moved `.kiro/steering/product.md` from 38/2 to **55/2** and this
file (whose own count this entry is part of, so it is not quoted here), and nothing else.
`README.md`'s edit is two characters inside one line, so its numstat stays at 15/3 and the delta
cannot show it; `.kiro/skills/write-flashcards/SKILL.md` is untracked, so numstat cannot show it
either. Both were confirmed by grep instead — the range fix and the three skill edits were each read
back from the file. **No note under `KTH/` was touched**: the Kap 02 deck stayed at `92/37`, the
state the main agent left it in after adding the MVC card.

`llms.txt` was checked for a stale F-range and carries none; its reference to the backlog is by name
only, so it needed no edit.

**Outstanding, deliberately not acted on.**

- **Nothing is committed.** The whole of today's work is working-tree only: the Kap 02 deck,
  `llms.txt`, `product.md`, the skill, F71 and this entry. The author decides when it lands.
- `append-f70.ps1` sits untracked in the vault root, left over from F70's append. Deletions here go
  to Google Drive's cloud trash rather than the Recycle Bin, so it stays until the author says.
  **Superseded:** deleted on his instruction at 19:13 the same day, still 0 bytes. See F73.
- `%TEMP%\kap02-backup.md`, the only copy of the pre-rewrite 89-card deck, is left to expire: its 45
  §2.4 cards are the material F71 removed as waste, and `HEAD` still holds the older 22-card version.

### F73. ✅ DONE (2026-09-06) — a documentation audit: one instruction survived F72, one state file was false, one safety rationale was inverted, and fifteen figures had rotted

**Why this was done.** The author asked whether the docs were still accurate and whether any of
them contradicted each other. Nothing in the vault verifies documentation against reality — that is
the gap `documentation-standard.md` names and cannot close by itself — so every figure below was
re-measured before it was judged. Method: all six reporting scripts run fresh, the authoritative
docs read end to end, and two read-only subagents over the skills set and the `.kiro/` state files.

**The rule content held.** No doc contradicted another about a *convention*. Every live figure in
`product.md`, `README.md`, `write-flashcards/SKILL.md`, `vault-bulk-edit/references/verification.md`,
`evidence.md`, `add-a-convention` and `query-notebooklm` matched measurement. Verified as correct,
not assumed: 516 in scope, 396 concept notes, 342/342/319/42 sections, 53 collections, 62 notes with
cards outside `## Flashcards`, 15 bold openings; `README.md`'s "43 assertions, 30 checks, ~9 s"
(measured 43/0 in 8.8 s, all 30 buckets firing); `Test-SRIntegrity` 10/0; the `llms.txt` course
catalog matching the folders course-for-course at six terms and 23 courses; "all ten MOCs" (7
subject + 3 year); `flashcardTagsToIgnore` = `["#nosr"]`; Canvas folders for exactly the three
courses named; **zero** Dataview inline fields; all 12 Health Report queries carrying the `Filer/`
guard; all 8 hooks present; exactly 14 traps; and CI running what `README.md` says.

**Five defects that were not just numbers.**

1. **An instruction survived F72 by one file.** `write-flashcards/references/formulation.md`'s
   per-card checklist still asked "Does a card for this fact already exist **anywhere in the
   vault**?" — the exact rule F72 reversed four hours earlier. The parent SKILL.md was correct, the
   reference file was not, and an agent runs the checklist. Its cue-overload item and its
   `Caching` example had the same fault. This is the second time a policy landed in a SKILL.md
   while its `references/` lagged; a skill is not updated until its references are.
2. **`.kiro/current-state.md` asserted the opposite of the truth.** It read "nothing in flight.
   Everything is committed, both remotes match" while the working tree held **31 modified and 20
   untracked files** — all of F71 and F72. The commits did match (`cecab1d` both sides), which is
   how the sentence stayed plausible. The file's own rule says a stale state file is worse than
   none.
3. **A safety rationale was inverted in two places.** `hooks/block-write-outside-reports.sh` and
   `reports/README.md` both said the hard guarantee was `toolsSettings.write.allowedPaths` and the
   hook merely a backstop. `.kiro/README.md`, the sibling hook and the 2026-09-06 adversarial
   review all say the opposite: `allowedPaths` only auto-approves, `vault-auditor.json` has no
   `deniedPaths`, and the hook's exit 2 is the only unconditional stop. The runtime block was
   never broken — only the reasoning a future editor would rely on when weakening it.
4. **The public landing page overstated the vault by 44 notes.** `index.md` said "Cirka 560"
   where every other doc and the audit say 516.
5. **`llms.txt` had drifted from `product.md`.** It carried the exam-goal section but not the
   deck-self-containment policy, which F72 requires to exist in both because neither file can rely
   on the other. It also still taught `==DISABLEDFLASHCARD==` as something a reader will meet,
   while `Vault Standard.md` §4 already said the vault had stopped using it — measured **0**
   occurrences in any study note, the 14 remaining all being `Meta/` and `.kiro/` prose about it.

**Fifteen figures corrected.** Doc value → measured value.

| Where | Was | Is |
|---|---|---|
| `Vault Standard.md` §6, `conventions.md` §4 | 98 of **663** `.md` | 98 of **673** |
| `Vault Standard.md` §6, `Get-TagInventory.ps1` header | **70** distinct inline tags | **69** (`scripts.md` already said 69) |
| `Vault Standard.md` §4 | bold definitions: 15 do, **341** do not | 15 of 342, so **327** do not |
| `Vault Standard.md` intro | lint expectation "only the deviations listed in F52" | **0 issues**; F52 itself closed its last 12 |
| `.markdownlint-cli2.jsonc` | inflated from **804** to 1673 | **767** → 1673, per F52, T4 and lessons-learned |
| `traps.md` T5 | `-ContentOnly` covers **561** notes | **516** |
| `traps.md` T11 | confirm `Linting:` says **538** | **539**, and the rule reworded to "non-zero and plausible" |
| `traps.md` T12 | Standard **382** LF, backlog **2245** CRLF | **383** and **2681**, both labelled as growing |
| `scripts.md` figures table | 112 of **670**; nosr **32**; deck **2186** / **219**; wholeVault **1433** | 112 of **673**; **31**; **2218** / **130**; **1441** |
| `scripts.md` | `Test-SRIntegrity.ps1` ~**6** s | ~**9** s (8.9 measured) |
| `documentation-standard.md` | **538** linted files; site 648 pages / 44 broken links | **539**; the 693 / 85 pair derived later in the same file now named as the current one |
| `hooks/protect-sr-data.sh` | "~**1900** flashcards" | **2218** active cards, **1425** markers |
| `agents/vault-auditor-prompt.md` | example "129 of **352** concept notes" | "77 of **396**" |
| `llms.txt` | `## Tenta-fokus` "about 1 note in **8**" | 42 of 396, so roughly **1 in 10** |
| `Vault Standard.md` §6, `llms.txt` | `*.opt.md` / `*.ai.md` conversions exist | **none exist**; rule kept as forward-looking |

**Two config-versus-doc mismatches, fixed on the config side where the doc was right.**
`vault-auditor-prompt.md` told the auditor to run markdownlint while `vault-auditor.json`'s
`allowedCommands` had no pattern for it, so the instruction could only fail; the one read-only
invocation is now allowed and the prompt gives the form that actually works here
(`cmd /c` with the glob **unquoted**, T11) rather than the quoted PowerShell form. And
`flashcard-author-prompt.md` claimed "those five commands are the only ones", while its JSON also
permits read-only `git status` / `diff` / `log` / `ls-files` / `show` — the prompt now states the
allowlist as it is.

**A defect found only because the file was being edited: `scripts.md` was mojibake.** Eleven em
dashes, eight arrows, two section signs and the three Swedish letters in its own "keep every `.ps1`
pure ASCII" rule were stored as CP1252 mis-decodes of UTF-8 (`â€”`, `â†’`, `Ã¥`). It rendered as
garbage in a file that is auto-loaded into every agent's context, and nothing flagged it: the audit
does not read `.kiro/`, the linter excludes it, and Markdown does not care. Repaired by replacing
the six sequences byte-exactly — 25 non-ASCII characters remain, all of them legitimate now, and
no other doc in the vault has the problem (checked all 29 `.kiro/**` `.md` files plus `llms.txt`,
`README.md`, `index.md` and the Standard). **A wrong character is as much a doc bug as a wrong
number, and neither has a check.**

**Verified.** `markdownlint-cli2` — **Linting: 539 files, 0 issues**, glob unquoted through
`cmd /c`. `Vault-Audit.ps1` — **RESULT: clean**, `notesInScope=516`, run last.
`Test-ScriptHygiene.ps1` — **clean, 12 files, 55 checks**, required because
`Get-TagInventory.ps1`'s header changed. Every edited file kept its own line endings and BOM state:
`.kiro/**`, `llms.txt`, `index.md`, `README.md`, `Meta/Vault Standard.md` and the two configs are
**LF, no BOM** (CR=0 after); this file is **CRLF, no BOM** and its CR and LF counts were equal
before and after, checked by the script that wrote it, which aborts on a mismatch. **No note under
`KTH/` was touched** — the Kap 02 deck stayed at `92/37`.

**Both gates went red four minutes later, and not because of this entry.** At 19:07 the same two
commands reported `markdownlint` **57 issues in 1 file** and the audit `RESULT: deviations found`
with `noFrontmatter 1` at `notesInScope=517`. Every one of the 58 findings names the same file:
`nblm1.md`, a NotebookLM research dump the parallel agent wrote into the **vault root** at 19:00.
It is in scope by construction — `Meta/Vault Standard.md` §6 exempts `index.md` and `README.md` by
name, so any *other* root-level `.md` is audited like a note and fails on the frontmatter it does
not have. Nothing was done about it here: it is another agent's in-flight file, and
`.kiro/steering/environment.md` says not to touch one. The clean results above stand as measured at
19:03; a re-run reproduces them only after that file is moved, renamed with a frontmatter block, or
gitignored. Recorded rather than quietly re-run, because "the audit was clean when I looked" is the
kind of claim this backlog exists to make checkable.

**Outstanding, unchanged from F72.** Nothing is committed: the working tree now holds this audit's
edits as well, and the author has decided to leave both that and `nblm1.md` as they are for now.
`append-f70.ps1` is **deleted** (2026-09-06 19:13, on the author's instruction): it was **0 bytes**,
created 13:02:19 and never written to — a `write` that made the file and never delivered its
content, left over from F70's append, which itself landed fine. Untracked, never in history on any
branch, matched by no `.gitignore` rule, and referenced nowhere but this backlog. Neither gate could
see it, because the audit reads only `.md` and the linter globs `**/*.md` — the difference from
`nblm1.md`, which is a root-level `.md` and so gets audited like a note. It was cleared because an
untracked *and* unignored file is one `git add -A` away from being in a public repository for good,
and because a one-off script in the vault root sits against `scripts.md` twice: vault scripts live
in `Meta/Obsidian Plugins/Scripts/`, and exploration belongs in `%TEMP%` until it has been useful
twice. Every script this session's work needed was written there for that reason. Deletion went to
Google Drive's cloud trash rather than the Recycle Bin, and git cannot restore an untracked file —
neither matters at 0 bytes, but the asymmetry is why the file waited for an instruction instead of
being tidied away.

**The vault moved while this was being written, which is the point.** A second agent was editing
`.kiro/skills/query-notebooklm/` in parallel — it added `references/corpus-acquisition.md` at 18:35
and `nblm1.md` in the vault root at 19:00 — and Obsidian rewrote its own plugin state. So the
markdown total this entry quotes as **673** (measured 17:45) read **675** by 19:03, and `.gitignore`
went the other way under an edit that was not mine. Nothing here is wrong because of it: the
denominator is a dated reading, `notesInScope` held at **516** through both audits, and no file
another agent was holding was touched. It is recorded because a figure rotting inside the very
entry that fixes fifteen rotted figures is the cleanest possible demonstration of why prose copies
are convenience and the script is the source. `Vault-Audit.ps1` prints the total; quote it, not this
paragraph.

**What this says about the doc system.** Every defect above was in a file that no tool reads:
`.kiro/**` is outside both the audit and the linter, and `index.md` is in scope for neither's
content checks. The vault's conventions are enforced; its documentation is not, and the only thing
standing between a rotted doc and a wrong action is somebody re-measuring. That is now on record as
the reason to re-run this audit rather than trust it — the figures above will rot the same way.

### F74. ✅ DONE (2026-09-08) — the documentation gap F73 named was still open, and it corrupted a skill in nine places while both checks reported clean

**Why this was done.** F73 closed by noting that `.kiro/**` sits outside both the audit and the linter,
so nothing verifies it. That was recorded and left. On 2026-09-07 a bulk replacement across five files in
`.kiro/skills/query-notebooklm/` corrupted **nine** passages, and the corruption survived a full working
day because both tools were run and both reported success.

**The damage.** `SKILL.md` read `across tiers — ––50**, so six to fifteen runs`. Everything from the
start of each search string up to the number had been replaced by a dash. Three of the nine sat in the
anti-pattern table, whose entire purpose is to state what a Deep Research run costs. Repaired by
reconstructing each of the nine sentences and reading them back; verified afterwards as zero
adjacent-dash sequences across all five files.

**Two process failures caused it.** The replacement ran over five files with no dry run and no backup,
against `conventions.md` section 3 and the `vault-bulk-edit` skill, and the result was never read back.

**The check that reported clean was checking nothing.** `.markdownlint-cli2.jsonc` lists `.kiro/**` under
`ignores`, commented "agent context, tooling". So linting that glob prints `Linting: 0 files` and then
`Summary: 0 issues in 0 files`. Every such run in that session had been piped through a filter for the
word Summary, which printed the second line and hid the first. A vacuous pass was reported as
verification roughly a dozen times.

**Fix: `Meta/Obsidian Plugins/Scripts/Test-DocHygiene.ps1`** — 10 198 B, pure ASCII, LF, no BOM,
read-only, exit 0 clean / 1 findings. It is the first tool that reads `.kiro/`. Four checks in two
scopes. *Authored* docs, meaning everything except `.kiro/research/`, are checked for a BOM, trailing
whitespace, runs of three or more newlines, the **corruption signature of a botched bulk replacement**
(adjacent en/em dashes, four mojibake byte sequences), and any doc naming a `Scripts` PowerShell file
that does not exist. *Verbatim* research artifacts are kept byte-exact and checked only for BOM and
corruption. CR characters and the skill navigation invariant are reported as **notes, not findings**,
because neither is damage and a permanently red check gets switched off.

It earned its place immediately, three times over. On first run it found a genuine **mojibake em dash**
in `corpus-acquisition.md` at L314 (U+00E2 U+20AC U+201D) that an adversarial reviewer had reported the
day before and I had dismissed as harmless; the file went 35 308 to 35 306 characters. Its dead-reference
check exists because `environment.md` was edited to name `Test-DocHygiene.ps1` one minute before the file
existed. And three of its eleven first-run findings were false positives — docs quoting the damage on
purpose, and dated reports naming their own throwaway scripts — which is why inline code spans and
`.kiro/reports/` are now exempt.

**Registered in the same change:** the table and the "which one to reach for" list in
`.kiro/steering/scripts.md`, per rule 5. `Test-ScriptHygiene.ps1` reports **61 checks, exit 0**.

**Traps T16 to T18 added, taking `traps.md` from fifteen to eighteen.** All three break a *verification*
rather than the work, which is worse: a false negative in a check makes you report a fix that never
happened. T16, an unescaped pipe in a "literal" pattern is alternation, so an empty branch matches at
every offset and a one-row search returned **31 372 matches** in a 31 KB file. T17, a phrase search fails
on text that is present, in four ways — line wrapping, blockquote markers, digit grouping (8 290
against 8,290) and unicode punctuation (U+2212 for minus) — which produced four wrong answers in one
day. T18, a backtick inside a double-quoted string is an escape, so a six-backtick fence pattern becomes
three, and a fence count appeared to move from 4 to 6 in an unchanged file. T18 then bit again while this
very entry was being written.

Four more went to `environment.md` as *related but not silent*, since each throws: a long inline command
refused with `Access is denied. (os error 5)`; two variables differing only in case being one variable,
which wiped a path and made four reads return null; a helper function losing to a built-in alias; and
`if` not being an expression in 5.1. `environment.md` also gained a **What is not checked** section,
because `traps.md` was already claiming that file documented these.

**Three lessons recorded** in `.kiro/lessons-learned.md`, now thirteen dated entries. That a false
negative in my own check is the most dangerous measurement I make, because absent is the one answer
nobody questions. That quoting a table without its baseline row loses the only thing that made its
numbers mean anything: a report had reproduced a benchmark table with a correct value column against
labels shifted by one row, having silently dropped the human-versus-human baseline, so it presented that
baseline as a model score and the worst configuration as the best available. And that a document
bibliography should be measured before its conclusions are read — two outside documents were rejected
on two numbers and one word-search (**46 and 35 unique domains, 19.6 % and 0 % academic, 35 uses of
evasion, undetectable or bypass**), and an experiment found two days later that the central tactic one of
them recommended has no significant effect after correction.

**The skill was hardened, then audited by two independent reviewers.** `query-notebooklm` is now five
files and about 103 KB: six tested prompt levers, an eleven-check list for distrusting an answer, and
eleven measured ways a report or an answer has misled us. The reviewers examined about 35 claims and
found the adversarial content sound — every fabrication trace reproduced against the local reports —
while the skill own bookkeeping was wrong in eight places. Both **pasteable contracts were older than the
versions actually tested**: the custom-instructions block was 704 characters and carried neither the title
clause nor the echo clause the skill calls its highest-value line, and the acquisition skeleton lacked the
title clause whose absence the skill documents as having caused four unfindable citations. Rebuilt to
1 365 and 1 877 characters. Also corrected: a contract length stated as 952, which is the query skeleton
number misapplied; a per-run range of 20 to 50 in ten live places after 18 to 50 had been established;
"a third of the budget" for what is a sixth; an import-failure rate given as both 2 of 92 and 16 of 150
when five runs give **24 of 185, 13.0 %**; a nine-check list that had become eleven two hours earlier;
and "three" against "four" levers where there are six.

**One unit error of the F58 kind.** The peer-reviewed share row counted runs 1 and 2 against sources
*imported* and runs 3 to 5 against sources *cited*, so the row read as a trend and was not one: run 3
at 13 of 23 cited is **72.2 %** on an imported basis, not 56.5 %. The denominator is now printed per
column, with a warning against reading the row as a trend.

**Research artifacts, none of them in git.** `.kiro/research/` holds five verbatim Deep Research reports
and `2026-09-07-llm-style-what-survived-checking.md`, a 38 KB distillation sorting every figure into four
tiers by how hard it was checked: asked of a primary source, stated by a primary source, resting only on
one of our own reports, or checked and found wrong. The reports carry **three known fabrications** and the
distillation is the only place that records which. It also lists six claims of mine that had to be
corrected, each with the method that caught it.

**Verified.** `Vault-Audit.ps1` clean, exit 0. `Test-ScriptHygiene.ps1` 61 checks, exit 0.
`Test-DocHygiene.ps1` clean, exit 0, one note. All five skill files LF, no BOM, no trailing whitespace,
no blank-line runs, zero adjacent-dash sequences. Note what this entry cannot claim: markdownlint still
does not lint `.kiro/`, deliberately, so Markdown *syntax* there is checked by nothing — only encoding,
whitespace, corruption and dead references are.

### F75. ✅ DONE (2026-09-08) — a plugin that had done nothing for as long as it was installed, and a documented automation that never ran

**Why this was looked at.** A survey of the community plugin registry — **7 407 plugins, 734
themes**, read from `obsidianmd/obsidian-releases` — asking whether any were worth adding. The
answer was none. Four filters remove almost everything: the vault publishes to Quartz, so any
plugin with its own syntax renders as raw text on the site; it holds a live review schedule and a
script-enforced standard, so anything that writes to notes is a hazard; `product.md` calls a second
way of doing something a regression; and anything not aimed at an exam question is waste. The value
of the survey was what it found in the plugins **already installed**.

**Finding 1: the Linter plugin was inert, and unguarded for the day it was not.**
`.obsidian/plugins/obsidian-linter/data.json` had `lintOnSave: false`, `lintOnFileChange: false`,
`lintCommands: []` and every rule `"enabled": false`. It did nothing at all. What made it worth
acting on was `foldersToIgnore: []` and `filesToIgnore: []` — the first enabled rule plus "lint all
files" would have swept the Templater templates and every flashcard region with no exclusions,
in-editor and with no dry run. That is the accident `conventions.md` §2 already records from
markdownlint's MD034 breaking the course template, minus the safety net.

**Removed rather than configured.** Its `filesToIgnore` entries are `{match, flags, label}` regexes
— read out of `main.js`, same shape as `userIgnoreFilters` — so fencing it off was feasible: five
regexes would have covered `Filer/`, `Litteraturlista/`, the templates, `*.excalidraw.md` and
`.kiro/`. It was rejected on maintenance cost, not mechanism. Keeping it meant a second ignore list
mirroring `.markdownlint-cli2.jsonc` with nothing checking that the two agreed, which by
`documentation-standard.md` earns a rule in the standard and a check in the audit. Removing it needs
none of that: `markdownlint-cli2` covers Markdown syntax, CI runs it on every push, and the plugin
count goes **15 to 14**.

**How it was removed.** Obsidian was confirmed **closed** first — a running instance rewrites plugin
state from memory and would have restored the entry. `data.json` had uncommitted changes, so the
folder was copied to `%TEMP%\linter-removal-backup-2026-09-08-112651` (four files, 918 KB) and then
**moved** out rather than deleted, so nothing went to Drive's cloud trash and no git history was
relied on. `community-plugins.json` went **15 to 14** entries and **358 to 337** characters,
rewritten preserving its exact format: LF, no BOM, two-space indent, no trailing newline.
`.obsidian/plugins/` now holds 14 folders, matching the 14 ids.

**Finding 2: the standard documented an automation that was switched off.** `Meta/Vault Standard.md`
§3 stated that "The Obsidian Linter plugin auto-updates `updated` on save". With every rule disabled
that had not been happening for as long as the plugin was installed, so `updated` has been
maintained **by hand** throughout. The bullet now says so. This is **not** a consequence of the
removal — the removal changed nothing functional; it made a false sentence visible. Whether
`updated` values across the vault have gone stale is open, and was not measured here.

**Finding 3: Dataview is frozen, and the dependency is wider than it looked.** Last upstream release
**0.5.70, 2025-04-07**; the vault runs **0.5.68**. The blast radius was first stated as two `Atlas/`
notes and is actually **31 notes holding 147 `dataview` blocks** — including all 24 course
`_index.md` files at five each, the three year MOCs, `_Kvalitetskoll.md`, `Tenta-prioritering.md`
and `Kurs Index Template.md`, so every future course inherits it. No migration: Datacore is
`0.1.29` and core Bases is `"bases": false` and cannot express these queries.

The mitigation already existed and was written down nowhere: `.obsidian/` is **tracked** — 217
files, plugin `main.js` included — so `git checkout -- .obsidian/plugins/dataview/` restores a
working build. Verified by `git cat-file -s HEAD:.obsidian/plugins/dataview/main.js` and the file on
disk being **1 302 069 bytes** each. Recorded in `.kiro/steering/environment.md` together with why
the loss would be survivable: every figure the standard quotes is owned by `Vault-Audit.ps1` and the
`Get-*` scripts, so Dataview powers navigation only, and losing it costs browsing comfort rather
than correctness.

**One of my own recommendations was worthless, and is recorded as such.** I proposed turning off
Dataview's auto-update. Upstream has been dormant since April 2025, so there is no update to
receive; the setting is also stored outside the vault — absent from every `.obsidian/*.json` and
from `%APPDATA%\obsidian\obsidian.json` — so it is a UI toggle no script can set. The real risk is
an Obsidian API change, which that toggle would not address.

**Noticed in passing, deliberately not touched.**
`.obsidian/plugins/obsidian-spaced-repetition/` holds an untracked
`data (conflict 2026-09-07-10-27-11).json`, a Google Drive sync conflict copy of
spaced-repetition state. Left alone under `conventions.md` §1: it needs the author's decision about
which copy is authoritative, not an agent's guess.

**Also corrected.** Three copies of the F-range read `F1-F73` while F74 already existed —
`README.md`, this file's own `description`, and `.kiro/steering/product.md`. All now read `F1-F75`.

**Verified.** `Vault-Audit.ps1` **clean, exit 0**, `notesInScope=517` of 690 markdown files.
`Test-DocHygiene.ps1` **clean, exit 0**, 35 authored and 6 verbatim files, one pre-existing CRLF
note. `markdownlint-cli2` **Linting: 540 files, 0 issues, exit 0**, with the `Finding:` line
confirming the glob expanded (T11). Line endings were checked before editing and preserved: this
file is CRLF (2 922) and `Vault Standard.md`, `README.md`, `product.md` and `environment.md` are all
LF — the mixed convention T12 exists for. Nothing under `KTH/` was touched, so no flashcard or
`<!--SR:-->` data was at risk and no `Get-SRIntegrity.ps1` baseline was needed.

**Addendum, same day — the Git plugin went too, for the same reason.** `obsidian-git` was configured
to do nothing automatic: `autoSaveInterval`, `autoPushInterval` and `autoPullInterval` all `0`,
`autoPullOnBoot` and `autoBackupAfterFileChange` both `false`. The 75 uncommitted paths in the working
tree were the visible consequence — nothing had been committing. **No document in the vault referenced
it**, so removing it created no dead reference. The author's workflow is the git CLI or an agent, and
on mobile the plugin had just been disabled along with twelve others.

Its one active behaviour was `refreshSourceControlTimer: 7000`, polling git status every seven seconds
against a 445.9 MB repository on Google Drive. Whether that runs with the source-control view closed
was **not** established, so it is recorded as a cost of unknown size rather than a measured one.

**Four footprints, all removed in one change**, Obsidian confirmed closed first and everything backed
up to `%TEMP%\git-plugin-removal-2026-09-08-212048` before anything moved: the plugin folder (moved out,
not deleted, so nothing entered Drive's cloud trash); `community-plugins.json` **14 to 13** entries,
format preserved; `hotkeys.json` **64 to 62** keys, dropping the two deliberate bindings
`obsidian-git:commit-specified-message` (Alt+Mod+C) and `obsidian-git:open-git-view` (Alt+Mod+V), with
its zero CRLF count preserved; and the leftover `.obsidian/plugins/obsidian-git/obsidian_askpass.sh`
line in `.git/info/exclude`. `.obsidian/plugins/` holds 13 folders matching the 13 ids.

**Two references were left on purpose.** `workspace.json` and `workspace-mobile.json` still name the
plugin's view. Both are app-generated layout state that Obsidian rewrites on launch, and hand-editing
them risks the saved layout for no gain. `.git/index` also still lists the four tracked plugin files;
that clears when the deletion is committed.

**Verified.** `Vault-Audit.ps1` clean exit 0, `Test-DocHygiene.ps1` clean exit 0, `markdownlint-cli2`
540 files 0 issues exit 0. A full-text scan of the vault for the string `obsidian-git`, excluding
`.git/objects`, returns only those three expected files.

**Second addendum, same evening — a plugin census, two more removals and one setting.** Every remaining
plugin was checked for evidence of use rather than judged by name, which changed the answer twice.

**LanguageTool removed, on privacy grounds rather than performance.** Its config was
`serverUrl: https://api.languagetool.org` with `shouldAutoCheck: true` and `autoCheckDelay: 3000`, so
note text was being sent to a third-party API three seconds after the author stopped typing, silently
and by default. It was the only plugin in the vault that transmitted note content off the machine.
Obsidian's native spellcheck is already on (`"spellcheck": true`) with a 150-entry Swedish custom
dictionary, so nothing was lost. Three hotkeys went with it —
`ltaccept-suggestion-1`, `-2` and `-3`.

**Settings Search removed as superseded by core.** Obsidian 1.13.7's asar contains `Search settings`
(4 occurrences) and `searchSettings` (8), and the plugin had **no `data.json`**, meaning it had never
been configured. The asar strings are suggestive rather than conclusive; the removal is trivially
reversible if the native search turns out not to cover it.

**Omnisearch kept but fixed:** `useCache` **false to true**. It had been rebuilding its entire index at
every launch, over the notes plus 17.6 MB of extracted PDF text. `PDFIndexing` stays `true` because
core search cannot read PDF contents and the literature is the reason the plugin is there.
`httpApiEnabled` stays `false`, and `DANGER_forceSaveCache` was deliberately left off.

**Three plugins cleared by the census, against expectation.** *Style Settings* is not decoration: it
holds 3 399 characters of configuration for the Prism theme, which `appearance.json` confirms is active
(`"cssTheme": "Prism"`), so removing it would revert the theme to defaults. *Icon Folder* carries
deliberate rules keyed to this vault's folder vocabulary — `Litteraturlista`, `Anteckningar`, `Begrepp`,
`Excalidraw`, `Kurs Mapp Mall` — though it is worth knowing it costs about 60 MB of icon packs under
`.obsidian/icons`, of which `tabler-icons.zip` is 29.6 MB. *Advanced Tables* earns its place on
measurement: **85 of 537 study notes contain a table, 445 table rows in total**.

**Still open, by the author's choice:** Excalidraw (5.1 MB, the largest remaining plugin, serving 17
drawings that all belong to one finished 2024 course) and Tag Wrangler (131 KB, never configured).

**Two references left untouched on purpose:** `.obsidian/plugins/obsidian-style-settings/main.js` and
`.obsidian/themes/Prism/theme.css` both mention the removed plugins. Both are third-party files, and the
CSS is inert once the plugin is gone.

**Net effect across this entry and both addenda: 15 enabled plugins to 11.** Removed in order — Linter,
Git, LanguageTool, Settings Search.

**Verified.** `Vault-Audit.ps1` clean exit 0, `Test-DocHygiene.ps1` clean exit 0, `markdownlint-cli2`
540 files 0 issues exit 0. `community-plugins.json` **13 to 11** with format preserved; `hotkeys.json`
**62 to 59** keys; `.obsidian/plugins/` holds 11 folders matching the 11 ids; and a scan of every JSON
file under `.obsidian/` for either plugin name returns nothing.

### F76. ✅ DONE (2026-09-08) — a review of the theme and its settings, whose headline finding was wrong and whose four real defects were underneath it

**Why this was done.** The author asked for a thorough review of the Prism theme, the Style Settings
configuration and the hand-written CSS snippet, and explicitly asked that every claim be adversarially
reviewed by subagents before anything was changed. Two independent reviewers were commissioned in
parallel: one briefed to **refute** nine specific claims, one briefed to review the same files fresh
without being shown them. Both were read-only and both had a stated length cap. That instruction is
the reason this entry is not simply wrong.

**The theme itself is healthy and stays.** `damiankorcz/Prism-Theme`, **503 stars, MIT, not archived**,
and the installed **3.8.0 is the current release** (2026-01-01). `minAppVersion` 1.11.3 against the
app's 1.13.7. Cadence is slowing — 3.5.x mid-2024, 3.6.0 Oct 2024, 3.7.0 Oct 2025, 3.8.0 Jan 2026 —
with 11 open issues, so it is alive rather than actively developed. `theme.css` is **1 200 419 bytes**
with **1 134 custom-property declarations of 365 distinct names** and one `@settings` block.

**The headline finding was wrong, and is recorded in `.kiro/lessons-learned.md`.** I reported that
`"monospaceFontFamily": "Inter"` was making every code block render proportionally, having traced
Obsidian's cascade
(`--font-monospace: var(--font-monospace-override), var(--font-monospace-theme), var(--font-monospace-default)`)
and confirmed Prism sets only the theme layer, to `"JetBrains Mono"`. The mechanism was right; the
conclusion was not. **Neither Inter nor JetBrains Mono is installed** — 378 entries in
`HKLM:\...\CurrentVersion\Fonts`, zero matches for either, while Consolas (4), Courier New (6) and
Lucida Console (1) are present. `font-family` is a fallback stack, so code was already monospaced.
The adversarial reviewer flagged exactly this dependency.

**A second claim was refuted outright.** I had written that the snippet "fights the theme" over
highlights, caret and active line. `theme.css` contains **0** occurrences of `.cm-content` and **0** of
`.cm-active.cm-line`, and its single `caret-color` rule targets a Quiet Outline input, not the editor
caret — so the theme styles neither. On highlights the theme's rule is
`body:not(.pt-disable-mark-highlight-styling) mark[class]`, which **outspecifies** the snippet's
`.markdown-preview-view mark`; the snippet wins only for classless `<mark>`, which is what `==` produces.

**Four defects were real and are fixed.**

1. **`monospaceFontFamily` "Inter" to ""**. Currently inert, but it is a *latent* defect: the moment
   Inter is installed — which the author evidently intends, since it is also the interface and text
   font — code would silently become proportional. Cleared, so the cascade falls to Prism's
   JetBrains Mono and then to Obsidian's default mono stack.
2. **Style Settings held 21 orphaned keys of 54** — 17 prefixed `shimmering-focus`, 4 `TokyoNight`,
   neither theme installed (`themes/` holds only Prism). Now **33 keys, all `obsidian-prism-theme`**.
   One consequence had been invisible: the `active-line-highlight` configured for Shimmering Focus did
   nothing, which is why the snippet was doing that job.
3. **H1 and H2 were the same colour.** Both were `var(--interactive-accent-text)`, as was
   `inline-title-color-dt`, while H3 to H6 were cyan, mint, green and yellow — a fully differentiated
   scale except at the two levels that matter, made worse by this vault's rule of one H1 matching the
   filename plus the inline title, so the same text appeared three times in one colour. H2 is now
   `var(--color-orange-text)`, chosen from the theme's own `@settings` option list and avoiding every
   hue already in use (red is bold, mint italic, purple external links).
4. **The snippet styled headings in editing view only.** Its gradient underline targeted
   `.HyperMD-header-1` to `-6`, which is source mode; `theme.css` has **0** `HyperMD-header` and **0**
   `border-image`, so reading view had no equivalent. Reading-view selectors added, and the same was
   done for `mark`. The snippet went **1 331 to 1 707 bytes**, braces balanced.

**Two findings came from the fresh reviewer, not from me.** The snippet was styling
`cm-formatting-highlight`, meaning the `==` delimiters themselves got a border and 2px padding, which
shifts line height while typing — that selector is now dropped. And `app.json`'s
`spellcheckDictionary` was corrupt: one entry contained an embedded newline so it could never match a
token, alongside 22 exact duplicates. Repaired from **152 to 130 entries** with **zero distinct words
lost**, by splicing only that array and leaving every other byte untouched.

**`file-line-width` 700 to 950**, the one subjective change. At `baseFontSize: 27` a 700px measure
gives roughly 40 to 50 characters per line; the reviewer's typographic estimate was the lower end. The
font size itself was left alone as a deliberate choice.

**Deliberately not changed.** `interfaceFontFamily` and `textFontFamily` remain `"Inter"` — inert
today, correct the moment the font is installed, and changing them would alter the whole UI on a guess.
Prism's `pt-file-explorer-folder-icon` overlaps the Icon Folder plugin, but the plugin's rules name
specific folders (`KTH`, `Atlas`, `Meta`, `Anteckningar`, `Begrepp`, `Litteraturlista`) while the
theme's icon is generic, so they are complementary rather than duplicated; the reviewer marked an
on-screen collision as unverified and it needs the author's eyes, not a blind toggle. The external
link value `var(--color-purple-text-hsl)` looks wrong and is correct — Prism wraps that variable in
`hsl()`.

**Verified.** `Vault-Audit.ps1` clean exit 0, `notesInScope=519` of 693. `Test-DocHygiene.ps1` clean
exit 0. `markdownlint-cli2` 542 files, 0 issues, exit 0. `Get-ObsidianExcludes.ps1` exit 0, "every
`Filer/` file is excluded and no filter is inert" — run because `app.json` was rewritten. That rewrite
was proved safe by diffing against the backup: **10 of 10 keys present, key sets identical, zero
non-dictionary keys changed, and all seven `userIgnoreFilters` byte-identical**, which matters because
the audit's `tagIndexNotExcluded` check depends on them. All four edited files kept their original
encoding and line endings. Every original is in `%TEMP%\style-fixes-2026-09-08-224155`, and
`.obsidian/` is tracked, so `git checkout -- .obsidian/` reverts the lot.

### F77. ✅ DONE (2026-09-09) — the one folder nothing checked, and the debris that had been accumulating in it

**Why this was done.** After a session that removed four plugins and reworked the theme, the question
was what of it should stay in the repository rather than in a transcript. The answer was one script,
three documentation facts, and twelve dead hotkeys removed. The reasoning for what was **not** added is
recorded below, because deciding against a doc is a decision that gets skipped.

**The gap.** `.obsidian/` is **217 tracked files** that decide whether Obsidian works, and nothing
looked at it. `Vault-Audit.ps1`'s `InScope` returns false for any path containing `\.obsidian\`,
`.markdownlint-cli2.jsonc` lists `.obsidian/**` under `ignores`, and `Test-DocHygiene.ps1` reads
`.kiro/` only. Removing four plugins the previous day left two classes of debris that had to be found
by hand each time, because Obsidian ignores a hotkey whose command no longer exists and Style Settings
ignores a key whose section is gone. Neither ever complains.

**New: `Meta/Obsidian Plugins/Scripts/Get-ObsidianConfigAudit.ps1`** — pure ASCII, LF, no BOM,
read-only, `-Root`, exit 0 clean / 1 findings. Five findings, all of them drift *inside* the
repository and therefore reproducible anywhere: `enabledNoFolder`, `deadHotkey`, `orphanSetting`,
`missingTheme`, `missingSnippet`. Everything machine-specific is a **note** that never touches the exit
code — fonts named in `appearance.json` that are not installed, plugin sizes, which plugins load on
mobile, and any `data.json` naming an http(s) endpoint. That split is deliberate and is what makes the
script CI-safe: a font check would fire on every Linux runner, which is the F5 mistake in a new place.

**It found twelve dead hotkeys on its first run, one of them mine.** `hotkeys.json` went **59 to 47**
keys. Five owners: `darlal-switcher-plus` (2), `highlightr-plugin` (3), `quick-latex` (5),
`obsidian-annotator` (1) — all removed long ago — and **`obsidian-linter:lint-file`**, left behind by
the Linter removal in F75 the day before. I had checked `hotkeys.json` when removing Git and
LanguageTool and never checked it for the Linter, so the debris was created and missed inside the same
session that was auditing for debris. The removal was verified by asserting that no key outside the
five dead owners disappeared: **0 unexpected removals**, JSON still parses, line endings unchanged.

**Three of its first fifteen findings were false positives, and fixing that changed the design.**
`markdown:toggle-preview`, `markdown:add-metadata-property` and `open-with-default-app:show` are
**core** commands, and they are **not** keys in `core-plugins.json` — verified by finding each id in
`obsidian-1.13.7.asar` while the five community ids appear there zero times. A hardcoded namespace list
would rot, so the owner is now accepted if it is an installed plugin, a key in `core-plugins.json`, or
one of a short built-in list; and where the app bundle is present it settles anything that list missed
and **reports the gap as a note telling you to extend the list**. That mechanism immediately earned
itself: it caught `window:zoom-in`, `zoom-out` and `reset-zoom`, which the list did not know. This
matters more than the three false positives did — `Test-SRIntegrity.ps1` exists partly to assert that a
guard does *not* fire on ordinary use, because a check that cries wolf gets switched off.

**Self-tested, 7 of 7.** A throwaway vault was built under `%TEMP%` and the script pointed at it with
`-Root`: a clean baseline must report clean and exit 0, one planted defect per check must fire and exit
1, and a note-only defect must be reported while the exit code stays 0. The baseline control is the
check that mattered — the first run of the harness had a bug that created no plugin folders at all, so
every fixture failed for the wrong reason and five "passes" would have been meaningless without it.
The bug was `@($text | ConvertFrom-Json)` returning one element that is itself the array, now recorded
in `environment.md`.

**Two facts added to `.kiro/steering/environment.md`.** PowerShell 5.1's `>` writes **UTF-16LE with a
BOM**, so a captured file is not UTF-8 and a reader that expects it fails outright; `Get-Content`
auto-detects and hides this, and decoding the file as ANSI yields interleaved nulls that count as zero
non-ASCII characters and read as normal. It cost a step twice in one session. And a **What is not
checked** paragraph recording that `.obsidian/` was covered by nothing until today, what the new script
covers, and where it stops: consistency, not correctness.

**Registered per `scripts.md` rule 5** in the same change — the table row, the "which one to reach for"
entry, and a row in "Figures these scripts own" for the plugin, hotkey and Style Settings counts.
`Test-ScriptHygiene.ps1` reports **clean, 14 files, 67 checks** (was 61), and the new script does not
appear in its "files that write something" list, which is the evidence that it is read-only.

**Deliberately not added, with reasons.**

- **No nineteenth trap.** The font-that-is-not-installed mechanism is silent and did produce a wrong
  answer, so it qualifies on `traps.md`'s own terms — but it is already in
  `.kiro/lessons-learned.md`, and `traps.md` warns that a fact living in two always-on files drifts.
  One home, not two.
- **No `Test-ObsidianConfigAudit.ps1`.** The two existing harnesses guard the standard and the review
  schedule. A harness for a one-day-old script is speculative; the self-test above is recorded here
  instead, and it is reproducible from this entry. If the script grows a second reader, it earns one.
- **No check in `Vault-Audit.ps1`.** Teaching the audit to read `.obsidian/` would change what
  `notesInScope` means, and that figure is quoted in four documents. A separate `Get-*` script keeps
  the audit's population intact.
- **No new rule in `Meta/Vault Standard.md`.** Nothing here is a note-authoring convention, so
  `add-a-convention` does not apply.

**Found and deliberately not touched.** `Test-DocHygiene.ps1` now reports one finding:
`.kiro/reports/rest.md`, 24 lines with trailing whitespace and 412 CR characters. It is untracked, 21 KB,
and its content is a scraped web page — "Skip to content", "Menu", "Menu" — so it is a **verbatim
artifact in the wrong folder**, not an authored report. `Test-DocHygiene.ps1` already exempts verbatim
material under `.kiro/research/` from whitespace checks precisely so it can be kept byte-exact.
Stripping its whitespace would defeat that; moving it to `.kiro/research/` would fix the finding and be
correct. It was written 26 minutes before this entry by another agent working in this tree, so it is
reported rather than moved. **Until it is dealt with, `Test-DocHygiene.ps1` exits 1**, and a
permanently red check is one that gets ignored.

**Verified.** `Vault-Audit.ps1` clean exit 0, `notesInScope=522` of 697. `Test-ScriptHygiene.ps1` clean
exit 0, 67 checks. `markdownlint-cli2` 545 files, 0 issues, exit 0. `Get-ObsidianConfigAudit.ps1` exit
0 against the live vault after the hotkey cleanup, and 7 of 7 on its self-test.
`Test-DocHygiene.ps1` exits 1 on the pre-existing file above and on nothing that was edited here.

### F78. ✅ DONE (2026-09-09) — notes that read as broken prose, a wrong diagnosis, and a safety check that could not fail

**What was reported.** Seven HI1031 exam-answer notes showed line breaks in the middle of sentences
**in reading view**, not just while editing.

**My first diagnosis was wrong, and the correction is the whole finding.** I had said a single newline
inside a paragraph renders as a space, so the hard wrapping could not be visible when reading. That is
the Markdown spec and it is not what Obsidian does. From the defaults object in
`obsidian-1.13.7.asar`:

```text
ME={alwaysUpdateLinks:!1, spellcheck:!0, readableLineLength:!0, strictLineBreaks:!1, ...}
```

`strictLineBreaks` is **`false`** by default, and it is **absent from `.obsidian/app.json`**, so this
vault runs on that default — every single newline renders as a **visible** break. The author was right
and the spec was irrelevant.

**The one-setting fix was measured and rejected.** Turning `strictLineBreaks` on would have fixed all
seven notes and changed the rendering of **354 of 541** other notes at the same time, since that many
contain at least one paragraph of two or more consecutive prose lines. A targeted reflow was the
smaller change.

**New: `Meta/Obsidian Plugins/Scripts/Format-NoteWrapping.ps1`** — the **first writing script** in that
folder, which is why `scripts.md` rule 3 existed before anything obeyed it. Dry run by default,
`-Apply` to write, `-Filter` or `-All` **required** so a whole-vault reflow cannot happen by accident,
every file backed up before it is touched, BOM and line endings preserved. It joins two kinds of break:
consecutive unindented prose lines, and an indented continuation line under a list item. The second
dominates — Kap 01 had 41 plain paragraphs against 148 list lines and 235 indented continuations, so a
paragraph-only reflow would have fixed about a sixth of what the author was seeing.

**An adversarial review found four bugs before it touched a note, and the headline one was mine.**

1. **The token-identity check was vacuous.** Every join is `previous + ' ' + line`, so the
   whitespace-split token sequence is identical *by construction* and the check can never fail on a
   join. I had described it as what made the script safe to run over notes nobody had read. It is now
   documented as weak, kept only to catch a coding error that drops text, and **replaced as the real
   guard by a structural count** — headings, list items, table rows, delimiter rows, fence lines,
   blockquote lines, horizontal rules and blank lines must all be unchanged or the file is refused.
   That check would have caught bugs 2 and 3; the token check could not. **The rule this broke was
   already on file** — `.kiro/lessons-learned.md` has carried `a check that cannot fail is not a check`
   since 2026-08-19, and I had honoured it that same morning for `Get-ObsidianConfigAudit.ps1` with a
   seven-assertion both-directions self-test. I applied it to the script and not to the guard inside it.
2. **Tables without leading pipes were destroyed.** The block test was `^\s*\|`, so a GFM table
   written `Kolumn A | Kolumn B` with a `--- | ---` delimiter was classed as prose and collapsed into
   one line. Table regions are now found from the delimiter row outwards, which catches both forms.
3. **Fence inversion.** Any `~~~` or ``` line toggled the in-fence flag, so a `~~~` inside a ```
   block ended the block and the code lines after it were joined as prose. The opening marker is now
   remembered and only a matching marker closes it.
4. **Mixed line endings were normalised**, turning a 300-line reflow into a whole-file diff. Such
   files are now **skipped and named** rather than rewritten.

Two further limits were confirmed rather than fixed, because neither corrupts anything: a blockquote's
lazy continuation line is left hard-wrapped, and a Dataview inline field (`key:: value`) is
indistinguishable from a single-line flashcard, so it triggers the same skip. Both are stated in the
script header. The reviewer's verdict was to apply by `-Filter` and **never** whole-vault.

**Nine regression fixtures**, one per bug plus the scope guard, idempotency, and both join kinds:
**9 passed, 0 failed**. Idempotency matters here — a second `-Apply` produces zero joins and a
byte-identical file.

**Applied to seven files, 2 354 joins.** Not six: `Kap 10 Peer-to-peer-system` appeared during the
session, which is the vault-changes-under-you case `environment.md` documents. Line counts fell 751 to
404, 315 to 218, 781 to 400, 593 to 254, 978 to 471, 740 to 358 and 658 to 357. Six of the seven were
**untracked**, so git could not have restored them and the script's own backup was the only rollback —
`%TEMP%\reflow-applied-2026-09-09-131838`, all seven originals.

**Verified.** `Get-SRIntegrity.ps1 -Save` before and `-Compare` after: **clean, exit 0** — counts,
per-file counts, deck scope and marker placement all match. `Vault-Audit.ps1` clean exit 0,
`notesInScope=523` of 698. `markdownlint-cli2` 546 files, 0 issues. `Test-ScriptHygiene.ps1` clean exit
0, **73 checks** — it caught the new script missing from `scripts.md` on the first run, which is rule 5
working. Per file against its backup: token sequence identical, non-whitespace character count
identical, and line endings preserved in the direction each file already had (four LF files stayed LF,
three CRLF files stayed CRLF). The reflowed text was read back rather than assumed.

**Expect very long lines in the editor.** Longest line per file after reflow runs from 394 to 1 052
characters. That is the point — one line per paragraph — but it is a visible change if you edit these
files by hand.

### F79. DONE (2026-09-09) - the fonts the config had been asking for, a scraped article given a home, and my own audit reporting a font as missing while it rendered

Three related pieces of cleanup, and one of them is a defect in a script written earlier the same
day.

**1. Inter and JetBrains Mono are now installed.** F76 recorded that `appearance.json` named
`Inter` for both `interfaceFontFamily` and `textFontFamily` while the font was absent, so the
`font-family` stack fell through and the setting was inert. Rather than clear the fields, the fonts
were installed from their upstream releases:

| Family | Source | Release | Faces installed |
|---|---|---|---|
| Inter | `rsms/inter` | v4.1, 2024-11-16 | 18 |
| JetBrains Mono | `JetBrains/JetBrainsMono` | v2.304, 2023-01-14 | 16 |

**The variable font would not have worked, and checking rather than assuming is what caught it.**
Inter 4.x ships `InterVariable.ttf`, which declares its family as **`Inter Variable Text`**, not
`Inter`. Installing it would have left `"interfaceFontFamily": "Inter"` matching nothing while
appearing to be fixed. The static faces in `extras/ttf/` declare `Inter`, so those were installed.
`InterDisplay-*.ttf` declares `Inter Display` and was skipped as a separate family. Family names
were read from each file with `System.Drawing.Text.PrivateFontCollection` before anything was
copied.

Installed **per-user** - copied to `%LOCALAPPDATA%\Microsoft\Windows\Fonts` and registered under
`HKCU:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts` - so no administrator rights were
needed and the whole thing is reversible by deleting 34 registry values and 34 files.
`AddFontResourceW` plus a `WM_FONTCHANGE` broadcast made them available without signing out.

**A naming detail worth recording, because the first two attempts were wrong.** The registry value
name is the name Windows shows in a font picker, and it must be unique per face. Deriving it from
the family name GDI reports produces `Inter Black Black (TrueType)`, because GDI reports
weight-specific families; worse, `Inter-Bold.ttf` and `Inter-Regular.ttf` both report family
`Inter`, so **Bold and BoldItalic silently overwrote Regular and Italic and only 30 of 34 faces
ended up registered**. The names are now built from the filename instead - `Inter Bold Italic
(TrueType)` - giving 34 distinct entries for 34 files, verified by asserting that no font file
lacks a registry entry. `monospaceFontFamily` was then set to `JetBrains Mono`, having been left
empty by F76.

**2. `Get-ObsidianConfigAudit.ps1` read only `HKLM` and therefore lied.** Immediately after the
install it still reported `fontNotInstalled` for `Inter`, because a per-user install writes to
`HKCU` and the check enumerated the machine key alone. The script now reads **both** scopes, and
distinguishes them: a font found only in `HKCU` is reported as `fontPerUserOnly`, which is real
information rather than noise - another Windows user or a fresh profile on this machine would fall
through the stack exactly as before. Both remain **notes**, never findings, because a font is
machine-specific state and must not change a CI exit code.

Verified in **three** directions on throwaway copies of `.obsidian/`, because the failure mode this
morning was a guard that could not fail: all three slots set to machine-wide fonts produces neither
note; a font absent from both registries produces `fontNotInstalled` **naming that font**; and
`Inter` plus `JetBrains Mono` produce `fontPerUserOnly` naming each. **7 assertions, 7 passed.**
`Test-ScriptHygiene.ps1` clean afterwards, 15 files, 73 checks.

**3. `.kiro/reports/rest.md` was a raw web scrape, and is now a proper reference note.** 413 lines
of `restfulapi.net`'s *What is REST?* with **zero headings, zero links and no frontmatter** - the
substance was interleaved with navigation, roughly twenty `What is this? / Report Ad` pairs, 28 blog
comments, a footer, an author bio and a "DO NOT SELL OR SHARE MY PERSONAL INFORMATION" line. It had
been failing `Test-DocHygiene.ps1` on 24 lines of trailing whitespace since it appeared.

It is **21 068 bytes reduced to 10 899**, restructured under 19 headings with the JSON example in a
fenced block, and moved to
`KTH/2026 Host/HI1031 .../Filer/Webbsidor/REST - restfulapi.net.md`, carrying a provenance block
that names the author, the URL and the date, and states plainly that the words are his. The
original scrape is kept outside the vault at `%TEMP%\rest-original-scrape-2026-09-09-142531.md`.

**Why that folder, and a new `.gitignore` rule.** `Filer/` is outside the audit's scope and the
linter's, but it is **not** gitignored - only `**/Filer/Canvas/` and `litteraturlista/` are. A
cleaned copy placed anywhere else under `Filer/` would have been committed to a public repository
and published by the site built from it, which is not acceptable for someone else's article. So
`**/Filer/Webbsidor/` was added to `.gitignore`, mirroring the Canvas rule and its reasoning, and
`git check-ignore -v` confirms the new file is ignored by that line. The note links to
`HI1031 Tentafragor och Svar - Kap 09 Web services` and `HI1031 Begrepp - Kap 09 Web services`,
both confirmed to resolve, and says explicitly that the **book** is the exam source and the article
is only a second explanation - REST already appears 48 times in the exam-answer note, 38 times in
the deck and 311 times in the book's converted text, so this adds no study scope.

**Verified.** `Test-DocHygiene.ps1` now exits **0** - `RESULT: clean - no encoding, whitespace,
corruption or dead-reference findings` - closing a failure that had been outstanding all session.
`Vault-Audit.ps1` clean, `notesInScope=523` of 698. `markdownlint-cli2` 546 files, 0 issues.
`Get-ObsidianConfigAudit.ps1` exit 0. The new file is LF, no BOM, no trailing whitespace.

### F80. ✅ DONE (2026-09-26) — HI1031's ten flashcard decks cut from 401 cards to 219, and the card-form rules made mechanical

**What was wrong.** The author drilled his decks and reported the problem himself: cards too long, language
too academic, and — the part that mattered most — *"jag är osäker på om jag ens behöver veta den info inför
tentan. jag har svårt att komma ihåg djupa detaljer och termer, men det är enklare att komma ihåg om det är
mer översiktligt."* His review data agreed. Of the 60 hardest cards across the four decks he had actually
drilled, **32 answered no exam question at all**. His worst card in the vault — cipher suite's three
components with an example each, so six facts graded as one — had been shown **21 times without being
learned**, and the four cards left unlearned in chapter 11 were its four largest list cards.

**What the measurement showed, and the confound that nearly hid it.** Comparing card forms **within** each
deck, so deck age could not explain the result, cards with three or more list rows scored higher FSRS
difficulty than single-fact cards in the same deck: chapter 11 9.7 against 6.8, chapter 16 8.4 against 3.5,
chapter 1 9.8 against 8.6, HI1032's lab deck 9.9 against 8.6. Four decks of four, same direction. Five-row
lists are the worst form anywhere in the vault, 9.88 in chapter 1.

**The first version of that comparison was wrong and would have been reported.** Pooling all decks gave
prose-multi-fact cards 5.2 against list cards 9.6 — prose looking *easier*. The reason: 29 of the 59
prose-multi-fact cards lived in the chapter 16 deck, first drilled the evening before, so FSRS had not
raised their difficulty yet. Deck age was masquerading as card form. **Compare within a deck, always.**

**The author then named a second, quieter defect**: *"kort som kan omvandlas till listkort men som inte är
det. Exempelvis kortet 'vad är problemet med att låsa alla objekt när transaktionen startar' den borde vara
ett list kort med 2 rader, men den är inte det."* That card announced *"Två saker."* and buried both in one
sentence with three highlights and a third fact appended. **98 of the 401 cards had that shape** — 29 in
chapter 16, 26 in chapter 11, 18 in chapter 17, none in chapter 5. Their measured difficulty was *low*,
which is the trap: a hidden multi-fact card is easy to pass on half the answer, so the scheduler is told it
is learned while it teaches one of two things. Unlike a five-row list, nothing in the numbers complains.

**What was done.** Ten chapter decks reworked, each by an authoring agent paired with an adversarial
reviewer that could send the work back, then a cross-cutting final pass of four reviewers looking for what
a per-chapter reviewer cannot see. The selection rule was applied in a fixed order: cut if no exam question
needs the card; if two facts are both needed, make an explicit `||` list card with `(N)`; if only one is
needed, cut the other; never more than four rows.

| Deck | Cards before | Cards after | Markers before | Markers after |
|---|---|---|---|---|
| Kap 01 | 43 | 24 | 42 | 18 |
| Kap 02 | 41 | 15 | 12 | 7 |
| Kap 04 | 41 | 25 | 0 | 0 |
| Kap 05 | 32 | 23 | 0 | 0 |
| Kap 06 | 45 | 22 | 0 | 0 |
| Kap 09 | 38 | 18 | 0 | 0 |
| Kap 10 | 35 | 22 | 0 | 0 |
| Kap 11 | 44 | 29 | 44 | 23 |
| Kap 16 | 44 | 25 | 44 | 25 |
| Kap 17 | 38 | 16 | 0 | 0 |
| **Total** | **401** | **219** | **142** | **73** |

**The arithmetic that had to hold, and did.** 69 markers removed, against 69 deleted cards that carried a
marker: 24 in chapter 1, 5 in chapter 2, 21 in chapter 11, 19 in chapter 16. Hidden multi-fact cards went
from 98 to **0**. No deck's `nosr` scope was touched — `notes tagged nosr` stayed at 46 — because deck scope
is the author's rotation control and he said so explicitly.

**A gap reported rather than filled.** Chapter 9's exam question 2 asks *"Vilken roll har hypermedia?"* The
2012 course book does not cover hypermedia or HATEOAS; three reviewers confirmed it independently, and the
cards that previously answered it came from restfulapi.net, not the book. They were removed and **no
replacement was invented**, because a plausible falsehood in a deck is memorised on purpose. This is
consistent with F79, which records that the book is the exam source and that article only a second
explanation. The gap is the author's to close if he wants the formal REST principles.

**Two claims in the steering docs turned out to be false and were corrected.** `product.md` asserted that
HI1031 had an old exam to practise against, at `Filer/Canvas/AI-optimerad Markdown/Tentor/HI1031-20192.md`.
That file is the **kursplan** from HT19 — its own frontmatter says `Born-digital official kursplan`. It is
filed under `Tentor/` and named like an exam, which is how the claim survived. The course has no past
paper. The same folder's `Tentafrågor_ HI1031 HT26 ... (10321).md` is a **truncated duplicate** of the
question list, stopping mid-way through chapter 4 question 2 while claiming *"Body text checked complete
against the PDF text layer"*.

**What was made mechanical.** `Meta/Obsidian Plugins/Scripts/Test-DeckHygiene.ps1` — the countable half of
`write-flashcards`, which until now was enforced only by review. Eight checks, each naming file, line and
text: orphaned separator, a list with fewer than 2 or more than 4 rows, a `==highlight==` inside a list
body, a missing `(N)` cue, a marker not under a complete card, an answer without exactly one highlight, an
unclosed `==`. `emptyHeading` and the `;;` count are notes and never change the exit code.

**Its `-SelfTest` switch earned itself on the first run.** It plants one instance of every defect plus two
negative controls and requires every check to fire — and the first run reported `missingCue` as **BLIND**.
The reason: the only card without a `(N)` cue in the fixture was the orphaned one, whose front line is
empty and therefore skipped. A separate fixture card fixed it. **A zero from a check that has never been
shown to fire is not a pass**, which is why the switch exists.

**Verified.**

- `Test-DeckHygiene.ps1 -Course HI1031` → **exit 0**, 219 cards, 73 markers, no findings.
- `Test-DeckHygiene.ps1 -SelfTest` → all eight checks fire, both negative controls hold.
- `Get-DeckPairCensus.ps1` for all ten chapters → **0 CR characters and 0 double blank lines** in every
  deck, and the per-separator counts match the table above.
- `Vault-Audit.ps1` → `RESULT: clean`, `notesInScope=528` of 709.
- `markdownlint-cli2` → `Linting: 551 files`, `Summary: 0 issues`.
- `Test-ScriptHygiene.ps1` → clean, 18 files, 91 checks.
- Backups of all 20 HI1031 notes before the first edit, at
  `%TEMP%\hi1031-deck-backup-20260926-214322`, plus a per-file fingerprint of bytes, cards per separator
  and marker count.

**A side finding, not acted on.** Run without `-Course`, the new checker reports **65 findings across
HI1032's twelve chapter decks** — 36 highlights inside list bodies, 21 missing `(N)` cues, 5 lists longer
than four rows, 3 wrong highlight counts. Those decks predate these conventions and HI1032 was not in
scope. HI1031's ten are clean.

**Three new traps came out of this session**, all silent: the console-decoding half of **T2**, which made a
classifier report `REVIEW DATA ONLY - safe` for 23 files whose real diff was 1035 insertions and 1605
deletions; **T22**, a parallel agent re-saving the shared `sr-baseline.json` mid-run so that `-Compare`
measured the last twenty minutes of a four-hour edit; and **T23**, `Write-Host` output being invisible to
`| Out-String`, which produced a captured report holding only its own exit codes.

### F81. ✅ DONE (2026-09-27) — the narrowed HI1031 decks were stress-tested against an oral examiner, and the gap was tradeoffs rather than depth

**Why this was checked.** Immediately after F80 cut the decks from 401 cards to 219, the author asked the
right question: *"om jag övade bara på de kommer jag verkligen klara av tentan? det finns en chans att
examinatorn går lite ur banan från den riktiga frågan."* He suspected two failures at once — too narrow,
and too simple.

**How it was tested.** Four reviewers played examiner on a muntlig enskild examination and put **147
follow-up questions** to the ten decks, each grounded in the book and inside the topic the written
question names. Result: **110 answerable, 26 thin, 11 unanswerable.** A fifth reviewer did a depth
calibration instead, comparing the cards whose answers were shortened most against their pre-rework
versions held in the backup.

**The depth worry was unfounded, and that is a measured statement.** Of the 20 most-shortened cards
across the four chapters that lost the most text, **0 had lost the mechanism**. What the shortening
removed was padding, figures no exam question needs, and second facts that became their own cards. No
circular cards — no answer that merely restates its question. No card where the `==highlight==` stands
without context. The median answer did fall 15–30 % (chapter 16 from 181 to 126 characters, chapter 4
from 116 to 88), but shorter turned out not to mean shallower.

**The real gap was one specific kind of breadth: tradeoffs and downsides.** The same pattern appeared in
all four examiner reports — he can say *what* and usually *why*, but not what it costs or when you would
choose the alternative. That is exactly where an examiner probes, and it is invisible to a coverage check,
because every written exam question still had cards.

A second measurement pointed the same way. Counting cards whose prompt asks for a mechanism
(*varför*, *hur*, *vad händer*) against cards asking for a definition (*vad är*, *vad kallas*), the
mechanism cards had been cut **proportionally harder** in five chapters: chapter 2 from 14 to 3 (−79 %)
against definitions 15 to 9 (−40 %), chapter 6 −64 % against −31 %, chapter 16 −62 % against −33 %,
chapter 4 −53 % against −30 %, chapter 1 −50 % against −27 %. Backwards for an oral exam. Chapter 2 was
worst on both counts and also the thinnest deck in the course — 15 cards for 5 questions, with four
follow-ups unanswerable: the client/server downside, two tiers versus three, and a concrete middleware
example.

**What was done.** 22 cards added and 2 removed, 219 → **239**. Not a restoration: 37 gaps were found and
**15 were left open deliberately**, because the author's constraint to keep the count as low as possible
still holds. Every addition answers a follow-up a reviewer actually asked, and every claim was verified
against a named book line before the card was written.

| Chapter | Added | Removed | Cards |
|---|---|---|---|
| 01 | 2 | – | 26 |
| 02 | 4 | – | 19 |
| 04 | 4 | – | 29 |
| 05 | 1 | – | 24 |
| 06 | 3 | – | 25 |
| 09 | 2 | 2 | 18 |
| 10 | – | – | 22 |
| 11 | 1 | – | 30 |
| 16 | 3 | – | 28 |
| 17 | 2 | – | 18 |

Chapter 10 received nothing — the examiner found no gaps in it, the strongest of the ten.

**Two proposed cards were wrong and were caught before they landed.** The chapter 16 card was to say the
deadlock victim is *"ofta den yngsta"*. The book says only that **age and the number of cycles** are
weighed and calls the choice *"not simple"*; the word *youngest* appears nowhere in it, confirmed with a
second differently-shaped search. And the PUT/POST claim sits in **chapter 5**, not chapter 4 as the
examiner's note had it — verbatim at *"PUT and DELETE are idempotent, but POST is not necessarily so"*.
Both were found by an adversarial reviewer re-deriving the line numbers instead of trusting them, which
is the reason the authoring brief told every agent to do exactly that.

**The hypermedia gap stays open on purpose.** Chapter 9's exam question asks about it; the 2012 book does
not cover hypermedia or HATEOAS, now confirmed independently by four reviewers. Inventing an answer would
put a probable falsehood into a deck that is memorised deliberately. Closing it means accepting a
non-book source, which is the author's decision.

**A uniformity fix found on the way.** All ten decks had just been rewritten but carried four different
frontmatter `updated` dates — 2026-09-09, 09-10, 09-15 and 09-27. The audit only checks that the field
*exists*, so nothing would ever have caught it. All ten now read 2026-09-27, and the edit was verified to
leave card counts, marker counts and CR counts byte-identical per file.

**Verified.**

- `Test-DeckHygiene.ps1 -Course HI1031` → **exit 0**, 239 cards, 73 markers, no findings.
- `Get-SRIntegrity.ps1 -Compare` → card counts up in the eight intended files, **zero marker changes,
  no moved markers**, `notes tagged nosr` unchanged at 46.
- Marker counts compared **HEAD against disk, file by file**: identical in all ten decks. This was the
  decisive check, because a vault-wide total cannot isolate one editor's work.
- `Vault-Audit.ps1` clean, `notesInScope=528` of 709. `markdownlint-cli2` 551 files, 0 issues.
  `Get-DeckPairCensus.ps1` across all ten: 0 CR characters, 0 double blank lines.

**One figure moved that this work did not cause.** The vault-wide marker total fell by 2 comments between
two readings 90 minutes apart, in files not touched here. Obsidian was running with the spaced-repetition
plugin active — `data.json` is modified and its `buryDate` rolled over to the new day — which is the
documented way this vault changes under an editor (`environment.md`). Recorded rather than explained away:
the per-file HEAD-versus-disk check is what proves this session's work clean, not the total.

### F82. ✅ DONE (2026-09-27) — the T22 baseline trap removed rather than documented, and doc-figure drift made mechanical

**Why this exists.** F80 and F81 left three lessons that were written down but not *enforced*, and one
of them had already caused a wrong measurement in this very vault. A plan was drafted and put to three
reviewers — one checking for duplication, one re-deriving every claim, one judging risk and scope. They
rejected two of the seven proposals, amended four, and added one the plan had missed. All eight factual
claims in the plan were independently verified as true.

**What the reviewers stopped, and why that mattered.**

- **A proposed `Get-DeckDepthCensus.ps1` was dropped.** It would have promoted the
  mechanism-against-definition ratio from F81 into a standing script figure. A reviewer hand-checked
  the keyword classifier behind it and found it blind on **10 of 30 cards in chapter 11 and 17 of 26 in
  chapter 1** — a card asking for a mechanism without using the word *varför* or *hur* is invisible to
  it, and a `;;` term card is never counted as a definition. It worked as a directional signal for a
  one-off diagnosis; as a permanent figure it would have been a heuristic wearing the costume of a
  measurement, which is the failure class this vault fears most.
- **A proposed chapter-deck template was dropped.** No Templater mechanism can trigger on the filename
  form `<CODE> Begrepp - Kap NN`: `_Auto (mappstyrd)` selects a template by **folder**, so a deck
  template could never have fired. It would have been unused, unlinted debris.
- **The proposed template fix was replaced by a better one.** The plan was to change the seed card in
  `Begrepp Template.md` to `::==?==`. A reviewer pointed out that this produces a card whose answer is
  literally `?` and which *passes* the one-highlight check — a green tick on broken content. Measured
  instead: **1114 of 1184 cards using that seed shape carry no highlight at all**, only 37 carry
  exactly one. So the shape has been teaching the wrong habit at scale. The seed line was **removed**,
  leaving `## Flashcards` empty like the sections above it; nothing that looks like a valid card now
  ships unfilled. The 1114 existing cards were deliberately left alone — they are in finished courses
  outside `flashcardTags`, and the author's policy is that a completed deck is dropped.

**What the reviewers added, and it outranked everything else in the plan.** `Get-SRIntegrity.ps1`
wrote to a single global `sr-baseline.json`. T22 documented the danger; this session had *reproduced*
it, with a parallel agent redating the snapshot mid-run so that `-Compare` produced a clean, precise
report of the wrong twenty minutes. Documenting a trap is weaker than removing it.

- `-BaselinePath <file>` now overrides the shared snapshot for both `-Save` and `-Compare`.
- `-Compare` prints the file it read, how long ago that file was written, and says outright when the
  snapshot is the shared one — so a borrowed timestamp cannot pass unnoticed.
- `Test-SRIntegrity.ps1` gained three assertions: the named file is written, the **shared** baseline is
  left byte-identical, and `-Compare` names the file it read. **10 → 13 assertions, 0 failed.**
- It was used in earnest within the hour, for the tag repair below.

**Doc-figure drift is now checked.** `documentation-standard.md` has an entire section headed *"A stale
number is a finding against the doc"*, and the drift had still recurred: the backlog's **own frontmatter**
said `F1–F79` while the file held F81, `.kiro/README.md` called `traps.md` *"the eighteen things"* when
there are 23, `.kiro/hi1031-tenta-reentry.md` stated the superseded 40–60 card target as live
instruction in two places, and an earlier entry records the same repair being made across three files at
once. The rule existed; only the check was missing.

`Vault-Audit.ps1` gained **`staleFRange`**: it takes the highest `F<n>.` heading in the backlog as the
authority and reports any document quoting a different `F1–F<m>` range. Dated artifacts under
`.kiro/reports/` and `.kiro/research/` are exempt, because they correctly preserve the range of their own
day. **The backlog itself is checked on its frontmatter only** — its body legitimately quotes the ranges
earlier docs used to carry, and the first run proved it: the check flagged `F1–F50` from a 2026 repair
table. A check with false positives gets switched off, so that was fixed before the check was kept.

`Test-VaultAudit.ps1` plants a backlog holding F7 next to a README claiming F1–F4, and keeps an old
range in the fixture backlog's body as a negative control. **43 → 44 assertions, 0 failed.**

**The harness caught the author of this entry damaging it.** A careless replacement joined two lines in
`Test-VaultAudit.ps1`, so the fixture file for `frontmatterWithoutTags` was never written and that check
silently stopped firing. The harness reported it on the next run — `NOT REPORTED - this check no longer
fires` — which is precisely the job it exists for, applied to itself.

**A frontmatter repair, and a finding about its cause.** The audit reported `listStyleTags 2` on HI1031's
chapters 1 and 2. `Format-FrontmatterTags.ps1 -Apply` returned them to inline form, guarded by
`-BaselinePath` so the shared snapshot was untouched, and `-Compare` then reported **clean** on counts,
per-file counts, deck scope and marker placement.

The cause is now better understood than in F80, which guessed at review-time writes. Both affected notes
had also **lost their `nosr` tag** — present in all four of today's commits, absent on disk — and the
count of `nosr` notes fell 46 → 44 while `cards excluded by nosr` fell 325 → 280, exactly the 26 + 19
cards those two decks hold. The window in which it happened contains no script that touches a note. So:
**editing tags in Obsidian's own UI is what rewrites frontmatter into YAML list form**, and the author
un-parked those two decks himself, which is his rotation and was left untouched. That explains why
HI1032's decks carry review data yet never drift: their tags have not been edited.

**Where the remaining lessons landed.** Not in `steering/`, which is read in every session and was
judged too expensive for a rarely-needed workflow:

- `write-flashcards/SKILL.md` step 1 — **a line number handed to you by another agent is a lead, not a
  citation.** Two of F81's 22 additions arrived with wrong line references and were caught only because
  the brief required re-deriving them.
- `write-flashcards/SKILL.md` step 6 — a one-line pointer to the readiness test, with no figures
  repeated, because the procedure itself was already in the anti-pattern table and a second copy is
  what drifts.
- `vault-bulk-edit/references/verification.md` — the `-BaselinePath` protocol, and a new section
  **"Commissioning a reviewer"**: tell the reviewer the figures in its own brief are unverified, give it
  authority to contradict the brief, name the traps that apply, and require a single-word verdict and a
  length cap.

**Verified.**

- `Test-VaultAudit.ps1` → **44 assertions, 0 failed**; `staleFRange` fires on the planted violation and
  the clean fixture stays clean.
- `Test-SRIntegrity.ps1` → **13 assertions, 0 failed**.
- `-BaselinePath` proved in isolation: the shared `sr-baseline.json` hash was byte-identical before and
  after a `-Save` to a named file.
- `Vault-Audit.ps1` → `RESULT: clean`, `notesInScope=528` of 709.
- `Get-SRIntegrity.ps1 -Compare` after the tag repair → clean on every figure.
- `Begrepp Template.md`: one line removed, no `<% %>` expression touched.

### F83. ✅ DONE (2026-10-01) — HI1032's new lab deck brought to the card-form rules, 15 cards added to HI1031 chapter 17, and three defects found in the checks added four days earlier

**Context.** F82's work sat uncommitted for four days while the author reviewed. Resuming it meant
re-establishing state rather than trusting it: `git status` showed five HI1031 decks modified, a new
untracked HI1032 note, and a tracked file missing from disk. Every figure below was re-measured.

**What the author had done in the meantime, established before touching anything.** A per-file
classification of the diff — marker lines against tag lines against everything else, cross-checked
against `git diff --numstat` so a mis-decoded path could not produce a silent zero (T2) — showed
**no card content changed in any deck**. The movement was review data: chapter 17 gained markers for
the first time, chapters 01, 02, 11 and 16 gained more, and chapters 01, 02 and 17 had their `nosr`
tag removed. That last is the author's own rotation, stated explicitly as his to manage, and it was
left untouched; it put 45 cards back into review scope.

`HI1032 Labb 1 - Flashcards (TCP).md` appeared as a 316-line deletion, which looked alarming until
the marker counts were compared: **66 at HEAD, 66 on disk** under the new name
`HI1032 Labb 1 - Flashcards.md`. The author renamed it; git shows a rename as a delete plus an
untracked file. No review data was lost.

**HI1032 Labb 5, the new deck.** 56 cards, 56 markers, written by the author on 2026-09-29.
`Test-DeckHygiene.ps1 -All` found three form defects — `-All` was required because the file is not
named `* Begrepp - Kap *` and so falls outside the default scope:

- two `==highlight==` marks inside `||` bodies, on the DTE/DCE card and the ACL-placement card. Every
  row of a list card is a recall target, so the bold label already does that job and marking one row
  suppresses the others. The `==` characters were removed and the wording left alone.
- a five-row list card on HSRP's state machine, against the four-row cap. It was **split** into a
  `(3)` and a `(2)` card rather than compressed, because all five states are distinct and merging
  would have meant rewriting the author's own text. The original card keeps its marker byte-identical;
  the new one is markerless. 56 → 57 cards, markers unchanged at 56.

Verified: the note no longer appears among `-All`'s findings, and a reviewer read every marker line to
confirm each still sits under its own complete card. **Reported but not changed**, because it is the
author's organisation to decide: the file carries eight `##` headings in two parallel series over the
same four topics — `## Modul 1`–`4` holding 14, 15, 10 and 12 cards, then `## 1.`–`4.` holding one or
two each. Headings do not affect review at all, so the cost is readability, not drilling.

**HI1031 chapter 17, 15 cards added on request.** The author asked for "10-20 ungefär, de ska
fortfarande vara baserade på tentafrågorna". 18 → **33 cards**, spread 4/4/4/3 across the chapter's
four exam questions, markers unchanged at 12. This reverses part of F80's narrowing for one chapter,
deliberately and at his request: the material added is depth *within* the four questions — what a
distributed transaction is, flat against nested, `join`, globally unique TIDs, the 3N message cost,
`haveCommitted`, the two timeout cases, parent and child abort semantics, orphans, `getStatus`, the
comparison of the two 2PC shapes, intentions lists, the Coordinator and Participant log records, and
the `done` status.

A reviewer verified **all 15 against the book independently**, re-deriving every line reference rather
than trusting the authoring agent's — the rule added in F82 after two wrong references nearly landed.
**50 claims checked, 0 fabricated.** The 3N cost and three rounds, `haveCommitted`'s purpose, `done`,
orphan, `getStatus`, `join`, flat against nested, the two record types and the intentions list were all
confirmed verbatim in §17.1–17.6.

**Three defects in the checks added four days earlier**, all found by adversarial review rather than by
the checks themselves:

1. **`staleFRange` flagged an old F-range quoted inside a code fence or behind a blockquote.** No real
   file hit it, but that is the false-positive class that gets a check switched off — and this check
   had already been corrected once for exactly that reason, when it flagged the backlog's own history
   table. It now scans line by line, skipping fences and quoted lines. Proved both ways in a throwaway
   vault: silent when the stale range appears only in a fence or a quote, firing when it appears in
   running text, silent when the range is correct.
2. **`-BaselinePath` left a relative subdirectory path relative.** `.NET`'s file APIs resolve a
   relative path against the *process* working directory, which `Set-Location` does not change (T7),
   so `-BaselinePath sub\mine.json` could read and write different files depending on how the script
   was launched. It is now always resolved to an absolute path.
3. **`-Compare` against an empty baseline blamed a legacy schema.** A `{}` file fell through to the
   version check and reported "legacy schema-1, re-take the baseline", sending the reader after a
   version problem that does not exist. It now says the baseline is empty or not a baseline file. The
   first attempt at that fix threw `InvokeMethodOnNull`, because a `{}` document yields a property
   collection whose `.Name` is `$null` and `.Contains()` on `$null` throws rather than answering; the
   test is now written with `@()` and `-contains`.

**And T23 was wrong, in the entry I had written myself.** It claimed *every* script in
`Meta/Obsidian Plugins/Scripts/` reports with `Write-Host`. Measured across all 14 files: **two do**
— `Test-DeckHygiene.ps1` and `Test-DocHygiene.ps1` — and the other twelve use `Write-Output`. The
generalisation came from the one script I had just been fighting with. It cost a real measurement the
same day: `Vault-Audit.ps1 -Detail 6> $path` produced a file holding one blank line and an exit code
while the two offending filenames scrolled past in the terminal. T23 now carries the table and both
failures, and says to check which family a script belongs to before capturing it.

**A doc contradiction corrected.** `scripts.md` stated that `nosr`'s *absence* on HI1031's chapter 2
deck was "equally deliberate". HEAD had `nosr` on that deck; the absence is four days old and is the
author's current rotation, not a standing fact. The entry now records the identified cause of the
recurring list-form drift instead — **editing tags in Obsidian's own UI rewrites frontmatter into YAML
list form** — which explains why the affected set is always the recently-touched notes, and why
HI1032's chapter decks carry review data yet never drift. It also notes that the repair script's scope
is wider than the audit's `listStyleTags`: it normalised a third note the audit had not flagged.

**Verified.**

- `Vault-Audit.ps1` → `RESULT: clean`, `notesInScope=529` of 710.
- `Test-VaultAudit.ps1` → **44 assertions, 0 failed**, `staleFRange` firing on its planted violation.
- `Test-SRIntegrity.ps1` → **13 assertions, 0 failed**, including the three `-BaselinePath` ones.
- `Test-DeckHygiene.ps1 -SelfTest` → all 8 checks fire, all 6 negative controls hold.
- `Test-DeckHygiene.ps1 -Course HI1031` → **exit 0**, 254 cards, 115 markers, no findings.
- `Test-ScriptHygiene.ps1` → clean, 18 files, 91 checks. `Test-DocHygiene.ps1` → clean.
- `markdownlint-cli2` → `Linting: 552 files`, 0 issues.
- The frontmatter repair ran with `-BaselinePath` pointed at its own snapshot — the first real use of
  the T22 escape hatch — and `-Compare` afterwards reported clean on counts, per-file counts, deck
  scope and marker placement.

## F84. HI1031's five exam-answer notes narrowed to the exam questions, and the line target shown to be unreachable

**Date:** 2026-10-01
**Status:** Closed, with one item handed back to the author
**Scope:** `HI1031 Tentafrågor och Svar - Kap 04, 05, 06, 09, 10`, plus a corrected figure in
`.kiro/steering/product.md` and a corrected claim in `current-state.md` and `.kiro/reentry.md`

### What was asked

The author asked for the same treatment the flashcards got in F80: confirm the five notes really are
about the published exam questions, and cut what strays outside them. He added that they already do
answer the questions — the concern was breadth, not correctness.

### What was done

All five notes were read in full, then reviewed by eight agents in a pipeline: one analyst per
chapter, two adversarial reviewers pulling in **opposite** directions, and a synthesis stage that
judged between them. The opposed pair was the point. One reviewer was briefed that the analysts cut
too much and had to reject any cut that would leave an oral follow-up unanswerable; the other was
briefed that they cut too little and had to find what they left in. Ten disputes went to the
synthesis, and the "cut too much" reviewer won **all** of them on evidence — twice because the other
reviewer had misread a source.

The cuts that survived were uniformly one kind of thing: **names, not mechanisms.** Protocol stack
layer names (JGroups' `FRAG`, `MERGE`, `GMS`, `CAUSAL`), API names (`XmlHttpRequest`, `MQPUT`,
`RemoteException`, `JAX-RPC`), product names (Pastry, Tapestry, Google Maps, JBidwatcher), company
lists (Amazon, Yahoo, Google, eBay), format enumerations, and historical asides (Napster "started in
1999", XML descending from SGML). Every mechanism, tradeoff, failure mode and book hedge stayed.

Then each `### Muntligt svar` was re-read point by point against its own question's facts, because a
talking point that cites deleted text is the silent failure a line count cannot see. Nine points
across four notes were rewritten.

### The measurement that mattered more than the cuts

| Kap | Before | After | Per exam question | Per separate ask |
|---|---|---|---|---|
| 04 | 314 | **308** | 51 | 44 |
| 05 | 237 | **232** | 58 | 46 |
| 06 | 387 | **375** | 75 | 47 |
| 09 | 335 | **317** | 63 | 29 |
| 10 | 347 | **343** | 69 | 29 |
| | 1620 | **1575** | 63 avg | 37 avg |

**Only 45 lines went, 2.8 %** — against a cut list the synthesis had estimated at 232. The estimate
was wrong by a factor of five, and the reason is worth recording: these notes are hard-wrapped prose,
so deleting a clause from inside a paragraph shortens a line rather than removing one, and roughly
half the decided items were *compressions* rather than deletions. **A cut list that estimates lines
is estimating the wrong unit.** Count what is removed in facts, not in rows.

The second column is the finding. **The agreed 150–250 line target cannot be met by a chapter with
five or six exam questions.** An earlier project measured ~52 lines as the stable minimum for a
single-part question; chapter 4 now sits at **51** — below that floor — and six questions times 52 is
312 lines before any padding. Chapters 9 and 10 are the leanest of the five per actual ask, at 29
lines each, precisely because their questions are three- and four-part. Chapter 6 looks like the
outlier at 75 lines per question, but its questions are all two-part ("beskriv X **och** hur det kan
implementeras"), so per ask it is 47 — in line with chapter 4's 44 and chapter 5's 46.

So there is **no measurable slack left**, and a sixth cutting pass would be cutting to reach a number.
`product.md` now carries the measurement next to the agreed range, with the instruction to quote
lines per exam *ask* and to treat a note over 250 as a finding only when some paragraph cannot be tied
to a named exam question. The remainder is three protected things: `### Muntligt svar` at a measured
**24 % of every note** (376 of 1575 lines, locked by the author's own decision about how he studies),
the book's comparison figures (which *are* the answers to the "jämför" and "skillnad" questions), and
mechanism and tradeoff, which the oral examination requires.

### A wrong conclusion corrected

Chapter 9's note claimed in two places that exam question 2 "cannot be answered from the course book",
treating `restfulapi.net` as a source outside the course. **KursPM line 58 requires it:** *"WebServices:
Kap 9 (9.2.1–9.2.4, 9.3–9.5 kursivt) samt restfulapi.net (What is REST, REST Constraints, Naming REST
resources)"*. It is course literature standing beside the book, and the vault already holds a saved
copy at `REST - restfulapi.net.md`.

This matters beyond the wording, because **F80 removed chapter 9's hypermedia cards on the strength of
the same mistake**, and the gap was then reported to the author as needing his decision since closing
it "means accepting a non-book source". That framing was wrong and has been corrected in
`current-state.md` and `.kiro/reentry.md`. The book genuinely never uses the word *hypermedia* — four
reviewers were right about that — but the second required source does, so HATEOAS is examinable
material and the cards should come back. Left for the author because it is a deck change he has not
asked for.

### Verified

- `Vault-Audit.ps1` clean, `notesInScope=529` of 710.
- `markdownlint-cli2` 552 files, 0 issues.
- `Get-NoteStructureCensus.ps1` `notesInScope=529`, matching the audit — the two must agree or one of
  them is measuring a different population.
- `Get-SRIntegrity.ps1 -Compare` against a private baseline: clean on counts, per-file counts, deck
  scope **and marker placement**. The five notes hold **zero** scheduling markers and **zero** card
  separators, measured before the edit, so this was a text-only change with no schedule at risk — but
  the compare was run anyway, because "there was nothing to break" is a claim and not a measurement.
- Structure asserted mechanically per note: level-2 headings equal the chapter's exam-question count
  plus one for `## Luckor och källor`, and `### Muntligt svar` occurrences equal the question count.
  All five pass. Zero double blank lines, zero CR characters.
- An adversarial reviewer re-read all five files afterwards against six named failure modes and
  confirmed no dangling talking point, no protected material removed, and no exam question answered
  worse. It flagged two cosmetic points, both accepted.

### What this changes for next time

Three things, all cheap to get wrong again:

1. **Estimate cuts in facts, not lines.** Wrapped prose hides deletions.
2. **Quote lines per exam ask.** A note's length is a function of how many questions the chapter has
   and how many parts each one has, and nothing else.
3. **When a note says a question cannot be answered from the course material, check the reading list
   before believing it.** This one cost real cards.

## F85. HI1032 lab 5's deck turned from addresses to topology, and a new authoring rule recorded

**Date:** 2026-10-01
**Status:** Closed
**Scope:** `HI1032 Labb 5 - Flashcards.md`, plus a new section in `.kiro/steering/product.md` and a
refinement to `traps.md` T2

### What was asked, and how the second sentence changed it

The author asked for more cards about lab 5's specific situation and topology rather than theory. He
then narrowed it, and the narrowing is the part that mattered:

> jag är inte intresserad av att memorisera specifika adresser

That reshaped the work from *adding* to *replacing*, because a census showed the deck already held
exactly what he had just ruled out. Of 57 cards, 23 named something only this lab contains and 34 were
theory — but **eight of the 23 were address recall**: network ID and broadcast per half, the two WAN
links, the gateways' own interface addresses, the wildcard masks, the virtual IP and MAC pair, and two
ACL cards carrying full rule syntax.

A first proposal of 16 new cards was written before that instruction arrived, and **seven of the 16
were address recall** — Campus-V's four interface addresses, the two servers' addresses, the clients'
addresses, and all three router IDs. They were dropped rather than written. The proposal survived at
ten cards.

### Read the sources, not the existing deck

Lab 5 is the **network half of the final assignment**, built on labs 2 and 3, presented individually
and remotely by sharing a Packet Tracer screen. Two load-bearing facts came only from the topology
**diagram** and are absent from the addressing table:

- **Both** of Campus-V's serial interfaces are the **DCE** end. That is the reason the clock rate is
  set on Campus-V and not on either gateway — which the deck's existing clock-rate card asserted
  without ever saying which end was DCE in this lab.
- **Switch0 and Switch1 are cross-connected.** So the teacher PC behind one switch and the student PC
  behind the other sit in a single broadcast domain together with both gateways' LAN interfaces. That
  is the precondition for HSRP working at all, and nothing in the deck had said so.

### What changed

**Five cards deleted with their markers.** All were address recall. One carried two further defects:
its front line said the `/25` block was subdivided when it is the `/24` that splits into two `/25`,
and it duplicated the card about the *purpose* of the split, which stays. No concept was orphaned —
the meaning of network ID and broadcast, and the method for calculating a wildcard mask, each keep a
theory card.

**Five cards reworded, each keeping its marker**, which the author authorised explicitly. Every one
became the consequence instead of the number:

| Was | Became |
|---|---|
| the two WAN links' addresses | how each gateway attaches to the edge router, and what two separate paths give |
| the gateways' own G0/0 addresses | why both gateways sit on one LAN segment |
| the virtual IP and MAC pair | what must be set on the PCs, and what breaks if it points at a router's own address |
| the teacher ACL rule syntax | the one policy difference between teachers and students, which is FTP |
| the outbound permit rule | that only web traffic leaves the campus network |

**Ten cards added, none with an address as its answer.** Four on the topology's parts and roles and on
what each Campus-V interface faces; one each on the DCE end, the cross-connected switches, why there
are two gateways, and what is reachable before routing is up; two on the lab's own OSPF instructions
(Campus-V's Lo0 must not be advertised, and the rule for which interfaces go passive); one on
verifying HSRP; and one on the lab's **acceptance criterion** — that exactly three PDU tests must fail
once the ACL is in place — expressed as what each test does rather than its number.

### Verified

- cards **57 → 62**, markers **56 → 51**. The claim that had to hold is *markers removed equals cards
  deleted that had markers*: five cards went, all five carried a marker, and the count fell by five.
- `Get-SRIntegrity.ps1 -Compare` against a private baseline reported five markers as *moved*. That is
  the placement check firing on the five deliberate rewordings, and each old front line maps
  **one-to-one** to its new one, so no marker landed on a card that was not its own.
- `Test-DeckHygiene.ps1 -All` — the file is absent from the findings. Zero stray markers, zero
  orphaned separators, the four module headings intact.
- `Vault-Audit.ps1` clean at `notesInScope=529`; markdownlint 552 files, 0 issues.

An adversarial reviewer checked all ten new cards against the lab instruction and the diagram: **zero
fabricated claims, zero addresses in any answer.** It also caught a real duplicate — the reworded
virtual-address card restated the existing theory card on how HSRP removes a single point of failure
almost verbatim. It was sharpened to the lab's own configuration step and its trap instead.

### Two process findings

**T2 bit again, in the form the entry recommends.** T2 says to prefer `git diff --numstat` because it
"never sends a path back to git". Proving that five HI1031 decks held only review data was done with
`git diff --numstat -- '<path with å ä ö>'` — which *is* a pathspec. It matched nothing, printed
nothing, exited 0, and the classifier concluded *review data only* from an empty diff. Re-done by
taking the whole diff in one call and splitting per file in PowerShell, the answer held — every
changed line outside lab 5 is a marker — but the first run was a false negative that happened to agree
with the truth. T2 now records that the safe form stops being safe the moment it is scoped.

**Two untracked files appeared mid-session and were left alone.**
`.kiro/skills/write-flashcards/SYNTHESIS.md` and `.kiro/skills/query-notebooklm/SYNTHESIS.md`, created
19:35 and 19:38, after that evening's commit and before the next instruction arrived — so recorded here
as not this session's pipelines and not attributable, reported to the author, and deliberately not
committed.

**Corrected 2026-10-02 (see F94):** that attribution was wrong. The files were written by this same
evening's session, which had been asked to synthesise the two skills into standalone files for use
outside the vault; the author confirmed they are his and asked for them to be committed. The error was
treating creation timestamps and byte sizes as evidence of authorship — they establish when a file
appeared and how big it is, and nothing about who wrote it. Nothing was lost: both files stayed
untracked throughout.

### The durable output

`product.md` gained a section, **No card whose answer is an address, a mask or an ID**, because the
instruction is an authoring rule like "everyday Swedish" and "few cards" and will otherwise be
rediscovered by the next agent. It records what to write instead — shape and consequence — notes that
protocol constants are still fine, and warns that applying it to an older deck means removals and
rewordings, with a check for orphaned concepts.

## F86. HI1031's ten decks audited against every exam question, and the three gaps closed

**Date:** 2026-10-02
**Status:** Closed
**Scope:** `HI1031 Begrepp - Kap 04/09/11`, three cards added

### The question

The author asked a narrower question than F81 had answered: *if I practised only these flashcards and
had no other information, could I answer each exam question?* Explicitly **not** about an examiner's
follow-ups — strictly each question as written. F81 had measured robustness against 147 invented
follow-ups and found 110 answerable; that figure does not answer this, so the audit started from zero.

### Method, and why it was built this way

The failure mode is not under-reading the decks, it is **generosity**: a reader who already knows what
2PL or TLS is fills a silent gap from their own knowledge, judges the question covered, and produces a
report that looks careful and is worthless. Three guards against it:

1. Every judge was briefed that the test is whether the **card's own text** produces the answer for
   someone who knows nothing else, with a worked example of the forbidden inference.
2. Each judge could read **exactly one file** — its own deck. The `Tentafrågor och Svar` notes are
   answer keys and were forbidden by name, as were the book, the `Begrepp/` notes, and other chapters'
   decks.
3. Measured **per ask, not per question.** "Beskriv X, jämför med Y och ge exempel" is three
   requirements; reported per question, a deck answering two of three reads as a pass.

I also did not judge first-hand: I wrote and cut these decks in F80 and F81, so I am the worst available
reviewer of whether my own cuts went too far.

**A blind control made the result checkable.** I already knew of one real gap — the hypermedia part of
chapter 9 question 2 — and told no judge. An independent judge in the second run reported it as SAKNAS
unprompted, which is the evidence that the briefing against bridging actually held.

**Two independent runs.** Run one was ten judges plus two adversarial reviewers briefed only to find
over-generosity; it returned two overestimates. Run two was ten fresh judges plus a synthesis. Both
runs converged on the same three gaps, and the one case they graded differently is recorded below.

### Result

**117 asks across 10 chapters, 114 covered.** Seven chapters — 01, 02, 05, 06, 10, 16, 17 — were
complete, every ask covered. Three gaps, one per chapter in 04, 09 and 11:

| Chapter | Ask | What the deck held |
|---|---|---|
| 09 F2 | hypermedia's role in REST | **nothing.** No card contained the word, while the section heading read `## 2. REST, principerna, resurser och hypermedia` |
| 04 F5 | the *likheter* half of "skillnaderna och likheterna" | three difference cards and one that says they are *"lager, inte alternativ"* — a statement that they differ |
| 11 F2 | confidentiality, one of four named roles of encryption | the word *sekretess* as two words in a list, while integrity, authentication and non-repudiation each had a dedicated `Hur ger kryptering ...?` card |

**The pattern is the finding.** None of the three is a thin chapter. All three are **multi-part questions
where one enumerated part was dropped while its siblings got their own card** — one of four REST asks,
one of four encryption roles, one of two halves of a comparison. A chapter with that defect reads as
well filled, which is why it survived F80, F81 and four reviewers.

Chapter 04's omission is an inconsistency rather than a choice: the same "what do these two have in
common" ask **is** answered in chapters 05 and 09, each of which carries an explicit similarity card.

Run one's reviewer graded chapter 04 as SAKNAS where run two said DELVIS, arguing that deriving a
similarity from the layering card requires the student to reason — the forbidden bridge. On reading the
card text, the stricter reading is right: the deck answered one half of the question and not the other.

### Fixed

Three cards, one per gap, each a single fact with one highlight:

- **Kap 09** — hypermedia's role, grounded in `restfulapi.net`, not in memory. **KursPM line 58 was
  re-verified before writing it**: it names `restfulapi.net` (*What is REST*, *REST Constraints*,
  *Naming REST resources*) as required literature for chapter 9. The article's §1.1 states HATEOAS as
  *"the client should have only the initial URI of the application"*, which is the card's content. The
  acronym sits in the front line as vocabulary rather than as a second recall target.
- **Kap 04** — what IPC and distributed objects have in common, derived from the layering fact the deck
  already held: a call on a distributed object becomes messages underneath.
- **Kap 11** — how encryption gives confidentiality, placed before its three sibling cards.

The four-row REST principles card was **left alone** deliberately. Adding hypermedia to it would make
five rows, which `Test-DeckHygiene.ps1` rejects and which `product.md` identifies as the hard card form.

### Verified

Read each new card's block back from disk rather than trusting the diff (**T20**): each new card carries
no marker and no marker immediately follows it, so nothing was transplanted.

- `Get-SRIntegrity.ps1 -Compare` against a private baseline: cards 29→30, 18→19 and 30→31 in the three
  files. **Markers unchanged in all three** — chapter 11's 30 live markers intact, 04 and 09 hold none.
  No marker reported as moved.
- `Test-DeckHygiene.ps1 -Course HI1031` — exit 0, clean, 257 cards in scope.
- `Vault-Audit.ps1` clean, `notesInScope=529`.

### Two things left for the author

**Five of the ten decks are outside review rotation.** Chapters 04, 05, 06, 09 and 10 carry `nosr` and
hold zero markers — they have never been drilled. The audit above measures the cards as written; which
decks are active is the author's rotation and not an agent's to change.

**A note contradicts KursPM and is out of scope to edit.** `Filer/Webbsidor/REST - restfulapi.net.md`
tells the reader in its own *Koppling till kursen* section that it is *"ett komplement ... inte en källa
att svara ur"* and that *"tentasvaren ska stå på kursboken"*. KursPM line 58 requires the article, so
that caveat is wrong and would steer a future reader away from required literature. It sits under
`Filer/`, which `conventions.md` §4 places out of scope, so it was reported rather than corrected.

## F87. A third card set for HI1031: the exam question as the stimulus, the answer as an agenda

**Date:** 2026-10-02
**Status:** Closed
**Scope:** new note `HI1031 Tentafragor - Snabbsvar.md`, 73 cards

### What was asked

> de nya korten ska vara i princip varje tentafraga och ett valdigt kortfattat svar till det, det kan
> vara korta meningar eller en lista med nyckelord

A third drill alongside the ten concept decks and the ten exam-answer notes. He asked for the work to
be planned, reviewed adversarially, implemented, reviewed again, and iterated until done. It was, and
**every round found real defects** — the plan was rejected twice over, and the first implementation was
rejected too.

### The design changed because of the review, and that is the entry's point

**Plan v1 said "the exam question with a very brief answer". A reviewer showed that collapses.** Either
the brief answer restates the concept deck, or it becomes a six-row list — which `product.md` records,
from the author's own FSRS data, as his hardest card form (difficulty 9.7 for three or more rows against
6.8 for single-fact). There is no version of "a short answer to a broad question" that escapes both.

**The resolution was to change what the answer is.** The answer is an **agenda**: each row names *a part
of the answer he must cover*, with only enough text to trigger the concept card that holds the detail.
The facts stay where they are. These cards drill **assembly and order** — which pieces make a complete
answer — which is what fails in an oral exam even when every individual fact is known. A pointer row is
not a fact, so a three-row agenda is not a three-fact card, and the hardest-form problem dissolves
rather than being traded off.

### Eight defects the plan review caught, all verified against source

| Defect in plan v1 | What the source actually said |
|---|---|
| cards under any heading but `## Flashcards` publish as raw `::` | **False.** `Meta/Vault Standard.md` section 4: *"It converts cards anywhere in a note, not only under this heading, so the 62 notes that keep their cards elsewhere still publish correctly."* The ten chapter decks have no such heading and are clean |
| `-Compare` should come back clean | A new file is `cards 0 -> N`, increments drift and **exits 1 by design**. v1 would have had me either panic or rubber-stamp |
| headings without surrounding blank lines | MD022 is on; the layout as drawn would have failed the linter and blocked the push |
| `description` just needs to be prose | `malformedDescription` also fires on `?` followed by a capital and on any `$` — and a note *about exam questions* invites exactly that |
| "`Test-DeckHygiene -All` filtered to the new file" | There is no filename filter, and `-Course` would not see the file at all: the default scope is `* Begrepp - Kap *` |
| list bodies "2 to 4 rows" | True, but `fatList`'s only exemption is a front line ending `(8)`; the plan had to forbid relying on it |
| `markdownlint` clean | Needs the glob and a check that `Linting: N files` is non-zero, or `0 files` reads as a pass (T11) |
| one file prevents drilling both sets together | **False.** FSRS schedules per card. The real benefit is one `nosr` switch, which is what v2 claims instead |

The structure therefore **follows the ten existing decks exactly** — `## Kapitel N` sections, no
`## Flashcards` heading. v1 would have invented a hybrid format on a false premise, which `product.md`
calls a regression even when locally reasonable.

### The implementation review was the one that mattered

Four implementers wrote card text as chat output only; **no subagent wrote to the file**, because
concurrent writes to one target corrupt it and assembling once keeps encoding and block integrity in
one place. The file was written in a single pass.

**Zero fabrications across all 75 cards** — every claim traced to the author's own exam-answer notes,
checked by two reviewers against the facit. But the agenda premise had **collapsed in 122 rows**: the
recurring shape was `**perfect pointer** – the answer spelled out`, where everything after the dash was
the concept card's content.

**Two cards were structural duplicates and were deleted**, not trimmed: chapter 4's *"Beskriv tre olika
typer av IPC"* and chapter 11's *"Hur gar handskakningen i TLS till"*. The latter had the **same front
line, the same four labels and the same order** as an existing concept card, differing only in
substituting jargon for plain language. A final check confirmed both exam questions remain answerable
from the concept deck.

**The trims were not applied mechanically, and that judgement is the substance of the work.** Where a
reviewer cited the concept card holding the fact, the row was cut to a pointer. Where a reviewer noted
the fact is **absent** from the deck, the content stayed — a pointer to nothing is worse than a fat row.
That exception kept the six REST principles (the deck holds four different ones), the fifth attack
method, `GET`/`POST` and MIME, DNS/VoIP, IaaS, one-way and trapdoor functions, and starvation.

**A third review was run on exactly the risk the trimming created**, and found one: chapter 6's
*"Strategierna – fem stycken; tre skickar meddelanden, tva delar en datayta"* pointed at two strategies
the deck does not contain and explicitly excludes — its card reads *"Vilka tre strategier for indirekt
kommunikation tar kursen upp?"*. Fixed by aiming the row at the three the course covers rather than
widening scope to shared-memory approaches the deck deliberately omits.

**One content fix from the fabrication review.** Chapter 1's hardware-resources card presented the
agent's own filler — memory, bandwidth — as the book's list, and dropped the caveat the facit note makes
step one of the oral answer. The book names **two**, and offers a camera's video stream and a mobile
call's audio connection as further examples. The card now says that, and says to tell the examiner it is
a division of the book's examples rather than a list of five.

### Result and verification

**73 cards** — 70 list cards, 3 single-line — across ten `## Kapitel N` sections. The count was never
targeted: plan v1's estimate of 60-75 was deleted after a reviewer showed it collided with the four-row
cap, and the number is simply what the split rule produced.

- Structural read-back of the written file: **every `(N)` cue matches its row count**, no body exceeds
  four rows or falls below two, **zero `==highlight==` in any list body**, each single-line card has
  exactly one, no orphaned separators, **0 markers**, 10 H2 sections, 0 CR, no BOM.
- `Test-DeckHygiene.ps1 -All` — **no line names this file.** `-Course HI1031` would not have seen it.
- `Vault-Audit.ps1` clean, `notesInScope` 529 -> 530.
- `markdownlint-cli2` — `Linting: 553 files`, 0 issues. The file count rose by exactly one, which is the
  check that the glob matched (T11).
- `Get-SRIntegrity.ps1 -Compare` exit 1 **as predicted**: the only new per-file line is this file at
  `cards 0 -> 73`. No existing file changed in cards, markers or `nosr`; no marker reported as moved.

### Two things the author decides

**No `nosr`, so 73 cards enter the active deck at once.** That is his rotation to set, and five of the
ten concept decks already carry the tag.

**This duplicates the concept decks by design**, which `product.md` calls waste within a single course.
The exception is justified by the stimulus — the front line is the question he will hear rather than a
concept — and by the oral format. He agreed to it explicitly. If the drill does not earn its keep, the
whole set is one file to delete, which is the other reason it is one file.

## F88. The agenda cards copied into the ten exam-answer notes, and the source note taken out of review

**Date:** 2026-10-02
**Status:** Closed
**Scope:** the ten `HI1031 Tentafragor och Svar - Kap NN` notes, plus `nosr` on
`HI1031 Tentafragor - Snabbsvar.md`

### What was asked, and the question that had to be settled first

> kopiera de och lagg nosr pa snabbsvar filen, den nya du skapade

The word was *copy*, and taken literally it has a consequence worth naming: both notes are tagged
`HI1031`, so **every agenda card would have been reviewed twice** — 73 cards becoming 146 in the queue,
which is the within-course duplication `product.md` calls waste. Put to the author with that cost
spelled out, he chose copy **plus `nosr` on the source**, which is the arrangement that keeps the
reading copy and pays for the drill only once.

**`nosr` was added only because he asked in those words.** It is his rotation and no agent's to set;
this is the exception, not a precedent.

### Where the cards went, and why there

**At the end of each question's section**, which puts them under that question's `### Muntligt svar` —
the heading whose content the agenda compresses.

Not at the top of the section, and that was decided by something he has already settled: he copies the
facts out by hand and organises his own notes around the key concepts as he goes, so `product.md`
records that leading with talking points *"would break the thing that makes it work"*. Facts first,
agenda last, matching the structure the notes already have.

The alternative — one `## Flashcards` section per note — was rejected twice over: it would have to sit
after `## Luckor och kallor` to satisfy the Flashcards-last invariant, and it would separate every card
from the answer it summarises.

### Three things that made the mechanics non-obvious

1. **The ten notes use three different heading styles** — `## 1.`, `## Fraga 1 -` and `## Fraga 1 --`
   with an em dash. Matching on heading *text* would have silently missed whole chapters, so the script
   matches on the **question number** with a pattern that also keeps `3` from matching `3.1`, which
   chapter 11 needs for its four sub-questions.
2. **Insertions were applied in descending line order** (T8). Any earlier insertion shifts every later
   index, and the shifted target is usually a blank line, so nothing would have errored.
3. **No subagent and no inline command touched the files.** The card text lives in a UTF-8 data file
   read with an explicit encoding, because the script itself must be pure ASCII or its Swedish literals
   match nothing (T1). Dry run first, every file backed up, BOM and line endings preserved.

### Result

**73 cards across the ten notes**, matching the plan per chapter exactly: 7, 5, 9, 8, 7, 7, 8, 10, 7, 5.
Chapter 4 question 3 correctly received **none** — its agenda card was deleted in F87 as a structural
duplicate of an existing concept card, and the mapping reflects that rather than quietly re-adding it.

The notes went from holding **no cards at all** to being card-bearing for the first time; none of them
carries `nosr`, so these are now the copies in review.

**The net effect on review load is zero.** `excludedCards` rose by exactly 73 as the Snabbsvar note left
the deck, and the ten notes brought exactly 73 in. The drill moved rather than doubled, and the cards
now sit beside the answers they compress.

### Verified

- **Structural check of all 73 inserted cards: zero problems.** Every `(N)` cue matches its row count,
  no body is under two or over four rows, **no `==highlight==` in any list body**, each single-line card
  has exactly one, no orphaned separators. That last check matters most: these notes are dense prose
  already using `==...==` inline, so a card inserted into the wrong place would have been plausible
  Markdown.
- **Read-back of a real insertion site** rather than trusting the count (**T20**): chapter 17's two
  cards for question 3 sit after the last prose line of that section and before `## 4.`, with blank
  lines on both sides.
- `Get-SRIntegrity.ps1 -Compare`: `nosr False -> True` on the Snabbsvar note, ten per-file lines each
  `cards 0 -> N`, `nosrNotes 44 -> 45`, `excludedCards 330 -> 403`. **Zero markers anywhere in the
  eleven files, and no marker reported as moved** — nothing could be transplanted, because none of these
  notes has ever been reviewed.
- `Test-DeckHygiene.ps1 -All` — **no line names any of the eleven files.** `-Course HI1031` would not
  have seen them; the default scope is `* Begrepp - Kap *`.
- `Vault-Audit.ps1` clean, `notesInScope=530`. `markdownlint-cli2` — `Linting: 553 files`, 0 issues.
  The file count is unchanged from F87, which is the check that nothing new was created by accident.

### One consequence for the author

**The ten exam-answer notes are now in the review deck.** They were out of it by accident rather than by
choice before — they simply had no cards. A `nosr` on any one of them now switches off that chapter's
agenda drill, which is a finer-grained control than the single switch the Snabbsvar note gave, and is
the practical upside of the copy he chose.

## F89. HI1032's twelve chapter decks deleted and replaced by 79 cards driven by the exam analysis

**Date:** 2026-10-02
**Status:** Closed
**Scope:** twelve `HI1032 Begrepp - Kap NN` decks deleted; two new notes
`HI1032 Tentaplugg - Del A Transportnivan.md` and `... Del B Applikationsnivan.md`; one
`listStyleTags` repair on `HI1032 Labb 5`

### What was asked

The author moved to HI1032 and asked for three things: delete the chapter flashcard files, leave the
two lab decks alone, and build new cards from his own exam-pattern analysis so he studies what is most
likely to be examined. His goal is **E, not a high grade.**

### The deletion was safe, and that was worth measuring rather than assuming

Twelve files, **101 cards, and zero `<!--SR:` markers on every one of them.** All twelve carried
`nosr`, so they had never been drilled and **no review schedule was destroyed.** The deletion script
**refuses to run if any target holds a single marker**, and separately asserts that no file matching
`Labb` is in the target list — the two lab decks were the thing that must not be touched.

Verified after: 0 chapter decks on disk, and both lab decks intact with **66 and 62 markers**. Files
backed up under `%TEMP%` and removed with `git rm`, so history holds them.

This also closes an item that had been open since F83: those twelve decks were the ones carrying card
form findings from before the current conventions.

### The source is the best specification in this vault

`HI1032 Tentaanalys - Ranking och poangstrategi.md` and its self-contained twin
`HI1032 Tentaanalys - AI-kontext.md`, both written by the author from **four past exams with the
examiner's own solutions**. Unlike HI1031, which has no past paper at all, HI1032 has four plus answer
keys — so `product.md`'s claim that HI1031 is the only course with published exam material understates
what HI1032 has.

What makes it usable is that it is not a topic list. It contains **two ready-made question pools with
the answers that scored points**: 21 rows for Del A question 1 and 23 rows for Del B question 5. The
analysis states that every sub-question in those two slots fell inside the pools in **all four** exams,
and that they are worth 13 to 15 of the exam's 44 points. Those 44 cards are the cheapest in the vault:
real exam questions with verified answers.

### The constraint that would otherwise have produced twenty wasted cards

The analysis says it outright:

> du ska kunna **anvanda** ACK-reglerna, huvudena och tillstandsmaskinerna, inte kunna dem utantill

The exam **prints** the TCP header, the six ACK rules and at least one state machine in the question
text. So no card memorises them. This is the same rule as *no card whose answer is an address* in the
lab decks, generalised: **do not memorise what is printed in front of you.** The ACK cards train
applying the rules — what the ACK number becomes, what to do on out-of-order and on a duplicate, when
an ACK may be delayed — and the header card trains reading hex, not recalling the string.

Nothing was written for what the analysis says to skip: Huffman trees, Quoted-Printable and Base64 by
hand, and drawing a congestion graph from scratch.

### Result: 79 cards, and three judgements that are the actual work

**Del A, 36 cards:** the 21-row pool, reading the UDP header from hex, six on applying the ACK rules,
three on the RTO table, two on congestion control, three on the handshake numbers.
**Del B, 43 cards:** the 23-row pool, then SNMP, then **FTP before DNS** — the analysis is explicit
that DNS scored 0 points beyond question 5 in October 2024 while FTP scored 5 — then DNS, then image
compression.

Three things did not come from the subagents that drafted the cards:

1. **A subagent refused to write five congestion-control cards and was right to.** The sources give
   only the examiner's corrections to one graph and the event lists, never the general mechanics
   (`ssthresh = cwnd/2` and so on). It reported five gaps rather than filling them from a model's own
   knowledge of TCP, which is exactly the behaviour the no-fabrication rule asks for.
2. **Its three replacement cards were still wrong, and I rewrote them.** They asked things like *"which
   recurring error does the examiner point out at t=3 and t=11"* — memorising one past paper's answer
   key rather than anything transferable. The same anti-pattern as a lab address. Two cards survive, in
   the form the source actually supports: **cwnd is never 0, it restarts at 1**, and **drawing the
   congestion-avoidance transition one step late is the easy mistake**.
3. **Active close got no card.** December 2024 asks to draw it, but the answer key records only
   *"rita med alla segment och tillstand"* with no content, so there is nothing to ground a card on.

### A repair that was not mine

The audit came back **exit 1** after the work, on `listStyleTags` for `HI1032 Labb 5 - Flashcards.md` —
its frontmatter had been rewritten into YAML list form. That is the known recurrence: **editing a
note's tags in Obsidian's own UI does this**, identified 2026-09-27. Repaired with
`Format-FrontmatterTags.ps1 -Apply`.

**`nosr` was checked first and deliberately**, because that script preserves what is there and **does
not restore a tag that is already gone**. It was present in the list form, so it survived into the
inline form. `Get-SRIntegrity.ps1 -Compare` afterwards: **clean on counts, per-file counts, deck scope
and marker placement.**

### Verified

- **Structural check of all 79 cards: zero problems.** Every `(N)` cue matches its row count, no body
  under two or over four rows, no `==highlight==` in any list body, every single-line card has exactly
  one, no orphaned separators, 0 markers, no BOM, 0 CR.
- `Test-DeckHygiene.ps1 -All` — **no line names either new note.**
- `Vault-Audit.ps1` clean, `notesInScope` 530 -> 520. `markdownlint-cli2` **543 files**, 0 issues —
  down exactly 10 from 553, which is twelve deleted minus two added and is the arithmetic that proves
  the glob saw the change.
- **Per-note `nosr` state listed for every card-bearing note in both live courses**, rather than
  trusting a vault total: HI1032's active deck is now **exactly the 79 new cards**, with both lab decks
  and all eight concept notes excluded.
- The plugin settings that decide what `nosr` means are intact: `flashcardTags` is `#HI1031, #HI1032`,
  `flashcardTagsToIgnore` is `#nosr`, algorithm FSRS, `maximumInterval` 30. The one changed line in
  `data.json` is `buryDate` rolling to today, which is the plugin's own daily state.

**One figure did not close, and it is recorded rather than smoothed over.** The whole-vault
`nosrNotes` count went 45 to 34 across the session while the deletions account for 12. No note outside
`HI1032 Labb 5` changed in the working tree, and that one kept its `nosr`, so nothing is wrong in the
state that matters — but a one-unit gap in a vault total remains unexplained. `environment.md` is
right that such a total cannot distinguish one editor's change from another's; the per-note listing is
the evidence, and it is complete.

### Two things for the author

**HI1032's gaps, reported rather than invented:** no card for the five general congestion-control
rules, none for the active-close sequence, none for SNMP's `INTEGER` type beyond Counter versus Gauge,
none for a textual definition of recursive DNS lookup, and none for `CNAME` and `TXT` record purposes.
Each is absent from the two analysis files. They can be closed from the four past exams or the
course book, but not from memory.

**FCAPS has cards for C and A only**, because those are the two letters the past exams asked about and
the analysis records no answer for F, P or S.

## F94. This session's learnings folded into the agent docs, and a wrong attribution corrected in three files

**Numbered F94, out of sequence, and that is the point of this paragraph.** This entry was written as F90 on 2026-10-02 by a session running in parallel with another that claimed the same number four minutes later. Two entries called F90 sat in the file until 2026-10-05, when an outside review found them. The other F90 kept its number because three documents cite it and only one cited this; the audit now has a `duplicateFNumber` check so a parallel session cannot do it again.

**2026-10-02.** A session spent building eight skills for the Gemini web app — from this vault's
material plus two other repositories — produced learnings that lived only in its transcript. This
entry records folding them into the docs, and correcting an error the vault had repeated in three
places.

**The correction, which matters more than the additions.** `current-state.md`, `.kiro/reentry.md` and
F85 all stated that `.kiro/skills/write-flashcards/SYNTHESIS.md` and
`.kiro/skills/query-notebooklm/SYNTHESIS.md` were *"not mine and not attributable"*, and that they were
left uncommitted because one does not commit another writer's work. **They were written by the
2026-10-01 evening session itself**, which had been asked to synthesise those two skills into
standalone files for use outside the vault; the author confirmed on 2026-10-02 that they are his and
asked for them to be committed.

The mechanism of the error is the reusable part: **creation timestamps and byte sizes were treated as
evidence of authorship.** They establish when a file appeared and how big it is, and nothing about who
wrote it. Both readings — the original "not mine" and this correction — rest on something other than
the filesystem; the correction rests on the author's instruction and the session's own knowledge of
what it wrote, and the files' evidential status is now stated in `current-state.md` so the next agent
does not re-derive it from timestamps again. Nothing was lost: both files stayed untracked throughout,
and both remain so, pending commit.

**Verified, not assumed:** `git status --porcelain` shows both as `??`; `git cat-file -e HEAD:<path>`
fails for both, so neither has ever been committed.

**Two entries added to `.kiro/lessons-learned.md`**, both meeting the file's documented triggers. The
reasoning lives there and is deliberately not repeated here:

- *a rule was broken by the same document that stated it* — a duplication rule violated further down
  the document that stated it, caught three times by outside reviewers and never by the author.
- *the fact was wrong in the plan, so every check of the work passed* — a wrong standard number
  introduced while summarising correct sources, caught by a review of the plan before any file
  existed.

A third candidate was **dropped** rather than written: a checker that matched identifier tokens as
substrings, flagging `concurrency` for containing `ncu`. Two reviewers independently showed it is the
same mechanism as **T3**, where `NaN` matched inside *finansiering*. Only the new half survives, as a
`\b` clause on T3 — a near-duplicate entry would have made the lessons file longer and less useful.

**Steering sharpened in two places.** `environment.md`'s *"Long inline commands get mangled"* section
attributed the failure to **length**, which sent this session looking in the wrong place three times.
The actual mechanism is that the invoking shell expands `$variable` references before PowerShell parses
an inline `-Command`, so the command arrives with its variables missing and throws a parse error naming
neither length nor `$`. Reproduced three times here and independently re-reproduced by a reviewer.
`traps.md` T19 gained **`-File`**, after a `-Filter` matched a *directory* sharing the pattern and
`-First 1` selected it.

**`documentation-standard.md` gained the rules this session needed and did not have.** A row for a
reusable artifact built for a tool outside this vault — required by the file's own rule that a fact
with no home is a finding against the file. A broadening of *"Never commit secrets"*: this repository
is public and is also the destination for material that starts in a **work** repository, where the
hazard is not credentials but **identifiers** — hostnames, codenames, customer and tool names, repo
paths — which arrive embedded inside a rule or example someone wanted to reuse. A note that
attribution and licence travel with third-party content, and that **splitting a source drops the
licence and status sections first**, because they answer no question. And the practice that caught the
`RFC` error: review the plan adversarially before implementing, handing the reviewer the authoritative
rules verbatim.

**`.kiro/README.md`**: the row for `traps.md` claimed *"the twenty-three things that fail silently"*
while the file states twenty-four and runs T1-T24. The count was **removed** rather than re-pinned, so
`traps.md` owns its own figure — re-pinning it would have re-armed the staleness that the entry about
exact numbers going stale already warns about. The README also now points at the external Gemini
skills, flagged as machine-specific and outside both git and Drive's version history, with the content
deliberately not copied in.

**Corrected 2026-10-02, later the same day.** This paragraph originally said the README pointed at
*"the eight"* external skills, and the pointer itself quoted that number. The author then deleted
`cite-network-protocol-rfcs` and `write-toon-format`, leaving six. **The lesson is the one this very
paragraph had just recorded about the trap count, re-broken four hours later in the same file:** a
hardcoded count was written into the README while removing a different hardcoded count from the row
above it. The pointer now gives no number and says to list the folder; `.kiro/reentry.md` and
`steering/current-state.md` were corrected in the same change. The deleted folders went to Drive's
cloud trash and were never in git, so recovery is via drive.google.com within 30 days.

**Deliberately not done**, each for a stated reason: no new trap, because the one candidate threw
rather than failing silently and `traps.md` forbids a new entry without a reproduced silent wrong
result; no script promoted, because the verification scripts written here measure external skill
folders rather than this vault and `scripts.md` requires two uses first; no new vault skill, because
the review method now lives in the external `review-adversarially` and duplicating it here is the
defect the first lessons entry is about; no template change, because no note was created; and no row in
`.kiro/sessions.md`, because nothing is left undistilled.

## F90. Four of the six gaps F89 reported closed from the course book

**Date:** 2026-10-02
**Status:** Closed
**Scope:** 10 cards added to the two `HI1032 Tentaplugg` notes

F89 reported six gaps rather than filling them from memory, and named the course book as the place they
could be closed. The author asked for four of the six. 79 cards became **89**.

### Why the book and not the past exams

The gaps existed *because* the examiner's solutions do not contain the answers. A solution answers one
question; it does not explain the subject. Where the question was *"draw the graph"*, the answer key
records what should have been drawn, never the rules that generate it. So the four past exams could not
close any of this, and `Filer/Litteraturlista/Data Communications and Networking 2013 Edition 5.md`
could — it holds all four topics in plain text.

The book is the **5th** edition while the solutions cite the 6th, which is why F89 worked at topic level
only. That does not matter here: slow start, Taho versus Reno, the ISO management areas and DNS
resolution are not edition-specific. The book is under a gitignored `Filer/` folder, so the glob and
grep tools cannot see it and it had to be read with an explicit file API. **Read only** — it is
third-party course literature.

### What was added

**Five on congestion control**, which was the gap worth closing: 16 points of 88, in 3 of 4 exams, and
without the rules none of the three graph variants is answerable — including the cheap fault-finding one
the analysis recommends practising first. Grounded in chapter 24: `ssthresh = cwnd/2` with `cwnd = 1` on
detection and `cwnd >= ssthresh` as the transition, both read off the Taho FSM figure; slow start adding
one MSS per ACK against congestion avoidance adding one MSS per RTT, which the book states as
*"increases additively until congestion is detected"*; and the Taho/Reno split, where the book is
explicit that Taho treats a time-out and three duplicate ACKs **the same** while Reno sends the first to
slow start and the second to fast recovery.

**One on recursive versus iterative DNS resolution**, which the analysis names as a verbatim recurrence
in two exams. The book's iterative definition is quotable — *"each server that does not know the mapping
sends the IP address of the next server back to the one that requested it"* — and the recursive case is
its contrast. The reason this was missing is worth keeping: the exam asked for a **redrawn figure**, and
the figures exist only as images under `assets/`, so a figure-dependent answer cannot be read as text.

**Three FCAPS letters.** The book names the ISO five areas outright, so F, P and S now have cards
alongside the C and A that came from the question pools. No card lists all five: that would be a
five-row body, which `Test-DeckHygiene.ps1` rejects, and the exams ask about one letter at a time.

**One on the SNMP data types**, that Counter, Gauge and INTEGER are all 32-bit unsigned. Grounded in the
October 2025 answer key rather than the book, because the book's `Gauge32` row is truncated mid-word in
the converted text.

### Left open deliberately, at the author's instruction

**Active close** — 5 points but in only 1 of 4 exams, the worst odds of the six. **`CNAME` and `TXT`
purposes** — not a real gap: the question asks for *one* record type with its purpose, and `AAAA` and
`MX` both have cards already.

### Verified

All 89 cards structurally clean: every `(N)` cue matches its row count, nothing under two or over four
rows, no `==highlight==` in any list body, each single-line card exactly one, no orphaned separators,
**0 markers**, no BOM, 0 CR. `Test-DeckHygiene.ps1 -All` names neither note. `Vault-Audit.ps1` clean at
`notesInScope=520`; `markdownlint-cli2` 543 files, 0 issues — both unchanged from F89, which is the
check that ten added cards created no new file and broke nothing.

## F91. Seven cheap one-point items the card scope had left on the table

**Date:** 2026-10-02
**Status:** Closed
**Scope:** 7 cards added to the two `HI1032 Tentaplugg` notes, 89 -> 96

### How these were found, and why that matters more than the cards

The author asked for a coverage report: per exam topic, what the cards cover, what they do not, the
points each topic is worth and how many of the four past exams it appeared in. Producing it surfaced
something neither F89 nor F90 had noticed.

**F89's and F90's gaps were gaps in the *source* — things the examiner's solutions never state. These
are gaps in *my scope*.** The cards were written to the analysis's headline strategy, which is the
question pools plus three topics per part. The analysis also contains a **complete sub-question
inventory with answers**, and several one-point items in it fall outside that strategy. They had
answers sitting ready in the author's own file and no card.

That is worth recording as a method note: **scoping to a plan's summary leaves the plan's own evidence
unused.** The inventory is the richer artefact, and a coverage pass against it found in minutes what
three rounds of adversarial review on the cards themselves could not, because every reviewer was
checking the cards against the scope rather than the scope against the source.

### What was added

| Card | Points | Exam |
|---|---|---|
| Why RTP runs over UDP | 1 | Oct 2024 7b |
| What SIP does - the whole concept was absent | 2 | Oct 2024 7c |
| SMTP ends a message with a dot on its own line | 1 | Oct 2025 8a |
| S/MIME adds encryption | part of 2 | Dec 2024 8d |
| Base64 grows data by 33 percent | 1 | Oct 2025 8e |
| HTTP/1.1 states Content-Length | 1 | Oct 2025 8c |
| The MSS option makes the first segment 1460 rather than 1480 | 1 | Dec 2024 4b |

**SIP was the real find.** It is worth 2 points, it is part of a topic ranked 5th at 9 points across
three exams, and **no card mentioned it at all.**

**An eighth candidate was dropped as already covered.** *"Multiple attachments are solved with MIME"*
(Oct 2025 8d) is answered by the existing pool card, which states that MIME gives other character sets,
file types **and attachments**. Checking before adding is the whole point; the alternative is a
duplicate inside one course, which `product.md` calls waste.

### Honest limits of the coverage report itself

The analysis ranks by **topic**, but its question pools are not topic-tagged. So the distribution of the
44 pool cards across topics in that report is **my classification, not the file's** — it was stated as
such when delivered.

The report also separated three kinds of non-coverage, which is the distinction that makes it useful:
deliberate skips the analysis itself recommends (Huffman, Quoted-Printable and Base64 by hand, active
close, drawing a full congestion graph, the area-under-graph calculation - roughly 17 points, each
appearing in a single year); **skills a card cannot carry** at all, because drawing a figure or filling
a table is practice rather than recall; and this third category, which was the only actionable one.

### Verified

96 cards, **zero structural problems**: every `(N)` cue matches its row count, nothing under two or over
four rows, no `==highlight==` in any list body, each single-line card exactly one, no orphaned
separators, **0 markers**, no BOM, 0 CR. `Test-DeckHygiene.ps1 -All` names neither note.
`Vault-Audit.ps1` clean at `notesInScope=520`; `markdownlint-cli2` 543 files, 0 issues. Both lab decks
untouched at 66 and 62 markers.

### Correction: this entry's own commit swept in another session's work

**`fa17fde` contains more than its message says.** Alongside the seven cards it carries documentation
corrections to `.kiro/README.md`, `.kiro/reentry.md` and `.kiro/steering/current-state.md` that were
written by a concurrent session, not by this one. Their content is benign and coherent - they replace a
hard count of Gemini skills with an instruction to list the folder, after the author deleted two of
them - but the commit message describes only the card work, so history misattributes them.

**The cause was the staging pattern, and it was a known one.** The commit script used
`git add -u -- '.kiro' 'Meta' 'README.md'`, which sweeps every modified file in those trees.
`current-state.md` says in as many words: *"Stage by name, never `git add -A`"* - because the other
session may write at any moment - and a directory-level `-u` has exactly the same blast radius as `-A`
within that directory. Reading `git status` immediately before staging would have shown three files
nobody had touched in this session.

Nothing is lost and nothing needs reverting. What is wrong is the record, which is why it is written
here rather than quietly left: a future reader of `fa17fde` would otherwise see doc edits inside a
flashcard commit and have no way to learn where they came from.

## F92. The HI1031 exam-question cards rewritten to carry the answer, reversing F87's agenda design

**Date:** 2026-10-03
**Status:** Closed
**Scope:** the ten `HI1031 Tentafragor och Svar - Kap NN` notes and `HI1031 Tentafragor - Snabbsvar.md`,
73 cards -> 81

### The author reversed the design, and he was right to

F87 built these as **agenda cards**: the front line was the exam question and each row named *a part of
the answer* without saying what the answer was. That design came out of an adversarial review which
argued, correctly on the evidence available, that a brief real answer collapses into either a duplicate
of the concept decks or a six-row list - the latter being the author's hardest card form at FSRS
difficulty 9.7 against 6.8 for single-fact cards. F87 then trimmed 122 rows down to pointers.

On 2026-10-03 he overruled it:

> jag vill inte att flashcardesen ska innehalla svaret ungefar, jag vill att den ska rakt ut ha svaret,
> aven om det blir langt

**He is the authority on what works for him, and the agenda design had a flaw the review could not
see:** a pointer only works if the fact it points at is somewhere he actually drills. Five of the ten
concept decks carry `nosr` and hold zero markers, so for half the course the pointers pointed at
nothing he was reviewing. He also authorised losing the review data outright - *"ignorera markorerna,
du kan andra och radera de hur du vill"* - so no marker-preserving arithmetic was needed.

### What the rewrite actually is

The rows keep their bold label as scaffolding; the text after the dash becomes **the answer**. Length
is accepted. The source is the facit note the card already sits inside - specifically its
`### Muntligt svar`, which is the author's own numbered disposition and was in effect already the
concise answer. The job was compression, not composition.

**The four-row cap is what shapes the result.** `Test-DeckHygiene.ps1`'s `fatList` makes a fifth bullet
a finding, so a real answer is carried by **longer rows**, not more of them - and where four rows
genuinely cannot hold it, the question splits across cards. Chapter 17's 2PC question, whose
`### Muntligt svar` has six numbered points, became two cards; chapter 6's three-techniques-by-three-
dimensions comparison became three, one per dimension, each row carrying the actual value for each
technique. That is why the count rose from 73 to **81** rather than staying flat.

### Verified, and what the adversarial reviews found

Five authoring agents wrote the cards and **none wrote to a file** - concurrent writes to eleven shared
files would corrupt them, so every agent returned text and the file surgery was done once, from a single
data file, so the two copies could not diverge. Markers removed with the old cards: **11**, all
authorised.

Three reviewers then ran: two hunting fabrication across all 81 cards, one testing whether the cards
actually answer.

- **Zero fabrications.** Both hunters returned GODKANT after checking every number, name and causal
  claim against the question section it came from - the 1970s IP address decision, the eight challenges
  and their order, RSA's two primes, "100 till 1000 ganger", TLS's four handshake steps, "3N
  meddelanden", Moss preferring the flat algorithm, and the four role-and-status recovery cases.
- **Zero pointer rows left**, which is the check that the rewrite achieved its purpose.
- **Zero differences between the two copies**, verified card by card including every `(N)`.

**Four findings were acted on.** A coverage gap: chapter 4 question 3 had **no card at all** - F87 had
deleted it as a structural duplicate of a concept card, and that justification expired when the concept
deck went `nosr`, so the only exam question with no card anywhere got two. Chapter 17 question 1 carried
three of the note's **five** problems; it became two cards covering all five. An attribution slip: the
SOAP-versus-CORBA measurement is a study the book *references*, not the book's own. And one unsupported
word, "billig", describing replication cost where the source says that only of IP.

**The reviewer also caught stale prose, which is the finding most likely to have survived unnoticed:**
the Snabbsvar note's `description` and opening paragraph still told the reader the cards were *"en
agenda over vilka delar svaret ska innehalla, inte svaret sjalvt"*. Both were rewritten in the same
change. A doc that contradicts the content it introduces is exactly what `documentation-standard.md`
calls a bug.

### Gates

- Structural read-back of all 81 cards in all eleven files: **zero problems** - every `(N)` matches its
  row count, no body under two or over four rows, no `==highlight==` in any list body, each single-line
  card exactly one, no orphaned separators, 0 markers, 0 CR, no BOM.
- Facit notes total **81**, Snabbsvar **81**.
- `Test-DeckHygiene.ps1 -All` names none of the eleven. `Vault-Audit.ps1` clean at `notesInScope=520`.
  `markdownlint-cli2` 543 files, 0 issues.
- The patch step **refuses to write if any patch matches an unexpected number of files**, because a
  partially applied patch is precisely how two copies drift apart. All seven applied exactly as
  predicted.

### One repair that was not this work

The audit came back `listStyleTags 5` mid-run: the author had set `nosr` on chapters 4, 5, 6, 9 and 10's
facit notes through Obsidian's own UI, which rewrites frontmatter into YAML list form. Repaired with
`Format-FrontmatterTags.ps1 -Apply` **after confirming `nosr` was present in all five**, since that
script preserves what is there but does not restore a tag already gone. This is the fifth recurrence of
the same cause.

## F93. The half-checked `(N)` rule closed, and the review workflow given a second lens

**Date:** 2026-10-03
**Status:** Closed
**Scope:** `Test-DeckHygiene.ps1` (new `cueMismatch` check), a new `adversarial-reviewer` agent, two
`lessons-learned.md` entries, two entries appended to the external `review-adversarially` skill, and
one paragraph in `documentation-standard.md`

### Why: an honest evaluation of the workflow, asked for and answered

The author asked whether the adversarial-subagent workflow was working. The answer, from the evidence of
the 2026-10-01 to 10-03 sessions, is that it has one real strength and one systematic blind spot.

**It is good at checking a claim against a source, and at catching my own confident falsehoods about the
vault's own rules.** The best single outcome of the whole method: I asserted that cards outside a
`## Flashcards` heading publish as raw `::` syntax, and a reviewer quoted `Meta/Vault Standard.md`
against me — the transformer converts cards anywhere. The structure decision rested on that and I was
simply wrong. Two fabrication hunters later cleared 81 cards with zero findings, with quotes.

**It is blind to the frame being wrong, and every miss was a frame error.** Not one was a defect inside
an artifact.

**And it is inefficient in two measurable ways.** Three of roughly twenty-two agent runs had to be
repeated because the agent returned a summary instead of the deliverable — my prompt's fault, fixed by a
falsifiable output assertion. And every form check a reviewer performed, a script did better: asking a
language model to count bullet rows is strictly worse than counting them in PowerShell.

### A: the gate was half-checking its own rule

`missingCue` fired only when a front line had no `(N)` at all. **It never compared the number to the
body**, so a card saying `(3)` over four rows passed the gate. My throwaway read-back script had caught
that shape four times in two days, which is the real signal: when a reviewer or a one-off script keeps
counting something, the gate is missing a check.

`cueMismatch` now compares the **last** `(N)` in the front line against the bullet count.

**The measurement that decided its scope was wrong twice, and both corrections matter.** A first pass
reported 63 mismatches vault-wide, which would have made the check unshippable. Almost all had zero rows:
my probe counted only `^[-*]` while the script counts `^\s*([-*]|\d+\.)\s+\S`, so numbered and indented
bodies read as empty. **An adversarial reviewer caught that my evidence used a different definition than
the thing it was measuring**, which is the second time in two days my own measurement was the artifact.
Re-measured with the script's own definition: **11** mismatches across `-All`, of which **9 were already
`fatList` findings**. So the check is scoped to bodies of 2 to 4 rows, leaving shorter to `thinList` and
longer to `fatList` — one cause, one finding. Result: **0 findings in the default gate scope, 2 in the
`-All` survey**, both in finished courses. Safe to ship as a gate.

One gap closed on the way: a front line ending `(8)` is exempt from `fatList`, so an eight-item card
with five to seven rows would have been checked by nothing. `cueMismatch` now covers that case.

### The review of the implementation found the defect that mattered most

**My first negative control could not fail.** It asserted that `cueMismatch` reads the last `(N)` rather
than the first, keyed on the fixture card *"See section (8). What are the six? (6)"* — which has **six**
rows, so the check never reached it. The reviewer ran both a correct and a deliberately broken variant
against that card and got silence from each: the control would have reported HOLDS on a first-`(N)` bug,
and the new gate could have shipped broken behind a green harness.

That is precisely the failure this change was made to prevent, reproduced inside the change itself. The
fixture now carries a three-row probe where the first `(N)` is `(8)` and the correct cue is `(3)`, plus
an assertion that **the probe card is inside the window the check runs on** — a property of the fixture,
not of the findings, because the previous control's mistake was to infer capability from an absence.
`-SelfTest` now plants nine defects and holds ten controls.

Four smaller findings from the same review, all actioned: the `(N)`-must-equal-the-row-count rule was
missing from `write-flashcards/SKILL.md`, which is its documented home and listed only six of the nine
checks; the agent's `resources` list was inert and has been removed rather than left looking as if it
controlled context; the prompt overstated steering inheritance as an invariant and failed to say that
`Meta/Vault Standard.md` is **not** a steering file and never loads; and two denominators quoted in prose
were list-card counts the script does not print, so they were removed under `scripts.md`'s own rule to
quote the script rather than the prose.

### B: `adversarial-reviewer`

Five rules were retyped verbatim in every review prompt across both sessions: write no file, quote every
finding, your own knowledge is not evidence, say when you cannot verify, findings list with no preamble.
An agent definition is the only place that makes them free.

**Stricter than `vault-auditor`: no `write` and no `shell`.** The missing shell is the point rather than
an oversight — a reviewer that can run commands starts counting, and counting belongs in a script. The
prompt says so and names `Test-DeckHygiene.ps1` as the owner of card form. It carries the finding format
and forced verdict from the external skill rather than inventing a second format, and it carries both
lenses.

### C, D, E: where the two failures were written down

The external `review-adversarially` skill is the documented home for the method and
`documentation-standard.md` forbids copying its content here, so it gained two entries in
`how-reviews-fail.md` — *Conformance reported as review* and *Scope checked, source not*. **Reading it
first changed the plan**: the skill states that it runs where it cannot spawn a second reviewer, which is
why this vault needs an agent rather than a second copy of the method. The folder is outside git and
outside Drive's version history, so the file was backed up to `%TEMP%` and only appended to.

`lessons-learned.md` took the two entries with the vault-specific detail, which is the home
`documentation-standard.md` assigns for *"a check passed and the thing it was meant to protect was broken
anyway"*. The first is the direct correction to the entry immediately above it, which five days earlier
added the rule to hand reviewers the authoritative rules verbatim: that rule buys accuracy and spends
curiosity. `documentation-standard.md` now carries the counterweight — **give exactly one reviewer the
premise instead of the rules** — and the plan for this change was itself reviewed that way, with the
premise agent returning the sharper of the two verdicts.

### Verified

`Test-DeckHygiene.ps1 -SelfTest` — all 9 checks fire, all 10 controls hold. Default scope clean at 257
cards. `Test-ScriptHygiene.ps1` clean, 18 files and 91 checks, which covers the pure-ASCII, LF, header
and `scripts.md`-agreement rules for the edited script; verified independently as 0 non-ASCII bytes and 0
CR. `Test-DocHygiene.ps1` clean, and it is the only thing that checks `.kiro/`, where most of this change
lives. `Vault-Audit.ps1` clean at `notesInScope=520`. `markdownlint-cli2` 543 files, 0 issues. The agent
JSON parses, declares neither `write` nor `shell`, and its prompt file resolves.

### One doc I nearly corrected and should not have

A `6>` capture of `Test-DocHygiene.ps1` came back empty while piping gave full output, which looked like
`traps.md` **T23** misclassifying it. Checked the source before touching the trap: it uses `Write-Host`
17 times, so T23's classification is right. The fault was my own wrapper — `6>` on a **child**
`powershell -File` call captures nothing, and T23 already recommends the sidestep I had ignored. Recorded
here because `documentation-standard.md` warns about exactly this: the record was right and I was
confident.

## F95. An outside review found a duplicate F-number, a self-test whose heading contradicted three of its own controls, and a false claim in the handoff that commissioned it

**Date:** 2026-10-05
**Status:** Closed

**What prompted it.** F93 added an `adversarial-reviewer` agent and a `cueMismatch` gate. The author
then asked for a handoff prompt so an agent outside this repo could review that work and report on the
agent workflow generally. The prompt was written here, reviewed by two adversarial subagents, revised
once, and handed over. The outside agent returned six findings. Three were checkable against source and
all three were real; one was already fixed by the time it was read; two were argument rather than fact.
This entry records what was repaired.

### Finding 1 - F90 was used by two entries

**Measured:** 95 `F<n>.` headings in the backlog, **91 distinct numbers**. Four numbers appeared twice.
Three of those are deliberate — `F11-old.`, `F25-old.` and `F29-old.` are superseded-cross-reference
stubs, and they do not match the pattern the audit uses, which requires a literal `.` after the digits.
The fourth was real:

| Line | Heading | Commit | Time | Cited by |
|---|---|---|---|---|
| 4440 | F90. This session's learnings folded into the agent docs... | `6dce572` | 15:07 | 1 document |
| 4523 | F90. Four of the six gaps F89 reported closed from the course book | `018e61f` | 15:11 | 3 documents |

Two sessions ran in parallel on 2026-10-02 and both claimed F90, four minutes apart. The pair sat in
the file for three days. The consequence is not cosmetic: `F91` contains the sentence *"F89's and F90's
gaps were gaps in the source"*, and only one of the two F90s is about gaps, so the reference could not
be resolved without reading both.

**Repaired** by renumbering the entry with **one** inbound citation to **F94** and repointing that
citation, leaving the three-citation entry untouched. F94 therefore sits out of sequence in the file,
and carries a paragraph saying why.

**Also measured, and deliberately not repaired:** `F33` and `F34` do not exist, and nothing in the
repository references them. A gap is harmless — no cross-reference can be ambiguous — so making it a
finding would add permanent noise to a check, which is how a check earns a false positive and then gets
switched off.

### The gate that was missing

`staleFRange` has existed since 2026-09-27 and **cannot see this defect by construction**: it compares
the *highest* F-number against the ranges other docs quote, and a duplicate does not move the highest.
So the number was wrong in a way the only F-number check was blind to.

`duplicateFNumber` added to `Vault-Audit.ps1`, using the same heading pattern as `staleFRange` so the
three intentional `-old.` stubs stay uncounted. `Test-VaultAudit.ps1` plants a second `F6.` heading plus
an `F5-old.` stub that must **not** be counted: **45 assertions, 0 failed**, up from 44.

Adding F94 then made three documents stale at `F1-F96` — `README.md`, `product.md` and the backlog's own
frontmatter — which `staleFRange` reported immediately. Both checks now read `F1-F96`.

### Finding 2 - the self-test's heading contradicted three of its own controls

`Test-DeckHygiene.ps1 -SelfTest` printed `negative controls - each must report nothing:` above ten rows,
of which **three must be non-zero by design**: a mid-sentence `(8)` that must not exempt a long list, the
probe asserting the last-`(N)` control sits inside the row window, and a wrong count on an `(8)`-exempt
card. One of those printed the word `FIRES` under a heading saying nothing may be reported, while
`RESULT` said *"all 10 controls hold"*.

The logic was correct — each control carries its own expectation and increments `$missing` — so this was
a reporting defect, not a measurement defect. It is recorded because the risk is concrete and specific:
a future reader "corrects" a must-fire control into a must-be-silent one and reinstates exactly the
defect F93 closed. That is not hypothetical here; F93's own negative control was wrong in the opposite
direction, keyed on a card the check never reached, and reported `HOLDS` whether the code worked or not.

Each row now carries its expectation and every control reports `HOLDS` when it meets it:

```text
  controls - each must match the expectation shown:
    mid-sentence (8) not exempt    1  expect >0  HOLDS
    last-(N) control can fail      3  expect 2-4 HOLDS
    (8) card with wrong count      1  expect >0  HOLDS
```

Still **9 checks, 10 controls, exit 0**. `scripts.md`'s description of the switch was wrong in the same
way and was corrected with it.

### Finding 3 - the handoff repeated a claim this agent had flagged for verification and shipped anyway

The handoff's open-disagreement section states that *"HI1031 chapter 9 has no flashcard for the
hypermedia part of exam question 2"*. **It has one.** `HI1031 Begrepp - Kap 09 Web services.md` carries
`Vilken roll har hypermedia (HATEOAS) i REST?`, added in **F86**, and the chapter 9 exam-answer note
mentions hypermedia sixteen times.

The claim was inherited from a premise-lens reviewer whose objection rested on a stale paragraph in
`current-state.md`. That part is recorded in `.kiro/lessons-learned.md` under the 2026-10-05 entry, and
`current-state.md` was corrected the same day. **What belongs here is the second failure:** this agent's
own pre-handoff task list contained the item *"verify the ch. 9 hypermedia claim before shipping it —
F86 added a hypermedia card, so the objection may be stale"*. The handoff shipped with the claim intact.
Two adversarial reviews of the handoff did not catch it either, because both were briefed to check the
prompt and neither was briefed to re-verify a claim the prompt attributed to someone else.

So a known-doubtful claim survived its author's own doubt, two reviews, and delivery. The outside agent
caught it on first contact with the file.

### Finding 4 - true when written, already fixed when read

The outside agent reported that `HEAD` carried a stale `current-state.md` naming `236bf1f` and saying
`NOT COMMITTED`. True at `3823dec`; fixed in `80346a9`, committed at 11:11 while the review was running.
The agent detected the file changing under it — disk mtime 11:09:03 against its own 11:08 read — and
said so rather than reporting the stale text as current. Verified after: `HEAD` now holds *"nothing in
flight"*, no `236bf1f`, and the hypermedia correction.

### Two findings taken as argument, not repaired

**The reviewer has `read`/`grep`/`glob` and no `shell`, and the agent argued this is a mistake** on the
grounds that F93's best finding — a negative control proven dead by running a correct and a broken
variant — required execution, and that its own two sharpest findings here came from running
`-SelfTest` and from `git status`. It also noted that a reader-only reviewer cannot detect that it is
reviewing a moving target, which this vault documents as normal. The counter-argument in F93 stands as
stated — a reviewer that can run commands starts counting — and the author's call is recorded as open.

**The two-hunters evidence**, already qualified in the handoff itself, the agent rejected outright:
agreement between identically briefed reviewers carries little information, because the brief decides
what is looked at. `review-adversarially`'s `how-reviews-fail.md` says the same under *One lens assumed
thorough*. Treat the redundancy conclusion as unproven.

### A gap found while verifying the figure, not reported by anyone

Correcting `README.md`'s claim that the harness plants *"one deliberate violation per check"* required
counting the checks. The count disagreed with the file, and the disagreement was real:
**`tagIndexBadFilter` was a bucket `Vault-Audit.ps1` can fill with no assertion anywhere proving it
fires.** It reports a `userIgnoreFilters` entry that will not compile as a regex - the failure mode that
hid a dead `Obsidian Plugins/` filter for months - so it is not a check worth leaving unproven.

Covered by planting one unparseable filter in the fixture, which does double duty: the regex fails to
compile so `tagIndexBadFilter` fires, and `Filer/` ends up unexcluded either way so
`tagIndexNotExcluded` keeps firing. **46 assertions, 0 failed**, and every bucket the audit can emit now
has one.

**The first count was also wrong, and in the way this vault keeps recording.** The pattern used to
enumerate the check names was `'([a-zA-Z]+)'`, which silently skips `noH1` and `multipleH1` because
they contain digits. It returned 30, that figure went into `README.md`, and it was caught only by
cross-checking against the audit's own bucket names. A measurement whose definition differs from the
thing measured is the same defect F93 recorded against a row-counting regex three days earlier.

### Verification

| Gate | Result |
|---|---|
| `Test-VaultAudit.ps1` | **45 assertions, 0 failed** — `duplicateFNumber` fires on a planted duplicate, ignores the `-old.` stub |
| `Vault-Audit.ps1` | `RESULT: clean`, `notesInScope=520`, `duplicateFNumber` and `staleFRange` both silent |
| `Test-DeckHygiene.ps1 -SelfTest` | 9 checks fire, 10 controls hold, exit 0 |
| `Test-ScriptHygiene.ps1` | clean, 18 files, 91 checks |
| `Test-DocHygiene.ps1` | clean |
| `markdownlint-cli2` | 543 files, 0 issues |

**No flashcard was touched**, so no `Get-SRIntegrity.ps1` baseline was needed.

## F96. The reviewer agent split in two, because one tool grant cannot serve two lenses

**Date:** 2026-10-05
**Status:** Closed

**What prompted it.** F95 recorded two findings from an outside review that were taken as argument
rather than repaired: that the reviewer agent's missing `shell` was a mistake, and that two
identically briefed fabrication hunters agreeing proves little. The author put both back to the
reviewing agent, which rejected the framing of the first and strengthened the second. Both of its
positions survived checking, and this entry is the result.

### The shell question was a false choice, and the fix is a split

F93's reasoning was *"a reviewer that can run commands starts counting"*, and counting is owned by the
scripts. The counter-evidence is that **reproduction is not counting**, and that four findings in four
days each required execution:

| Finding | What it needed |
|---|---|
| F93's dead negative control | running a correct and a deliberately broken variant of the same card |
| F95's self-test heading | running `-SelfTest` and reading three rows against the heading above them |
| A false finding **avoided** | `git status` against `git show HEAD:`, which revealed the file changed mid-review |
| F95's wrong README figure | cross-checking a count against the audit's own bucket names |

The fourth is this agent's own: a check-name count written with `'([a-zA-Z]+)'` silently skipped `noH1`
and `multipleH1`, returned 30 against a true 32, and reached `README.md` before a cross-check caught it.
None of the four was counting in the sense F93's rule forbids.

**So the grant was wrong because one agent was serving two lenses.** Split:

- **`conformance-reviewer.json`** — `read`/`grep`/`glob`/`shell`, with `allowedCommands` whitelisted to
  this repo's own `Test-*` and `Get-*` scripts, read-only `git`, and the linter. `denyByDefault` is set.
  It has **no `write`**, which is what makes the whitelist hold: it cannot author a probe script, so it
  can only re-run a measurement this repository already owns and defines. **The prohibition became
  mechanical instead of instructed** — the old rule 5 asked the agent to police itself.
- **`premise-reviewer.json`** — `read`/`grep`/`glob` and nothing else. Here F93's concern is correct and
  binding: an agent that can run a gate drifts into checking conformance, which is the one job this lens
  exists not to do.

`Get-SRIntegrity.ps1` is whitelisted **only with `-Compare`**. Bare or `-Save` would let a reviewer
redate the shared baseline another session is measuring against, which is T22 and has already happened.
`Format-*.ps1` is absent entirely, because both of those write.

The pattern is not new here: `vault-auditor.json` and `flashcard-author.json` already use
`allowedCommands` the same way, the latter with `denyByDefault` as well. The three `shell` hooks both
existing agents carry — `block-destructive.sh`, `protect-sr-data.sh`, `block-secrets.sh` — are carried
by the conformance reviewer too.

**One prompt, two agents.** `adversarial-reviewer-prompt.md` was renamed `reviewer-prompt.md`, since it
is no longer any one agent's, and it now states that **the tool grant tells a reviewer which lens it
is**: shell means conformance, no shell means premise. That avoids duplicating the output format and the
severity scale into two files, which `documentation-standard.md` would call a drift risk. The welcome
message of the old agent asked the operator which lens was wanted; an agent that has to ask can be
given the wrong answer, or none.

`adversarial-reviewer.json` was deleted. It existed for one day.

### Two hunters: the conclusion is not unproven, it is refuted

F95 called the redundancy conclusion unproven. **The record is stronger than that, and the evidence is
from this week.** The hypermedia claim in F95's finding 3 survived **two** adversarial reviews of the
handoff, and the diagnosis written in F95 says why: *"both were briefed to check the prompt and neither
to re-verify a claim it attributed to someone else."* Identically briefed reviewers, a shared blind
spot, and a real defect delivered to the author. That is evidence against the conclusion rather than an
absence of evidence for it.

**Checked, and F93 does not make the claim.** F93's only sentence on this is *"Two fabrication hunters
later cleared 81 cards with zero findings, with quotes"*, which is true and draws no inference. The
redundancy conclusion lived in the handoff prompt and in this agent's reasoning, never in the committed
record, so no backlog entry needed correcting. This is recorded because the opposite was assumed for a
day: the correction belonged in a transcript, not in the standard.

**The decisive test, if the question is ever worth settling:** run two hunters with **different**
briefs — one that enumerates what the source contains and diffs it against what was produced, one that
tests each claim in the artifact against the source it cites. Zero from *those* two means something.
Zero from two copies of the same brief means the brief was looked at twice.

### One new entry in the external skill, and deliberately only one

`review-adversarially/references/how-reviews-fail.md` gained **Attributed claim inherited as fact**:
an artifact reports a claim as someone else's, and every later reader treats the attribution as proof
that somebody already checked it. The mechanism is distinct from *Scope checked, source not*, which is
about a brief that excluded part of the source; here the brief was fine and the **attribution** was
doing the work a citation should do. Thirteen entries now, backed up to `%TEMP%` first and appended
only.

**The `[a-zA-Z]+` miscount was deliberately not written up**, on the outside agent's argument: it is a
further instance of a class the record already owns, it was caught by a cross-check that is already
standing practice, and the same review had just argued that this repository is described faster than it
is pruned. It is recorded above as evidence and nowhere else. A fourth instance of a known class is not
a new lesson.

### Verification

| Gate | Result |
|---|---|
| Agent JSON | all four under `.kiro/agents/` parse; both reviewers report `write=False`; conformance `shell=True`, premise `shell=False`; every `prompt` path resolves |
| Dead references | 0 files name `adversarial-reviewer.json`, `-prompt.md` or `.*` outside the historical F93 and F95 entries |
| `Vault-Audit.ps1` | `RESULT: clean`, `notesInScope=520` |
| `Test-VaultAudit.ps1` | 46 assertions, 0 failed |
| `Test-DocHygiene.ps1` | clean on the second run; the first reported `corruption` at two lines — see below |
| `markdownlint-cli2` | 543 files, 0 issues |
| External skill | 13 entries, the twelve prior ones byte-intact, backup at `%TEMP%` |

**`Test-DocHygiene.ps1` earned itself here.** Its first run reported `corruption ... adjacent dashes or
mojibake at L69, L70` in `current-state.md`. The cause was this session's own script: a `.ps1` written
with a literal em dash, which PowerShell 5.1 reads as ANSI, so the character reached the file as
`\u00E2\u20AC\u201D`. That is **T1**, which `traps.md` has documented since the beginning and which this
agent had read. No new trap entry is warranted - the trap was right, the gate caught it in seconds, and
the repair was two character substitutions built from code points. It is recorded only because a
verification table claiming "clean" should say when it was not clean first. The same scan found the
signature nowhere else under `.kiro/`.

## F97. HI1032: in-sample readiness claims corrected, Del B widened from the examiner's own lectures

**Date:** 2026-10-15
**Status:** Closed

**What prompted it.** While drilling, the author asked whether practising only questions from the four
past exams would hold on a new one. Both HI1032 theory notes told him, in a table cell, that for the
1-point pools "Korten räcker", and the Del B note quoted a deck mapping of 14, 16, 17 and 21 points per
exam. Both figures were measured against the same four exams the material was built from, so they were
100 % by construction. The reasoning is in `.kiro/lessons-learned.md` under *material built from four
exams was graded against the same four exams*.

### The honest measure, and what it changed

Each exam treated as the unknown one, prepared from the other three, counted per topic and question
type: **Del A 0-2 new points of 22, Del B 6-12**, which leaves at worst **10** prepared Del B points
against the 9 needed. Of Del B's 21 new sub-questions, at least 14 appear on the examiner's own lecture
slides F4-F7, and about 10 of the 36 new points were predictable from the course's recommended
exercises (Huffman, Base64, SNMP PDU directions). The exams are drawn from the lectures, not from
earlier exams.

### What was done

- **Both theory notes** (`HI1032 Tentasvar - Del A/Del B`): "Korten räcker" removed, the in-sample
  tables labelled as such, the held-out table added to Del B, Del A given the held-out figure and the
  caveat that it counts topics rather than individual facts. NETCONF moved off the skip list - F4 covers
  it on two slides as SNMP's successor.
- **Del B note, 651 -> 800 lines**: a new section built on the examiner's own summary slide (F6 p.41)
  and a `📍 Från föreläsningen - aldrig tentat` block in every topic section, each fact cited to lecture
  and PDF page. Two own conclusions are marked as such (FTP's firewall problem and passive mode).
- **Del B deck, 61 -> 71 cards** (10 new: 4 `::`, 1 `;;`, 5 `||`), chosen from 25 candidates after a
  premise review cut the target from ~15 to ~10. **Del A deck, 48 -> 49** (persistence timer, F2).
- **Two marker-bearing cards reworded, meaning kept**: Del A `Taho` -> `Tahoe`; Del B's Trap card gained
  "utan att ha blivit tillfrågad", because the new Response card made the old cue ambiguous - both go
  from agent to manager.
- Deck intros and descriptions rewritten to drop the in-sample claim. The Del B note's frontmatter, which
  had been rewritten to list form at 17:47, was repaired with `Format-FrontmatterTags.ps1 -Filter`.
- The four lecture PDFs F4-F7 were copied from the KTH Drive tree into `Filer/Canvas/` (SHA-256
  identical) and converted to Markdown by a separate agent working in `AI-optimerad Markdown/` only.

### How it was verified

`Get-SRIntegrity.ps1` against own baselines (`-BaselinePath`, T22): Del B `cards 61 -> 71`, Del A
`cards 48 -> 49`, one named file each, `markers placed on cards` 1819 before and after, and exactly two
moved markers, both the deliberate rewordings. `Test-DeckHygiene.ps1 -All`: no findings for either deck.
Lint 545 files, 0 issues. All 25 candidate cards fact-checked against the converted lectures and exercise
solutions by a reviewer agent, no errors; a second review after implementation found the Trap ambiguity
and one fact it could not locate (below). "Korten räcker" absent, confirmed by two differently shaped
searches.

### Found along the way

- **The PNG line was dropped by the conversion.** F5 slide 12 says *"PNG images compressed by a
  combination of 2) and 3)"* in the PDF text layer; `Forelasning05-Multimedia.md` does not contain it.
  The post-implementation reviewer therefore reported the note's claim as unsourced. The claim is right;
  the converted file is incomplete. Read the text layer before calling a lecture fact absent.
- **`conformance-reviewer` was cancelled by the idle deadline three times out of three** (twice on
  2026-10-13, once tonight), each after an hour without visible progress. The same brief given to
  `kiro_default` without shell completed each time. Not diagnosed; until it is, give post-implementation
  reviews to `kiro_default` and run the gates yourself.
- **`marker_single.exe` in the pdf2md repo is broken** since the repo moved from `C:\pdf2md` to
  `C:\dev\pdf2md`: its launcher embeds the old interpreter path and exits silently. The venv's Python
  works; the conversion agent was given the entry-point workaround.
- **Not this work, recorded so the next session does not take it for drift:** after 20:48 `nosr` was
  removed from HI1031's chapter 6 and 9 concept decks, and between 19:36 and 20:50 sixteen more HE1033
  `Begrepp/` notes joined `listStyleTags` (17 in all) - the signature of tags edited in Obsidian's UI.
  `nosr` is the author's; neither was touched.

## F98. HI1031: Snabbsvar rewritten as a spoken-answer manuscript for the oral exam

**Date:** 2026-10-17
**Status:** Closed

**What prompted it.** The author will cram `HI1031 Tentafrågor - Snabbsvar.md` the day before the oral
exam and asked for it to become "i princip ett manus för hur jag ska svara på varenda tentafråga": as
short as possible, simple language, every fact correct, splitting a question preferred, and "frågeformuleringen
ska stanna som den är exakt skriven så att jag känner igen det". The old fronts were paraphrased (ch1 Q3
had lost "enligt boken", the XML question had become two re-worded cards).

### Decisions, all his

- **Front = the official question verbatim** from `Filer/Canvas/Tentor/Tentafrågor HI1031 ...md`, plus
  `— Del X av Y: <ämne> (N)` when split. Three mechanical exceptions: sub-numbers (3.1, 5.2) dropped,
  ch11's heading-only question 5 gets no card, ch6 Q5's bullet list joined on one line.
- **Only Snabbsvar changes.** This ends the two-copy contract from F88/F92: the ten
  `Tentafrågor och Svar - Kap NN` notes keep their cards and schedules, and the two are no longer synced.
  The manuscript must not contradict them.
- **Chapter 11 first as a sample, approved.** The size of the other nine was left to the agent and its
  reviewers ("det är okej att de är korta, men tänk på vad jag behöver egentligen veta inför tentan").
- **Errors found in the answer notes are ignored**, at his instruction (three in ch11: a dropped
  "generally", "fungerar" for "may be effective", and SHA-1's "predecessors" dropped).

### What was done

- **Snabbsvar: 81 cards / 247 rows -> 91 cards / 273 rows, 520 -> 592 lines**, all `||`, 2-4 rows,
  bold label per row, first row of Del 1 answers the question. Ch2's two `::` cards became `||`.
  Per chapter: 1: 7, 2: 5, 4: 9, 5: 8, 6: 11, 9: 9, 10: 8, 11: 18, 16: 9, 17: 7. Intro, `description`
  and `updated` rewritten; tags and `nosr` untouched.
- **Size rule** (plan, *Storleksregeln*, premise-reviewed): Muntligt svar is a ceiling; a tradeoff only
  when the question word asks for one; a single-ask question gets one card of 2-3 rows.
- Plan: `.kiro/reports/hi1031-snabbsvar-manus-plan-2026-10-17.md`, reviewed by `premise-reviewer` and a
  `kiro_default` fact reviewer, both GO WITH CHANGES, both applied.

### How it was verified

- **Facts:** each chapter drafted by its own `kiro_default` agent from the answer note's Muntligt svar
  and re-checked against the book, with a source map per row; then one independent fact reviewer per
  chapter (read and grep only). Ch11's review found the cipher-suite gap (figure 11.18 is empty in the
  markdown and was read from the PDF, page index 529). The final round over the other nine found eight
  hedge or causality errors in chapters 1, 2, 9 and 10 (e.g. "generally consists of" 7603, "largely due
  to" 8306, "a degree of resistance" 8463, "often bypasses" 684); each quote was confirmed in the book
  before the fix.
- **Form:** a one-off `%TEMP%\front-check.ps1` compares every front with the official list character
  for character, `(N)` with rows, and Del sequences. Negative control: four planted defects, six
  findings. On the written file: all ten chapters, 0 issues.
- **Gates:** `Get-SRIntegrity.ps1 -Compare` against own baselines: only Snabbsvar changed, 81 -> 88 ->
  91 cards, `markers placed on cards` 1838 throughout. `Test-DeckHygiene.ps1 -All`: no Snabbsvar line
  (`-SelfTest` passes). Lint 545 files, 0 issues. Damage scan: LF, no BOM, no blank-line runs, no
  orphaned separator, no merged lines.

### Found along the way

- **An agent's premise was wrong twice in one plan.** The plan said the note's "kopierar bitmönstret"
  was unsourced; it is line 9424. And a review agent's line numbers were off by two in three places of
  the first source map. Search before cutting, and re-derive every line number handed over.
- **Eight phone-sync conflict copies** (`* (conflict 2026-10-17-14-04-13).md`) of HI1031 notes removed;
  only `<!--SR:` lines differed and the base files held the newer reviews. Backup
  `%TEMP%\conflict-removed-20261017-161141\`.
- **Contradiction check at his request: none.** Ch11's deck card *Hur ger kryptering sekretess?* says
  "rätt nyckel" without "mottagarens publika"; he chose to leave it. The manuscript states the pair.
- **Not this work:** between 18:40 and 20:16 `nosr` was removed in Obsidian's UI from the chapter 4 and
  5 concept decks and the chapter 4, 5 and 9 answer notes (`cards excluded by nosr` 380 -> 300), which
  put those five notes in `listStyleTags` (27 in all). Every HI1031 deck and answer note is now active;
  only Snabbsvar carries `nosr`. Neither was touched.

## F99. HI1032: theory and decks rebuilt from the teacher's lectures, organised by topic with exam likelihood

**Date:** 2026-10-19
**Status:** Closed

**What prompted it.** The author said the HI1032 material was too focused on the four past exams and on
point strategy — he called `HI1032 Tentasvar - Del A` "helt kass" for copying by hand. He wanted the
material rebuilt from the examiner's own lectures, concept-first, organised by topic, with a judged
likelihood that each topic appears on the exam he will sit. The exam date is unknown; he said to ignore
it and that there are no Summering slides.

### His instructions, binding

- Concept-first like HI1031's answer notes, **no points, pools or exam strategy** in the text.
- Everyday Swedish, technical terms kept.
- Both theory files rebuilt from scratch; existing cards may be reworded or deleted freely, markers or
  not; Möjlig-level topics get cards but very few.
- Speed first — use subagents in parallel.

### What was done

- **Sources:** the seven lecture PDFs F1-F7 read both as slide images and as PDF text layers (pypdf to
  `%TEMP%`), plus the recommended exercise solutions (four `CHAPTER_09..12.docx`). A per-topic exam
  frequency table was built by script from the sub-question inventory in `HI1032 Tentaanalys - AI-kontext`
  section 3, so the likelihood input is measured, not guessed.
- **Drafting:** seven lecture agents in parallel, each with its own fact-reviewer looping on findings;
  all seven reached GODKÄND. Each wrote concept-first theory sections, cards, and a source map.
- **Likelihood levels**, one per topic header: **Säker** (tested in >=3 of 4 exams), **Trolig**
  (1-2 of 4, or untested with >=2 lecture signals), **Möjlig** (untested, <=1 signal), **Osannolik**
  (course admin, demos, product names, anything the exam hands out — no theory or cards). Frequency
  beats category, so tested command/product topics (FTP commands, "name a congestion algorithm") stay
  high.
- **Assembly:** theory `HI1032 Tentasvar - Del A` (33 topics, 550 lines) from F1-F3 and `Del B`
  (52 topics, 486 lines) from F4-F7; decks `HI1032 Tentaplugg - Del A` (67 cards) and `Del B`
  (100 cards), each topic carrying its level. New note
  `HI1032 Föreläsningskarta - Ämnen och tentasannolikhet` maps every topic to its level with the
  evidence beside it.

### How it was verified

- **SR:** `Get-SRIntegrity.ps1` against own baseline (`%TEMP%\sr-baseline-hi1032-1019.json`). Only the two
  decks changed — Del A `cards 49 -> 67, markers 49 -> 0`, Del B `71 -> 100, 71 -> 0`. The 120 removed
  markers are fully accounted for by the two authorised rewrites, and no other file lost a card or marker.
  The new cards carry no markers by design; the author rebuilds history as he drills.
- **Shape:** `Test-DeckHygiene.ps1 -All` found no card-form issue in either deck — the only HI1032 line is
  a benign `reversedCards` note on the one `;;` card.
- **Facts:** every lecture drafted and independently reviewed against the slide images and the PDF text
  layer. F5's dropped PNG line (F97) was restored from the text layer.
- Lint 546 files, 0 issues. Audit clean of agent-caused findings: the four files first tripped
  `malformedDescription` (a `[[wikilink]]` in the description) and `staleFRange` (the token `F1-F7` in
  prose read as a backlog-range claim); both fixed by dropping the wikilink and rewording the lecture
  ranges. Only the pre-existing `listStyleTags` 27 remains (17 HE1033, 10 HI1031 — none from this work).

### Found along the way

- **The held-out calibration was nearly reported as a fabricated figure.** A first draft of the map note
  claimed "22 of 22 points in Säker+Trolig" per exam, computed by hand, not by script — the same
  in-sample trap F97 and `lessons-learned.md` warn about. It was replaced with the checkable claim: every
  tested sub-question in all four exams belongs to a topic the lectures cover, and all but one fell in
  Säker or Trolig. No point counts the material's own four exams could inflate.
- **A `.ps1` with Swedish intro strings failed to parse** (T1) until the strings were moved to a
  UTF-8 data file read with explicit UTF-8 encoding.
- The one `;;` card ("Kumulativ ACK") is a deliberate two-way card, not a defect.

## F100. HI1032: the two theory notes shortened

**Date:** 2026-10-19
**Status:** Closed

**What prompted it.** Right after the F99 rebuild the author said the two theory notes were too long and
wanted them shorter and more focused. He copies the theory by hand, so density helps. His rules: cut as
much as possible without losing what matters; Möjlig-level sections to one line each; **do not shorten the
worked examples** (ACK-rule walk-throughs, RTO steps, cwnd-graph reading, Huffman, JPEG quantisation,
Quoted-Printable, Base64, HTTP/SMTP/DNS walk-throughs) because those are about understanding and may stay
long; both files.

**What was done.** Two shortener agents in parallel, one per file, each with its own adversarial reviewer
that diffed the shortened draft against the original for lost facts, invented content and damaged
examples. Del A `550 -> 321` lines (words `7097 -> 5837`, -18 %); Del B `486 -> 460` lines (words
`8700 -> 6353`, -27 %; Del B's lines were already long-wrapped, so the word count is the real cut). Cut:
opening framing, "Så kan du tänka" analogies, restated points, example lists trimmed to one or two; the
nine (Del B) and three (Del A) Möjlig sections to one sentence each.

**How it was verified.** Both reviewers GODKÄND — Del B after one loop that restored five facts the first
pass cut too hard (SNMP's GetBulkRequest header, Paketering's audio-vs-video highlight, isokron ström's
"undvika trafikstockning", SMI's compound-types rule, and the worked example's "sex datagram" result). The
write script held tags unchanged, H2 count unchanged (33 and 52), and refused if a card separator appeared
in the theory. Worked examples confirmed intact by grep: ACK 701-800 → 901; RTO 6 s → 4,5 s → 4,74 s with
α = 1/8, β = 1/4; Path MTU/MSS steps; Huffman A=0000…E=1; JPEG round(M/Qk); Base64 → z I E 5; the HTTP,
SMTP-phase and DNS walk-throughs. Lint 546 files, 0 issues; damage scan clean (LF, no BOM, no blank-line
runs, no duplicate lines); audit clean of agent findings (only the pre-existing `listStyleTags` 27).
Backups in `%TEMP%\shorten-backup-20261019-182347`.

## F101. Math written as LaTeX across HI1031/HI1032, with an audit check so it cannot drift back

**Date:** 2026-10-20
**Status:** Closed

**What prompted it.** The author said the recent HI1031/HI1032 math "looked ugly" and asked whether it
should all be LaTeX. Two plain-text forms were the cause: caret powers (`2^32`) render as a literal
caret, and underscore identifiers (`RTT_M`, `RTT_S`, `RTT_D`) pair their underscores into Markdown
*italics*, turning the RTO/EWMA formulas into soup. The vault already uses `$…$`/`$$…$$` in ~80 notes
(ME1003, HH1802, HI1029, HF1012) published through the same KaTeX-on-by-default Quartz site, so LaTeX
was both the fix and the established house style; Unicode could not even express a subscript `d`.

**What was done.** Converted the genuine math to LaTeX, matching the vault convention: inline `$…$` for
symbols and short formulas, a `$$…$$` display block only for `RTO = RTT_S + 4·RTT_D` in theory prose,
`\text{}` around every multi-letter name (so KaTeX does not render `RTT` as an italic product), and the
Swedish decimal comma as `{,}`. HI1031: six exponents `2³²`/`2¹²⁸` → `$2^{32}$`/`$2^{128}$` (Kap 10,
Begrepp Kap 10, Kap 11, Snabbsvar). HI1032: the RTO/RTT block in theory Del A and the copied Svaga-ämnen
file, cwnd equations, JPEG `round()`, BER, DCT `T⁻¹=Tᵀ`, three deck cards (inline only) and the
Föreläsningskarta line. Also fixed one pre-existing case the new check surfaced: HI1032 Labb 1's
window-scale card (`2^16 × 2^14 = 2^30 < 2^32`).

**The guard, so another agent cannot repeat it.** Added `rawMathNotLatex` to `Vault-Audit.ps1`: on the
code-and-math-blanked prose it flags a caret power (`\d\^\d`) or an underscore identifier
(`[A-Za-z]{2,}_[A-Z0-9]` word boundary) left outside `$…$`. Patterns are narrow to avoid false
positives (no snake_case, no URLs — those live in code spans), and the check is scoped to authored study
material, skipping raw `Föreläsningar/` class notes where the author's in-class shorthand is his own.
`Test-VaultAudit.ps1` plants one violating note and asserts it fires: **47 assertions, 0 failed**. The
convention is documented in `Meta/Vault Standard.md` §4 ("Math and formulas").

**How it was verified.** The plan was reviewed by both lenses (premise GO — LaTeX is the right tool for a
copy-by-hand author and Unicode cannot do subscript `d`; conformance found three must-fixes, all folded
in: exponents were still Unicode, flashcards must use inline `$` only, `-Save` own baseline before
`-Compare`). A custom check confirmed 0 bare `RTT_`, 0 odd unescaped `$` (ignoring code spans), 0
misplaced `$$` blocks, 0 leftover Unicode exponents across the nine files. Lint 547/0, audit clean,
self-test 47/47, `Test-DeckHygiene -All` only pre-existing legacy notes, and `Get-SRIntegrity -Compare`
against an own baseline: counts, per-file counts, deck scope and marker placement all match — no card or
marker was moved or lost by the deck-card edits. Nothing committed. Plan:
`.kiro/reports/hi103x-latex-math-plan-2026-10-20.md`.

## F102. HI1032: three Extra decks with 147 new cards from the theory notes

**Date:** 2026-10-20
**Status:** Closed

**What prompted it.** The author said he learns best from flashcards and wants more of them. He asked
for an audit of the two HI1032 theory notes for material that suits a card but has none. He set the
"as few cards as possible" rule (`product.md`, write-flashcards rule 15) aside for this task without
changing it: "glöm reglen för tillfället, men ändra inte på den heller". He then asked for one file per
likelihood group, with everything double-checked adversarially.

**Audit.** Nine `kiro_default` auditors ran in parallel, one per contiguous theory range (three in
Del A, six in Del B). Each split every paragraph into atomic facts and checked each fact against both
Tentaplugg decks. Nine verifiers then tried to prove that each candidate already had a card, and looked
for facts the auditors had missed. None of the candidates had a card.

That left 146 suitable facts, after removing six duplicates across groups. The duplicates arose because
the theory covers some topics twice: the TCP flags, TIME-WAIT, TCP's three kinds of control, SACK options
and MX priority. About a hundred facts were judged unsuitable. These were framing or repetition, worked
examples (they belong in Räkna själv), example numbers and RFC numbers, and material printed on the
exam.

**Cards.** Nine drafters wrote the cards from the verified lists. The theory was the source, and the
proposed question was only a lead. Each drafter was paired with a reviewer that looped on
`VERDICT: ÄNDRINGAR KRÄVS`. A1 looped twice: once for an own conclusion ("0–65535") that was not marked,
and once for a term ("black hole") that is not in the theory.

A guarded script routed each level-2 section by the level in its heading into three new decks:

- `HI1032 Tentaplugg - Extra Säker`, 57 cards
- `HI1032 Tentaplugg - Extra Trolig`, 81 cards
- `HI1032 Tentaplugg - Extra Möjlig`, 9 cards

Cards built on an own conclusion end with *(egen slutsats)*.

Three final reviewers, one per assembled file, then found two problems, both fixed:

- **A factual error.** An ACK card said a *third* segment forces an immediate ACK. The theory says the
  second.
- **A duplicate across groups.** Two groups had each written a "why four segments" termination card.

They also noted one overlap that does not block: ASN.1 has its own card, and is also a row in the
SNMP four-parts card.

**How it was verified.**

- **Card shape:** `Test-DeckHygiene -All` was run against an isolated root that held only the three
  files. It reported `decksInScope=3`, `cardsInScope=147`, 0 markers, clean.
- **Lint:** 550 files, 0 issues. One bare-URL MD034 was fixed by backticking `www.kth.se`.
- **Audit:** clean.
- **Review data:** `Get-SRIntegrity -Compare` against an own baseline showed per-file changes only in
  the three new files (0 → 9, 57 and 81 cards) and `activeCards` +147. No marker was added, lost or
  moved anywhere, and the `nosr` scope is unchanged.

The new decks are not counted in the Svaga ämnen ranking, because `%TEMP%\hi1032-weak.ps1` reads only
the two main decks. Nothing has been committed.

## F103. HI1032: a reading file for the topics whose cards are still unlearned

**Date:** 2026-10-20
**Status:** Closed

**What prompted it.** The author had drilled every new HI1032 card at least once but had not read the
theory notes. He asked for the topics he does not know, ranked from what the review markers show, and
for one file collecting those topics' theory sections. His definition, given after a first proposal: a
card is unlearned only if it has **no** `<!--SR:-->` marker at all, because every card he has passed is
scheduled for the next day or later. Topics are ranked by the share of unlearned cards, worst first.

**What was done.**

- **Measurement.** A script counted cards per topic (the topic is the deck's level-2 heading) in the two
  Tentaplugg decks, and how many of them had no marker. The script was
  `%TEMP%\hi1032-weak.ps1`, which is not durable. Its card model is a `::` or `;;` line, or a line
  that is exactly `||` or `??`. A card counts as marked if an `<!--SR:` line follows it before the next
  card or heading.
- **The file.** `HI1032 Tentasvar - Svaga ämnen.md` (with `nosr`) was built from that ranking. The
  ranked topics' sections were copied verbatim from the two theory notes by `%TEMP%\svaga-build.ps1`,
  which is also not durable.
- **First run, 2026-10-20 00:47.** 49 of 167 cards were unmarked, across 38 weak topics and 45 strong
  ones.
- **Rebuild, 2026-10-20 14:03.** The author asked for a rebuild in the same file. After more review only
  4 cards were unmarked: Paketering, Ljudkompression, µ-law/A-law and MPEG, all in Del B.
- **Räkna själv.** On his request, a fixed **Räkna själv** section was added. It lists the ten worked
  examples to practise by hand. Re-running the build script overwrites it, so put it back by hand.

**How it was verified.**

- An adversarial reviewer recounted both runs independently. The first run checked out as markers
  51 + 67 = 118 and 167 − 118 = 49. The rebuild checked out as 67 + 96 = 163 and 167 − 163 = 4. Each
  run returned VERDICT OK.
- Lint was clean, and so was the audit.
- `Get-SRIntegrity -Compare` against an own baseline showed no marker moved. The only per-file changes
  were his own phone reviews arriving through Drive.

**The trap it hit.** Joining the copied sections with a blank line gave 38 MD012 double blanks,
because each section already ended in a newline. The fix was to trim each section's trailing whitespace
before joining.

## F104. HI1031: a keyword deck for the oral exam

**Date:** 2026-10-22
**Status:** Closed

**What prompted it.** The author wanted a second oral-exam file alongside Snabbsvar. It is focused on
the questions and holds only flashcards, but each answer is just the **keywords** that trigger the full
answer. It has **one card per question**, not per sub-part. He lifted the four-rows-per-card rule for
this file and allowed list cards.

**What was done.** `HI1031 Tentafrågor - Nyckelord.md` (with `nosr`) has 52 cards in chapter order:

- 51 are `||` cards, with one keyword row per part.
- Each question line is the exam question verbatim.
- Snabbsvar's "Del X av Y" cards were merged into one card per question.
- The keywords were distilled from Snabbsvar, which is already reviewed against the book, and
  `(egen slutsats)` was kept wherever the source has it.

The parallel distill-and-review pipeline failed three times on `MODEL_TEMPORARILY_UNAVAILABLE`. A failed
stage aborts the whole batch, and nothing it wrote survives. The agent then did the distillation and
the review itself.

He then asked that the depth gaps the oral-exam audit had found in Snabbsvar not be carried over (that
audit is in `.kiro/reports/parked-findings-2026-10-22.md`). The audit had found **no factual errors**,
only seven medium gaps where a concept was named but not explained. Each of the seven got a trigger
keyword, grounded in the book passage the audit confirmed:

- Middleware and Virtualisering: the end-to-end argument
- Mobil agent: the security threat in both directions
- RMI: the binder and RMIregistry
- Optimistic: the read set and write set compared at validation
- Dirty reads: what a cascading abort is
- Hierarchical vs flat 2PC: what a provisional commit is, and how it differs from prepared

The low gaps were not applied. Snabbsvar itself was left unchanged, because he had declined deepening
it.

**How it was verified.**

- A question comparison that collapses Snabbsvar's Del cards found 52 base questions in both files:
  none missing, none extra and no duplicates. The only difference was one trailing full stop.
- `Test-DeckHygiene -All` was run against an isolated root holding only this file. It reported 52 cards
  and clean, after two fixes: a `::` card with no highlight became a list card, and a `(3)` cue over two
  rows became `(2)`.
- Lint gave 551 files and 0 issues.

**What this exposed.**

- **Trap T21's shape.** A coverage script first reported "39 of 49" questions covered, because a
  normalisation regex failed to strip an em-dash " — Del" suffix. Each Del part then counted as a
  separate missing question. A measurement that disagrees with the obvious picture is a broken
  measurement until proven otherwise.
- **Frontmatter form.** The file ended up in list form (`form=list` on 2026-10-22), not the inline form
  the agent wrote, presumably after an edit in Obsidian's UI. This is the problem the in-flight
  tag-convention task removes.

## F105. Tags in YAML list form: the convention flipped, and a script that converts the vault

**Date:** 2026-10-24
**Status:** Closed. The convention is flipped and the vault is converted; the author asked the agent to
run it, and it ran at 13:49 the same day. The one file it excluded on purpose, CM1000's `_index.md`,
was converted to list form by hand before its first commit, the same day (F106).

### Why

Obsidian's Properties panel rewrites `tags:` into YAML list form whenever a note's tags are edited in the
app. With an inline standard (`tags: [a, b]`), every such edit became a `listStyleTags` deviation, and
the pre-push hook refused the push. That happened six times, and each time an agent ran
`Format-FrontmatterTags.ps1` to force the files back. On 2026-10-22 the author chose alternative 3:
make the app's form the standard, convert the vault with a new script, and leave the old script
untouched. He runs `-Apply` against the real vault himself. The agent may only dry-run there, and must
prove the script on a copy.

### What changed

- **`Meta/Vault Standard.md` §3.** The rule, the example and the `_index` line now use list form. §3
  also states that the form is checked **by the audit only**. Dataview reads both forms into the same
  `file.tags`, so `Atlas/Vault Health Report.md` cannot have a query for this rule (add-a-convention
  step 4).
- **`Vault-Audit.ps1`.**
  - `listStyleTags` is replaced by `inlineStyleTags`. Inline tags are still *read*, so a note that has
    not been converted keeps its vocabulary checks.
  - The list reader is rewritten. The old `(?ms)^tags:...\S.*` let `.*` run across line ends, so any
    later list-valued key in the frontmatter had its items read as tags. `aliases`, which Obsidian also
    writes as a list, is one such key. The new `ListTags` reads line by line, stops at the first line
    that is not a list item, trims CR and strips quotes.
- **`Test-VaultAudit.ps1`.**
  - Every fixture is in list form except the planted `c-inlinetags.md`.
  - A negative control was added: `Aliasbegrepp.md` has an `aliases:` list after its tags, and must
    stay clean.
  - Two assertions were added. `missingKTHtag` must be exactly 3, which proves tags are read in LF
    list, CRLF list and inline form. `inlineStyleTags` must be exactly 1.
  - It now has 49 assertions, all passing.
- **`Get-NoteStructureCensus.ps1`** reads list form, using the same reader.
- **Templates.**
  - **The five dynamic templates** now write a bare `tags:` line followed by one list line per tag,
    indented two spaces. A comma in the subject prompt still yields two tags, as the inline form did.
  - CM1008 Meeting and Annotator are rewritten as literal lists.
- **The new script, `Convert-TagsToList.ps1`.**
  - **Scope.** It runs over the audit's scope plus every `_index.md`. Its scope check is a verbatim copy
    of the audit's.
  - **What it changes.** Only the tags line.
  - **Before each write.** It proves three things:
    - the slices rebuild the original;
    - the decoding re-encodes to the same bytes;
    - an independent list reader returns the same values in the same order, and the frontmatter closes
      N lines lower.
  - **After each write.** It reads the file back. On a failure it puts the original bytes back.
  - **Skips.** It skips and lists, rather than guessing:
    - values YAML would need quoted
    - `tags: []`
    - text after `]`
    - two tags keys
    - mixed line endings or a lone CR
    - a fence that is not exactly `---`
    - invalid UTF-8
    - a symbolic link or junction in the path
  - **`-Apply`.**
    - It refuses to run while Obsidian is running with this folder registered as a vault.
    - It backs up every file to `%USERPROFILE%\KTHObsidian-backups\`, outside `%TEMP%` and outside Drive,
      with a manifest.
    - It prints a ready `-RestoreFrom` line.
  - **`-ExcludePath <substrings>`** (added 2026-10-24) drops any path containing one of the substrings,
    case-insensitive, so a folder another agent is editing is left completely alone. Empty by default.
    It was added because a second agent was converting the CM1000 PDFs; see *The concurrent agent* below.
- **`Format-FrontmatterTags.ps1` is untouched**, on his instruction. `scripts.md` now marks it superseded
  and says not to run it. If it is run, the flipped audit shows the result at once.
- **Docs updated:**
  - `scripts.md`: a new table row, the "three writing scripts" count, and the "which one to reach for"
    entry
  - `README.md`: the stale figure "33 checks / 46 assertions" is now 34 / 49, and "två som skriver" is
    now "tre"
  - `llms.txt`
  - this file's *Already verified uniform* row

### How it was verified

None of this touched the real vault, apart from the dry run.

- **Plan review, two lenses.**
  - Premise (`premise-reviewer`): GO WITH CHANGES. Its findings were about concurrent writers (two
    devices, Drive, FolderSync), a backup that was not durable, and a handover he could not follow alone.
  - Conformance (`kiro_default`, read and grep only): CHANGES REQUIRED. Its findings were the F-number,
    the Health Report, the "two writing scripts" count, Standard line ~364, harness fixtures left in the
    inline form, T1 and T2, and the parser bleed.
  - All of them were folded into the plan, `.kiro/reports/tags-to-list-plan-2026-10-22.md`, which has a
    table of findings and actions.
- **Synthetic fixture.** 33 cases (12 convert, 11 skipped, 2 already list, 2 without tags,
  1 excalidraw, 5 out of scope), plus a junction pointing out of the vault. 87 of 87 checks pass:
  - exact expected bytes for LF, CRLF, BOM and Swedish values;
  - every other file byte-identical;
  - backup and manifest correct;
  - a second `-Apply` converts 0;
  - a read-only file fails safely as "file unchanged";
  - the guards refuse a used backup folder, a backup inside the vault, and a restore into another root;
  - a restore is byte-exact.

  `Test-Reparse` was unit-tested: a file reached through a junction gives True, and a plain file gives
  False. A file symlink could not be created, because that needs admin rights here, so that branch is
  untested.
- **Mutation test of the audit and its harness.** Five broken readers were tried: the old bleeding
  regex, no CR trim, inline values not read, list reported as inline, and inline not flagged. Every
  one made `Test-VaultAudit.ps1` fail.
- **Templates.** Each template's expression was evaluated in node exactly as written, and the
  frontmatter was parsed with js-yaml 5.4.3: 47 of 47 checks pass.
- **A full copy of the vault in `%TEMP%`.**
  - **The copy.** `robocopy /CREATE` built the tree with zero-length files, so links and folders
    resolve. Then 1088 text files were copied with their real bytes. All 731 `.md` files were checked
    byte-identical to the vault.
  - **Before.** The flipped audit gave `notesInScope=528` with only `inlineStyleTags 515`, the same as
    the real vault.
  - **`-Apply`.** 537 converted (515 notes and 22 `_index.md`), 13 already in list form, 0 skipped,
    0 failed; 46 of the converted files carry `nosr`.
  - **After.**
    - `Get-SRIntegrity -Compare` against its own baseline (T22): `RESULT: clean`, with `nosr` notes
      59 → 59.
    - The audit: `RESULT: clean`.
    - The census: identical, with `notesInScope 528` equal to the audit's.
    - `Get-TagInventory`: 3225 lines identical.
    - The SHA-256 of every `.md`: exactly the 537 manifest files changed, and nothing was added.
    - js-yaml: all 537 have deep-equal frontmatter and a byte-identical body, with the exact
      two-space list block, and 28 CRLF files kept CRLF.
    - Lint: 550 files, 0 issues.
    - A second `-Apply` converted 0.
    - `-RestoreFrom` restored 537 files, after which every `.md` hash equalled the pre-apply copy.
- **Dry run against the real vault.** 537 / 13 / 0 skipped, identical to the copy. Afterwards, all 731
  real `.md` files were byte-identical to the pre-run snapshot.
- **Script review (`kiro_default`, read only).** VERDICT OK with four LOW findings:
  - The mutation harness mislabelled one killed mutant. Fixed.
  - A backup path over 260 characters would fail safely. The longest is 232, measured.
  - The untouched-proof differed on a file edited by hand. It was re-run, and 0 now differ.
  - Symbolic links. A guard was added.

**What went wrong on the way.** The first full-copy rebuild silently ran on a half-deleted copy. The
`%TEMP%` root is 29 characters longer than the vault's, so a Filer PDF passed 260 characters there, and
PowerShell 5.1's `Remove-Item` failed half-way through. The job's error was discarded. The result file
from the previous run was still on disk and showed perfect numbers. The next measurement, 83 of 731
notes, exposed it. See `lessons-learned.md`, 2026-10-24.

**The run against the real vault, 2026-10-24 13:49.** The author asked the agent to run it and commit,
lifting the earlier "dont run the script yourself". Pre-flight: Obsidian closed (0 processes), nothing
staged, a SHA-256 snapshot of all 732 `.md` files taken first.

`Convert-TagsToList.ps1 -ExcludePath CM1000,SF1686 -Apply` reported
`convert=536 alreadyList=13 noTags=0 excalidraw=0 skipped=0 failed=0`, with 46 of the converted files
carrying `nosr`.

Verified immediately after:

- `Get-SRIntegrity -Compare` against an own baseline: `RESULT: clean`. `nosr` 59, cards excluded by
  `nosr` 445, `raw_srComments` 1974/2061 — unchanged.
- `Vault-Audit`: `RESULT: clean`, `notesInScope=528`.
- Lint 550 / 0. `Test-DeckHygiene`: clean, 256 cards and 256 markers.
- The hash diff: exactly **536** changed, 0 added, and the changed set equals the backup manifest file
  for file. **0** changed under CM1000 or SF1686, and CM1000's `_index.md` is still inline, so the other
  agent's file was not touched.

**The plan's prediction of `inlineStyleTags 1` was wrong, and the audit is fully clean.** The audit's
`InScope` excludes every `_index.md`, so the one unconverted `_index.md` is invisible to it. Converting
that file later is cosmetic.

**The incident: 536 backups were written into the author's employer-synced OneDrive.** The invocation
splatted `-ExcludePath @('CM1000','SF1686')` into two arguments, so `SF1686` bound positionally to
`-BackupDir` as a relative path, which .NET resolved against the process working directory (T7):
`C:\Users\ekasalm\OneDrive - Ericsson\Documents\SF1686`. The vault was converted correctly — only the
backup location was wrong, and the exclusion silently received `CM1000` alone, which was harmless only
because SF1686 has no `.md` files in scope. The folder was moved to
`%USERPROFILE%\KTHObsidian-backups\tags-to-list-2026-10-24-135010` with all 537 files intact and its
manifest root line unchanged, and the script now **refuses a relative `-BackupDir`** (tested both ways).
Full forensics in `lessons-learned.md`, 2026-10-24.

**What remained.** CM1000's `_index.md`, converted to list form by hand before its first commit
(F106). Nothing else.

### The concurrent agent (2026-10-24)

A second agent was converting the CM1000 PDFs and moved the course from `2025 Höst` to `2026 Höst`. Its
work is entirely under `CM1000` and `SF1686` paths: one untracked new `_index.md`, the deleted old
`_index` files, and ~95 PDFs (PDFs are out of the script's scope anyway). It also added its own plan at
`.kiro/reports/cm1000-pdf-till-md-plan-2026-10-24.md` and its own section to `current-state.md` while
this work was in progress. The only file that would otherwise overlap is CM1000's new `_index.md`, which
the script would rewrite to list form.

`-ExcludePath CM1000,SF1686` removes that overlap, so this run and its commit are independent of the
other agent's timing. Verified the same day: the fixture test grew an exclusion case and passes;
`Test-Reparse` was unit-tested (a junction gives True, a plain file False); and the real run converted
536, touched no CM1000/SF1686 path, and left CM1000's `_index.md` inline and unmodified.

## F106. CM1000 moved to 2026 Höst, its course files kept out of git, and its 95 PDFs planned for conversion

**Date:** 2026-10-24
**Status:** Closed (conversion done 2026-10-25). The plan was approved 2026-10-24 14:09; the conversion
ran in four batches and finished 2026-10-25 15:04. All 95 PDFs are converted, verified and deployed to
both trees, with an `_INDEX.md` per tree and `related:` links between every problem sheet and its
solution (see *The conversion so far* below).

### What was wrong

- The author had moved the course from `2025 Höst` to `2026 Höst` and deleted the old folder, but
  nothing in the vault followed: the new folder had no `_index.md`, `llms.txt` listed CM1000 under
  2025 Höst, and the 2026 MOC did not list it.
- His copy put 86 of the 95 PDFs directly in `Filer/` and `Filer/Gamla Tentor/`. Only
  `Filer/Litteraturlista/`, `Filer/Canvas/` and `Filer/Webbsidor/` are gitignored, so the next
  `git add .` would have published 86 third-party PDFs. Measured with
  `git status --porcelain --ignored -uall`: 87 untracked, 9 ignored.

### What was done

- The 86 PDFs moved into `Filer/Canvas/Kursinformation/` (3) and `Filer/Canvas/Gamla Tentor/HT2019–
  HT2025/` (83), the layout HI1032 uses. 95 PDFs and 10 102 319 bytes before and after the move;
  afterwards 1 file untracked (the index) and 95 ignored.
- `_index.md` written from the course-index template with the KursPM's facts (8,0 hp, TEN1 5,0 +
  RED1 3,0, period 2), tags in list form. F105's run had excluded CM1000 on purpose, so that file was
  converted by hand, value for value.
- `llms.txt` and `Atlas/2026 MOC.md` list CM1000 under 2026 Höst. `Meta/Vault Standard.md` §4 names
  CM1000 among the courses with a `Filer/Canvas/` folder, and its stale description of book
  conversions as `.opt.md` / `.ai.md` now says plain `.md`, which is what HI1031 and HI1032 have.
- The conversion plan: `.kiro/reports/cm1000-pdf-till-md-plan-2026-10-24.md`, reviewed by a premise, a
  conformance and a technical lens and revised (its §10). The author approved it with one change: a
  copy of every converted file also goes to the raw tree outside the vault.

### What the measurement found

- **The text layer of all 94 TeX-produced PDFs is silently wrong**, in nine ways an AI reading it
  cannot see: `L¨osningar` with not one precomposed å/ä/ö, `x2` for x², `X` for ∑, `R` for ℝ. A
  repair per font fixes 45 374 accents, 9 183 super- and subscripts and 911 blackboard-bold letters,
  among others, and leaves 3 characters unexplained (plan §1). pdftext, the engine marker uses, gave
  169 split accents and 0 å/ä/ö on the pilot's three pages, so marker is not used.
- **A pilot converted one file end to end** (HT2021 `ks3_sol.pdf`, 3 pages). The verifier found 8
  fractions the transcribing subagent had silently restyled and had then listed under its own
  deviations as harmless; the page image showed they were not. Hence the rule: the transcriber never
  classifies its own differences.
- **The technical review found a blocker in the verifier**: it compares multisets, so it cannot see
  order, and `1 - 2\sqrt{d} + d` written as `1 + 2\sqrt{d} - d` passes. The plan answers it with a
  second reading of every formula, symbol by symbol, from a generated checklist.

### Mistakes made on the way

- **A filtered audit output was reported to the author as fact.** It was filtered with
  `-match 'RESULT'`, which is case-insensitive (T3), so three filenames beginning `Resultat…` were
  reported as the vault's only deviations. The real deviation was `inlineStyleTags 515`, F105's
  pending conversion. Corrected to the author in the same session.
- **A copy silently copied nothing.** `Copy-Item -LiteralPath '<dir>\*'` does not expand the wildcard;
  it copied none of the pilot's 13 files and raised no error. Only a file count, 7 where 20 were
  expected, showed it. Reproduced in isolation on 2026-10-25 and added to `traps.md` as T25.
- **The pdf2md docs and the knowledge base still name `C:\pdf2md`**, but the repository is now
  `C:\dev\pdf2md`, and its marker launcher fails after the move: `marker_single.exe --help` exits 1
  with no output. Reported, not repaired here.

### Verified

Before the handover to the committing agent, 2026-10-24 14:23: `Vault-Audit` `RESULT: clean`
(`notesInScope=528`); `Test-VaultAudit` 49 assertions, 0 failed; lint 550 files, 0 issues;
`Test-DocHygiene` clean. `git status` lists 1 new file in the course folder, its `_index.md`, and 95
ignored files under CM1000. The backlog's 63 new lines arrived LF in a CRLF file and were converted
back, text unchanged (5 814 CRLF, 0 lone LF).

### The conversion so far (2026-10-25 13:24, figures from `C:\dev\pdf2md\out\CM1000\logs\`)

- **All 95 PDFs** are converted and deployed to `Filer/Litteraturlista/` + `Filer/Canvas/AI-optimerad
  Markdown/` and to the raw tree `G:\My Drive\KTH\2026 Höst\CM1000 Diskret Matematik\AI-optimerad
  Markdown\`. The 95 deliverables are md5-identical across the two trees (only each tree's own
  `_INDEX.md` differs, by design — the chapter links take a different relative path per layout). 524
  image links, **0 broken**; every file has frontmatter, a `## Avvikelser` section and one
  `<!-- sida N -->` per page in order (checked across all 95 in both trees); problem numbering is
  sequential in every exam spot-checked. `git status` lists none of them: all gitignored.
- **`_INDEX.md` per tree** with the nine-area matrix against every sitting and the true identity of the
  misleadingly-named files (e.g. HT2021 `tentamen_sol` = omtentamen april 2022, `Tentamen_sol(1)` =
  tentamen januari 2022, HT2025 `omtentamen_sol` = the april-2026 omtentamen *solutions* despite the
  misleading stem, `answer_key: true`).
  **`related:` frontmatter** links each of 29 problem↔solution pairs both ways in both trees, paired by
  `exam_period` and the measured drawing overlap, never by name alone.
- **The method, the tools and every lesson are in pdf2md**, where the next conversion will look:
  `C:\dev\pdf2md\docs\RUNBOOK_TEX_MATH_BATCH.md`, tools in `prep\cm1000\`, run record
  `out\CM1000\RUNLOG.md` (the 2026-10-25 15:04 entry covers batch 4), log `CONVERSION_LOG.md` §55.
- **What the checks found across the corpus:** the second reader gave FIX verdicts almost all for
  swapped signs the order-blind token verifier cannot see; SOURCE verdicts kept printed source errors
  and listed them in each file's `## Avvikelser`; ORACLE verdicts recorded text-layer artifacts.
  Batch 4 alone: 43 FIX / 44 SOURCE / 52 ORACLE / 359 accepted residuals (each read individually — all
  text-layer/tokenisation artifacts, none a Markdown error) / 25 figure-reader corrections / 0 UNSURE.
  Planted canary errors across the run: all caught. Disputed figures (graph structure, label, count)
  were read from the crop by the main agent, not settled by choosing a reader — on kap7 p4 and 4-69
  that caught a reader who was wrong.
- **Four silent tool bugs found and fixed while finishing** (logged in RUNLOG 2026-10-25 15:04): a
  UTF-8 BOM dropped checklist item 1 in the verdicts gate (T9; fixed to `utf-8-sig`); a crop-name regex
  truncated a filename containing `(1)` in both the merge and the link checker (fixed to match to the
  extension); and the gate's no-crop-difference match needed the verbatim `only in A` token the brief
  did not emit.
- **Lessons recorded for the vault:** `lessons-learned.md` 2026-10-24 and 2026-10-25 (four entries on
  order-blind checks, a reader explaining away its own diff, two readers both wrong, and unmeasured
  figures), and `traps.md` T25 (`Copy-Item -LiteralPath` with a wildcard copies nothing, reproduced).

## F107. The session's failures turned into rules, and two scripts that refuse a misbound argument

**Date:** 2026-10-25
**Status:** Closed.

### Why

F105's conversion worked, but the session around it produced four failures that no document predicted,
and one of them wrote 536 personal study files into the author's employer-synced OneDrive. The author
asked for the lessons to be recorded and, where possible, enforced rather than merely written down:
"my goal is to always continue optimizing the workflow so we never stagnate and always learn and get
better."

The plan was reviewed by two lenses before implementation, and both rejected the first draft. The
premise lens (`premise-reviewer`) returned GO WITH CHANGES; the conformance lens (`kiro_default`,
read and grep only) returned CHANGES REQUIRED. What they changed is recorded under *The review* below,
because the corrections are the useful part.

### What changed

**`traps.md`**

- **T2 extended** with the case that failed a staging attempt on 2026-10-24: `git status --porcelain -z`
  returned `Hårdvara` as `H├Ñrdvara`, and `git add --pathspec-from-file` exited 128 with
  `did not match any files`. The fix recorded is both halves - wrap every path-returning git call in
  `[Console]::OutputEncoding`, and hand paths back with `--pathspec-from-file` plus
  `--pathspec-file-nul` - plus a round-trip assertion: refuse the batch if any path matches
  `[\u2500-\u257F\uFFFD]`, because a correctly decoded path here never contains one.
- **New T26**: an array passed to `powershell -File` arrives as N arguments, and the surplus binds to
  the first parameter that still has a free position. `-ExcludePath @('CM1000','SF1686')` gave
  `-ExcludePath` only `CM1000`, and `SF1686` bound to `-BackupDir` as a relative path, which .NET
  resolved against the process working directory (T7). It printed
  `SUMMARY convert=536 ... skipped=0 failed=0` and exited 0, so it met the file's silent-failure
  criterion. The header count went from twenty-five to twenty-six in the same edit.

**`lessons-learned.md`** - a figure derived from one scope was asserted about another. The plan
predicted the audit would report `inlineStyleTags 1` after the run; it reported clean, because the
converter's scope is the audit's plus every `_index.md` while the audit's `InScope` excludes every
`_index.md`. The prediction had already been copied into four documents. Same family as the in-sample
coverage entry and the F68 `notesInScope` drift: the arithmetic was right and the population was wrong.

**`conventions.md` §6, new** - what to do when a second agent is working in this vault, which the
premise lens identified as the root cause of half the session's near-misses and the biggest gap in the
documentation. Seven rules: an own `-BaselinePath` per agent (T22), confine yourself to named paths and
`-ExcludePath` theirs, stage by explicit list and never `git add -A` (F91), assert nothing of theirs is
staged before committing, re-read `git status` immediately before staging, commit a shared file whole
and say so in the message, and do not assume they are finished.

**`Meta/Vault Standard.md` §7, new subsection** - dropping a finished course is two steps, the notes
and then the folder itself. Stopping after the first leaves something that still looks like a course:
an emptied `SF1686 Flervariabelanalys` produced `courseMissingIndex 1` and `courseMissingFolder 4`.
Only the switch-less audit sees it, because `-ContentOnly` skips exactly those two checks (T5), so the
pre-push hook and CI stay green.

**`environment.md`** - the Quartz repo's local path (`C:\dev\KTHObsidianQuartz`, branch `v5`), and a
new fact: **a deletion can be undone by Drive's sync.** That SF1686 folder was deleted, the audit
confirmed clean, and eighteen minutes later it was back - empty, with its original creation timestamp,
so Drive had re-created it from its server copy. A second deletion held for the rest of the session.
Git cannot warn about this, because git stores no empty directory.

**`current-state.md`** - the SR-settings paragraph asserted `flashcardTags` was `#HI1031, #HI1032`.
Measured from `data.json`, the live value is `#HI1031` alone, so HI1032's four decks are outside the
review scope entirely. The paragraph now points at the file as the source instead of carrying a copy of
the value. **The setting was not changed**: the review scope is the author's, and it was reported to
him.

**The two writing scripts now refuse a stray positional argument.** `Convert-TagsToList.ps1` and
`Format-NoteWrapping.ps1` give `-Root` an explicit `Position` and add a `ValueFromRemainingArguments`
sink that exits 2. `Format-FrontmatterTags.ps1` is excluded, being superseded and kept untouched on the
author's instruction. `scripts.md` rule 3 now requires both halves of this of any new writing script,
and both table rows document the new exit code.

### How it was verified

**The parameter-binding fix was designed on measurement, not belief.** Three param-block shapes were
built under `%TEMP%` and invoked exactly as the incident was:

| Shape | Result |
|---|---|
| every parameter implicitly positional, as before | `BackupDir=[SF1686]`, `ExcludePath=[CM1000]`, exit 0 - reproduces the incident |
| a `ValueFromRemainingArguments` sink added, parameters otherwise unchanged | identical - **the sink alone is inert** |
| `Position = 0` on one parameter plus the sink | `REFUSED surplus=[SF1686]`, exit 9 |

So an explicit `Position` on one parameter makes the rest name-only, and only then can a sink catch the
surplus. Both halves are required, which is what T26 now says.

**On the real scripts:** the exact incident invocation now exits **2** with
`unexpected argument(s): SF1686` and leaves the note untouched; a bare stray positional is refused on
both scripts; the correct named invocation still converts; and `Format-NoteWrapping`'s own
refusal-without-scope (exit 1) and `-All` dry run (exit 0) are unaffected. No positional caller
existed to break - every documented invocation uses named parameters, and neither the pre-push hook nor
CI invokes either script.

**Gates:** `Convert-TagsToList`'s fixture **90 of 90 pass**; `Test-ScriptHygiene` clean over 19 files
and 97 checks; `Test-DocHygiene` clean, with 17 lines captured, which is itself the proof the
information stream was read rather than silently dropped (T23); lint **550 files, 0 issues**, run with
the glob **unquoted** through `cmd /c` and the `Linting: N` line asserted non-zero, because a quoted
glob there lints zero files and reads clean (T11); and `Vault-Audit.ps1` with **no switches**, so the
two checks `-ContentOnly` skips were actually exercised.

### The review, and what it caught

Both lenses were given the draft; neither was given the other's findings.

- **The trap count was wrong.** The draft said the file held twenty-four entries and numbered the new
  trap T25. It holds twenty-five, and T25 already exists (`Copy-Item -LiteralPath`). Verified
  independently before accepting: 25 headings, T1-T25, no gaps. The new entry is T26.
- **The proposed guard did nothing.** The draft added a remaining-arguments sink and claimed it would
  have prevented the incident. The conformance lens worked out from the param block that the stray
  value reaches `-BackupDir` before any sink sees it. The measurement above confirmed it, and produced
  the shape that does work.
- **The evidence for a new script was false.** The draft proposed `New-CommitPlan.ps1` on the grounds
  it had been "useful twice". It had never existed; the *need* arose twice, in one session. It also
  would not have caught any of this session's failures. **Deferred**, with the need recorded here so a
  second genuine recurrence promotes it, per `scripts.md` rule 6. The working version stays in `%TEMP%`.
- **Two items were duplicates.** A proposed entry on empty course folders restated T5, and one on
  result-file hygiene was already in `lessons-learned.md`. The first was trimmed to the procedure only;
  the second was dropped rather than dilute the six rules for adding a script.
- **The draft was purely additive**, and both lenses objected: every one of these files is loaded into
  every session, so growth is paid for in speed. The result adds **one** trap entry, folds one finding
  into an existing entry, and drops two planned items.
- **The premise lens reordered the priorities.** It verified `flashcardTags` itself and pointed out that
  of everything proposed, exactly one item affects the author's studying rather than the next agent
  session. That item leads the handover.

## F108. The CM1000 finishing session's lessons recorded, and the tools that let them happen fixed

**Date:** 2026-10-25
**Status:** Closed.

### Why

The author asked that everything learned while finishing CM1000 (F106) be recorded in this vault and
in `C:\dev\pdf2md`, and that the scripts in both be improved, "so that we continually optimize our
workflow and learn from our mistakes". Plan: `.kiro/reports/session-lessons-plan-2026-10-25.md`.

### The review

Three lenses in parallel, all GO WITH CHANGES. **Premise:** the noise filter must be proven not to
hide a real missing label; md5, not `collisions=0`, is the proof that no delivered file changed.
**Conformance:** the plan's claim that the empty `SF1686` folder was gone (15:50) was false by the
time it was read — Drive had re-created it at 17:32, `environment.md`'s trap a second time — so the
planned edits to `current-state.md` and `reentry.md` were dropped; pdf2md lessons belong in pdf2md, not
in this vault's `lessons-learned.md`; no commit id in `reentry.md`. **Technical:** after changing the
comparer, every unit's comparison must be re-run and every batch re-gated, since a stricter gate can
fail finished units.

### What changed in pdf2md (`prep\cm1000\`, `docs\`, `.kiro\steering\`)

- **One copy of each fragile rule** in `cm1000_paths.py`: `read_text` (BOM-tolerant) and `IMG_LINK_RE`
  (an image link read to its extension). The link regex had been copied into four scripts and cut
  `Tentamen_sol(1)__p5_fig1.png` in each; verify and checklist still carried the bug.
- **`cm1000-figcompare.py` stops reporting its own noise**: about 30 of about 40 figure differences
  decided by hand were five spellings of "no label", a comma inside `{1, 2}`, and unfenced blocks.
  New `cm1000-figtest.py` (7 cases, three of them plants that must still fire). **The fix exposed a
  real difference the noise had hidden** (kap7 p18, Dijkstra labels); read from the crop, A was right.
- **`cm1000-unitgate.py` closes three holes**: BOM-tolerant reads, crop names matched on boundaries,
  one decision line per no-crop difference. New `cm1000-gatetest.py` (8 cases). The first version
  failed 2-47's valid lines and only a re-gate of all four batches showed it.
- **`related:` moved into the work tree.** It had been written straight into both deployed trees, so
  `deploy dry` reported 116 collisions and the next merge would have stripped the links. Now
  `cm1000-related.py` writes them from `cm1000-pairs.json`, and `cm1000-merge.py` calls it.
- **Pipeline scripts instead of `%TEMP%` ones:** `cm1000-index.py` (identity keyed by relative path, fails on an unused key), `cm1000-finalcheck.py`, `cm1000-treecmp.py`, `cm1000-snapshot.py`. Also: `cm1000-acceptscan.py` now names the file holding its full list (it showed 1 of 102 unmatched lines and never said where the rest were); `cm1000-progress.py` re-run, after a `>` redirect had replaced its own report with a traceback; the three Kiro knowledge bases for pdf2md re-indexed from `C:\dev\pdf2md\`.
- **Docs:** runbook §7 (the finishing order), §8, §9, §10 items 10-15, §11 (padded crops and a crop
  for every drawing, to build before the next course); `prep\cm1000\README.md`; `CONVERSION_LOG.md`
  §56; `comms\STATUS.md`; the briefs (one spelling for "no label", `etiketter:` only for printed text,
  decision lines begin with the verbatim difference); pdf2md `environment.md` and `conversion-method.md`.

### What changed in this vault

- **`traps.md` T27**: captured shell output stops at the first non-ASCII character, silently.
  Reproduced in isolation; six false "found nothing" reads in one session. The footer listed it among
  failures that throw, which is how it kept being misread. 27 traps.
- **`Test-DocHygiene.ps1`**: a sixth check, `mixedEol` (CRLF and lone LF in one file — a uniform CRLF
  file stays a note, since every fresh clone is CRLF); and the blank-line count, which was blind in
  CRLF files, now sees them. Normalising `lessons-learned.md` to LF surfaced five old runs.
- **`lessons-learned.md`** four entries (T27 filed in the wrong category; normalising to a majority
  that drifted back; a plan acting on a state that had changed; the subagent summary is not the
  evidence). `environment.md` points at T27; `scripts.md`'s row for `Test-DocHygiene.ps1`.

### Verified

- pdf2md: `cm1000-selftest.py` 21/21, `cm1000-figtest.py` 7/7, `cm1000-gatetest.py` 8/8; gates for
  all four batches `failing_lines=0` (79 units); merge 95 OK, 0 CHECK; `deploy dry` `to_write=0
  collisions=0` (was 116); `cm1000-index.py dry` unchanged for both trees; links 524, 0 broken;
  finalcheck 95 per tree; treecmp 95 identical pairs; **md5 snapshot of the 686 delivered files
  before and after: `changed=0 missing=0 added=0`.**
- Vault: `Test-DocHygiene.ps1` clean, `Test-ScriptHygiene.ps1` clean; line endings rewritten in three
  `.kiro` files only after a backup to `%USERPROFILE%\KTHObsidian-backups\eol-normalise-2026-10-25\`,
  with a text-identical check.

## F109. CM1000's exam files restructured by exam type, vault only, names fixed from content

**Date:** 2026-10-25
**Status:** Closed.

### Why

The author will upload the CM1000 exam `.md` files to NotebookLM and wanted them grouped by exam, not
year, with the term in each filename and every wrong name corrected against the file's own content.
Plan `.kiro/reports/cm1000-restructure-plan-2026-10-25.md`, reviewed by three lenses. Vault only; the
raw tree outside the vault was left alone on his instruction.

### What was done

- **83 `.md` + 83 `.pdf`** moved from `Filer/Canvas/.../Gamla Tentor/HT20xx/` and
  `Filer/Canvas/Gamla Tentor/HT20xx/` into exam-type folders: `KS1` 11, `KS2` 11, `KS3` 10, `KS4` 8,
  `Fx1` 11, `Fx2` 10, `Tentor` 21 (all tentor/omtentor + the one hemtentamen), `Komplettering` 1.
- **Renamed** `<term> <exam>[ <month>][ - Lösningar]`, e.g. `HT2021 KS1.md` / `HT2021 KS1 - Lösningar.md`;
  the `.pdf` takes the same stem as its `.md`. Month only in `Tentor`, on both members of a pair.
- **Identity read from each file's content**, never its old name. `answer_key: true` decides the
  Lösningar flag (`doc_type` is wrongly `exam` on three files); the printed title/period decides the
  exam label, and a solution's Tentor label/month is synced to its paired problem file via `related:`.
  Names corrected: HT2021 `tentamen_sol` = April 2022 omtentamen **solutions** (not a tentamen); HT2021
  `fx1_sol` = an Fx1 **solution** (title said "UPPGIFTER"); HT2025 `omtentamen_sol` = April 2026
  omtentamen **solutions** (`answer_key: true`; the stem reads like a problem file but is not).
- **Frontmatter rewritten** in each `.md`: `source_pdf` (new stem), `source_subfolder` (trailing
  `HT20xx` → the type folder, keeping each file's `Canvas/` prefix where present), and every `related:`
  wikilink re-pointed to its pair's new stem. MD bodies untouched.
- `cm1000-index.py` re-pointed to the new vault layout (year read from the filename; the "Egentligen"
  column is now just the period, since the names are self-describing) and re-run — vault `_INDEX.md`
  regenerated, 95 documents. `cm1000-deploy.py` now **refuses to deploy CM1000 to the vault** (exit 2,
  `--allow-vault` to force), because a deploy would recreate the old `HT20xx` names beside the new ones.

### A bug the dry run caught

The first map keyed the `.md`→`.pdf` pairing on the PDF basename alone, and `ks1_sol.pdf` exists in
many years, so several MDs were paired with a **different year's** PDF (HT2019 `ks1_sol.md` ↔ HT2025
`ks1_sol.pdf`). Caught in the dry-run output before any file moved; fixed by keying on `(year,
basename)`. 0 cross-year pairings after.

### Two findings the independent audit caught after the move — both fixed

- **The same ambiguous-basename bug survived in the `related:` rewrite.** `apply` keyed old→new stem on
  basename alone, so 33 of 58 `related:` links pointed at the **wrong year** (HT2021 KS1 →
  `[[HT2025 KS1 - Lösningar]]`). My verifier missed it because it checked only that the target
  *exists*, not that it is the correct pair — the lesson being that an existence check is not a
  correctness check. Fixed by `cm1000-restructure-fixrelated.py`, which rebuilds each link from the
  map's original `related` resolved within the file's own year; re-checked, **0 cross-year links**.
- **The first backup was partial** (83 md but only 43 pdf): it ran while the basename-keyed map was
  briefly on disk. The moved PDFs are byte-identical to the originals, so a **full backup of the new
  layout** (`cm1000-restructure-2026-10-25-full\`, 166 files) plus a reverse map
  (`restructure-reverse-map.json`) is the complete, verified rollback point.

### Verified

- `cm1000-restructure-verify.py`: 83 `.md` + 83 `.pdf` in the new layout, **0 `HT20xx` folders left**;
  every `.pdf` **byte-identical** to its pre-move md5; every `.md` **body unchanged** (only the
  frontmatter fields differ); **111 image links, 0 broken** (the `../../assets/` depth is unchanged);
  **58 `related:` links, 0 broken**; 0 failures.
- `markdownlint` 550 files / 0 issues. `git status`: **0 untracked files under `Filer/`** — the whole
  move stayed gitignored, nothing leaked into the tree. The audit's only finding is the unrelated
  SF1686 empty folder.
- Backup of all 166 files at `%USERPROFILE%\KTHObsidian-backups\cm1000-restructure-2026-10-25\`; the
  move is replayable from `out\CM1000\logs\cm1000-restructure-map.json`.

### The accepted tradeoff

The vault's exam tree and the raw tree now use different layouts (raw keeps `HT20xx/`, per "leave the
raw tree alone"). The deploy guard makes the divergence safe: the pipeline can no longer silently
re-create the old vault names. A single re-deploy to the vault replays the map, not `cm1000-deploy.py`.

## F110. CM1000 Tentaanalys - AI-kontext and six KS1/KS2 decks, from all 83 old exam files

**Asked (2026-10-25):** one self-contained file like HI1032's `Tentaanalys - AI-kontext`, analysing
literally all old CM1000 exams per chapter, framed by this term's KursPM/Detaljplanering/formelsamling;
then flashcards for KS1 and KS2, one deck per chapter, focused on the most-asked problem types.

**Done.**

- `Anteckningar/CM1000 Tentaanalys - AI-kontext.md` (≈313 k chars, 2101 lines): HT2026 rules quoted
  from KursPM (6 basic + 3 advanced areas, "helt och hållet", grade table, KS1 10/11 = 1,2,3, KS2 30/11
  = 4,7,8, results valid HT2026–VT2027), an overview and a KS1/KS2 cross-view, the sitting × area matrix,
  how the 53 sittings were designed and which rules they state, then one section per area (basic areas
  first) with generated type counts, what the problems ask, the examiner's method per type, what the
  formelsamling has and lacks, recurrences, model solutions and **one row per problem: 388 rows**.
- Six decks `Anteckningar/CM1000 Begrepp - Kap 01 Logik`, `02 Mängdlära`, `03 Funktioner`,
  `04 Talteori`, `07 Grafteori`, `08 Kombinatorik`: **164 cards** (27/23/31/21/33/29), tagged `nosr`
  (his decision 3), building blocks and method skeletons only, nothing the formelsamling prints.

**Method.** `%TEMP%\cm1000-tentaanalys\extract.py` split every file into problems (asserted: every
line in exactly one section, every problem in exactly one area dossier, 0 number/area conflicts,
17 problems without a solution detected — including HT2024 Fx2 U1 and U7, whose solutions file only
repeats the problem). Plan reviewed by a premise and a technical lens (STOP ×3, all fixed). Ten area
analysts + a framing analyst, each with its own reviewer looping on findings; `check_chapter.py`
(self-tested on planted defects) enforced every ID once, math verbatim from the row's own sitting,
`Lösning saknas` on the 17, and the section shape; the assembler re-ran it on each section cut back out
of the final file. Final review: fidelity **PASS** on 40 rows against the original files; premise GOOD
WITH CHANGES → added KursPM quotes, the open aid question at the top, a list of seven rows where the
source itself is wrong. Each deck reviewed card by card (all PASS; Grafteori after two fixes).

**Verified:** checker 0 errors on all ten areas; lint 7 files / 0 issues; `Test-DeckHygiene -Course
CM1000` clean (164 cards) and `-SelfTest` exit 0; `Get-SRIntegrity -Compare` against an own baseline:
the only per-file changes are the six new decks (cards 0 → N, `nosr` on), `raw_srComments` 1974
unchanged, excluded-by-nosr 445 → 609 (+164); `Vault-Audit` only the pre-existing SF1686 folder (4/1).

**What went wrong.** Eleven parallel subagents were throttled and wrote nothing; any single response
over five minutes timed out. What worked: ≤ 3 pipelines at once, and a rule to write files in pieces
of ≤ 8 rows per call (`.kiro/lessons-learned.md`).

**Open, his to decide.** (1) Whether the formelsamling ("för KS2") is handed out at KS1 — the KursPM
is silent; decision 5 assumed it. (2) The decks carry `nosr`, so they stay out of review until he removes it. The SR plugin's
`flashcardTags` read `[""]` on 2026-10-26 (it was `#HI1031` on 2026-10-24, changed by him); whether an
empty tag lets the CM1000 decks in once `nosr` is off is not verified.

**Audited from several angles, 2026-10-26 (his request: "100 % correct, based on real facts").**
Twenty-one adversarial passes, each writing findings to a file: every row of all ten areas against the
verbatim dossiers, pattern claims in three scopes, course rules and quotes, a back-test of the
prioritisation against HT2024–HT2025, and all six decks. 19 findings; each re-checked against the
source before acting (log: `%TEMP%\cm1000-tentaanalys\audit\decisions.md`). **Accepted and fixed (11):**
the "uppgift N alltid på varje KS/Fx/tenta" sentences of seven areas (false; fixed first, then
regenerated as "n av n" per kind of sitting when the audit flagged "alltid: Hemtentamen"); the overview's all-years top type misleading for recent years
(new generated columns "Vanligaste typ HT2024–HT2025" and "Varav HT2024–HT2025"); two recent-years
paragraphs (talteori: delbarhetsbevis, not kongruensekvation, was most common; grafteori: missing Fx2
problems); "Omtentamen 5" (6 sittings); one misprinted degree sequence now stated from the figure;
one card made precise; the Talteori deck's Delbarhetsbevis section moved first. **Rejected as wrong
after checking:** 8, among them three claimed misquotes the file did not contain. Rows, course
rules and formelsamling claims: no errors; decks 01, 02, 07 clean, 08 only rejected findings. The default subagent model was unavailable
for part of the run; the audit used claude-sonnet-4.5.

## F111. HT100X Canvas deduped, converted, restructured and mapped for an AI reader

**Asked (2026-10-30):** the author had dumped 24 freshly downloaded Canvas files into
`KTH/2026 Höst/HT100X Examensarbete/Filer/Canvas/Temp/`. Remove the duplicates, convert everything new
to Markdown with pdf2md, build an optimal folder structure for the whole `Filer/Canvas/` folder,
rename every file — `.pdf` and `.md` matching — to something *far* more descriptive than the
documents' own titles, and write a readme that lets any AI find information about the course.
Optimise throughout for an AI reader. Plan first, attack it adversarially, then implement and review.

Plan, with every measurement and both review rounds:
`.kiro/reports/ht100x-canvas-plan-2026-10-30.md`. Scripts and evidence:
`C:\dev\pdf2md\out\HT100X_Canvas\_work\` (`s01`–`s13`).

### The dedupe, decided by measurement rather than by filename

All 24 Temp files were md5'd and, where the hash differed, compared on their PDF text layer
(word-sequence ratio, word-3-gram Jaccard, line-level diff). The partition: **14** byte-identical to a
file already in a category folder, **1** a duplicate of the other Temp copy of a new file, and **9**
genuinely new or changed. 15 files deleted from Temp, `Temp/` removed.

Three were newer versions of documents the vault already held, so the Temp copy won and the old one
went: `Under kursens gång` (ratio 0.891 — seminar 1 renamed, organisers added, two new example
reports), `Obligatoriska seminarier` (0.660 — a whole new *Förberedelser inför 3/11* section), and the
KTH library deck. The library pair is the one case where "newer wins" and "better quality wins" could
have disagreed, so both rules were applied and both chose the 2026 file: its 19 slides are textually
identical to the 2025 deck except the date on page 13, but the 2025 export rasterises the KTH logo on
all 18 content pages plus a 2500×1406 decorative artwork, where the 2026 export draws them as vectors
and carries **three** rasters, all real content. Page 6 of each was rendered and read to confirm they
look identical.

**One pair looked like a duplicate and was not.** `Presentation om examensarbetet.pdf` (2026-10-20)
scores 0.840 against `Presentation om examensarbetet 2026-08-25.pdf`, so "Temp wins" would have
deleted the August deck — which is the **only** document covering the author's own programme
(`Särskild behörighet HT100X/HT101X … 150 hp`, the 142,5 hp dispensation, and the whole *Examensarbetet
och Teknik och Ekonomi* section). The October deck is for HI111X/HE111X students starting VT2027. Both
kept, with the audience and date in each name.

### Structure and names

Eight numbered folders in **process order**, mirrored in both trees, one level deep:
`01 Kursinfo och regler` · `02 Förslag på examensarbete` · `03 Seminarier och tidsplan` ·
`04 Rapportskrivning och mallar` · `05 Källor och referenshantering` · `06 Exempelrapporter` ·
`07 Opposition och redovisning` · `08 Publicering och tryck`. Depth stayed at one level on purpose:
all 115 existing image links were already `../assets/…`, so a same-depth move needed **no** link
rewriting — the failure that cost 74 rewrites in the pdf2md repo's §50.

Every file renamed to `<typ> - <vad det innehåller> (<disambiguator>, <datum>)`, language following the
document's content, capped at 100 characters, `.pdf`/`.docx`/`.md` sharing a base name exactly.
`förslag3.pdf` → `Exempelförslag - trendbrytningsanalys av testdata hos Ericsson (HI110X, 2018).pdf`;
`Ex_paper.pdf` → `Exempelartikel 2011 - mätbaserad prestanda- och admissionskontroll i sensornät
(IEEE).pdf`. Longest resulting path 209 characters against Windows' 260.

**37 source documents, 37 Markdown files** — but not by the same arithmetic, which is where the plan
was first wrong (see below): 35 distinct base names each have one twin, and the two surviving Gemini
summaries are the remaining two files. `Rapportmall` and `Oppositionsprotokoll` exist as both `.pdf`
and `.docx` and share one `.md`, whose frontmatter names both sources.

### Conversion, and the content the extractor had lost

Eight born-digital PDFs through marker (`--disable_ocr`, venv entry point per `CONVERSION_LOG.md` §54),
8/8 in 3 min 43 s; the `.pptx` and two `.docx` through pandoc 3.13, since marker reads neither.
Images triaged on evidence: md5 duplicates, blank pages (grayscale mean > 247, sd < 10) and page
furniture (a dHash cluster on ≥ 40 % of pages at ≤ 400 px) — **51 kept of 112 extracted**, 163 assets
total, every one referenced exactly once.

A per-page completeness diff against the text layer found **five real losses**, all repaired from a
1400 px render with an anchor that must match exactly once:

- the KTHB seminar's slide-5 table *Sökverktyg / Källor man hittar* came out as three garbled rows
  that had lost **Google, Bibliotekets söktjänst Primo and Google Scholar** — the whole point of the
  slide. Transcribed as a 4-row table and labelled as transcribed;
- three of the four printed bullets under *Fokusera särskilt på hur följande delar presenteras*
  (Kontext, Mål och syfte, Frågeställning) and one of the two reports to read before 3/11;
- the heading *Inför slutförandet av examensarbetet*;
- the footnote *Seminarium 1 - 4 är obligatoriska och på plats*.

Every remaining residual is classified by rule and **0 are unexplained**. The three pandoc
conversions lose **0 words** against the word multiset extracted from the OOXML.

### The AI guide

`Filer/Canvas/_AI-GUIDE.md` (Swedish, ~250 lines): how the two trees pair, the course in ten rows, a
year-qualified deadline table, a **question → file** table keyed on what gets asked during a thesis,
the six example reports with what each demonstrates, the generative-AI rules quoted from the source,
six named traps in the folder, where the author's own thesis material lives, and a refresh procedure.
The course `_index.md` gained a pointer to it, had its **three stale `Filer/Canvas/…` paths fixed**
(wrong since August — they sit in code spans, which neither the audit nor the linter can see), and had
its empty date column filled from the now-known dates.

### Verified

`_work\s13_verify.py`, 26 checks, all pass: `Temp/` gone; 37 sources / 35 distinct base names / 37
`.md`; every source's twin present and in the same numbered folder; the only extra `.md` are the two
summaries, both marked `document_type: sammanfattning`; **163 image links, 0 broken**, resolved from
each file's own directory; 0 orphan assets; every kept source byte-identical to its pre-change md5, so
renaming rewrote nothing; 26 deletions, exactly the planned set; every `.md` carries frontmatter whose
`source_md5` matches a live source file; 0 unexplained completeness residuals; every path named in the
guide and in `_index.md` resolves. Audit `RESULT: deviations found` — **19 of them from
`_to-review/kiro-skills/**` and 5 from the known empty `SF1686` folder, none from HT100X**; linter
clean on `_index.md`. Backup of all 200 pre-change files in
`%USERPROFILE%\KTHObsidian-backups\ht100x-canvas-2026-10-30-201931\`, md5-verified file by file.

### Three mistakes this work made, and what caught them

1. **The plan asserted "15 Temp files byte-identical to a file already in the vault" and "31 existing
   source documents". Measured: 14 and 30.** Caught by `s06_plan_check.py`, which re-derives every
   count in the plan from `inventory.json` instead of reading the plan for plausibility. The
   `31 + 9 − 3 = 37` arithmetic was right by accident; the real sum is `30 + 9 − 3 + 1`. The acceptance
   criterion was rewritten as a **set comparison** because no total could carry it.
2. **The restructure dry run scheduled one file for both deletion and a move** — Röststyrning's md5
   was in the duplicate list although it is the new file, not a duplicate of anything kept. The
   duplicate-destination guard could not see it because the conflict was between *operations*, not
   destinations. A `moved_from & deleted` assertion was added; it is now the guard that would fail.
3. **The first completeness measurement reported 713 residuals on a 66-page report and 125 on a
   26-slide deck.** Almost all were the measurement's own fault: the normaliser did not strip bullet
   glyphs, the comparison was line-by-line so re-wrapping read as loss, and justified prose breaks
   words with hyphens. Fixed to a whitespace-folded blob with de-hyphenation, the counts fell to 213
   and 7, and classification then left **5 real losses** that a count alone would never have separated
   from the noise. Recorded in `.kiro/lessons-learned.md`.

### Left for the author to decide

- **`Förslag på examensarbete - eget utkast …docx` is his own work in a folder the standard reserves
  for other people's files** (`Vault Standard.md` §4). It stayed, because every other `Filer/`
  subfolder is outside `.gitignore`'s `**/Filer/Canvas/` and the file contains a personnummer. Options:
  leave it, move it to the raw tree beside the current 2026-09-23 proposal, or gitignore a new
  `Filer/Eget arbete/`. Not deleted either way.
- **Three superseded documents were deleted rather than archived** (recoverable from the backup and
  Drive's trash). An `_Arkiv/` subfolder is one folder and two guide lines if he wants the snapshots.
- **`Filer/Källor/` is untracked and not gitignored** — six of his own thesis sources would be
  committed by the next `git add .`. Reported, not fixed: it is outside this task.

## F112. The approved thesis proposal replaces the August draft, in a gitignored folder of the author's own work

**Asked (2026-10-30, hours after F111):** the author put the **approved** version of the proposal in
`Filer/`, and asked that every mention of the old proposal be removed, the PDF converted to Markdown,
and all references repointed at the new one.

### What the file turned out to be

`Förslag på Examensarbete HT100X - Kasiem, Simon.docx.pdf`, 3 pages, md5 `EE04826A89…`, a Google Docs
render. Compared word for word against the `.docx` of 2026-09-23 already in the raw tree: **0
paragraphs and 0 words differing in either direction**, so the two are the same document in two
formats. The form's own boxes for approval date and assigned KTH supervisor are blank — the author
confirmed the approval was given outside the form. The KTH supervisor is **Nathaniel Taylor**, which was
missing from every document until now and is recorded in `_index.md`, the AI guide and the proposal's
frontmatter.

### The hazard that decided where it goes

`git check-ignore` was run before anything was moved: only `**/Filer/Canvas/` is ignored, so the file
as dropped in `Filer/` **was not** — and it carries **two personnummer** plus a full project
description written for Ericsson, into a repository whose built site is public. This is the same shape
as the `Filer/Källor/` finding F111 left open.

So `Filer/Eget arbete/` was created and `**/Filer/Eget arbete/` added to `.gitignore` with the reason
written next to the rule. It also resolves **F111's first open decision**: the standard
(`Vault Standard.md` §4) reserves `Filer/Canvas/` for third-party material, and the author's own work
now has a home that is neither Canvas nor tracked.

### Done

- `Filer/Eget arbete/` (gitignored, 3 files): the approved proposal as PDF under the descriptive name
  **`Förslag på examensarbete - godkänd version (2026-09-23).pdf`**, its Markdown twin, and
  **`Thesis proposal - approved scope and research questions (2026-09-23).md`**.
- **The summary was rewritten, not merely moved.** The old `EX_Jobb_Sammanfattning.md` described a
  *different project*: building a simulation engine from scratch and ingesting electricity spot prices
  and weather data. The approved proposal extends **Ericsson's existing** physics-based simulator, and
  external data flows are **explicitly out of scope**. A summary that promised the opposite was the
  most misleading document in the course folder. The new one carries the three tracks, the evaluation
  table, what is out of scope, the stated priority if time runs short, and the week plan.
- **Deleted:** the superseded August draft `Förslag på examensarbete - eget utkast Kasiem och Simon
  (2026-08-26).docx` and its `.md`. `02 Förslag på examensarbete/` now holds exactly what its name
  implies — the blank KTH form and three example proposals.
- **Not deleted, on the author's instruction:** the editable `.docx` in the raw tree. It was deleted as
  a duplicate of the PDF, the author restored it from Drive's trash mid-task and said to keep it, so
  the AI guide now describes it as the editable original and records that its content is identical to
  the PDF. The raw tree is plain Drive storage, not a git repository, so it carries no publication risk.
- References repointed in `_AI-GUIDE.md` (counts 37→36, the supervisor rows, the question table, trap 1
  rewritten, §7 rewritten around the approved scope and what is out of scope) and in `_index.md`
  (supervisors, the proposal row marked approved, a pointer to `Filer/Eget arbete/` and its reason).

### The conversion needed a different tool, and that is the finding

**marker produced 25 974 characters of unreadable grid.** The proposal is a Google Docs *form* whose
layout is a table, and marker rendered it with **one word per cell** — `| Kasiem | Saeed | |
Al-Mshabbak | …`. The PDF's own text layer is linear and correct at 9 611 characters, so the
deliverable was built from the text layer instead, with structure taken from the form's own labels
(matched by joining up to three consecutive lines, because the form wraps labels) and prose reflowed.

Verified **both directions**, which is the check that makes a hand-built renderer trustworthy: every
one of the 132 text-layer lines is present in the output, and the **word multiset is identical** — no
word added, none lost, with the four words of the table header I introduce declared explicitly rather
than tolerated. 13 headings, 9 7xx characters.

**A naming bug of my own, caught by the read-back.** The generator built filenames from
single-character shorthands and used `å` where `ä` belonged, so both files and two frontmatter fields
said *godkånd*. It was invisible in the script and obvious the moment the folder was listed. Both files
renamed, frontmatter corrected, and the generator rewritten to use literal Swedish text — the same
shorthand had also silently broken three heading matches (`Målsåttning`), which is why three sections
came out as inline prose on the first pass.

### Verified

`_work\s18_verify_proposal.py`, 22 checks, all pass: the folder holds exactly the three expected files
and **is** matched by `.gitignore`; the `.md`'s `source_md5` equals the PDF's actual md5; all 132
text-layer lines present and no word lost; the supervisor and the personal-data flag recorded; the
August draft and its `.md` gone from Canvas; **no live document presents the deleted draft or the old
summary as current** (a mention that explicitly says "superseded" is not counted — the first version of
that check flagged the guide's own warning, and a too-generic Swedish phrase matched two unrelated
CM1000 exam files); and the new summary states the approved scope while no longer claiming the
superseded one. `_work\s13_verify.py` re-run with updated expectations: **36 sources, 34 distinct base
names, 36 `.md`, 163 image links, 0 broken** — all 26 checks pass.

### Same day, after a question: a second guide, and the course index rewritten

The author asked whether an AI pointed at `Filer/` would find its way. Measured rather than guessed:
at that level it sees **three folders and no files** — the map was one level down inside `Canvas/`, so
orientation depended on which folder the model happened to open first. Three further gaps: `Källor/`
holds five research PDFs with no Markdown and no index, so a text-only model sees filenames only (one
of them `!05 chen2026 GridPACK_…`, a sort prefix that reads as noise); the empty `Filer/Litteraturlista/`
implied course literature that does not exist; and `_index.md` — outside `Filer/` — never mentioned what
the thesis actually is.

**His decisions:** leave `Källor/` for now, delete `Litteraturlista/` (done by him), keep the course
root to `_index.md` alone, add a guide in `Filer/`, and my call on whether the Canvas one survives.

**Done.** `Filer/_AI-GUIDE.md` is new: the course in five lines, the thesis scope and what is out of
scope, a table of the three subfolders, a question-to-folder router, and the five things a reader
cannot see — chief among them that `Källor/` is not searchable as text. **Both guides kept**, because
folding ~250 lines of Canvas-specific detail into the parent would bury it, and a model pointed
straight at `Canvas/` still needs a map there. The drift risk is handled by **declaring ownership in
both files**: the `Filer/` guide owns *which folder*, the thesis scope and the publication risk; the
Canvas guide owns *which document inside `Canvas/`*, the course dates and the material's traps. The
parent points down, the child points up, and the parent restates none of the child's facts.

`_index.md` gained a `## 🎯 Examensarbetet` section (the thing it had never said), the missing course
facts — 15 hp, P/F, report in English, presentation 2027-02-01, the 142,5 hp dispensation — and a
`## 📋 Var saker ligger` table that routes to the `Filer/` guide and states that `Anteckningar/`,
`Begrepp/` and `Föreläsningar/` are empty, so a reader does not conclude the five Dataview queries are
broken. The queries are kept: every course `_index.md` carries the same five, and uniformity is the
point.

**Verified:** `s13_verify.py` extended to 40 checks, all pass — the `Filer/` guide exists, routes to
both the Canvas guide and the course index, declares the ownership split, states the publication risk,
does **not** copy the Canvas guide's document table, and every path it names resolves from `Filer/`;
the Canvas guide points back up; the course root holds only `_index.md` and the four category folders;
`Litteraturlista/` is gone. Linter 0 errors on `_index.md`. Audit deviations unchanged and none from
HT100X.

**Left open, and it is the biggest remaining gap for the work itself:** the five sources in `Källor/`
are invisible to a text-only reader, and the literature study runs in weeks 1–2. Converting them would
make the pre-study searchable. The author's call; recorded here so the next session does not re-discover
it. Note also that Drive has re-created a deleted folder once before (**environment.md**), so
`Litteraturlista/` is worth re-checking before anyone trusts it gone.

### Making this session's findings durable, and the one gap that stays open

Asked at the end of the session to fold the work into every doc that should know and to make anything
learnt durable. Four of the five homes named in `documentation-standard.md` took something, and the
fifth — a script — correctly took nothing.

**`Meta/Vault Standard.md` §4 — two new conventions, because this work created them and nothing
declared them.**

- **`Filer/Eget arbete/`** is now a declared folder: the author's own non-note files, gitignored. It
  exists because the standard's own sentence *"anything you wrote belongs in the four category
  folders"* left a filled-in `.docx` with nowhere legal to go — the four folders are for notes, and a
  bare `Filer/` path is outside `.gitignore` and would publish it.
- **`_AI-GUIDE.md` under `Filer/` is authored and maintained**, and where two levels both carry one,
  **each declares what it owns** so they cannot contradict each other. That is the mechanism that
  makes two guides safer than one big one, and it is now a rule rather than a decision I happened to
  make.

**`.kiro/steering/conventions.md` §4 said *"do not edit anything under a `Filer/` folder"* — and this
session edited `Filer/` extensively.** That is the fourth lessons-learned category: a doc that was
true when written and silently stopped being true. The rule's *reason* was always third-party
**content**, never the folder as a location, so §4 now carries two named exceptions — the guides and
`Eget arbete/` — plus the distinction the restructure actually relied on: **reorganising is not
editing.** F111 moved, renamed and deduplicated 60-odd Canvas files while changing zero bytes of any
document, and proved it by re-hashing every kept file against a pre-change manifest.

**`llms.txt`** — the AI entry point now names `Filer/Eget arbete/` and says that the one file under
`Filer/` worth reading first is `_AI-GUIDE.md` where it exists.

**`.kiro/lessons-learned.md`** — four entries from this session. Three were written earlier (the
completeness measurement that reported 713 losses in a file that had lost four things; the mover guard
that checked destinations and so could not see a file scheduled for both delete and move; the subagent
timeout being about prompt length rather than stage count). The fourth is the sharpest:
**a rule applied outside its scope caused the exact failure the rule prevents** — T1's pure-ASCII rule
is about how PowerShell 5.1 loads a `.ps1`, I carried it into a Python generator, built Swedish
strings from `chr()` shorthands, and produced `godkånd` in two filenames and `Målsåttning` in a heading
matcher that then silently failed on three sections. Every content check passed, because a filename is
not content.

**The pdf2md repo got what belongs to it**, per the documentation standard's rule that an artifact for
a tool outside this vault is documented in its own folder: `docs/CONVERSION_LOG.md` **§57** (the run,
the image-triage thresholds, the five real content losses and their repairs) and three new lessons in
`docs/RUNBOOK_BATCH_DOCS.md` — **21** a form-layout PDF is a text-layer job, not a marker job;
**22** a completeness diff is finished only when every residual carries a reason; **23** page furniture
can be identified from a dHash cluster on ≥40 % of a document's pages without any reference image.

**No script was promoted.** The 18 scripts in `C:\dev\pdf2md\out\HT100X_Canvas\_work\` are one-offs
plus the refresh mechanism for one course folder, and `scripts.md` rule 6 says a script earns the
library only once it has been useful twice. The refresh procedure they implement is documented where
it will be looked for — `Filer/Canvas/_AI-GUIDE.md` §8.

**No row in `.kiro/sessions.md`.** Everything from this session is in one of the durable homes; the
only thing that exists solely in the transcript is the reviewers' verbatim text, and their findings
are applied and recorded in the plan's §9 and §10. An empty ledger is the healthy state, and the file
says the better move is to distil rather than defer.

**The gap, stated rather than skipped.** Neither new convention can be checked: `Vault-Audit.ps1`'s
`InScope` drops every path containing `Filer`, so nothing mechanical can see a stale guide, a study
note misfiled in `Eget arbete/`, or two guides that have drifted apart. The standard now says so in
the same breath as the rules. What *does* protect the sensitive half is one line in `.gitignore`, and
it is marked load-bearing: remove `**/Filer/Eget arbete/` and two personnummer become publishable on
the next `git add .`. An audit check for the presence of that line is possible and would cost a change
to `Vault-Audit.ps1` plus an assertion in `Test-VaultAudit.ps1`; it is not done, and it is the obvious
follow-up.

**Verified after the doc pass:** `Test-VaultAudit.ps1` **49/49 assertions pass**, so the standard's new
text did not break the audit's own self-test; `Vault-Audit.ps1` reports the same six pre-existing
deviation classes and none from HT100X; `Test-DocHygiene.ps1` `RESULT: clean`; linter 0 errors across
the five changed tracked files; `s13_verify.py` 40 checks and `s18_verify_proposal.py` 22 checks all
pass.

## F113. The thesis work moved out of the vault, and the vault's own exposure gap was closed

**Date:** 2026-10-31. **Status:** closed.

**What changed.** On the author's instruction, `C:\Users\ekasalm\labtools\exjobb` became the
authoritative home for the HT100X thesis and this vault became secondary. Five tasks were carried
out in that folder; the plan, its two adversarial review rounds and the 16-gate acceptance test are
in `.kiro/reports/exjobb-restructure-plan-2026-10-31.md`, and the scripts are
`C:\dev\pdf2md\out\HT100X_Canvas\_work\x01`-`x12`.

**Two changes in this vault**, both to `.gitignore`, both closing a real exposure in a public
repository:

1. **`**/Filer/Källor/`** (line 23). The folder held five copyrighted papers - IEEE and Elsevier
   PDFs named with the thesis corpus keys - and was covered by no rule. Verified with
   `git check-ignore -v` on two of the five plus `desktop.ini`.
2. **`**/Filer/_AI-GUIDE.md`**. Found while running a forbidden-string scan that this work's own
   plan required. Every other `Filer/` rule covers a *subfolder*, so a file at `Filer/`'s own root
   was covered by nothing - and that file, created the previous day in F111, carries four Ericsson
   equipment designations taken from the approved proposal.

**The exposure was potential, not actual.** A scan of all **651 tracked** `.md` and `.txt` files
found **0** occurrences of any of eight internal designations. The hazard was that the file was
untracked rather than ignored, so a single `git add` would have committed it.

**Correction, 2026-11-01.** That scan stopped being true within the same session. After it ran, the session hand-wrote `.kiro/steering/current-state.md` — tracked — naming all four designations in a paragraph asking whether they were sensitive. The closing scan covered only the files its own script edited, so nothing checked that file. Found the next day by a scan over every tracked file; `git log --all -S` finds no commit that ever contained them, so it never left this machine; the paragraph now describes them without naming them. Lesson in `.kiro/lessons-learned.md`, 2026-11-01.

**Three vault files gained a pointer** saying `exjobb/` is authoritative: the HT100X `_index.md` and
both `_AI-GUIDE.md` files. **Nothing was deleted** - the vault is the published, synced copy, another
agent was working in it, and a pointer is reversible where a deletion is not.

**Verified.** `x09_verify.py` 16 of 16 gates, including: every one of the 423 pre-change files
accounted for as present, moved or intentionally deleted; all 36 course documents byte-identical to
their vault sources; 0 broken asset links with each link asserted to resolve *under* the destination
`assets/`, because the vault sits on the same drive and a stale link would otherwise resolve by
accident. `Test-DocHygiene.ps1` clean, `markdownlint-cli2` 0 errors on 1 file.

**One finding against the vault, not caused by this work.** `Vault-Audit.ps1` reports **24
deviations** where it was clean: 19 come from `_to-review/kiro-skills/`, where someone moved
`.kiro/skills/` - leaving the deletion unstaged and the new folder untracked. Outside `.kiro/` those
19 files are in the audit's scope and lack vault frontmatter. The remaining 5 are the known empty
`SF1686` folder. Neither is this work's, and the skills move is uncommitted in both directions.

## F114. The core set read against its full texts: one fabricated claim retracted, four audit findings withdrawn, the vault audit unblocked

**Date:** 2026-10-31 to 2026-11-01. **Status:** closed.

**What happened.** The HT100X literature corpus lives in `exjobb/`, outside this repository (F113). Its
core set had been chosen from NotebookLM chat answers before anyone read a source. When the full texts
arrived on 2026-10-31, an audit — six parallel track agents, each with its own reviewer, plus a
cross-cutting check — read them against the corpus's claim lines
(`.kiro/reports/core-set-audit-plan-2026-10-31.md`, `core-set-audit-findings-2026-10-31.md`). It found
one claim line quoting a sentence that is not in its paper, with invented percentages and a wrong page.
It also proposed four further corrections and called one source missing.

**On 2026-11-01 every finding was re-checked before anything changed**, with two independent text
extractions per paper and against the corpus's own rules (`corpus-corrections-plan-2026-11-01.md`).
**Four of the five corrections were false** and were withdrawn, and the "missing" source had been held
since the corpus's first round; it became the 17th core source. Only the fabricated quote held, and
that line was retracted under the corpus's own rule rather than deleted. Both reports carry dated
corrections. Lessons: `.kiro/lessons-learned.md`, 2026-11-01.

**Changes in this vault:**

1. `KTH/2026 Höst/HT100X Examensarbete/Filer/Källor/` (gitignored): `yeo2020`'s PDF and Markdown
   renamed, dropping the trailing `- NIST Technical Series Publications`. The Markdown's full path was **269**
   characters, and `Vault-Audit.ps1` died on it with *"Could not find a part of the path"* before
   printing a result; it is now 232. The mechanism is in `environment.md`. The folder's `_INDEX.md`
   gained the `fujimoto1987` row and lost a line calling every source born-digital.
2. The course `_index.md` and `Filer/_AI-GUIDE.md`: the Källor rows no longer say "five PDFs, no
   Markdown", and point to `exjobb/Källor/` as the copy to read.
3. `.kiro/`: the three reports above, `environment.md`'s section on long paths, `current-state.md`
   and `reentry.md`.

**Verified:** in `exjobb/`, `validate.py` reports 0 errors and 0 warnings, `x23_verify.py` 15 of 15
and `x09_verify.py` 16 of 16. Here, `Vault-Audit.ps1` runs to its result again, with 24 deviations, all
pre-existing: 19 from the untracked `_to-review/`, 5 the empty `SF1686` folder. `Test-DocHygiene.ps1`
is clean, and the forbidden-string scan over every committable file, run last, found 0.

**Correction, 2026-11-03.** The audit did not stay unblocked. At 22:31–22:39 on 2026-11-01, about
twenty minutes after the rename, a re-deploy from pdf2md put the long-name `yeo2020` Markdown back into
both `Källor/` copies, and did so again in the vault on 2026-11-03, so `Vault-Audit.ps1` crashed on it
again and each folder held two `yeo2020` Markdown files with identical bodies. Re-run that night against
the re-deployed files: `validate.py` 0 errors and 0 warnings, `x09_verify.py` 16 of 16, and the
retraction's two-extraction check unchanged. It was settled later that day at the pipeline that writes
those folders, where this entry's deviation figure is also corrected to 29: F115.

## F115. Källor follow-up: `yeo2020` fixed at the pipeline that writes it, a reading-guide note corrected, two gap lines tested

**Date:** 2026-11-03. **Status:** closed.

**What happened.** F114's rename of `yeo2020`'s 269-character Markdown held for twenty minutes. The
converter agent's pipeline in `C:\dev\pdf2md`, which names each file after its PDF's full title, still
carried the long name in its stem map. It re-deployed that file beside the renamed one at 22:31–22:39 on
2026-11-01 and rewrote it here twice more on 2026-11-03, so `Vault-Audit.ps1` crashed again. Its hand-off
changelog then called the renamed file stale, on two facts that were backwards: the PDF in both folders
had the short name, and the renamed file only looked older because a rename keeps the creation time. That
session had ended, and the author asked for its part to be done here: *"the converter session is gone,
whatever you want it to do you can do it instead."* The plan was attacked by three reviewer agents before
anything changed (`.kiro/reports/kallor-followup-plan-2026-11-03.md`).

**Done.**

1. **At the source, in `pdf2md`:**
   - its stem map, staged PDF, probe, staged and final Markdown, `_INDEX.md`, ledger and changelog
     (§1, §3, §5, §8 and §10) now carry the short name;
   - its deploy and sync scripts refuse any destination path over 259 characters, in the dry run too;
   - its final check reports each destination's longest path.

   Its `docs/CONVERSION_LOG.md` §62 has the detail.
2. **In this vault**, gitignored: `Filer/Källor/AI-optimerad Markdown/` lost the long-name duplicate and
   received the corrected `_INDEX.md` and changelog through the pipeline's own copy step. Nothing under
   `Filer/` was edited by hand (`conventions.md` §4). `exjobb/Källor/` got the same.
3. **In `exjobb/`:** the reading guide in `corpus/STATE.md` said `fujimoto1987`'s "over an order of
   magnitude" was not in the paper. It is, in §4.9, as "more than an order in magnitude"; the check behind
   the note had searched one wording (`traps.md` T17). The row now names §4.9 and quotes it.
   - The 38 corpus lines the changelog asked to re-check need nothing.
   - Every claim line came from NotebookLM rounds logged by 2026-10-29, which read the PDFs.
   - `corpus/evidence/` has not changed since before the first Markdown existed, apart from one retraction
     checked against the PDF.
4. **Two gap lines tested.** One F2 line says no held source measures missed events against a time step;
   another says none states a general accuracy criterion for a reduced model.
   - Both were searched in 21 full texts, two extractions each.
   - Each line had one agent trying to falsify it and one challenging that verdict.
   - No counterexample was found. That establishes neither gap; the database searches remain the test.

**Verified:**

- **`x41_followup_verify.py`, 18 of 18.**
  - No live file holds the long name.
  - Every artefact keyed on the stem matches the PDF in both trees.
  - A sandboxed run of the pipeline's own flatten step rebuilds all 21 deliverables and `_INDEX.md`
    byte for byte.
  - Both guards refuse an over-budget path and write nothing.
- **The pipeline's own checks:**
  - its sync copied nothing (350 files identical);
  - its gate gives 21 PASS and 0 FAIL, and names `chandy1979` as having no text layer;
  - its final check found 0 mismatches, with longest paths of 251 and 219.
- **In `exjobb/`:** `validate.py` 0 errors and 0 warnings, `x09_verify.py` 16 of 16, `x23_verify.py` 15
  of 15.
- **Here:**
  - `Vault-Audit.ps1` runs to its result again, with 29 deviations, all pre-existing: 24 from the
    untracked `_to-review/` and 5 from the empty `SF1686` folder.
  - F114 recorded 24, split 19 and 5. Neither the audit script nor `_to-review/` has changed since
    October, so that figure was wrong.
  - `Test-DocHygiene.ps1` is clean, and markdownlint is clean on the edited notes.
  - The forbidden-string scan over every committable file, run last, found 0.

One post-condition in the script that applied the change failed on one file. It looked for
`source_file:`, while `fujimoto1987`'s Markdown says `source_pdf:`. `x23_verify.py`, which reads both,
passed.

Lessons: `.kiro/lessons-learned.md`, 2026-11-03.
