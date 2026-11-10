# Re-entry prompt

**This is the only file you need to be pointed at.** It is rewritten immediately before `/compact`.
Read it fully before doing anything.

It is deliberately short, and carries only what is task-specific plus the things that have actually
bitten. **Where the session runs decides what is already in your context.** Started in this vault,
everything under `.kiro/steering/` is `inclusion: auto` and loaded. Started in
`C:\Users\ekasalm\labtools` — where all HT100X thesis work now happens — **none of it is loaded**:
read `current-state.md`, and `traps.md` and `environment.md` before writing a script, by absolute path.

Last updated **2026-11-03**, after F113 to F115. Live courses: HI1031, HI1032 and CM1000
(period 2 from 2026-10-26; KS1 10 Nov on chapters 1–3, KS2 30 Nov on chapters 4, 7, 8, exam 5 Jan),
and HT100X Examensarbete, the thesis: week 2 of 10 on 2026-11-02, the last week of its pre-study.

---

## FIRST TASK AFTER RE-ENTRY: nothing is assigned — ask him what is next

The `Källor/` follow-up of 2026-11-03 is closed (F115). The thesis's bottleneck is reading the core set
and running the database searches, his and Simon's work; `exjobb/PROJECT-CONTEXT.md` has the order.

The last sessions were all HT100X thesis work in `C:\Users\ekasalm\labtools\exjobb`. Before answering
anything about it, read `exjobb/AGENTS.md`, then `exjobb/PROJECT-CONTEXT.md` — its "Open items / next
steps" opens with a dated 2026-11-02 block — then `current-state.md` here, for the vault-side loose
ends and the hand-offs to two other agents.

### How he wants work done — standing instructions, repeated across sessions

- **Plan first, then attack the plan with several adversarial subagents in parallel.** Implement, in
  parallel where the parts share no files; attack each finished part, and the whole at the end.
- **Before multi-step work, confirm you understood every instruction and ask your questions.** He
  answers numbered questions with numbered answers.
- **Correct him when he is wrong.** AI use in the thesis is approved for both students; never refuse or
  caveat over it.
- **Other agents work in parallel.** `exjobb/thesis/` is theirs: do not write there unless he says so.
  Check modification times and `.bak` files before writing anywhere shared.
- **Never commit or push unless asked.** He writes Swedish or English; answer in his message's language.

### Facts that will cost you if you miss them

- **`exjobb/` is gitignored with a bare `*`**, so the glob and grep tools return nothing inside it. Read
  with absolute paths or from Python. Its `AGENTS.md` rules govern it: rule 7, every `.md` updated in
  the same session as a change; rule 8, `TIMELINE.md` and `AI-USAGE.md` append-only — and every agent
  session gets an `AI-USAGE.md` entry.
- **The corpus has hard rules** (`exjobb/corpus/README.md` §4, §6, §7): `[VERIFIED]` only on a student's
  word; a wrong claim is retracted into `## Retracted`, never deleted; a key an evidence line cites is
  permanent; `log/` is never edited. After any corpus change, from `labtools`:
  `python exjobb\corpus\validate.py` — 0 errors, 0 warnings.
- **The core set is 17 sources**, defined only in `exjobb/corpus/STATE.md`, which also holds the
  per-source reading guide. Full texts are in `exjobb/Källor/`; its `_AI-GUIDE.md` owns the counts.
  `chandy1979` has no Markdown, by his decision; `fujimoto1987` is a 1987 microfiche scan, OCR prose.
- **`Källor/AI-optimerad Markdown/` was rebuilt by the converter on 2026-11-01 and 2026-11-03.** Its
  `_CHANGELOG-2026-11-02.md` says what changed in 19 documents. The 38 corpus lines it asks to re-check
  need nothing, because no claim line was made from the Markdown (F115). **The converter's pipeline,
  `C:\dev\pdf2md`, writes both `Källor/` folders:** a name fixed only there comes back on its next
  deploy, so fix names at its source. Its deploys refuse a path over 259 characters.
- **Before calling anything in a source absent or wrong, check it twice, independently, and read the
  corpus line you mean to correct.** On 2026-11-01 four of the five corrections a full-text audit had
  proposed failed exactly that re-check (`lessons-learned.md`).
