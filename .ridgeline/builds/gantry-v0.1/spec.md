# Gantry v0.1

## Overview

Gantry is a model-agnostic, local-first, home-grown harness for running LLM-driven coding tasks on TypeScript/Node web-app repos. It is a CLI + library that installs next to a target project and runs structured agent tasks against it: a Planner / Generator / Evaluator triad (plus a RuleMiner) executing over swappable abstractions for providers, tools, skills, prompts, hooks, MCP servers, sandboxes, and verifiers.

v0.1 delivers the smallest end-to-end loop that proves the abstractions: a user runs `gantry run "<intent>"` against a prepared repo, the triad decomposes the intent into features, the Generator implements them inside a local git-worktree sandbox, the Verifier runs type-check + lint + tests, and the Evaluator advances or escalates until the task terminates with `status=done`. State is file-based under `.gantry/task/<id>/`, resumable and inspectable with `cat`. Local-only execution using Ollama must work with zero cloud credentials.

## Scope

### In scope for v0.1

- pnpm workspace monorepo with the package layout defined in constraints.md
- Core abstractions: Provider, Tool, Skill, Prompt, Hook, MCPServer, Role, Task, Verifier, Sandbox, Browser (types only for Browser)
- Providers: Claude (raw API), Ollama (OpenAI-compatible), OpenAI (generic OpenAI-compatible)
- Roles: Planner, Generator, Evaluator, RuleMiner — each a default handler, each overridable via config
- Orchestrator: a single functional `run_task` loop over file-backed state
- Verifier: spawns lint / type-check / test commands and emits normalized diagnostics
- Sandbox: `local` kind — git worktree + subprocess
- Skill loader: verbatim Agent Skills 2.0 compatibility (Claude Code–authored `SKILL.md` files work unchanged)
- File-based hook system with a fixed event taxonomy
- MCP client: spawn servers, discover tools, relay calls
- CLI: `init`, `run`, `plan`, `verify`, `resume`, `inspect`, `tasks`, `tools`, `skills`, `doctor`
- Rule-mining loop: on `on_verifier_fail`, RuleMiner drafts an ast-grep rule in a follow-up PR
- Three starter templates: `local-ollama`, `claude-default`, `hybrid`
- A `@gantry/testing` package with a deterministic fake provider, fake sandbox, and recorded MCP fixture
- End-to-end acceptance: run `local-ollama` against a tiny fixture app with one failing test; the task produces a fix and ends `status=done`

### Out of scope for v0.1

- Dashboard app (`apps/dashboard/`)
- E2B sandbox adapter
- Browser adapters beyond leaving the abstraction shape in place (no Playwright MCP, no `agent-browser`)
- OpenRouter provider
- Trigger.dev / cloud workflow integration
- Gantry exposing itself as an MCP server
- Cost-tracking UI
- Parallel task execution (sequential iterations only)
- Plugin marketplace
- Claude Agent SDK adapter inside `providers/claude/` (raw API only; the SDK adapter is a v0.1.x refinement)
- OTEL exporter hook module (shape kept in mind, not shipped)

## Features

Features are outcomes. Each lists observable acceptance criteria the reviewer can mechanically verify by running the check command, reading a file, or running a smoke test.

### F1. Monorepo scaffold with check pipeline

A pnpm workspace monorepo whose build, type-check, lint, and test commands run green from day one, matching the file-layout contract in constraints.md.

**Acceptance**

- Root `package.json` declares a pnpm workspace spanning `packages/*`, `tools/*`, `templates/*`.
- All `packages/*` directories listed in constraints.md exist with `package.json`, `tsconfig.json`, and `src/index.ts`.
- `pnpm install` succeeds.
- `pnpm check` exits zero on a fresh clone. This runs type-check, oxlint, agnix, markdownlint, and ast-grep per constraints.md.
- `pnpm check:json` exits zero and emits machine-readable diagnostics (one JSON document per stage, either JSONL or a top-level array).
- `pnpm test` runs Vitest and exits zero when no tests exist yet and when all written tests pass.
- `.gitignore` excludes `.gantry/` and `node_modules/`.
- `tsconfig.json` at the root enables strict mode and ESM (`"module": "NodeNext"`, `"moduleResolution": "NodeNext"`, `"target": "ES2022"`).

### F2. `@gantry/core` — types, errors, event bus, orchestrator

