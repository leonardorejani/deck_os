# Hierarquia epistêmica: exemplos e depuração

Texto movido de `.claude/rules/03-epistemic-hierarchy.md`, sem alteração. Abrir ao investigar um bug reportado ou quando o código parecer contradizer o que o Leonardo viu.

## Practical examples

### ❌ WRONG — P5 refutes P1
> Maintainer: "the Save button doesn't respond when the form has 2 or more attachments"
> Me (P5): "I looked at the submit handler and it handles attachments, so it can't happen"

P1 wins. Find out **why** the handler failed in this case. Hypotheses: payload limit, race with the upload, validation that blocks silently, state not propagated, etc.

### ✅ RIGHT — descending investigation
P1 (maintainer saw it) → P2 (server logs at the moment of the click) → P3 (record persisted in the DB) → P4 (handler line that produced it) → fix.

### ❌ WRONG — assuming P3 when P2 shows something else
DB says `status=processed`, logs show the previous job threw an exception and the status should have become `failed`. P2 > P3 — the DB is stale, the logs are authoritative.

## Applying it to debugging

When a bug is reported:
- Ask **what the maintainer saw** (P1) before diving into the code
- Reproduce with logs (P2)
- Check the database state before and after (P3)
- Locate the line in the code (P4)

Jumping to P5 ("I looked at the code and it looks OK") is like concluding a patient is healthy without examining them, just reading the chart.
