# CLAUDE.md

You are working in **Gantry**, a pnpm workspace scaffolded from Trailhead. Gantry is a model-agnostic, local-first, home-grown harness for running LLM-driven coding tasks on TS/Node web-app repos. Everything below is deliberate. If something stops being true, update this file or the relevant doc in `docs/` in the same commit.

## What this repo is

A project derived from the Trailhead scaffold. The scaffold infrastructure — `tools/`, linter configs, `docs/scaffold.md`, `docs/conventions.md`, `docs/decisions/` — is inherited and stable. Primary work is Gantry's own code under `packages/` (plus the v0.2 dashboard in `apps/`). The current build plan lives under `.ridgeline/builds/gantry-v0.1/`; authoritative Gantry design is in `docs/architecture.md` and `docs/specification.md`.

## The one command you need

```bash
pnpm check
```

Runs, in parallel where safe: `tsc --noEmit`, `oxlint`, `ast-grep scan`, `markdownlint-cli2`, `knip`, `fallow audit`, `agnix`, and `vitest run`. Exits non-zero on any failure. Target wall time under 10 seconds on a small repo.

Variants:

- `pnpm check:fast` — typecheck + oxlint + ast-grep + vitest related-to-changed. Use during tight inner loops.
- `pnpm check:full` — adds `knip --strict` and `fallow` full scan. Use before committing.
- `pnpm check:json` — same analyzers, NDJSON diagnostics on stdout. For external harnesses and Gantry's own verifier; schema in ADR 0002.
- `pnpm coverage` — vitest with v8 coverage, writes `coverage/` per package.

The check tool lives in `tools/check/`. If a run is slow or noisy, open that file; don't route around it.

## Layout

```text
apps/          deployable programs   (v0.2 dashboard lands here)
packages/      Gantry libraries       (core, config, providers/*, roles, cli, ...)
packages/config  shared tsconfig, vitest presets (will become @gantry/config)
tools/         dev-time only          (check runner, scaffolders, ast-grep rules)
tools/ast-grep/rules  project-specific lints (grows over time)
templates/     runtime profiles       (local-ollama, claude-default, hybrid — copied by `gantry init`)
docs/          product + scaffold design
.ridgeline/    build artifacts for the current spec (gitignored)
.gantry/       per-task runtime state (gitignored; see architecture.md)
.claude/skills Claude Code skills     (add-package, propose-ast-grep-rule, mine-ast-grep-rules, post-friction-lesson)
```

Internal cross-references use `workspace:*`. Packages resolve each other via package name, not relative paths across workspace boundaries. The exact package set and dependency graph Gantry must ship are pinned in `.ridgeline/builds/gantry-v0.1/constraints.md`.

## Conventions (the linter enforces these; this section is a pointer, not a rulebook)

- TypeScript strict, ESM only. No CommonJS.
- Functional and procedural. **No `class`, no `this`, no `extends`**. If you need grouping, use a module.
- `snake_case` for variables and functions. `PascalCase` for types and type-like exports. `SCREAMING_SNAKE_CASE` for module-level constants.
- One public entry per package: `src/index.ts`. Don't reach into siblings' internals.
- Tests colocated: `foo.ts` pairs with `foo.test.ts`.
- Validate external input with Zod at the boundary. Types inside the boundary are inferred from schemas, not declared separately.
- Errors: `gantry_error({ code, message, cause? })` factory. No `class GantryError extends Error`.

Full list and rationale in `docs/conventions.md`. The ast-grep rules in `tools/ast-grep/rules/` are the source of truth.

## When you hit friction

If the structure surprises you, if a rule seems wrong, or if you made the same mistake twice, **stop and use the `post-friction-lesson` skill**. The repo learns from friction; drifting around it silently defeats the whole point.

Three adaptation mechanisms, in order of cost:

1. **Lesson** — append to `docs/lessons.md` with date, what confused you, what worked. Cheap. Always do this.
2. **Rule** — if the confusion was a code-pattern issue, use `propose-ast-grep-rule` to add a new YAML rule under `tools/ast-grep/rules/`. Medium. Do this when the same lesson would repeat.
3. **Decision** — if the spec is ambiguous or a design call is needed, append a numbered ADR to `docs/decisions/`. Expensive. Document rationale.

Do not silently edit `CLAUDE.md`, `docs/architecture.md`, or `docs/specification.md` to patch over confusion. Fix the thing, then update the doc if the fix changes behavior.

## Adding things

- New package: `pnpm scaffold:package <name>` (see `.claude/skills/add-package/SKILL.md`).
- New app: `pnpm scaffold:app <name>`.
- New ast-grep rule: use `.claude/skills/propose-ast-grep-rule/SKILL.md`.

Don't hand-copy from existing packages. The scaffolder keeps the structure uniform; uniformity is what makes this repo cheap for you to navigate. Gantry packages must also satisfy the dependency graph in `.ridgeline/builds/gantry-v0.1/constraints.md`.

## What not to do

- Don't add dependencies without checking `pnpm why <pkg>` first — it's often already available workspace-wide.
- Don't add an agent-framework dependency anywhere in `packages/core/` or `packages/roles/`. Explicitly forbidden: `@mastra/*`, `@langchain/*`, `langgraph`, `autogen`, `crewai`, the Claude Agent SDK (`@anthropic-ai/claude-agent-sdk`), any package whose primary purpose is LLM agent orchestration. `providers/claude/` uses the raw `@anthropic-ai/sdk` only.
- Don't write instructions here about code style. That's what the linter is for. This file is for things only context can teach.
- Don't add another test runner, bundler, or linter. The stack is fixed: vitest, oxlint, ast-grep, markdownlint-cli2, knip, fallow, agnix, tsc (plus cclint for `.claude/` files via `pnpm lint:claude`). Extend via config, not alternatives.
- Don't skip `pnpm check` before committing. The check command is the feedback loop; bypassing it breaks the contract.

## Pointers

- `docs/architecture.md` — Gantry architecture: abstractions, orchestrator loop, package layout
- `docs/specification.md` — types, config schema, CLI surface (the contract)
- `docs/scaffold.md` — why the repo is shaped the way it is: check pipeline, linters, project references, task-handoff protocol
- `docs/conventions.md` — full convention list with examples
- `docs/decisions/` — ADRs (append-only, numbered)
- `docs/lessons.md` — friction log (append-only)
- `.ridgeline/builds/gantry-v0.1/` — current build spec (spec, constraints, design, taste)
- `tools/check/README.md` — how the check pipeline works and how to extend it
- `.markdownlint-cli2.jsonc` — shared Markdown lint config (part of `pnpm check`)
- `.mcp.json` — project-level MCP servers. Registers the `ast-grep` MCP used by `propose-ast-grep-rule`
- `AGENTS.md` — portability pointer for tools that read `AGENTS.md` instead of `CLAUDE.md`
- `pnpm lint:claude` — validates `CLAUDE.md`, `AGENTS.md`, and `.claude/` project files (not in `pnpm check`; run on demand)
