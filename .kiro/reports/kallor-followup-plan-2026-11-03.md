# Källor follow-up — plan, 2026-11-03

**Status:** implemented 2026-11-03, 10:47–11:15, after one adversarial round on the plan (three lenses,
§10). What was found and done is recorded as F115 in `Meta/Vault Findings & Backlog.md`; the review of the
result is in §11.

## 0. The instruction, and what it covers

The author, 2026-11-03 09:45, verbatim:

> the converter session is gone, whatever you want it to do you can do it instead. i trust your
> recommendations for the questiosn you asked. create a thorugh plan to adress al those points, attack it
> with adversial subagents implement it then attack it agian.

The points, from the 09:40 answer, each mapped to a part below:

| # | Point | Recommendation he accepted | Part |
|---|---|---|---|
| 1 | Two `yeo2020` Markdown files in both `Källor/` trees | Delete the long-name one, with a backup; point `_INDEX.md` at the short name | A |
| — | What the converter was asked to do | Adopt the short stem at pdf2md's source, add a path budget to its naming rule, correct changelog §8 | B |
| 2 | `STATE.md`'s reading-guide row for `fujimoto1987` carries a false absence note | Correct the row | C |
| 3 | The changelog's 38-line re-check | Skip it, and record why | B, E |
| 4 | Two NotebookLM gap claims that name candidate thesis contributions | Test both against the local full texts, two ways | D |
| 5 | `fujimoto1987`'s Markdown is reviewed by no one but its author | Read the PDF for anything cited; record that, commission no review | C, E |
| 6 | Seminar 3 today | No answer given; offered again in the report, nothing built | — |

## 1. Measured facts this plan rests on

