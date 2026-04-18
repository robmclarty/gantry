# Gantry — architecture

Companion to `README.md` (scope + principles) and `specification.md` (types + contracts). This doc is the "how it works" layer.

## Mental model

Gantry is three things stacked:

1. **Abstractions** — a small set of types for the primitives (Provider, Tool, Skill, Prompt, Hook, MCPServer, Role, Task, Verifier, Sandbox, Browser). Each is a narrow interface. Each has at least two implementations, to keep the interface honest.
2. **Orchestrator** — a plain functional loop that advances a task through states, calling into the abstractions. No framework, no DSL, no hidden control flow. Reads config, reads state, writes state, loops.
3. **Role triad** — Planner, Generator, Evaluator (plus RuleMiner). Each role is a function that takes state + config, runs an internal agent loop, and returns an output. The orchestrator strings them together.

The layering: **CLI → Orchestrator → Roles → Abstractions → Provider APIs / MCP servers / child processes.**

## Package layout

```text
gantry/
  packages/
    core/                 abstractions, orchestrator, event bus, state io
    config/               config loader + schema (Zod), config merge rules
    providers/
      claude/             raw API; can adopt Claude Agent SDK internally when useful
      ollama/             OpenAI-compatible client pointed at Ollama
      openai/             generic OpenAI-compatible client (also covers Groq, Together, etc.)
    roles/                planner, generator, evaluator, rule_miner (default impls; user-overridable)
    prompts/              prompt loader + mustache-ish templating, built-in role prompts
    tools/                tool registry: local tools + MCP-sourced tools unified
    skills/               Agent Skills 2.0 loader (verbatim SKILL.md compatibility)
    hooks/                file-based hook dispatcher, fixed event taxonomy
    mcp/                  MCP client (spawn, discover, relay); v0.2 MCP server
    sandbox/
      local/              git worktree + subprocess
      e2b/                v0.2
    browser/
      playwright-mcp/     v0.2
      agent-browser/      v0.2
    verifier/             spawns check+test commands, normalizes diagnostics
    rules/                ast-grep-mcp client + rule-mining loop
    storage/              file state io + optional SQLite task index
    cli/                  `gantry` binary
  apps/
    dashboard/            v0.2 web UI
  tools/                  dev-time helpers (scaffolders, fixtures)
  templates/              starter configs (local-ollama, claude-default, hybrid)
  docs/
```

Each `packages/*` has a single public entry (`src/index.ts`) and follows trailhead's conventions (ESM, strict TS, snake_case, no classes, Zod at boundaries, colocated tests).

Dependency graph (strict):

```text
cli ─► core, roles, config, providers/*, verifier, sandbox/*, skills, mcp, hooks, storage
roles ─► core, prompts, tools, skills, mcp
providers/* ─► core
verifier, sandbox/*, browser/*, rules ─► core
mcp ─► core
skills, hooks, prompts, tools, storage ─► core
core ─► (nothing)
```

`core` is zero-dependency (other than Zod). Nothing upstream may depend on a provider, sandbox, or browser directly.

## Core abstractions

### Provider

The single interface for talking to any LLM.

```ts
type provider = {
  name: string;
  complete: (req: completion_request) => Promise<completion>;
  stream?: (req: completion_request) => AsyncIterable<completion_chunk>;
  capabilities: { tools: boolean; vision: boolean; streaming: boolean };
};
```

Providers know nothing about Gantry's orchestration. Gantry knows nothing about provider-specific API shapes beyond what crosses this interface. Each provider package is ~200 lines.

### Tool

Unified representation of a callable the LLM can invoke.

```ts
type tool = {
  name: string;
  description: string;
  input_schema: json_schema;
  handler: (input: unknown, ctx: tool_context) => Promise<tool_result>;
  source: "local" | "mcp" | "skill";
};
```

MCP-sourced tools are discovered from connected servers at startup and wrapped as `tool`s. Local tools are registered in config. Skills can register tools they allow as a restricted subset.

### Skill

Verbatim Agent Skills 2.0 format (`.claude/skills/<name>/SKILL.md`). Gantry reads frontmatter for `name`, `description`, `allowed-tools`, `argument-hint`; body is the skill prompt injected when the skill is invoked.

### Prompt

File-based templates under `prompts/` (built-in) and `.gantry/prompts/` (user overrides). Simple mustache substitution over a state-derived context. No logic in prompts beyond substitution — logic belongs in the role handler.

### Hook

File-based TS modules under `.gantry/hooks/<event>.ts` (one file can handle many events by exporting a default object). Hook events are a fixed taxonomy:

- `before_tool`, `after_tool`
- `on_task_start`, `on_task_end`
- `on_step_start`, `on_step_end`
- `on_verifier_pass`, `on_verifier_fail`
- `on_escalation`
- `on_rule_proposed`

Hooks can veto (return `{ block: true, reason }`), amend (return `{ patch: ... }`), or observe (return `void`). Orchestrator honors the contract consistently across events.

### MCPServer

Config entry (name, command, args, env, disabled). Gantry spawns the server as a child process, speaks the MCP protocol, and exposes its tools as `tool`s in the registry. `.mcp.json` format compatible with Claude Code so users can share configs.

