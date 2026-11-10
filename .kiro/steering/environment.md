---
inclusion: auto
description: Windows, PowerShell, Google Drive and encoding pitfalls specific to this vault. Read before running any script or shell command against it.
---

# Environment — KTH Obsidian Study Vault

The vault lives on **Google Drive** at `G:\My Drive\KTHObsidian`, on **Windows**, edited
through **PowerShell 5.1**. Each of the following has already caused a wrong result or a
silent no-op here.

**What fails *silently* lives in `traps.md`, not here** — this file is the environment, that one is
the catalogue of wrong answers. Where the two touch, `traps.md` owns the fact and this file points at
it. Do not restate a trap here; the last time three facts lived in both, they drifted.

## Long inline commands get mangled — or refused outright

A multi-line command passed inline to the shell can arrive corrupted and then match nothing
— failing silently rather than erroring. Write a `.ps1` and run it:

```
powershell -NoProfile -ExecutionPolicy Bypass -File "<script>"
```

The louder variant: the shell refuses to launch it at all, with

```
Failed to spawn command '<the whole script>': Access is denied. (os error 5)
```

Nothing about the message names length as the cause, and the same text runs fine from a file.
Treat any `os error 5` on a long command as "write it to `%TEMP%` and use `-File`".

**Length is not the only cause, and blaming it costs time.** In an inline `-Command "..."` string the
invoking shell expands `$variable` references **before** PowerShell parses the command, so the command
arrives with its variables missing. Reproduced and independently re-reproduced:
`-Command "foreach ($i in 1..2){ Write-Output $i }"` arrives as `foreach ( in 1..2){ Write-Output }`
and throws `Missing variable name after foreach`.

The tell is **a parse error naming a variable, a missing value, or a ScriptBlock** on a command that is
plainly well-formed — also seen as `ScriptBlock should only be specified as a value of the Command
parameter` and `You must provide a value expression following the '+' operator`, depending on where the
stripped variable sat. Worse, a command can arrive *mangled but runnable* and quietly do the wrong
thing: `"$x='HI';($x+'1031')"` arrives as `='HI';(+'1031')`, prints `1031`, and only then errors.

The fix is the same as above — write a `.ps1` and run it with `-File`, which bypasses the interpolation
entirely — but do not go looking for a length problem first.

## Three PowerShell 5.1 details that cost a run each

All three throw, so they are not traps — but none of the error messages names its cause.

- **Variable names are case-insensitive.** `$R` and `$r` are the same variable. Assigning
  `$r = @()` as a result list silently wiped a `$R` holding a folder path, and every read after
  it returned null. Use names that differ by more than case.
- **A built-in alias beats a function you define.** `function Rd { ... }` then `Rd "x.md"` runs
  **`Remove-Item`**, because `rd` is an alias for it. The only clue is `[Remove-Item]` buried in
  the error. Name helpers `Verb-Noun`, which is PowerShell's own convention.
- **`if` is not an expression.** `("a" + (if ($x) {"y"} else {"z"}))` will not parse. Assign in a
  statement first.

## `ConvertFrom-Json` can hand back a JSON array as one object

`@($text | ConvertFrom-Json)` on a JSON array does not reliably give you N elements in 5.1 — it can
give you **one** element which is itself the array. The next `foreach` then iterates once, and
`'prefix' + $id` stringifies the whole array space-separated, so
`community-plugins.json` produced a single directory named after all eleven plugin ids joined by
spaces. It throws eventually (a path that long does not exist) but the message names the path, not
the cause. Unroll explicitly:

```powershell
$ids = New-Object System.Collections.Generic.List[string]
foreach ($x in ($text | ConvertFrom-Json)) {
  if ($x -is [string]) { $ids.Add($x) } else { foreach ($y in $x) { $ids.Add([string]$y) } }
}
```

## Capture output to a file, not to stdout

Shell stdout capture stops at the first non-ASCII character, silently (**`traps.md` T27**, reproduced
2026-10-25). Write results to a UTF-8 file under `%TEMP%` and read that file with the read tool, or
print only ASCII.

