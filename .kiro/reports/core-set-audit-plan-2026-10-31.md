---
tags:
  - meta
description: "Plan for the first-hand audit of HT100X's 16-source core set against the full texts, 2026-10-31: does each source hold its claims, is it the right pick, and what do the 16 fail to cover."
---

# Plan — core-set audit against the full texts, 2026-10-31

**Status: executed 2026-10-31; findings in `core-set-audit-findings-2026-10-31.md`.** A re-check on 2026-11-01 found four of its five correction findings false; see that report's second correction (F114).

## 1. Why this exists

The 16-source core set was settled on 2026-10-28 from **NotebookLM chat answers relayed by hand**.
No one had read a source. Every claim line in `corpus/evidence/` is `[UNVERIFIED]`.

That method has a measured failure rate in this very corpus. Round **R30** asked the notebook whether
16 sources held full text; it answered "abstract only" for **all 16**, and the author's own look found
the full paper in **13**. So the question is not whether the chat-derived record *might* be wrong — it
is wrong somewhere, and the full texts are now local.

## 2. The two questions, and what counts as an answer

The author asked exactly two things:

1. **Are the 16 really the right core set?**
2. **Are there gaps the 16 do not cover?**

An answer to (1) is per source: does the text support what the corpus says it says, and does it serve
the thesis question of its track. An answer to (2) is per track and then across the set: name a
question the thesis must answer for which no held source gives method, vocabulary or a number.

**The author's standing preference bounds the answer:** *"jag och simon vill hellre ha lite källor än
många."* So a gap is only worth reporting if closing it is necessary, and the default
recommendation for any gap is **the thesis's own measurements**, not another source.

## 3. Four constraints

| Constraint | Consequence |
|---|---|
| Nothing may be marked `[VERIFIED]` — the author's decision, 2026-10-31 | The deliverable is a **reading guide**: per source, what to confirm and in which section, so the students' own reading is fast and targeted. KTH's rule is *"du ska ha läst den text som ditt referat bygger på"*; an agent's reading cannot satisfy it |
| The five extra sources are **out of scope unless a gap is found** | They are checked only against a named gap, and only after the gap is established |
| `chandy1979` is not to be converted | It is PDF-only, so it is outside this audit by the author's decision. Say so rather than treating its silence as evidence |
| ~393 000 words across 20 files | No linear reading. Selective reading is mandatory, and the plan must say what "selective" means so it is not left to each agent |

## 4. What "read selectively" means here

Each agent reads, per source: the abstract, the introduction's problem statement, the method or model
section, the results tables and their captions, the conclusions and limitations — **plus the specific
section each claim line names**. That is the standard that supports the three judgments asked for; it
is not enough to summarise a paper, and no agent is asked to.

`ashrae2002` (109 000 words, a standard) and `netbeheer2024` (55 000 words, a compliance document)
are **not papers** and must be navigated by their tables of contents, not read.

### Selective reading cannot establish an absence, and that is where this plan nearly broke

Added after review. Selective reading supports a `HOLDS` verdict and **cannot** support
`NOT FOUND IN TEXT` or a gap, because an agent that skipped a section cannot tell a real absence from
a section it did not open. That is `traps.md` **T17**: never report "absent" from a single negative.

So every absence claim — every `NOT FOUND`, and every entry in a gap list — must be backed by a
**whole-file keyword search of the Markdown**, with the terms searched written into the report. The
texts are local, so this costs nothing. An absence without its search terms is rejected.

## 4a. The thesis question each track must answer

Handed to each agent **verbatim**, because a reviewer who infers the goal reviews its own
reconstruction of it. Taken from `PROJECT-CONTEXT.md`'s scope section, which derives from the
approved proposal.

