---
tags:
  - meta
description: "Vaultets enda källa till sanning för taggar, frontmatter, mappstruktur, namngivning och notstruktur."
---
# 📐 Vault Standard & Conventions

The single source of truth for how this vault is structured and tagged. Follow it
for every new note so the vault stays uniform and machine-readable. See also
`llms.txt` (vault root) for the AI-facing summary, and
`Meta/Vault Findings & Backlog.md` for known outstanding issues.

**Check compliance any time:**

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "Meta\Obsidian Plugins\Scripts\Vault-Audit.ps1"
```

(add `-Detail` to list offending files). `Atlas/Vault Health Report.md` does the same
checks live inside Obsidian.

**Check Markdown syntax any time:**

```powershell
npx markdownlint-cli2 "**/*.md"          # report
npx markdownlint-cli2 --fix "**/*.md"    # apply the fixable rules
```

The two tools do different jobs and neither replaces the other: the audit enforces *vault
conventions* (tags, `description`, folder placement, section order), the linter enforces
*Markdown syntax* (blank lines around headings and fences, single trailing newline, no bare
URLs). Expected result: **0 issues**. Check the `Linting: N files` line too — it was 539 on
2026-09-06, and `Linting: 0 files` with exit 0 means the glob never resolved (see `.kiro/steering/traps.md`
T4 and T11). F52 records the sweep that took the count from 767 to 0 — including the last 12
(MD001 skipped heading levels in the seven subject MOCs, and two MD024 duplicates), fixed by
giving all ten MOCs the same heading shape.

Configuration lives in two files at the vault root, one job each:

- `.markdownlint.json` — which rules apply.
- `.markdownlint-cli2.jsonc` — which files are linted. Note that markdownlint-cli2 does
  **not** read `.markdownlintignore`; that is cli v1 only, and a stray one is silently
  ignored.

Rules deliberately switched off, with reasons, so they are not turned back on by accident:

| Rule | Off because |
| --- | --- |
| MD003 heading style | Mixed ATX styles are harmless here |
| MD007 ul indent | Obsidian writes tab-indented lists |
| MD010 hard tabs | Obsidian writes tabs for nested list items |
| MD013 line length | Notes are prose, not code |
| MD029 ol prefix | Obsidian renumbers lists on edit |
| MD032 lists surrounded by blanks | Too noisy against Obsidian's output |
| MD033 inline HTML | `<!--SR:-->` scheduling comments and `<br>` are required |
| MD036 emphasis as heading | Swedish notes legitimately use `*emphasis*` for notation such as `*Employee N -> worksFor -> 1 Department*` |
| MD024 duplicate headings | Scoped to `siblings_only` only: a course may be listed under two different `##` sections of a MOC, but never twice inside the same section |
| MD025 front-matter title | Set to `""` only: index notes correctly have both a `title:` key and an H1, so the frontmatter title must not count as a second top-level heading |
| MD060 table column style | Obsidian writes compact tables with inconsistent pipe spacing; a version skew (local markdownlint v0.41.1 has it on by default, CI's pinned v0.38.0 does not) surfaced 48 hits it would never flag on CI |

`Meta/Obsidian Plugins/Templates/` is excluded from linting rather than having rules
disabled for it, because a Templater `<% %>` expression is not valid Markdown until it is
rendered — it can sit inside a URL or a link. That exclusion is what allows MD011 to stay
**on** for real notes.

## 1. Tag casing rules (authoritative)

Tags are normalized with exactly these rules:

| Kind | Rule | Examples |
| --- | --- | --- |
| Course code | **UPPERCASE**, pattern `[A-Z]{2}[0-9]{3}[0-9X]` | `ME1003`, `HH1802`, `HI1029`, `HT100X` |
| Acronyms | **UPPERCASE** | `KTH`, `MOC` |
| Type / subject / status | **lowercase** | `begrepp`, `föreläsning`, `ekonomi`, `tenta` |
| Year | `year` + 4 digits, lowercase | `year2024`, `year2026` |
| Hierarchical exam tags | `CODE/CODE<section>`, uppercase throughout | `HH1802/HH1802KS1`, `ME1003/ME1003KS2` |

Rule of thumb: **if it is a course code or a well-known acronym, uppercase it; every
descriptive word is lowercase.**

KTH ends its degree-project course codes with an `X` rather than a fourth digit —
`HT100X`, `HT101X`, `HI111X`, `HE111X`. The pattern allows that final position to be a
digit **or** `X`, so the thesis course is a course like any other. Nothing else may use a
letter there.

## 2. Controlled tag vocabulary

Use existing tags rather than inventing synonyms. Current vocabulary:

- Note type: `begrepp` (concept), `föreläsning` (lecture), `lektion` (lesson),
  `övning` (exercise), `labb` (lab), `seminarium` (seminar), `studieguide`,
  `tenta` (exam prep), `övrigt` (misc).
- Subject: `programmering`, `nätverk`, `matematik`, `ekonomi`, `hårdvara`,
  `databaser`, `samhälle`, `säkerhet`.
- Structural: `index` (course index note), `MOC` (map of content), `meta`
  (vault-management notes), `KTH` (all coursework), `year<YYYY>`.
- Functional (plugin): `excalidraw`, `nograph`, `nosr`. `nosr` marks a note whose
  flashcards should be **excluded from spaced-repetition review** while left intact on the
  page: it must also be listed in the plugin setting `flashcardTagsToIgnore`
  (`.obsidian/plugins/obsidian-spaced-repetition/data.json`), which is what the plugin
  actually checks. Used to scope a course's active deck without deleting or disabling cards
  (see F64); parallels `nograph`, which excludes a note from the graph view.
- Course codes: one per relevant course, e.g. `HI1027`. A note may carry more than
  one course code when a concept is shared between courses.

## 3. Frontmatter shape

Every content note starts with YAML frontmatter. Write `tags` in **YAML list form** — a bare
`tags:` line, then one line per tag, indented two spaces, in the form `- value` — plus ISO
`created` / `updated` dates:

```yaml
---
tags:
  - begrepp
  - CM1005
  - ekonomi
  - KTH
  - year2024
description: "Kort mening som sammanfattar begreppet."
created: 2024-03-30
updated: 2024-04-20
---
```

- **Why list form (F105).** It is the form Obsidian's Properties panel writes whenever a tag is
  edited in the app. The vault used the inline array `tags: [a, b]` until 2026-10, and every tag
  edit in the app then became an audit deviation. `Vault-Audit.ps1` reports a note still in the
  inline form as `inlineStyleTags`, and `Meta/Obsidian Plugins/Scripts/Convert-TagsToList.ps1`
  converts it. A tag value is never quoted: every tag in the vocabulary below is a plain word.
- **The form is checked by the audit only.** Dataview reads both forms into the same `file.tags`
  list and cannot tell them apart, so `Atlas/Vault Health Report.md` has no query for this rule.

- `description` is a one-sentence summary, used by the published site for search
  results and social previews. **Required on every note in scope** — notes tagged
  `excalidraw` are the only exception, being scope-excluded by section 6. For
  `begrepp` notes it is normally the first sentence of the `## Definition` section;
  for other types it is the first meaningful sentence of the note, or a synthesised
  summary where the note is a structured list (course indexes, `Instuderingsfrågor`).
  Keep it plain text prose: no wikilink brackets, no flashcard delimiters, no markdown
  syntax (a `##` heading, a leading `-` or `1.` bullet, a `$...$` formula), never text
  taken from inside a Dataview block, and never a flashcard's question with its answer.
  All of those are **harvest residue** — a generator took the first content line without
  checking it was prose. 21 notes published a heading, a bullet, a formula or a quiz item
  as their `<meta name="description">` before this was enforced; see F56. A card's *answer*
  alone is fine, and often is the right summary for a `begrepp` note.
- `created` / `updated` are the source of truth for dates and live **only in
  frontmatter** — there is no in-body date line. Obsidian's Properties panel shows
  both, and the published Quartz site renders them natively from these two fields.
  **`updated` is maintained by hand.** This bullet used to credit the Obsidian Linter
  plugin with updating it on save; that plugin had `lintOnSave: false` and every rule
  disabled for as long as it was installed, so the automation never ran. It was
  removed in F75.
- Begin the body with a single H1 (`# <Title>`) matching the note name.

Order convention (recommended, not enforced): type → course code(s) → subject →
`KTH` → `year<YYYY>`.

## 4. Folder & note structure

```text
KTH/<Year Season>/<CODE Course Name>/
├── _index.md          ← generated course index
├── Anteckningar/      ← study guides, exam prep, labs, projects, protocols
├── Begrepp/           ← one concept per note
├── Filer/             ← attachments: PDF, PNG, Excalidraw (+ Filer/Litteraturlista/)
└── Föreläsningar/     ← all dated session notes (lectures, lessons, exercises)
```

- Exactly **four** category folders — no others. **All four exist in every course**,
  even when empty, for visual uniformity.
- `<Year Season>` uses Swedish seasons `Vår` / `Höst`, e.g. `2025 Höst`.
- `<CODE Course Name>` starts with the uppercase course code, e.g.
  `HI1029 Algoritmer och Datastrukturer`.
- `Föreläsningar/` holds **both** lectures and lessons; the `föreläsning` /
  `lektion` / `övning` tag carries that distinction, not the folder.
- `Filer/` holds every non-note file. Course literature goes in
  `Filer/Litteraturlista/` together with its Markdown conversions (named like the book, with a plain
  `.md` suffix, as HI1031's and HI1032's are) and conversion tooling docs. Nothing under `Filer/` is an authored note:
  the whole folder is out of scope for the audit **and excluded from Obsidian's tag
  index**, per §6.
- `Filer/Eget arbete/` is for **the author's own non-note files** — a filled-in form, a submitted
  document, anything he wrote that is not a note and therefore cannot live in the four category
  folders. It exists because the rule below (`Filer/Canvas/` is third-party only) left his own
  documents with nowhere to go: the obvious alternative, a bare `Filer/` path, is **not** covered by
  `.gitignore` and would publish them. So `**/Filer/Eget arbete/` is gitignored too, and the reason is
  written next to the rule in `.gitignore`. HT100X has one, holding the approved thesis proposal and
  its Markdown conversion; the proposal carries two personnummer, which is what makes the ignore rule
  load-bearing rather than tidy. **A `.md` here is a conversion or a summary, never a study note** —
  study notes belong in `Anteckningar/` or `Begrepp/`.
- **A folder under `Filer/` may carry a `_AI-GUIDE.md`.** It is a map written for an AI reader that
  has been pointed at that folder: what the subfolders are, which file answers which question, and
  what is stale or unreadable. It is the one authored file allowed under `Filer/`, and it is exempt
  from §4's "do not edit" rule for the same reason the rule exists — the rule protects third-party
  *content*, and a guide is navigation, not content. Where two levels both have one, **each declares
  what it owns** so they cannot contradict each other: HT100X's `Filer/_AI-GUIDE.md` owns which
  folder, the thesis scope and the publication risk, while `Filer/Canvas/_AI-GUIDE.md` owns which
  document inside `Canvas/`, the course dates and that material's traps. The parent restates none of
  the child's facts; it points. See F111 and F112.

  **Neither of those two rules is checked, and that is a known gap.** `Vault-Audit.ps1`'s `InScope`
  drops every path containing `Filer`, so the audit cannot see a guide that has gone stale, a study
  note filed in `Filer/Eget arbete/`, or a `_AI-GUIDE.md` that contradicts its sibling. The thing that
  actually protects the sensitive half is **`.gitignore`**: if `**/Filer/Eget arbete/` is ever removed
  from it, two personnummer become publishable on the next `git add .`. Treat that line as
  load-bearing. By this document's own standard — *a rule without a check will drift* — these two
  conventions depend on review rather than enforcement, the same way the work-identifier rule in
  `.kiro/steering/documentation-standard.md` does.
- `Filer/Canvas/` is for **third-party course material downloaded from Canvas** — KTH
  templates, grading criteria, detailed plans, seminar slides, other students' example
  theses. It is **gitignored**, because the repository and the site are public, and it is
  outside the audit's scope: these are not authored notes, and the literature naming rules
  do not apply because the official document titles legitimately contain course codes
  (`Detaljplan Examensarbete HE111X, HI111X, HT100X, HT101X.pdf`). Use it only for files
  that came from someone else; anything you wrote belongs in the four category folders.
  `HT100X Examensarbete`, `HI1031 Distribuerade informationssystem`,
  `HI1032 Kommunikationssystem` and `CM1000 Diskret Matematik` have one today; each of the first
  three also contains an
  `AI-optimerad Markdown/` subfolder with AI-optimized Markdown conversions of the material.
- New courses: copy the skeleton from `KTH/Kurs Mapp Mall/`.
- `Atlas/` holds subject MOCs, the `Dashboard` and the `Vault Health Report`.
  `Meta/` holds tooling, templates and this standard. `Ericsson/` is work, not studies.

### MOC heading structure

All ten MOCs use the same three levels, and heading levels are never skipped:

```text
# <Subject> MOC          <- H1, the note name
## Kurser                <- H2 section
### #CODE Course Name    <- H3 per course, then the note links
## KTH-relaterat         <- further H2 sections as needed
### #CODE Course Name
```

A course may appear under two different `##` sections; it must not appear twice inside the
same one. Enforced by markdownlint MD001 and MD024, so it cannot drift back.

### Note file naming

- Dated session notes: **`YYYY-MM-DD - CODE - Type`**, e.g.
  `2024-12-02 - HE1026 - Föreläsning 14`, `2024-04-16 - HH1802 - Lektion`.
  ISO date first so files sort chronologically; never omit the year.
- Concept notes: the concept name itself, e.g. `Balansräkning`.
- Single spaces only, and the H1 heading must match the filename.

### Concept note body format

Concept (`begrepp`) notes follow one shape. Measured 2026-09-05 by
`Meta/Obsidian Plugins/Scripts/Get-NoteStructureCensus.ps1`, which owns these figures — quote it
rather than this sentence. Across the 396 concept notes: `## Definition` 342, `## Flashcards` 342,
`## Kopplat till` 319, `## Tenta-fokus` 42.

```markdown
# <Concept>

> **Lager:** OSI 2 & 4        ← optional label callouts, used by newer notes
> **Mål:** ...

---

## Definition

The definition, in plain prose. Wiki-link related concepts inline.

### <Sub-heading>          ← optional, for worked examples or sub-topics

## Tenta-fokus             ← optional, only where exam guidance exists

## Kopplat till

- Motsatsen till [[Other Concept]]
- Används vid [[Third Concept]]

## Flashcards

<Term> (Definition):: <answer>
```

- `## Definition` and `## Flashcards` are expected on every concept note;
  `## Kopplat till` on any concept that relates to another.
- The leading `> **Label:**` callouts and the `---` rule after them are **optional**.
  Newer notes use them to surface exam-relevant framing; most older notes do not.
- **`## Flashcards` is always the last section.** This holds in 342 of 342 notes that
  have one, and the published site depends on it — the build-time card transformer
  only rewrites content under that heading.
- `## Tenta-fokus` is **optional**. Add it only where there is real exam guidance;
  most notes do not have one.
- The definition is written as plain prose. Opening with a bold term is allowed but is
  not the house style (15 of the 342 notes that have a `## Definition` do, 327 do not —
  `Get-NoteStructureCensus.ps1` owns both figures).
- `## Kopplat till` links **related concepts only**. Do not link study-question lists
  or dated session notes just because they mention the term; that dilutes the graph
  without adding meaning. Leaving it empty is fine when nothing genuinely relates.
- An empty section keeps its heading, so every concept note stays uniform and the
  heading acts as a prompt to fill in later. Empty sections cost nothing on the
  published site — Quartz hides any heading with no content beneath it (see
  `quartz/styles/custom.scss`).
- `## Flashcards` uses obsidian-spaced-repetition syntax. **The four separators are not
  interchangeable** — per the plugin's settings, `::` is single-line one-directional, `;;`
  single-line **reversed**, `||` multi-line one-directional and `??` multi-line **reversed**.
  A reversed card also generates a back-to-front card, so rewriting one form into another
  would silently delete half the deck. `==DISABLEDFLASHCARD==` marks a single card switched off; the vault no longer uses it, and excludes whole notes from review with the `nosr` tag instead.
  **Never** change a separator or strip an `<!--SR:...-->` comment: they drive a live review
  schedule. The site rewrites cards into collapsible callouts at build time and never touches
  the vault. It converts cards **anywhere in a note**, not only under this heading, so the
  62 notes that keep their cards elsewhere still publish correctly — but new concept notes
  should still use `## Flashcards` for consistency.

**Concept collections are a recognised exception.** Notes named like
`HI1025 Begrepp Föreläsning 2` or `SEM4 Begrepp HF1201` gather many short definitions
into a single note, written directly as flashcards, and have no `## Definition`
section of their own. 53 of the 396 concept notes are of this kind. They are still
tagged `begrepp` and still end with `## Flashcards`.

### Images and embeds

Every image embed carries **alt text** after a pipe:

```markdown
![[Bostonmatrisen ME1003.png|Bostonmatrisen]]
```

- This is required, not optional. Without it the published site emits `alt=""`, which
  makes the diagram invisible to anyone using a screen reader. The audit reports
  `imageEmbedWithoutAlt`.
- It is native to both tools. Obsidian shows the text as the embed's display name, and
  Quartz's `obsidian-flavored-markdown` parses a **non-numeric** value after the pipe as
  the `alt` attribute — while `|300` still means width, so sizing keeps working.
- Write what the image *shows*, normally the figure's own name. **Drop the course code**:
  the page already establishes the course, so "ME1003" only adds noise when read aloud.
- Image filenames are themselves descriptive (`Kraljics Inköpsmatris ME1003.png`), which
  is what makes the alt text easy to write — keep naming new ones that way.

### Math and formulas

Genuine math is written as **LaTeX**, never as plain text. Obsidian renders it natively and
the published Quartz site typesets it with KaTeX (on by default), so the two read identically.
Inline with single `$…$`, a display formula with `$$…$$` on their **own lines**:

```markdown
Den utjämnade tiden uppdateras som $\text{RTT}_\text{S} = (1 - \alpha) \cdot \text{RTT}_\text{S} + \alpha \cdot \text{RTT}_\text{M}$, med $\alpha = 1/8$.

$$
\text{RTO} = \text{RTT}_\text{S} + 4 \cdot \text{RTT}_\text{D}
$$
```

Two plain-text forms are **forbidden**, because both render as a mess and were the cause of F101:

- A caret power such as `2^32` shows the literal caret. Write `$2^{32}$`.
- An underscore identifier such as `RTT_M` pairs its underscore with the next one on the line,
  so Markdown italicises everything between them and a formula turns to soup. Write
  `$\text{RTT}_\text{M}$`.

Rules that keep the result clean:

- **Wrap every multi-letter name in `\text{}`** (`\text{RTT}`, `\text{cwnd}`, `\mathrm{round}`).
  A bare multi-letter identifier renders as an italic *product* of single letters — the same
  ugliness in a new form.
- **In a flashcard, math is always inline `$…$`, never `$$`.** A `$$` block puts its delimiters
  on their own lines, which inside a card line splits the card and orphans its `<!--SR:-->`
  marker (see `conventions.md` §1).
- Keep the Swedish **decimal comma** as `{,}` inside math (`$1{,}5$`), so KaTeX does not add a
  thin space.
- This governs *math*, not every symbol. A variable named in prose that is not part of a formula
  (`cwnd`, `rwnd`, `MSS`, "32 bitar") stays plain text — wrapping every noun in `$…$` hurts the
  copy-by-hand workflow and is not what the vault does.

The audit reports `rawMathNotLatex`. It is scoped to authored study material; raw `Föreläsningar/`
class notes are skipped, because their informal in-class shorthand is the author's own.

### Dataview blocks

Quartz cannot run Dataview, so query blocks are hidden on the published site. Always put
**at least one line of prose above a Dataview block**, inside the same section.

Otherwise the section's heading is left with nothing visible beneath it on the web — and it
will not even be hidden by the empty-heading rule in `custom.scss`, because the hidden
query block is still a sibling element. One explanatory sentence fixes it and reads better
in Obsidian too.

### Course literature naming (`Filer/Litteraturlista/`)

**`<Titel> <År> [<Region>] Edition <N> <Författare>`** — omit any part that does not
apply, but never reorder the parts that do:

- Year comes **before** the edition; the author always comes **last**.
- Edition is written `Edition <N>` (e.g. `Edition 5`), **not** `5th Edition` and not
  `2a Upplagan`. Keep regional qualifiers before the word: `European Edition 4`.
- No course code (the folder already implies the course) and no trailing spaces.
- Examples:
  `Den Nya Affärsredovisningen 2018 Edition 21.pdf` ·
  `Calculus A Complete Course 2018 Edition 9 Robert A. Adams.pdf` ·
  `Principles of Marketing 2023 Global Edition 19.pdf`
- Companion conversions keep the book's name plus a suffix:
  `<samma namn>.opt.md` / `.ai.md`. Supplements prefix the title, e.g.
  `Solutions Calculus …`, `Den Nya Affärsredovisningen Övningar …`.

## 5. Per-course index note (`_index.md`)

Every course folder contains an `_index.md` at its root that gives a uniform,
Dataview-driven overview of that course.

- Location: `KTH/<Year Season>/<CODE Course Name>/_index.md`
- Frontmatter: `title: "<CODE Course Name>"` (exactly the folder name) plus the tags
  `index`, `<CODE>`, `KTH` and `year<YYYY>`, in the list form of section 3. The `title` is required: the published
  site falls back to the filename otherwise, which would render as "_index".
- Body: course metadata + Dataview lists grouped by note type, scoped to the
  course folder. The **Begrepp** list is additive — `FROM "<folder>" OR #<CODE>` —
  so a concept note shared from another course (tagged with this course's code, per
  §2) also surfaces here even though it lives in that course's folder; see F63 and
  `Meta/Obsidian Plugins/Templates/Kurs Index Template.md`.

## 6. Out of scope

These are deliberately **exempt** from the rules above — they are not authored study
notes, and audits/health checks must exclude them:

- `_index.md` — generated course indexes (no `created`/`updated`; tags are fixed).
- `Atlas/` MOCs, `Dashboard`, `Vault Health Report`, root `index.md`, `README.md`,
  `Meta/` docs — navigation and vault-management notes (no dates).
- `**/Filer/**` — **everything under a `Filer/` folder**, not just the subfolders named
  below. None of it is authored by the author: Excalidraw drawings, course literature and
  its conversions, and third-party Canvas downloads. 98 `.md` files, out of 673 in the vault when
  last counted (2026-09-06 17:45) — `Vault-Audit.ps1` prints the current total, which moves
  whenever a report or a scratch note is added.
  Also excluded from Obsidian's **tag index** — see below.
- `**/Litteraturlista/**` — PDF→Markdown conversion tooling docs (`CONVERSION_*.md`,
  `FIX_PLAN.md`) and the source PDFs. **Do not delete these — active working files.**
- `*.ai.md` / `*.opt.md` — raw OCR dumps and AI-optimised book conversions. None exist in the
  vault today (checked 2026-09-06); the rule stands so a future one is out of scope on sight.
- `Ericsson/` — work notes, not coursework.
- `KTH/Kurs Mapp Mall/` — the empty new-course skeleton.

### `Filer/` is excluded from the tag index too

Out of scope is not enough on its own. Obsidian indexes tags from **every** Markdown file
it can see, so text inside a converted book or a Canvas download becomes a real tag in the
tag pane. Measured 2026-09-06: of the vault's 69 distinct inline tags, **52 existed only in
`Filer/` files** — 42 `#page-N-M` OCR anchors, `#include` 15 times from a C code listing in
*Data Communications and Networking*, and postal-address debris such as `#633/EC/US`. Not
one of them overlapped with a tag used by a real note.

The mechanism is `userIgnoreFilters` in `.obsidian/app.json` (Settings → Files and links →
Excluded files). `MetadataCache.getTags()` skips ignored paths and the tag pane is built
from it, so this is the **only** setting that keeps a junk tag out of the pane — the
setting's own description never mentions tags. The two entries the audit requires are:

```json
"userIgnoreFilters": [
  "/(^|\\/)Filer\\//",
  "/Meta\\/Obsidian Plugins\\//"
]
```

The live setting also carries `/excalidraw/` and one filter per `Instuderingsfrågor` note — 7
filters covering 112 of 673 `.md` files on 2026-09-06. Extra entries are allowed; a filter that
matches **nothing** is the defect, and `Get-ObsidianExcludes.ps1` reports it.

A filter wrapped in `/…/` is a case-insensitive **regex** matched anywhere in the path;
anything else is an anchored **prefix**. That distinction is why a bare `Obsidian Plugins/`
sat in this vault's settings matching **zero** files — the real path is
`Meta/Obsidian Plugins/`. Write path fragments as regexes.

Enforced by the audit's `tagIndexNotExcluded` check and reported by
`Meta/Obsidian Plugins/Scripts/Get-ObsidianExcludes.ps1`, which also flags any filter that
matches nothing. **Dataview does not consult this setting at all**, so
`Atlas/Vault Health Report.md` carries its own `!contains(file.folder, "Filer")` guard on
every query. Links, embeds and backlinks are unaffected — drawings still render. See F67.

## 7. Adding a new course or note

1. Create the course folder as `KTH/<Year Season>/<CODE Course Name>/` and copy
   the category subfolders from `KTH/Kurs Mapp Mall`.
2. Add `_index.md` from the index template.
3. Create notes from the templates in `Meta/Obsidian Plugins/Templates`; they
   already emit standard-compliant tags.
4. Tag each note with its type, course code, subject, `KTH`, and `year<YYYY>`.

### Dropping a finished course

A finished course's material is dropped rather than kept — `.kiro/steering/product.md` records the
author's reason — and that is **two** steps, not one:

1. Remove the course's notes, `_index.md` included.
2. Remove the **course folder itself**, and the four category folders inside it.

Stopping after step 1 leaves a folder that still looks like a course, so the audit reports
`courseMissingIndex` for it and `courseMissingFolder` once per missing category folder. That happened
with `SF1686 Flervariabelanalys` on 2026-10-25: an emptied folder produced 1 + 4 findings.

**Only the switch-less audit will tell you.** Those two checks are exactly the ones `-ContentOnly`
skips, because git stores no empty directory (`traps.md` T5), so the pre-push hook and CI both stay
green while the local audit is red. Run
`Vault-Audit.ps1` with no flags after dropping a course.

**And check again a few minutes later.** Drive restored this very folder once, empty and with its
original creation timestamp, eighteen minutes after a deletion the audit had already confirmed clean.
A second deletion held. If one keeps coming back, delete it from drive.google.com
(`.kiro/steering/environment.md`).

Git keeps the removed notes in history, so the deletion is recoverable; name the commit in the backlog
entry so the recovery point is findable.

**Files directly inside a `Filer/` folder are covered by no subfolder rule.** Added 2026-10-31. The
exclusions above all name a subfolder - `Canvas/`, `Webbsidor/`, `Eget arbete/`, `Källor/` - so a file
at `Filer/`'s own root falls through every one of them. `Filer/_AI-GUIDE.md` is therefore named
explicitly in `.gitignore`. It is still an **authored and maintained** file under the rule above; it
is excluded because it is a local navigation aid carrying material drawn from the thesis proposal, not
because it is third-party. Before adding any other file directly under `Filer/`, add a rule for it in
the same change and prove it with `git check-ignore -v`.