### Role

A role binds a Provider + Prompt + Tool allowlist + a handler function.

```ts
type role_definition = {
  name: string;
  provider: provider;
  prompt_template: string;
  allowed_tools: string[];
  max_turns: number;
  handler: (state: task_state, config: config) => Promise<role_output>;
};
```

Default handlers shipped for `planner`, `generator`, `evaluator`, `rule_miner`. Users override by editing config or dropping a custom handler module.

### Task

```ts
type task = {
  id: string;
  intent: string;
  repo_root: string;
  artifacts_dir: string;   // default .gantry/task/<id>/
  branch: string;          // default gantry/task-<id>
  verifier: verifier_config;
  budget: budget;
};
```

### Verifier

```ts
type verifier_result = {
  passed: boolean;
  duration_ms: number;
  diagnostics: diagnostic[];
  raw: string;   // keep raw output for inspection
};
```

Verifier reads `check:json` and `vitest --reporter=json`; normalizes into a common `diagnostic` shape. Optional Playwright smoke stage in v0.1.1+.

### Sandbox

```ts
type sandbox = {
  create: (spec: sandbox_spec) => Promise<sandbox_handle>;
  exec: (handle: sandbox_handle, cmd: string) => Promise<exec_result>;
  read_file: (handle, path) => Promise<string>;
  write_file: (handle, path, content) => Promise<void>;
  destroy: (handle) => Promise<void>;
};
```

`local`: git worktree in a tempdir + subprocess. `e2b`: v0.2. Interface is the same.

### Browser

`playwright-mcp` and `agent-browser` adapters. Both expose the same small interface: `navigate`, `snapshot`, `screenshot`, `click`, `type`. Optional in v0.1; used by Evaluator when configured.

## Orchestrator

A single function. ~80 lines.

```ts
async function run_task(input: task_input, config: config): Promise<task_result> {
  const state = await load_or_init_state(input);
  await run_hooks("on_task_start", { state });

  while (!is_terminal(state.status)) {
    const step = decide_next_step(state, config);
    await run_hooks("on_step_start", { state, step });

    try {
      await execute_step(step, state, config);
    } catch (err) {
      record_error(state, step, err);
      await run_hooks("on_step_end", { state, step, error: err });
      if (should_escalate(state, config)) {
        await escalate(state, config);
      } else {
        state.status = "failed";
      }
      continue;
    }

    await run_hooks("on_step_end", { state, step });
    await persist_state(state);
  }

  await run_hooks("on_task_end", { state });
  return finalize(state);
}
```

State transitions:

```text
pending
  → planning
  → generating    ⇄ verifying ⇄ evaluating
                                  → done
                                  → failed
                                  → escalated
```

`decide_next_step` is a pure function over state. It's the only place the triad ordering lives.

## Role inner loop

Each role runs a tool-use loop against a provider:

```ts
async function run_role(role: role_definition, state: task_state, config: config) {
  const messages = [{ role: "user", content: render(role.prompt_template, state, config) }];
  const tools = resolve_tools(role.allowed_tools, config);

  for (let turn = 0; turn < role.max_turns; turn++) {
    const resp = await role.provider.complete({ messages, tools, ...role.sampling });
    messages.push(resp.message);

    if (resp.stop_reason === "end_turn") return { output: resp.message, turns: turn + 1 };

    if (resp.stop_reason === "tool_use") {
      for (const call of resp.tool_uses) {
        await run_hooks("before_tool", { call, role, state });
        const result = await tools[call.name].handler(call.input, { state, sandbox: state.sandbox });
        await run_hooks("after_tool", { call, result, role, state });
        messages.push(as_tool_message(call, result));
      }
      continue;
    }

    throw new Error(`unexpected stop_reason ${resp.stop_reason}`);
  }
  throw new role_budget_exhausted(role.name);
}
```

Per-role turn budgets prevent runaway loops. Per-task retry budgets bound the outer triad.

## Role responsibilities

### Planner

Input: user intent + repo index (file tree, `CLAUDE.md`, `docs/architecture.md`, recent commits). Output: `plan.json` — an ordered list of features, each with `id`, `description`, `acceptance` (verifier predicate), `status: "failing"`.

Cheap model candidate. Tools: file read, grep, `docs_read`. No write tools.

### Generator

Input: current feature from plan + prior diagnostics if retrying. Output: code changes committed to the task branch inside the sandbox.

Strong model. Tools: file read/write, git, bash (allowlisted), MCP server tools the task declared.

### Evaluator

Input: verifier result + current plan + recent Generator output. Output: a decision — `continue` (same feature), `advance` (next feature), `done`, `escalate`, or `fail`.

Medium model. Tools: read-only (file read, grep, verifier rerun). Cannot edit code.

### RuleMiner

Input: verifier-fail signal that the Generator *should have caught*. Output: a proposed ast-grep rule with tests, staged in a follow-up PR.

Cheap model. Uses `ast-grep-mcp` + reads `docs/lessons.md`.

## State storage

Per task directory at `<repo_root>/.gantry/task/<id>/`:

```text
state.json          current task state (atomic write, fsync)
plan.json           planner output
events.jsonl        append-only event log (every step, tool call, hook, verifier run)
iterations/
  001/
    prompt.md       rendered prompt for this iteration
    response.md     raw model response
    diff.patch      generator diff
    verifier.json   verifier result
    decision.json   evaluator decision
  002/
  ...
artifacts/          any files the task wants to produce outside iterations
```

`.gantry/index.db` (optional SQLite) maps task ids → status + started_at + last_update for fast listing. If missing, the CLI scans directories; SQLite is a perf cache, not a source of truth.

## Config

`gantry.config.ts` at the repo root. Import-based, not JSON, so users can compose values from env. Zod-validated at load.

```ts
import { define_config } from "@gantry/config";

export default define_config({
  providers: {
    claude:  { kind: "claude", model: "claude-opus-4-7" },
    ollama:  { kind: "ollama", base_url: "http://localhost:11434", model: "qwen3-coder:30b" },
    openai:  { kind: "openai", model: "gpt-5-mini" },
  },
  roles: {
    planner:    { provider: "claude",  prompt: "planner/v1" },
    generator:  { provider: "ollama",  prompt: "generator/v1", fallback: "claude" },
    evaluator:  { provider: "openai",  prompt: "evaluator/v1" },
    rule_miner: { provider: "ollama",  prompt: "miner/v1"    },
  },
  verifier: { cmd: "pnpm check:json", test_cmd: "pnpm vitest run --reporter=json" },
  sandbox:  { kind: "local" },
  budgets:  { max_retries: 3, max_turns_per_role: 25, max_tokens_per_task: 500_000, wall_time_min: 30 },
  mcp_servers: [
    { name: "ast-grep", command: "ast-grep-mcp" },
    { name: "filesystem", command: "npx", args: ["-y", "@modelcontextprotocol/server-filesystem", "."] },
  ],
  hooks_dir: ".gantry/hooks",
  skills_dir: ".claude/skills",
});
```

Any role can be replaced by a function reference for full custom handlers. Any provider can be replaced by importing a third-party adapter that satisfies the `provider` interface.

## Escalation

When retries hit the budget for a failure class (lint / typecheck / test), the task escalates. Default escalation paths, in order:

1. Switch the failing role to its `fallback` provider (often: cheap local → stronger cloud), restart the current step once.
2. If fallback fails, open a draft PR with the full iteration log and a human-readable summary. Task status = `escalated`.

Both are hooks (`on_escalation`) — users can replace with their own logic.

## Rule-mining loop

After a verifier failure that the Generator "should have caught" (judged by RuleMiner reading the diagnostic + the modified files):

1. RuleMiner drafts a candidate ast-grep YAML rule using `ast-grep-mcp`.
2. Tests against an example matched in the current diff and at least two historical examples in the repo.
3. Opens a follow-up PR adding the rule to `tools/ast-grep/rules/` and appending a line to `docs/lessons.md`.

This is the self-evolving-harness loop Hashimoto describes. It's off the hot loop — ships as a separate PR, not as part of the failing task's fix.

## Extension points (user-facing)

- **Custom role handler:** drop a TS module and reference it in config.
- **Custom provider:** implement `provider` and reference it.
- **Custom tool:** register in config or as part of a skill.
- **Custom hook:** drop a file under `.gantry/hooks/`.
- **Custom verifier stage:** config is an ordered list; add/remove stages freely.
- **Custom prompt:** override by creating `.gantry/prompts/<name>/<version>.md`.

Nothing behind a plugin API. Everything is config + file conventions.

## Observability

- `events.jsonl` is the full audit log for every task.
- `gantry inspect <id>` renders it as a TUI; v0.2 dashboard renders it in a browser.
- OpenTelemetry export is an optional hook module, not core.

## Testing strategy

- `core/` is unit-tested — pure functions over state.
- Each provider package has an integration test that runs against a recorded fixture (no live API in CI unless credentials available).
- `verifier/` has integration tests against trailhead's own fixture app.
- End-to-end triad test: a seeded task with a deterministic fake provider runs through Planner/Generator/Evaluator against a tiny app, asserts the task terminates with `done`.

## Anti-goals (what we will say no to)

- Plugin marketplace or registry.
- Graph DSL for multi-agent topologies. The triad is the graph.
- Cost tracking UI in v0.1 (basic token logging is fine; dashboards come with the dashboard app).
- Any form of managed service or hosted tier.
- Agent-to-agent "swarm" patterns. One task, one orchestrator.

## Open implementation questions (to decide during v0.1)

- Exact format of `diagnostic` beyond what trailhead Plan A step 2 specifies. Likely: SARIF subset.
- Where to draw the line between Gantry's built-in prompts and user prompts — versioned built-ins + user overrides is the plan, but the override-resolution rules need settling.
- Whether MCP should be loaded eagerly (all servers on startup) or lazily (per-task). Lazy is probably right for fast CLI commands, eager simplifies tool discovery.
- How aggressively to parallelize iterations. v0.1: sequential. v0.2: consider N workers operating on disjoint features.