**But not with `>`.** PowerShell 5.1's redirection operator writes **UTF-16LE with a BOM** — the
first two bytes are `FF FE` — so the resulting file is not UTF-8 and a reader that expects UTF-8
fails outright with `stream did not contain valid UTF-8`. `Get-Content` hides this by
auto-detecting, so the same file reads fine from the shell and not from anything else. Decoding it
as ANSI looks like it worked and yields a string full of interleaved nulls, which counts zero
non-ASCII characters and reads as "nothing unusual here". Capture with
`[System.IO.File]::WriteAllLines($path, $lines, (New-Object System.Text.UTF8Encoding($false)))`,
or `Out-File -Encoding utf8`. To recover a file already written with `>`, decode it as
`[System.Text.Encoding]::Unicode`.

**And do not filter the output down to the line you expect.** Every `markdownlint-cli2` run against
`.kiro/` was once piped through `Select-String "Summary"`, which printed `Summary: 0 issues in 0 files`
and hid the line above it: `Linting: 0 files`. See *What is not checked* below, and `traps.md` T11.

## Writing scripts here: three things `traps.md` owns

Read those entries before writing a script; they are not repeated here because a fact in two
always-on files drifts.

- **`.ps1` files must be pure ASCII** — PowerShell 5.1 reads them as ANSI and Swedish literals match
  nothing. `traps.md` **T1** has the mechanism and the three ways to work with Swedish text anyway.
- **`-match` is case-insensitive**, so an acronym search hits ordinary words. `traps.md` **T3**.
- **A BOM is one character after decoding, not three bytes.** `traps.md` **T9**.

## Always read and write UTF-8, preserving the BOM

**Detect the BOM from the bytes.** The obvious pattern — read the text, test whether the first
character is `U+FEFF` — **cannot work**, because `[System.IO.File]::ReadAllText($path)` detects the
BOM and consumes it as a preamble. The string never starts with `U+FEFF`, so a `$hadBom` derived
that way is always `$false`, and the write then strips a BOM that was there. Measured: a file whose
first three bytes are `EF BB BF` followed by `hello` reads back with length 5 and `h` as its first
character.

```powershell
$bytes  = [System.IO.File]::ReadAllBytes($path)
$hadBom = ($bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF)
$raw    = [System.IO.File]::ReadAllText($path)
# ... transform $raw into $new ...
[System.IO.File]::WriteAllText($path, $new, (New-Object System.Text.UTF8Encoding($hadBom)))
```

Let the **encoding** emit the preamble. Do not also prepend `U+FEFF` to the string, or the BOM is
written twice.

**This has done no damage here, and that is luck rather than design:** `0 of 629` notes under
`KTH/` carry a BOM, so a stripping bug had nothing to strip. `Test-DocHygiene.ps1` does check for a
BOM under `.kiro/`. `traps.md` **T9** covers the related half of this — that once a BOM *is* in a
string it is one character and not three bytes, so a regex written against the byte form never
matches.

## git on Google Drive prints a benign error

`git push` from the vault emits:

```
error: failed to perform geometric repack
packed-refs: Function not implemented
```

**The push still succeeds.** It is a Drive filesystem quirk. Confirm with
`git ls-remote origin refs/heads/main` rather than trusting the message.

## The vault changes under you, mid-session

Two different things mutate this vault while you are working in it, and neither is your edit:

1. **Google Drive syncs from another device.** A review done in Obsidian on the phone lands
   as new `<!--SR:-->` comments minutes later.
2. **A second agent may be working at the same time**, typically authoring flashcards into a
   course's `Anteckningar/` notes.

On 2026-09-05 an `<!--SR:-->` count went 1372 → 1391 between two measurements in the same
session. The 19 new markers were a review arriving at 16:32, not the change under test.

Tell them apart from the diff, not from the timestamp:

- A **review** adds *only* `<!--SR:!fsrs,...-->` lines — card text is untouched. The FSRS
  timestamps inside are UTC, so 14:31Z is 16:31 local.
- An **authoring agent** adds question/answer text and separators.
- A **mobile** sync also shows `.obsidian/workspace-mobile.json` as modified.

Consequences for how you verify:

- **Do not prove "nothing changed" with a whole-vault total.** Prove it with
  `git diff --numstat`, which names the files *you* touched. A total cannot distinguish your
  edit from someone else's.
- Take `Get-SRIntegrity.ps1 -Save` immediately before your own edit, not at the start of the
  session, and read `-Compare` as a guard against your sweep rather than an absolute figure.
- **Re-run `Vault-Audit.ps1` last, after all your edits**, not in the middle. Content that
  arrived while you were working still has to pass the standard, and if it does not, you want
  to know before you report clean.
