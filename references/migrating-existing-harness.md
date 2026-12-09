# Upgrading a harness that is already installed

> Procedure for an agent that finds a **v1 harness** (task-scoped levels, typed
> tasks, an agent reviewer, `BACKLOG.md` + `progress/`) or any earlier
> `harness-builder` output, and must move it to the two-stage model **without
> losing history or rewriting git**.

Read this whole file before touching a file. Migration is not a re-scaffold.

---

## 0. What "already installed" means

Detect the current state read-only:

```bash
git status --short
ls .harness/state.json .harness/backlog.json BACKLOG.md activities.json 2>/dev/null
ls .opencode/agent/ .opencode/plugins/ 2>/dev/null
grep -n -- "--for-task\|--dev-build\|--skip-" scripts/harness.mjs .harness/scripts/harness.mjs 2>/dev/null
grep -n -- '"type"\|"verification"\|"breaking"' activities.json 2>/dev/null
grep -n -- "light\|medium\|full" docs/harness/verification.md 2>/dev/null
```

| Marker | Meaning |
| --- | --- |
| `.harness/backlog.json` and `.harness/scripts/` exist | already on the current model; stop and verify |
| `.harness/state.json` exists | two-stage model, older storage; migrate state only |
| `implementation-reviewer.md` exists | v1 with an agent reviewer |
| `--for-task`, `--dev-build` in the engine | v1 CLI |
| `"type"` / `"verification"` / `"breaking"` in `activities.json` | v1 schema |
| `docs/harness/verification.md` describes `light/medium/full` | v1 policy |
| `BACKLOG.md` at the root | markdown backlog; import it once into `backlog.json` |
| `progress/` directory | old session store; its `history.md` is imported, then removed |
| no `docs/planning/` | pre-foundation model |

If the repo is already on the current model, only run the acceptance checks in
section 9 and do not migrate a second time.

---

## 1. Safety rules

