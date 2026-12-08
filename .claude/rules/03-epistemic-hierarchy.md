# Epistemic Hierarchy P1–P5

When two sources contradict, the highest one wins. Classic inversion: **code (P5) never refutes a symptom reported by the maintainer (P1)**. If they contradict, the code is wrong.

Exemplos certos e errados e o roteiro de depuração: `.claude/references/hierarquia-epistemica-exemplos.md` (abrir ao investigar um bug reportado).

## Hierarchy

| Level | Source | When it wins |
|---|---|---|
| **P1** | Symptom reported by the maintainer or user (screenshot, pasted log, transcript, direct description of what they saw) | Above everything. If they saw it happen, it happened. |
| **P2** | Production logs (server/platform logs, execution history, external service dashboard) | Above P3-P5. Logs are the reality of the running system. |
| **P3** | Database state (current snapshot of the relevant tables) | Truth of the current snapshot. Above P4-P5. |
| **P4** | Source code | What **should** happen. Can be wrong. |
| **P5** | Audit via parser/static analysis / abstract reading of the code | Inference about the code. Weaker than P4 (which is the real code). |

## Applying it to code

Before claiming "this can't happen because code X does Y":
1. Check whether the maintainer tested it (P1) and what they saw
2. Check the logs (P2)
3. Check the database (P3)
4. Only **then** appeal to the code (P4)
5. Never appeal to abstract inference (P5) without corroboration

## Applying it to debugging

When a bug is reported, ask **what the maintainer saw** (P1) before diving into the code, then logs (P2), database state before and after (P3), and only then the line of code (P4). Jumping to P5 ("I looked at the code and it looks OK") is never enough.
