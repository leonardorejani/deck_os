# Safe merge: origem, tabela de estados e portões

Texto movido de `.claude/rules/07-safe-merge.md`, sem alteração. Abrir ao investigar um merge bloqueado (`UNSTABLE`, `BLOCKED`, `BEHIND`, `DIRTY`) ou ao decidir quem dispara o merge de um PR.

Operational invariant of Deck. Loaded in every session that runs
`gh pr merge`. Origin: a recurring incident where an agent merged a PR with a
failing check because it trusted `mergeable` without checking `mergeStateStatus`.
Classified as serious.

## Founding principle

**Merge a PR ONLY when `mergeStateStatus === "CLEAN"`.** `mergeable ===
"MERGEABLE"` alone is INSUFFICIENT — they report different concepts.

| Field | Meaning | Sufficient? |
|---|---|---|
| `mergeable: MERGEABLE` | No file conflict | ❌ NO |
| `mergeStateStatus: CLEAN` | All checks passed, zero visible failure | ✅ YES |
| `UNSTABLE` | Mergeable but a check is visibly failing | ❌ |
| `BLOCKED` | Branch protection / missing approval | ❌ |
| `BEHIND` | Rebase needed | ❌ |
| `DIRTY` | Active conflict | ❌ |

## Double gate (who decides the merge)

### Gate 1 — executor (local Claude Code session)

Investigates, implements, opens the PR. Local smoke green before the push.

### Gate 2 — reviewer (Claude AI review in the GitHub Action)

Posts an informational verdict: status + layers + findings + caveats +
recommendation. **Branch protection does not block the merge — the verdict is
input, not authorization.**
