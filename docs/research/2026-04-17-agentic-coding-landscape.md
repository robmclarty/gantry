# Agentic coding landscape — April 17, 2026

Point-in-time research scan of TS/Node agentic coding practice, feedback tooling, visual linting, and harness engineering. This is archaeology, not operational doctrine — don't load it into agent context. Use `CLAUDE.md` and `docs/architecture.md` for that.

Scope: state of the art as of the date in the filename. Revisit every 3–6 months; the field is moving fast enough that specific tools and numbers will drift.

---

## Part 1 — Agentic coding best practices & feedback tooling

### Conventions stabilizing

- **AGENTS.md** consolidated the fragmented `.cursorrules`/`CLAUDE.md`/`.windsurfrules` landscape in 2025 under an open format stewarded by the Agentic AI Foundation (Linux Foundation). Claude Code still reads `CLAUDE.md` natively; most teams ship a thin `AGENTS.md` that re-exports it for Cursor/Codex/Windsurf/Gemini CLI portability.
- **"Harness engineering"** formalized as a discipline (Hashimoto, Feb 2026; OpenAI, Feb 11 2026; Martin Fowler writeup, Apr 2 2026). See Part 3 for the deep dive.
- Empirical finding widely cited: feedback-loop effectiveness decays roughly exponentially across iterations. Treat as folk wisdom (no peer-reviewed paper found using that framing for agent loops specifically), but practice bears it out.

### TS/Node feedback stack — 2026

| Layer | Leader | Notes |
|---|---|---|
| Type-check | **tsgo / TS 7** preview | 10× build, 30× type-check, ~3× less RAM. TS 6.0 shipped Mar 23 2026 as the final JS-based release; TS 7 stable targeted mid–late 2026. Usable today via `npx tsgo`. |
| Linter | **oxlint** | 50–100× faster than ESLint, ~500k weekly DLs, ~300 rules. Pair with **tsgolint** (covers 59/61 typescript-eslint type-aware rules). |
| Linter alt | **Biome v2 "Biotype"** | First JS/TS linter with type-aware rules that don't need tsc (infers over `.d.ts` including transitive deps). ~2× slower than oxlint, richer ruleset. |
| Legacy | **ESLint 10** (Apr 2026) | Flat config mandatory; eslintrc removed. |
| Structural | **ast-grep** | The 2026 standard for agent-authored rules. Ships `llms.txt` docs + `ast-grep-mcp` server. CodeRabbit's "deterministic grounding" uses it to ground LLM review. |
| Security-structural | **Semgrep** | MCP server + Cursor/Claude Code/Windsurf hooks (Mar 2026). Cross-file dataflow niche vs ast-grep. |
| Dead code | **knip 6.4** | Default. ts-prune in maintenance. |
| Dead code (fast) | **fallow** | Rust, Oxc parser, 5–41× faster than knip, first-class MCP server, agent-native. |
| Agent-config lint | **agnix** | 399 rules for `CLAUDE.md`/`AGENTS.md`/`SKILL.md`/hooks/MCP; LSP + IDE plugins; `--fix-safe`. |
| Policy-as-code | **ast-grep YAML** | Lightest way to declare "no classes / snake_case only / no cross-workspace relative imports" without writing an ESLint plugin. Biome/oxlint don't expose custom-rule YAML. |

### Formatting (aside)

Token tokenizers benefit slightly from consistent whitespace, but the effect is small. For setups without Prettier that rely on oxlint + ast-grep for structural style, adding a formatter is mostly overhead. Biome's formatter is the lowest-overhead option if drift becomes a problem.

---

## Part 2 — Visual linting

### Web UI visual regression

Commercial: **Applitools Eyes** (Visual AI, 10.22 Jan 2026 adds Storybook addon + Figma-to-prod diff), **Chromatic** (Storybook-native), **Percy** (BrowserStack, maintained, slower). OSS-friendly: **Argos CI** (Playwright-native, CI-check-first), **Lost Pixel** (OSS+SaaS hybrid), Playwright's built-in `toHaveScreenshot()`, Vitest Browser Mode visual regression (shipped 2025).

