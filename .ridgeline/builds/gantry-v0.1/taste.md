# Taste

Style preferences. The builder follows these as defaults and notes deviations in the handoff. The reviewer does not check taste; it is not a gate.

## Code shape

- **Functional and procedural.** Plain functions, closures, and records. Factory functions return plain objects.
- **Pure where feasible.** Prefer pure functions; thread state in explicitly, out explicitly. Side effects live at the edges (tool handlers, CLI commands, storage).
- **Small, named, single-responsibility functions.** If a function is longer than ~40 lines or mixes concerns, split it. Prefer boring composition over clever abstractions.
- **Data first.** Design the record, then the function. A well-named record pays for itself at every call site.

## Error handling

- **Fail at the boundary.** Parse with Zod at every boundary; once a value is internal, trust it.
- **No silent fallbacks.** If a provider fails, surface the error; let the orchestrator decide whether to retry or escalate.
- **Typed errors via factory.** `gantry_error({ code, message, cause })` — never `throw new Error("...")` for domain failures.
- **Rich messages.** Every error names the code, the offending field or file, and, when possible, the fix.

## Comments

- **Default to none.** Code should read without them. Good names beat clever prose.
- **Comment the "why" when it's hidden.** A subtle invariant, a workaround for a known bug, an order that would surprise a reader — those warrant one short line. "What" belongs in the identifier.
- **Never reference the task, PR, or ticket** in the code. Those belong in commit messages.
- **No TODOs committed.** If it's worth doing, track it in `docs/lessons.md` or an ADR. Checked-in TODOs rot.

## Exports and imports

- **Named exports only.** No `export default` anywhere except the `gantry.config.ts` user file (where it is the contract).
- **One public entry per package (`src/index.ts`).** Internal modules are not consumed across package boundaries.
- **Import by package name, not relative path, across packages.** Within a package, relative imports are fine.
- **Stable ordering.** External imports first, then `@gantry/*`, then relative. No side-effect imports outside `src/index.ts`.

## Function composition

- **Prefer explicit pipelines to nested calls.** A `const x = f(a); const y = g(x)` sequence is easier to step through than `g(f(a))`.
- **Async: `await` over `.then`.** Top-level orchestration is sequential and readable; parallelism is explicit with `Promise.all`.
- **No `async` functions that never `await`.** Drop the `async` if it is not used.

## Records and tuples

- **Prefer records with named fields over positional tuples.** Exception: return values of `[ok, err]` Go-style helpers where the pattern is established at the call site.
- **Readonly by default.** `ReadonlyArray`, `readonly` fields on records that downstream code should not mutate.

## State and mutation

- **Mutate local, return fresh.** Within a function, mutate a local; across function boundaries, prefer returning a new record.
- **`task_state` is updated by pure transitions.** The orchestrator applies the transition; only `@gantry/storage` writes it.

## Commit style

- **Conventional-ish prefixes, scoped to the package.** Examples: `core: add orchestrator`, `cli: wire doctor command`, `docs: document escalation hooks`. Prefix is the package or area, lowercase, followed by a colon and imperative verb.
- **One scoped change per commit.** If a commit message needs the word "and", split it.
- **Body when it helps.** If the why isn't in the title, add a short paragraph. Never required.
- **Trailer for breaking changes** only when intentional: `BREAKING CHANGE: <what>`.

## Testing style

- **Small, focused tests.** One behavior per `test()`. Shared setup via factory helpers, not `beforeEach` when avoidable.
- **Name tests by behavior, not function.** `"returns escalated when all retries fail"` beats `"test_run_task"`.
- **Arrange-act-assert, one act.** If a test has two "when then" pairs, split it.
- **Assert at the behavior level, not the implementation level.** Don't test private internals.

## Prompts

- **Cold-readable.** A prompt should be understandable by a new reader in under two minutes without additional context. Lead with the role, the single goal, and the output contract.
- **Short.** Built-in prompts stay under 2000 tokens. Longer means the role has too much responsibility.
- **Concrete over abstract.** One worked example beats three bullet points of guidance.
- **Output contract declared at the end.** The last paragraph of every role prompt names exactly what the model must produce.

## Configuration

- **Defaults should just work.** Every config field has a sensible default. Users should be able to drop `gantry.config.ts` with just providers declared and have a runnable task.
- **Import over JSON.** `gantry.config.ts` is TypeScript for a reason; allow users to compose values from env.

## Logging

- **Event-first, not line-first.** Prefer one structured JSON event per state change over multi-line logs.
- **User-facing output is terse.** One-line status updates by default; `--verbose` for more.

## Naming

- **Verbs for functions, nouns for records.** `run_task`, `create_sandbox`, `task_state`, `role_output`.
- **Expand abbreviations unless domain-standard.** `config` over `cfg` except where `cfg` is already ubiquitous (provider internals).
- **Event names in the past or present continuous.** `on_verifier_fail`, `on_rule_proposed`. Never `verifierFailed`.

## Dependencies

- **Minimize.** Every added dependency is a choice the team will live with. Prefer a 30-line helper over a package.
- **Prefer the smallest thing that works.** No "batteries-included" libraries when a single function would do.
- **Pin runtime deps; range-pin devDeps.** Exact versions in `dependencies`, caret-ranges in `devDependencies`.

## Files and modules

- **One public concept per file.** If you're tempted to add a second, ask whether it should live next door instead.
- **Keep `index.ts` thin.** Re-exports only. Logic lives in siblings.

## Deviations

When a concrete reason forces a deviation from any taste entry, note it in the phase's handoff with the reason (e.g., "used a default export in `config/index.ts` because Node's dynamic import resolves default export as the config value"). Deviations are expected occasionally; silent drift is not.