| Track | The question the source has to help answer |
|---|---|
| `!01` Spår 1 | Define what *"tillräckligt bra"* means for a simulated site and measure it, as *"en motiverad och mätbar noggrannhetsnivå"* — not full physical accuracy. The simulated site must respond to events like a real node in the respects that matter. |
| `!02` Spår 2 | Find the bottlenecks in today's parallel execution; measure how the time step and the number of sites affect CPU, memory and throughput; compare several processes on one server against distribution over several servers, **and where each strategy breaks**. |
| `!03` Spår 3 | Implement and compare at least two levels of model complexity, and measure what accuracy is lost against what throughput is gained. Include the time step's effect. |
| `!04` economics | Cost per simulated site and per site-hour against the cost and limits of physical testing, **and how model detail and time-step resolution affect the reliability of the economic decision basis**. |
| `!05` measurement | How to benchmark this honestly, and how the benchmark results are analysed statistically. |
| `!06` fleets | Background only: how others simulate many similar entities at scale — EV charging, microgrids, data centres, large-scale agent-based models. |

## 5. The work: six tracks in parallel, each with its own reviewer

The `!0N` filename prefix is the track; the `F*` file is where its claims live. They are **not** the
same numbering, which is itself a trap worth stating:

| Track | Sources | Words | Claim lines | Evidence file |
|---|---|---|---|---|
| `!01` Spår 1, behavioural correctness | yeo2020, netbeheer2024, idrisov2025 | 69 880 | 4 | `F4-digital-twin-validation.md` |
| `!02` Spår 2, parallelisation | fujimoto2017, devinco2024, lu2024 | 40 028 | 5 | `F1-parallelisation.md` |
| `!03` Spår 3, detail vs scalability | sano2022, ali2026 | 16 438 | 6 | `F2-fidelity-scalability.md` |
| `!04` economics | ashrae2002, auvthruster2024 | 120 138 | 3 | `F5-economics.md` |
| `!05` measurement and statistics | hoefler2015, law2019, chen2026, mytkowicz2009 | 41 024 | 18 | `F7-measurement-practice.md` |
| `!06` fleets | barbierato2022, dias2024 | 29 020 | 3 | `F3-fleet-simulation.md` |

**Both columns count one thing each, and the first draft did not say so — which is how two of its six
claim counts came out wrong.** *Words* is `wc -w` over the listed sources' Markdown only. *Claim
lines* is lines in that track's evidence file carrying `[key]` for one of the **listed** sources, so
it excludes gap lines and lines citing a non-core source filed in the same facet. The first draft
said 5 for `!01` and 4 for `!04`; the true figures are **4** and **3**. A fact-check pass caught
both, and the cause was not arithmetic — it was two columns with unstated and different rules.

Six track agents start together. Each is paired with a reviewer that runs when its track finishes, so
every part is attacked as it completes rather than at the end only.