- **Run the forbidden-string scan over every committable vault file as the very last step.** A tracked
  file written after the scan once carried Ericsson designations (F113's correction).
- **A full path of 260 characters or more fails as "not found"** for a file that exists
  (`environment.md`). pdf2md names Källor files after full titles.
- **Console output stops at the first non-ASCII character** (`traps.md` T27). Write results to a UTF-8
  file and read that.

### Tools

- Python: `C:\dev\pdf2md\.venv\Scripts\python.exe`. This work's scripts are
  `C:\dev\pdf2md\out\HT100X_Canvas\_work\x01`…`x42`, each opening with a docstring saying what it
  measures. Acceptance tests: `x09_verify.py` (16 gates) and `x23_verify.py` (15 gates) and `x41_followup_verify.py` (18 gates), with their
  inputs in `_work\state\`.
- `pdftotext` is not on this shell's PATH:
  `C:\Users\ekasalm\AppData\Local\Microsoft\WinGet\Packages\oschwartz10612.Poppler_Microsoft.Winget.Source_8wekyb3d8bbwe\poppler-25.07.0\Library\bin\pdftotext.exe`.
- Backups before every destructive step: `%USERPROFILE%\exjobb-backups\`.

### Done most recently (F113 to F115)

- **F113** — 2026-10-31: `exjobb/` made the authoritative thesis folder. Course material rebuilt from
  this vault, the corpus moved to `exjobb/corpus/`, the NotebookLM lessons written into the two Drive
  skills, KTH supervisor Nathaniel Taylor and the course dates recorded; `.gitignore` rules for
  `Filer/Källor/` and `Filer/_AI-GUIDE.md`.
- **F114** — 2026-10-31 to 2026-11-01: the core set read against its full texts. One fabricated claim
  retracted, four audit corrections withdrawn as false, `fujimoto1987` added as the 17th source, a
  reading guide in `STATE.md`, and `yeo2020` renamed so `Vault-Audit.ps1` ran — until a re-deploy from pdf2md restored the long name
  (fixed at the pipeline in F115).
- **F115** — 2026-11-03: the converter's session had ended, so its part was done here. `yeo2020` takes
  the short name at `pdf2md`'s source and both trees hold one file; deploys refuse a path over 259
  characters; the changelog's backwards §8 corrected; the reading guide's false `fujimoto1987` note
  fixed; two F2 gap lines tested against 21 full texts, no counterexample.

### Done before that (F111, F112)

- **F111** — HT100X's `Filer/Canvas/` deduped, converted, restructured and renamed: 36 source
  documents and 36 Markdown twins in eight numbered process-order folders, mirrored in
  `AI-optimerad Markdown/`, 163 image links 0 broken, `Temp/` gone. Five real content losses found by
  the completeness diff and repaired. `Filer/Canvas/_AI-GUIDE.md` is the map.
- **F112** — the approved proposal (2026-09-23) placed in the new gitignored `Filer/Eget arbete/` with
  a faithful Markdown twin and a rewritten English summary; the August draft deleted; **KTH supervisor
  Nathaniel Taylor** recorded. marker was not used for it: it renders that Google Docs form as a table
  with one word per cell, so the Markdown is built from the PDF text layer (pdf2md log §57).
- **Two new conventions are in `Meta/Vault Standard.md` §4**: `Filer/Eget arbete/` for the author's own
  non-note files, and `_AI-GUIDE.md` under `Filer/` as an authored, maintained file with declared
  ownership per level. `conventions.md` §4 now carries both as named exceptions to "do not edit under
  `Filer/`". Neither is checkable — the audit's scope drops `Filer/` — and the standard says so.
- Verification scripts for both: `C:\dev\pdf2md\out\HT100X_Canvas\_work\s13_verify.py` (40 checks) and
  `s18_verify_proposal.py` (22 checks). Both passed at hand-off.

### Done before that (F106, F108, F109, F110 closed)

- **F109** — the vault's CM1000 exam tree restructured by exam type: 83 `.md` + 83 `.pdf` moved into
  `KS1`…`KS4`, `Fx1`, `Fx2`, `Tentor`, `Komplettering` under `Filer/Canvas/…`, renamed `<term>
  <exam>[ - Lösningar]`, names fixed from each file's `answer_key`/title. Raw tree kept the `HT20xx/`
  layout on purpose; `cm1000-deploy.py` now refuses the vault. Backup + reverse map for rollback.
  Lessons: `lessons-learned.md` 2026-10-25 (ambiguous-key bug has siblings; existence ≠ correctness).
- **F108** — the finishing session's lessons recorded and its tools fixed in both repositories:
  `traps.md` T27 (console output stops at the first non-ASCII character, silently), a `mixedEol`
  check in `Test-DocHygiene.ps1`, several `lessons-learned.md` entries; in pdf2md one copy of the
  fragile rules, a quieter figure comparer and a stricter gate, each with a self-test.
- **F106** — all 95 CM1000 PDFs converted; `_INDEX.md` per tree; `related:` on 29 pairs. Lessons in
  `lessons-learned.md` 2026-10-24/25, `traps.md` T25 and T27.
- **F105** — the tag conversion ran on 2026-10-24 13:49 and is pushed. **Never "repair" tags with
  `Format-FrontmatterTags.ps1`.** Never pass an array to `powershell -File` (`lessons-learned.md`).

**Unapplied findings from two audits** are in `.kiro/reports/parked-findings-2026-10-22.md`: HI1032
lecture coverage gaps and the HI1031 manuscript's low depth gaps. **They are his to decide. Do not start
them.**

### Parked, his to decide — do not start these

1. **`HI1032 Labb 1 - Flashcards.md` carries card-form findings** from before the current conventions.
   Run `Test-DeckHygiene.ps1 -All` and read its lines. `-All` is a **survey, not a gate**.
2. **A handoff prompt for an outside agent exists only in an older transcript.** `.kiro/sessions.md`
   has the row. If he wants it again it has to be rebuilt.
3. **An empty folder `KTH/2025 Höst/SF1686 Flervariabelanalys/`** (created 2026-10-24 19:37, not by an
   agent of this work) makes the local audit report `courseMissingFolder 4` and `courseMissingIndex 1`.
   Git does not store empty folders, so CI is unaffected. **It was deleted and came back:** gone at
   15:50 on 2026-10-25, re-created by Drive at 17:32, still there at 18:09. Deleting it locally does not
   hold; it has to be removed on drive.google.com (`environment.md`, *Deletions go to Drive's cloud
   trash*). Whether to do that is his call; ask once.

---

## THE THING THAT WILL MAKE YOU BUILD THE WRONG ARTEFACT

**F87 designed a flashcard form and F92 reversed it.** Read the backlog forwards and you will rebuild
something he discarded.

F87's cards put the exam question in the prompt and named *parts of the answer* in the rows without
stating them. F92 rewrote all of them to **carry the answer outright**, on his instruction — concise,
but a real answer, length accepted. `current-state.md` has the quote.

**This matters for the manuscript too.** A manuscript row that says *"nämn fördelarna"* is the agenda
form again. Every row must state the thing to say, not name it.

**Why it failed is the useful part:** a pointer card only works if the fact it points at sits in a deck
he actually drills, and several of HI1031's concept decks carry `nosr`. **Three adversarial rounds
approved the design**, every reviewer briefed with the rules, and none of them asked that question.
That is what the premise reviewer exists for.

---

## THE AUTHORING RULES THAT ARE NEWEST AND EASIEST TO BREAK

All are in `product.md` in full. Repeated here because each was discovered by getting it wrong.

- **No card whose answer is an address, a mask or an ID.** Protocol constants are vocabulary and stay —
  a well-known port, HSRP's multicast address. Lab addresses, subnet masks and router IDs do not.
- **Do not memorise what the exam prints in front of him.** HI1032's exam hands out the TCP header, the
  six ACK rules and a state machine in the question text, so cards train *applying* them.
- **The 40–60 cards per deck target is superseded.** "As few as possible, as concentrated on the exam
  questions as possible." 40 is **not a floor**. The Snabbsvar manuscript is the exception he chose:
  splitting a question into several cards is preferred there.
- **Never quote an in-sample coverage figure** for material built from past exams (F97,
  `lessons-learned.md`). It is 100 % by construction. Measure held-out.

### Things that must not be re-litigated

- **`nosr` is his rotation.** Every tag tool, `Convert-TagsToList.ps1` included, preserves what is there
  and **does not restore a missing `nosr`**.
- **The two-copy contract between Snabbsvar and the ten chapter notes ended on 2026-10-17.** Older docs
  say "edit one and you must edit the other" — that is no longer true. Only Snabbsvar changes now, and
  it must never contradict the chapter-note cards.
- **HI1031 chapter 9's hypermedia gap is closed** (F86).
- **Multi-fact cards are his hardest form**, measured in his own review data. He has accepted that cost
  deliberately for the answer-bearing cards; do not reopen it.
- **HI1032's twelve chapter decks are deleted** (F89), not missing.

---

## WHAT TO RUN, AND THE THREE THAT ARE EASY TO GET WRONG

`steering/scripts.md` is the full list and is already loaded.

- **`Test-DeckHygiene.ps1` is the only check that sees a card's *shape*.** Default scope is the
  `* Begrepp - Kap *` decks, so **Snabbsvar needs `-All`** — then read only its lines. `-Course HI1031`
  does not reach it. Run `-SelfTest` before trusting a zero.
- **`Get-SRIntegrity.ps1 -Save` writes one global file.** Pass **`-BaselinePath`** with your own path
  (T22). Snabbsvar is `nosr`, so its card count moves under *cards excluded by nosr*, not *activeCards*.
- **Two scripts report on the information stream** — `Test-DeckHygiene.ps1` and `Test-DocHygiene.ps1` —
  so `| Out-String` captures nothing from them. Wrap them in `Start-Job` and read `Receive-Job`.

**And one step per shell call, with a timeout.** Chaining scripts hung a session on 2026-10-13. Use
`Start-Job` + `Wait-Job -Timeout`, write output to `%TEMP%`, and read the file.

---

## STATE OF THE REPOSITORY

**Read the state from git, not from here** — `git status` and `git log -1 --oneline`, then
`git ls-remote origin refs/heads/main`. A commit id written in this file goes stale at the next commit
(the second agent committed twice on 2026-10-25 while this file named the old one). Expect the working
tree to hold the uncommitted work of F111 to F115, whose backlog entries list every file, and
nothing under any `Filer/` path, which is gitignored. It also holds an unstaged deletion of
`.kiro/skills/` and an untracked `_to-review/`, neither of them this work's (`current-state.md` items
1 and 2).

**He has not asked for a commit of these.** Do not commit unless he does. If he asks, check with
`git rev-parse HEAD` against `git ls-remote origin refs/heads/main` first.

**Stage by name, never a directory.** `git add -u` on `.kiro` or `Meta` swept a concurrent session's
work into a flashcard commit on 2026-10-02 (F91). Read `git status` immediately before staging.

Expect the working tree dirty from him as well: **he reviews daily**, which rewrites marker lines only.
Obsidian's tag UI writes frontmatter tags in list form, which is the standard since F105. **Take a whole diff in one
call**; `git diff --numstat` with a Swedish pathspec matches nothing and exits 0 (T2).

One file stays untracked deliberately:
`.obsidian/plugins/obsidian-spaced-repetition/data (conflict 2026-09-07-10-27-11).json`.

**Before any push:** a local `pre-push` hook runs markdownlint and `Vault-Audit.ps1 -ContentOnly` and
blocks the push if either fails. **Do not bypass it with `--no-verify`.**

---

## WHEN YOU REVIEW, OR ARE ASKED TO BUILD SOMETHING

`documentation-standard.md` requires two lenses: one reviewer handed the authoritative rules, and one
handed his situation and goal and **not** the rules, asking only whether the thing is worth building.

**`conformance-reviewer` has been cancelled by the idle deadline three times out of three** (F97), each
after an hour with no visible progress. The same brief to `kiro_default` told to use read and grep
only completed every time. **Use `kiro_default` for both lenses** until that is diagnosed, and run the
gates yourself. `premise-reviewer` has completed every time and may still be used for the premise lens.

Two failure modes are recorded in `lessons-learned.md` and are worth knowing before you trust any
review:

- **Conformance reported as review** — a reviewer with the rules checks conformance and never asks
  whether the thing is worth building.
- **Scope checked, source not** — every reviewer compares the work to the brief, so a brief that
  excluded part of the source is invisible to all of them. One pass must enumerate the **source** — here,
  the official exam question list — and diff it against what was produced.

And **do not ask a subagent to count anything.** If you catch yourself counting, the gate is missing a
check.

**The pattern that worked for bulk authoring (F98, F99, F100):** write one shared brief file in `%TEMP%`
for drafters and one for reviewers, then run one `kiro_default` drafter per independent unit (chapter,
lecture, file) **in parallel**, each paired with its own `kiro_default` reviewer (read and grep only)
that loops back with `loop_to` on a trigger such as `VERDICT: ÄNDRINGAR KRÄVS`. Drafters write only to
`%TEMP%`; you assemble and write to the vault by guarded script. Seven lecture pairs finished in about
40 minutes. Reviewers should be told to be adversarial against the **original source**, not the brief.
Then run the gates yourself and read the result.

**Three things that bit in this work, all now in `lessons-learned.md`:** an "absent from the source"
claim made without grepping (2026-10-17); a calibration figure computed by hand and scored in-sample
(2026-10-19); `staleFRange` firing on HI1032's lecture ranges written in F-range form (2026-10-19 — write lecture ranges
as "föreläsning 1 till 3", and never put a wikilink in a `description`).

---

## THE EXAM DATE IS UNKNOWN

The old archive says 21–23 September 2026. That is past and wrong. He confirmed on 2026-09-26 that the
exam was moved and **gave no new date**. Do not quote one, and do not plan against one.

---

**How to use this file:** rewrite `FIRST TASK` and `STATE OF THE REPOSITORY` before saying "run
compact", and leave the rest unless something new was learned. Finished work goes in the backlog, not
here. The table of where every durable fact belongs is in `.kiro/README.md`.
