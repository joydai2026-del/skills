---
name: hygiene
description: >-
  Read-only monthly macOS maintenance review covering disk usage, project and notes drift, agent configuration, and packages. Use when the owner asks for a hygiene sweep, disk-usage review, or environment audit. Report findings for the owner to act on.
version: 1.1.0
---

# Hygiene, Monthly Environment Sweep

Comprehensive hygiene for this Mac. Four scopes: **Disk**, **Vault**, **Claude**, **Packages**.

**Review only.** Present findings by tier (Safe / Verify / Keep) with counts, sizes, and a clear summary. Ask which paths are in scope. This skill inventories and reports. The owner handles cleanup separately.

## Output Targets

1. **Chat**: concise tiered report (Safe to delete / Needs verification / Keep)
2. **Optional vault log** in a maintenance folder the owner selects. Save or append the report there only on request.

## Hard Rules (Never Skip)

1. **Keep the inventory read-only.** Report cleanup candidates for the owner. Leave all file moves, deletions, and application resets to the owner.
2. **Confirm scope before inspecting.** Use only local paths the owner approves. Exclude credential stores and report metadata without private contents.
3. **Check external dependencies before classifying any folder as deletable:**
   - `which <command>`, is it on PATH?
   - `readlink <path>`, is it the target of a symlink elsewhere?
   - Check for path references in the shell startup files the owner approves. Report whether a reference exists without copying the matching line.
   - `launchctl list | grep <name>`, loaded as launchd agent?
   - Known near-miss: a directory whose NAME reads like a stale project can be an ACTIVE SDK that something on PATH resolves into. Always check PATH first.
4. **Repository backups.** If needed, use `git remote` to list remote names only. A retired repository qualifies as Safe only after the owner confirms a current, recoverable backup. Otherwise, mark it Needs verification and explain the risk of losing a unique copy.
5. **No blanket gitignore rules for notes-sync conflicts.** See "notes-sync conflict triage" below.
6. **Tiered output** (never mix tiers):
   - **Safe to delete**: byte-identical duplicates, confirmed-retired projects with an owner-confirmed backup, build artifacts (node_modules/dist/target), byte-identical sync-conflict siblings.
   - **Needs verification**: divergent dups, unfamiliar folders, large folders with unclear purpose, repositories without a confirmed backup.
   - **Keep**: active projects, SDK installs, folders referenced from PATH/shell/launchd/vault registry.

## Procedure

### Step 0: Confirm local inputs

Ask for the project and notes directories to inspect. If the owner maintains a local project or agent registry, ask where it is. Skip registry checks when no registry has been supplied and record the gap under Needs verification. Use the month to title the report. If the owner requests a saved log, append a dated section to the existing monthly file.

### Step 1: Disk scope

Rank disk usage within the approved project and download directories. Report any inaccessible paths separately from an empty result.

For each candidate folder:
- Check against the owner-provided project registry, when available.
- For a repository, list remote names with `git remote` if useful and request backup confirmation from the owner.
- Check PATH/shell/launchd (per Hard Rules #3).

Cross-reference your own retired-projects list, if you keep one: those folders are already on the never-suggest-reviving list.

Flag for Trash: `~/.Trash/` items older than 30 days (macOS auto-empties but sometimes stalls).

Also check:
- `~/Downloads/` files older than 30 days
- `~/Desktop/` clutter (>10 loose files at root)
- Xcode derived data: `du -sh ~/Library/Developer/Xcode/DerivedData/ 2>/dev/null`
- Homebrew cache: `du -sh $(brew --cache) 2>/dev/null`
- **Docker disk image.** If Docker is in scope, report its actual disk usage and whether the daemon answered. The image may contain containers and volumes even when the daemon is stopped or unreachable. Treat an unavailable daemon as an unknown inventory and leave the image and application data intact.
- **App container / data hogs**: `du -sh ~/Library/Containers/* ~/Library/Application\ Support/* 2>/dev/null | sort -rh | head`, container directories, browser profiles, editor caches, and messaging-app attachment stores are commonly multi-GB.
- **Photos myth-check** (before EVER suggesting photo deletion): `du -sh ~/Pictures`. If ~0B, the Photos library is iCloud-offloaded (Optimize Mac Storage) and deleting frees NOTHING while risking the cloud copies. Always `du`-verify a category is actually local before recommending it.

### Step 2: Vault scope

If a notes folder is in scope, use its existing registry format and cover the following checks. A vault-health report can supply an inventory when the owner already has one.

**a) Project registry freshness.** Open the project registry the owner supplied. For each row:
- If Local Path is `—`, skip (already legacy).
- Otherwise, `test -d "$path"`. If path doesn't exist → registry drift, propose row update.

