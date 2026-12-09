# Git tracking contract

> What belongs in git and what stays local. This is part of the harness contract:
> a clean repository is a gate, not a preference.

Read this before creating `.gitignore`. Start from `assets/gitignore.tmpl` and use
`assets/ignores.txt` for formatter/linter/structure walks.

## Track

| Path / kind | Why |
| --- | --- |
| `.harness/backlog.json` | The stories; product memory, and the source of `backlog.md` |
| `.harness/history.json` | Durable record, newest first; the source of `history.md` |
| `.harness/state.json` | The stage is a project decision, shared by every clone |
| `.harness/*.schema.json` | The JSON contracts (`backlog`, `history`, `tasks`, `activities`) |
| `.harness/scripts/**` | The executable harness: engine, lib, spec, bootstrap and the three CLIs |
| `docs/harness/backlog.md`, `docs/harness/history.md` | Generated views, committed so the record travels with the repo |
| `docs/planning/**` | Overview, architecture, stack, contracts, C4, sequences, ADRs |
| `docs/harness/**` | How verification works |
| `AGENTS.md` | The agent entry point (≤16 KB, enforced) |
| `.opencode/agent/*.md` | Orchestrator and executor roles |
| `.opencode/plugins/harness-guard.js` | Protocol enforcement |
| `opencode.json` (if used) | Shared safety and permission config |
| Source code and tests | The product |
| Package manifests and **one** lockfile | Reproducible installs |
| Formatter/linter/type/test config | The gates depend on them |
| `.gitignore`, `.prettierignore`, `.eslintignore` | The ignore policy |
| `.env.example` (no secrets) | Documents required configuration |

## Do not track (local only)

| Path / kind | Why |
| --- | --- |
| `.harness/activities.json` | Execution state of one story; regenerated per story and prone to conflicts |
| `.harness/tasks.json` | Ad-hoc work list; local by design and never archived |
| `.harness/schedule.json` | Computed on every `--schedule` |
| `.harness/claims/**` | Live executor claims |
| `.harness/approvals.json` | Local approval cache; the durable proof is the history entry |
| `.harness/last-story.json` | Session marker |
| Generated API documentation (`docs/api/`, `docs/site/`, `site/`, `_build/`) | Build output; regenerate it |
| `node_modules/`, `.pnpm-store/`, `.venv/`, `vendor/` | Reproducible from the lockfile |
| `dist/`, `build/`, `out/`, `target/`, `bin/`, `obj/` | Generated build output |
| Framework/test caches | Regenerable |
| `*.log`, `*.tmp`, `.DS_Store` | Local noise |
| `.env`, `.env.*` (except `.env.example`), keys, credentials, service-account JSON | Secrets never enter git |
| Project-local state | Runtime state; add the project's own path |

## Data is tracked, execution is not

`backlog.json` and `history.json` change slowly and are the project's memory, so
they are tracked. `activities.json`, `tasks.json`, the schedule, claims and
approvals change constantly and belong to one working session, so they stay
local. `.harness/state.json` is tracked because `planning → development` is a
decision the whole project shares.

The ignore rule ignores `.harness/*` and re-includes the tracked paths
explicitly. Re-including a file inside an ignored directory does not work if the
directory itself is excluded, so the pattern is `/.harness/*`, never `/.harness/`.

## Verify the policy

```bash
git status --short
git status --ignored --short | head -40
git check-ignore -v .harness/activities.json .harness/schedule.json .harness/tasks.json
git check-ignore -v .harness/backlog.json .harness/scripts/harness.mjs
git ls-files .harness/ docs/planning/ docs/harness/
```

Expected: `backlog.json`, `history.json`, `state.json`, the schemas, `.harness/scripts/**`
and both generated views are tracked; activities, tasks, schedule, claims and
approvals are ignored; no secrets in `git status`.

## Rules

1. Never commit a secret, token, private key or credential file.
2. Never commit generated API documentation or build output.
3. Commit one lockfile; do not commit multiple package-manager locks.
4. `history.json` is append-only: entries are never rewritten or deleted.
5. A story closes only through `backlog save`, after the user's approval.
6. Never hand-edit `docs/harness/backlog.md` or `history.md`: regenerate them.
7. If the tracking policy changes, update this file and `.gitignore` together.
