# Design System — Gantry CLI Surface

Gantry is a CLI + library with no web UI in v0.1. This document defines the terminal/CLI output design so that `gantry run`, `gantry inspect`, `gantry doctor`, `gantry tasks`, and diagnostic output feel consistent, readable, and easy for both humans and downstream agents to parse.

The distinction between **hard tokens** (exact values, must follow) and **soft guidance** (directional preferences) is deliberate — the reviewer treats hard tokens as specification and soft guidance as taste.

## Output modes

Gantry has two output modes. All commands support both.

- **Human mode** (default, TTY detected): coloured, aligned, interactive-friendly.
- **Machine mode** (`--json` or `!isTTY`): newline-delimited JSON, one event per line, no colour, no terminal control codes.

Every command must support both. If the output cannot be made useful as JSON, the command is wrong.

## Colour palette

Hard tokens. Use the following standard ANSI codes (via `picocolors` or equivalent, no truecolor dependency required):

- **Green**: success states (`done`, `passed`, `ok`, verifier pass).
- **Red**: failure states (`failed`, `error`, verifier fail, blocking hook).
- **Yellow**: warnings, `escalated`, soft-failures that will retry.
- **Cyan**: informational highlights (task IDs, file paths, links).
- **Dim / gray**: secondary metadata (timestamps, durations, step sequence numbers).
- **Bold**: section headers, role names inside a line.

Pure black and pure white are never used; terminal defaults govern background. Colour is always paired with a prefix or icon so colour-blind users do not lose information.

Honour `NO_COLOR` and `--no-color`. When either is set, fall back to prefixes-only.

## Iconography

Hard tokens. Prefer ASCII glyphs over emoji so everything renders cleanly in `cat`, logs, and CI.

- `✓` or `[ok]` — success
- `✗` or `[fail]` — failure
- `!` or `[warn]` — warning
- `·` or `[info]` — info
- `→` — progression, "next step"
- `↺` — retry

When Unicode is disabled (`GANTRY_ASCII=1` or non-UTF-8 locale), fall back to the bracketed ASCII forms.

## Typography and spacing

Soft guidance.

- Prefer a monospace-friendly layout; do not rely on proportional alignment.
- Two-space indent for nested lines. Never tabs in terminal output.
- Keep lines under 100 columns where reasonable. Truncate with `…` suffix when overflowing; full text goes to `.gantry/logs/`.
- Blank line between logical groups (between tasks in a list, between stages in a verifier report).
- Align columns with spaces, not tabs. Use a tiny layout helper (or `as-table`) — never hand-tune widths.

## Layout primitives

### Status line (one-liner during `gantry run`)

Hard shape. Updated via carriage-return redraw on TTY; one line per event in machine mode.

```text
[<task_id>] <role> · iter <n> · <status> · <elapsed> · tokens <used>/<budget>
```

Example:

```text
[01HMG2K…] generator · iter 003 · verifying · 2m14s · tokens 48210/500000
```

- `<task_id>` truncated to 8 chars + `…` in human mode; full ID in machine mode.
- `<role>` ∈ `{planner, generator, evaluator, rule_miner}`; bold in human mode.
- `<status>` coloured per the palette above.
- `<elapsed>` human-readable (`1m42s`, `2h03m`); milliseconds in machine mode (`elapsed_ms`).

### Diagnostic block (verifier output, `gantry verify`)

Hard shape. One diagnostic per block, separated by a blank line.

```text
✗ tsc · error · TS2345 · src/roles/planner.ts:42:10-42:28
  Argument of type 'string' is not assignable to parameter of type 'config'.
  fix: pass config through run_role(role, state, config)
  see: docs/architecture.md#role-inner-loop
```

Line 1: `<icon>` `<source>` `·` `<severity>` `·` `<rule>` `·` `<file>:<range>`.
Line 2+: `message`, then optional `fix:` exemplar and `see:` rationale link, each two-space indented.

Source abbreviations: `tsc`, `oxlint`, `agnix`, `markdownlint`, `ast-grep`, `vitest`, `smoke`. Unknown sources print their full name.

### Task table (`gantry tasks`)

Hard shape. Columns fixed, in order. Timestamps are relative in human mode (`2m ago`), ISO 8601 in machine mode.

```text
ID        STATUS       STARTED  DURATION  TOKENS  INTENT
01HMG2…   ✓ done       2m ago   3m42s     48210   fix failing vitest in src/foo
01HMH9…   ↺ escalated  1h ago   14m01s    129400  add /health endpoint
```

Column widths are computed from the data; never truncate `ID` below 6 chars; truncate `INTENT` last.

### Timeline (`gantry inspect`)

Hard shape. One event per line; indentation by role and depth; collapsed tool calls show `[N tool calls]` until expanded.

