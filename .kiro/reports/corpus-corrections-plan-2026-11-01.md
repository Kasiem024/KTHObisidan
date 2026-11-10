---
tags:
  - meta
description: "Plan for the corpus corrections, the reading guide and the Källor clean-up of 2026-11-01, after a two-method re-check overturned four of the core-set audit's findings."
---

# Plan — corpus corrections and Källor clean-up, 2026-11-01

**Status: reviewed by three adversarial lenses and implemented 2026-11-01 (F114), verified by `x23_verify.py`, 15 of 15 gates.**

The author approved the items offered after the core-set audit: strike the bad claims, bring the
reading guide into exjobb, and fix the vault audit crash. **`thesis/` is off limits** — other agents
are working there. The converter agent finished `fujimoto1987.md` at 21:20–21:27.

## 1. What the re-check found before anything was written

The audit's correction list was re-checked against the corpus's own rules and against the papers
with **two independent extractions** — the pdf2md Markdown and a fresh `pdftotext` of the PDF, both
normalised for whitespace, hyphenation and Unicode (`x17`, `x18`). A fragment counts as absent
only if both return 0.

| Audit said | Re-check | Action |
|---|---|---|
| `dias2024`'s quote is fabricated | **Confirmed.** The sentence, `10% in SE2`, `70% in SE3`, `20% in SE4` and page `2790` are absent in both. Also wrong: "no hardware is reported" — §VI.B names an i7-8650U, 32 GB, Gurobi. True: "one thousand" base stations (7/6 hits), three bidding areas, day-ahead bidding | **Retract** |
| `hoefler2015`'s "15 of 95" figure does not exist | **False.** `only 15 mention some measure of variance`, `15 (38%)`, `did not include the absolute performance of the base case` and `Only two out of 95 papers report confidence intervals around the mean` are **all present in both** extractions, in §2.1.1 and §3.1.2. The audit reviewer's "0 hits" was a single-method negative | **None** |
| `netbeheer2024`: the corpus records 15 %, the paper 10 % | **False — a misreading.** The corpus line already quotes the 10 % criterion and already says the Deep Research report's 15 % "is not what this document says" | **None** |
| Re-key `law2019` → `law2022` | **Against the corpus's own rule.** README §7: a key "may be renamed until an evidence line first cites it. After that it is permanent, and the `citation` field carries the truth." Four lines cite it; the citation already reads WSC 2022 | **None** |
| `fujimoto1987` is not held | False, corrected earlier today | — |

So **one** of the audit's five correction findings survives. That changes this plan more than any
review could, and it is the first thing the author must be told.

## 2. The work

**A. Corpus (`exjobb/corpus/`)**

1. **Retract `F3-fleet-simulation.md:19`** by README §6: move the line to `## Retracted`, unchanged,
   and append ` — retracted 2026-11-01, outside a round: <reason>`. `validate.py`'s `HISTORY` pattern
   is `—\s*retracted\b`, which this matches. The reason names both extractions, the absent strings,
   the false hardware statement, and what the paper does say in §VI.B, so a student can re-derive.
2. **README §6**: the retraction form says `at R##`. Student readings and full-text checks happen
   outside rounds, so extend it to also allow `retracted YYYY-MM-DD, outside a round`. One sentence.
3. **`STATE.md`**: F3 facet line `15 claim lines (3 retracted)` → `14 (4 retracted)`, and its
   "Covered: 1,000 base stations" item marked as resting on a retracted line; the #114 rename marked
   confirmed by the user; and the **reading guide** (§3) added to the reading list.
4. **`LOCAL-ADAPTATION.md` §6**: one workflow-lessons row — the re-check, and the rule that an
   absence is acted on only after a second, independent extraction.

**B. `Källor/`, both trees (free since the converter finished)**

1. **exjobb's `_INDEX.md`** lacks the converter's `fujimoto1987` row and still says 20 documents; the
   vault's has both. The diff between them is exactly those two lines, so copy the vault's in.
2. **Both `_INDEX.md`**: "all 16 sources are born-digital; no OCR" is wrong twice over — 21 documents,
   and `fujimoto1987` is OCR. Rewrite that one line.