The type backbone: every abstraction (Provider, Tool, Skill, Prompt, Hook, MCPServer, Role, Task, Verifier, Sandbox, Browser) is declared here along with Zod schemas for boundary-crossing types. Orchestrator lives here as a pure functional loop. Zero runtime dependencies beyond Zod.

**Acceptance**

- `packages/core/src/types.ts` exports types matching the shapes in docs/specification.md: `provider`, `tool`, `tool_result`, `tool_context`, `skill`, `prompt`, `hook`, `hook_event`, `hook_result`, `mcp_server_config`, `role_definition`, `task`, `task_state`, `task_status`, `plan`, `feature`, `budget_state`, `failure_class`, `step_record`, `diagnostic`, `verifier_result`, `sandbox`, `sandbox_handle`, `completion_request`, `completion`, `message`, `content_block`, `tool_use`.
- `packages/core/src/schemas.ts` exports Zod schemas for every boundary-crossing type and infers TypeScript types from them.
- `packages/core/src/errors.ts` exports a single `gantry_error` constructor plus typed sub-constructors: `config_error`, `provider_error`, `tool_error`, `sandbox_error`, `verifier_error`, `budget_exhausted`, `role_budget_exhausted`, `escalation`. Codes live in an enum.
- `packages/core/src/events.ts` exports an event-bus module with the fixed event taxonomy: `on_task_start`, `on_task_end`, `on_step_start`, `on_step_end`, `before_tool`, `after_tool`, `on_verifier_pass`, `on_verifier_fail`, `on_escalation`, `on_rule_proposed`.
- `packages/core/src/orchestrator.ts` exports `run_task(input, config): Promise<task_result>` implementing the loop in docs/architecture.md. `decide_next_step` is a pure function over state.
- `packages/core/src/orchestrator.test.ts` drives the orchestrator through `pending → planning → generating → verifying → evaluating → done` using a deterministic fake provider and fake sandbox. It also drives a failing path to `escalated`.
- `packages/core` depends only on `zod`. No other runtime deps. No `class`, no `this`, no `extends`.

### F3. `@gantry/storage` — atomic file state I/O

Task state is file-backed. Writes are atomic (tmp-file + rename + fsync). Events are append-only JSONL.

**Acceptance**

- `write_state(dir, state)` writes `state.json` atomically; the file is never observed partially written, even under concurrent readers.
- `read_state(dir)` returns a validated `task_state` (Zod-checked) or throws `storage_error`.
- `append_event(dir, event)` appends a single JSON line to `events.jsonl` with an fsync.
- `generate_task_id()` returns a sortable, filesystem-safe ID (ULID or equivalent).
- `iteration_dir(state_dir, n)` returns `<state_dir>/iterations/<nnn>/` and creates it on first access.
- Unit tests against a tmpdir cover: atomic write, event append ordering, ID monotonicity, round-trip with schema validation.

### F4. `@gantry/config` — `define_config` + validation + merge

`gantry.config.ts` loading, Zod validation, and precedence rules when flags / env / config collide.

**Acceptance**

- `define_config(cfg)` returns the input after Zod validation with sensible defaults filled in (budgets, `artifacts_root`, paths).
- `load_config(cwd, { override_path?, env })` reads `gantry.config.ts` via Node ESM import, validates it, and applies env overrides (e.g., `GANTRY_CONFIG`).
- Config schema matches `docs/specification.md`: providers record, roles record, verifier, sandbox, browser?, budgets, mcp_servers, hooks_dir, skills_dir, prompts_dir?, artifacts_root.
- Tests use valid and invalid fixture configs and assert precise error messages on invalid input (which field, why).

### F5. `@gantry/providers/ollama` — OpenAI-compatible client against Ollama

A minimal, ~200-line provider implementation speaking the OpenAI chat-completions protocol against a local Ollama server.

**Acceptance**

- Exports `create_ollama_provider(cfg): provider` matching the `provider` interface.
- Implements `complete`. `stream` is optional and may be omitted.
- Normalizes tool calls between OpenAI-style `tool_calls` and Gantry's `content_block` shape.
- Integration test: runs against a recorded HTTP fixture (nock or equivalent) replaying a two-turn tool-use exchange; asserts the returned `completion.stop_reason`, `tool_uses`, and `usage` are correct.
- If the environment variable `GANTRY_TEST_LIVE_OLLAMA=1` is set, a second live-endpoint test runs; otherwise it is skipped (not failed).

### F6. `@gantry/providers/claude` — raw Anthropic API

Raw Anthropic Messages API provider. No Claude Agent SDK dependency in v0.1.

