# PR Flow

Every merge into `main` goes through a PR. No exceptions, even for a typo.

Template do PR (campos a preencher) e critérios de `request-changes` da auto-revisão: `.claude/references/pr-revisao-e-template.md` (abrir ao preencher a descrição do PR).

## Before opening the PR

1. **Branch:** `feat/<description>`, `fix/<description>`, `refactor/<description>`, `docs/<description>`, `chore/<description>`
2. **Commits:** Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`). Author `Leonardo Rejani`. NEVER mention AI.
3. **Type check / build:** run the check for the touched stack (e.g. `tsc --noEmit`, `deno check`, `go build`, `pytest --collect-only`). Green before push.
4. **Validators:** run locally via `scripts/validators/run-all.sh`. They block if they fail.
5. **Equalization:** check `.claude/rules/02-pipeline-equalization.md` — were all the required layers touched?
6. **Smoke test:** if you changed the behavior of a critical feature, simulate the end-to-end flow with realistic data before opening the PR.

`.github/PULL_REQUEST_TEMPLATE.md` is mandatory: fill in every field.

## Review

Auto-review runs via `pr-auto-review.yml`. Human approval is the maintainer via CODEOWNERS. Merge follows `.claude/rules/07-safe-merge.md` (double gate + `mergeStateStatus CLEAN`).

## Merge

- Squash merge (clean history line on `main`)
- The squash message follows Conventional Commits
- Branch deleted after merge
- Tag if it's a release: `v0.X.Y` (semver)

## Post-merge — cataloging

1. If the PR touched 3+ layers, create `docs/reference-cases/YYYY-MM-DD-title.md`
2. If the PR fixed a bug, add an entry in `docs/lessons/L-XXX-title.md`
3. If the PR established a new convention, turn it into a rule in `.claude/rules/` (and add a pointer in `CLAUDE.md`)
4. Append to `build-log.md` (chronological line)

## Anti-pattern

❌ Direct merge without a PR (even the maintainer)
❌ `--no-verify` to skip a hook that failed
❌ Squash merge without editing the message (keeps the branch's bad commits)
❌ Closing a PR without cataloging the lesson
