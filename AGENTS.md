# Working in rag-fresh

Use the smallest context and change that can prove the requested outcome.
User instructions take precedence over repository workflow defaults.

## Start and locate

1. Resolve the checkout with `git rev-parse --show-toplevel`; inspect HEAD and
   `git status --short`. Preserve unrelated changes.
2. Identify the outcome, affected area, and existing GitHub issue when supplied.
3. Read the nearest scoped instructions below. Load other documents only for a concrete gap.

## Fact owners

| Need | Read |
| --- | --- |
| Product goal, accepted scope, terms | [PROJECT.md](PROJECT.md) |
| Setup and entry points | [README.md](README.md) |
| Module ownership, flows, import boundaries | [Structure](docs/architecture/STRUCTURE.md) |
| Environment and local development setup | [Local Development](docs/LOCAL-DEVELOPMENT.md) |
| Test commands and lane coverage | [Tests](tests/README.md) |
| Deployment and recovery | [DOCKER.md](DOCKER.md), [runbooks](docs/runbooks/README.md) |
| Other maintained documentation | [Documentation hub](docs/README.md) |

Keep one owner per durable fact and link to it. Update that owner when a change makes it false.
Keep progress, investigation logs, and test-run evidence in the issue/PR. Proposed designs
remain proposals until an accepted, bounded change implements them.

## Work routes

- **Failure:** reproduce, then change the responsible layer.
  Separate baseline failures, environment faults, and regressions.
- **Library/API:** verify the installed version and use Context7 or official versioned docs.
- **Docs/rules:** use doc-gardening; use writing-for-agents for instruction changes.
  Record documentation/rule impact and preserve authority and gates explicitly.
- **Review:** record target and base; inspect `git diff` and `git diff --cached` for WIP,
  or `git diff <base>...<head>` for commits. Exclude unrelated work.

## Change and deliver

- `herdr-agents` runs follow `herdr-agents`: task worktrees live under `/home/aroslav/dev/wt/rag-fresh/<task-id>`,
  branches start from fresh `origin/dev`, and PR review routes and merges into `origin/dev` go through
  `merge.sh`.
- For standalone work, use one branch and one worktree per mutating task from fresh `origin/dev`
  (check `git worktree list --porcelain` first; never reuse unknown dirty state).
- Commit, push, and merge only within authorization. Run required checks, deliver without rewriting
  shared history (`origin/dev`), and never bypass hooks or checks.
- Diagnose failed gates or a moved remote before delivery. Do not weaken a check to make
  the current change pass. Report unresolved blockers with the exact command and evidence.

## Local quality contract

`make dev-setup` installs commit and push hooks. Start with a focused test.

| Change | Required scope checks |
| --- | --- |
| Core/runtime | `make test-core` first |
| Adapter or service | `make test-core`, then `make test`, plus scoped checks |
| Test contracts | `make test-contract` |
| Docs/instructions | Links/paths, affected tests, changed rule review, `git diff --check` |

The delivery gate is `make candidate-check`: frozen environment, lint/types, formatting,
deterministic tests, and contracts. `make test-full` is the manual major-candidate/full-suite
gate. GitHub runs the approved deterministic Candidate Gate plus static/security checks.
The full local gate remains required; hosted coverage is narrower. Follow
[branch protection](docs/runbooks/BRANCH-PROTECTION.md) and never bypass required checks.
The setup and test guides own platform commands and prerequisites.

## Scoped instructions

- [telegram_bot/AGENTS.override.md](telegram_bot/AGENTS.override.md)
- [src/ingestion/unified/AGENTS.override.md](src/ingestion/unified/AGENTS.override.md)
- [scripts/AGENTS.override.md](scripts/AGENTS.override.md)
- [services/AGENTS.override.md](services/AGENTS.override.md)
- [services/bge-m3-api/AGENTS.override.md](services/bge-m3-api/AGENTS.override.md)
