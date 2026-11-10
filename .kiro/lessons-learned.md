---
inclusion: manual
description: The feedback loop. When something passed every check and was still wrong, it gets recorded here and the miss becomes a new rule. Read when a check turns out to have been insufficient, or before adding one. NOT auto-loaded - this file explains why the rules exist; the rules themselves live in .kiro/steering/.
---

# Lessons learned

Without this file, the rules stay exactly as smart as the day they were written. With it, every
miss makes them better.

This is **not** for violations the checks already catch — those are just findings, and they go
in `Meta/Vault Findings & Backlog.md`. This is for the cases where everything was green and the
result was still wrong.

## When to add an entry

- A check passed and the thing it was supposed to protect was broken anyway.
- A measurement produced a confident number that turned out to be false.
- A rule turned out to be wrong, or to have a case it did not cover.
- A doc said something that was true when written and silently stopped being true.

## Format

```markdown
## YYYY-MM-DD — short title

**What happened:** what was done, and what went wrong with it.
**Why the checks missed it:** which check should have caught this, and why it did not.
**Rule added:** the new or amended rule, and where it now lives.
**Lesson:** one sentence a future reader can act on.
```

---

## 2026-09-14 — the documented way to preserve a BOM could never have worked

**What happened:** `steering/environment.md` carried a three-line pattern that every writing script
here was meant to copy: read the file with `[System.IO.File]::ReadAllText`, set `$hadBom` from
whether the first character is `U+FEFF`, write back with `UTF8Encoding($hadBom)`. `traps.md` T9
recommended the same test. It cannot work. `ReadAllText` detects the BOM and consumes it as a
preamble, so the decoded string never begins with `U+FEFF`, `$hadBom` is always `$false`, and the
write strips a BOM that was present. Found while writing `Format-FrontmatterTags.ps1` by testing a
file with a real BOM rather than trusting the pattern: bytes `EF BB BF` then `hello` reads back
with length 5 and `h` first.

**Why the checks missed it:** nothing exercises it. `Test-ScriptHygiene.ps1` deliberately reports
write calls rather than verifying rule 3, because static analysis cannot prove a write is safe.
`Test-DocHygiene.ps1` checks for a BOM under `.kiro/` but never round-trips one through a script.
And the population hid it: **0 of 629 notes under `KTH/` carry a BOM**, so a stripping bug had
nothing to strip. The pattern was wrong for as long as it existed and could not have been noticed
from the vault's own state — only from a planted fixture.

**Rule added:** `environment.md` now detects the BOM from `ReadAllBytes` and says why the character
test cannot fire, and `traps.md` T9 records that the fix it used to recommend was itself wrong.
`Format-FrontmatterTags.ps1` uses the byte check and was verified across all four combinations of
BOM and line ending, each round-tripping unchanged.

**Lesson:** a documented code pattern is an untested assertion until something round-trips a
fixture through it; "0 of 629 affected" is why a wrong rule can survive indefinitely, not evidence
that it is right.

---

## 2026-09-14 — a check failed correctly and I drew the wrong conclusion from it

**What happened:** after pushing the vault, a local Quartz build was run to confirm the site still
built. It failed, fatally, on HI1031's chapter 16 note. That was reported to the author as *the
vault push has broken the site and the hourly deploy will fail*. **It had not.** The crash needs
CRLF line endings, and it only appeared because the site repo's `content` submodule is a separate
clone on a machine where `core.autocrlf=true`, so the checkout converted the file. CI checks out
on Linux, gets LF, and builds. A build pointed straight at the vault's own working tree processed
560 files and exited 0. The underlying parser bug is real and now documented — a `==highlight==`
spanning two or more CRLF line breaks kills Quartz's markdown parser — but the site was never at
risk, and the alarm was raised before checking which of the two copies had been measured.

**Why the checks missed it:** they did not. The build failed exactly as it should have, on the
bytes it was given. Nothing was wrong with the check; the error was in the inference from it. The
missing step was cheap and was skipped: comparing the file that failed against the same file in
the working tree, which would have shown 580 CR against 0 CR immediately. `traps.md` T5 and the
site repo's own T9 both already say that Windows and CI legitimately disagree about the same
commit — the pattern was documented and I did not apply it.

**Rule added:** `steering/environment.md` gains a section with the measured line-ending state of
this repository — index all-LF, working tree 668 LF against 37 CRLF and 3 mixed, no
`.gitattributes`, `core.autocrlf` set at system level — and the instruction never to conclude
anything about CI or the published site from a local build alone. It also records that a CR count
answers *"has this file been through a checkout here?"* rather than *"is this file damaged?"*,
which corrects how `Get-DeckPairCensus.ps1`'s CR figure should be read.

**Note against this file:** none of the four cases listed at the top covers this. All four are
about a check being too permissive, a figure being wrong, a rule being incomplete, or a doc going
stale. This was the inverse — a check that fired correctly and a conclusion that overreached it.
That is worth adding as a fifth trigger: **a check failed and the failure was attributed to the
wrong cause.**

**Lesson:** a failure tells you about the bytes you handed the tool, not about production; before
reporting a break, confirm which copy of the file you actually measured.

---

## 2026-09-10 — a number written once and never re-derived propagated into ten rows

**What happened:** the HI1031 exam-prep project kept a calibration table in
`.kiro/hi1031-tenta-reentry.md` mapping each chapter to its number of exam questions, card count and note
length. The chapter 1 row said **4 questions**. The exam file has **5** — the fifth asks what role IP and
RFCs played in the development of distributed systems. The wrong figure survived every context window for
the whole project and was used to derive that chapter's budget, its "lines per question" ratio, and by
extension the formula calibrated against all ten rows. It was found only when a reviewer was asked, in
passing, to confirm that question 5 was answered. It was: the note had covered all five all along. **The
material was right and the measurement of it was wrong** — the least visible way for a figure to be false.

**Why the checks missed it:** nothing checks a figure in a `.kiro/` doc against the source it summarises.
`Vault-Audit.ps1` does not read `.kiro/`; `Test-DocHygiene.ps1` checks encoding, whitespace and dead
script references there, not arithmetic. And the number was self-consistent: 4 questions × ~70 lines
matched the note's actual length closely enough that no downstream figure looked absurd. A wrong number
that produces plausible derived numbers has no symptom.

**Rule added:** two, both in `.kiro/hi1031-tenta-reentry.md`. The calibration table's chapter 1 row is
corrected to 5 questions. And more generally: **a count of things in an external file is re-derived from
that file, not copied forward.** The exam questions are read verbatim at the start of each chapter anyway —
the count must come from that reading, not from the table the reading is compared against.

**Lesson:** a figure that summarises another file needs a stated source and a re-derivation, because
self-consistency is not evidence — the surrounding numbers will happily agree with a wrong one.

---

## 2026-09-10 — the flashcard rule protected the data and blocked the owner

**What happened:** `conventions.md` §1 said "never strip an `<!--SR:-->` comment" without qualification.
During a review of all ten HI1031 chapters, seven cards in chapter 1's deck were found to serve no exam
question — but that deck was the only one carrying review history, so the rule appeared to forbid removing
them. The question was put to the author, who answered that history is not a reason to keep a card:
*"bry dig inte om ett kort har historik, om den inte är nödvändig kastar du den."* The rule had been read
as protecting the schedule from the author's own editorial decisions, which was never its purpose.

**Why the checks missed it:** this is not a check failure — `Get-SRIntegrity.ps1` would have caught any
*accidental* marker loss correctly. The failure was in the rule's wording. It described **what** must not
happen (markers disappearing) without saying **why** (incidental loss from sweeps, `--fix` runs and
regexes), so it read as an absolute prohibition and cost a round trip to the author.

**Rule added:** `conventions.md` §1 now has a named carve-out separating **incidental** loss, still
forbidden, from **authorised editorial removal**, allowed — with the three things that still apply:
delete the whole card block including its marker, prove the arithmetic from the per-file `-Compare`
lines, and require `raw_srComments` to fall by exactly the number of markers removed. It also says not to
ask again.

**Lesson:** a prohibition that does not say what it is protecting against will be over-applied; write the
failure mode into the rule, not just the forbidden outcome.

---

## 2026-09-07 — a document can be well-researched, confidently written and still unusable