### AI-powered visual critique

Fastest-moving, least-consolidated category. **Builder.io Visual Copilot / Fusion** runs inside Cursor/Windsurf. **v0.app**'s "Check work" feature does agentic implementation comparison. **Galileo AI → Google Stitch** (acquired May 2025). **Uizard → Miro** (acquired May 2024). No dominant OSS wrapper for "Claude/GPT vision critiques my UI" — the pattern people ship is Playwright MCP → screenshot → vision model → agent prompt.

### Design-system / layout linting

Enforcement moved to Tailwind v4's `@theme` CSS-first tokens + Figma Variables. **Tokens Studio** (with `tokens:validate` CI step) and the **TokenOps** Figma plugin are the 2026 picks. Tailwind v4's `@theme` makes "is this class a token?" mechanically decidable — cheap oxlint/ast-grep rule territory.

### Accessibility (visual layer)

**axe-core** still powers Lighthouse/Cypress/Storybook/DevTools. Deque shipped **axe Assistant** + **Intelligent Guided Tests** to push past the ~30–40% automated-WCAG ceiling. **Evinced** does AI + computer-vision a11y with flow-level checks. Pa11y + Lighthouse CI still fine for smoke. WCAG 3.0 has no automated tooling yet. Warning: AI a11y auto-fixes frequently green the scanner without fixing intent.

### CSS / HTML static visual-intent

**stylelint** v17.8.0 (Apr 15 2026) remains the only credible CSS linter. **Project Wallace `@projectwallace/css-analyzer`** (v9.3.0) gives complexity/specificity/token-adherence metrics for delta-based CI gates.

### Game / canvas / WebGL

**modl.ai** (black-box AI testers that read the screen). **Regression Games** (Unity-focused). **GameDriver** (scripted Unity/Unreal). **GodotTestDriver + Gut** for Godot. Browser canvas/WebGL has no dedicated tool — Playwright screenshots with high-tolerance pixel diff or Applitools.

### Agent-visible UI feedback (where the field is moving)

- **Microsoft Playwright MCP** — de facto protocol. `browser_take_screenshot`, `browser_navigate`, `browser_resize`, plus an accessibility-tree snapshot mode **10–100× cheaper than shipping PNGs to a vision model**. Default-wired into GitHub Copilot Coding Agent.
- **`@playwright/cli`** (early 2026) — ~4× token reduction vs MCP; better for filesystem-based agents (Claude Code, Codex CLI).
- **Vercel `agent-browser`** (Vercel Labs, early 2026) — Rust CLI, Chrome DevTools Protocol direct, compact "snapshot + refs" page representation with stable `[ref=e1]` IDs. Vercel claims ~93% token reduction vs Playwright MCP. Tradeoff: semantically richer but less reproducible failures. Repo: <https://github.com/vercel-labs/agent-browser>. Not to be confused with "Vercel Agent" (a separate code-review product).
- **Anthropic Computer Use** — general screenshot-and-click, not UI-test-specific.
- No W3C-style "agent sees UI" spec beyond MCP.

### What to try first for visual feedback (April 2026)

1. Playwright MCP (or agent-browser) + Playwright's built-in `toHaveScreenshot()`.
2. Argos CI on top for human-approval review UI.
3. `@axe-core/playwright` on the same Playwright traces.
4. stylelint + `@projectwallace/css-analyzer` for CSS-metric gates.
5. Chromatic only if Storybook-heavy.

Skip: Applitools (enterprise pricing); OSS "Claude-vision critiques my UI" tools (unconsolidated — build a thin screenshot-to-vision loop if needed).

---

## Part 3 — Harness engineering

### Three layered definitions (early 2026)