**b) Agent Registry freshness**, same, for the agent table. Archived agents should have `(archived → path)` annotation.

**c) Vault folder consistency**, any `projects/<name>/` without a registry row? Any registry row without a folder?

**d) Inbox backlog**, `ls <HOME>/Documents/<NOTES_ROOT>/inbox/ | wc -l`. If >10, suggest an inbox triage pass.

**e) Notes-sync conflict triage**, find ` 2.md` / ` 3.md` files:

```bash
fd -t f ' [0-9]\.md$' <HOME>/Documents/<NOTES_ROOT>/ 2>/dev/null
```

For each match, compare against the base file:
- **Byte-identical (sha256 match)**: Safe to delete (classic Sync round-trip artifact).
- **Dup is proper subset of base** (`diff` shows only `<` lines, no `>` lines): Safe to delete.
- **Divergent**: Needs verification. Before recommending delete, check if the dup's unique content might already live in a canonical artifact elsewhere (e.g. for a given project, a dated research log or a decisions log may already be the canonical copy). Dump unique-to-dup lines into a review section of the vault log.

**Do NOT** add a blanket `* 2.md` gitignore rule, it hides real conflicts. Use triage instead.

**f) Legacy folder check**, `legacy/projects/` should have `context.md` stubs for each retired project. Flag gaps.

### Step 3: Claude config scope

**a) Skills health.** Review the existing skills inventory for missing paths and stale triggers.

**b) Stale agent memory**, any `~/.claude/projects/*/memory/*.md` with `description` pointing to retired/moved paths?

**c) Plans cleanup**, `ls ~/.claude/plans/`, any plan files with status `shipped` or `abandoned` older than 60 days can be archived into `~/.claude/plans/archive/`.

**d) Worktrees.** For approved projects, record merged worktrees and whether they contain uncommitted work. Leave removal to the owner.

**e) MCP registry.** If the owner provides an MCP inventory, flag server names already marked retired or unauthenticated. Keep configuration values and credentials out of the review.

**f) Agent-rules audit**, two checks on whatever file holds your agent's standing rules:

1. **Budget**: it is loaded in full every session, so estimate its token cost (count CJK
   characters at roughly one token each and the rest at roughly four characters per token)
   and compare it against the budget you set. Over budget is a bug: propose which rule to
   compress or archive, never silently trim.
2. **Rule sunset review**: for each rule marked mandatory, look for a firing in the last six
   months: a dated incident cited in the rule itself, a matching entry in your corrections
   log or session index, or the owner restating it. List rules with NO observed firing under
   a RULES section of the report, each with a proposal to move it to a reference tier with a
   one-line pointer left behind. **Review-only like everything else in this skill: the owner
   decides, nothing moves automatically.**

### Step 4: Package managers scope

Do **not** auto-update (can break things). Just report what's outdated so the owner can choose.

```bash
brew outdated
brew cleanup --dry-run   # list what `brew cleanup` would remove
npm outdated -g 2>&1 | head -20   # global npm packages
du -sh $(npm root -g) 2>/dev/null   # size of global node_modules
```

Also:
- Orphaned homebrew deps: `brew autoremove --dry-run`
- Uninstalled apps leaving caches: `ls ~/Library/Application\ Support/ ~/Library/Caches/ | head -40`, only flag clearly-uninstalled apps, never active ones.