**Acceptance**

- Exports `create_claude_provider(cfg): provider`.
- Reads API key from `cfg.api_key_env` (default `ANTHROPIC_API_KEY`).
- Translates Gantry's `completion_request` to Anthropic Messages request; translates the response into a `completion` with correct `stop_reason`, `tool_uses`, and `usage`.
- Integration test against a recorded HTTP fixture covering text, tool-use, and `end_turn` stop reasons.

### F7. `@gantry/providers/openai` — generic OpenAI-compatible

A generic OpenAI chat-completions client that also works with Groq, Together, or any compatible endpoint by setting `base_url`.

**Acceptance**

- Exports `create_openai_provider(cfg): provider`.
- Reads API key from `cfg.api_key_env` (default `OPENAI_API_KEY`); supports `base_url` override.
- Integration test against a recorded HTTP fixture.

### F8. `@gantry/prompts` — templating + built-in role prompts

File-based prompts with mustache-style `{{var}}` substitution over a typed context. Four built-in prompts ship versioned.

**Acceptance**

- `render(template, ctx)` performs substitution; missing variables throw a `prompt_error` with the variable name.
- Built-ins exist under `packages/prompts/src/builtin/`: `planner/v1.md`, `generator/v1.md`, `evaluator/v1.md`, `miner/v1.md`. Each is plain markdown, cold-readable, and ≤ 2000 tokens.
- `resolve_prompt(name, config)` resolves `"planner/v1"` first from `<prompts_dir>/planner/v1.md` (user override) then from the built-in directory; returns the template string and its resolved path.
- Tests cover substitution, missing-variable errors, and override resolution.

### F9. `@gantry/tools` — registry + built-in local tools

A tool registry unifies local tools, MCP-sourced tools, and skill-exposed tools. Built-in local tools are safe defaults.

**Acceptance**

- `create_tool_registry(config, ctx)` returns a registry exposing `list()`, `get(name)`, `resolve(names)`.
- Built-in local tools with handlers: `fs_read(path)`, `fs_write(path, content)`, `fs_list(path)`, `fs_glob(pattern)`, `bash(cmd, cwd?)`, `git_diff()`, `git_status()`, `git_commit(message)`, `verifier_run()`, `verifier_run_stage(name)`, `docs_read(path)`, `task_update_plan(patch)`, `task_mark_feature(id, status)`.
- `bash` runs inside the sandbox; refuses commands whose first token is not on an allowlist the caller provides.
- `docs_read` refuses paths outside `docs/**`.
- All handlers validate their input with Zod and return `tool_result`; failures surface as `{ is_error: true, content }` rather than throwing.
- Tests cover each handler's happy path and at least one refusal/error path.

### F10. `@gantry/verifier` — normalized diagnostics

Spawns `check:json` and the test runner, parses their outputs into a common `diagnostic[]` shape, and rolls them up into `verifier_result`.

**Acceptance**

- `run_verifier(config, sandbox): Promise<verifier_result>` runs each configured stage in order.
- Parsers ship for `sarif`, `vitest-json`, `tap`, and `lines`.
- Failure class (`lint` | `typecheck` | `test` | `smoke` | `other`) is derived from the first failing stage.
- Raw output is preserved on each `diagnostic.raw` and on `verifier_result` for inspection.
- E2E test against a tiny fixture repo with a known lint error and a known failing test asserts the exact diagnostic count, stage results, and `failure_class`.

### F11. `@gantry/sandbox/local` — git worktree + subprocess

The default sandbox. Creates a git worktree in a tempdir, exposes read/write/exec, cleans up on `destroy`.

**Acceptance**

- `create(spec)` creates a git worktree rooted at `<tempdir_root>/gantry-<task_id>/` on branch `gantry/task-<task_id>`.
- `exec(handle, cmd, { timeout_ms, env, cwd })` runs in the worktree; returns `{ stdout, stderr, exit_code, duration_ms }`.
- `read_file` and `write_file` operate inside the worktree and refuse paths outside it.
- `destroy(handle)` removes the worktree and its branch when `keep=false`; leaves them intact when `keep=true`.
- E2E test: create sandbox → write file → run bash (`node -e 'console.log(1)'`) → read file → destroy; worktree absent afterwards.
- Refuses to create a sandbox when the host repo's working tree is dirty.

### F12. `@gantry/skills` — verbatim Agent Skills 2.0 loader