**What happened:** two long Markdown documents arrived in `Downloads` and were considered as a skill or a
reference for this vault. *Training AI To Write Human-Like Text* (internally *"Detection, Artifacts, and
Evasion Strategies"*) and *Crafting AI Persona for Book Summaries*. Both read as authoritative: headed
sections, citation markers, tables of figures. Both were rejected.

Measured before deciding, which is what made the decision cheap: the first cites **46 unique domains, 19.6 %
academic, 63 % blog, vendor or Reddit, with 20 Reddit links**; the second **35 domains, 0 % academic, 57 %
blog, vendor or Reddit**. Then the disqualifying details. The first is an evasion manual — **35 uses of
evasion, evade, undetectable or bypass** — sourced simultaneously to detector vendors *and* to the humanizer
vendors selling against them, carrying an invented "Effectiveness" column, mangled citation markers, an
instruction to insert deliberate typos, and no engagement anywhere with detector false positives. The second
is about the wrong course entirely, mandates the Cornell method (a second note structure, against
`Meta/Vault Standard.md` §4), forbids verbatim quoting where this vault requires it, and instructs the AI to
invent study guidance.

The vindication came two days later. The corpus built to check the same topic properly contained one
experiment that actually tests the typo advice — 105 participants — and found the error-rate change
**non-significant after Holm correction** while lexical diversity fell sharply. The document's central
tactic had no measured effect, and its confident tone was the only thing carrying it.

**Why the checks missed it:** nothing checks an incoming document. `Vault-Audit.ps1` validates notes already
in scope; markdownlint validates syntax. A file in `Downloads` passes both by not being examined. And the
document's *form* — sections, citations, tables — is exactly what a reader uses as a proxy for rigour, so
the proxy pointed the wrong way.

**Rule added:** before adopting any outside document as a skill or reference, count its sources by domain
class and search it for the vocabulary of its own agenda. Two numbers and one word-search settled both cases
in minutes. Recorded with the figures in `.kiro/research/2026-09-07-llm-style-what-survived-checking.md`,
whose tier table now also marks which lines of the derived prompt rest on **nothing measured** — the same
distinction these documents blurred.

**Lesson:** measure a document's bibliography before reading its conclusions, because confident structure is
free and citations are not.

**What happened:** across one session of hardening a skill and distilling a research corpus, my own
verification scripts produced **nine** wrong results. Six of them were false negatives: the script
reported a phrase or figure *absent* from a file that contained it. Two were false positives from a
broken pattern. One wiped a variable and read null from four files.

The consequences differed in kind. When a script reported a stale claim removed, I told the user it
was fixed and it was not — the text was still in the file, wrapped across two lines while I searched
for it on one. When three figures came back missing from a file I had just written, I nearly rewrote
correct content to "restore" them; they were formatted `8 290` while I searched `8,290`. A search for
one table row returned **31 372 matches** in a 31 KB file, because an unescaped `|` turned the pattern
into an alternation of empty branches.

**Why the checks missed it:** nothing was checking the checks. A green `Vault-Audit.ps1` and a clean
`markdownlint` prove the *file* is well-formed; neither can tell whether the ad-hoc script I wrote to
answer today's question is asking the right question. And the failure is asymmetric: a false
**positive** looks wrong immediately — 31 372 matches is absurd on its face — while a false
**negative** looks exactly like the truth. `absent = False` is the answer I usually expect, so it
passes without a second look.

**Rule added:** T16, T17 and T18 in `.kiro/steering/traps.md`, covering unescaped regex metacharacters, the
four rendering variants that defeat a phrase search (line wrapping, blockquote markers, digit
grouping, unicode punctuation), and the backtick escape. All three now carry the shared instruction:
**never report a negative from a single test.** Confirm it with a differently-shaped one — a shorter
fragment, a whitespace-normalised comparison, or a literal `.Contains()` instead of a regex.

**Lesson:** when a check says the thing you were looking for is not there, the likeliest explanation
is that the check is wrong, because that is the one answer no one questions.

---

## 2026-09-07 — quoting a table without its baseline row loses the only thing that made it mean something

**What happened:** a research report reproduced a benchmark's results table with the value column
intact and correct, but with every label shifted one row, because it silently dropped the source's
first row. That row was the human-versus-human baseline — the distance between two halves of the same
human corpus. The result attributed the human baseline to a model, and named the *worst*
instruction-tuned configuration as the best available, reversing the paper's conclusion. I quoted it
to the user as fact.

**Why the checks missed it:** every individual number in the table was real and appeared in the
source. A spot-check of figures — the check I had, and the one that caught a sign-reversed
fabrication earlier the same day — cannot detect a transposition, because transposition preserves
every value and corrupts only the pairing. And without the baseline row there was nothing in the
table to look wrong against: 7.1 and 33.8 are both plausible model scores.

**Rule added:** checklist item 7 in `.kiro/skills/query-notebooklm/references/reading-a-report.md` —
when a table carries the argument, ask for its rows in the source's own order and demand any baseline
or reference row. What surfaced it: quoting **both** conflicting claims back verbatim in one question,
with their numbers, and forbidding reconciliation.

**Lesson:** verify the mapping, not just the values — and a table's baseline row is data, not
decoration.

---

## 2026-08-19 — a verification is only as good as its stated scope

**What happened:** "0 pages show raw flashcard syntax" was reported and believed for weeks. In
fact 34 notes were publishing raw `::` syntax, covering roughly 1,280 cards that had never
rendered.

**Why the checks missed it:** the check only inspected pages containing `id="flashcards"`. Every
one of the 34 notes keeps its cards under a different heading, so they could not appear in the
sample by construction. The scope was never stated, so the number read as a statement about the
whole site.

**Rule added:** every verification states what it examined. `tools/check-site.mjs` now prints a
mandatory `NOT CHECKED` block on every run, and the site steering says a pass means "the checks
that ran found nothing", never "the site is good".

**Lesson:** a claim scoped to a subset is indistinguishable from a claim about everything unless
you say which it is.

## 2026-08-19 — an auto-fix can be more dangerous than the defect

**What happened:** `markdownlint --fix` wrapped a bare URL in angle brackets and split a
Templater `<% %>` expression out of it, producing `<https://...kurs/><% CODE %>`. Every future
course index would have contained a broken link.

**Why the checks missed it:** the linter's rule was correct in general and wrong for a file that
is not valid Markdown until rendered. Nothing verified the *template* after the sweep, only the
notes.

**Rule added:** `Meta/Obsidian Plugins/Templates/**` is excluded from linting, and the
`add-a-convention` skill requires checking templates by generating a note from them rather than
by linting them.

**Lesson:** a generic tool applied to a file with non-Markdown syntax will confidently corrupt
it; exclude the file rather than trusting the rule.

## 2026-08-19 — a check that cannot fail is not a check

**What happened:** `Vault-Audit.ps1` printed `RESULT: deviations found` and exited **0**. Any CI
step calling it would have passed unconditionally.

**Why the checks missed it:** nobody had ever run it expecting failure. It was only ever read by
a human who looked at the text.

**Rule added:** the audit exits 1 when not clean, and the `add-a-convention` skill requires
verifying a new check in **both** directions — clean gives 0, a deliberately broken file gives 1.

**Lesson:** test that a check fails, not only that it passes.

## 2026-08-19 — silent tool no-ops beat loud errors, every time

**What happened:** a `.markdownlintignore` file was created and looked authoritative.
`markdownlint-cli2` does not read it. 536 files were linted instead of 500 and the violation
count read 1673 instead of 767.

**Why the checks missed it:** the tool reported success. Nothing compares the number of files
linted against the number expected.

**Rule added:** recorded as trap T4 in `.kiro/steering/traps.md`; after changing ignores, check the
`Linting: N file(s)` line, because that number is the only proof the config took effect.

**Lesson:** when a config file is added, verify the tool actually read it — silence is not
agreement.

## 2026-08-19 — my own measurement is the most likely thing to be wrong

**What happened:** across one session, four separate "findings" were artifacts of the
measurement rather than the vault: 243 corrupted pages that did not exist (case-insensitive
`-match`), 34 tracked markdown files that were really 529 (mis-decoded Swedish paths), an audit
reporting exit `-1` while clean (`Select-Object` closing the pipe), and an agent with no tools
(.NET ignoring `Set-Location`).

**Why the checks missed it:** none of these produced an error. Every one returned a plausible
number.

**Rule added:** `.kiro/steering/traps.md` collects them as T2, T3, T6 and T7, with the rule that a
surprisingly large or small count is treated as a suspect measurement until re-derived a second
way.

**Lesson:** before reporting a surprising number, reproduce it by a different method.

## 2026-08-20 — a check is only as good as its predicate, and mine was a list of known defects

**What happened:** 21 notes published raw markdown or a flashcard question as their
`<meta name="description">` on the live site. The audit had a `malformedDescription` check the
whole time, and it reported clean.

**Why the checks missed it:** the check tested for `::`, `;;`, `[[` and Dataview keywords — a list
assembled from the defects known when it was written. Raw markdown was never in the list, so it
passed. A green check over an incomplete predicate is indistinguishable from a green check over a
complete one.

It then took three more passes to enumerate, each limited the same way: a delegated review found 5
of 10, a script found 16 of 17 (it tested bullets but not ordered lists), and a build sample
surfaced the last 4, which no delimiter test could see because the separator had already been
stripped.

**Rule added:** the check now tests headings, `$` math, leading bullets, ordered lists and a
question followed by its answer, and was verified in both directions. The Standard states the
positive rule — a description is prose — rather than only enumerating what it must not contain.

**Lesson:** when a check is a blocklist of known defects, it will keep passing for every defect
nobody has met yet; state the rule as what the value must *be*.

## 2026-08-20 — a detector that flags legitimate work is worse than a blind spot

**What happened:** hunting the above, I wrote a detector for "description appears verbatim in a
flashcard line". It returned 17 notes. Thirteen were fine — for a `begrepp` note the definition,
the description and the card's answer are legitimately the same sentence. Acting on that list
would have rewritten 13 correct descriptions into something worse.

Independently, a delegated review flagged 12 notes for keeping cards under `## Begrepp` instead of
`## Flashcards` — a deliberate arrangement the site's transformer was widened to support.

**Why the checks missed it:** nothing was missed. The opposite: two detectors were confident about
things that were correct, in one case because it did not know a documented decision existed.

**Rule added:** a new detector's first output is reviewed as a *sample*, not as a worklist, and its
false-positive rate is stated before anything is fixed in bulk. The `vault-bulk-edit` skill already
required reading the dry run; this makes the false-positive count an explicit part of it.

**Lesson:** measure a detector's precision before you trust its recall — a list of 17 that is 13
wrong will do more damage than the defect it was chasing.

## 2026-08-20 — delegation is good at noticing, bad at counting

**What happened:** four read-only subagents reviewed four course folders for the thing no script
can judge — whether the notes are any good. One surfaced a real defect class no check covered
(F56). Collectively they produced roughly 21 findings, of which about 7 were real.

**Why the checks missed it:** the automated checks cover conventions and structure. Nothing read
the prose, because nothing can.

**Rule added:** fan out read-only agents to *discover* an unnamed problem; then write a script to
*enumerate* it, and never let an agent's own count stand as the number. Their own standard already
says a worker's self-verification is not authoritative — here it was off by half.

**Lesson:** use delegation to find out what to look for, and a script to find out how many.

## 2026-08-26 — two correct measurements, one wrong unit

`site-baseline.json` said 1270 pages. A clean local build produced 693. I could not reproduce
1270, so I concluded it was measured from a polluted output directory and re-baselined to 693.

Both numbers were right. Quartz emits a 448-byte redirect stub at each note's *original-cased*
path beside the lowercase slug it serves. Linux keeps both files; **NTFS is case-insensitive, so
each pair collapses into one.** CI: 1269 files = 576 stubs + 693 pages. Windows: 693. Neither
platform can produce the other's figure.

Three things to carry forward:

- **Before changing a number, establish what it counts.** A disagreement between two honest
  measurements is usually a disagreement about the unit, not an error in one of them.
- **The fix belonged in the metric, not the baseline.** Counting distinct case-insensitive
  routes makes both platforms report 693, which restores the local build as a usable gate.
  Re-baselining from CI would have "worked" while leaving the local run permanently red.
- **I trusted my own reconstruction over the written record.** F58 stated where 1270 came from.
  Had I read it before re-baselining, I would not have spent the effort — the backlog entry was
  right and I overrode it. Read the entry that documents a number before overwriting it.

A corollary about evidence: I disproved four hypotheses from local data alone (plugin
differences, duplicate URL forms, a tracked `public/`, `slim-svg`) and none of it converged. One
CI log settled it in minutes. When the question is "why does that environment differ", local
reasoning cannot answer it — get the log.

## 2026-08-20 — a doc full of exact numbers is a doc that will go stale

**What happened:** the steering and skill files now quote hard figures — 470 notes, 601 pages,
1965 callouts, 43 broken links, 1262 scheduling markers. They were all correct when written.

**Why the checks missed it:** nothing verifies documentation against reality. A confident wrong
number is worse than no number, because it is quoted rather than checked.

**Rule added:** every file quoting live numbers carries a "keeping this file honest" note — a
figure that no longer matches is a finding **against the doc**, and the doc is fixed in the same
change. `site-baseline.json` is the machine-checked copy of the site figures; prose copies are
convenience, not truth.

**Lesson:** when a number in a doc disagrees with a fresh measurement, fix the doc — do not
adjust the measurement to match.

## 2026-09-08 - a config value is not a rendered result, and I asserted the consequence without checking the precondition

**What happened:** reviewing this vault's theme, I found `"monospaceFontFamily": "Inter"` in
`appearance.json` and reported, as the review's headline defect, that every code block was rendering
in a proportional font. I traced Obsidian's cascade correctly
(`--font-monospace: var(--font-monospace-override), var(--font-monospace-theme), ...`), confirmed the
setting populates the override, and confirmed Prism only sets the theme layer. The reasoning was
sound and the conclusion was wrong: **Inter is not installed.** The Windows font registry holds 378
entries and contains no Inter and no JetBrains Mono. `font-family` is a *fallback stack*, so an
absent font is skipped, and code was already rendering in a real monospace font.

**Why the checks missed it:** nothing was checking. The claim rested on a config file agreeing with a
CSS cascade, and both agreed. The missing step was the one fact outside both files - whether the
named font exists on the machine. My first attempt to check it enumerated `C:\Windows\Fonts` with
`Get-ChildItem` and returned **zero matches for every candidate including Consolas**, which was an
obviously broken measurement I nearly accepted as "no mono fonts installed"; the registry key
`HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts` is the reliable source.

**What caught it:** an adversarial subagent, briefed to refute rather than confirm, and told which
claim to attack hardest. It confirmed the mechanism and then wrote the sentence that mattered:
"conclusion holds only given Inter present". The same review refuted a second claim outright - that
the theme styled the caret and active line, when it styles neither - and overstated a third by 3x
(1 134 custom-property *declarations* of only 365 distinct names).

**Lesson:** when a finding is "setting X causes visible effect Y", the setting is only half the
evidence. Name the precondition that turns a value into a result - is the font installed, is the
plugin enabled, is the selector reachable in this view - and check that too. And when a measurement
returns an implausible zero, the measurement is the suspect, not the world.

## 2026-09-09 - the "test that a check fails" rule, obeyed for the script and skipped for its guards

**This is a recurrence.** `## 2026-08-19 - a check that cannot fail is not a check` already records the
rule: test that a check *fails*, not only that it passes. Three weeks later I broke it in a new place,
and on the same day I had honoured it properly elsewhere.

**What happened:** `Format-NoteWrapping.ps1` joins hard-wrapped lines in study notes. Its header
described the property that made it safe as a token-identity check - build the whitespace-insensitive
token sequence before and after, refuse to write if they differ. An adversarial subagent needed one
line to dismantle it: every join is `previous + ' ' + line`, so the token sequence is identical **by
construction**. The guard could not fail on a join. It only ever protected against a coding error that
dropped text outright.

**Why the existing rule did not save me:** I applied it at the wrong granularity. Earlier the same day
I wrote `Get-ObsidianConfigAudit.ps1` and tested it in both directions properly - a clean fixture must
exit 0, one planted defect per check must exit 1, seven assertions, all passing. So the habit was
active. But I tested the *script's* behaviour, not each *guard inside it*. The token guard was never
handed an input that should have made it fail, and if it had been, there was none to hand it.

**What it cost, or would have:** three real bugs passed that guard untouched - a GFM table written
without leading pipes collapsed into one line, a `~~~` inside a ``` block ended the fence so code was
reflowed as prose, and files with mixed line endings were silently normalised into a whole-file diff.
All three change the rendered document while preserving every token, so the script would have printed
`RESULT: clean` while corrupting tables in any note using that style.

**Fixed by a guard that can fail:** counts of headings, list items, table rows, delimiter rows, fence
lines, blockquote lines, horizontal rules and blank lines, compared before and after, refusing the file
if any moves. Plus nine regression fixtures, one per bug and one per join kind. The token check stayed,
demoted in the header to what it actually is.

**Rule, sharpened:** for every guard, name an input that must make it fire, and add that input as a
fixture. If you cannot construct one, the guard is documentation and the header must say so.

**A second, unrelated lesson from the same day, recorded because it also happened twice.** A claim about
what the user sees is a claim about *configuration*, not about the specification. In F76 I traced
Obsidian's font cascade correctly and concluded code was rendering in a proportional font, without
checking whether that font was installed - it was not, so the cascade fell through and the conclusion
was wrong. In F78 I said a single newline renders as a space because that is the Markdown spec, without
checking `strictLineBreaks`, which Obsidian defaults to `false` precisely so that a newline renders as a
visible break. Both times the mechanism was right and the outcome was wrong, because a mechanism only
produces an outcome when its precondition holds. Find the setting and read it.

---

## 2026-09-26 — four green measurements about the same edit, three of them false

**What happened:** a rework of HI1031's ten flashcard decks (F80) was measured four times, and three of
the four readings were wrong in a way that read as precise.

1. **A diff classifier reported `REVIEW DATA ONLY - safe` for all 23 changed notes.** It ran
   `git diff --name-only`, then `git diff -- <each path>` and counted marker lines against other lines.
   Every file came back with 0 added and 0 removed lines of both kinds, so every file was declared safe
   to edit. The real diff was **1035 insertions and 1605 deletions**. `core.quotepath false` was set, so
   git was not escaping anything — but PowerShell decoded git's stdout using the console code page, so
   `Höst` came back as `H|-+st` and every per-file `git diff` matched nothing and exited 0.
2. **The same session then read `srMarkers at HEAD = 0`** for three decks that HEAD holds 61, 15 and 0
   markers for, by the same mechanism, and nearly concluded the committed history contained no review
   data at all.
3. **A form comparison reported that prose cards were easier than list cards**, 5.2 against 9.6 FSRS
   difficulty, which would have argued against the author's own instruction to convert hidden
   multi-fact prose into list cards. The figure pooled all decks, and 29 of the 59 prose-multi-fact
   cards lived in the deck first drilled the previous evening, where FSRS had not raised difficulty yet.
   Deck age was masquerading as card form; within each deck the ordering is the opposite in all five.
4. **`Get-SRIntegrity.ps1 -Compare` printed a clean, precise per-file report of the wrong window.** A
   parallel agent had called `-Save` mid-run, replacing the 22:56 baseline with a 23:53 one, so the
   comparison showed chapter 1 as `cards 27 -> 25` and no change at all for chapters 2, 11 and 16. The
   real movement was 401 → 219 cards and 142 → 73 markers.

A fifth near-miss the same night: the new `Test-DeckHygiene.ps1` returned **zero findings** on the ten
reworked decks, and its `-SelfTest` then showed that one of its eight checks, `missingCue`, could not
fire at all — the only card without a cue in the fixture was the orphaned one, whose front line is empty
and therefore skipped.

**Why the checks missed it:** every one of these *is* a check, and each failed by returning a plausible
number instead of an error. The shared structure is that **absence was read as evidence**: zero diff
lines as "nothing changed", zero markers as "no history", zero findings as "clean". None of the four had
a positive control — nothing established that the measurement was capable of producing a non-zero answer
on input that deserved one. `Test-ScriptHygiene.ps1` cannot help, because these were session scripts in
`%TEMP%`, and the trap entries that existed (T2 on mis-decoded paths, the deck-age confound implied by
earlier `nosr` findings) described the mechanism without saying that the resulting figure looks normal.

**Rule added:**

- `traps.md` **T2** now carries the console-decoding half explicitly, with the 1035/1605 figure, the
  `[Console]::OutputEncoding` fix, and `git cat-file -e` as the round-trip test. It also says to prefer
  `git diff --numstat`, which never sends a path back to git.
- `traps.md` **T22** records the shared `sr-baseline.json`: read the `baseline taken at` line and check
  it is yours, and with several agents running, keep your own per-file fingerprint instead.
- `traps.md` **T23** records that `Write-Host` output is invisible to `| Out-String`, which produced a
  captured report containing only its own exit codes.
- `references/formulation.md` records the pooled-versus-within-deck confound as a worked example, and
  now states the field order of an FSRS marker as **read from the plugin source** rather than inferred.
- `Test-DeckHygiene.ps1` ships a `-SelfTest` that plants one instance of every defect plus two negative
  controls, and `scripts.md` says to run it before trusting a zero.

**Lesson:** a measurement that can only return zero is indistinguishable from a clean result, so every
check needs a positive control before its zero is worth anything — and when comparing groups in this
vault, hold the deck constant, because deck age moves every FSRS figure more than card quality does.

---

## 2026-09-26 — a steering doc named the course's past exam, and the file was the syllabus

**What happened:** `steering/product.md` stated that HI1031 publishes its exam questions *"plus an old
exam, `HI1031-20192.pdf` in the same folder and converted to Markdown under `Filer/Canvas/AI-optimerad
Markdown/Tentor/HI1031-20192.md`"*. A reviewer was pointed at that file to check deck coverage against a
real past paper. It is the **kursplan** from HT19 — the syllabus. Its own frontmatter says
`Born-digital official kursplan (HT19, utgava 2)`, and its contents are `Lärandemål`, `Kursinnehåll`,
`Kurslitteratur` and the examination form. The course has **no** past paper. The claim had been in the
doc for weeks and had been read as a fact about what practice material existed.

The same folder holds a second trap of the same kind: `Tentafrågor_ HI1031 HT26 ... (10321).md` stops
mid-way through chapter 4 question 2 while its own frontmatter asserts *"Body text checked complete
against the PDF text layer"*. Both files are named and filed as exam material, and only one of the three
in that folder is.

**Why the checks missed it:** nothing reads `Filer/`. It is outside `Vault-Audit.ps1`'s scope, in the
linter's ignore list, and `Test-DocHygiene.ps1` reads `.kiro/` only — deliberately, because the contents
are third-party downloads the author must not edit. So a claim in a steering doc *about* a file in
`Filer/` has no mechanical backstop at all, and the filename agreed with the claim, which is what made it
survive: `Tentor/HI1031-20192.md` looks exactly like an old exam.

**Rule added:** `product.md` now says the course has no past paper, names both misleading files and what
they actually are, and keeps the useful part of the syllabus — the learning objective *"Kunna kritiskt
analysera, diskutera och jämföra olika distribuerade metoder och modeller"*, which is why the decks carry
comparison cards and not only definitions.

**Lesson:** a filename is not a claim about contents, and for the folders no script reads, a doc's
assertion is only as good as the last time somebody opened the file — so open it before citing it.

---

## 2026-10-01 — a trap entry generalised from one script, and was wrong within four days

**What happened:** on 2026-09-26, after `| Out-String` captured nothing from `Test-DeckHygiene.ps1`,
I wrote `traps.md` **T23** stating that *"every script in `Meta/Obsidian Plugins/Scripts/` reports
with `Write-Host`"*. Four days later I used that entry's advice on `Vault-Audit.ps1` — redirecting
stream 6 to a file — and got a file containing one blank line and `AUDIT_EXIT=1`, while the two
offending filenames scrolled past in the terminal unread. Measured across all 14 scripts afterwards:
**two** use `Write-Host` and **twelve** use `Write-Output`. The folder was already mixed when I wrote
the entry, and one of the two `Write-Host` scripts was the one I had just written myself.

**Why the checks missed it:** nothing checks a claim *about* the scripts. `Test-ScriptHygiene.ps1`
verifies the folder's own rules — ASCII, headers, exit codes, that the folder and `scripts.md` name
the same files — but has no notion of which output stream a script uses, and no reason to. The claim
was also self-confirming in the moment: the one script I had tested did behave that way, so the
generalisation produced a correct prediction on its only sample.

**Rule added:** T23 now carries the measured table of which family each script belongs to, both
failures that resulted, and the instruction to check the family before capturing output. The wider
rule is the one worth keeping:

> A trap entry generalises. Measure the whole population before writing the general sentence, or
> write the entry about the single case you actually observed.

**Lesson:** the sample that produced a trap is never evidence about the population it is written
about — and a trap that overstates its scope is worse than one that understates it, because the
reader stops looking.

---

## 2026-10-01 — a check I wrote had a false positive of exactly the class it was built to avoid, twice

**What happened:** `staleFRange` was added to `Vault-Audit.ps1` to catch documents quoting an
out-of-date `F1–F<n>` backlog range. Its first run flagged `Meta/Vault Findings & Backlog.md` itself,
for a line in a 2026 repair table that correctly records what *earlier* docs used to say. I fixed
that by checking only the backlog's frontmatter. Four days later an adversarial reviewer found the
same shape again: a stale range quoted inside a fenced code block or behind a `>` blockquote was
still flagged, in any file. No real document hit it — but that is luck, not design.

**Why the checks missed it:** `Test-VaultAudit.ps1` plants one violation per rule and requires each
to fire. It proves a check *can* detect, never that it *declines* to. The fixture had no negative
control for the check, so a check that flagged everything containing the pattern would have passed
the harness exactly as a correct one does.

**Rule added:** the fixture now keeps an old range in the backlog's body as a standing negative
control, and the fence and blockquote cases were proved both ways — silent when the stale range is
quoted, firing when it is asserted in running text. The general form is already in
`steering/scripts.md` for `Test-DeckHygiene.ps1`'s `-SelfTest` and was simply not applied here:

> A harness that only plants violations measures half the check. Plant a legitimate near-miss too,
> and require silence.

**Lesson:** for any check, the question "what would make this fire when it should not" has to be
answered in the same change as the check — a false positive is what gets a check switched off, and a
switched-off check protects nothing.

---

## 2026-10-02 — a rule was broken by the same document that stated it

**What happened:** a plan for eight skills built from this vault's material stated the rule *"the
entry file must not duplicate what the reference files hold"*, and then, further down the same
document, prescribed condensed copies of three reference files inside the entry file. Adversarial
reviewers flagged that defect **three separate times** across three different artifacts before it was
fixed. The same shape applies here: `.kiro/skills/` is `SKILL.md` plus `references/`, and
`documentation-standard.md` already warns that duplicated rules drift apart.

**Why the checks missed it:** there is no mechanical check for duplication, and there probably cannot
be a cheap one — the duplicate is a *paraphrase*, not a copy, so no string comparison finds it. Worse,
the rule reads as **satisfied** by "short form here, full form there", which is exactly the defect.
Condensing for a reader feels like editing rather than duplicating, so the author of the duplication
is the last person able to see it.

**Rule added:** where reference material is small, the entry file is its **single** home; splitting it
creates the duplicate. A mirrored table is the defect; a pointer plus the essentials is not. Stated in
the external `author-gemini-skills` skill, and the reason it is recorded here is that the vault's own
`SKILL.md` + `references/` pairs carry the same exposure.

**Lesson:** a rule written in a document does not protect that document — only a reader who does not
share the author's intent catches a self-violation.

---

## 2026-10-02 — the fact was wrong in the plan, so every check of the work passed

**What happened:** while planning an artifact whose single job was quoting specifications verbatim and
citing them, the plan asserted that a particular standard comprised `RFC 3410–3418`. It is
**`RFC 3411–3418`**; `RFC 3410` is an Informational roadmap and not part of the standard. The source
material did not contain this error — the plan introduced it while summarising, and the summary is what
would have shipped into an artifact whose entire value was being citable. A review of the plan caught
it before any file existed.

**Why the checks missed it:** nothing here checks a claim about the outside world, which is expected.
The subtler part is that **every verification available compared the output to the plan.** Fidelity
checks, diffs and conformance reviews all answer "does the work match what was decided", so an error
in what was decided passes all of them unanimously. The vault has the same structure: `Vault-Audit.ps1`
proves conformance to `Meta/Vault Standard.md` and can say nothing about whether the standard is right.

**Rule added:** `documentation-standard.md` now says to review the **plan** adversarially before
implementing, and to hand the reviewer the authoritative rules verbatim. The facts to audit are the
plan's own, not just the implementation's fidelity to them — and the more authoritative an artifact
claims to be, the harder its own claims need checking.

**Lesson:** a fidelity check cannot catch a wrong premise, so something has to audit the premise
separately — and the cheapest moment is while the premise is still only a paragraph.

## 2026-10-03 — the rule that made reviews sharper also made them blind, and it took three rounds to see

The entry above added the rule that a reviewer must be handed the authoritative rules verbatim. It is a
good rule and it has paid for itself. It also has a cost that took five days and three review rounds to
surface: **a reviewer holding the rules checks conformance, and conformance is the easier question, so it
crowds out the harder one.**

What happened. HI1031's exam-question cards were designed in F87 as *agenda cards* — the front line was
the exam question and each row named a part of the answer without stating it, so the card drilled the
shape of an answer rather than its content. The design came out of an adversarial review and survived
**three** rounds: a plan review by two opposed agents, an implementation review, and a third pass aimed
at the one risk trimming creates. Every reviewer was briefed with the card-form rules and
`product.md`'s authoring instructions. Every reviewer reported on conformance. The author discarded the
whole design the next day in one sentence: he wanted the answer on the card.

**The defect was not in the artifact and no conformance pass could have found it.** A pointer card only
works if the fact it points at sits somewhere the author actually reviews, and five of the ten concept
decks carried `nosr` with zero markers. For half the course the cards pointed at material that was out
of review. That figure had already been measured and printed in the same session's own output, in a table
I wrote. Nobody asked the question it answered, because the question is not a conformance question.

**Rule added:** `documentation-standard.md` now says to give **exactly one reviewer the premise instead
of the rules** — the author's situation and goal, and no conventions — asked only whether the artifact is
the right thing to build. `.kiro/agents/premise-reviewer.json` and `conformance-reviewer.json` share one
prompt and differ only in tools, and
states that steering is inherited automatically so the discipline for the premise lens is the reviewer's
to keep rather than something the configuration can enforce. Applied immediately: the plan for this very
change was reviewed by one conformance agent and one premise agent, and the premise agent returned
FLAWED with the sharpest finding of the pair.

**Lesson:** handing a reviewer the rules buys accuracy and spends curiosity. Both passes are needed, and
the premise pass is the one that gets skipped, because the artifact in front of you always looks like the
thing to review.

## 2026-10-03 — every reviewer checked the work against the scope, and nobody checked the scope

Same session, a different shape of the same blindness, and this one has a one-line remedy.

HI1032's cards were written to the headline strategy in the author's own exam analysis: the two question
pools plus three topics per exam part. Three review rounds over that card set found **nothing** of this
kind. Then a coverage report — asked for by the author, not planned as a check — enumerated the analysis's
**complete sub-question inventory** and found **seven** one-point items whose answers were already
written in his file and which had no card. SIP was worth two points, appeared in a topic ranked fifth
across three exams, and no card mentioned it at all.

**Why no reviewer could see it.** Every pass compared the cards to the brief. The brief had silently
excluded part of the source, and an exclusion upstream of every pass is invisible to all of them. The
reviewers were not careless; they were asking "does the work match the scope?" when the unanswered
question was "does the scope match the source?"

**Rule added:** one pass must ignore the brief, enumerate what the **source** contains, and diff that
against what was produced. It is mechanical, it is cheap, and it is the only pass that can find a hole
the brief put there. Recorded in the external `review-adversarially` skill as *Scope checked, source not*
so it travels with the method.

**Lesson:** a review bounded by the brief inherits the brief's blind spots. When the source has an
enumerable structure — an inventory, a question list, a table of contents — diff against the structure,
not against the plan.

## 2026-10-05 — a stale state file did not just misinform a reader, it corrupted the review commissioned to catch that

`.kiro/steering/current-state.md` is auto-loaded into every session and is supposed to say what is
unfinished. On 2026-10-04 it still carried a paragraph saying HI1031 chapter 9's hypermedia flashcards
"should come back" — a sentence that had been true when written and stopped being true in **F86**, which
closed that gap and added the card `Vilken roll har hypermedia (HATEOAS) i REST?` to the chapter 9 deck.
Verified afterwards: the card is in the deck, and the chapter 9 exam-answer note mentions hypermedia
sixteen times including its own agenda card.

**What that cost.** A premise-lens reviewer was commissioned specifically to ask whether a plan was
worth building rather than whether it followed the rules. It returned FLAWED, and the **headline finding
of its verdict** was that the plan "optimises the finder and ignores the find" — pointing at the
hypermedia gap as a concrete, examinable, still-open item that should outrank the tool work. The
objection was well argued, correctly cited, and **wrong**, because the file it cited was stale.

**Why this is worse than ordinary doc rot.** The whole value of a premise reviewer is that it does not
inherit the primary agent's frame; it reads the situation fresh. That makes it **maximally dependent on
the files that describe the situation**, and it has no way to tell a current fact from a fossil. A stale
line in steering therefore does not merely mislead a human who can shrug it off — it is laundered into
an independent-looking finding and handed back with a verdict attached. The review that exists to catch
frame errors acquired one.

**Rule added:** none, because the rule already existed and was not followed.
`documentation-standard.md` says a stale doc is a bug and that finished work belongs in the backlog
rather than in the state file; `current-state.md`'s own closing paragraph says to reset it "as soon as
the work is done". F86 closed the gap and did not reset the paragraph. What has been added is the
instruction's cost, recorded in `current-state.md` itself under *Two closed items that older text still
calls open*, so the next agent reads why the file must be pruned rather than only that it should be.

**Lesson:** the files that describe the situation are load-bearing for exactly the reviews that are
hardest to replace. Prune the state file in the same change that closes the item — not because tidiness
matters, but because an independent reviewer cannot audit its own inputs.

## 2026-10-13 - I declared a source unreadable without trying, and the gate could not see the hole it left

Writing the first section of HI1032's new exam-answer note, I checked the four past papers for how ACK
rules had been examined. Two of the four questions are **figure** questions, and in the markdown
conversion of the exams the figures are image links - the question text says nothing about what the
diagram shows. I wrote in the note's own `## Luckor och källor` that those two "går inte att öva i det
här materialet", gave the facit without the scenario, and moved on.

**The images were there the whole time.** `Filer/Canvas/AI-optimerad Markdown/assets/` holds every
extracted figure, including the facit's own answer diagram. Reading three of them took one tool call and
yielded the entire teaching content of both questions: the ladder-diagram notation, the bidirectional
case where rule 1 is possible at all, the pending-delayed-ACK state that is the only difference between
rule 2 and rule 3, and the fact that rule 6 can only be forced by losing the **acknowledgement** rather
than a data segment.

**What the gates said.** `markdownlint-cli2` reported 0 issues in 544 files and `Vault-Audit.ps1`
reported the same two pre-existing `listStyleTags` deviations as before. Both were true. Neither can
see that a note covering a 17-point topic taught only the 7 points that were in text form - the author
found it by solving the worked example, turning to the real exam questions, and not knowing where to
start. **A green gate plus a satisfied author is the only test this material has**, and the second half
is the one that caught it.

**The compounding part.** The false claim was written **into the note's honesty section**, which exists
precisely so a gap is declared rather than hidden. A wrong entry there is worse than no entry: it tells
the next reader, and the next agent, that the gap was investigated and found to be unclosable. Same
shape as the stale-state-file entry above - a document that is trusted *because* of what it is for.

**Rule added:** none; `write-flashcards/SKILL.md` already says a gap is reported and never filled from
memory, and it also says every card must be traceable to a passage you actually read. What was missing
is the inverse: **before writing "this cannot be sourced", name the artifact you tried and the result.**
"The markdown has no table" is not the same finding as "the figure does not exist", and in a vault whose
PDFs are all pre-extracted to `assets/`, the second claim is almost always false.

**Lesson:** declaring a source unavailable is a factual claim about the vault and needs the same evidence
as any other. Cheap to verify, expensive to get wrong - because unlike a wrong number, nothing downstream
contradicts it.

## 2026-10-15 - material built from four exams was graded against the same four exams, and passed

HI1032's flashcard decks were built from the course's four past exams, and both theory notes then told
the author, in a table cell, that for the 1-point question pools **"Korten räcker"**. The evidence was
that every pool question in all four exams had a card. A later mapping of every Del B sub-question
against the deck reported **14, 16, 17 and 21 points** per exam against a pass mark of 9, and the
course's own analysis note says each fråga 1 and fråga 5 sub-question "låg inom poolen i alla fyra
tentorna".

**All three are true and none of them measures anything.** The pool *is* the set of questions those
exams asked, so it cannot miss one of them. The figures said how well the material covered its own
source, and were read as how it would do on the next exam.

**What caught it was the author, not a check.** While drilling he asked whether practising only old
questions would hold, since nothing guarantees they recur. The honest measure answers that: treat each
exam as the unknown one and count what the other three had prepared. Del A loses at most **2 of 22**
points that way. Del B loses **6 to 12**, which leaves at worst **10** prepared points against the 9
needed, and only if every answer is right.

**The part worth remembering: that held-out figure had already been computed, two days earlier**, by a
subagent asked how often exams repeat. It was reported, quoted in a chat reply, and even written into
the Del B note's addendum. "Korten räcker" stayed in the tables above it. Two measurements of
different things sat in the same file, and the reader met the confident one first.

**No gate could see it.** Lint, audit and `Test-DeckHygiene.ps1` check form. Nothing checks what a
coverage claim was measured *against*. The checker that exists for this, the author asking the
question, worked only because he distrusted the result.

**Rule added:** none in a script. The reasoning goes into how such claims are written: a coverage or
readiness figure for material derived from a set of exams must be measured **held-out** -
leave-one-out when there are only four - and a note that quotes an in-sample figure must say so next
to it. Where the two disagree, the note leads with the held-out one.

**Lesson:** a pool built from past exams is a record of what was asked, not a model of what will be.
Its in-sample score is 100 % by construction, so quoting it as readiness is a category error, not an
optimistic estimate. The held-out number is the only one that answers the student's actual question.

## 2026-10-17 - a plan called a sentence unsourced, and the book had it

Planning HI1031's Snabbsvar manuscript, the plan listed the answer note's explanation that replay works
because the attacker "bara kopierar bitmönstret" as an unmarked own conclusion, to be **cut**. It is the
book's own sentence, chapter 11 line 9424. The same day, the source map handed to the fact reviewer had
**three line numbers off by two** (9600 for 9602, 9825 for 9823, 10276 for 10278), and figure 11.18 —
the cipher-suite table a review found missing — turned out to be **empty in the markdown** and readable
only in the PDF.

**Same shape as 2026-10-13, three times in one plan:** an absence was asserted from a single negative
look. "I don't recall this in the book", "the markdown shows nothing here", and "the line is about here"
are three different claims, and all three were written as facts.

**What caught them:** reading the book's section in full before drafting found 9424; a script that
looked up each cited phrase found the line drift; the fact reviewer found the figure gap. No gate could,
because all three were in planning documents and source maps, which no gate reads.

**Rule added:** none in a script. Before cutting a sentence as "not in the source", grep the source for
its distinctive words. Before handing over a line number, re-derive it by script. Before calling a figure
empty, read the PDF text layer (`pypdf`, as `%TEMP%\fig1118.py` did).

**Lesson:** "absent" is the claim most worth checking, because when it is wrong nothing downstream
contradicts it — the material simply never contains the fact.

## 2026-10-19 - the in-sample trap came back four days later, and this time I wrote the figure myself

After rebuilding HI1032 from the lectures, the first draft of
`HI1032 Föreläsningskarta - Ämnen och tentasannolikhet` held a "held-out calibration" table: for each
past exam, **22 of 22** Del A points and 20-22 Del B points fell in Säker or Trolig. The figures were
computed **by reasoning in the reply, not by a script**, and the likelihood levels were themselves set
partly from those same four exams. It is the 2026-10-15 lesson exactly, written by the agent that had
recorded it, into the one section of the note whose job was to report calibration honestly.

**What caught it:** a reread before delivery, prompted only by the numbers looking too clean. No gate
reads prose figures; lint and audit both passed with the table in place.

**What replaced it:** the claim that can actually be checked against `HI1032 Tentaanalys - AI-kontext`
section 3 — every tested sub-question belongs to a topic the lectures cover, all but one in Säker or
Trolig — with an explicit note that this is coverage, not points, and partly in-sample.

**Rule added:** none in a script. **A number written into a study deliverable must come from a script
whose output you read**, and a calibration of levels derived from a set of exams must not be scored on
that set. Where no script exists, write the qualitative claim that can be checked, and say what it does
not show.

**Lesson:** knowing a trap does not protect you from it once you are the one producing the number. The
recorded lesson only works if the check it implies is actually run.

## 2026-10-19 - `staleFRange` fired on lecture numbers, because HI1032 names its lectures with an F

The rebuilt HI1032 notes wrote lecture ranges in the same shape as the backlog's F-number ranges ("F one
to F three", "F one to F seven", with a dash). `Vault-Audit.ps1` reported them as `staleFRange` (a range
ending at F7 against a backlog holding F98): the check looks for the token F, 1, dash, F, digits anywhere in
a note, to catch docs quoting a stale backlog range, and HI1032's lecture numbering has the same shape.
The same run reported `malformedDescription` on all four files because the generated `description`
contained a `[[wikilink]]`; that check worked as intended.