All read-only, 2026-11-03 09:30–10:30, scripts `x29`–`x36` in `C:\dev\pdf2md\out\HT100X_Canvas\_work\`, and
re-checked by the facts reviewer.

- **yeo2020, both trees.** One PDF, `…Computational Fluid Dynamics.pdf`, md5 `99928cd0…`, short name in both
  `exjobb/Källor/` and the vault's `Filer/Källor/`. Four Markdown files: long and short name in each tree,
  identical apart from the `source_file` line. Only the short one's `source_file` names a PDF that exists.
  Full paths: vault long **269**, vault short 232, exjobb long 237, exjobb short 200.
- **Where the stem is born.** `s2_convert.py`'s `build_id_map()` derives every stem from the PDF filenames
  in the vault's `Filer/Källor/` and stores them in `_work\doc_ids.json`. That function is append-only: it
  adds a stem it has not seen and never renames or removes one. So the long key survived the rename of
  2026-11-01. A short key that is byte-equal to the PDF's stem is then found and left alone. A key that
  differs by one character makes `s2` add a second entry, `yeo2020_2`, and a second deliverable. Every
  later stage iterates `doc_ids.json`.
- **pdf2md still carries the long stem as live data:**
  - `doc_ids.json`;
  - `src\<long>.pdf`;
  - `_work\reports\<long>.probe.json`, read by `s9_verify` by stem, which holds the stem twice, as `pdf`
    and `stem`;
  - `_work\staged\yeo2020.md`, in its `source_file` line;
  - in `md\`: the long-name deliverable, `_INDEX.md` (twice) and `_CHANGELOG-2026-11-02.md` (twice).

  `md\_INDEX.md` and the changelog are byte-identical to both deployed copies.
- **How the long name came back.** `s12_flatten_deploy.py` rewrites every `md\<stem>.md` from `staged\`
  before it checks for `--deploy`, and its deploy copies **every file in `md\`** to the vault.
  `s15_exjobb_add.py` copies `md\<stem>.md` for every stem in `doc_ids.json` to `exjobb/`, and skips a file
  whose md5 already matches. Both write past 260 through `longpath()`. That function's docstring gives
  the long name as the author's wish, from ledger decision 5, ".md filename = exact copy of the PDF stem";
  decision 5 still holds once the PDF stem is short. `s9_verify` writes only its two reports, and
  `s17_final_check` only its own.
- **Asset names do not depend on the stem.** `asset_prefix(did)` uses the id `yeo2020`, so all 7 assets keep
  their names.
- **The `md\` deliverable is a deterministic function of `staged\`:** CRLF line endings, plus
  `assets/yeo2020__` before each of the 7 image names. 49 678 + 417 + 112 = 50 207 bytes, the deployed size.
- **History that keeps the old name and is not edited:**
  - `_work\reports\`: s1, s2, s3, s4e, s12, confirm, the drive manifest, `_fc_*`;
  - `backup\HT100X_Kallor\`;
  - `optimize\reviews\kallor_audit\`;
  - `exjobb/corpus/log/`, which holds the notebook's own title for the source.

  The next pipeline run regenerates the reports.
- **Corpus provenance.** Every evidence line carries a round tag from R03 to R31, and the last round was
  logged on 2026-10-29. The first Markdown appeared on 2026-10-31: in pdf2md at 01:15, in the vault at 03:14
  and in exjobb at 04:29. `corpus/evidence/` and `SOURCES.md` are identical to the backup of 2026-10-31 01:52,
  apart from the `dias2024` retraction (2026-11-01, checked against the PDF text layer). So **no evidence
  line and no source entry can carry a defect of the converted Markdown**, and the 38-line re-check does not
  apply.
- **What did come from the old Markdown** is this work's own: `STATE.md`'s reading guide, 2026-11-01. Every
  italic section name in it is still a heading (`x23` gate 4). It carries four notes about absent or
  misplaced text:
  - three hold, in the corrected Markdown and in `pdftotext` alike;
  - the `fujimoto1987` note is false. §4.9 *A Final Experiment* says, in both extractions, "this would
    reduce the NULL message overhead in the deadlock avoidance simulator by more than an order in
    magnitude", and it reads that off Figure 13.
- **Read off `fujimoto1987`'s page images:** Table 3 prints the message population as "4 per *LP*", and
  §4.9 prints "increased from 1 to 32 per *LP*". The text layer has "from I to 32". The claim line uses 4.
- **The two gap lines,** both in `corpus/evidence/F2-fidelity-scalability.md`:
  - **Line 10, `{R25-Q6}`:** "No source held in full text measures missed, delayed or spurious events or
    threshold crossings as a function of a fixed simulation time step." The nearest it names are
    `centomo2021`, which is not in `Källor/`, and `ali2026`.
  - **Line 11, `{R20-Q4}`:** "No source held states a general acceptance criterion for when a reduced model
    is accurate enough." `PROJECT-CONTEXT.md` builds a candidate contribution on it.
- **Last-updated lines.** `STATE.md` reads `R38 (2026-10-29)`, F3 `R31 (2026-10-28)` and `SEARCHES.md`
  `R29 (2026-10-28)`. All three were changed on 2026-11-01 without the date moving.
- **The vault's `Filer/_AI-GUIDE.md`** mentions `Källor/` only generically, with no count and no `yeo2020`.
  Nothing in it goes stale.
- **The converter is idle.** Its last write anywhere in pdf2md was 00:44:08.

## 2. Part B first — pdf2md, at the source (the converter's own files)

The order is deliberate: the generator first, then the destinations. Fixing only the destinations is what
failed on 2026-11-01.

**Data**, by one guarded script, `x37`, all writes backed up:

1. `doc_ids.json`: the long key becomes the short stem. That stem is asserted byte-equal to the PDF stem in
   the vault's `Filer/Källor/` **and** in `exjobb/Källor/`. Exactly 1 occurrence is replaced; the file must
   still parse, with 22 entries.
2. `src\`: the PDF renamed, md5 `99928CD0…` asserted before and after.
3. `_work\reports\`: the probe renamed, with its `pdf` and `stem` fields set to the short form.
4. `_work\staged\yeo2020.md`: the `source_file` line, exactly 1 occurrence.
5. `md\`: the deliverable renamed, with its `source_file` line. Its md5 must then equal the deployed short
   files' `39DA9F09…`. s12's transform, applied in memory to the edited staged file, must reproduce it byte
   for byte: that is the proof that a re-deploy reproduces the short file.
6. `md\_INDEX.md`: exactly 2 replacements.
7. `md\_CHANGELOG-2026-11-02.md`:
   - **§8 rewritten.** Two files, now one, and why the short one is right. The two facts the old text got
     wrong: the vault PDF has had the short name since 2026-11-01 22:10, and the short file is the renamed
     original, which keeps its creation time. What was done, and where the backup is.
   - **§3:** the `yeo2020` row gets md5 `39DA9F09…` and 50 170 bytes, and is noted "identical apart from
     its `source_file` line".
   - **§5:** a dated note that for this corpus the 38 lines need no re-check, and why (§1).
   - **§10:** one sentence saying that §8 was corrected a second time.
   - Every addition says when it was made and by whom: the corpus-side session, on the author's
     instruction, after the converter session had ended.
8. `prep\kallor\KALLOR_LEDGER.md`. It has mixed line endings, so these edits are byte-level:
   - the `yeo2020` md5 row and the byte total (−37);
   - a path budget appended to decision 5;
   - one line in *RESUME HERE*: shorten a PDF's name in the vault folder **before** `s1` and `s2` run.

**Code**, each file backed up first, then edited and run through `py_compile`:

9. `kallor_paths.py`: `PATH_BUDGET = 259` and `over_budget(paths)`, and `longpath()`'s docstring corrected.
   Widening a path lets this pipeline write past 260; it does not let PowerShell 5.1 read the file.
10. `s12_flatten_deploy.py` and `s15_exjobb_add.py`: before anything is copied, exit 1 if any planned
    destination path is over budget, naming the longest. Nothing else in either script changes.
11. `s17_final_check.py`: report each tree's longest path against the budget.

**Docs:** one paragraph in *Step 12 — Deploy* of `docs\RUNBOOK_PAPER_CORPUS.md`, and §62 in
`docs\CONVERSION_LOG.md`, CRLF like the rest of that file.

**`s12` is not run, with or without `--deploy`.** It rebuilds every `md\` file from `staged\` first, and
nothing yet proves that equals what shipped for the other 20 documents. The gate (part F) simulates
its transform for all 21, and for `write_index`, and records any difference in §62. That is information
the next converter session needs.

## 3. Part A — the two `Källor/` trees, deployed from the source

Nothing under the vault's `Filer/` is edited by hand. `conventions.md` §4 keeps it read-only, apart from
two named exceptions. The two pipeline-written files reach both trees the way the pipeline puts them
there:

1. Re-check the preconditions: both long files exist, their bodies equal the short file beside them, and
   no file in either tree changed in the 10 minutes before the write.
2. **Delete the long duplicate in both trees**, after backing it up. This is the deduplication F111 did,
   with no byte of any document changed. Python, with the `\\?\` prefix, because the vault copy is 269
   characters long.
3. **Deploy the two corrected metadata files from `md\`.** This is the copy `s12`'s deploy step makes:
   `shutil.copy2`, md5-verified at the destination. It goes to the vault, and to `exjobb/` the same way.
4. Then run **`s15_exjobb_add.py`** as the pipeline's own re-sync. With the guard in place it must report
   new 0, updated 0, and no problems. That is the proof that a re-sync changes nothing.
5. Post-conditions:
   - 21 per-PDF `.md` in each tree;
   - every `source_file` names a PDF beside it;
   - the longest path in each tree is under 260;
   - `_INDEX.md` is identical in all 3 places, and the changelog likewise.

## 4. Part C — `corpus/`

1. **The `fujimoto1987` reading-guide row** becomes:

   > §4.4 *Varying the CPU grain and distribution* with Figures 7–8, for the first claim line; for the
   > second, §4.7 *Message population and the avalanche effect* with Figures 13–14, then §4.9 *A Final
   > Experiment* with Figures 19–20. Read figure values from the PDF. The second line's "order of
   > magnitude" is §4.9's "more than an order in magnitude", which the paper reads off Figure 13 ("would
   > reduce"). Its "4 per LP" is Table 3's value, while §4.9 prints "from 1 to 32 per LP" (the text layer
   > has "I")

   Every italic name is a heading in the file, so `x23` gate 4 still passes.
2. **Part D's outcome** goes under `## Open leads`.
3. **`Last-updated` follows `corpus/README.md` §6:** "Update the Last-updated line of every LIVING file
   you changed". That means `R38 (2026-11-03)`. The round stays R38, because no round changed the file,
   and the date moves. The same correction repairs two omissions from 2026-11-01: F3 becomes
   `R31 (2026-11-01)` and `SEARCHES.md` becomes `R29 (2026-11-01)`. The pattern `validate.py` checks is
   `^Last-updated: R(\d{2}) \(\d{4}-\d{2}-\d{2}\)$`.
