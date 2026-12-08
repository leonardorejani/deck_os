# Pipeline equalization: sequências por tipo de mudança

Texto movido de `.claude/rules/02-pipeline-equalization.md`, sem alteração. Abrir ao adicionar entidade nova ou mudar fluxo crítico.

## Required sequences by change type

### Add a new entity
1. Types/schemas (C1)
2. Migration (C2)
3. Repository/storage (C3)
4. Service (C4)
5. API/handler (C5/C6)
6. UI (C7-C9)
7. E2E smoke test

### Change a critical flow
1. Map all touched layers BEFORE coding
2. Each layer has an isolated test
3. Smoke test the full flow

## Anti-pattern: partial merge

❌ "I only touched the API, forgot to update the UI" → contract breaks in production
❌ "I changed the type, forgot to migrate the DB" → hydration error

**Before opening a PR:** mental checklist "did I touch C1-CN where needed? did I verify coherence?".
