# Changelog

## v0.1.0 — scaffold ready for ridgeline build — 2026-04-17

### Added
- Initial pnpm workspace scaffold (inherited from Trailhead) with `apps/`, `packages/`, `tools/`, `tools/ast-grep/rules/`, `docs/`, and `templates/`.
- `pnpm check` pipeline wiring tsc, oxlint, ast-grep, knip, fallow, agnix, and vitest.
- Claude Code skills for repo workflows: `add-package`, `propose-ast-grep-rule`, `mine-ast-grep-rules`, `post-friction-lesson`, and `version` for cutting releases.
- `docs/scaffold.md` synthesizing the inherited scaffold architecture (four-folder model, check pipeline, linter layering, task-handoff protocol).

### Changed
- Root package renamed from `trailhead` to `gantry` (private, v0.1.0).
- Removed example stubs (`apps/example-cli`, `packages/example-lib`); root tsconfig reseeded on `packages/config` as the sole reference until `packages/core` lands.
- Scaffolder templates moved from `templates/` to `tools/scaffold/templates/`. `templates/` is now reserved for Gantry runtime profiles (`local-ollama`, `claude-default`, `hybrid` per the v0.1 spec).
- `@repo/config/vitest/base` updated to `ViteUserConfig` (vitest 4 renamed the export).

### Removed
- Visual/accessibility tooling (`tools/visual/`, `.claude/skills/add-visual-linting`, `.claude/skills/add-browser-mcp`) — Gantry v0.1 is a CLI/library with no UI; browser adapters are v0.2 per `.ridgeline/builds/gantry-v0.1/constraints.md`.
- Inherited `docs/monorepo.architecture.md` and `docs/task-protocol.md` — content synthesized into `docs/scaffold.md` against Gantry's own `.gantry/task/<id>/` layout.