**This is a rule with a case it did not cover** - a false positive, loud rather than silent, so it cost
minutes, not a wrong conclusion. It was fixed in the notes, not in the audit: lecture ranges are now
written "föreläsning 1 till 3" or "F1, F2", and descriptions carry plain prose.

**Rule added:** none yet. If it recurs, scope `staleFRange` to files that discuss the backlog (`Meta/`,
`.kiro/`, `README.md`) rather than every note; that change needs `Test-VaultAudit.ps1` updated in the
same edit. Until then: **in HI1032 notes, never write a lecture range as F-one-dash-F-n**, and never put a
wikilink in a `description`.

**Lesson:** a pattern check written for one kind of file meets the vocabulary of every other kind. The
backlog's F-numbers and a course's lecture numbers are the same string.

## 2026-10-20 - math written as plain text passed every check and shipped ugly, for weeks

HI1031 and HI1032 study material carried math as plain text: caret powers (`2^32`) and underscore
identifiers (`RTT_M`, `RTT_S`, `RTT_D`). In Obsidian and on the Quartz site the caret shows literally
and the underscores pair into *italics*, so the RTO/EWMA formulas rendered as soup. It sat there until
the author said it "looked ugly".

**No gate could see it.** Lint checks Markdown syntax and `2^32` is valid Markdown; the audit checked
conventions but had no math rule; `Test-DeckHygiene` checks card shape. All three were green while the
formulas were unreadable. The only detector was the author's eye, and only because he reads the rendered
page.

