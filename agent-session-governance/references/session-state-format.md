# SESSION-STATE.md format

`SESSION-STATE.md` is the execution ledger: the one file that answers "where is this job, right
now?" for the agent, a second agent, or a human picking it up cold. It is **overwritten in place**
every step (unlike `DECISIONS.md`, which is append-only). It is short by design: a ledger long
enough to be annoying does not get updated, and an un-updated ledger is worse than none.

## Schema

```markdown
---
type: session-state
updated: <YYYY-MM-DDTHH:MM>
branch: <git branch or "n/a">
goal: <one line>
checkpoint: <id of the last VERIFIED step, or "none">
source: <path to the step list: the plan, or SUCCESS-CRITERIA.md / docs/qa-checklist.yaml>
---

# SESSION-STATE

## Now
<id> — <what is in progress, one line>

## Steps
<!-- one line per step; [x] only when the step's own check passed -->
- [x] S1  <step>  — verified: <how (command / check id)>
- [x] S2  <step>  — verified: <how>
- [ ] S3  <step>
- [ ] S4  <step>

## Blocked
<!-- a blocked step is never retried in a loop; name what it needs -->
- S5  <step>  — blocked: <reason>  — needs: <owner input or dependency>

## Checkpoints
<!-- append a row each time a step is verified; the newest row is also in the header -->
| id | step | verified by | at |
|----|------|-------------|----|
| S1 | <step> | <command / check id> | <YYYY-MM-DDTHH:MM> |
| S2 | <step> | <command / check id> | <YYYY-MM-DDTHH:MM> |

## Open questions for the owner
<!-- unresolved conflicts or WHAT decisions the session hit; never guessed past -->
- <question> — options: <A / B / new rule>

## Files touched this session
- <path> — <created / modified / deleted>
```

## Rules

- **A step is `[x]` only when its own check passed.** "It looked done" is not a verification; put
  the check's name in the `verified:` field.
- **Write before you move on.** Finish `Update SESSION-STATE` for step N before starting step N+1.
- **One ledger per branch, one writer.** A second concurrent session gets its own file or its own
  branch, never this one.
- **Never delete a `Blocked` line to make the board look green.** A blocked step stays until it is
  unblocked or explicitly dropped by the owner.
- **A stale `updated:` is a warning.** If a session opens the ledger and `updated` is older than the
  branch's last commit, re-verify the checkpoint before trusting it (lifecycle "Recovery").

## Minimal example

```markdown
---
type: session-state
updated: 2026-12-10T14:20
branch: feat/rate-limiter
goal: Add a token-bucket rate limiter to the public API
checkpoint: S2
source: docs/qa-checklist.yaml
---

# SESSION-STATE

## Now
S3 — wire the limiter into the request middleware

## Steps
- [x] S1  Write the token-bucket core            — verified: qa A1 (unit test)
- [x] S2  Expose per-key limits via config       — verified: qa A2 (exit_code 0)
- [ ] S3  Wire the limiter into the middleware
- [ ] S4  Live-surface check: 429 after the cap

## Blocked
- S4  live-surface check  — blocked: staging URL not provided  — needs: owner

## Checkpoints
| id | step | verified by | at |
|----|------|-------------|----|
| S1 | token-bucket core | qa A1 | 2026-12-10T13:40 |
| S2 | per-key config | qa A2 | 2026-12-10T14:18 |
```
