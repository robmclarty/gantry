# Gantry

A model-agnostic, local-first, home-grown harness for running LLM-driven coding tasks on TS/Node web-app repos. Optimized for *easy reconfiguration* as patterns and models evolve — modularity over absolute performance, simplicity over complexity.

## Status

Design-phase. v0.1 scope frozen (see below). No code yet.

## What Gantry is

- A CLI + library you install next to a project (like trailhead) to run structured agent tasks against it.
- A harness in Fowler's sense: **guides** (prompts, rules, config) plus **sensors** (verifier, browser, AI critique) that close the feedback loop for LLMs.
- A set of **swappable abstractions** for tools, skills, prompts, hooks, MCP servers, providers, sandboxes, and browsers. Each abstraction has a small, boring, inspectable interface.
- A Planner / Generator / Evaluator triad (Anthropic's pattern) running on top of those abstractions.

## What Gantry isn't

- Not a hosted product. No cloud dependencies in the default profile.
- Not Claude-specific. Claude Agent SDK is *one adapter* of several.
- Not a new foundation model framework. No LangGraph-style graph DSL, no agent-framework lock-in. Home-grown orchestration, because the field changes faster than any framework can keep up.
- Not a Trigger.dev competitor. Durability is file-based state in `.gantry/`. Revisit when cloud orchestration matters.
- Not a games harness — out of scope for v0.1; the file-handoff triad should generalize later.

## Design principles (in priority order)

1. **Modularity over absolute performance.** Swapping a provider, role prompt, or verifier layer should be a config edit, not a refactor.
2. **Simplicity over complexity.** Boring code, explicit control flow, no DI containers, no magic. Everything inspectable with `cat`.
3. **Local-first.** Works with Ollama + file-system + git with zero API keys.
4. **The harness depreciates as models improve.** Every component is removable; the core orchestrator survives; specific roles and sensors are treated as replaceable.
5. **File-based state over process-based.** State on disk is resumable, inspectable, and portable between machines.
6. **Verbatim Agent Skills 2.0 compatibility.** Skills written for Claude Code work in Gantry unchanged.

## Key decisions

| Question | Answer | Why |
|---|---|---|
| Orchestration underneath | Home-grown (no Mastra/LangGraph) | Field moves fast; lock-in is the biggest risk |
| Skill format | Verbatim Agent Skills 2.0 | Portability; users shouldn't learn a Gantry-specific format |
| Repo shape | pnpm monorepo | Package-boundary enforcement; matches trailhead conventions |
| Durability | File-based (`.gantry/task/<id>/state.json`) + SQLite index | Simple, inspectable, no infra |
| Trigger.dev / cloud workflow | Skip for now | Not a priority; local-first |
| Dashboard | Planned (v0.2) | Inspection + control for long-running tasks |
| E2B sandbox | Planned (v0.2) | Default is local worktree sandbox |
| agent-browser | Planned (v0.2) | Default is Playwright MCP |
| Game support | Deferred | Behaviour sensors immature; revisit later |

## v0.1 scope

Ship the smallest loop that proves the abstractions.

- **Core abstractions:** Provider, Tool, Skill, Prompt, Hook, MCPServer, Role, Task, Verifier, Sandbox, Browser. TypeScript types + small validators.
- **Providers:** Claude (raw API + Agent SDK adapter), Ollama (OpenAI-compatible endpoint), OpenAI (generic). OpenRouter later.
- **Roles:** Planner, Generator, Evaluator, RuleMiner as default implementations. All overridable via config.
- **Verifier service:** spawns `pnpm check:json` + `pnpm vitest run --reporter=json`; returns normalized diagnostics. Consumes the format from trailhead Plan A step 2.
- **Sandbox:** `sandbox-local` (git worktree + subprocess). E2B later.
- **Browser:** not in v0.1 loop. Evaluator may invoke Playwright MCP if configured.
- **MCP:** full client (spawn servers, discover tools, relay calls). Gantry exposes its own MCP server in v0.2.
- **Skill loader:** reads `.claude/skills/*/SKILL.md`, validates Agent Skills 2.0 frontmatter, registers allowed tools.
- **Hook system:** file-based hooks under `.gantry/hooks/*.ts`; dispatched on a fixed event set.
- **CLI:** `gantry run <intent>`, `gantry plan <intent>`, `gantry verify`, `gantry resume <task_id>`, `gantry inspect <task_id>`.
- **Rule-mining loop:** Evaluator hook that auto-fires a `mine-ast-grep-rules` skill when the verifier catches something the Generator "should have known." Target parity with trailhead's `propose-ast-grep-rule` workflow.

Explicitly **out** of v0.1: dashboard, E2B, agent-browser, Trigger.dev, OpenRouter, games, cloud deploy, plugin marketplace.

## v0.2 candidates

Dashboard, E2B sandbox, agent-browser browser, Gantry-as-MCP-server so other agents can drive tasks, task-graph DAG beyond single-intent, OpenRouter, cost accounting.

## Documents in this folder

- [`README.md`](./README.md) — this file.
- [`architecture.md`](./docs/architecture.md) — abstractions, execution model, package layout, orchestrator loop.
- [`specification.md`](./docs/specification.md) — TypeScript interfaces, config schema, directory layout, CLI surface.
- [`bootstrap-prompt.md`](./docs/research/bootstrap-prompt.md) — prompt to start implementation in a fresh Gantry repo.

## Pointer

Research-level context: `./docs/research/2026-04-17-agentic-coding-landscape.md` — especially the Honk case study and the Fowler taxonomy. Gantry is the concrete application of those findings to a local-first, model-agnostic web-app harness.