4. Then `validate.py`: 0 errors and 0 warnings.

## 5. Part D — the two gap lines against the local full texts

**What would falsify each line:**

- **Line 10:** a passage that measures, or reports measured, missed, late or spurious events, alarms,
  trips or threshold crossings at two or more fixed time steps.
- **Line 11:** a passage that states a criterion meant to apply beyond one domain or one model, for when a
  reduced or simplified model is accurate enough. A band for one domain does not count, because the line
  already says those exist.

**Method:**

1. **Two extractions** per source: the corrected Markdown, and `pdftotext` of the unchanged PDF. Both are
   normalised as in `x18` and `x31`. That gives 21 sources; `chandy1979` has no text layer and is declared,
   not searched.
2. **Candidate windows** of about a sentence that hold a term from each of two families. For line 10, a
   time-step term and an event or detection term. For line 11, a criterion term and a model or validation
   term. The lists are fixed in `x38` before it runs.
3. **Output:** per source, the window counts in each extraction and the top windows. Each window carries its
   heading or page, and whether it appears in one extraction or both. One file per line.
4. **Two readers per line,** both `kiro_default` and read-only:
   - a falsifier, which looks for a counterexample;
   - a challenger, run after it, which attacks that verdict from both sides: a claimed counterexample that
     is not one, and a missed one.
