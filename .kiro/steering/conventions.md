---
inclusion: auto
description: Hard rules for editing this vault - what must never be touched, where the conventions live, and how to verify a change. Read before any edit.
---

# Conventions — KTH Obsidian Study Vault

`Meta/Vault Standard.md` is the **source of truth** for tags, frontmatter, folders,
filenames and note structure. Do not restate it here or anywhere else — read it, and update
it in the same change if a convention changes.

This file covers only the things that are easy to get wrong or expensive to undo.

## 1. Never destroy spaced-repetition data

The vault holds a **live review schedule**. These are not formatting artifacts:

- `<!--SR:!2026-03-17,5,186!2026-03-16,4,186-->` — scheduling state per card.
- The card separators `::`, `;;`, `||`, `??`, and `==DISABLEDFLASHCARD==`.

**The four separators are not interchangeable.** From the plugin's own settings
(`.obsidian/plugins/obsidian-spaced-repetition/data.json`):

| Separator | Meaning |
|---|---|
| `::` | single-line, one-directional |
| `;;` | single-line, **reversed** — also generates a back-to-front card |
| `\|\|` | multi-line, one-directional |
| `??` | multi-line, **reversed** |

"Normalising" `;;` to `::` would silently delete half the deck. Never rewrite a separator
into another form, and never strip an `<!--SR:-->` comment.

### The one carve-out: the author may authorise deleting a card

The rule above forbids **incidental** loss — a bulk sweep, a separator "normalisation", a
`markdownlint --fix` that splits a card, a regex that eats a marker. That is what destroys data
without anyone deciding to.

It does **not** forbid the author from deciding a card is not worth keeping. Stated on 2026-09-10,
when a review pass found cards in HI1031's chapter 1 deck that served no exam question:

> bry dig inte om ett kort har historik, om den inte är nödvändig kastar du den. du har också frihet
> att omformulera kort med historik, det gör ingenting att ett kort har historik.

So a card may be **deleted with its marker**, or **reworded while keeping its marker**, when the author
has asked for that. Seven cards were removed from chapter 1 on that basis, taking seven markers with
them. What still applies:

- **Delete the whole card block**, marker included. A marker left behind attaches itself to the next
  card, which is the one edit `write-flashcards` rule 11 forbids and the placement check exists to catch.
- **Prove the arithmetic.** Run `Get-SRIntegrity.ps1 -Save` before and `-Compare` after, and read the
  **per-file** lines: `cards 68 -> 61, markers 68 -> 61` is the evidence that exactly the intended cards
  went and nothing else did. A vault total cannot show that.
- **`raw_srComments` must fall by exactly the number of markers you removed.** If it falls by more, you
  cut into a card you meant to keep; if by less, an orphaned marker is still in the file.
- The rule against **rewriting a separator** is unchanged, and applies to marker-bearing cards too. `;;`
  carries two schedules, so demoting it to `::` still throws one away.

Do not ask again whether deleting a marker-bearing card is allowed — it is, when the author has asked
for the deck to be narrowed. Ask only if you are about to delete cards they did not ask about.

The published site renders cards as collapsible callouts **at build time**, in the Quartz
repo's `plugins/flashcards/`. The vault is never modified for the site's benefit.