- Never edit a note another agent is holding. Check `git status` for study notes you did not
  open before writing anything under `KTH/`.

## The index is LF, this working tree mostly is, and a fresh clone here is not

`core.autocrlf` is **`true`**, set at **system** level by the Git for Windows installer — not by
this repository, and there is no `.gitattributes` at all. Measured with `git ls-files --eol`:

| | LF | CRLF | mixed |
|---|---|---|---|
| index | 706 | 1 | 1 |
| this working tree | 668 | 37 | 3 |

So the stored repository is effectively all-LF, while the working tree is *mostly* LF for a
reason that is easy to misread: these files were written by tools straight to disk, and git has
not re-checked them out. That is what `git status` means by *"LF will be replaced by CRLF the next
time Git touches it"*. The 37 CRLF files are the ones that have been through a checkout, which is
why **`traps.md` T12 is right that this vault genuinely mixes both conventions.**

**The consequence that bites: a fresh clone on this machine gets CRLF throughout, so the same
commit is a different file on disk.** Verified on the site repo's `content` submodule, which is a
clone of this vault: at the identical commit, HI1031's chapter 16 note is **580 CR / 580 LF**
there and **0 CR / 580 LF** in this working tree.

That cost real time. A Quartz build from the submodule crashed on that note while the same commit
built cleanly from this working tree, and the failure was reported to the author as *the site is
broken and the next deploy will fail*. It was not — CI checks out on Linux, where autocrlf does
not apply, so it gets LF and builds. The forensics and the parser bug itself are in the site
repo's `PROJECT-NOTES.md`.

**So: never conclude anything about CI or the published site from a local build alone**, and
treat a CR count as answering *"has this file been through a checkout here?"* rather than *"is
this file damaged?"*. `Get-DeckPairCensus.ps1` reports CR characters per file for exactly the
damage case, and on a fresh clone **every** file would report non-zero. This is the same shape as
`traps.md` **T5**: a check that cannot pass on a fresh clone because the disk holds state the
repository does not.

**Where the site repo is:** `C:\dev\KTHObsidianQuartz`, branch **`v5`**. Its `content` submodule is a
pin of this vault. A push of this vault is normally all that is needed, because the site fetches the
latest vault commit itself (`README.md`), so that repo usually has nothing to commit or push — on
2026-10-25 its working tree was clean while this vault was two commits ahead. Its own build facts live
in its `PROJECT-NOTES.md`, not here.

## Deletions go to Drive's cloud trash

Not the Windows Recycle Bin. Recovery is via drive.google.com. Prefer moving files over
deleting them, and ask before deleting anything.

**A deletion can also be undone by the sync, and the only thing that notices is the audit.** On
2026-10-25 an empty course folder was deleted, the switch-less audit confirmed `RESULT: clean`, and
**eighteen minutes later the folder was back** — empty, carrying its original creation timestamp, so
Drive had re-created it from its server-side copy rather than anything local re-making it. A second
deletion held. Git cannot warn you here, because git stores no empty directory, so `git status` says
nothing either way; `courseMissingFolder` and `courseMissingIndex` are what surface it, and those are
exactly the two checks `-ContentOnly` skips (**T5**), so the hook and CI stay green too. After deleting
a folder in this vault, **re-run `Vault-Audit.ps1` with no switches a few minutes later**, and if it
keeps returning, remove it from drive.google.com instead.

## Dataview is frozen, and `.obsidian/` is in git

`blacksmithgu/obsidian-dataview`'s last upstream release is **0.5.70, 2025-04-07**; this vault runs
**0.5.68**. Nothing is coming, so a surprise auto-update is not the risk — an Obsidian API change
with no maintainer to answer it is. There is also no auto-update setting to turn off inside the
vault: it is absent from every `.obsidian/*.json` and from `%APPDATA%\obsidian\obsidian.json`, so it
is a UI toggle no script can set.

The dependency is wider than the two `Atlas/` notes it looks like. **31 notes hold 147 `dataview`
blocks**, including all 24 course `_index.md` files at five each and
`Meta/Obsidian Plugins/Templates/Kurs Index Template.md` — so every new course inherits it.

It is survivable because `.obsidian/` is **tracked**: 217 files, plugin `main.js` included. A broken
plugin is one command from the build that worked:

```
git checkout -- .obsidian/plugins/dataview/
```

Verified 2026-09-08: `git cat-file -s HEAD:.obsidian/plugins/dataview/main.js` and the file on disk
are both **1 302 069 bytes**.

