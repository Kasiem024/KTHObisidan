---
tags:
  - meta
description: "Findings of the first-hand audit of HT100X's 16-source core set against the full texts, 2026-10-31: one fabricated quote and the confirmed time-step gap. Four of its other correction findings proved false on a re-check and are withdrawn in place."
---

# Findings — core-set audit, 2026-10-31

Plan: `core-set-audit-plan-2026-10-31.md`. Six track agents read the full texts, each checked by its
own reviewer, plus a cross-cutting attribution pass. Gates: corpus unmodified (53 of 53 files,
0 changed), `[VERIFIED:` in `evidence/` still **0**.

Every claim in the corpus was derived from NotebookLM chat answers relayed by hand. This is the first
time anyone compared them to the sources.

## Correction, 2026-11-01: `fujimoto1987` was held all along

The first version of §2 and §6 said `F1`'s two measurement claims rested on "a paper nobody holds",
and told the author to fetch Fujimoto 1988 or drop the claims. **That was wrong.**
`corpus/SOURCES.md` has listed `fujimoto1987` since R01 — Fujimoto RM, *Performance Measurements of
Distributed Simulation Strategies*, Technical Report UUCS-87-026, University of Utah, 1987 — as full
text and in the notebook (#114 in R38's list). The key was right; the 1988 SCS paper in
`fujimoto2017`'s reference list is a later version of the same study. The author downloaded the paper
again on this report's advice before the mistake surfaced.

**Why the audit got it wrong.** Its agents were given `Källor/` and `corpus/evidence/`, and not
`corpus/SOURCES.md` — the file the corpus names as the owner of whether a source is held. `Källor/`
held only the core set and Simon's extras, so a source outside both was absent from everything the
audit read. That is `traps.md` T17's shape: an absence asserted from a place that could not show
presence.

**The author's decision, the same day: keep both.** `fujimoto2017` stays core for the vocabulary and
the conservative/optimistic landscape; `fujimoto1987` joins it as the measurement study behind the
two claims. The core set is **17**. The rest of §6 is unchanged and still the author's to decide.

The passages below are corrected in place; this section is the record of what changed.

## Second correction, 2026-11-01: four of the five correction findings were false

Before acting on §6's correction list, each item was re-checked against the corpus's own rules and
against the papers with **two independent extractions**: the pdf2md Markdown and a fresh `pdftotext`
of the PDF, both normalised for whitespace, hyphenation and Unicode
(`C:\dev\pdf2md\out\HT100X_Canvas\_work\x18_recheck.py`). A string counted as absent only if both
returned 0.

| Finding | Re-check |
|---|---|
| `dias2024`'s quote is fabricated | **Held.** Absent in both extractions. Retracted 2026-11-01 |
| `hoefler2015`'s "15 of 95" does not exist | **False.** All three quoted sentences are in both extractions, in §2.1.1 and §3.1.2 |
| `netbeheer2024`: the corpus records 15 % | **False.** The corpus line already records 10 % and rejects the report's 15 % |
| Re-key `law2019` to *law2022* | **Withdrawn.** README §7 forbids renaming a key once an evidence line cites it |
| `fujimoto1987` is not held | **False**, corrected above |

**Why.** The absences rested on a reviewer's plain search of one extraction; one of the hoefler2015
sentences differs in the Markdown only by an *fi* ligature. Two other findings compared the paper with
what the audit assumed the corpus said, without reading the corpus line. The one finding that held is
the one that was verified first-hand, twice. The passages below that asserted the false findings are
struck through in place.

## 1. The most serious defect: a fabricated quote in the corpus

It is the most serious **defect**, and a review was right that it is not the finding that most
changes the plan — that is §5. Fixing this costs one retracted line; §5 shapes ten weeks.

`corpus/evidence/F3-fleet-simulation.md` line 19 carries this as a **quotation**, attributed to
`dias2024` and sourced to round R13:

> "The total number of BSs is 1000, distributed among the three bidding areas according to the
> proportion of BSs in each region: 10% in SE2, 70% in SE3, and 20% in SE4."

Searched in the held paper:

| String | Occurrences in the source |
|---|---|
| `10% in SE2` | **0** |
| `70% in SE3` | **0** |
| `20% in SE4` | **0** |
| `70%` anywhere | **0** |
| `1000` | **0** — the paper writes "one thousand", 7 times |
| page `2790`, the cited location | **0** — the paper's pages are 163787–163804 |

So the sentence is not in the paper, the three percentages appear nowhere in any form, and the page
citation is wrong. `SE2`, `SE3` and `SE4` appear once, merely naming Sweden's bidding areas, with no
percentages attached. Found by the track agent, confirmed independently by its reviewer, then by a
third reviewer that checked whether the figures might sit in a table or a caption, and finally
first-hand.

**This is the whole justification for the audit.** A fabricated verbatim quote with invented numbers,
sitting in the evidence file under `[UNVERIFIED]`, would have become fabricated data in a KTH thesis
had anyone cited it. It is `dias2024`'s **only** claim line.

## 2. Three more defects of the same family — all three withdrawn on re-check, 2026-11-01

~~**A figure that does not exist.**~~ **Withdrawn 2026-11-01: the figure exists.** `hoefler2015`
§3.1.2 reads *"only 15 mention some measure of variance … Only two out of 95 papers report
confidence intervals around the mean"*, and §2.1.1 reads *"15 (38%) of them did not include the
absolute performance of the base case"*. Every quote in `F7`'s line is in the paper, and the line
already says that pairing 15 with 95 is its own step.

**Two claims whose source this audit failed to find — corrected 2026-11-01.** `F1`'s two
measurement claims cite `fujimoto1987`, the 1987 technical report, which the corpus has held in
full since R01. The first version of this report said it was not held; see the correction
above. `fujimoto2017` still backs **zero** claim lines.

**A key that names the wrong year, and must keep it.** `law2019`'s held PDF prints *Proceedings of
the 2022 Winter Simulation Conference*, pp. 1283–1295. ~~Re-key to law2022.~~ **Withdrawn
2026-11-01:** README §7 makes a key permanent once an evidence line cites it, and the `citation`
field, which already reads WSC 2022, carries the truth.

~~**One correction in the other direction:** netbeheer2024's transient criterion is 10 %, not the
15 % the corpus recorded.~~ **Withdrawn 2026-11-01: a misreading.** The corpus line already quotes
the 10 % criterion, and already says the Deep Research report's 15 % "is not what this document
says".

## 3. Verdict per source

**Corrected 2026-11-01.** Earlier versions of this section put `hoefler2015` and `netbeheer2024` in
a "holds up after a correction" bucket. Both corrections were false (§2, and the second correction
above), so both hold up as read, and only `dias2024` has a line to strike.

**Holds up as read (10).** `lu2024` (5 of 5 claims verbatim, including the 42–98 % state-transfer
cost), `devinco2024` (Table 2 matches to the decimal), `sano2022` (19 % / 1.5 % / 0.20 % verbatim),
`yeo2020`, `netbeheer2024` (5 % steady-state, 10 % transient, both verbatim), `idrisov2025`,
`barbierato2022` (real measurements: ~5 s stable from 1 to 100 000 instances; single-process 16×
slower than multi-process at 1 M), `ashrae2002`, `chen2026`, `hoefler2015` (every quote verbatim).

**Keep, with its one claim line retracted:** `dias2024` — §1. Retracted 2026-11-01. The paper itself
is sound and relevant

**Weak as core (2).** `fujimoto2017` — zero claims, no measurements, and the two measurement claims the first version of this report linked
to it are `fujimoto1987`'s, a separate held source. It is vocabulary and history: useful for chapter 2's framing, not
for a ten-week reading list. `auvthruster2024` — its 30 % is a saving in **engineering labour hours**
for developing one underwater thruster, not compute cost, not per-site, not money; and no venue
appears anywhere in the file, confirming `kind: unknown`.

**Mis-tracked rather than weak (3).** `chen2026`, `law2019` and `ali2026` — §4. The first draft
demoted `ali2026` while *moving* the other two on identical reasoning, which a review called
internally inconsistent. All three are moves.

**`mytkowicz2009` stays core.** The first draft called it redundant against `hoefler2015`. That was
wrong in a way worth recording: the course requires a **statistical analysis of the benchmark
results**, and `hoefler2015` plus `mytkowicz2009` are the only method sources the set has for that
chapter. Demoting one of two sources for a mandatory chapter to save a slot is a false economy. Its
setup-factor finding is verbatim: *"two sources of measurement bias: (i) the UNIX environment
size… (ii) link order"*.

## 4. Two sources are in the wrong track

- **`chen2026` belongs in Spår 2, not measurement.** It is the only power-grid parallel simulator in
  the set with measured speedups — 38.3× and 308× task-level, 3.7× coupled on a 17 000-bus WECC case.
  Spår 2 currently has **no domain source at all**, and its coupled-scaling comparison is uncovered.
  Its own claim line already self-tags "→ also F1".
- **`law2019` belongs in Spår 1, not measurement.** It is validation methodology — "compare model
  output with the actual system", explicitly about accuracy rather than performance. It self-tags
  "→ also F4". But once there it largely duplicates `yeo2020`.

## 5. Gaps, each confirmed by whole-file search rather than by not having noticed them

1. **Accuracy against time step: absent in both Spår 3 sources.** `ali2026` has zero hits for
   time step, timestep, dt, step size or Δt; its eight "sampling" hits are Monte-Carlo statistical
   sampling. `sano2022` sets a step per model but never measures accuracy as a function of it for a
   fixed model. **This is the thesis's own expected result, so the gap is correct and should stay
   open** — it is a thing to measure, not a source to find.
2. **No acceptance criterion in the method sources, though the set is not empty-handed.** `yeo2020`
   says there is *"no clear consensus on validation usage and acceptance level"*, and `idrisov2025`
   has zero hits for threshold, acceptance or pass/fail. But `netbeheer2024`'s grid-code bands
   (5 % steady-state, 10 % transient) and ASHRAE's calibration criterion **are** numbers, so a
   justified criterion can be partly grounded in held sources rather than invented. A review flagged
   the first draft's "no acceptance criterion anywhere" as underselling this.
3. **No compute-cost figure, and none to be had.** `auvthruster2024` has zero hits for "site";
   `ashrae2002` has one for "per site" (a utility-meter definition) and zero for "site-hour". The
   cost per simulated site-hour is the thesis's own measurement.
4. **Measurement track has no fleet or twin content.** Zero hits for "digital twin" and "fleet"
   across all four Spår 5 sources. Its methods are general-purpose; applying them to a fleet
   simulator is the students' work.

## 6. Recommendation

**The core set is mostly right and does not need re-deriving.** But a review was right that the first
draft of this section was claim hygiene dressed as a plan, so the actions are now split by whether
they change what happens next.

**Do today — these stop fabricated data reaching the report (two edits):**

1. **Retract `dias2024`'s claim line** in `F3-fleet-simulation.md` — **done 2026-11-01**, by README
   §6's retraction rule rather than by deleting it. ~~The "15 of 95" figure and the
   confidence-interval rewording~~ are withdrawn: those quotes are in the paper.

**Do before the reference list is written, not before reading:**

2. ~~Re-key law2019 to law2022.~~ **Withdrawn 2026-11-01:** README §7 forbids renaming a cited key;
   the citation field carries the 2022 edition.
3. Move `chen2026` to Spår 2 — it closes that track's only real gap. Move `law2019` and `ali2026`
   to Spår 1. These are corrections to the corpus's own taxonomy and change no reading.
4. ~~Decide about Fujimoto 1988.~~ **Withdrawn 2026-11-01** — the claims' source,
   `fujimoto1987`, was held all along; see the correction above.
5. **Demote only `fujimoto2017` and `auvthruster2024`**, leaving **14** core. Add nothing: no gap in
   §5 is closed by a source, and none of the five extras in `Källor/` is needed.

### 6a. The map the thesis actually needs: source to mandatory chapter

The `Spår` taxonomy is the corpus's, not the report's. The course template requires chapter 2 theory,
chapter 3 methods and results, and a statistical analysis. Mapped:

| Report chapter | Sources that serve it |
|---|---|
| **2 Teori** — the general problem, other domains | `barbierato2022`, `dias2024`, `chen2026`, `fujimoto2017` (vocabulary only) |
| **2 Teori** — what accuracy means | `yeo2020`, `netbeheer2024`, `idrisov2025`, `law2019` |
| **3 Metod** — parallelisation and scaling design | `lu2024`, `devinco2024`, `chen2026` |
| **3 Metod** — the two model levels | `sano2022`, `ali2026` |
| **3 Metod / 4 Analys** — statistics, **mandatory** | `hoefler2015`, `mytkowicz2009`, `law2019` |
| **4 Analys** — economics | `ashrae2002` (method and the money-at-risk framing); the cost figure is the thesis's own |

### 6b. Reading order against the ten-week clock

Read the load-bearing sources first — the ones where a chat-derived error would cost most, and the
ones a chapter cannot be written without:

1. `lu2024` and `devinco2024` — Spår 2's only measured scaling results, and both verified verbatim.
2. `sano2022` — the model-level comparison Spår 3 is built on, and the only source with a
   fidelity-versus-speed table.
3. `hoefler2015` — the statistics chapter depends on it.
4. `yeo2020` and `netbeheer2024` §5 — the only acceptance numbers in the set.
5. `ashrae2002` §6.3.2.2 and §5.4.4 — two short passages, not the standard.
6. Everything else as the chapters need it.

### 6c. Per-source reading guide

Where to look to confirm each source's contribution. Section names come from the files themselves.

| Source | Read these |
|---|---|
| `lu2024` | the state-transfer cost results and the 10-machine testbed description |
| `devinco2024` | Table 2 (the 1 M and 10 M instance rows) and the load-balancing section |
| `sano2022` | the model-class comparison table (Tmes/Tsim) and the instability case with the current controller |
| `ali2026` | the Monte-Carlo overload-event result and the steady-state compatibility claim |
| `yeo2020` | §5 *Usage of validation level* — loose, moderate and strict, and the no-consensus sentence |
| `netbeheer2024` | §5 *RMS GU models and validation* — the 5 % steady-state and 10 % transient criteria |
| `idrisov2025` | Figure 2 and the state-estimation method; note it has no acceptance threshold |
| `hoefler2015` | the HPL variation result (20 % over 50 runs), the twelve rules, and the survey counts in §2.1.1 and §3.1.2 |
| `mytkowicz2009` | the two sources of measurement bias, and the randomisation remedy |
| `law2019` | the results-validation section — comparing model output with the actual system |
| `chen2026` | the task-level and coupled speedup figures, and the RMSE against a reference tool |
| `barbierato2022` | the setup-execution-time and average-time-step tables, 1 to 1 M instances |
| `dias2024` | the fleet model and the bidding-area setup — and re-derive the claim this audit struck |
| `ashrae2002` | §6.3.2.2 (when calibration is not worth it) and §5.4.4 (accuracy priced as money at risk) |
| `auvthruster2024` | the labour-hour table behind the 30 % figure, to see what it is a saving on |
| `fujimoto2017` | the conservative/optimistic overview — vocabulary for chapter 2 |
| `fujimoto1987` | Figures 7 and 8 and the message-population results; read the figures from the PDF, whose text layer is OCR |

## 7. What this audit does not do

No claim was marked `[VERIFIED]`, and none may be: KTH requires the student to have read the text
their summary rests on. The reading guides produced per source name the two or three sections that
settle each source's contribution, so the students' own reading is targeted rather than linear.
