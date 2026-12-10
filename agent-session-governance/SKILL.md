---
name: agent-session-governance
version: 1.0.0
description: >-
  Keep an agent honest across a long session: consult the authoritative rules before every
  action instead of trusting conversational memory, persist decisions to files, track execution
  in a durable SESSION-STATE.md, and stop on conflicting instructions. Two commitments, rule
  consultation and durable state, that survive compaction, a crash, or a fresh session.
  Use when: "governance", "session state", "stay on track", "keep the thread", "persist
  decisions", "resume from checkpoint", "long session", "context is filling up", "the rules
  changed", "we were told to do X and Y", or at the start of any multi-step task.
  PROACTIVE TRIGGER (CRITICAL): run it at the start of any substantive session, and again after
  every context compaction or fresh session that resumes prior work.
  DO NOT trigger for a one-line edit, a question, a lookup, or a task that finishes in one step.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
  - Skill
  - Agent
author: the repository owner
contributors: []
---

# Agent Session Governance

An agent's instructions live in the conversation, and the conversation is the least durable thing
in the room. It gets compacted, truncated, or replaced, and the standing rules that were "obviously
in force" a hundred turns ago quietly stop being consulted. The failure is not the model getting
worse; it is the agent working from recall instead of from the rules on disk.

This skill fixes that with two commitments:

1. **Continuous rule-consultation.** Read the authoritative rules before you plan, research, edit,
   or execute. Never act from memory of a rule. At each step, re-read the rule that step touches.
2. **Durable execution state.** Keep the plan-of-record, the decisions, and the done bar in files.
   A compaction, a crash, or a new session then resumes from the last verified checkpoint instead
   of restarting or, worse, guessing.

It is platform-agnostic by design: the same protocol works for Claude Code, Codex, Kilo, and any
other coding agent, because it relies only on files in the repository and reads/writes you already
have. Where a step needs a location specific to your setup it uses a placeholder such as
`<PROJECT_ROOT>` or `<AGENT_CONFIG>`; substitute your own.

## When this fires vs. when it does not

| Situation | Path |
|---|---|
| A multi-step task: a feature, a migration, a multi-file change | **This skill** |
| A session resuming prior work after a compaction or a fresh start | **This skill** |
| Work spanning more than one sitting, or that needs a handoff | **This skill** |
| Two instruction sources may conflict (a rule vs. a request, rule vs. rule) | **This skill** (conflict stop) |
| One-line edit, a question, a lookup, a single command | Just do it |
| A throwaway prototype with no durable state to keep | Just do it, no state file |

When in doubt, ask the owner in one line which path they want. Do not stand up the file set for a
task that finishes before the files would.

## The authoritative files

The governed workspace carries the standing rules and the live state. Create only what a project
needs; a small project may collapse `RULES.md` into `AGENTS.md`, and a project already using the
house `docs/qa-checklist.yaml` should point at that rather than duplicating it.

```
<PROJECT_ROOT>/
├── AGENTS.md                      # entrypoint: how this project is worked
├── RULES.md                       # the binding constraints (the house rule, made explicit)
├── DECISIONS.md                   # append-only decision log
├── SESSION-STATE.md               # the execution ledger (done / now / blocked / checkpoints)
├── SUCCESS-CRITERIA.md            # the done bar (or a pointer to docs/qa-checklist.yaml)
├── .github/
│   └── workflows/
│       └── governance-checks.yml  # the enforced gate (CI)
└── .claude|.codex|…/              # where this skill is installed, per agent
```

| File | Role | Who writes | Rule |
|---|---|---|---|
| `AGENTS.md` | entrypoint: stack, how to run/build/test, where the other files are | owner | rarely changes |
| `RULES.md` | the binding constraints: definition of done, boundaries, protected paths | owner | the agent may propose an edit, never silently make one |
| `DECISIONS.md` | decision log: date, decision, why, what it supersedes | agent | **append-only**, never rewrite history |
| `SESSION-STATE.md` | execution ledger: done / now / blocked, checkpoints | agent | **written every step**, overwritten in place |
| `SUCCESS-CRITERIA.md` | the machine-checkable done bar | owner + agent | owned by `/success-criteria` where available |
| `governance-checks.yml` | the gate that runs without the agent in the room | owner | protected; see `references/governance-ci.md` |