**The deeper miss: the vault's own convention was already LaTeX, and the agent that wrote the ugly form
did not check.** ~80 notes across five other courses use `$…$`/`$$…$$`, published through the same
KaTeX-on-by-default Quartz site. Writing math as plain text was not a judgement call against an unclear
standard — it was inconsistency with an established one that a single grep would have surfaced. The same
shape as the list-form-tags recurrence: a convention exists, nothing enforced it, so it drifted.

**Rule added:** `rawMathNotLatex` in `Vault-Audit.ps1` (with a `Test-VaultAudit.ps1` assertion), plus
`Meta/Vault Standard.md` §4 "Math and formulas". The check flags a caret power or an underscore
identifier left outside `$…$`, scoped to authored study material (raw `Föreläsningar/` class notes are
the author's shorthand and skipped). Two design notes worth keeping: a bare multi-letter name inside
math (`RTT`) still renders as an italic *product* unless wrapped in `\text{}`, so the convention
requires it — fixing the delimiter is not enough; and math in a flashcard must be inline `$…$`, because
a `$$` block's own-line delimiters split the card and orphan its marker (T20).

**Lesson:** "it renders fine" is not checkable by a syntax linter or a convention audit that has no rule
for the thing. When a formatting convention exists for one artifact type and is silently not applied to
another, add the check the first time you notice — a rule without a check drifts, and a rendering rule
drifts invisibly because the source still parses.

## 2026-10-22 - a parallel pipeline lost all its work four times, because one failed stage aborts the batch

The subagent tool runs a pipeline as one unit. When a single stage hit `MODEL_TEMPORARILY_UNAVAILABLE`, the
whole run returned only that error. **Every other stage's output was lost, including files they had already
written:** the 20-stage keyword pipeline left nothing but its brief in `%TEMP%`. It happened three times in
a row on 2026-10-22, and a fourth time on a two-stage review. Re-running the identical batch failed again,
on a different stage.

**What no check could see:** nothing reports the risk in advance. The error names the service, not the
batch size, so retrying the same 20-stage pipeline looks like the reasonable next move, and it is the
worst one. Twenty parallel stages are twenty chances to hit an intermittent outage, and any one of them
erases the other nineteen.

**What worked:** doing a mechanical transform directly, without subagents, when its source had already been
reviewed against the book. Snabbsvar's answers were distilled into keywords that way. After that, verify
with scripts and gates.

**Rule added:** none in a script. When the service is flaky, **run one stage per pipeline**, so that a
failure costs one unit of work and not the whole batch. Say in the handover which reviews were done by
subagents and which by the agent itself. After two identical failures, stop retrying and change the
approach.

**Lesson:** parallel subagents are a throughput tool, not a reliability tool. Their failure mode is total,
so size a batch by how much you can afford to lose, not by how much you want done at once.

## 2026-10-24 - a rebuilt test copy was half a copy, and the previous run's result file said it was whole

The tag conversion was tested on a full copy of the vault in `%TEMP%`. To rerun the test with the final
script, the copy was deleted and rebuilt. **The delete failed half-way, and nothing reported it.**

- **Why the delete failed.** The copy's root is 29 characters longer than the vault's. That pushed one
  `Filer/` PDF with a very long name past 260 characters. PowerShell 5.1's `Remove-Item -Recurse` threw
  `DirectoryNotFoundException` on it and left 83 of 731 notes behind.
- **Why nothing reported it.** The rebuild script stopped at that line, but it ran inside a job whose
  output was discarded (`$null = Receive-Job`).
- **Why it looked fine.** The result file `copy.txt` on disk was **the previous run's**, and it reported
  `md in source=731 differing or missing in copy=0`. Read together, the job and the file said "a perfect
  copy".

**What caught it:** the next measurement, a dry run reporting `files in scope: 71` where the real vault
has 550. A figure that far off could not be missed. A copy missing three notes would have passed.

**What no check could see:** a result file proves only that *some* run produced it. Nothing tied
`copy.txt` to the run that had just "finished".

**Rule added:** a script whose output is read from a file now deletes that file first and writes a start
timestamp into it. The caller prints the job's last lines rather than discarding them. The copy is
deleted with `cmd /c rmdir /s /q`, which handles long paths, and the script throws if the folder still
exists. Both changes are in `%TEMP%\tagsconv\copy-vault.ps1`.

**Lesson:** a stale result file is the most misleading kind of evidence, because it is real output, just
not from the run being asked about. Make every result file prove which run wrote it.

## 2026-10-24 - a splatted array bound a stray argument to -BackupDir, and 536 backups landed in the employer's OneDrive

The tag conversion was run as
`powershell -File Convert-TagsToList.ps1 -Root $r -ExcludePath @('CM1000','SF1686') -Apply`, inside a
`Start-Job`. The vault was converted correctly. **The backups were written to
`C:\Users\ekasalm\OneDrive - Ericsson\Documents\SF1686`** - the author's employer-synced OneDrive - and
536 personal study files began syncing to a work account before the `backup:` line was read.

**The mechanism, three things compounding.**

1. `powershell -File` passes arguments as **strings**. The job's PowerShell evaluated
   `@('CM1000','SF1686')` into an array first, and the array was then **splatted into two separate
   arguments**: `-ExcludePath CM1000 SF1686`.
2. `-ExcludePath` therefore took only `CM1000`, and `SF1686` was left over as a **positional**
   argument. The next free positional slot was `-BackupDir`, so `$BackupDir = 'SF1686'`.
3. `'SF1686'` is **relative**, and `[System.IO.Path]::GetFullPath` resolves a relative path against the
   **process** working directory, which `Set-Location` does not change (**T7**). That directory was the
   OneDrive Documents folder.

**Why no check caught it.** Every guard was about the *vault*: the script refused a `-BackupDir` inside
the vault, refused to run while Obsidian was open, verified each backup byte for byte, and read every
file back. None of them asked whether the backup directory was *where the caller meant*. A backup that
verifies perfectly in the wrong place passes every test. The run reported
`SUMMARY convert=536 ... skipped=0 failed=0` and `RESULT: converted 536` - a complete success by its own
measures.

**It also silently weakened the thing it was invoked for.** The exclusion was supposed to protect a
second agent's CM1000 work *and* SF1686; it only ever received `CM1000`. That was harmless solely
because SF1686 has no `.md` files in scope - verified, not assumed. The intended and actual results
coincided by luck.

**Fixed.** `Convert-TagsToList.ps1` now **refuses a relative `-BackupDir`** and says why; tested both
directions (relative rejected with the file untouched and no folder created, absolute still converts).
The backup folder was moved out of OneDrive to
`%USERPROFILE%\KTHObsidian-backups\tags-to-list-2026-10-24-135010`, all 537 files intact, manifest root
line still naming this vault so `-RestoreFrom` works.

**Lessons.**

- **Never pass an array to `powershell -File`.** It arrives as N arguments, and any surplus binds
  positionally to whatever parameter is next. Pass one value, repeat the flag, or use `-Command` with a
  scriptblock. Prefer a comma list the script parses itself.
- **A writing script must validate *where* it writes, not only what.** Reject a relative path for any
  output directory; resolve it explicitly or refuse.
- **`documentation-standard.md` warns that work and personal material must not mix.** That rule was
  written about *content* carried into this repo. This was the reverse direction - personal content
  pushed into a work-synced folder by a path bug - and nothing guarded it.

## 2026-10-24 - a token check passed 119 wrong formulas, because it cannot see order

**What happened:** the CM1000 conversion verified every page by comparing the multiset of tokens in the
PDF's repaired text layer with the Markdown. The second reader, answering a checklist of every formula
against the page image, then made 119 FIX verdicts — almost all swapped signs: `x+3=5` written `x-3=5`,
`(a+b)^n` written `(a-b)^n`, `2x+1` written `2x-1`. Every one of those pages had passed the verifier.
**Why the checks missed it:** `1 - 2x + d` and `1 + 2x - d` hold the same tokens. The check was built to
find lost and changed symbols, and it does; it was silent on order by construction.
**Rule added:** behind every multiset check, an order-sensitive reading by someone who did not write
the text, measured with planted errors (66 of 66 caught). `C:\dev\pdf2md\docs\RUNBOOK_TEX_MATH_BATCH.md`
§3, §5, §6; pdf2md's `conversion-method.md`.
**Lesson:** know what your check is blind to before you read its zero as a pass.

## 2026-10-24 - the transcriber explained away its own difference, and the explanation sounded right

**What happened:** in the CM1000 pilot the verifier reported 8 differences. The transcribing subagent
had already listed them under its own deviations as "the text layer writes the fractions with a slash,
same value". The page image showed the slash; the transcriber had restyled printed `1/4` as `\frac`.
**Why the checks missed it:** nothing missed it, but only because the main agent looked at the image
instead of accepting a plausible note from the author of the change.
**Rule added:** whoever wrote a text never gives the verdict on its differences; a second reader does,
from the image (`RUNBOOK_TEX_MATH_BATCH.md` §5).
**Lesson:** a confident explanation from the author of a change is a claim to check, not a result.

## 2026-10-25 - two readers disagreed about a graph, and both were wrong

**What happened:** on CM1000 kap7 p4 the transcriber and the independent figure reader listed different
edges for one graph. Picking the more plausible reader would have shipped an error either way: the main
agent read the crop and found the transcriber had an edge `A-D` where the line bends at `E`, and the
figure reader had added a `B-D` that is not drawn.
**Why the checks missed it:** the comparison worked — it flagged the disagreement. The rule for settling
it ("decide which reader is right") assumed one of them was.
**Rule added:** a disputed figure is read again from the image by the one deciding, never settled by
choosing a side (`RUNBOOK_TEX_MATH_BATCH.md` §5).
**Lesson:** two independent readings tell you where to look, not what is there.

## 2026-10-25 - three figures I gave the author or wrote down were not measured

**What happened:** in one session, (1) an audit output filtered with `-match 'RESULT'` made three
`Resultat…` filenames look like the vault's only deviations (T3 again); (2) the run log said a batch
ended at 22:30, written as a time when it was an estimate — it ended near 03:15; (3) a status report
said 89 planted errors had been caught when the files hold 66. Each was caught later by reading the
source again.
**Why the checks missed it:** none of these passed through a check: they were typed from memory or from
a filtered view, which is exactly what `steering/scripts.md` and `environment.md` say not to do.
**Rule added:** none new — the rules exist. What changed is practice: every figure in the CM1000 docs is
now quoted from a script's output file (`out\CM1000\logs\doc-figures.txt`, `progress.txt`).
**Lesson:** a number you remember is a number you have not measured.

## 2026-10-25 - a predicted figure was derived from one scope and checked against another

The tag-conversion plan stated that after the run the audit would report `inlineStyleTags 1`, because
CM1000's `_index.md` had been deliberately excluded. The audit reported **clean**. The prediction was
written into the plan, `current-state.md`, `reentry.md` and the backlog before the run disproved it.

**The mechanism.** The converter's scope is *the audit's scope plus every `_index.md`*. The audit's own
`InScope` **excludes** every `_index.md` (`Vault-Audit.ps1`: `if($name -eq '_index.md'){ return $false }`).
So the one file left unconverted sits in the converter's population and outside the auditor's. The
arithmetic was right - 537 targets minus 1 excluded - and it was then asserted about a different
population.

**Why nothing caught it.** Every gate was run and every gate passed, because the claim was about a
*future* reading rather than a present one. A prediction is the one kind of figure no script checks:
the full run on the `%TEMP%` copy could have produced the real number in advance, and was not asked
to. Four documents then repeated it, so the error propagated at the speed of copy-paste.

**It was harmless only by luck.** The direction happened to be pessimistic: the audit came out cleaner
than promised. Had it been the other way, a run that genuinely left one deviation would have looked
exactly like the prediction and nobody would have checked.

**What to do.**

- **Name the population next to any figure**, predicted or measured, in the same sentence. "515 notes in
  the audit's scope" and "537 files in the converter's scope" are both true and are not the same number.
- **Prefer measuring a prediction to deriving it.** When a dress rehearsal on a copy exists, read the
  figure off the rehearsal. Deriving it from a scope definition is a second, unchecked calculation.
- Treat a figure that appears in more than one document as one claim with several copies. Correcting it
  means correcting all of them, which is the cost of having asserted it early.

**Same family as** the in-sample coverage entry (2026-10-15) and the `notesInScope` drift between the
audit and the census (F68): in all three the measurement was competent and the population was wrong.

## 2026-10-25 - a documented trap was misread six times, because the doc filed it as something that throws

**What happened:** finishing CM1000, six checks read as "found nothing": the F106 heading, the HT2025
row of an index, a pair confirmation with 1 of 14 files, a cut final-check report. Each time the
console output had simply stopped at the first `ö` or `–`, with exit 0 and no error.
**Why the checks missed it:** `environment.md` said "stdout capture truncates on Swedish characters",
and `traps.md` listed it among the failures that *throw*, so nothing marked it as the silent kind that
needs a second test before a negative is believed. It does not throw.
**Rule added:** `traps.md` **T27**, reproduced in isolation; the footer corrected; `environment.md`
points at it.
**Lesson:** where a fact is filed decides how it is used. A silent failure filed as a loud one is
read as if it would announce itself.

## 2026-10-25 - a file normalised to its majority line ending was mixed again an hour later

**What happened:** `lessons-learned.md` was normalised to CRLF, its majority. An hour later it was
mixed again (1109 CRLF, 33 LF): git stores it LF and the write tool appends LF, so every new entry
re-mixed it. `Test-DocHygiene.ps1` reported nothing, because it treated any CR as a note.
**Why the checks missed it:** the only check of `.kiro/` line endings could not tell a uniform CRLF
file (harmless, and what every fresh clone is) from a mixed one. Its blank-line count was blind to CRLF
too: normalising to LF surfaced five runs of blank lines that had always been there.
**Rule added:** `Test-DocHygiene.ps1` `mixedEol` (a finding only when CRLF and lone LF share a file)
and a CRLF-aware blank-line count. The file was normalised to LF, the form that both git and the
writing tool produce.
**Lesson:** normalise to the form the writers produce, not the form the file happens to have most of.

## 2026-10-25 - a plan acted on a measurement that had become false while it was reviewed

**What happened:** the lessons plan said the empty `SF1686` folder "is gone" (`Test-Path` False at
15:50) and planned to strip it from `current-state.md` and `reentry.md`. A reviewer read the folder an
hour later and it was back, re-created by Drive at 17:32 — the re-creation `environment.md` already
describes, a second time.
**Why the checks missed it:** the plan treated a single reading of state that another process owns
as a fact. Only an independent reviewer who looked again caught it.
**Rule added:** none new: `environment.md` says to re-run the switch-less audit minutes after a
deletion. What changed is practice: state owned by Drive, git or another agent is re-read immediately
before the edit that depends on it.
**Lesson:** a measurement of something you do not control has a shelf life; read it again before
acting on it.

## 2026-10-25 - the file is the evidence, never the subagent's summary

**What happened:** a figure-reading subagent replied "figcompare rerun = 0 differences" while the file
still held one difference; another called a 10-against-8-edge disagreement "a comparer artifact",
which was true but was only established by reading both blocks and the crop. Both summaries were
confident and specific.
**Why the checks missed it:** nothing would have: the gate reads the files, but a summary read instead
of the files bypasses the gate entirely.
**Rule added:** the figure brief now tells the reader to re-open the comparison file before replying;
pdf2md's runbook §8 records it. The main agent reads every file a stage wrote that a decision rests on.
**Lesson:** a subagent's reply tells you where to look, not what is there.

## 2026-10-25 - I fixed an ambiguous-key bug in one code path and left it in its sibling

**What happened:** the exam restructure (F109) paired each `.md` with its `.pdf` by basename, and
`ks1_sol.pdf` exists in seven years, so a file paired with the wrong year's PDF. The dry run caught it
and I keyed the pairing on `(year, basename)`. The **same basename-keying** was also in the `related:`
rewrite, which I did not touch; 33 of 58 `related:` links then pointed at the wrong year's pair, and
only the independent audit found it.
**Why the checks missed it:** my own verifier passed (see the next entry). The bug and its fix were in
my head as "the PDF pairing", not as "every place that resolves an ambiguous basename".
**Rule added:** none mechanical. The practice: when a fix is "this key was not unique enough", grep for
every other use of the same key before calling it done - a repeated basename, a stem, an id. A fix to
one copy of a pattern is a lead to its siblings, not a closure.
**Lesson:** the bug you just fixed has relatives; go and look for them.

## 2026-10-25 - my verifier checked that a link resolved, not that it was the right link

**What happened:** after the restructure I verified `related:` links by testing that each `[[target]]`
named a file that **exists** in the new layout. All 58 "resolved", so I reported 0 broken. 33 of them
resolved to the **wrong year's** pair (`HT2021 KS1` linked to `[[HT2025 KS1 - Lösningar]]`, which does
exist). The independent audit caught it by comparing the link's year to the file's own year.
**Why the check missed it:** existence is necessary, not sufficient. A wrong-but-existing target passes
an existence check every time - the check cannot see intent, only presence. This is the same shape as
the figure gate that accepted any line containing `only in A` (F108): presence of a token, not
correctness of the decision.
**Rule added:** a link or reference check must assert the *relationship*, not just that the target
exists - same year, same pair, same chapter, whatever the link is supposed to mean. For the restructure,
the correct target was derivable (the pair is always same-year), so the check could compute the expected
link and compare, rather than ask the weaker question.
**Lesson:** "it resolves" is not "it is right"; verify the property the reference is supposed to carry.

