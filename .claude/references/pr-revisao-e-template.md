# PR: template e critérios da auto-revisão

Texto movido de `.claude/rules/04-pr-flow.md`, sem alteração. Abrir ao preencher a descrição de um PR ou ao interpretar o veredito da auto-revisão.

## PR template

`.github/PULL_REQUEST_TEMPLATE.md` is mandatory. Always fill in:

- **Touched layers** (list of layers from `02-pipeline-equalization.md`)
- **Smoke test run** (which one, result)
- **Breaks contract with a neighboring module?** (layers that need to produce the same result)
- **Catalog a lesson?** (reference to the `docs/lessons/L-XXX-*.md` created)

## Review

- **Auto-review** runs via the GitHub Action `pr-auto-review.yml` (heuristic + Claude Code review of the diff)
- **Human approval:** the maintainer via CODEOWNERS. Merge follows `.claude/rules/07-safe-merge.md` (double gate + `mergeStateStatus CLEAN`)
- Auto-review can flag `request-changes` if it detects:
  - Behavior change without a corresponding test
  - Invariant violation (`.claude/rules/01-invariants.md`)
  - Critical business rule changed without updating the canonical doc
  - New contract (tool/endpoint/schema) without a complete definition
  - A layer touching a neighboring module without ratifying it at the neighbor's callsite
