# Constraints

Non-negotiable technical guardrails for the Gantry v0.1 build. A violation fails the phase regardless of functional outcome.

## Language and runtime

- **Language**: TypeScript only. `"strict": true` in every `tsconfig.json`.
- **Module system**: ESM only. `"type": "module"` in every `package.json`. `"module": "NodeNext"` and `"moduleResolution": "NodeNext"` in every `tsconfig.json`. No CommonJS anywhere, including tests and scripts.
- **Runtime**: Node.js 22 LTS. `engines.node >= 22.0.0` in every `package.json`.
- **Package manager**: pnpm only. `packageManager` field pinned in root `package.json`. No `npm install` or `yarn` commands anywhere in code or docs.
- **Monorepo**: pnpm workspace. Root `pnpm-workspace.yaml` lists `packages/*`, `tools/*`, and `templates/*`.

## Repository layout

Exact directory layout — do not add, rename, or remove top-level directories without updating spec.md.

```text
gantry/
├── .ridgeline/             # ridgeline build artifacts (this directory)
├── docs/                   # authoritative design docs (do not overwrite)
├── packages/
│   ├── core/
│   ├── config/
│   ├── storage/
│   ├── prompts/
│   ├── tools/
│   ├── skills/
│   ├── hooks/
│   ├── mcp/
│   ├── verifier/
│   ├── rules/
│   ├── roles/
│   ├── cli/
│   ├── testing/
│   ├── providers/
│   │   ├── claude/
│   │   ├── ollama/
│   │   └── openai/
│   ├── sandbox/
│   │   └── local/
│   └── browser/            # interface types only in v0.1
├── templates/
│   ├── local-ollama/
│   ├── claude-default/
│   └── hybrid/
├── tools/
│   └── check/              # shared check-pipeline config
├── test/
│   └── fixtures/
│       └── tiny-app/
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── .gitignore
```

## Package conventions

Every package under `packages/` must follow these rules:

- Single public entry: `src/index.ts`. Nothing outside `src/index.ts` is a stable import path for other packages.
- Colocated tests: `src/foo.ts` pairs with `src/foo.test.ts`. No separate `__tests__/` or `test/` directory inside a package.
- `package.json` fields required: `name` (scoped `@gantry/<name>`), `version` (0.1.0 initially), `type: "module"`, `main: "./dist/index.js"`, `types: "./dist/index.d.ts"`, `exports`, `engines.node`.
- Internal dependencies use `workspace:*` range. No cross-workspace `../` relative imports; import via package name.

## Dependency graph (enforced)

These boundaries are hard; a package may not import from one not listed as upstream.

| Package | May depend on |
|---|---|
| `@gantry/core` | `zod` only |
| `@gantry/config` | `core` |
| `@gantry/storage` | `core` |
| `@gantry/prompts` | `core` |
| `@gantry/tools` | `core` |
| `@gantry/skills` | `core`, `tools` (types only) |
| `@gantry/hooks` | `core` |
| `@gantry/mcp` | `core` |
| `@gantry/verifier` | `core`, `sandbox/local` (types only) |
| `@gantry/rules` | `core`, `mcp` |
| `@gantry/providers/*` | `core` |
| `@gantry/sandbox/local` | `core` |
| `@gantry/roles` | `core`, `prompts`, `tools`, `skills`, `mcp` |
| `@gantry/cli` | every package listed above |
| `@gantry/testing` | `core` |

No agent-framework dependencies anywhere in `packages/core/` or `packages/roles/`. Explicitly forbidden: `@mastra/*`, `@langchain/*`, `langgraph`, `autogen`, `crewai`, any package whose primary purpose is LLM agent orchestration. The Claude Agent SDK (`@anthropic-ai/claude-agent-sdk`) is **not** permitted in v0.1; the `providers/claude` package uses the raw `@anthropic-ai/sdk` only. (The SDK adapter is a v0.1.x refinement tracked separately.)

## Validation and types