`RULES.md` and `AGENTS.md` are the "house rule" written down. If your project already loads its
standing rules some other way (a config file, a contributing guide, a team convention), that file
IS the authoritative one; this skill defers to it and does not ask you to duplicate it.

Templates for the four Markdown files live in `references/governance-files.md`. The
`SESSION-STATE.md` schema lives in `references/session-state-format.md`. The CI gate lives in
`references/governance-ci.md`.

## The session lifecycle

Every governed session walks the same loop. This is the spine of the skill; the sections after it
only add detail.

```
Start Session
  └─ Read Rules and Decisions
       └─ Read SESSION-STATE
            └─ Validate Context and Scope
                 └─ Execute One Step
                      └─ Verify Against Rules
                           └─ Update SESSION-STATE
                                └─ More Work?
                                     ├─ yes ─▶ Execute One Step
                                     └─ no  ─▶ Final Independent Audit
```

**1. Start Session.** Fix the scope in one line and name the branch. A governed session is not
"continue"; it is "resume <goal> at <checkpoint>" or "start <goal>".

**2. Read Rules and Decisions.** Read `AGENTS.md`, `RULES.md`, and the tail of `DECISIONS.md` BEFORE
any planning, research, edit, or command. This is the whole point: the rules are read fresh, not
recalled. If a rule the step touches is unclear, resolve it now, not mid-edit.

**3. Read SESSION-STATE.** Load the ledger. The current step is the first non-verified entry, or the
step marked `Now`. Resume from the last **verified** checkpoint; a checkpoint counts as verified
only when its own check passed, never because the step "looked done".

**4. Validate Context and Scope.** Two checks before touching code:
   - **Scope:** does the checkpoint still match the current request and the rules? If the request
     moved, update the ledger first, then proceed.
   - **Context window (context awareness):** if the window is filling or a compaction is imminent,
     checkpoint now (finish the `Update SESSION-STATE` step for the current work), then compact or
     start a fresh session that re-enters at step 2. A checkpoint taken before pressure is cheap; one
     taken after a compaction is a re-derivation.

**5. Execute One Step.** Do the smallest unit that can be independently verified. One step, then the
ledger; not a batch of five steps and a memory of what happened.

**6. Verify Against Rules.** Re-read the rule(s) the step touched and confirm the step complies,
then run the step's own check (a test, a build, a read of the output). "I remember the rule" is not
a verification. If the project has `SUCCESS-CRITERIA.md` / `docs/qa-checklist.yaml`, this is where
the step's check lives.

**7. Update SESSION-STATE.** Write the outcome before starting the next step: mark the step done
with how it was verified, or record the blocker with what it needs. This write is what makes the
next step resumable. Never carry a completed step only in your head.

**8. More Work?** Loop to step 5 while pending steps remain. Do not loop on a blocked step: mark it
blocked with its reason and move to the next independent step.

**9. Final Independent Audit.** When the ledger has no pending, unblocked steps, the session ends
with a gate, not a feeling: run `/verify` (build, types, lint, tests, security, diff) and
`/audit` (act as if someone else did the work). The session is done when the gate is green, not when
the agent stops typing.

## The seven capabilities, and where each lives

| Capability | Mechanism |
|---|---|
| **Context awareness** | Lifecycle step 4 (Validate Context and Scope) + the checkpoint-on-pressure rule |
| **Decision persistence** | `DECISIONS.md`, append-only; a decision that exists only in chat did not happen |
| **Execution tracking** | `SESSION-STATE.md`, written every step (`references/session-state-format.md`) |
| **Rule enforcement** | Read-before-act (steps 2 and 6) + the CI gate (`references/governance-ci.md`) |
| **Conflict resolution** | The conflict stop (below): halt and ask, never silently choose |
| **Recovery and branching** | Resume from the last verified checkpoint (below) |
| **Quality gates** | `governance-checks.yml` + `/verify` at the end of every session |

## Conflict resolution: stop, do not guess

An agent that silently resolves a conflict is an agent that will one day resolve it the wrong way,
in the same silence. When two authoritative sources disagree, STOP and ask. A conflict is:

- a **rule vs. a request**: the owner asks for something `RULES.md` forbids;
- **rule vs. rule**: two standing constraints that cannot both hold;
- **decision vs. rule**: `DECISIONS.md` records a choice a current rule now contradicts;
- **state vs. reality**: `SESSION-STATE.md` says a checkpoint is verified but the check fails.

Ask in this shape, and do not proceed until answered:

> Conflict: `<source A>` says `<A>`, `<source B>` says `<B>`. These cannot both hold for `<step>`.
> Which wins, and should I record the resolution in `DECISIONS.md`? (Options: A, B, or a new rule
> that supersedes both.)

If the owner decides, write it to `DECISIONS.md` (date, decision, why, what it supersedes) so the
next session inherits the resolution instead of rediscovering the conflict.

## Recovery and branching

Recovery means resuming, not restarting. On any new session, compaction, or agent handoff:

1. Re-enter at lifecycle step 2: read the rules and the tail of `DECISIONS.md`.
2. Read `SESSION-STATE.md` and locate the last **verified** checkpoint.
3. Re-run that checkpoint's check on the current tree before trusting it. A checkpoint is a claim;
   the check is the evidence. If the check fails, the tree has moved under the state: treat the
   checkpoint as unverified, redo from the last checkpoint that does hold, and record the regression.
4. Continue at step 5.

**Branching:** when you must explore an alternative without disturbing the main line, cut a git
branch and note it in the ledger's `Now` line. Keep exactly one canonical ledger per branch; merge
the branch's decisions into `DECISIONS.md` when it merges. Never let two sessions write one ledger.

## Quality gates

Rules an agent can ignore are suggestions. Make the critical ones enforceable without the agent in
the room: protected paths, a rules-integrity check, a secrets scan, and the project's test suite, in
CI, required before merge. `references/governance-ci.md` gives a starting `governance-checks.yml`
and the local pre-commit equivalent, plus the "protected files" pattern (a change to `RULES.md` or
the gate itself must carry a `DECISIONS.md` entry in the same change).

Everything that is a WHAT decision stays the owner's: which rules exist, which are protected, and
what the done bar is. The agent enforces the gate; it does not set it.

## Integration with the rest of the library

This skill is the connective tissue; the others do the work it points at.

- **`/planning-pipeline`** — before the five lenses, read `RULES.md` and `DECISIONS.md`; the plan's
  success criteria become `SUCCESS-CRITERIA.md`, and the plan itself is the ledger's source of steps.
- **`/success-criteria`** — produces the machine-checkable done bar the ledger points at. When a
  `docs/qa-checklist.yaml` exists, `SESSION-STATE.md` references it rather than restating it.
- **`/ship-it`** — the autonomous loop's stop condition IS this ledger; checkpoint state between
  iterations so a loop that dies can be resumed instead of restarted.
- **`/verify`** — the per-step check (lifecycle step 6) and the final gate (step 9).
- **`/audit`** — the final independent audit (step 9): fresh eyes on what was actually written.
- **`/wrapup`** — flush `SESSION-STATE.md` into `DECISIONS.md` and the session log, archive the
  ledger, and reset it for the next session. Wrap-up is where transient state becomes durable
  memory.

## Anti-patterns

- Acting on a recalled rule instead of re-reading it. The conversation is not the rulebook.
- Keeping the plan "in my head" and writing the ledger at the end. The ledger is written every
  step, or it is not a ledger.
- Silently picking a side in a conflict. Halt and ask; record the resolution.
- Restarting from scratch after a compaction because "the state was lost". The state was on disk;
  re-read it.
- Marking a checkpoint verified because the step looked finished. Verified means its check passed.
- Rewriting `DECISIONS.md` history. It is append-only; a reversal is a new entry, not an edit.
- Letting two sessions share one ledger. One branch, one writer.
- Enforcing only what the agent remembers to enforce. The critical rules belong in the CI gate.

## Composes with

`/planning-pipeline` (scopes the work) → this skill (governs the session: rules, ledger, decisions)
→ `/success-criteria` (the done bar) → `/ship-it` and `/verify` (the build and its per-step gate)
→ `/audit` (the final independent pass) → `/wrapup` (flush transient state into durable memory).