5. **Every quote either reader gives is found in its source by script.** A quote that is not found is
   dropped.

**Decision rules:**

- **A counterexample survives both readers and the quote check.** Stop and ask the author (`AGENTS.md`
  rule 1). It would change a candidate contribution, so no retraction, `TIMELINE.md` entry or
  `PROJECT-CONTEXT.md` change is made without his word. If he agrees, retract under `corpus/README.md`
  §6.
- **Otherwise,** one `## Open leads` note. It names the nearest passages as what to read before the gap is
  claimed. It says the check can only falsify: finding nothing among 21 local texts does not establish the
  gap, and the database searches D2 and D3 remain the test. Nothing is verified.

## 6. Part E — docs

**exjobb:**

- **`PROJECT-CONTEXT.md`:** the 2026-11-02 block's Källor bullet gives the provenance result and the
  corrected row, and points at STATE for the gap check.
- **`Källor/_AI-GUIDE.md`:**
  - §3: the changelog bullet notes that the re-check does not apply here;
  - §4: the `yeo2020` paragraph becomes "resolved";
  - the `fujimoto1987` paragraph says its Markdown has had no outside review, so quote from the page;
  - §2's counts stay as they are.
- **`corpus/LOCAL-ADAPTATION.md` §6:** one lessons row. A reading guide's absence notes need the
  two-extraction check too.
- **`AI-USAGE.md`:** one entry, appended.

**Vault**, every script carrying the forbidden-string guard:

- **`current-state.md`:** back to nothing in flight. Four items are his to decide; the `yeo2020` item and
  the converter hand-off are closed.
- **`reentry.md`:** the first task, facts, tools, *Done most recently* (F113–F115), and *STATE OF THE
  REPOSITORY*, which still describes F106–F109.
- **Backlog F115:**
  - its number is read from the backlog's highest F-number at write time, and the write aborts unless that
    number is 114;
  - the F-range becomes F1–F115 in the backlog, `README.md` and `product.md`.
- **`environment.md`:** its 260-character section, on the fix that was reverted, and the generator rule.
- **`lessons-learned.md`**, two entries:
  - a fix at the deploy target was undone by the generator, and the other agent's hand-off had two facts
    backwards, one of them on creation time;
  - a reading guide inherited a conversion's deleted text.
- **No edit to the vault's `Filer/_AI-GUIDE.md`:** nothing in it goes stale (§1). Ledger decision 9 forbids
  the converter that edit in any case.

## 7. Part F — gates, in this order

1. `py_compile` the four scripts. Call `over_budget` on a 269-character and a 232-character path.
2. `x41_followup_verify.py`:
   - no live file anywhere names the long stem, outside the history set in §1;
   - the `doc_ids` key, the PDF stem in both trees, `src`, the probe, staged and `md` all agree, and no
     PDF with the long stem is left in the vault folder;
   - the md5 equalities in §2;
   - s12's transform simulated for all 21, and `write_index`, against `md\`, reported;
   - `_INDEX.md` and the changelog identical in all three places;
   - the longest path in each tree.
3. pdf2md `s9_verify.py`, a full run, with its two reports backed up first. Expect 21 PASS, 0 FAIL and
   coverage 21/22, with `chandy1979` named.
4. pdf2md `s17_final_check.py` and `s13_md5table.py`:
   - vault md5 mismatches 0 and absent 0;
   - ledger rows unchanged except as edited;
   - s13's `yeo2020` row and total match the ledger.