3. **Shorten `yeo2020`'s filename in both trees** — drop the trailing ` - NIST Technical Series
   Publications`. Vault path 269 → 232, under the 260 limit that crashes `Vault-Audit.ps1`. Both
   trees, so the names stay identical and a future copy cannot bring the long one back. Touches the
   PDF, the `.md`, the `.md`'s `source_file` field and two links per `_INDEX.md`. No asset carries
   the long name (measured: 0). The vault file needs the `\\?\` long-path prefix to be opened.
4. **`Källor/_AI-GUIDE.md`**: §2 counts (22 PDFs, 21 `.md`) and §4 — `fujimoto1987` has landed; keep
   its warnings, now from its own frontmatter: OCR prose, figures and captions read from the image,
   printed page = PDF page − 3.

**C. Vault**

1. **Correct the audit findings report** with a second correction section, and fix the passages that
   assert the three false findings.
2. **`lessons-learned.md`**: the audit acted on a reviewer's single-method absence; three of four such
   findings were false.

**D. Logs**: one dated `AI-USAGE.md` entry. No `TIMELINE.md` entry — nothing here changes scope or the
proposal (README §6 rule 3), and the audit's false findings never reached an exjobb file.

## 3. The reading guide, every section located by `x19`/`x21` before being named

| Source | Read |
|---|---|
| `lu2024` | §2.3 *Analysis of the costs in serverless workflow*; §5.1 *Evaluation setup* |
| `devinco2024` | §4 *Results*, Table 2 |
| `fujimoto1987` | §4.4 and Figures 7–8 (claim 1); §4.7 *Message Population and the Avalanche Effect*, Figures 13–14 and 19–20 (claim 2). Read figure values from the PDF; claim 2's "over an order of magnitude" is not in the prose (0 hits), so it can only come from a figure |
| `fujimoto2017` | §5 *Key ideas in conservative synchronization*; §6.1 *PHOLD and the conservative vs. optimistic debates* |
| `sano2022` | §V *Comparison of computing time*; §IV.B *Stability of current control* |
| `ali2026` | §4.1 *Comparison against constant efficiency P/Q model*; §5 *Conclusion*. The corpus's word "overload" is not the paper's (0 hits) |
| `yeo2020` | §5 *Usage of validation level* |
| `netbeheer2024` | §5 *RMS GU models and validation*; the EMT annex repeats the criteria in its own §5 and §6 |
| `idrisov2025` | *Digital twin transient response following* and *Impact of parameter deviations* — the Markdown carries these subheadings but not their parent section number |
| `barbierato2022` | *Setup execution time*; *Average time step duration* |
| `dias2024` | §VI.B *Simulation setup* — its only claim line is retracted |
| `ashrae2002` | §5.4 *Design of a savings measurement process*; §6.3.2.2 — **in the Markdown it sits under the heading 6.2.5**, because the conversion lost the 6.3 headings: search `not recommended if less expensive` |
| `auvthruster2024` | *Comparative analysis* |
| `hoefler2015` | §1 *Introduction* (HPL, 50 runs); §2.1.1 *Use speedup with care*; §3.1.2 |
| `mytkowicz2009` | §3 *Experimental methodology*; §7 *Solutions* |
| `law2019` | Step 5 and Step 6 in §1.1; §2.8. The held copy is WSC **2022** |
| `chen2026` | §V *Performance and scalability*; §IV *Validation against commercial simulator* |

Reading order, against the clock: `lu2024`, `devinco2024`, `fujimoto1987`; then `sano2022`; then
`hoefler2015`; then `yeo2020` and `netbeheer2024` §5; then the two `ashrae2002` passages; the rest as
chapters need them. **The source-to-chapter map stays out**: `thesis/writing/material.md` owns that,
and a second copy would drift.

## 4. Verification — every gate names its expected value

1. `validate.py`: 0 errors, 0 warnings.
2. The retracted line is the original line **byte for byte** plus the note; F3 goes 15/3 → 14/4.
3. `[VERIFIED:` in `evidence/` stays **0**.
4. Every heading the reading guide names exists in its `.md`.
5. Per tree: 22 PDFs, 21 `.md`; every `.md`'s `source_file`/`source_pdf` resolves to a PDF in the
   same tree; both `_INDEX.md` identical; every `_INDEX.md` link resolves; no path ≥ 260.
6. `x09_verify.py` 16/16, with the F3 edit declared.
7. `Vault-Audit.ps1` **completes** and prints a `RESULT` line. Its known deviations (`_to-review/`,
   `SF1686`) are not this work's.
8. `Test-DocHygiene.ps1` clean; linter clean on edited vault notes.
9. **Last**, the forbidden-string scan over every committable vault file.

## 5. Open for review

1. Is retraction right for `dias2024`, given that part of the line is true?
2. Is renaming `yeo2020` in **both** trees justified, when only the vault path is over the limit?
3. Is extending README §6's retraction form a convention change the corpus owner should decide?
