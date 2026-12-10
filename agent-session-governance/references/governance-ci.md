# Governance CI

Rules the agent can ignore are suggestions. This reference makes the critical ones enforceable
without the agent in the room: a **protected-files** check, a **rules-integrity** check, a secrets
scan, and the project's test suite, wired so a merge is blocked until they pass.

Two layers, same intent: a fast local pre-commit for the agent's own work, and a required CI check
for a change to reach the default branch.

## The protected-files pattern

Some files, if changed quietly, change the rules of the game: `RULES.md`, `AGENTS.md`, the workflow
files themselves, and any infra-as-code. The gate's job is not to forbid changing them; it is to
forbid changing them *without a recorded reason*. A change to a protected path must carry an entry
in `DECISIONS.md` in the same change.

```yaml
# .github/workflows/governance-checks.yml
name: governance-checks

on:
  pull_request:
  push:
    branches: [main]

jobs:
  governance-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0            # need history to diff the change

      - name: Protected files changed beside a decision?
        if: github.event_name == 'pull_request'
        run: |
          set -euo pipefail
          base="origin/${{ github.base_ref }}"
          changed="$(git diff --name-only "$base"...HEAD)"
          protected='^(RULES\.md|AGENTS\.md|\.github/workflows/.*)$'
          if echo "$changed" | grep -Eq "$protected"; then
            if ! echo "$changed" | grep -q '^DECISIONS\.md$'; then
              echo "::error::A protected file changed without a DECISIONS.md entry."
              echo "Protected paths: $protected"
              echo "Changed: $changed"
              exit 1
            fi
          fi
          echo "protected-files check: OK"

      - name: Rules integrity (RULES.md present and non-empty)
        run: |
          set -euo pipefail
          test -s RULES.md || { echo "::error::RULES.md missing or empty"; exit 1; }
          echo "rules-integrity check: OK"

      - name: Secrets scan (changed files)
        run: |
          set -euo pipefail
          files="$(git diff --name-only HEAD~1...HEAD 2>/dev/null || git ls-files)"
          pattern='(sk-[A-Za-z0-9]{16,}|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{20,}|glpat-[A-Za-z0-9_-]{20,}|-----BEGIN [A-Z ]*PRIVATE KEY-----)'
          if echo "$files" | while read -r f; do [ -f "$f" ] && grep -EHn "$pattern" "$f"; done | grep -q .; then
            echo "::error::possible secret in the diff"
            exit 1
          fi
          echo "secrets scan: OK"

  project-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Replace with the project's real install/build/test. This mirrors /verify phases 1-4.
      - name: Test suite
        run: |
          set -euo pipefail
          <install command>
          <test command>
```

Make `governance-checks` a **required** status check in branch protection: an agent cannot merge
past it, and neither can a tired human.

## Local pre-commit equivalent

Run the same protected-files and secrets checks before the commit exists, so the agent catches its
own violation instead of CI catching it minutes later.

```bash
#!/usr/bin/env bash
# .git/hooks/pre-commit   (chmod +x). Keep it identical in intent to governance-checks.yml.
set -euo pipefail
changed="$(git diff --cached --name-only)"
if echo "$changed" | grep -Eq '^(RULES\.md|AGENTS\.md|\.github/workflows/.*)$' \
   && ! echo "$changed" | grep -q '^DECISIONS\.md$'; then
  echo "A protected file is staged without a DECISIONS.md entry. Add the decision, or unstage."
  exit 1
fi
# ...same secrets pattern as the workflow...
echo "pre-commit governance check: OK"
```

A hook is a convenience, not a control: the agent can skip `--no-verify` a local hook, which is
exactly why the same check must also be a required CI job.

## Rules for the gate itself

- **The agent enforces the gate; it does not set it.** Which rules are protected, and what the done
  bar is, are the owner's WHAT decisions.
- **The gate is satisfied honestly.** Never weaken, skip, or narrow a check, or edit the workflow to
  force green; surface a wrong check as a question instead (the same rule `/ship-it` applies to its
  stop condition).
- **A red gate stops the session.** Do not mark a step verified while its gated check is failing.