**One finding is already in hand and must be handed to the `!02` agent:** `F1-parallelisation.md`
cites **`fujimoto1987`**, not `fujimoto2017`. The held source is the 2017 field survey; the claim file
refers to a different Fujimoto paper. `fujimoto2017` has **zero** claim lines, so a core source rests
on no extracted evidence at all — `corpus/STATE.md` admits this ("read it for the synchronisation
vocabulary"). Whether a field survey earns a core slot on vocabulary alone is a question for the
audit, not an assumption.

### A seventh agent, because six silos cannot see across themselves

Added after review. Each track agent holds only its own sources and its own evidence file, so no
agent can see a claim attributed to the wrong source, a source that would serve a different track
better, or two tracks covering the same ground. **The `fujimoto1987`/`fujimoto2017` mix-up is exactly
that shape, and it was found by hand before any agent ran** — which is the evidence that the siloed
design would have missed it.

So one cross-cutting agent runs after the six, holding every source's "what it actually is" line and
every claim attribution at once, charged with two things only: **is each claim attributed to the
source that actually supports it**, and **is each source in the track where it does most good**.

### Output format, identical for every track

Per source:
1. **What it actually is** — object of study, what was measured, on what. Two lines.
2. **Each claim line attributed to it**: `HOLDS` / `PARTLY` / `FAILS` / `NOT FOUND IN TEXT`, with the
   section or table that settles it. Every `FAILS` **and every `NOT FOUND`** must quote the text, and
   a `NOT FOUND` must additionally list the whole-file search terms used (§4).
3. **Does it provide what the track's question needs** — the method, the vocabulary or the number:
   `yes` / `partial` / `no`, one line of why, judged against the question in §4a. **Not** "is it the
   right pick": that is comparative, the comparison set is withheld by design until a gap is found,
   and an agent holding one track cannot answer it. The comparative verdict is mine, in §6.
4. **Reading guide** — the two or three places a student must read to confirm this source's
   contribution, named by section heading, not page number.
5. **What the track's question needs and this source does not give**, each item with its search terms.

Then per track: the gap list, each gap phrased as the thesis question it blocks, each with the terms
searched.

## 6. Synthesis, mine

I combine the six reports into the two answers, with a verdict per source on a three-way scale —
**keep / demote to supporting / replace** — and a gap table. Only then, and only for gaps that are
real, do I check whether any of the five extras closes one.

## 7. Verification

This audit produces judgments, not measurements, so the gates differ in kind from a restructure's.
**The first draft had six, and a review found that all six were formal: a report in which every
claim HOLDS, every source is adequate, there are no gaps and nothing was written would have passed
6 of 6 — and could have been produced without opening a single paper.** The gates below add the
content check that was missing.

1. **Every claim-line verdict cites a section.** A verdict without a location is an opinion.
2. **Quote-back.** Every `FAILS` and `NOT FOUND`, plus a random sample of three `HOLDS` per track,
   must paste the text they rest on. The reviewer greps the quoted string in the source file: it must
   be present, and it must actually bear on the claim. This is the gate that makes a confabulated
   report fail.
3. **Keyword presence, not heading existence.** For each cited section, the claim's distinctive terms
   must appear *within that section* — not merely in the file, and not merely as a heading that
   exists. The first draft checked only that the heading existed, which a confabulation satisfies.
4. **Every absence carries its search terms**, per §4. An absence without them is struck from the
   report rather than argued about.
5. **Every source is covered**: 16 sources, each in exactly one track report.
6. **No claim was marked verified.** Count `[VERIFIED:` in `corpus/evidence/*.md` only — it must stay
   **0**. The first draft said to grep the whole of `corpus/`, which returns **19** pre-existing
   matches in prose and in `validate.py`'s own error strings, so the gate would have failed on
   documentation that is supposed to be there.
7. **No corpus file was modified.** `git` cannot help — the folder is gitignored — so md5s of all 53
   `corpus/` files are taken before and compared after.
8. **Every gap names its thesis question**, traceable to §4a.
9. **The reading guide resolves**: each named section exists in the file it is attributed to.

## 8. Reviews

- **Now:** this plan, adversarially, before any agent runs.
- **Per part:** one reviewer per track, triggered on that track's completion.
- **At the end:** a review of the synthesis, including one lens that is given the author's goal and
  not the method — because the failure mode of an audit like this is a thorough answer to a question
  nobody asked.

## 8a. The premise review disagreed with doing this at all, and that is recorded

A reviewer given the author's situation and **not** this method returned **FLAWED**. Its case, in its
own terms: the core set was already settled on 2026-10-28, the audit produces nothing citable because
only the students' own reading can, and it displaces the one thing that drives the deadline — reading
and drafting chapter 2. Its sharpest point:

> planens enda färdiga fynd (fujimoto2017 vs fujimoto1987, noll claim-rader) kom gratis ur
> claim-filen, inte ur fulltextläsning. ~10 % av arbetet, 80 % av värdet.

It also warned that a gap table tempts re-opening the 116-source corpus, against the author's own
*"hellre lite källor än många"*.

**The author asked for this audit, so it is not dropped.** Three things change because of the review:

1. **The gap list defaults to "the thesis measures this itself"**, not "find another source". A gap
   is only a reading recommendation if a held source already covers it.
2. **The load-bearing claims come first.** Four core sources rest on a single claim line each and one
   on none; those five are where a chat-derived error would do the most damage, so they are read
   before the well-supported ones.
3. **The output is written to be used during reading, not before it** — the reading guide names where
   to look, so it is consumed in the same pass rather than being a document to finish first.

The premise reviewer's recommendation is reported to the author alongside the findings, because the
trade-off is his time and ten weeks is the binding constraint.

## 9. What this audit cannot do

It cannot verify a claim in the sense the course requires — only the students' own reading does that.
It cannot judge whether a source is *true*, only whether it says what the corpus says it says. And it
cannot settle the core set: that is the author's decision, and this plan's output is evidence for it.