## 2026-10-25 - eleven subagents in parallel produced nothing, and the run said only "throttled"

**What happened:** for the CM1000 tentaanalys, eleven analyst pipelines were started at once. The
service throttled one stage and the whole blocking call returned; not one section had been written.
A rerun with six stages timed out on a single response after 300 s, again with nothing on disk.
**Why the checks missed it:** there was nothing to check — the failure was that no file appeared, and
the only signal was one error line naming one stage.
**Rule added:** at most three pipelines at once; every brief that writes a long file says "one tool
call per response, append at most 8 rows per call", so a cut-off response loses one chunk, not the
file. After any failed or dropped run, list which output files exist and check them before re-running
— a "Group wait channel dropped" result twice hid stages that had in fact finished.
**Lesson:** a subagent's deliverable is the file on disk; measure that, not the pipeline's return.

## 2026-10-30 - a completeness check reported 713 losses in a file that had lost 4 things

**What happened:** converting the HT100X Canvas material, the per-page completeness diff — the check
whose whole job is to find content the extractor silently dropped — reported **713 residual lines** on
a 66-page example report, **125** on a 26-slide deck and 57 on another. Read as a result, that says the
conversion is unusable. Read correctly, it says the *measurement* was broken: the normaliser stripped
markdown emphasis but not bullet glyphs (`•`, `▪`, `o`), so every bulleted line on every slide read as
missing; the comparison was line-by-line against a set of the output's lines, so a different line wrap
read as loss; and justified prose breaks words with a hyphen (`styr-\nmetoder`), which the extractor
correctly joins. After folding the output into one whitespace-normalised blob, de-hyphenating the PDF
text and stripping bullet glyphs, the same three files reported 213, 7 and 3.

