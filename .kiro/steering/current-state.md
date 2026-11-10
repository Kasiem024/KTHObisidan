---
inclusion: auto
description: In-flight state for work that is currently unfinished. Read at the start of any session; update it when pausing mid-task. Empty means nothing is in progress.
---

# Current state

**Nothing in flight (2026-11-03).** The HT100X work of 2026-10-31 to 2026-11-03 is closed and recorded as
**F113**, **F114** and **F115**. What the thesis needs next lives in `exjobb/`, not here.

## Where the thesis work happens

**`C:\Users\ekasalm\labtools\exjobb` is the authoritative home for HT100X** since 2026-10-31 (the
author: *"exjobb blir huvudmappen"*). Its front door is `exjobb/AGENTS.md`; its state and next steps
are `exjobb/PROJECT-CONTEXT.md`, whose "Open items / next steps" opens with a dated 2026-11-02 block.
That work runs from the `labtools` repository, so **this vault's steering is not loaded there** — read
this file, and `traps.md` and `environment.md` before writing a script, by absolute path.

**Information flows vault → `exjobb/`, never back.** `exjobb/` holds Ericsson-internal material and
this vault is public.

## Four things that are his to decide

1. **Committing this vault.** Nothing from 2026-10-30 to 2026-11-03 is committed — F111 to F115, the
   `.gitignore` rules, the reports, the steering and lessons edits. When he asks for a commit, stage
   files by name. `C:\dev\pdf2md` has uncommitted changes too, some of them F115's (its `docs/`); stage
   those by name as well.
2. **`_to-review/kiro-skills/` is resolved (2026-11-10).** An Antigravity agent had moved `.kiro/skills/`
   there on 2026-10-29 under its "ambiguous items go to `_to-review/`" rule, after porting the skills to
   `G:\My Drive\Jag\Gemini\Antigravity\skills\`. Those ports are rewrites Kiro does not load, so the
   author had all 14 files moved back. `git status` and `git diff --numstat HEAD` on `.kiro/skills` are
   now empty, and the audit's only remaining deviations are the 5 from the empty `SF1686` folder.
3. **Whether the Ericsson equipment designations are sensitive.** Four designations from the approved
   proposal sit in four gitignored vault files (F113). They are named there and deliberately not here,
   because this file is tracked. The proposal itself will be public on DiVA.
4. **The literature study.** As of 2026-11-03 nothing in the corpus is `[VERIFIED]` and no database
   search is logged, in week 2 of 10. Two of its "no source does X" lines were tested against the local
   full texts on 2026-11-03 and stand, which establishes nothing: the database searches are the test.
   The plan is in `exjobb/PROJECT-CONTEXT.md`.

## Hand-offs to other agents, not done here

- **The thesis agent** (`exjobb/thesis/`, off limits to this work): `chapters/1-introduction.tex` line
  21 names `dias2024` in a planning comment for the base-station example. That source's only claim
  line was retracted on 2026-11-01, because its quote is not in the paper. Recorded in
  `exjobb/PROJECT-CONTEXT.md`, which that agent reads.
- **No other hand-off is open.** The converter agent's session ended before its last task, and its part
  was done here on 2026-11-03 (F115). A future converter session starts at
  `C:\dev\pdf2md\docs\CONVERSION_LOG.md` §62, which says what changed in its files and why.

## Verification, for anyone re-checking

Scripts in `C:\dev\pdf2md\out\HT100X_Canvas\_work\`, run with `C:\dev\pdf2md\.venv\Scripts\python.exe`:
`x09_verify.py` for the restructure (16 gates), `x23_verify.py` for the corrections (15 gates) and
`x41_followup_verify.py` for F115 (18 gates); their recorded inputs are in `_work\state\`. From
`labtools`: `python exjobb\corpus\validate.py`, which must report 0 errors and 0 warnings. In `pdf2md`,
`prep\kallor\s9_verify.py` is the conversion's own gate: 21 PASS, and exit 1 by design while
`chandy1979` has no text layer. Backups of every destructive step are in `%USERPROFILE%\exjobb-backups\`.

---

**How to use this file:** write it before a long operation and when pausing an unfinished task; reset
it to "nothing in flight" as soon as the work is done. Finished work belongs in
`Meta/Vault Findings & Backlog.md`, not here — a stale state file is worse than an empty one, and this
file has demonstrated that by corrupting a review. The format, and the table of where every durable
fact lives, are in `.kiro/README.md`.
