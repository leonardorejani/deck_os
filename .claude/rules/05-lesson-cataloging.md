# Lesson Cataloging

Every lesson becomes a versioned artifact **immediately after the fix is merged**. It does not pile up as "I'll catalog it later" — more than 1 day goes by and it's lost.

Modelos de lição (`L-XXX`) e de caso de referência: `.claude/references/catalogacao-modelos.md` (abrir ao criar o arquivo em `docs/lessons/` ou `docs/reference-cases/`).

## Where to catalog

| Type of learning | Destination |
|---|---|
| Specific bug with an identified cause | `docs/lessons/L-XXX-title.md` |
| Change across 3+ layers with an architectural decision | `docs/reference-cases/YYYY-MM-DD-title.md` |
| New convention to apply from now on | `.claude/rules/NN-title.md` (new rule OR edit an existing rule) |
| External API change (payment gateway, CRM, provider, etc.) | `docs/api/<service>.md` |
| Relevant deploy/migration | `docs/deploys/historico.md` (append) |
| Project chronology | `build-log.md` (append) |

A lição registra o sintoma (P1), a investigação P1 a P5, a causa raiz (e por que era fácil esquecer), o conserto, a prevenção daqui para frente e quando ela se aplica.

## Core principle

Uncataloged lesson = lost lesson. The next dev (or you yourself 3 months from
now) will repeat the same bug because the learning died in the context of
one loose conversation.

## Anti-pattern

❌ "I'll write it down later" — you won't
❌ Cataloging only the **fix** without **why the bug happened** — loses value
❌ Generic lesson ("validate input") — specific or nothing
❌ Duplicate lesson — before creating one, grep `docs/lessons/` for whether it already exists
