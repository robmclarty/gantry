# Gantry — specification

Type definitions, config schema, directory conventions, CLI surface. This doc is the contract; `architecture.md` is the rationale.

All TypeScript below is illustrative shape, not final code. Final types live in `packages/core/src/types.ts`. All user-facing types validated with Zod at boundaries.

## Config schema

File: `gantry.config.ts` at repo root. Must default-export a validated config.

```ts
export type config = {
  providers: record<string, provider_config>;
  roles: record<role_name, role_config>;
  verifier: verifier_config;
  sandbox: sandbox_config;
  browser?: browser_config;
  budgets: budget_config;
  mcp_servers: mcp_server_config[];
  hooks_dir: string;
  skills_dir: string;
  prompts_dir?: string;
  artifacts_root: string;   // default ".gantry"
};

export type provider_config =
  | { kind: "claude";     model: string; api_key_env?: string; base_url?: string; adapter?: "raw" | "agent-sdk" }
  | { kind: "openai";     model: string; api_key_env?: string; base_url?: string }
  | { kind: "ollama";     model: string; base_url?: string }
  | { kind: "custom";     module: string; options?: unknown };

export type role_name = "planner" | "generator" | "evaluator" | "rule_miner" | string;

export type role_config = {
  provider: string;              // key into config.providers
  prompt: string;                // "builtin_name/version" or "file:path"
  allowed_tools?: string[];      // subset; default is all
  max_turns?: number;            // default 25
  sampling?: sampling_config;
  fallback?: string;             // another role_config entry name
  handler?: string;              // module path for a custom handler
};

export type sampling_config = {
  temperature?: number;
  top_p?: number;
  max_output_tokens?: number;
};

export type verifier_config = {
  cmd: string;                   // default "pnpm check:json"
  test_cmd?: string;             // default "pnpm vitest run --reporter=json"
  smoke_cmd?: string;            // optional Playwright smoke
  timeout_ms?: number;           // default 300_000
  stages?: verifier_stage[];     // advanced: custom pipeline
};

export type verifier_stage = {
  name: string;
  cmd: string;
  parser: "sarif" | "vitest-json" | "tap" | "lines" | { module: string };
  on_fail: "stop" | "continue";
};

export type sandbox_config =
  | { kind: "local"; tempdir_root?: string }
  | { kind: "e2b"; api_key_env: string; template?: string };

export type browser_config =
  | { kind: "playwright-mcp"; server_config?: mcp_server_config }
  | { kind: "agent-browser"; binary_path?: string };

export type budget_config = {
  max_retries_per_feature: number;   // default 3
  max_turns_per_role: number;        // default 25
  max_tokens_per_task: number;       // default 500_000
  wall_time_min: number;             // default 30
  max_features_per_task?: number;    // default unlimited
};

export type mcp_server_config = {
  name: string;
  command: string;
  args?: string[];
  env?: record<string, string>;
  disabled?: boolean;
};
```

## Provider interface

Zero dependencies except the SDK for the underlying service.

```ts
export type completion_request = {
  system?: string;
  messages: message[];
  tools?: tool_schema[];
  sampling?: sampling_config;
  stop?: string[];
};

export type message =
  | { role: "system"; content: string }
  | { role: "user"; content: string | content_block[] }
  | { role: "assistant"; content: string | content_block[] }
  | { role: "tool"; tool_call_id: string; content: string | content_block[] };

export type content_block =
  | { type: "text"; text: string }
  | { type: "image"; source: { base64: string; media_type: string } }
  | { type: "tool_use"; id: string; name: string; input: unknown }
  | { type: "tool_result"; tool_use_id: string; content: string; is_error?: boolean };

export type completion = {
  message: message;
  stop_reason: "end_turn" | "tool_use" | "max_tokens" | "stop_sequence";
  usage: { input_tokens: number; output_tokens: number };
  tool_uses: tool_use[];
};

export type tool_use = { id: string; name: string; input: unknown };

export type provider = {
  name: string;
  capabilities: { tools: boolean; vision: boolean; streaming: boolean };
  complete: (req: completion_request) => Promise<completion>;
  stream?: (req: completion_request) => AsyncIterable<completion_chunk>;
};
```

Each provider package exports `create_<name>_provider(cfg: provider_config): provider`.

## Tool interface

```ts
export type tool = {
  name: string;
  description: string;
  input_schema: json_schema;
  handler: (input: unknown, ctx: tool_context) => Promise<tool_result>;
  source: "local" | "mcp" | "skill";
};

export type tool_context = {
  task: task;
  state: task_state;
  sandbox: sandbox_handle;
  logger: logger;
};

export type tool_result = {
  content: string | content_block[];
  is_error?: boolean;
};

export type tool_schema = {
  name: string;
  description: string;
  input_schema: json_schema;
};
```

Built-in local tools (v0.1):

