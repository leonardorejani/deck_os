# Empirical Proof Before Merge (EPP)

Every **functional** change (code that alters runtime behavior) MUST carry
**empirical proof that it works** against a real environment, captured in the PR
**before merge**. "The code is correct" (reading it, the logic, a green
type-check) is NOT proof that it works.

O tripé empírico, a lista completa do que conta como prova e a catalogação: `.claude/references/prova-empirica-detalhes.md` (abrir ao montar a seção de prova do PR).

## What counts as proof (P1/P2/P3)

Real command output against real data, a service log line that shows the behavior, a read-only database query showing the state before and after, a scenario test that reproduces the original bug and proves the fix, an E2E smoke in a real environment (staging, preview, prod or a real local one), or a screenshot or recording when the effect is visual.

What does NOT count: "the code looks correct", "the logic is right", "should
work", "the type-check passed", "the build compiled" (compiling != working).

## What's exempt (non-functional)

Docs, refactors with no behavior change, style/formatting, tooling scripts,
`.github/workflows`, config without logic, purely declarative migrations. There's
no runtime behavior to prove.

## Required PR section

A functional PR MUST have `## EMPIRICAL VALIDATION (real environment)` with:

- **what** you tested (command/flow);
- **environment** (staging/preview/prod/a local one actually running);
- **real output pasted in** — not made up, not "I'll test it later";
- **profiles/roles** tested when behavior varies by actor.

## Gate

- `scripts/validators/validate-empirical-proof.ts` — HARD (exit=1) in CI when the
  diff touches functional code and the PR body lacks the section with concrete
  evidence.
- Lefthook `pre-push` — REMINDER (the PR doesn't exist yet, so it only warns).
- Legitimate bypass (rare): `# empirical-proof: ignore <reason>` in the PR body +
  reviewer sign-off (e.g. a mechanical change with no observable behavior).

## Anti-patterns this rule blocks

- ❌ "Implemented X, the code is correct." (without running it)
- ❌ "Type-check green, build passed." (compiling != working)
- ❌ "I'll test it after the merge." (after the merge is too late)
- ❌ EMPIRICAL VALIDATION section with an empty placeholder or a future promise
- ✅ "Ran `<command>` in `<environment>` → `<output pasted in>`. The bug scenario
  no longer reproduces (before: `<X>`, now: `<Y>`)."