**Why the checks missed it:** nothing was green — the check was *screaming*, and that is the failure
mode. A number too large to act on gets explained away as "conversion noise" exactly as readily as a
number too small gets trusted. Both are the same mistake: accepting a count without classifying it.
The runbook already said *"beware your own normalizer or it will invent losses"*; it was read as a
caution rather than as a step, so no fixture ever tested the normaliser itself.

**Rule added:** a completeness diff is not finished when it produces a count — it is finished when
**every residual carries a reason**. The classifier now labels each one (TOC dotted leader, running
header, bare URL, math-italic glyph, short label, re-wrapped prose with ≥ 80 % of its words present)
and the gate fails on the count of **UNEXPLAINED**, not on the total. On this batch that turned 269
raw residuals into 0 unexplained and surfaced **5 real losses** — among them a four-row table that had
lost the names of the three search tools it existed to list, which no count would have distinguished
from the bullet-glyph noise burying it.

**Lesson:** when one class of difference dominates a diff, fix the comparer before adjudicating
anything it reports. An implausibly large count is a broken measurement until proven otherwise, and
the proof is a reason per item.

## 2026-10-30 - the guard checked destinations, so it could not see a file set to be deleted and moved

**What happened:** the dry run of the HT100X restructure printed `62 move, 1 copy, 28 delete` with
`problems=0`. It was wrong: one file — the new 2024 example report, which exists in Temp as two
byte-identical copies — had its md5 in the duplicate-deletion list *and* in the keep-and-rename map.
Apply would have deleted it and then thrown `FileNotFoundError` on the move, halfway through a
62-action run against 1.2 GB of gitignored files. The script had three sanity checks: no duplicate
destinations, no destination already present, no source moved twice. All three passed, because the
conflict was between two **operations on one path**, which none of them compared.

