# Hygiene Lessons, learned from prior cleanups

Lessons captured from real near-misses. Update this file after every `/hygiene` run
if a new trap emerges.

## Verification checklist before marking "Safe to delete"

For any folder at `~/`, `~/Documents/`, `~/projects/`, `~/dev/`:

- [ ] `which <likely-command>`, not a SDK/tool on PATH?
- [ ] `readlink <path>`, not the target of an active symlink?
- [ ] Is the path absent from the approved shell startup files? Report the presence of references without copying the matching lines.
- [ ] `launchctl list | grep <folder-name>`, not a launchd agent working dir?
- [ ] For a repository, list remote names only with `git remote`. Has the owner confirmed a current, recoverable backup?
- [ ] Cross-ref vault project registry, not an active project?
- [ ] Cross-reference your own retired-projects list: is it explicitly retired?

If ANY check is unclear → "Needs verification" tier, never "Safe".

## Follow-up check

After the owner handles cleanup, repeat the read-only checks for the affected dependencies:

```bash
which flutter && which node && which python3 && which git
```

Check that the owner-provided notes path still resolves and that affected project links still open.

If any canary fails, stop and investigate before continuing.

## Cadence

Run it on whatever monthly cadence you choose, and record where the schedule lives so the
next run can find it.