Reads `<skills_dir>/<name>/SKILL.md`, validates Agent Skills 2.0 frontmatter, exposes the skill body as a system-message addendum when invoked.

**Acceptance**

- `load_skills(dir)` returns `skill[]`. Frontmatter parsed: `name`, `description`, `allowed-tools`, `argument-hint`.
- Validation: `name` must match the directory name; `description` required and non-empty; unknown frontmatter keys preserved but ignored.
- `allowed-tools` is validated against the tool registry at skill-invocation time (not load time).
- Claude Code's built-in skill names (`Read`, `Grep`, `"Bash(pnpm check:*)"`, etc.) are accepted and mapped to the Gantry tool registry; unmapped names are allowed but produce a warning at first use.
- Fixture skill under `packages/skills/test/fixtures/propose-ast-grep-rule/SKILL.md` loads cleanly.

### F13. `@gantry/hooks` — file-based hook dispatcher

Hooks live as TS modules under `.gantry/hooks/`. Each exports a default mapping from event name to async function. The dispatcher honors `block`, `patch`, and observe semantics.

**Acceptance**

- `load_hooks(dir)` discovers and imports every `.ts` file in `dir`, flattening into a single `event -> handler[]` map.
- `dispatch(event, payload)` invokes handlers in file-sort order; stops on the first `{ block: true, reason }` return; applies `{ patch }` returns to the payload before the next handler.
- Unhandled events return cleanly.
- Tests with fixture hooks cover: block, patch, observe-only, multi-hook ordering, and missing-directory.

### F14. `@gantry/mcp` — MCP client

Spawns MCP servers as child processes over stdio, discovers their tools via `tools/list`, relays `tools/call`, and exposes the results as Gantry tools with `source: "mcp"` and name prefix `mcp__<server>__<tool>`.

**Acceptance**

- `create_mcp_client(cfg)` spawns the server, negotiates protocol version, and exposes `list_tools()` and `call_tool(name, input)`.
- Tools appear in the unified registry with the correct prefix.
- Server lifecycle: on task end or process signal, all child servers receive `SIGTERM`, then `SIGKILL` after a grace period.
- `.mcp.json` files at the repo root are loaded and merged with `mcp_servers` in `gantry.config.ts` (Claude Code compatibility).
- E2E test spawns `@modelcontextprotocol/server-filesystem` on a tmpdir, lists tools, reads and writes a file through the relay.

### F15. `@gantry/roles` — Planner, Generator, Evaluator, RuleMiner

Default handlers for each role, each a plain function over `(state, config) => role_output`. Each role runs the inner tool-use loop defined in docs/architecture.md.

**Acceptance**

- `run_role(role, state, config)` implements the inner loop with per-role `max_turns`, tool resolution, and `before_tool` / `after_tool` hook dispatches.
- Planner default: reads intent, repo index, `CLAUDE.md`, `docs/architecture.md`; writes `plan.json`. Read-only tools; no write tools in its allowlist.
- Generator default: reads current feature + diagnostics; writes code changes and commits in the sandbox. Write tools allowed; bash allowlisted.
- Evaluator default: reads verifier result + plan + last Generator output; emits one of `continue | advance | done | escalate | fail` with a reason. Read-only tools.
- RuleMiner default: fires on `on_verifier_fail`; drafts an ast-grep rule using `ast-grep-mcp`; stages a PR patch; does not block the hot loop.
- Each role has a unit test with the deterministic fake provider from `@gantry/testing` that asserts the role terminates within its turn budget and produces the expected output shape.

### F16. `@gantry/cli` — user-facing binary

The `gantry` command implements the v0.1 surface.

**Acceptance**

- `gantry init [--profile=<name>]` copies the selected template into the current directory (or a `--dir` override). Default profile: `local-ollama`.
- `gantry run <intent>` creates a task, executes `run_task`, streams status updates, and exits with the final status (`done` → 0, `failed`/`escalated` → non-zero).
- `gantry plan <intent>` runs only the Planner and writes `plan.json`.
- `gantry verify` runs the verifier once in the current worktree and prints diagnostics.
- `gantry resume <task_id>` loads `state.json` and continues `run_task`.
- `gantry inspect <task_id>` renders `events.jsonl` as a readable timeline in the terminal.
- `gantry tasks` lists tasks from `.gantry/index.db` if present or by scanning `.gantry/task/*` otherwise.
- `gantry tools` prints the resolved tool registry for the current config.
- `gantry skills` prints loaded skills.
- `gantry doctor` checks: config validity, provider reachability (one low-cost ping per provider), MCP server spawnability, sandbox creatability, git repo cleanliness. Prints a pass/fail table.
- All commands accept `--config <path>` and honor `$GANTRY_CONFIG`.
- Smoke test: each command runs against a fixture repo and exits with the expected code.

