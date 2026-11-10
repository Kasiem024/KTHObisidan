---
tags:
  - meta
description: "Plan for the five exjobb tasks of 2026-10-31: delete two loose proposal files, rebuild course-material from the vault, dissolve query-notebooklm, delete the forstudie draft, and make exjobb/ the authoritative thesis folder."
---

# Plan — exjobb restructure, 2026-10-31

**Status: implemented 2026-10-31 (F113), verified by `x09_verify.py`, 16 of 16 gates.** Two defects it left, a failing `validate.py` and 20 dead relative links in `corpus/`, were found and repaired on 2026-11-01 (F114). The rest of this file is the plan as approved.

Round one: four lenses in parallel — conformance against `exjobb/AGENTS.md`, premise against the
author's goal, a measurement audit that re-ran every script, and a review whose only question
was irreversible loss. **Twelve findings, all acted on.** The two that mattered most: v1 would
have deleted `course-material/archive/`, which `AGENTS.md` says never to delete (D4a), and v1's
rollback made a false claim about the Recycle Bin that would have left the backup unverified
(§7).

Round two: a fix-verification lens and a *test-the-tests* lens. The first found two stale v1
strings and no substantive regression. The second **rejected §6**: four of ten assertions would
have passed on a broken result, two of them worded so as to pass on the exact failure they
existed to catch. §6 is rewritten as a table of expected values. That finding is the one worth
carrying forward, and it is recorded in `lessons-learned.md`.

Three claims the reviews raised were then tested mechanically rather than argued (§2).

The author gave five tasks in `C:\Users\ekasalm\labtools\exjobb` and answered eleven
clarifying questions across two rounds. This plan is the design those answers imply, with
every figure it rests on measured rather than assumed.

## 1. Goal and acceptance test

`exjobb/` becomes the single authoritative home for the HT100X thesis, optimised for an AI
agent. The author's criterion, verbatim:

> det viktiga för mig är att en ai agent ska enkelt kunna navigera igenom mapparna och
> filerna och hitta den info den vill ha och få all kontext den behöver

So the acceptance test is **navigability for an agent**, not tidiness. Concretely, an agent
dropped into `exjobb/` with no prior context must be able to:

1. find the front door without being told (`AGENTS.md`), and from it reach any subsystem in
   one hop;
2. resolve every path it reads, including paths written in the append-only logs **before**
   this restructure;
3. find which course document answers a given question without opening more than one guide;
4. learn where the general NotebookLM method lives, now that it is no longer in this folder.

Point 2 is the one a naive restructure fails, and §5.6 is the design for it.

## 2. What was measured

Every number below was produced this session by a named script, and each script is kept so a
reviewer can re-run it.

| Measurement | Result | Script |
|---|---|---|
| exjobb `course-material` `.md` vs the vault's 36 | 26 of 28 match at >= 0.60 (**18** at 1.000); 1 needs a look; 1 has no counterpart | `x01_compare_coursematerial.py` |
| the one 0.515 pair | older Canvas export; **9** distinct words only in the old, all stale ids and superseded course codes | `x01` + `x02` |
| report template `.docx` across the two trees | **byte-identical**, md5 `0abcb860cb5a776db51204266555d2fd`, 172 439 bytes | `x02_residual_checks.py` |
| `assets/` | exjobb 115 files / 111 md5; vault 163 / 160; exactly **2** md5 exjobb-only, both from the superseded KTHB 2025 deck | `x02` |
| references in `exjobb/` that these tasks break | 137 text files scanned: T1 **16** hits / 10 files, T2 **119** / 21, T3 **78** / **19**, T4 **0**, T5 **32** / 18 | `x03_refscan.py` |
| the four skill copies | exjobb and vault `_to-review` **byte-identical** on all 6 method files; Drive `Skills` older on 3 and missing 3; Drive `Antigravity` a different 4 318-byte skill | inline hash table, §5.4 |