- Every type that crosses a package boundary or a process boundary (provider API, MCP, file I/O, CLI args, config files) must be defined as a Zod schema and its TypeScript type inferred with `z.infer`. No hand-written duplicate types shadowing a schema.
- Parse with Zod at every boundary; `safeParse` when surfacing user-facing errors, `parse` when a failure is a programmer error.
- Internal types (pure in-process data) may be hand-written and may not require Zod.

## Testing

- **Framework**: Vitest only. No Jest, no Mocha, no Node test runner.
- **Config**: one root `vitest.config.ts` + per-package overrides as needed. `@vitest/coverage-v8` for coverage.
- **Conventions**: `*.test.ts` colocated with source. Integration tests under `packages/<name>/test/` are allowed when they depend on fixtures that are too big to colocate.
- **Determinism**: no test may depend on wall-clock time, random seeds, or network without explicit opt-in. Live-API tests are skipped unless `GANTRY_TEST_LIVE_<PROVIDER>=1` is set.
- **Fixtures**: all recorded HTTP fixtures live in `packages/<name>/test/fixtures/` as JSON. Update them via `pnpm record` scripts, not by hand.

## Linting and static analysis

The check pipeline is composed in `tools/check/` and invoked from the root. Every package is subject to every stage.

Stages, in order:

1. **TypeScript type-check**: `tsgo --noEmit` (preferred if available at install time; otherwise `tsc --noEmit`). Errors fail the stage.
2. **oxlint**: `oxlint` with `type-aware` rules on. No rule is disabled at the file level without an inline justification comment referencing an ADR.
3. **agnix**: `agnix check` validates `CLAUDE.md`, `AGENTS.md`, `SKILL.md` files, and hook/MCP configs. All 399 baseline rules run.
4. **markdownlint**: `markdownlint-cli2` over all `*.md` in the repo (config in `.markdownlint.jsonc`).
5. **ast-grep**: `ast-grep scan` using rules in `tools/ast-grep/rules/`. Rules enforce the taste conventions in taste.md that can be mechanically checked (no `class`, no `this`, snake_case for functions/variables, no CommonJS `require`, no cross-workspace relative imports).

Machine-readable output: `pnpm check:json` must emit one JSON document per stage. Format: JSONL where each line has `{ stage: string, passed: boolean, duration_ms: number, exit_code: number, diagnostics: diagnostic[], raw: string }` with `diagnostic` matching the shape in spec.md/docs/specification.md.

## Formatting

No Prettier. No Biome formatter. Consistency is enforced by oxlint and ast-grep structural rules. Whitespace is not a failure class.

## Naming conventions

- **Files**: `kebab-case.ts` (e.g., `run-task.ts`, `fs-read.ts`). Test files mirror source: `run-task.test.ts`.
- **Directories**: `kebab-case`.
- **Variables, functions, parameters**: `snake_case`. Enforced by ast-grep.
- **Types, interfaces, type aliases**: `snake_case` for the type name itself (consistent with trailhead conventions). Exception: Zod schemas use the `<name>_schema` suffix.
- **Module-level constants**: `SCREAMING_SNAKE_CASE` for values intended to be treated as constants.
- **Packages**: `@gantry/<kebab-case>`. Nested packages (providers, sandbox, browser) use `@gantry/<group>-<kind>` (e.g., `@gantry/provider-claude`) in `package.json` even though their directory is nested.

## Code shape

- **No `class`, no `this`, no `extends`, no `new` on user-defined constructors.** Use plain functions and factory functions returning records. Enforced by ast-grep.
- **No decorators.** Enforced by oxlint.
- **No dynamic `require`.** ESM only.
- **No reflection on types** (`reflect-metadata`, `typia` at runtime, etc.).
- **No dependency-injection containers** (`tsyringe`, `inversify`, `awilix`, etc.).
- **Errors**: all Gantry errors are produced by `gantry_error({ code, message, cause? })` factory. No `class GantryError extends Error` definitions.

## Configuration resolution (runtime)