5. exjobb: `validate.py` 0/0, `x09` 16/16, `x23` 15/15.
6. Vault:
   - `Vault-Audit.ps1` runs to its result, with the 24 known deviations and no `staleFRange`;
   - `Test-DocHygiene.ps1` is clean;
   - markdownlint is clean on the backlog and `README.md`.
7. About 15 minutes later, `x23` again, in case Drive restores a deleted file.
8. The forbidden-string scan over every committable vault file, last.

## 8. Part G — the review of the result

Run in parallel:

- A+B+C, technical and conformance: the post-state, anything still producing the long name, the corpus
  edits against the rules;
- D: the gap readers' verdicts against the sources;
- E: the docs, for consistency, staleness and leaks;
- one premise reviewer, on the whole.

## 9. Rollback, concurrency, and what is not done

- **Backups.** Every write goes to `%USERPROFILE%\exjobb-backups\kallor-followup-<timestamp>\`, with a
  manifest of original path and md5. The deletion in the vault also goes to Drive's cloud trash.
- **Concurrency.** Each writing script aborts if another writer touched its targets in the last 10
  minutes. `exjobb/thesis/` is not written.
- **Not done:**
  - no commit or push;
  - no edit to `log/`, the reports, the backups or the reviewer's outputs;
  - no `[VERIFIED]`;
  - no outside review of `fujimoto1987`'s Markdown;
  - no re-run of the 38-line check;
  - no `s12` run.

## 10. Review of this plan, round 1

**Conformance** (`kiro_default`, given the rules verbatim): CHANGES NEEDED, 5 findings, all adopted.

1. Editing `_INDEX.md` and the changelog in place under the vault's `Filer/` is not covered by
   `conventions.md` §4; it was an edit, not a reorganisation. **Now:** edited at the pdf2md source and
   deployed by the pipeline's own copy (§2, §3).
2. STATE's `Last-updated` would have shipped a stale date, and the plan misstated what was done on
   2026-11-01. **Now:** §4 item 3.
3. A scope-bearing retraction made on agent evidence alone breaks `AGENTS.md` rule 1. **Now:** stop and ask
   (§5).
4. The vault's `Filer/_AI-GUIDE.md` was not checked. **Now:** read; nothing in it goes stale (§1, §6).
5. The F-number came from the range docs quote, not from the backlog itself. **Now:** read at write time
   (§6).

**Facts and technical risk** (`kiro_default`, re-measured on disk): every checked fact held, and 2
findings were adopted. The stem is born in `s2_convert.build_id_map`, append-only, from the vault's PDF
names, so the fix holds only if the new key equals that stem byte for byte. **Now:** §1, §2 item 1 and gate
F2.

**Premise** (`premise-reviewer`): CHANGE SCOPE.

- **Adopted:**
  - Part D acts only on a hit, through the author;
  - a null result is recorded as not establishing anything;
  - one review round for the result, not per part;
  - the report names the thesis's real bottleneck: reading and the database searches.
- **Not adopted:**
  - **Cutting the deploy guards (§2 item 10).** Ledger decision 10 says more PDFs are coming, and `s2`
    names each from its title. The deploy is the last point before a long name makes the vault's audit,
    and so the pre-push hook, fail. The guard is two short blocks that change nothing else.
  - **Seminar 3 preparation.** He was asked and did not take it up; it is offered again in the report.

## 11. Review of the result

Four reviewers in parallel, 2026-11-03 11:20.

- **Technical and conformance** (`kiro_default`, diffs against the backup): SOUND.
  - Both guards precede every destination write, with no off-by-one.
  - No other script writes to either destination.
  - The next full pipeline run cannot recreate the long name or a second id.
  - The corpus edits follow the README.
  - One nit, adopted: `s15`'s guard did not count `_INDEX.md` and the changelog among its planned
    writes. It now does.
- **The gap note and the `fujimoto1987` row** (`kiro_default`, against the sources): ACCURATE.
  - Every quote is verbatim, every section label right.
  - The note claims no more than the test supports.
- **The docs** (`kiro_default`): CHANGES NEEDED, 1 finding, adopted. F114's correction note still named
  `x27_remove_yeo_duplicate.py` as the fix and `current-state.md` item 1 as the place to decide; it is now
  past tense and points to F115. Counts, figures and the leak check were consistent.
- **Premise** (`premise-reviewer`): GOOD ENOUGH. The report should lead with the limit of the gap test
  and with what moves the thesis — seminar 3 today, then database searches D2 and D3 and the baseline —
  not with green gates.