### Step 5: Compose report

Report template (chat + vault log both use this structure):

```
Hygiene Sweep — YYYY-MM-DD
===========================

SAFE TO DELETE (N items, ~X GB)
  - <item> — <size> — <reason>
  ...

NEEDS VERIFICATION (N items, ~X GB)
  - <item> — <size> — <why unsure + what to check>
  ...

KEEP (flagged but verified active)
  - <item> — <why keep>
  ...

VAULT DRIFT
  - Registry row <X> points to deleted path <Y>
  - Folder <Z> exists but no registry row
  ...

SKILLS & CONFIG
  - <findings>

PACKAGES
  - brew: N outdated, ~X MB cleanup possible
  - npm global: N outdated
  ...

Summary: approve Safe tier? Discuss Verification tier before any action?
```

### Step 6: Verify owner-reported changes

After the owner handles any approved cleanup, record what they report and repeat the relevant read-only checks:
- Does a canary command you know is on PATH still resolve? (proves PATH not broken)
- Vault symlinks still resolve?
- Git status of any touched repo still clean?

### Step 7: Finalize vault log

Append to `<maintenance-log>/YYYY-MM.md`:
- Total space freed
- Items kept for next month's review
- Any process improvements for the skill itself (feed back to SKILL.md)

## Rules

- Read the vault registry BEFORE classifying any project folder.
- Check PATH/symlinks/launchd BEFORE classifying any root-level folder.
- Leave cleanup operations to the owner.
- No blanket gitignores for notes-sync conflicts.
- Default to "Needs verification" when uncertain. "Safe" tier requires **all four** checks passed: not on PATH, not symlinked, not in shell config, not in launchd.
- If a repo has no git remote AND contains uncommitted work, move to "Keep" tier regardless of apparent staleness.
- Append to the monthly log, never overwrite.

- **Probe a daemon with a command that actually talks to the daemon.** A client-side `--format` query prints
  its format string whether or not the server is up. On a full disk those probes can HANG rather than error,
  so run them bounded or in the background and never let one stall the sweep.
- **A shell loop that reports zero may never have run.** In zsh an unquoted `$VAR` is not word-split, so a
  sweep loop can process nothing while the echoed counts look right. Before reporting ANY zero-findings
  result, prove the scanner ran: check the binary is on PATH, or test it against a known positive. A missing
  tool writes its error to stderr and leaves a clean-looking `0` in the report.
- **Get the tiering reviewed before a human sees it.** A second reviewer routinely upgrades classifications.
  Durable rules worth keeping: a repo with NO remote and recent writes is KEEP even if the project is
  stopped; a Trash-move frees nothing until the Trash is emptied, which is the owner's call and never the
  agent's, and on APFS local snapshots pin that space for about a day afterwards; a package-manager cleanup
  that deletes directly instead of moving to the Trash needs its own approval line.
- **`du` lies about cloned files; judge the win by `df`.** Some large directories share blocks with a live
  application, so moving them frees roughly nothing. Report free space before and after, never the size of
  what moved.
- **Check what is holding a directory before Safe-tiering it.** A dependency directory can pass every PATH,
  launchd, process and remote check and still be held open by an editor or indexer (`lsof +D <dir>`). On any
  "in use" report, restore rather than force.
- **Name-based staleness lies.** A directory named like an old iteration can hold yesterday's work. Prove it
  cheaply: list by modification time for recent writes, then checksum-overlap it against the delivered
  output. No recent writes AND no overlap means deletable; recent writes mean it is live.
- **Record cleanup candidates before the owner acts.** Include the reason and what was checked for each path.
  Read the actual lines of sync-tool output before claiming a difference. Warnings can inflate a line count.
- **Flag root-owned items for the owner.** Report their size and location without requesting elevated access.

See [Hygiene lessons](references/lessons.md) for the inventory checklist.
