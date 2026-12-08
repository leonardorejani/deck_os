# Parallel Workstreams

For work with extensive investigation, planning, and implementation that **does not
fit in a single sequential PR**, use an isolated workstream in `.planning/workstreams/`.

Estrutura de pastas, convenção de ID e ciclo de vida (investigação, plano, execução, auditoria, catalogação): `.claude/references/workstreams-estrutura.md` (abrir ao criar ou conduzir um workstream).

## When to create a workstream

- cURL/empirical investigation that will produce a plan (not a direct PR)
- A change that touches 4+ layers and needs per-layer decisions documented before coding
- A post-bug audit to understand the real state of the system
- A large refactor broken into 3+ sequential PRs

For a small change (1-2 files), **don't create a workstream** — go straight to the PR.

## Workstreams are not git branches

A workstream is a **namespace for thinking and planning**. Don't confuse it with a branch.
- 1 workstream can produce 3 sequential branches/PRs
- 5 workstreams can be open at the same time without conflict (they are parallel trains of thought)
- Git branches are created in the 02-execucao phase when coding starts

## Anti-pattern

❌ A workstream without the 00-investigation phase (jumps straight to the plan with no empirical data)
❌ A workstream without the 03-auditoria phase (forgot to catalog the lessons)
❌ An "infinite" workstream that never closes — close it or split it into sub-workstreams
❌ A workstream for a trivial change — more overhead than value
