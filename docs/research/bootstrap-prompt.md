# Gantry — bootstrap prompt

Self-contained prompt for starting Gantry implementation in a **fresh repo**. Paste the content between the `---` lines into a new Claude Code (or equivalent) session at the root of the newly-created `gantry` repository.

## Setup for the human

Before pasting the prompt:

1. Create a new empty directory for Gantry, adjacent to trailhead.
2. Copy the contents of `docs/research/gantry/` from the trailhead repo into `docs/` at the root of the new Gantry repo.
3. Verify the new repo has `README.md`, `architecture.md`, `specification.md`, and this file under `docs/`.
4. `cd` into the new repo. Do not initialize any scaffolding yet — the agent will do that.
5. Paste the prompt below into a fresh session.

## Prompt

---

You are starting implementation of **Gantry**, a model-agnostic, local-first, home-grown harness for running LLM-driven coding tasks on TS/Node web-app repos.

Before doing anything else, read these docs in this order and confirm back to me in five bullet points what you understand the project to be:

1. `docs/README.md` — scope, principles, decisions, v0.1 scope.
2. `docs/architecture.md` — abstractions, package layout, orchestrator loop.
3. `docs/specification.md` — types, config schema, CLI surface.
4. `docs/2026-04-17-agentic-coding-landscape.md` - the current agentic landscape.

Non-negotiable principles (from `docs/README.md`):

- **Home-grown orchestration.** No Mastra / LangGraph / agent-framework dependency in `core/` or `roles/`. Provider packages may internally use official SDKs (e.g. Claude Agent SDK as an adapter inside `providers/claude/`) but nothing that pattern-locks Gantry to one ecosystem.
- **Modularity over absolute performance. Simplicity over complexity.** Boring code. Everything inspectable with `cat`. No DI containers. No reflection magic.
- **Local-first.** The `local-ollama` template must run with zero cloud credentials.
- **Agent Skills 2.0 compatibility, verbatim.** A `SKILL.md` written for Claude Code works in Gantry unchanged.
- **File-based state.** State lives under `.gantry/task/<id>/`, not in a database service. SQLite is optional, used only as an index cache.
- **No Trigger.dev / cloud workflow.** Durability = atomic-write of `state.json` + `events.jsonl` append-only log.

Repo conventions (same as trailhead):

- pnpm workspace monorepo. Follow the package layout in `docs/architecture.md` exactly.
- TypeScript strict, ESM only, no CommonJS.
- **No `class`, no `this`, no `extends`.** Functional and procedural.
- `snake_case` for variables/functions, `PascalCase` for types, `SCREAMING_SNAKE_CASE` for module constants.
- One public entry per package: `src/index.ts`.
- Tests colocated: `foo.ts` pairs with `foo.test.ts`.
- Validate external input with Zod at the boundary; infer internal types from schemas.
- Default to no comments; only add one when the WHY is non-obvious.

Working contract:

- **Small commits.** Each commit is a single scoped change with a prefix indicating the package or feature.
- **Every commit passes `pnpm check`** once the check pipeline is bootstrapped (step 1 below).
- **No scope creep.** If you notice something adjacent, append a dated entry to `docs/lessons.md` and keep moving.
- **Update docs in the same commit** that changes behavior they describe.

v0.1 milestone order (execute strictly in this order, pause after each for a one-line status report):