And nothing load-bearing depends on it. Every figure the standard quotes is owned by
`Vault-Audit.ps1` and the `Get-*` scripts, in PowerShell, run in CI — Dataview powers navigation
views only, so losing it costs browsing comfort, not correctness. Do not migrate to escape it:
Datacore is `0.1.29`, and core Bases is `"bases": false` in `core-plugins.json` and cannot express
these queries. See F75.

## A path of 260 characters or more fails as "not found"

Windows' legacy limit on a full path is 260 characters, and nothing in this toolchain lifts it. Past
it, a file that exists **fails as missing**. Measured 2026-11-02 on a 290-character test path:
`os.listdir` listed the file, while `os.path.exists` returned `False` and `open()` raised
`FileNotFoundError`; in PowerShell 5.1, `Test-Path` returned `False` and
`[System.IO.File]::ReadAllBytes` threw *"Could not find a part of the path"*.

**Produced, 2026-11-01:** `Vault-Audit.ps1` stopped before printing any result, on
`Filer/Källor/AI-optimerad Markdown/!01 yeo2020 … - NIST Technical Series Publications.md`, 269
characters from `G:\`. pdf2md's Källor pipeline names each file after its source's full title. The same
file in `exjobb/Källor/`, under a shorter root, was 237 characters and read fine, so only the vault copy
failed. Shortening the name in both copies (F114) held for twenty minutes,
until that pipeline re-deployed the long one; it was fixed at the pipeline on 2026-11-03, and its deploys now
refuse a path over 259 characters (F115).

**What to do:** keep full paths under 260, measured from the drive letter, and budget for it whenever a
tool names files from titles, and fix a name where it is generated, not only where it lands. From Python, a `\\?\` prefix on the absolute path reads an over-long
file; that works here. **PowerShell 5.1 has no such escape:** with the prefix, `WriteAllText` still
throws `PathTooLongException` and `New-Item` *"Illegal characters in path"*. Rename instead.

This sits here rather than in `traps.md` because what was observed threw. Its quiet half — `exists` and
`Test-Path` returning `False` — would let a check skip a file silently; if that ever produces a wrong
result, it moves to `traps.md`.

## What is not checked

Two exclusions are deliberate and both are easy to mistake for coverage.

**`.kiro/**` is in the linter's ignore list** (`.markdownlint-cli2.jsonc`, "agent context, tooling"), and
`.kiro/` is outside `Vault-Audit.ps1`'s scope as well. So **nothing checks Markdown or encoding under
`.kiro/`** — not syntax, not BOM, not line endings, not blank-line runs. Running
`npx markdownlint-cli2 ".kiro/**/*.md"` prints `Linting: 0 files` and then `Summary: 0 issues in 0 files`,
which reads as a pass.

This is not hypothetical. On 2026-09-07 a bulk replacement corrupted **nine** passages across four files in
`.kiro/skills/query-notebooklm/`, leaving text like `across tiers — ––50**, so six to fifteen runs`. The
audit reported clean and the linter reported zero issues, because neither looked. It was found the next day
by reading the file.

So for anything under `.kiro/`: **verify by reading the changed passage**, and run
`Meta\Obsidian Plugins\Scripts\Test-DocHygiene.ps1`, which is the only thing that checks encoding and
blank-line runs there. A green audit says nothing about `.kiro/`.

**`Filer/`, `Litteraturlista/` and the Templater templates** are excluded for reasons recorded in the
linter config itself. Read that file before assuming a folder is linted.

**`.obsidian/` was checked by nothing at all until 2026-09-09**, and it is 217 tracked files that decide
whether the app works. The audit's `InScope` drops any path containing `\.obsidian\`, the linter lists
`.obsidian/**` under `ignores`, and `Test-DocHygiene.ps1` reads `.kiro/` only.
`Meta\Obsidian Plugins\Scripts\Get-ObsidianConfigAudit.ps1` now covers the part that can rot silently —
whether the JSON files agree with each other and with what is on disk. Know where it stops: it checks
*consistency*, not correctness. It cannot tell you a setting is a bad idea, and it deliberately reports
anything machine-specific as a note rather than a finding, so a font that is not installed or a plugin
size never changes the exit code. See F77.

## npm needs `cmd /c`

PowerShell's execution policy blocks `npm.ps1`. Run npm and npx through `cmd /c`.