- `fs_read(path)`, `fs_write(path, content)`, `fs_list(path)`, `fs_glob(pattern)`
- `bash(cmd, cwd?)` — runs in sandbox, allowlist-enforced
- `git_diff()`, `git_status()`, `git_commit(message)`
- `verifier_run()`, `verifier_run_stage(name)`
- `docs_read(path)` — constrained to `docs/**`
- `task_update_plan(patch)`, `task_mark_feature(id, status)`

## Skill format (verbatim Agent Skills 2.0)

Loader reads `<skills_dir>/<name>/SKILL.md`. Frontmatter parsed; body injected as a system message addendum when the skill is invoked.

```yaml
---
name: propose-ast-grep-rule
description: Use when a pattern-level mistake would repeat, or ...
allowed-tools:
  - Read
  - Grep
  - "Bash(pnpm check:*)"
  - mcp__ast-grep__test_match_code_rule
argument-hint: "<optional rule name>"
---

Body markdown with the skill's instructions.
```

Loader validation:

- `name` must match directory name.
- `description` required, non-empty.
- `allowed-tools` validated against registered tools at skill-invocation time (not load time).
- Unknown frontmatter keys preserved but ignored.

Gantry does not run skills autonomously by default. Roles can invoke skills as tools when the skill is included in their `allowed_tools`.

## Hook format

File: `<hooks_dir>/<event>.ts` (one event per file) or `<hooks_dir>/index.ts` (map of events).

```ts
export default {
  before_tool: async (payload: before_tool_payload) => {
    if (payload.call.name === "bash" && /rm\s+-rf/.test(String(payload.call.input))) {
      return { block: true, reason: "dangerous rm" };
    }
  },
  on_verifier_fail: async (payload) => {
    await append_lesson(payload.state, payload.diagnostics);
  },
} satisfies hook_module;
```

Event taxonomy:

```ts
export type hook_event =
  | "on_task_start" | "on_task_end"
  | "on_step_start" | "on_step_end"
  | "before_tool"   | "after_tool"
  | "on_verifier_pass" | "on_verifier_fail"
  | "on_escalation"
  | "on_rule_proposed";

export type hook_result =
  | void
  | { block: true; reason: string }
  | { patch: unknown };
```

## MCP integration

Config entries spawn MCP servers. Gantry speaks MCP over stdio. Tools discovered via `tools/list` are wrapped as `tool`s with `source: "mcp"` and names prefixed `mcp__<server>__<tool>` (Claude Code convention for portability).

v0.2 adds a Gantry-as-server mode so external agents can drive Gantry tasks.

## Task state

```ts
export type task_state = {
  id: string;
  intent: string;
  status: task_status;
  plan: plan | null;
  current_feature_id: string | null;
  iteration: number;
  started_at: iso_timestamp;
  updated_at: iso_timestamp;
  budget: budget_state;
  sandbox: sandbox_handle;
  history: step_record[];
  escalations: escalation_record[];
};

export type task_status =
  | "pending" | "planning" | "generating" | "verifying" | "evaluating"
  | "done" | "failed" | "escalated";

export type plan = {
  created_at: iso_timestamp;
  features: feature[];
};

export type feature = {
  id: string;
  description: string;
  acceptance: string;          // human-readable predicate
  status: "failing" | "passing" | "skipped";
  verifier_predicate?: string; // machine-checkable, e.g. "pnpm vitest run src/foo.test.ts"
};

export type budget_state = {
  tokens_used: number;
  retries_used_by_class: record<failure_class, number>;
  started_at: iso_timestamp;
  wall_time_ms: number;
};

export type failure_class = "lint" | "typecheck" | "test" | "smoke" | "other";

export type step_record = {
  seq: number;
  role: role_name;
  started_at: iso_timestamp;
  ended_at: iso_timestamp;
  turns: number;
  tokens: { input: number; output: number };
  outcome: "ok" | "error" | "escalated";
  iteration_dir: string;       // relative path
  error?: serialized_error;
};
```

## Diagnostic format

A subset of SARIF is the target. Flat shape chosen for LLM readability.

```ts
export type diagnostic = {
  source: string;              // "tsc", "oxlint", "ast-grep", "vitest", ...
  severity: "error" | "warning" | "info";
  rule?: string;               // e.g. "oxlint/no-unused-vars"
  message: string;
  file?: string;               // repo-relative
  range?: range;
  fix_exemplar?: string;       // literal correct form, if the tool has one
  rationale_url?: string;      // link into docs/
  raw?: unknown;               // original tool output, preserved
};

export type range = {
  start: { line: number; column: number };
  end: { line: number; column: number };
};
```

Verifier emits `verifier_result` which rolls diagnostics up:

```ts
export type verifier_result = {
  passed: boolean;
  duration_ms: number;
  stage_results: stage_result[];
  diagnostics: diagnostic[];
  failure_class?: failure_class;   // derived from the first failing stage
};

export type stage_result = {
  name: string;
  passed: boolean;
  duration_ms: number;
  exit_code: number;
  diagnostic_count: number;
};
```

## Directory conventions

In a user project:

```text
<repo_root>/
  gantry.config.ts
  .gantry/
    hooks/
      before_tool.ts
      on_verifier_fail.ts
    prompts/               optional user prompt overrides
    task/
      <id>/
        state.json         atomic-written
        plan.json
        events.jsonl
        iterations/
          001/
            prompt.md
            response.md
            diff.patch
            verifier.json
            decision.json
        artifacts/
    index.db               optional SQLite task index
    logs/
  .mcp.json                shared with Claude Code
  .claude/skills/...       Agent Skills 2.0 (shared)
```

All runtime state under `.gantry/` except `gantry.config.ts`. Gitignore `.gantry/`.

## CLI surface (v0.1)

```text
gantry init [--profile=local-ollama|claude-default|hybrid]
gantry run <intent>           # create + execute a task end to end
gantry plan <intent>          # planner only; writes plan.json
gantry verify                 # one-off verifier run, prints diagnostics
gantry resume <task_id>       # resume from state.json
gantry inspect <task_id>      # TUI over events.jsonl
gantry tasks                  # list tasks from the index
gantry tools                  # list resolved tools (local + MCP)
gantry skills                 # list loaded skills
gantry doctor                 # check providers + MCP servers + sandbox reachable
```

All commands respect `--config <path>` and `$GANTRY_CONFIG`.

## Prompts (built-in starter set)

Versioned. Shipped in `packages/prompts/src/builtin/`. Reference format: `<name>/v<n>`.

Initial set:

- `planner/v1` — expands an intent into a `plan.json`. Produces ordered features with acceptance predicates.
- `generator/v1` — implements one feature. Uses tools to read/write, runs verifier when it thinks it's done.
- `evaluator/v1` — reads verifier output + plan + recent generator output; emits one of `continue | advance | done | escalate | fail` with a reason.
- `miner/v1` — inspects a verifier failure; drafts an ast-grep rule if a structural pattern is detectable.

Prompts are plain markdown with `{{variable}}` substitution over a defined context. No logic.

## Templates (repo starter configs)

`templates/local-ollama/` — zero cloud, Ollama for every role. Slowest but fully offline.
`templates/claude-default/` — Claude for every role; matches Anthropic's harness guidance.
`templates/hybrid/` — Claude planner + Ollama generator + OpenAI evaluator (demonstrates mix-and-match).

`gantry init --profile=<name>` copies the chosen template's `gantry.config.ts`.

## Integration contract with user projects

A project is "Gantry-ready" if:

1. `pnpm check:json` exists and emits the Gantry diagnostic format (one JSON doc per line, or an array).
2. `pnpm vitest run --reporter=json` exists (or a parser is configured for the user's test runner).
3. Repo is a git repo and has a clean working tree when a task starts (Gantry will refuse otherwise).
4. `CLAUDE.md` and `AGENTS.md` exist (both are used for Planner context).

Trailhead Plan A makes a trailhead-cloned repo compliant out of the box.

## Error taxonomy

```ts
export class gantry_error extends Error { code: string; }

class config_error          extends gantry_error {}   // invalid config
class provider_error        extends gantry_error {}   // upstream API failure
class tool_error            extends gantry_error {}   // tool handler failure
class sandbox_error         extends gantry_error {}   // sandbox lifecycle
class verifier_error        extends gantry_error {}   // verifier crashed (not a failing check — that's a pass with diagnostics)
class budget_exhausted      extends gantry_error {}
class role_budget_exhausted extends gantry_error {}
class escalation            extends gantry_error {}   // thrown to trigger escalation
```

Except `gantry_error`, all are plain `new gantry_error(...)` calls — per repo conventions (no `class` bodies with methods). Codes enum'd in `packages/core/src/errors.ts`.

## Observability surface

- `events.jsonl` — append-only per task, one JSON object per event.
- `gantry inspect` — renders events as a filterable timeline in the terminal.
- Optional OTEL exporter hook module: `packages/hooks-otel/` (v0.2).
- Token accounting accumulated on `task_state.budget.tokens_used`; roll-up in `gantry tasks` output.

## Testing infrastructure

- `@gantry/testing` fixture package: deterministic fake provider, tiny fake sandbox, recorded MCP server.
- E2E suite: run a fixture app through Planner/Generator/Evaluator with the fake provider, assert `done` + artifact presence.
- Each provider has a "recorded fixture" test — recorded API responses replayed in CI.

## Versioning & release

- SemVer from 0.x.
- `@gantry/core` version pins its public `provider`/`tool`/`hook` shapes; breaking those bumps a minor in 0.x.
- Providers and browsers are separately installable; users only pin what they use.