### F17. `@gantry/rules` — ast-grep rule-mining loop

Wraps `ast-grep-mcp` as an MCP client and implements the RuleMiner's rule-drafting loop triggered by `on_verifier_fail`.

**Acceptance**

- `propose_rule(diagnostic, repo_root)` returns a YAML rule string plus a list of matching files in the current diff and at least two historical matches.
- Rules that cannot be reduced to a single ast-grep pattern return `null` rather than a partial proposal.
- When invoked via the hook, the proposal is written to `.gantry/task/<id>/proposed_rule.yml` and the event `on_rule_proposed` is dispatched; it does not block the Generator.
- Test with a recorded `ast-grep-mcp` fixture covers a proposal produced, a proposal suppressed (non-structural), and a proposal with insufficient historical matches.

### F18. Starter templates

Three templates under `templates/` that `gantry init` copies.

**Acceptance**

- `templates/local-ollama/` contains `gantry.config.ts` wiring every role to an Ollama provider; depends on no cloud API keys; documents the Ollama model required.
- `templates/claude-default/` wires every role to Claude with sensible sampling.
- `templates/hybrid/` uses Claude Planner + Ollama Generator + OpenAI Evaluator with a documented `fallback` chain.
- Each template smoke-tests: `gantry init` → `gantry doctor` → `gantry run "no-op task that should immediately terminate"` produces `status=done`.

### F19. End-to-end acceptance against a fixture app

A tiny fixture app lives under `test/fixtures/tiny-app/` with one deliberately failing Vitest test. Running Gantry against it must produce a fix.

**Acceptance**

- `pnpm e2e` runs the `local-ollama` profile (or, in CI, a deterministic fake provider that plays the same transcript) against `test/fixtures/tiny-app/`.
- The task terminates with `status=done`.
- The failing test passes after Gantry's fix; no unrelated files are modified outside the feature's declared scope.
- `.gantry/task/<id>/` contains the full audit trail: `state.json`, `plan.json`, `events.jsonl`, at least one `iterations/001/` directory with `prompt.md`, `response.md`, `diff.patch`, `verifier.json`, `decision.json`.
- The E2E test is deterministic in CI (fake provider) and optional-live locally.

### F20. `@gantry/testing` — fixture package

Test doubles and recordings reused across packages.

**Acceptance**

- Exports `create_fake_provider(script)` where `script` is an array of pre-recorded completions replayed in order.
- Exports `create_fake_sandbox()` with an in-memory filesystem that satisfies the `sandbox` interface.
- Exports `create_recorded_mcp_server(fixture_dir)` that replays `tools/list` and `tools/call` from JSON recordings.
- Each fake has its own unit test asserting it honors the public interface.

## Integration contract with user projects

A target project is "Gantry-ready" if:

1. `pnpm check:json` exists and emits the diagnostic format defined in constraints.md.
2. `pnpm vitest run --reporter=json` exists (or a custom parser is configured).
3. The repo is a git repo with a clean working tree when a task starts. Gantry refuses to run otherwise.
4. `CLAUDE.md` and `AGENTS.md` exist (Planner reads both for context).

The `local-ollama` template smoke-tests against a seeded "Gantry-ready" fixture that satisfies these.

## Observability

- `events.jsonl` is append-only and is the source of truth for `gantry inspect`.
- Token accounting accumulates on `task_state.budget.tokens_used` and is rolled up in `gantry tasks` output.
- Optional SQLite index at `.gantry/index.db` is a performance cache only; the CLI must function without it.

## Escalation

- Retry budgets per failure class default to 3.
- On the 4th failure, the task escalates: first by switching the failing role to its configured `fallback` provider for one restart; then, if that fails, by opening a draft PR with the iteration log and setting `status=escalated`.
- Both steps are hooks (`on_escalation`) so users can replace them.

## Non-goals (explicit)

- No Mastra, LangGraph, or agent-framework dependency in `core/` or `roles/`. Provider packages may internally use official SDKs; nothing else may.
- No DI container, no reflection magic, no class hierarchies.
- No cloud dependency in the default profile.
- No plugin marketplace; all extensibility is config + file conventions.
- No graph DSL for multi-agent topologies.