**Why the checks missed it:** the guards were written against the mistake that felt likely (two files
landing on one name) and the action counts looked plausible — 28 deletions for "15 Temp duplicates plus
superseded files" reads fine until you compute what it should be. The only reason it surfaced is that
the dry-run report lists every action and the file appeared twice.

**Rule added:** a manifest-driven mover asserts `moved_from ∩ deleted == ∅` before it writes anything,
and the per-bucket counts are asserted against the plan's numbers rather than eyeballed. More
generally: a guard over *destinations* says nothing about *sources*, and a plan that partitions a set
must assert the partition is disjoint, not merely that each part looks right.

**Lesson:** list every action in the dry run, and check the arithmetic of the partition. "0 problems"
means only that the checks you wrote found nothing.

## 2026-10-30 - the subagent timeout is about prompt length, not stage count

**What happened:** two three-stage review pipelines failed with
`stream timed out receiving the response after 300 s`, and in both cases one named stage took the whole
call down with it — no stage's output was kept. The briefs were long: full file lists, six numbered
attack angles, several hundred words each. Re-issued as a **single** stage with a short brief and an
explicit `at most 4 tool calls` budget, it completed in under a minute; a **two**-stage version with
equally short briefs also completed. This refines the 2026-10-25 entry, which blamed the stage count.

**Why the checks missed it:** nothing to check — the call returns an error naming one stage, which
makes the stage look like the variable. Stage count was the thing that changed between the failing and
succeeding runs *as well*, so the obvious lesson was the wrong one.

**Rule added:** keep a reviewer brief short enough to read in one screen and give it a **tool-call
budget** in the prompt (`at most 10 tool calls`) plus a line budget on the answer. Where the question
is mechanical — counts, hashes, name uniqueness, path lengths — write a script instead of
commissioning a reviewer: it is faster, it is reproducible, and it is the only form of review that can
re-measure the claim rather than read it for plausibility. Both false figures in this plan were found
by a script, not by a subagent.

**Lesson:** a reviewer that cannot reproduce a number can only check whether it sounds right. Spend
subagents on the questions that need judgement, and scripts on the ones that need arithmetic.

