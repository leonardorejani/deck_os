# Workstreams: estrutura, convenções e ciclo de vida

Texto movido de `.claude/rules/06-parallel-workstreams.md`, sem alteração. Abrir ao criar ou conduzir um workstream em `.planning/workstreams/`.

## Structure

```
.planning/workstreams/
├── workstream-<id>-<short-title>/
│   ├── 00-investigation.md       (P1 → P5, empirical findings)
│   ├── 01-plano.md              (layers to touch, order, decisions)
│   ├── 02-execucao.md           (while-implementing checklist)
│   ├── 03-auditoria.md          (post-merge: what we learned)
│   └── artefatos/               (cURL responses, screenshots, SQL queries)
└── README.md                    (index of active workstreams)
```

## Conventions

- **ID:** `<letter>.<number>` — `f1`, `f2.1`, `f2.2`, `z1`. The letter groups a theme, the number disambiguates.
- **Short title:** kebab-case, 3-5 words. E.g. `workstream-f1-cache-invalidation`.
- **Parallel workstreams (W) vs sequential (numeric):** optional convention, follow your instinct for what makes sense.

## Lifecycle

1. **Investigation** (`00-investigation.md`) — gather empirical data. cURL, SQL,
   logs. Hypotheses confirmed/refuted.
2. **Plan** (`01-plano.md`) — layers to touch (reference to 02-pipeline-equalization.md),
   order, risks, smoke tests.
3. **Execution** (`02-execucao.md`) — checklist while implementing. Mark what's
   done, what's pending, on-the-fly decisions.
4. **Audit** (`03-auditoria.md`) — post-merge. What worked, what
   didn't. Lessons.
5. **Cataloging** — the audit becomes `docs/lessons/L-XXX-*.md` and/or
   `docs/reference-cases/`. The workstream is archived as history, not
   deleted (institutional memory).