- `gantry.config.ts` is loaded by dynamic ESM import from `cwd`.
- Precedence: CLI flag > env (`GANTRY_CONFIG`) > default `./gantry.config.ts`.
- Any config field validated by `define_config`; invalid fields fail `config_error` with the field path.

## State and artifacts

- All runtime state lives under `<repo>/.gantry/` except `gantry.config.ts`. `.gantry/` is gitignored.
- `state.json` writes are atomic (tmp-file + fsync + rename). No library doing partial writes.
- `events.jsonl` is append-only and fsynced per append.
- Directory layout under `.gantry/task/<id>/` matches spec.md and docs/specification.md exactly.

## Sandbox invariants

- The `local` sandbox creates a git worktree. It must refuse to operate when the host repo's working tree is dirty.
- No sandbox operation may read or write outside the worktree root.
- `bash` tool refuses any command whose first token is not on the caller-provided allowlist.

## MCP

- `.mcp.json` format is identical to Claude Code's so configs are portable. Loader merges `.mcp.json` with `mcp_servers` in `gantry.config.ts`, with config-file entries taking precedence.
- Tool names from MCP servers are prefixed `mcp__<server>__<tool>` with no exceptions.

## Skill format

- Loader accepts **verbatim Agent Skills 2.0** frontmatter. A `SKILL.md` file that works in Claude Code must work in Gantry unchanged — no Gantry-specific frontmatter keys are required, none are added that break Claude Code.

## Documentation

- `docs/` is authoritative for scope, architecture, and specification. Phase builders may update docs only in the same commit that changes behavior the doc describes; otherwise docs are read-only.
- When the build introduces a decision not captured in spec.md or architecture.md, append a numbered ADR under `docs/decisions/NNNN-<slug>.md`. Never silently edit spec.md or architecture.md to paper over confusion.
- When friction is encountered (tooling confusion, ambiguity, mismatch with the spec), append a dated entry to `docs/lessons.md`. Entry format: `## YYYY-MM-DD — <short title>` followed by "what confused us / what we tried / what worked".

## Git

- Repo starts as a git repo at the root of `gantry/`. Every package must be committed as the first commit of its scope, with a prefix indicating the package (e.g., `core: add types and orchestrator`, `cli: add doctor command`).
- Each commit must pass `pnpm check` locally once the check pipeline is bootstrapped (after phase 1). No exceptions, no `--no-verify`, no "will fix in next commit".
- Default branch: `main`. No tags, no releases in v0.1; semver starts at 0.1.0 on every `package.json`.

## Budgets and resource limits

- Per-role turn budget default: `max_turns_per_role = 25`.
- Per-task retry budget per failure class default: `max_retries_per_feature = 3`.
- Per-task token budget default: `max_tokens_per_task = 500_000`.
- Per-task wall-clock budget default: `wall_time_min = 30`.

## Security posture

- Gantry reads API keys only from environment variables named by `api_key_env`. Keys must never appear in `state.json`, `events.jsonl`, iteration prompts, or logs. Redaction happens at the serialization boundary in `@gantry/storage`.
- The `bash` tool refuses `rm -rf` targeting anything outside the sandbox. A sample `before_tool` hook shipping this check lives in every template.
- The `docs_read` tool refuses paths outside `docs/**`.
- No Gantry process writes outside the worktree except to `<repo>/.gantry/` and `<repo>/docs/lessons.md` (and `<repo>/docs/decisions/`, append-only).

## Error messages

Every error surfaced to the user must include:

- The error code (enum from `@gantry/core/errors`).
- A human-readable summary.
- The specific field path, file path, or command that triggered it.
- When applicable, a one-line suggested next action.

No stack traces leaked to users unless `--debug` is passed; stack traces always go to `.gantry/logs/`.

## Check Command

```bash
pnpm check && pnpm test
```

`pnpm check` runs: type-check → oxlint → agnix → markdownlint → ast-grep. `pnpm test` runs Vitest across the workspace. Both must exit zero for the phase to pass.
