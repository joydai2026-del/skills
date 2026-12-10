# Governance files

Four short templates for the standing files `/agent-session-governance` reads and writes. Copy the
ones a project needs into `<PROJECT_ROOT>` and fill them in. Keep them short: a rule nobody re-reads
is a rule that is not in force. A file that produced no entry did not happen.

Only `DECISIONS.md` and `SESSION-STATE.md` are agent-written in normal use. `AGENTS.md`, `RULES.md`,
and the done bar are the owner's; the agent may propose an edit but never silently makes one.

---

## AGENTS.md — the entrypoint

The first file any agent reads. It says how this project is worked, so an agent does not have to
infer it.

```markdown
# AGENTS.md

## Project
<one line: what this is>

## Stack and layout
- language / runtime: <…>
- key directories: <…>
- where the governed files live: `RULES.md`, `DECISIONS.md`, `SESSION-STATE.md`, `SUCCESS-CRITERIA.md`

## Run / build / test
- install: `<command>`
- build:   `<command>`
- test:    `<command>`

## Conventions
- branch naming: `<pattern>`
- commit style:  `<style>`
- protected paths: `<globs>` (a change here needs a `DECISIONS.md` entry — see the CI gate)

## Where to look first
- standing rules: `RULES.md`
- past decisions: `DECISIONS.md` (read the tail)
- current state:  `SESSION-STATE.md`
```

---

## RULES.md — the binding constraints

The house rule, written down. Each rule is testable or auditable, or it is not a rule.

```markdown
# RULES.md

> Binding constraints for work in this repository. The CI gate enforces the ones marked **[gated]**.
> This file supersedes memory and conversation. If a request conflicts with a rule here, stop and
> ask (see `/agent-session-governance`, "Conflict resolution").

## Definition of done
- [gated] <e.g. build, type-check, lint, tests all pass before merge>
- [gated] <e.g. every user-facing surface has a live-surface check>
- <e.g. no feature merges without an entry in DECISIONS.md when it changes a boundary>

## Boundaries (never do without an explicit, recorded decision)
- [gated] protected paths: `<globs>` (e.g. `.github/workflows/**`, `RULES.md`, infra-as-code)
- <e.g. never commit secrets; secrets come from the environment>
- <e.g. never rewrite published history>

## Standing conventions
- <e.g. serverless-first; agent-native surfaces; programmable policy over hardcoded limits>

## The done bar
- deterministic criteria live in `SUCCESS-CRITERIA.md` / `docs/qa-checklist.yaml`
- probabilistic (AI) surfaces additionally follow `/ai-done`

## How to change a rule
Propose the edit, record the reason in `DECISIONS.md`, get owner sign-off. A rule changed without a
recorded reason is a rule that will silently change back.
```

---

## DECISIONS.md — the append-only decision log

The durable record of WHAT was decided and WHY. Append-only: a reversal is a new entry that
supersedes an old one, never an edit of history.

```markdown
# DECISIONS.md

> Append-only. Newest last. Never edit a past entry; supersede it.

## D-<N> — <short title>
- date: <YYYY-MM-DD>
- status: accepted | superseded by D-<M> | rejected
- decision: <what was decided, one or two lines>
- why: <the reason, with the evidence or constraint that drove it>
- supersedes: <D-<K> or "—">
- affects: <files / surfaces / rules touched>
```

Keep the reason. A decision log of conclusions with no reasons becomes a log of arbitrary rulings,
and the next session re-litigates all of them.

---

## SUCCESS-CRITERIA.md — the done bar

Use `/success-criteria` to generate the machine-checkable version (`docs/qa-checklist.yaml`) when it
is available. This Markdown file is the lightweight fallback for projects that do not run that skill.
Either way, the ledger's `source:` line points here or at the YAML, so a step's check has somewhere
to live.

```markdown
# SUCCESS-CRITERIA.md

The session is done when every line below passes, verified, not asserted.

| id | criterion | how it is verified | status |
|----|-----------|--------------------|--------|
| A1 | <specific, measurable condition> | `<command>` / code-audit | pending |
| A2 | <…> | `<command>` | pending |
| L1 | <live-surface check: the real URL / bot / button> | manual / driver | pending |

- Each criterion is binary and names its verifier.
- At least one criterion exercises the real user surface, not only a unit test.
- Probabilistic surfaces (LLM / agent / generation): these are the deterministic floor only; add
  the eval bands, tripwires and rollback from `/ai-done`.
```