**The 0.60 threshold is not load-bearing, which an audit confirmed.** The ascending scores are
0.097, 0.515, then 0.867 and upward. The cutoff sits inside an empty gap of 0.35, so every
threshold between 0.52 and 0.86 yields the same 26 / 1 / 1 split, and no threshold produces a
second file without a counterpart. The "no counterpart" band is **< 0.30**, and only
`README.md` at 0.097 is in it.

**`x03`'s T5 count of 32 is inflated and must not be quoted as work.** The pattern
`Nathaniel|Taylor` is unanchored, so it matches the publisher *Taylor & Francis* and an author
named *Gareth Taylor* in the corpus logs, plus the supervisor lines of two example reports.
That is `traps.md` T3's substring bug — which this plan cites for the forbidden-string scan in
§6.9 and failed to apply to its own scan. The real work is **2 hits in `PROJECT-CONTEXT.md`
and 6 in `TIMELINE.md`**, all verified by eye.

**Two of those numbers were wrong on the first attempt, and both failures are instructive.**

- Matching the two course trees on the `source_file` frontmatter key scored **0 of 28**. That
  was a *broken test*: exjobb records its own former filename there, the vault records the
  renamed PDF. The fix was to match on body word sets. A 0-of-28 that reads as "nothing
  matches" is exactly the shape `traps.md` T3 warns about — treat an extreme count as a
  suspect measurement.
- Scanning for references to the draft with the pattern `forstudie-rough-draft` returned
  **0**, and `f.rstudie` returned **39**. The references in these docs are spelled
  `förstudie`; the filename is ASCII. Per `traps.md` T17, "absent" was confirmed with two
  more differently-shaped tests (`rough.?draft` = 2, both inside the draft itself) before
  being believed.

**Three claims the review raised were then tested mechanically** (`x04_test_claims.py`), so the
plan rests on measurement rather than on the reviewers' or my reasoning:

| Claim | Result |
|---|---|
| `agyComms.md` is a byte substring of `corpus/log/R38-query.md` | **TRUE**, raw and EOL-normalised. 65 798 of 106 162 bytes. D3 may delete it |
| `corpus/.archive-hashes` exists and is the only hidden entry | **TRUE**, 3 139 bytes, and it is the sole dotfile under the folder. The backup and the manifest must include it |
| exjobb retires the three example proposals while the vault files them as current | **TRUE**. `archive/` holds `Exempel på förslag…1.md`, `Förslag på examensarbete 2015.md`, `förslag3.md`; the vault has all three under `02 Förslag på examensarbete\` |

## 3. Constraints, and the hazards each one creates

| Constraint | Source | What it forbids |
|---|---|---|
| `TIMELINE.md` is append-only | `exjobb/AGENTS.md` rule 8 | Editing its **16** stale path references. They are superseded by a new entry, never rewritten. |
| `AI-USAGE.md`'s log is append-only | its own header | Same, for its ~16 `query-notebooklm/corpus/...` output references. |
| Every `.md` in the folder is updated in the same session | rule 7, verbatim: *"If you rename or move a file, fix every path that references it"* | Finishing with any dead reference in a non-append-only file. |
| `thesis/` is left alone | the author, 2026-10-31 | Moving, renaming or restructuring anything under it. **Prose fixes to its docs are still required** by rule 7 — see §5.1. |
| The repo survey is Ericsson-internal | `documentation-standard.md`, "secret is wider than a credential" | Any flow of `research/2026-10-25-repo-survey.md` content into the public vault. |
| Another agent is in the vault | the author, and `git status` | Writing anywhere in the vault outside the three named files in §5.5. `Filer/Källor/` is explicitly his. |
| The vault's own skills are mid-move | `git status`: `.kiro/skills/` deleted unstaged, `_to-review/` untracked, nothing committed | Treating the vault as a stable home for the canonical skill. |

**Hazard not covered by any rule above.** The vault's `Filer/Källor/` was **not gitignored**
and held five copyrighted papers in a public repository. Fixed before planning, at the
author's instruction: `.gitignore:23` now carries `**/Filer/Källor/`, verified with
`git check-ignore -v` on two of the five files plus `desktop.ini`. The `Filer/Eget arbete/`
rule moved to line 54 and still resolves. This is recorded here because it is the one change
already applied.

## 4. Design decisions

Each is a choice the author delegated, with the reason it beat the alternative.

**D1 — the corpus moves to `exjobb/corpus/`, keeping the folder name.**
Alternative considered: `exjobb/literature/`. Rejected because the word `corpus` appears in
dozens of cross-references as `corpus/STATE.md`, `corpus/SEARCHES.md` and so on; keeping the
leaf name means only the `query-notebooklm/` prefix has to be dropped, which is a
one-pattern rewrite instead of a two-pattern one. Fewer edits is fewer chances to break a
link.

**D2 — `LOCAL-ADAPTATION.md` moves to `exjobb/corpus/` and keeps its filename.**
**Reversed after review.** The first draft renamed it to `METHOD.md`, which would have forced
edits to two user-visible error strings in `validate.py` and four prose citations, for a
cosmetic gain. Both the premise and the conformance lens called it churn on a working script.
Keeping the name means every `../LOCAL-ADAPTATION.md` reference loses only its `../`, and
`validate.py`'s strings need the same one-token edit rather than a rename. Section numbers are
untouched for the same reason. A header line is added saying the method it adapts now lives in
Drive, and warning that the file must **not** be trimmed later on the belief its content
"moved" — §5.4 copies generic findings out, it does not remove the local record.

**D2a — the author has resolved which copy is master.** Asked on 2026-10-31 and answered:
*"glöm servern, denna lokala mapp är den riktiga nu."* So `C:\Users\ekasalm\labtools\exjobb`
is authoritative and the Linux server copy is abandoned. Two reviewers raised this
independently, so it is recorded here rather than left to inference. **One caveat they
surfaced:** `PROJECT-CONTEXT.md:380` holds a legitimate `scp` command for fetching from the
server. "Correct every server path" must not rewrite that line — it documents how material got
here, which is history, not instruction.

**D3 — `agyComms.md` is deleted, but only after proving redundancy as a byte substring.**
`research/2026-10-29-antigravity-notebook-evaluation.md:81` and `log/R38-query.md:1032` both
claim R38's log holds an exact copy. **The plan does not trust that claim.** The review
sharpened the test twice:

- The assertion must be **byte containment** — the normalised bytes of `agyComms.md` appearing
  as a contiguous substring of `R38-query.md`. A line-set, section or fuzzy match can pass on a
  *near* copy and would then delete the only verbatim record of that Antigravity session,
  including tool calls and local-file reads that R38's read-only prompt would not itself have
  produced.
- `agyComms.md` sits at the folder root, **outside** the `corpus/` manifest of §6.2, so unlike
  every other moved file it has no second net. If containment fails by even one byte the file
  is moved to `exjobb/corpus/` and kept.

**D4 — `course-material/` is rebuilt with the vault's eight numbered folders, one shared
`assets/`, and a recreated `archive/`.** `.md` and `.docx` are copied; `.pdf` and `.pptx` are
not. Reason: the folder exists for an agent to read, the `.md` are the AI-optimised renderings
of those same PDFs, and the three `.docx` are the files a human writes in. This drops roughly
20 MB that no agent can read. The guide states this so nobody later reads the absence as a gap.

**D4a — `archive/` must survive, and the first draft of this plan deleted it.**
Found by the conformance lens, severity HIGH. `AGENTS.md`'s folder map says of that folder:
*"Never delete; move here and note it in the guide."* The first draft rebuilt only the vault's
eight folders, which would have breached an explicit standing instruction.

Worse, it would have done so **silently and in the wrong direction**. The three files in
`archive/` are example proposals that were moved there on 2026-10-27 *because the proposal
phase ended*. The vault files those same three documents as **current** material in
`02 Förslag på examensarbete`. So a straight copy of the vault tree would have promoted
deliberately retired material back to live status, and §6's gate would have passed, because it
counted 36 `.md` and never asked where they sat.

The rebuild therefore places the three example proposals in `course-material/archive/`, not in
`02`, and the guide restates both their retired status and the never-delete rule. The
verification asserts the folder exists and holds exactly those three.

**D5 — the new guide merges both existing guides, and must carry four judgments, not one.**
The vault's `_AI-GUIDE.md` owns routing; the old exjobb `README.md` owns per-file judgments the
vault has never recorded. The first draft protected only the first of these. All four are
required, and each is asserted by the verification:

1. **`Semianarium 1`'s printed schedule (17/3–10/6) belongs to a period-4 cohort**, not to this
   thesis, which runs in period 2. A reader who trusts that schedule plans against wrong dates.
2. **`archive/`'s provenance and the never-delete rule** — why those three files are retired,
   and what to do with a file that becomes irrelevant later.
3. **The per-example relevance notes**, which tie each example thesis to *this* project:
   `Exempel3-1` is the closest in domain (telecom, industrial); `ExamensrapportFINALGaisRobin`
   §7.5 is the model for the non-technical discussion this report must contain; `Slutgiltig+
   Rapport` is a performance-measurement method, which is what the benchmarks need.
   These are reading recommendations no amount of file renaming reproduces.
4. **The authority rule: if a conversion and the KTH original disagree, the original wins.**

Written in English, matching the rest of `exjobb/`.

**D6 — the canonical NotebookLM skill is `G:\My Drive\Jag\Gemini\Skills\query-notebooklm`.**
The vault copy is in an untracked staging folder whose tracked predecessor is deleted but not
committed, so it is the least stable of the three. The vault gets a pointer file instead of a
copy, which satisfies both halves of the author's instruction: a vault agent can still find
the method, and there is no second copy to drift.

**D7 — the Antigravity skill is updated separately and is not merged.** It describes
autonomous MCP operation against a 38-tool server; the other describes a human relay. They
are two modes, not two copies. Only the MCP-specific findings from R37 and R38 go there.

## 5. The work

### 5.1 Task 1 — delete the two loose proposal files

Delete `proposal/Scopus - Scopus AI.pdf` and `proposal/overleaf_errors.txt`.

Edits required, from the T1 scan (16 hits, of which 12 are unrelated mentions of the Scopus
*database* in course material and corpus docs and must be left alone):

- `AGENTS.md:65` — remove the bullet naming both files.
- `PROJECT-CONTEXT.md:279-280` — remove the sentence naming both.
- `thesis/README-TEMPLATE.md:314` — **this one is not a deletion.** It cites
  `../proposal/overleaf_errors.txt` line 3 as evidence for a `\write18` instruction. Deleting
  the file would strand a claim whose evidence no longer exists, so the quoted line is inlined
  and the pointer removed. This is a prose fix inside `thesis/`, which the author's "leave
  `thesis/` alone" is about layout, not about rule 7's requirement that no reference dangle.
  **Flagged for the reviewers: if this reading is wrong, the alternative is to keep
  `overleaf_errors.txt`.**
- `TIMELINE.md` — one appended dated entry. No existing line edited.

### 5.2 Task 4 — delete the forstudie draft

Delete `forstudie-rough-draft-2026-10-29.md`. Confirmed by three differently-shaped searches
that **nothing references it by name**, and `AGENTS.md`'s folder map does not list it — so it
is an undocumented root file, and deleting it also removes a standing rule-7 defect. One
appended `TIMELINE.md` entry.

### 5.3 Task 3 — dissolve `query-notebooklm/`

The folder is deleted. Its contents go three ways.

| Content | Destination | Why |
|---|---|---|
| `SKILL.md`, `SYNTHESIS.md`, `references/*.md` (6 files) | **deleted** from exjobb | byte-identical copies exist elsewhere; these are the duplicates the author does not want |
| `corpus/` entire, dotfiles included | `exjobb/corpus/` | the thesis's own literature record |
| `LOCAL-ADAPTATION.md` | `exjobb/corpus/LOCAL-ADAPTATION.md` | local application record, name kept per D2 |
| `agyComms.md` | deleted **iff** byte containment in R38's log is proven, else `exjobb/corpus/` | D3 |
| the generic learning inside the two large files | woven into the Drive skill, D6/D7 | the author's task 3 |

Rewiring, from the T3 scan (78 hits / 19 files):

- `corpus/README.md` — **9** references, all `../SKILL.md`-shaped. Rewritten to name the Drive
  path and `LOCAL-ADAPTATION.md` in its new location.
- `corpus/validate.py` — **3**, two of them inside user-visible error strings. Only the `../`
  prefix changes, because D2 keeps the filename.
- `corpus/ingest.py` — **1**, a usage line.
- `corpus/STATE.md` — **2** to `../LOCAL-ADAPTATION.md §6`.
- `AGENTS.md`, `PROJECT-CONTEXT.md` — the folder-map and state entries.
- `research/2026-10-29-antigravity-notebook-evaluation.md` — **2**.
- `LOCAL-ENV-PROBE.md`, `LOCAL-SETUP-LOG.md`, `LOCAL-SETUP-REVIEW-2.md` — **4** between them.
  These are **dated measurement records** stating the corpus path did not exist at the time.
  They are left verbatim and covered by the path map in §5.6, because rewriting a measurement
  to match a later reality is the one thing a log must never do.
- `TIMELINE.md`, `AI-USAGE.md` — append-only; **not edited**, covered by §5.6.

### 5.4 Task 3, second half — update the skills

Measured state of the four copies:

| File | exjobb | vault `_to-review` | Drive `Skills` | Drive `Antigravity` |
|---|---|---|---|---|
| `SKILL.md` | 15 596 | identical | 14 644 | 4 318, different skill |
| `SYNTHESIS.md` | 31 391 | identical | absent | absent |
| `references/corpus-acquisition.md` | 53 413 | identical | absent | absent |
| `references/notebook-setup.md` | 15 732 | identical | 10 186 | identical |
| `references/reading-a-report.md` | 23 371 | identical | 19 936 | identical |
| `references/round-template.md` | 13 075 | identical | absent | identical |
| `LOCAL-ADAPTATION.md` | 41 296 | absent | absent | absent |
| `agyComms.md` | 65 798 | absent | absent | absent |

So the method files **have not diverged**. All new learning is in the two files no other copy
has, plus the corpus docs. The work is therefore not a file copy but an extraction: read
`LOCAL-ADAPTATION.md` §5 and §6 and the logs those rows cite, separate findings about **NotebookLM and the
tools** from findings about **this thesis**, and write the former into the skill.

Candidate generic findings already visible in `corpus/STATE.md`, to be verified against their
logs before use:

- every Gemini round must run in a **new chat**; R34 and R35 both ran in R33's chat and the
  state file records it as a defect;
- a chat answer about whether a source holds full text **is unreliable**: R30 answered
  "abstract only" for all 16 probed sources, and the author's own look found the full paper in
  13;
- the Antigravity MCP server exposes 38 tools, **does not ask before calling them**, and its
  chat tools **add turns to the notebook's own chat** — an observable side effect on the corpus;
- a notebook has a **300-source cap**, verified for this notebook.

The first two belong in the human-relay skill, the third in the Antigravity skill, the fourth
in both. The split is the deliverable, and every line written must cite the round it came from.

**Bounded, per §8.** The candidates are taken from `corpus/STATE.md` and
`LOCAL-ADAPTATION.md` §5–§6, which already summarise the rounds, and each is verified against
**the single log it cites** — not by reading all 38. A finding that cannot be traced to a named
round is dropped rather than researched.

### 5.5 Tasks 2 and 5 — rebuild `course-material/`, and make `exjobb/` authoritative

Rebuild: delete `exjobb/course-material/`, recreate it from the vault's
`Filer/Canvas/AI-optimerad Markdown/` — 36 `.md` in eight numbered folders plus the shared
`assets/` of 163 images — **move the three example proposals into a recreated `archive/`**
(D4a), add the three `.docx`, and write the merged guide (D4, D5).

Facts the vault holds and `exjobb/` lacks, to be written into `PROJECT-CONTEXT.md`:

- **KTH supervisor: Nathaniel Taylor.** `PROJECT-CONTEXT.md:43` says "unknown" and
  `TIMELINE.md:57-59` says "Do not assume. Ask." The author confirmed it on 2026-10-30. This
  is an external event, so it is also an appended `TIMELINE.md` entry.
- **The course dates, with years**: seminars 2026-10-26, 10-27 and 11-03; gensvar 11-27;
  seminar 4 12-02; to supervisor 2027-01-11; to examiner 2027-01-18; presentation and
  opposition 2027-02-01. `exjobb/` carries only a week plan.
- **`AGENTS.md`'s "How the user resumes work" is now wrong** — it tells the reader to start in
  `/home/kmshabbak/labtools`. The author has made this Windows copy authoritative (D2a), so
  that section and the front-door docs' server paths are corrected. **The `scp` line at
  `PROJECT-CONTEXT.md:380` is not touched**: it records how material reached this machine,
  which is history.

Vault side, three files only: `_index.md` and the two `_AI-GUIDE.md` files each gain one line
saying `exjobb/` is authoritative. Nothing is deleted. Nothing else in the vault is touched,
and `git status` is re-read immediately before writing, per `conventions.md` §6.

### 5.6 The path map — the part a naive restructure gets wrong

After this work, roughly **32** path references in `TIMELINE.md` and `AI-USAGE.md` will name
folders that no longer exist. That is **correct and required**: both files are append-only
records of what was true on a date. The failure mode is an agent reading
`query-notebooklm/corpus/log/R12-acquisition.md` in a 2026-10-12 entry and concluding the
record is lost.

So `AGENTS.md` gains a short **"Paths that moved"** table — old prefix, new prefix, the date,
and a sentence saying that entries dated before 2026-10-31 use the old names on purpose. One
table, at the front door, resolving every historical reference in the folder.

## 6. Verification

A single script, `x05_verify_exjobb.py`, kept next to the others.

**The second review round rejected v2's first version of this list.** Four of its ten
assertions would have passed on a broken result, because they checked *existence, count or
end state* where the thing that matters is *correctness*. Two were worded so as to pass on the
exact failure they were meant to catch. The cross-cutting fix is that every assertion below
names the **expected** value, not merely that something is there.

| # | Assertion | What it must not settle for |
|---|---|---|
| 1 | the four deletions happened; `query-notebooklm/` does not exist | — |
| 2 | `exjobb/corpus/` matches a pre-move manifest by **name and md5**, built **recursively and including dotfiles**; `evidence/` and `log/` asserted as non-empty subtrees | a manifest without `-Force` skips `corpus/.archive-hashes` (3 139 bytes, measured) and both sides still agree |
| 3 | `course-material/` holds 36 `.md`, 3 `.docx`, 163 assets **and the eight numbered folders each hold their expected `.md` count** | a flat copy of all 36 into one folder still totals 36 and would have passed |
| 4 | every asset link in every `.md` resolves **to a target under `course-material/assets/`** | the vault is on the same machine, so a vault-relative link resolves *by accident*; "resolves on disk" is the wrong test |
| 5 | `course-material/archive/` holds exactly the three example proposals, and none of them sits in `02 Förslag på examensarbete` | — |
| 6 | the merged guide names all 36 files and carries **all four** D5 judgments, each by a distinctive phrase normalised for line wrapping (`traps.md` T17) | naming 33 of 36 |
| 7 | every rewritten reference in `corpus/README.md`, `validate.py`, `ingest.py` and `STATE.md` points at its **expected** target — the Drive path, or `LOCAL-ADAPTATION.md` in its new location | a path rewritten wrongly that happens to exist still "resolves" |
| 8 | no dead reference anywhere in `exjobb/`, with `TIMELINE.md` and `AI-USAGE.md` exempted and the exemption itself asserted | — |
| 9 | `AGENTS.md` carries the path map; every "old" entry is absent from disk and every "new" entry present | — |
| 10 | `PROJECT-CONTEXT.md` names Nathaniel Taylor, no longer says unknown, **and `TIMELINE.md` carries the dated append that supersedes its "Do not assume. Ask."** | the path map resolves stale *paths*; nothing was resolving stale *facts*, so the folder would have contradicted itself |
| 11 | `PROJECT-CONTEXT.md`'s `scp` line is byte-unchanged | — |
| 12 | the skill locations are in their end state, the vault pointer resolves, **and every round citation written into a skill resolves to a real `R##` log under `corpus/log/`** | a finding citing a round that does not exist would pass an end-state check. This is the phantom-citation failure recorded in `lessons-learned.md` on 2026-10-31 |
| 13 | no Ericsson-internal identifier from the repo survey appears under the vault, each term anchored with `\b` per `traps.md` T3 | — |

Gates on the vault side: `Vault-Audit.ps1`, `Test-DocHygiene.ps1`. Note that
`markdownlint-cli2` reports `Linting: 0 file(s)` for anything under `.kiro/` because that path
is in its ignore list, so a zero there proves nothing (`traps.md` T4, T11) — `Test-DocHygiene.ps1`
is the only check that reads these plans.

## 7. Rollback

Full copy of `exjobb/` to `%USERPROFILE%\exjobb-backups\<timestamp>\` before the first
deletion, **including dotfiles**, with a file count and md5 manifest verified after copying.
**Not with `Copy-Item -LiteralPath '<dir>\*'`**, which copies nothing and reports nothing
(`traps.md` T25) — enumerate and copy per child, then count the destination.

**The backup is the only recourse, and the first draft of this plan said otherwise.** It
claimed deletions inside `exjobb/` go to the Windows Recycle Bin. That is false for the method
this plan actually uses: `os.remove`, `shutil.rmtree` and `Remove-Item` all delete permanently
and bypass the Recycle Bin. So the backup is not a convenience, it is the sole path back, and
the manifest check after copying is load-bearing rather than hygiene.

The backup lands on the same machine as the work. The author has abandoned the server copy
(D2a), so there is no second site; that is his accepted position, recorded here so it is a
decision rather than an oversight.

The vault's `.gitignore` edit is the only change on Drive, and Drive deletions go to cloud
trash rather than the Recycle Bin.

## 8. Sequencing, after the premise review

The premise lens accepted the design and challenged its **timing**, which is the finding worth
acting on: most of the navigational gain comes from three cheap items, while the largest work
item serves future projects rather than this thesis.

> `AGENTS.md`'s folder map already reaches every subsystem in one hop, so dissolving
> `query-notebooklm/` saves an agent zero hops. The real wins are the path map, the merged
> guide, and the filled context gaps.

It also noted that `PROJECT-CONTEXT.md` itself says to start reading now, with 116 sources
unread and ten weeks left, and that §5.4 means reading 38 round logs.

The author asked for all five tasks, so none is dropped. The response is to order the work by
value and to **bound §5.4** rather than let it expand: the generic findings are extracted from
`corpus/STATE.md` and `LOCAL-ADAPTATION.md` §5–§6, which already summarise the rounds, and
each candidate finding is verified against **the one log it cites** — not by reading all 38.

Order of implementation:

1. the context gaps — supervisor, course dates, the stale resume instructions (highest value,
   smallest cost, and they fix statements that are actively wrong today);
2. the four deletions, with the backup first;
3. `course-material/` rebuild and the merged guide;
4. the corpus move and the path map;
5. §5.4's skill extraction, bounded as above.

If anything has to be cut for time, item 5 is the one to cut, and that is stated here so the
decision is visible rather than implicit.

## 9. Open items for the reviewers

1. **Is inlining the `overleaf_errors.txt` quote the right call** (§5.1), or does "leave
   `thesis/` alone" mean the file should survive? The conformance lens verified the quoted
   line exists and reads `\write18 enabled.`, so the inline is faithful; the question is only
   whether the file should go.
2. **Does the path map belong in `AGENTS.md`** or in its own file? `AGENTS.md` is already
   12 884 bytes and the front door's value is that it is short.
3. Is there a reading under which deleting `agyComms.md` loses something the R38 log does not
   hold, **given** that containment is now asserted byte for byte?

Resolved by the first review round and no longer open: the `archive/` deletion (D4a), the
`METHOD.md` rename (D2), the master-copy question (D2a), the Recycle Bin claim (§7), the
inflated T5 count (§2), and the two miscounted figures (§2).