1. **Scaffold the monorepo.** Copy trailhead's check pipeline (`tools/check/`) as a starting point. Create `packages/core/` with `package.json`, `tsconfig.json`, `src/index.ts` stub. Verify `pnpm check` runs green on the empty repo. Add the agnix/cclint/markdownlint/oxlint/ast-grep baseline trailhead uses.
2. **`packages/core/`**: types from `specification.md` (Provider, Tool, Skill, Prompt, Hook, MCPServer, Role, Task, Verifier, Sandbox diagnostic shapes). Zod schemas for all boundary-crossing types. Unit tests.
3. **`packages/storage/`**: atomic state IO, `events.jsonl` append helpers, task id generation. Tests against a tmpdir.
4. **`packages/config/`**: `define_config`, Zod validation, config merge rules. Tests with valid/invalid fixtures.
5. **`packages/providers/ollama/`**: OpenAI-compatible client pointed at Ollama. Integration test against a local Ollama if available; otherwise a recorded fixture.
6. **`packages/providers/claude/`**: raw API provider. Recorded fixture test. No Agent SDK integration yet — that's a v0.1.x refinement.
7. **`packages/prompts/`**: templating + four built-in prompts (`planner/v1`, `generator/v1`, `evaluator/v1`, `miner/v1`). Each prompt written to be cold-readable and short.
8. **`packages/tools/`**: registry + built-in local tools (`fs_read`, `fs_write`, `fs_list`, `fs_glob`, `bash`, `git_*`, `verifier_run`, `docs_read`, `task_update_plan`, `task_mark_feature`).
9. **`packages/verifier/`**: spawns `check:json` + `vitest --reporter=json`; parses into the spec's `diagnostic` shape. E2E test against a tiny fixture repo.
10. **`packages/sandbox/local/`**: git worktree + subprocess. E2E test: create sandbox, write file, run bash, read file, destroy.
11. **`packages/skills/`**: load `SKILL.md` files, validate Agent Skills 2.0 frontmatter, register allowed tools. Test against a fixture skill.
12. **`packages/hooks/`**: event taxonomy, dispatcher, `block` / `patch` / observe contract. Test with fixture hooks.
13. **`packages/mcp/`**: MCP client — spawn server, discover tools, relay calls, serialize results. Test against `@modelcontextprotocol/server-filesystem` on a tmpdir.
14. **`packages/roles/`**: default handlers for `planner`, `generator`, `evaluator`, `rule_miner`. Each role is a function that takes state + config and returns `role_output`. Uses providers/prompts/tools. Unit-testable with a deterministic fake provider from `@gantry/testing`.
15. **`packages/core/src/orchestrator.ts`**: the `run_task` loop. Pure control flow over state. Integration test: fake provider + fixture repo + real verifier runs a seeded task to `done`.
16. **`packages/cli/`**: `gantry init | run | plan | verify | resume | inspect | tasks | tools | skills | doctor`. Smoke-tested.
17. **`packages/rules/`**: `ast-grep-mcp` client wrapper + rule-mining loop. Fires on `on_verifier_fail` hook. Tests with a recorded MCP fixture.
18. **`templates/local-ollama/`, `templates/claude-default/`, `templates/hybrid/`**: `gantry init --profile=<name>` copies these. Each must smoke-test: `gantry run "no-op task"` completes with `status=done`.
19. **E2E acceptance test**: run the `local-ollama` profile against a tiny fixture app that has one failing test; task produces a fix and ends with `status=done`. Everything else is v0.2.

Explicitly **out of v0.1**, do not build these yet:

- Dashboard app
- E2B sandbox
- `agent-browser` / Playwright MCP browser adapters (beyond leaving the abstraction in place)
- OpenRouter provider
- Trigger.dev integration
- MCP server mode (Gantry exposing itself as an MCP server)
- Cost-tracking UI
- Parallel task execution
- Plugin marketplace

When you hit friction (tooling confusion, a design ambiguity, a mismatch with the spec), **stop and append to `docs/lessons.md`** with the date, what confused you, what worked. If the spec is ambiguous and you need to make a call, write a short ADR to `docs/decisions/NNNN-<slug>.md` (append-only, numbered) documenting the choice and rationale. Don't silently edit the spec to paper over confusion — fix the thing, then update the spec if the decision changes behavior.

Start by reading the three doc files, then confirm back to me in five bullet points what Gantry is. Do not write code until I acknowledge that summary. Then begin step 1.

---

## Notes for the user invoking this

- Budget: steps 1–5 are ~1 day; steps 6–12 are ~2–3 days; 13–19 are ~2–3 days. A v0.1 in ~1 week of focused work is realistic.
- Pause points: after step 2 (types), after step 9 (verifier), after step 15 (orchestrator integration). These are the biggest blast-radius moments; review before proceeding.
- When the agent reports a blocker, don't let it spin — diagnose with it, adjust the spec if needed, then resume.