## 2. Verify with the audit, not by eye

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "Meta\Obsidian Plugins\Scripts\Vault-Audit.ps1"
```

Expected: `RESULT: clean - no deviations from the standard.` Add `-Detail` to list offending
files. A change is not finished until this is clean.

For Markdown syntax there is a second, separate tool:

```powershell
npx markdownlint-cli2 "**/*.md"          # report
npx markdownlint-cli2 --fix "**/*.md"    # apply the fixable rules
```

They are complementary, not alternatives: the audit checks vault conventions, the linter
checks Markdown syntax. Three traps, all of which have already bitten:

- Ignores must live in `.markdownlint-cli2.jsonc`. **`.markdownlintignore` is silently
  inert** — that is cli v1 only — and a stray one linted 36 extra files without complaining.
- **Never run `--fix` on the Templater templates.** MD034's fix split a `<% %>` expression
  out of a URL and broke the course template. They are excluded for this reason.
- Before any bulk `--fix`, confirm no heading or fence needing blank lines sits **inside a
  flashcard region**, because an inserted blank line would split the card. Afterwards,
  re-count the `<!--SR:-->` markers and each separator and require them to be identical.

If a rule is worth having, add a check to the audit in the same change. Documented-but-
unenforced rules drift: `description` and the Flashcards-last invariant were both in the
standard for a while without being checked, and both had already been violated.

## 3. Bulk edits: dry-run, back up, then apply

Most work here is a sweep over hundreds of notes. Every such script must:

1. default to a **dry run** that prints what it would change,
2. copy each file it touches to a backup directory before writing,
3. preserve the original **BOM** and line endings,
4. and be re-runnable without doubling its own effect.

Review the dry-run output properly. Every bulk edit in this vault's history that went wrong
was caught at this step — a generator once harvested Dataview query text as note
descriptions, which would have published `FROM "KTH/2025 Vår/..."` on 24 pages.

## 4. Out of scope — do not edit

- **Anything under a `Filer/` folder.** Not authored by the author: Excalidraw drawings,
  copyrighted course literature (`Filer/Litteraturlista/`) and third-party Canvas downloads
  (`Filer/Canvas/`). 98 `.md` files live there, of 673 in the vault on 2026-09-06 — quote
  `Vault-Audit.ps1` for the current total rather than this sentence.

  **Two exceptions, both added 2026-10-30, and the rule's scope is what decides them.** The rule
  protects third-party *content*; it was never about the folder as a location. So:

  1. **`_AI-GUIDE.md` in a `Filer/` folder is authored and maintained** — it is the map an AI reads
     when pointed at that folder, and it goes stale faster than anything else there. Update it in the
     same change as whatever you changed. `Meta/Vault Standard.md` §4 has the ownership rule for when
     two levels both have one.
  2. **`Filer/Eget arbete/` is the author's own work**, not third-party, and may be organised,
     renamed and converted like any other material. It is gitignored for the same reason
     `Filer/Canvas/` is, plus one of its own: HT100X's proposal carries two personnummer.

  Everything else under `Filer/` stays read-only. **Reorganising is not editing:** F111 moved,
  renamed and deduplicated 60-odd Canvas files without changing one byte of any document, and proved
  it by re-hashing every kept file against a pre-change manifest. Do that — never edit the documents
  themselves.
- `KTH/2026 Höst/HI1031 .../Filer/Litteraturlista/` — conversion tooling docs
  (`CONVERSION_*.md`, `FIX_PLAN.md`, `VAULT_CHANGES_CONTEXT.md`, `*.opt.md`). The author
  deletes these personally. Tracked as F10.
- Notes tagged `excalidraw` — drawing files, not authored notes.

### `.obsidian/` is read-only, with one exception

Plugin and app state. Read it for facts; do not edit it — **except
`userIgnoreFilters` in `.obsidian/app.json`**, which is a vault convention like any
other: it is declared in `Meta/Vault Standard.md` §6 and enforced by the audit's
`tagIndexNotExcluded` check. A rule the audit reports but nothing is allowed to repair is
the worst of both worlds.

**Obsidian's filter syntax fails silently when you get it wrong**, and it is not what the settings
dialog implies. A bare `Obsidian Plugins/` matched nothing for as long as it existed, because an
unwrapped filter is an anchored *prefix* and the real path is `Meta/Obsidian Plugins/`. Write
path-fragment filters as regexes: `/(^|\/)Filer\//`, `/Meta\/Obsidian Plugins\//`. This setting is
also **the only mechanism that keeps a junk tag out of the tag pane**, and Dataview ignores it
entirely, which is why `Atlas/Vault Health Report.md` carries its own `Filer/` guard.

`Meta/Vault Standard.md` §6 holds the declared filters, the regex-versus-prefix rule and what the
setting does and does not affect; the parser source from `obsidian-1.13.7.asar` and the audit of all
18 `isUserIgnored` call sites are in `Meta/Vault Findings & Backlog.md` (F67). Read §6 before changing
a filter, and run `Get-ObsidianExcludes.ps1` afterwards — it flags any filter matching nothing. See
also `traps.md` T14.

## 5. Writing style for note content

Swedish, matching the surrounding notes. Keep the author's voice; do not rewrite their prose
into something more formal. When generating text mechanically — descriptions, alt text,
link lists — derive it from what the note already says rather than inventing content, and
never invent study material such as exam guidance.

## 6. When a second agent is working in this vault

It happens, and on 2026-10-24 it happened for a whole day: one agent converted the tag convention
across 536 notes while another converted a course's PDFs. Nothing was lost, but every near-miss that
day came from the same place — two writers, one working tree, and tools that assume a single editor.
`environment.md` says to expect the vault to change under you; this is what to do about it.

1. **Take your own spaced-repetition baseline.** `Get-SRIntegrity.ps1 -Save` writes one global file,
   so the other agent calling `-Save` silently redates what you are measuring against (**T22**).
   Always pass `-BaselinePath` with your own path, and read back the `baseline taken at` line to
   confirm the snapshot is yours.
2. **Confine yourself to named paths, and leave theirs alone.** Find out which folder the other agent
   owns before writing anything. `Convert-TagsToList.ps1` takes `-ExcludePath` for exactly this; a
   script without such a switch needs one before it runs in company.
3. **Stage by explicit list, never `git add -A` or `git add .`** — not even scoped to a directory,
   which has the same blast radius inside it (F91). Build the list from `git status`, filter it, and
   write it out as a NUL-separated pathspec file (**T2**).
4. **Prove the separation before committing.** Read back `git diff --cached --name-only` and assert
   that nothing matching the other agent's paths is staged. A commit is the one step that cannot be
   undone quietly.
5. **Re-read `git status` immediately before staging.** The other agent may have added files since you
   last looked; on 2026-10-24 a new plan file appeared mid-task.
6. **Shared files are the awkward case.** Where you and the other agent have both edited one file —
   `llms.txt` and `current-state.md`, that day — you cannot stage half of it. Commit it, and say in
   the commit message that it carries the other agent's edits too.
7. **Do not assume they are finished.** Wait for them to say so, or exclude their paths entirely. An
   excluded folder costs nothing; a half-committed folder move costs a rewrite.