```text
09:14:02 task.start             intent "fix failing vitest in src/foo"
09:14:02 step.start   planner
09:14:06   role.complete        7 turns · 3100 tokens
09:14:06 step.end     planner   ok
09:14:06 step.start   generator
09:14:07   tool       fs_read   src/foo.ts  (12ms)
09:14:09   tool       bash      "pnpm vitest run src/foo.test.ts"  (1.8s)  ↺ retry
09:14:30   [5 tool calls]
09:14:32 step.end     generator ok
09:14:32 verifier.run           ✗ 1 typecheck, 0 lint, 1 test failing
09:14:32 hook         on_verifier_fail:lesson_append  ok
```

Keyboard actions in TTY mode (human-friendly only, no mutation):

- `j` / `k` — scroll
- `f` — filter by event type (prompt)
- `/` — search
- `e` — expand/collapse current group
- `q` — quit

Machine mode replays the events verbatim from `events.jsonl`; no interactive bindings.

### Doctor report (`gantry doctor`)

Hard shape. One row per check; right-aligned status column.

```text
config                    ✓ ok
providers:claude          ✓ ok (230ms)
providers:ollama          ✗ unreachable at http://localhost:11434
mcp:ast-grep              ✓ ok (spawned)
mcp:filesystem            ✓ ok (spawned)
sandbox:local             ✓ ok (worktree created and destroyed)
git                       ! warn (1 untracked file under .gantry/)
```

Exit code: zero on all-`ok`; non-zero on any `✗`; `!` alone does not fail.

## Log files

Hard tokens.

- All CLI commands also write structured JSON to `<repo>/.gantry/logs/<iso-timestamp>-<command>.jsonl`.
- Every log line is a single JSON object with at least: `ts` (ISO 8601), `level` (`debug` | `info` | `warn` | `error`), `event` (string), `task_id?`.
- Secrets (anything matched by `api_key_env` or starting with `sk-`, `sk_live_`) are redacted to `[REDACTED]` at serialization.

## Event names

Hard tokens. All events emitted to `events.jsonl` or to the CLI dispatcher use these exact names. No camelCase variants.

- `task.start`, `task.end`
- `step.start`, `step.end`
- `role.start`, `role.complete`
- `tool.call`, `tool.result`
- `verifier.run`, `verifier.stage`
- `hook.dispatch`, `hook.block`, `hook.patch`
- `escalation.trigger`, `escalation.handled`
- `rule.proposed`

## Prompts and model-facing output

Soft guidance — these are for built-in prompts under `packages/prompts/src/builtin/`.

- Lead with the role name, single goal, and output contract.
- One worked example over three bullet points of guidance.
- Use plain markdown headings: `##` for sections, never `###` unless essential.
- Fenced code blocks for every example; label the language.
- Close every prompt with a `## Output` section that names exactly what the model must produce (and in what format).

## CLI argument style

Hard tokens.

- Long flags are `--kebab-case` (`--config`, `--profile`, `--no-color`).
- Short flags only for common cases: `-c` for `--config`, `-v` for `--verbose`, `-h` for `--help`.
- Positional args come before flags in help output; required first, optional second.
- Every command has `--help` with a one-line summary, usage, flags, and an example.

## Help text shape

Hard shape. All commands follow this template:

```text
Usage: gantry <command> [options]

<one-line description of what the command does>

Options:
  --<flag>, -<short>   <description> (default: <value>)

Examples:
  gantry <command> <typical invocation>
```

Two blank lines separate sections. Default values appear in parens. No marketing prose.

## Accessibility

Soft guidance — but all of these should be honoured when trivially possible.

- Colour is always paired with an icon or prefix; `NO_COLOR` produces usable output.
- No animations beyond a single-line spinner in human mode. The spinner is disabled under `CI=1` or `!isTTY`.
- Every spinner has a timeout; a stuck spinner must surface a status line after 30s.
- Respect `TERM=dumb` by suppressing cursor movement and colour entirely.

## Motion

Hard tokens.

- Status-line redraw is the only motion allowed in human mode.
- Spinners use a 100ms frame interval; one frame per line update; nothing faster.
- No rainbow or gradient effects. Ever.

## Error presentation

Hard shape.

```text
✗ config_error: invalid roles.generator.provider

  config field: roles.generator.provider
  value:        "ollma"  (typo?)
  expected:     one of ["claude", "ollama", "openai"]
  fix:          edit gantry.config.ts and set roles.generator.provider = "ollama"
  docs:         docs/specification.md#config-schema
```

Stack traces are never shown to users unless `--debug` is passed. Stack traces always go to `.gantry/logs/`.

## Summary of hard tokens

- ANSI colour mapping (green/red/yellow/cyan/dim/bold).
- ASCII-first iconography with bracketed fallbacks.
- `NO_COLOR` / `--no-color` honoured.
- Status-line, diagnostic, task-table, timeline, and doctor layouts are fixed.
- Event names are fixed.
- Every command supports `--json` / machine mode.
- Secrets are always redacted in serialized output.
- Every error names the code, field, value, fix, and docs link.

## Summary of soft guidance

- Monospace-friendly alignment; two-space indent; 100-column target.
- Concise, single-line status updates in human mode.
- Prompt style: cold-readable, single goal, output contract at the end.
- Minimal motion; no decorative effects.