## 2026-10-30 - a rule applied outside its scope caused the exact failure the rule prevents

**What happened:** `traps.md` **T1** says a `.ps1` file must be pure ASCII, because PowerShell 5.1
mis-decodes it and Swedish literals then match nothing. Writing a **Python** generator for the HT100X
proposal I carried that habit across, and built every Swedish string from single-character
shorthands: `H = chr(0xF6)`, `A = chr(0xE5)`, then `"godk" + A + "nd"`. `å` and `ä` are one keystroke
apart in my head and indistinguishable in that notation, so three strings came out wrong:

- the output filename became `godkånd` instead of `godkänd` — **both files**, plus two frontmatter
  fields, written and committed to disk under a misspelt name;
- the heading list contained `"M" + A + "ls" + A + "ttning"` = `Målsåttning`, so the matcher never
  fired and **three sections** came out as inline prose instead of headings;
- the same construction appeared in a regex, where a non-match is silent by definition.

Python source with a UTF-8 coding declaration handles `å ä ö` literals perfectly. The rule I was
obeying **does not apply to `.py` at all** — it is specific to how PowerShell 5.1 loads a script.

**Why the checks missed it:** every check I had was about *content*, and the content was right. The
two-way verification passed — 132 of 132 text-layer lines present, word multiset identical — because
the filename is not content and the heading level is not a word. The script printed `APPLIED ok`. It
was caught only by listing the folder afterwards and reading the result, which is also how the
heading problem surfaced one step later.

**Rule added:** before applying a constraint, check **what it is a constraint on**. T1 is about
`.ps1`; `.py`, `.md` and `.json` take literals. And where a non-ASCII literal genuinely cannot be
used, prefer `\uXXXX` escapes over arithmetic on `chr()` shorthands — `\u00e4` is checkable by eye
against a table, `A` is not. Then assert the result: a generator that derives a filename must print
the name it wrote, and a structural transform must report its own counts (headings found, labels
matched) so a silent zero is visible.

**Lesson:** a safety habit carried outside its scope is not free — it replaced a class of error that
could not occur here with one that did. The generalisation is uncomfortable and worth keeping: *every
defensive rule has a scope, and obeying it beyond that scope is itself a defect.*

## 2026-10-31 - four lessons from moving the thesis out of the vault

**A verification list can substitute existence for correctness, and read as thorough.** The plan's
first acceptance list had ten assertions. An adversarial *test-the-tests* pass, handed seven
realistic implementation mistakes and asked only whether each would be caught, found **four misses**
- and two of the assertions were worded so as to pass on the exact failure they existed to catch:

- *"`course-material/` holds 36 `.md`"* - a flat copy of all 36 into one folder also totals 36. The
  eight-folder structure was the point and nothing asserted it.
- *"every asset link resolves on disk"* - the vault is on the same machine, so a link left pointing
  at the vault **resolves by accident**. The assertion had to become *resolves to a target under
  `course-material/assets/`*.
- *"`PROJECT-CONTEXT.md` names the supervisor"* - nothing asserted that `TIMELINE.md`'s
  "Do not assume. Ask." was superseded, so the folder could have contradicted itself. A path map
  resolves stale **paths**; nothing was resolving stale **facts**.
- *"the skills are in their end state"* - a finding citing a round number that does not exist would
  pass. That is the phantom-citation failure already recorded here on 2026-10-31 for
  `write-human-voice`, reappearing in a different shape within the same day.

The general form: **an assertion about a count, a path's existence, or an end state is not an
assertion about correctness.** Write what the expected value *is*. The cheap way to find these is to
list the plausible mistakes first and ask of each whether the gate fires - which is a different
question from "is the gate reasonable".

**A key both sides carry can still be a broken test.** Matching the two course-material trees on the
`source_file` frontmatter key scored **0 of 28** and looked like a finding about divergence. It was a
broken test: one tree records its own former filename there, the other records the renamed PDF it was
converted from. Re-matching on body word sets gave 26 of 28, eighteen of them exactly. `traps.md` T3
says to treat an extreme count as a suspect measurement; the trap is sharper than that, because
**both sides having the field is what makes the comparison feel safe.**

**A copy between two trees carries the source's judgments, not the destination's.** The vault files
three example proposals as current material in `02 Förslag på examensarbete`. The exjobb folder had
deliberately retired the same three into `archive/` when the proposal was approved, and its own rules
say "Never delete; move here". A straight copy of the vault tree would therefore have **promoted
retired material back to live**, breaching an explicit instruction, and the first verification list
would have passed it because it counted files without asking where they sat. The same shape applied
in reverse to the blank KTH proposal form: the author deleted it and wrote "Do not recreate them", so
copying the vault's copy in would have undone a deliberate deletion. **When two trees hold the same
documents, the difference that matters is not the files - it is which tree's judgment about them is
current.**

**A rule family that covers every subfolder may not cover the folder.** `.gitignore` had rules for
`Filer/Canvas/`, `Filer/Webbsidor/` and `Filer/Eget arbete/`, and a fourth was added for
`Filer/Källor/`. All four name a *subfolder*. `Filer/_AI-GUIDE.md` sits at `Filer/`'s own root and was
matched by none of them - untracked rather than ignored, in a public repository, carrying four
Ericsson equipment designations. It was found only because the plan required a forbidden-string scan
over the vault; no existing check looks for this, and `documentation-standard.md` already records that
the work-identifier rule has no check. **Enumerating a family of rules is not the same as covering
the space they are meant to cover.**

## 2026-11-01 - two checks that could not see what they claimed to check

**An audit asserted a source was not held without reading the file that owns that fact.** The
2026-10-31 core-set audit told the author that two Spår 2 claims rested on "a paper nobody holds",
and he went and downloaded it. `exjobb/corpus/SOURCES.md` had listed it since R01 as full text and
in the notebook. The audit's agents had been handed the local PDF folder and the claim files — not
`SOURCES.md`, which the corpus's own one-owner-per-fact table names as the owner of "is this source
held". The PDF folder held only the core set, so anything outside it was invisible to the audit.
**Before asserting an absence, read the owner of the fact, not the nearest place it might show up.**

**A gate's pattern excluded the case its extra branch was written for.** `x09_verify.py`'s
dead-reference gate gained a branch for `../`-relative paths after a reviewer found one such link by
hand, and then reported 0 dead. Its regex required an alphanumeric first character, so no `../`
path ever reached the branch, and 20 links in `exjobb/corpus/` pointed above `exjobb/` the whole
time — left by the move of `corpus/` out of `query-notebooklm/`. A separate scan found them; the gate
fired on all 20 once its character class admitted `.`. **A branch added to a check is not coverage
until the check has fired on an instance of it.** The same restructure never ran
`exjobb/corpus/validate.py`, which the folder's `AGENTS.md` requires whenever `corpus/` changes, and
the validator failed for a day on the moved `LOCAL-ADAPTATION.md`. The folder's own validator is a
gate the acceptance test should have called first.

## 2026-11-01 - a forbidden-string scan only covers what was written before it ran

The session that added `.gitignore` lines to keep four Ericsson equipment designations out of this
public repository closed with a scan reporting **0 hits in all 651 tracked files** - and then
hand-wrote `.kiro/steering/current-state.md`, a tracked file, naming all four in a paragraph about
whether they were sensitive. No check ran on that file: the scan in `x10_closeout.py` covered only the
files that script edited, and the session's final gates were the doc-hygiene and acceptance checks,
neither of which looks for identifiers. It was found the next day by a scan over every tracked and
every untracked-but-not-ignored file. It was never committed, and it is removed.

The shape is the one `environment.md` already gives for the audit - run it last, after all your
edits - applied to a check that `documentation-standard.md` records as having **no** automated
enforcement at all. **A forbidden-string scan is evidence only about the files written before it
ran.** Run it as the very last step, over every tracked file and every untracked file that is not
ignored, and treat any write after it as unscanned. Writing the sentence that explains why a term is
sensitive is the easiest way to leak it, because that is the one place the term is the subject.

## 2026-11-01 - an audit's correction list was itself four-fifths wrong

The 2026-10-31 core-set audit gave five corrections to make "today". A re-check before acting on them
found four false. Three sentences reported absent from `hoefler2015` are in both the Markdown and a
fresh `pdftotext` extraction of the PDF — one of them differs in the Markdown only by an *fi*
ligature. `netbeheer2024`'s "wrong 15 %" was already recorded as 10 % by the corpus line, which
already rejected the 15 %. A re-key the audit asked for is forbidden by the corpus's own README once a
line cites the key. A source called missing had been held since R01.

Two causes, both of the kind this file already warns about and neither caught by the audit's own nine
gates. **The absences rested on one plain search of one extraction** (`traps.md` T17), run by a
reviewer whose job was to find fault and who therefore stopped at the first negative. And **two
findings compared the paper with what the audit assumed the corpus said**, without reading the corpus
line they proposed to correct. The one finding that held — `dias2024`'s fabricated quote — is the one
that was checked first-hand, twice.

**A correction is a claim about two things: the source, and the record being corrected. Read both,
and confirm any absence with a second, independent extraction, before writing a word of it.** A
reviewer's negative is a lead, exactly as a chat answer is.

## 2026-11-03 - a fix at the destination was undone by the tool that writes there

On 2026-11-01 `yeo2020`'s Markdown in both `Källor/` folders was renamed, because its 269-character path
crashed `Vault-Audit.ps1`, and every check passed (F114). Twenty minutes later the converter's pipeline,
which writes those folders, re-deployed the long name beside the renamed file, and it rewrote the file
twice more before morning. The checks had run before the re-deploy, and nothing re-ran them after it. The
pipeline's stem map is append-only by design, so its next run would always have restored the old name.

The converter then explained the duplicate in its hand-off. It called the short file "the earlier one",
because its creation time was older, and said the long name "matches the PDF". Both were wrong: a rename
keeps a file's creation time, and the PDF in both folders had the short name. Following its advice would
have deleted the correct file and made the audit's crash permanent (F115).

**A file another tool generates is fixed at that tool, or it is not fixed.** Change the name where it is
produced, add a guard there that refuses the bad state, and re-run the destination's checks after the
tool has run. A creation time is evidence of a file's origin only if nothing renamed or copied it.

## 2026-11-03 - a note saying text is absent rested on one wording

The reading guide written into the thesis corpus on 2026-11-01 said a paper's "over an order of
magnitude" was not in its prose. The paper prints "more than an order in magnitude". The check behind the
note had searched for "order of magnitude", once. `traps.md` T17 already forbids reporting an absence
from a single negative, and the same session applied that rule to every correction it made. It did not
apply it to its own notes, because a note did not look like a claim.

It was found only because another agent's changelog prompted a re-check of everything built from the
converted text. **A sentence saying something is absent is a claim, and gets the same test as one:
several wordings, two independent extractions, before it is written.**