1. **Ask before starting.** Show the inventory and the plan.
2. **Branch first**: `git switch -c chore/harness-two-stage` (or the project's naming).
3. **Commit or stash the current work.** Never migrate on top of uncommitted
   changes you do not own.
4. **Back up local state** outside the repo:
   `cp activities.json progress/history.md /tmp/harness-backup-$(date +%s)/`.
5. **Never rewrite git history.** No `reset --hard`, no force push, no
   `rm -rf`.
6. **Never delete the durable record** until it has been imported into
   `.harness/history.json`. Import first, verify with `history get last`, then
   remove the old file in the same commit.
7. **Stop for user approval at three points**: inventory, reconstructed
   foundation, and the `--start-dev` transition.

---

## 2. What is kept, imported, replaced, removed

| Old artifact | Action |
| --- | --- |
| `progress/history.md` | **Import** into `history.json`; then remove |
| `progress/current.md` | **Delete**; live state is `--stage` plus `task list` |
| `progress/explore/` | **Delete**; a spike is a task, a decision is an ADR |
| `BACKLOG.md` | **Import** into `backlog.json`; then remove |
| `activities.json` | **Archive** (local). Do not import typed tasks. Rebuild per story |
| `scripts/harness.mjs`, `harness-lib.mjs`, `harness-lib.spec.mjs`, `build_harness.mjs` | **Move and replace** with the new assets under `.harness/scripts/` |
| `docs/harness/activities.schema.json` | **Move** to `.harness/activities.schema.json` |
| `.opencode/agent/implementation-reviewer.md` | **Delete**; review belongs to the user |
| `.opencode/agent/{main-orchestrator,task-executor}.md` | **Replace** with the new roles |
| `.opencode/plugins/harness-guard.js` | **Replace** with the new guard (CLI-only reads) |
| `AGENTS.md` | **Replace** with the new contract (merge project-specific map rows) |
| `opencode.json` | **Merge** the agent permissions; keep project denies |
| `docs/harness/verification.md` | **Replace**; levels are gone |
| `docs/harness/development.md`, `testing.md` | **Replace**; workflow, tasks and TDD scope changed |
| `docs/harness/architecture.md` | **Split**: product architecture → `docs/planning/architecture.md`; harness architecture stays |
| `docs/harness/structure.md`, `conventions.md`, `CHECKPOINTS.md` | **Merge** the project facts, replace the policy |
| `docs/planning/**` | **Create** from the real system (see section 4) |
| `docs/harness/git-tracking.md`, `.gitignore` | **Update** to the new policy (`/.harness/*` plus re-includes) |
| `package.json` scripts | **Merge** the new harness scripts; drop `harness:task`, `--for-task` aliases |

Do not keep a compatibility layer. Two workflows in one repo is how the old one
survives.

---

## 3. Engine installation

`assets/` below is the **harness-builder skill's** `assets/` directory, not the
target repo's:

```bash
mkdir -p .harness/scripts docs/harness
cp assets/harness.mjs.tmpl            .harness/scripts/harness.mjs
cp assets/harness-lib.mjs.tmpl        .harness/scripts/harness-lib.mjs
cp assets/harness-lib.spec.mjs.tmpl   .harness/scripts/harness-lib.spec.mjs
cp assets/build_harness.mjs.tmpl      .harness/scripts/build_harness.mjs
cp assets/backlog.mjs.tmpl            .harness/scripts/backlog.mjs
cp assets/history.mjs.tmpl            .harness/scripts/history.mjs
cp assets/task.mjs.tmpl               .harness/scripts/task.mjs
cp assets/*.schema.json               .harness/
cp assets/opencode/plugins/harness-guard.js.tmpl .opencode/plugins/harness-guard.js
node .harness/scripts/build_harness.mjs "<project>" "<description>"
```

`build_harness.mjs` creates `state.json`, `backlog.json`, `history.json`,
`tasks.json`, `activities.json`, both views and the planning folders **only if
missing**. It never overwrites an existing file, so run it after the backup and
inspect what it reports.

Then fill `CONFIG` from the detected stack (see `SKILL.md` section 7). Do not
leave the example npm commands if the project is not npm.

Run the pure logic tests before going further:

```bash
node --test .harness/scripts/harness-lib.spec.mjs
```

They must be green in under a second. If they fail, the engine installation is
wrong; stop.

---

## 4. Import the old state, once

This is the only moment the old markdown is read as data. After the import, the
JSON is the source and the markdown is generated.

### 4.1 `BACKLOG.md` → `backlog.json`

For each old story, one call; do not hand-write JSON:

```bash
node .harness/scripts/backlog.mjs add \
  --title "..." --value "..." \
  --acceptance "..." --question "..."
```

Then set the status of the one in-flight story, if any:

```bash
node .harness/scripts/backlog.mjs status US-00N active
```

Rules:

- Keep the old ids when they match `US-NNN`; otherwise let the CLI assign them
  in order and tell the user the mapping.
- Preserve the user's words. Do not rewrite a vague story into a spec.
- Old `done` stories are not imported: they belong to the history import.
- Old `dropped` stories may be imported as `dropped` or skipped; ask.

### 4.2 `progress/history.md` → `history.json`

Replay the durable record as entries, oldest first so the newest ends on top:

```bash
node .harness/scripts/history.mjs note "2026-01-14 — US-003 shipped login (approved by jorge)"
node .harness/scripts/history.mjs note "2026-02-02 — harness migration started"
```

Keep dates and ids in the text; `history search` matches on it. One entry per old
section, not one per line. Then verify:

```bash
node .harness/scripts/history.mjs get last
node .harness/scripts/history.mjs search "shipped"
```

Only after that, delete the old markdown files and `progress/`.

### 4.3 Activities

Do not import typed tasks. Rebuild activities per story, with `storyId`,
`dependsOn` and `touches`. If a large in-flight activity exists, ask the user
whether to finish it under the old harness first or re-plan it as a story.

---

## 5. Reconstruct the foundation (existing codebase)

An existing project has code but no foundation. You must **reverse-engineer**
the planning docs from the real system, not invent them.

Order:

1. **Inventory the code**: entry points, modules, data stores, external calls,
   tests, existing docs.
2. **`docs/planning/overview.md`** — what the product is, who uses it, what is
   out of scope. Ask the user for what the code cannot tell you.
3. **`docs/planning/architecture.md`** — context, containers, layers, data.
   Extract the product parts from the old `docs/harness/architecture.md`;
   do not duplicate the harness section.
4. **`docs/planning/c4/*.puml`** — context, container, component as they exist.
5. **`docs/planning/sequences/*.puml`** — at least the main flow and the most
   fragile flow.
6. **`docs/planning/stack.md`** — what is actually used (read the manifests and
   lockfiles), plus reverse ADRs for decisions already baked into the code.
7. **`docs/planning/structure.md`** — the tree as it is.
8. **`docs/planning/contracts.md`** — APIs, events, schemas, error shapes; use
   the OpenAPI/IDL/proto files if they exist.
9. **`docs/planning/adr/`** — mark reconstructed decisions as
   `Status: accepted` with a note: *"reconstructed from the code on DATE"*. Add
   `NNNN-adopt-two-stage-harness.md` for this migration (template:
   `assets/docs/planning/adr/adopt-two-stage-harness.md.tmpl`).
   Reconstructed ADRs must still state a trigger; if a decision has none, it does
   not need an ADR.

Rules:

- If the code and the old docs disagree, **the code wins** for facts and the user
  wins for intent. Ask.
- Do not "fix" the architecture during reconstruction. Capture it, then create
  stories.
- Every `{{...}}` placeholder must be replaced or turned into an open question.
- Reconstructed diagrams are better than none, but they are not evidence of
  correctness; label the reconstruction date.

---

## 6. Documentation generator and legacy docstring debt

The model requires a generator. Existing code rarely has complete docblocks.

1. Choose the generator for the stack (TypeDoc, Compodoc, MkDocs/Sphinx,
   rustdoc, godoc, Dokka, Doxygen). Wire `CONFIG.gates.docsgen`.
2. Enable the docblock linter rules.
3. If the legacy code fails the rule massively, **do not disable it**. Create a
   baseline:
   - generate the current violations into `docs/harness/docblock-baseline.txt`;
   - configure the docblock check to fail only on **new or changed** symbols
     (changed-file scope, or an ignore list generated from the baseline);
   - add a backlog story to burn the baseline down.
4. Document the baseline in `docs/harness/conventions.md` and in the migration
   ADR. A baseline without an owner is just a disabled rule.

The same policy applies to any gate the legacy code fails (lint, type, format):
baseline + visible debt + a story. Never a silent `--skip`.

---

## 7. Documentation merge

- Move product content from `docs/harness/architecture.md` and
  `docs/harness/structure.md` into `docs/planning/`.
- Keep `docs/harness/` about the harness itself.
- Replace `verification.md` completely: levels and `--for-task` no longer exist.
- Rewrite `development.md`: stages, story loop, tasks, documentation step.
- Rewrite `testing.md`: story-scoped TDD.
- Update `CHECKPOINTS.md` to C1–C6 (stage, registry, protocol, docs, verification,
  closure).
- Update `conventions.md`: docstrings are the documentation source; ADRs only
  with a trigger.
- Update `git-tracking.md` and `.gitignore`:
  track `.harness/backlog.json`, `.harness/history.json`, `.harness/state.json`,
  the schemas, `.harness/scripts/**`, `docs/planning/**`, `docs/harness/**`
  (including both generated views), agents and plugin; ignore
  `.harness/activities.json`, `tasks.json`, the schedule, claims, approvals and
  generated API docs.

---

## 8. Stage strategy for an existing codebase

The new state starts in `planning` even though code exists. That is deliberate:
the foundation must be written before the harness lets you build.

1. Complete sections 3–7 while still in planning. Those paths are allowed.
2. Run `{{HARNESS_CMD}} --planning` until green.
3. Show the user the reconstructed foundation and the migration ADR.
4. Only with an explicit yes:

```bash
{{HARNESS_CMD}} --start-dev --user-approved --by <name>
```

5. Run `{{HARNESS_CMD}} --stage` and confirm `development`.

Do not hand-edit `.harness/state.json` to skip planning. If the foundation cannot
be reconstructed, that is a finding: record it in the ADR and ask the user.

---

## 9. In-flight work and the migration entry

- **Old activity `in_progress`**: finish it with the old harness before the
  migration, or stop it and re-plan it as a story. Do not convert it.
- **Old `done` activities**: history. They are not migrated as activities; they
  were imported as history notes.
- **Old reviewer tasks**: delete them with the role. Review is now the user.
- **Uncommitted code changes**: commit or stash them before the migration; the
  plugin and the gates assume a clean baseline.

Record the migration with the CLI, not by editing files:

```bash
node .harness/scripts/history.mjs note "Harness migration — two-stage model: engine moved to .harness/scripts, backlog/history imported, foundation reconstructed from code; ADR docs/planning/adr/NNNN-adopt-two-stage-harness.md; approved by <name>"
```

---

## 10. Acceptance after migration

Run in order, in the real repo:

- [ ] `node --test .harness/scripts/harness-lib.spec.mjs` — green, < 1 s.
- [ ] `{{HARNESS_CMD}} --stage` — prints `planning`.
- [ ] `AGENTS.md` is under 16 KB.
- [ ] `{{HARNESS_CMD}} --planning` — green with the reconstructed foundation.
- [ ] `backlog list` — the imported stories, one line each.
- [ ] `history get last` — the migration entry.
- [ ] `backlog render --check` and `history render --check` — green.
- [ ] `{{HARNESS_CMD}} --activity ACT-01` — exits `[BLOCKED]` (still planning).
- [ ] `{{HARNESS_CMD}} --start-dev` without approval — fails.
- [ ] `{{HARNESS_CMD}} --start-dev --user-approved --by <name>` — succeeds.
- [ ] `{{HARNESS_CMD}} --schedule` on the first story — real batches.
- [ ] `{{HARNESS_CMD}} --claim` on an out-of-batch activity — fails.
- [ ] `backlog save` without approval — fails.
- [ ] Plugin: editing a source file while in planning (test on a branch) —
      rejected. Verify by calling the hook in a fixture, not by breaking the repo.
- [ ] Plugin: editing state during a batch — rejected.
- [ ] Plugin: reading `.harness/backlog.json` — rejected.
- [ ] Plugin: loads in OpenCode 2.x — no `failed to load plugin` for
      `.opencode/plugins/harness-guard.js` in
      `~/.local/share/opencode/log/opencode.log`; a V1 entrypoint fails here and
      leaves the guard inactive.
- [ ] `{{HARNESS_CMD}} --story US-xxx` without approval — exit `3`.
- [ ] `{{HARNESS_CMD}} --approve-story US-xxx --by <name>` then `--story` — green.
- [ ] `git check-ignore -v .harness/activities.json .harness/tasks.json` — ignored.
- [ ] `git check-ignore -v .harness/backlog.json .harness/scripts/harness.mjs` —
      not ignored.
- [ ] Old reviewer role, `BACKLOG.md`, `progress/` and `--for-task` references —
      gone from the repo.

If any box fails, fix it before declaring the migration done. A half-migrated
harness is worse than the old one.

---

## 11. Rollback

- The migration lives on its own branch and one or more commits. Go back with
  `git switch <old-branch>`; never `reset --hard`.
- The plugin is a single file: removing `.opencode/plugins/harness-guard.js`
  disables the mechanical guard, but the new engine still expects the new state.
  Do not do this as a "fix"; revert the branch.
- If the planning reconstruction is rejected by the user, keep the branch and ask
  for the missing decisions. Do not enter development with a placeholder
  foundation.

---

## 12. Copy-paste instruction for the user

```text
Use the harness-builder skill to UPGRADE the harness that is already installed
in this repository to the two-stage model.

Read references/migrating-existing-harness.md first and follow it phase by
phase. Do not re-scaffold, do not import the old history by hand, do not rewrite
git history, and do not disable gates to make the migration pass.

Import BACKLOG.md into .harness/backlog.json with `backlog add` and
progress/history.md into .harness/history.json with `history note`, then delete
the old markdown files. From then on, never read the JSON directly: use
`backlog list|get` and `history get|search`.

Stop and ask me at three points:
1. after the inventory (what exists, what will be replaced);
2. after reconstructing docs/planning/** and the migration ADR;
3. before running --start-dev.

If an old activity is in progress, ask me whether to finish it first or re-plan
it as a story. Legacy docstring/lint debt must become a baseline plus a backlog
story, never a silent skip.
```
