# Harness Builder

A reusable agent skill for adding a **two-stage verification harness** to a
repository:

- **PLANNING** — foundation docs, C4/PlantUML, stack and ADRs, contracts, and a
  coarse backlog of user stories. No code, no tests. One-way.
- **DEVELOPMENT** — one story at a time, derived into activities and tasks,
  scheduled into parallel batches by dependency and write scope,
  documentation-first per activity, story-scoped TDD, and **user approval**
  instead of an agent reviewer.

It ships the engine, the agent contract (`AGENTS.md`, roles, plugin), the JSON
schemas and the foundation templates.

## What it does

- Records the stage in `.harness/state.json` and refuses to mix stages.
- Keeps the backlog in `.harness/backlog.json` behind a CLI: `backlog list`
  prints ids and titles, `backlog get` prints one story. The agent never loads
  the file.
- Keeps history in `.harness/history.json`, newest first: `history get last`,
  `history get 2`, `history search "text"`. `backlog save` archives a story and
  removes it from the backlog.
- Supports work that is not a story: `task add|start|done`, local and never
  archived.
- Generates `docs/harness/backlog.md` and `history.md` from the JSON, and fails
  when they drift.
- Schedules batches from `dependsOn` + `touches`; independent activities run in
  parallel, conflicting ones serialize.
- Blocks source edits in planning, out-of-scope edits during a batch, and direct
  reads of the state JSON (`.opencode/plugins/harness-guard.js`).
- Requires a documentation generator and runs it at activity/story close.
- Keeps ADRs for architecture decisions only: a trigger is mandatory.
- Makes the user approve the plan and the finished story; `--story` exits `3`
  until then.
- Keeps the startup context small: `AGENTS.md` is under 16 KB (≈4k tokens) and a
  gate enforces it.

## Commands

```bash
node .harness/scripts/harness.mjs --stage
node .harness/scripts/harness.mjs --planning
node .harness/scripts/harness.mjs --start-dev --user-approved --by <name>
node .harness/scripts/harness.mjs --schedule
node .harness/scripts/harness.mjs --claim ACT-01
node .harness/scripts/harness.mjs --activity ACT-01
node .harness/scripts/harness.mjs --story US-001
node .harness/scripts/harness.mjs --approve-story US-001 --by <name>
node .harness/scripts/harness.mjs --fast

node .harness/scripts/backlog.mjs list
node .harness/scripts/backlog.mjs get US-001
node .harness/scripts/backlog.mjs add --title "Log in" --value "access the product"
node .harness/scripts/backlog.mjs status US-001 active
node .harness/scripts/backlog.mjs save US-001 --summary "shipped"

node .harness/scripts/history.mjs get last
node .harness/scripts/history.mjs search "login"

node .harness/scripts/task.mjs add "Bump the linter"
```

## Quick start

Copy the skill to `~/.agents/skills/harness-builder`, then ask the agent:

> Use the `harness-builder` skill to add a two-stage harness to this repo.
> Detect the stack and the documentation generator, adapt the harness scripts
> and gate commands to that stack, scaffold the foundation and the agent
> contract, and prove the protocol with a fixture.

Minimum checks after scaffolding:

```bash
node --test .harness/scripts/harness-lib.spec.mjs
node .harness/scripts/harness.mjs --explain
node .harness/scripts/harness.mjs --stage
```

**Good fit:** a project with at least three meaningful gates and work that
benefits from parallel activities. **Not a fit:** a three-file script with one
test command.

## Stages at a glance

| Stage | Produces | Blocked |
| --- | --- | --- |
| `planning` | `docs/planning/**`, backlog stories, ADRs, C4, sequences | code, tests, build, dev commands |
| `development` | code, tests, docstrings, generated docs, new ADRs | returning to planning |

## Git

Track source, tests, `.harness/backlog.json`, `.harness/history.json`,
`.harness/state.json`, the schemas, `.harness/scripts/**`, `docs/planning/**`,
`docs/harness/**` (including both generated views), `AGENTS.md`, roles, plugin
and one lockfile. Ignore dependencies, build output, generated API docs, caches,
secrets, `.harness/activities.json`, `.harness/tasks.json`, the schedule, claims
and approvals. Full policy in `assets/GIT_TRACKING.md`.

## Learn more

- `SKILL.md` — methodology, gates, scheduling and anti-patterns.
- `references/migrating-existing-harness.md` — upgrade an installed v1 harness
  without losing history, including importing `BACKLOG.md` into `backlog.json`.
- `references/lessons.md` — the design lessons behind it.