- **Hashimoto, Feb 5 2026** ([mitchellh.com/writing/my-ai-adoption-journey](https://mitchellh.com/writing/my-ai-adoption-journey)) — operational: "anytime you find an agent makes a mistake, take the time to engineer a solution such that the agent never makes that mistake again." Two mechanisms: `AGENTS.md` (implicit prompting) and programmed tools. Every line in his Ghostty `AGENTS.md` traces to a specific past failure.
- **OpenAI, Feb 11 2026** — discipline: "what capability is missing, and how do we make it both legible and enforceable for the agent?" Internal case: 5 months, ~1M LOC, 1,500 merged PRs, zero hand-written code. Mandatory dependency layering **Types → Config → Repo → Service → Runtime → UI**, enforced by mechanical rules + structural tests.
- **Fowler / Böckeler, Apr 2 2026** ([martinfowler.com/articles/exploring-gen-ai/harness-engineering.html](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)) — taxonomy:
  - **Guides (feedforward)**: rules files, types, templates, architecture layering.
  - **Sensors (feedback)**: tests, linters, AI judges — with error output *optimised for LLM consumption*.
  - Each splits into **computational** (deterministic, fast, reliable) and **inferential** (LLM judge, slow, noisy).
  - **Harness templates** = pre-bundled guides+sensors for a stack. Teams will choose stacks partly by which harness exists.

**Empirical punchline:** changing *only the edit tool format* in the harness lifted Grok Code Fast 1 from 6.7% → 68.3% on 180 React bug-fix tasks across 16 models ([blog.can.ac/2026/02/12/the-harness-problem/](https://blog.can.ac/2026/02/12/the-harness-problem/)). Harness matters more than model.

### Spotify Honk — canonical case

**QCon London 2026** talk: "Rewriting All of Spotify's Code Base, All the Time" by Jo Kelly-Fenton and Aleksandar Mitic. Blog trilogy on `engineering.atspotify.com`:

- **Part 1 — "1,500+ PRs Later"** (Nov 2025): evolved from Fleet Management (deterministic transforms, ~50% of Spotify's PRs since mid-2024) to Honk, a CLI that delegates to agents, runs format/lint via local MCP, uses LLM-as-judge on diffs, logs to GCP, traces in MLflow. 60–90% time savings on migrations.
- **Part 2 — "Context Engineering"** (Nov 2025): switched from homegrown loop to Claude Code. Six prompt principles (tailor, state preconditions, concrete examples, verifiable goals, single changes, solicit agent feedback). Tiny tool surface: verification + git + allowlisted bash. **No code search or docs tools** — context is embedded in prompts.
- **Part 3 — "Predictable Results Through Strong Feedback Loops"** (Dec 2025): verifiers **auto-activate on component fingerprints** (e.g., `pom.xml` triggers Maven verifier). Layers: format → build → test → LLM-as-judge. Judge vetoes ~25% of thousands of sessions; when vetoed, agents course-correct ~50% of the time. Three failure modes: no PR (minor), PR fails CI (frustrating), PR passes CI but functionally wrong (trust-eroding).

**Scaling numbers:** 1,000 merged PRs in 3 months (six months prior to QCon) → 1,000 merged PRs every 10 days by QCon. Fleet migrations: ~a year → under a week for 70%; the remaining 30% is stubborn edge cases.

**The architectural move to steal:** *separate agent runtime from verification runtime*. Honk pushes to a branch, calls a verification service that abstracts CI, waits for green, and **only opens the PR after validation passes**.

**Also notable:** Spotify *removed* the LLM-as-judge layer in some paths because newer models made the simpler verification sufficient. **The harness depreciates as models improve** — plan to revisit every 3–6 months.

### Async semantic / AI checks

Pattern: **queue → inferential check → structured comment**, off the hot loop, layered on deterministic CI.

- **CodeRabbit "deterministic grounding"** ([blog](https://www.coderabbit.ai/blog/ai-native-universal-linter-ast-grep-llm)): ast-grep extracts concrete symbols; those become RAG context for an LLM review pass. Rules in [ast-grep-essentials](https://github.com/coderabbitai/ast-grep-essentials).
- **Greptile v3/v4**: agent-based review against a persistent codebase graph. 82% catch rate vs CodeRabbit's equivalent, but 11 false positives vs 2.
- **Graphite Agent**: ties AI review to stacked-PR workflow so each diff is small enough to review reliably.
- **Semgrep Multimodal (Mar 2026)**: rule engine + LLM reasoning + "Memories" (persisted triage decisions). 8× more true positives, 50% less noise than foundation-model-only review.

SARIF is standard, but error messages should be rewritten for LLM consumption: name the violated rule, show the fix exemplar inline, link to the rationale.

### Self-evolving lint rules

**ast-grep formalized this** in ["Journey to AI Generated Rules"](https://ast-grep.github.io/blog/ast-grep-agent.html): understand request → write example snippet → generate rule → test against example → run against codebase. First attempt (DSPy, fixed pipeline) failed. Working version: plain prompt-over-MCP plus a human-readable manual. The author was blunt: OpenAI o3 *"hallucinated with wild abandon, inventing syntax that looked more like CodeQL or jscodeshift"* — the fix was the manual, not the framework.

Semgrep equivalent: Multimodal **Memories** — natural-language triage decisions the tool learns from rather than explicit rule proposals. Augment's Rules system has three types: `always_apply`, `agent_requested`, `manual`.

### Alternatives to long fix-retry loops

1. **Pre-commit backpressure.** Cognition's **Devin 2.2** runs "Devin Review Autofix" — plans, codes, reviews its own output, fixes, *all before opening the PR*. Honk's verifier-gated PR is the same pattern.
2. **Task decomposition.** Cognition internal: "large-scale challenges should be broken into smaller, isolated tasks across separate sessions." 659 Devin PRs merged per week.
3. **Planner / Generator / Evaluator triad.** Anthropic's ["Harness design for long-running application development"](https://www.anthropic.com/engineering/harness-design-long-running-apps): three agents with structured file handoffs and Playwright-driven evaluation. *"Separating the agent doing the work from the agent judging it proves to be a strong lever."*
4. **Context resets + handoff artifacts.** Anthropic's ["Effective harnesses for long-running agents"](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents): Initializer agent + Coding agent, JSON feature list with failing flags until verified, `claude-progress.txt`, `init.sh` for end-to-end bringup. Tests may never be deleted.
5. **Budget-bounded retries with escalation.** Cap at 3; on the 4th, escalate — human review or a more capable model with full context.

### Framework landscape (TS-first)

| Layer | Options | Notes |
|---|---|---|
| Durable workflow | **Trigger.dev**, Inngest, Temporal | Trigger.dev = TS-first, no step timeout, HITL built-in. Inngest = event-driven serverless. Temporal = most mature enterprise; [OpenAI Agents SDK + Temporal integration](https://temporal.io/blog/announcing-openai-agents-sdk-integration) first-party. |
| Agent runtime | **Claude Agent SDK**, Mastra, LangGraph | Agent SDK described by Anthropic as *"a powerful, general-purpose agent harness adept at coding"*. Mastra = TS-native (22k stars, 1.8M monthly DLs by Feb 2026). LangGraph = graph-as-state, Python-first. |
| Sandbox | **E2B**, Daytona, Modal | E2B = Firecracker microVM per session, purpose-built for coding agents. Daytona = Docker, 27–90ms provision. Modal = Python-leaning, huge scale. |

**Winning coding-agent stack in 2026:** Claude Agent SDK (or Mastra) on Trigger.dev, E2B for sandboxing, ast-grep for structural rules, Honk-style verifier service separated from agent runtime.

### Apps + games factory — public state

- **Apps:** OpenAI's internal 5-month / 1M-LOC / 1,500-PR build. Spotify Honk (migrations). Cognition on itself (659 PRs/week). No public greenfield app factory at Honk maturity.
- **Games:** much thinner. Unity GDC 2026 AI beta ("prompt full casual games into existence"). Roblox agentic Planning Mode (Apr 17 2026). Godot in-editor agents (Ziva, GDCogniAI). BCG: ~50% of studios use AI in dev; GDC survey: AAA at 78%.

**Verdict:** no public game factory at Honk maturity. Behaviour sensors are Fowler's *least* mature category; Playwright-style evaluators don't generalize to gameplay. Working shape: Planner/Generator/Evaluator with **headless build sensors** (Unity batchmode, Godot `--headless`), **deterministic input-replay fixtures** as tests, human-in-loop for feel.

### Minimum-viable harness recipe

Dependency order:

1. **Harden sensor output.** Rewrite every check error for LLM consumption: name the rule, show fix exemplar inline, link to rationale. Each ast-grep rule's `message` carries a literal code example.
2. **Split agent runtime from verification runtime** (Honk's key move). Verifier service exposes `check` + `test` + headless smoke over a local endpoint.
3. **Planner / Generator / Evaluator triad.** Planner → JSON feature list. Generator → implements. Evaluator → runs verifier + browser tests. Handoff via files.
4. **Durable workflow: Trigger.dev.** Wrap tasks; free retries/checkpoints; streams progress.
5. **Agent runtime: Claude Agent SDK** (or model-agnostic equivalent — see separate Gantry plan).
6. **Sandbox: E2B.** Firecracker per task.
7. **Bound the fix loop.** 3 retries per failure class; on 4th, escalate (draft PR for review, or bigger model with full context).
8. **Close the rule-learning loop.** Verifier catches the agent "should have known" auto-fire rule proposals; ship rule in the same PR as the fix.
9. **Async semantic reviewer last.** CodeRabbit or home-grown ast-grep-grounded critique. Off the hot loop.
10. **Games deferral.** Same pipeline with engine-headless build sensor and input-replay fixtures. Revisit in 6 months.

Steps 1–3 compound the existing stack without new infra. Steps 4–6 add async/durable. Steps 7–9 are Honk-grade hardening.

---

## Caveats

- OpenAI's harness-engineering page returned 403 during research; numbers relayed via InfoQ.
- The "exponential decay of feedback-loop effectiveness" is widely repeated but no primary paper uses that exact framing for agent loops.
- No branded "verified by construction" framework in 2026 — practice exists as Zod-at-boundary + strict types + schema-first codegen.
- No public greenfield game factory at Honk maturity.

## Key sources

- [Hashimoto — My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey)
- [Fowler/Böckeler — Harness Engineering taxonomy](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)
- [Augment — Harness Engineering practitioner synthesis](https://www.augmentcode.com/guides/harness-engineering-ai-coding-agents)
- [can.ac — The Harness Problem empirical study](https://blog.can.ac/2026/02/12/the-harness-problem/)
- [Spotify Honk Part 1](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- [Spotify Honk Part 2](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2)
- [Spotify Honk Part 3](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)
- [QCon London 2026 — Spotify talk](https://qconlondon.com/presentation/mar2026/rewriting-all-spotifys-code-base-all-time)
- [Anthropic — Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Cognition — Introducing Devin 2.2](https://cognition.ai/blog/introducing-devin-2-2)
- [ast-grep — Journey to AI Generated Rules](https://ast-grep.github.io/blog/ast-grep-agent.html)
- [CodeRabbit — AI Native Universal Linter](https://www.coderabbit.ai/blog/ai-native-universal-linter-ast-grep-llm)
- [Semgrep — Introducing Multimodal](https://semgrep.dev/blog/2026/attackers-cant-have-all-the-advantage-introducing-semgrep-multimodal/)
- [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp)
- [Vercel Labs agent-browser](https://github.com/vercel-labs/agent-browser)
- [agent-browser vs Playwright MCP](https://www.morphllm.com/agent-browser-vs-playwright-mcp)
- [Claude Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Mastra](https://mastra.ai/)
- [Trigger.dev](https://trigger.dev/)
- [E2B](https://e2b.dev/)
- [oxc benchmarks](https://oxc.rs/docs/guide/benchmarks)
- [Biome v2 release](https://biomejs.dev/blog/biome-v2/)
- [Socket — Oxlint type-aware preview](https://socket.dev/blog/oxlint-type-aware-linting-preview)
- [Microsoft — 10x Faster TypeScript](https://devblogs.microsoft.com/typescript/typescript-native-port/)
- [knip — Comparison & Migration](https://knip.dev/explanations/comparison-and-migration)
- [fallow](https://github.com/fallow-rs/fallow)
- [agnix](https://github.com/agent-sh/agnix)
