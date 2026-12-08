# Prova empírica: tripé, lista do que conta e catalogação

Texto movido de `.claude/rules/08-empirical-proof.md`, sem alteração. Abrir ao montar a seção `## EMPIRICAL VALIDATION` de um PR ou ao discutir se algo conta como prova.

## Why

It's the 3rd leg of the Deck empirical tripod:

| Leg | Guards | When | Where |
|-----|--------|------|-------|
| Analysis before execution | INPUT (read what exists before touching it) | before touching | SKILL Phase 0 / `02-pipeline-equalization.md` |
| Epistemic Hierarchy (P1>P5) | VERDICT (reported symptom > inference) | at conclusion | `03-epistemic-hierarchy.md` |
| **Empirical Proof Before Merge** | **RESULT (prove it runs)** | **before merge** | this rule |

Without empirical proof, "it works" is a hypothesis (P4/P5 — code/inference). A
production bug is expensive; proving it beforehand takes minutes. The hierarchy
(`03`) says inference doesn't refute a symptom; EPP closes the loop by requiring
that the "fixed it" claim come from P1/P2/P3 (tested symptom, log, real state),
not P4/P5.

## What counts as proof (P1/P2/P3)

- **Real command output** against real data: the CLI/app running and the return pasted in.
- **Service/platform log** showing the behavior (the log line that proves it).
- **Database query** (read-only) showing the real state before/after.
- **Scenario test** that reproduces the original bug + proves the fix.
- **E2E smoke** of the change running in a real environment (staging/preview/prod/a real local one).
- **Screenshot/recording** when the effect is visual and there's no equivalent log.

## Catalysis

When EPP catches a "works in my head" that would have become a bug, catalyze it
in `docs/lessons/L-XXX-*.md` + an entry in `REVIEW.md §2.X`. The proof — not
reading the code — is what gives confidence to merge.

## Refs

- `REVIEW.md` §2.X (canonical principle) + §3.1 (critical merge criterion).
- `CLAUDE.md` — "Empirical proof before merge (summary)" section.
- Tripod: `03-epistemic-hierarchy.md` (verdict) + analysis before execution (input).
