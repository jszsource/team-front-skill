# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A distributable Claude Code package (Markdown content; the only code is the Node validator and the install/uninstall scripts) encoding the team's frontend standards for Next.js (App Router, FSD) and React SPAs in two fixed profiles: `shadcn-tailwind-tanstack-router` (FSD + TanStack Router + Tailwind v4 + shadcn/ui, default) and `antd-scss-react-router` (feature folders + React Router + Ant Design v5 + SCSS modules, no Tailwind), each on one of two SPA toolchains (STANDARDS §1.2): `vite-eslint` (Vite + ESLint + TypeScript 5, default) or `rsbuild-oxlint` (Rsbuild + Oxlint + TypeScript 7). It is installed either as a Claude Code plugin or copied into a target project's `.claude/` directory; it is not itself a frontend app.

## Install / try it locally

```bash
bash install.sh [target-.claude-dir]                          # default ./.claude
powershell -ExecutionPolicy Bypass -File install.ps1 [-Target <dir>]
bash uninstall.sh [target-.claude-dir]
powershell -ExecutionPolicy Bypass -File uninstall.ps1 [-Target <dir>]
node scripts/validate.mjs                                     # package QA (npm run validate)
node scripts/test-hook.mjs                                    # front-check hook + settings.json merge tests (npm run test:hook)
node scripts/run-eval.mjs [--runs N] [--model M]              # real front-reviewer eval: N runs, scored, appended to evals/history.jsonl (costs money)
node scripts/eval-review.mjs <report.txt>                     # score one front-reviewer report (evals/README.md)
node scripts/test-scorer.mjs                                  # scorer unit tests
```

As a plugin: `/plugin marketplace add <path-or-git-url>` then `/plugin install team-front-skill@team-front` (commands become `/team-front-skill:<name>`).

Installers copy `skills/*/` (replacing each skill folder wholesale, after backing up a folder that differs to `<target>/.team-front-backup/<skill>-<old-version>`), write `VERSION` to `<skill>/.installed-version`, and copy `agents/*.md`, `commands/*.md` and `hooks/*.mjs` (a differing installed file is first backed up to `<target>/.team-front-backup/<agents|commands|hooks>-<old-version>/`), then register the hook in `<target>/settings.json` via `node scripts/hook-settings.mjs add` (uninstall: `remove`). Uninstallers remove exactly the shipped items and keep backups. Keep `install.sh`/`install.ps1` and `uninstall.sh`/`uninstall.ps1` behaviourally identical; if you add a skill, agent, command or new top-level content directory, update all four (the validator checks uninstallers name every shipped item). `.gitattributes` keeps `*.sh` LF and `*.ps1` CRLF.

## Architecture

- `skills/team-frontend/STANDARDS.md` — **single source of truth** (§1–§16; §16 is the Definition of Done). Everything else enforces what is written here. Version/status line at the top.
- `skills/team-frontend/SKILL.md` — auto-applied skill: Step 0 detects mode from `package.json` (`next` → Next.js, `react` only → React) and the React profile (detected from the existing structure first; the target project's one-line `CLAUDE.md` `## Frontend profile` section — `- profile: <next|shadcn-tailwind-tanstack-router|antd-scss-react-router|legacy>` — only confirms; STANDARDS §1.1), package manager, tooling, structure (version check only on setup/request), then routes to the topic files via its **Reference index** (must list every file in `references/` — validator-enforced).
- `skills/team-frontend/references/*.md` — detailed rules + code templates per topic (FSD, feature-folder architecture + FSD→feature path map, components, useEffect, patterns, HTTP axios + serverFetch, security, state, routers (TanStack Router, React Router), Next.js, UI (shadcn, Ant Design + SCSS), testing, E2E, observability, i18n, tooling, CI, deps, smells).
- `skills/front-template/` — `/front-template` skill; `SKILL.md` maps arguments (`react`, `react-shadcn`, `react-antd`, `next`, `project`, `entity|feature|widget|view`, `component`) to file templates in `templates/` (`project.md`, `slices.md`, `component.md` for FSD; `antd-scss-react-router.md` for the `antd-scss-react-router` profile; `rsbuild-oxlint.md` = toolchain overlay replacing the create/bundler/lint/tsconfig/Vitest steps of either SPA template; rules in `references/toolchain-rsbuild-oxlint.md`).
- `agents/front-reviewer.md` (read-only review) and `agents/front-refactorer.md` (edits, keeps tests green) — subagents that read STANDARDS + specific references and cite STANDARDS § numbers.
- `commands/front-setup.md` — `/front-setup [audit-only]` slash command.
- `hooks/front-check.mjs` — zero-dependency PostToolUse hook (Write/Edit/MultiEdit): `.tsx` > 150 / `use*.ts(x)` > 80 code lines and the project's linter on the edited file (Oxlint JSON report if `.oxlintrc.json` + `node_modules/oxlint`, else ESLint if installed) → exit 2 with feedback to Claude. Its `COMPONENT_MAX_LINES`/`HOOK_MAX_LINES` must match the STANDARDS smells row (validator-enforced). `hooks/hooks.json` registers it for plugin installs (`${CLAUDE_PLUGIN_ROOT}`); `scripts/hook-settings.mjs` does it for copy installs. Tests: `scripts/test-hook.mjs`.
- `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` — plugin manifest and single-plugin marketplace (`team-front-skill@team-front`).
- `VERSION`, `CHANGELOG.md`, `package.json` (only for `npm run validate`).
- `scripts/validate.mjs` — zero-dependency checks: frontmatter (descriptions ≤ 500 chars), cross-references, reference index, version consistency, installer parity, component/hook line limits matching the STANDARDS smells row, eval fixture consistency, no external URLs in rule text; warns (non-failing) when STANDARDS "Last reviewed" is > 180 days old. `.github/workflows/validate.yml` runs it plus the hook tests, installer smoke tests and the eval scorer on `golden-report.txt`.
- `evals/review-fixture/` — deliberately broken Next.js app + `expected.json` (findings by file, § and keyword, plus `mustNotFlag` traps) + `golden-report.txt`; `scripts/run-eval.mjs` runs the real reviewer N times in a temp copy outside the repo (answers never copied), scores each run with `scoreReport` from `scripts/eval-review.mjs` (a finding = a `path[:line] — §N` line), writes `evals/results/` (gitignored) and appends to `evals/history.jsonl` (committed trend). Manual CI: `.github/workflows/eval.yml`. See `evals/README.md`. Not shipped by the installers. New fixture violation → update the fixture, `expected.json` and `golden-report.txt` together.
- `LICENSE` — MIT.

### Path conventions (easy to break)

- Agents and the command reference files by their **installed** path: `.claude/skills/team-frontend/...`, with a fallback for plugin installs (Glob `**/skills/team-frontend/STANDARDS.md`). Keep the `.claude/skills/` prefix — the validator resolves it to `skills/`.
- `front-template` references its sibling skill relatively: `../team-frontend/STANDARDS.md`, `../team-frontend/references/`.
- If you rename/move a file in `references/` or `templates/`, grep all of `skills/`, `agents/`, `commands/` for the old name. If you renumber a STANDARDS section, grep for `§`.

### Content rules

- All knowledge must be local: skills/agents explicitly forbid browsing external URLs, so don't add rules that depend on links (validator fails on URLs outside fenced code, except localhost/example.com).
- Frontmatter `description` fields drive auto-triggering — keep them specific when editing.
- Command examples are written with npm; rules say to translate to the detected package manager.

## Changing the standard

1. Edit `STANDARDS.md` first.
2. Update the matching file(s) in `references/` (and `front-template/templates/` if generated code changes; agents/command if a check changes). New reference file → add it to the SKILL.md Reference index.
3. Bump the version in **all** of: `VERSION`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `package.json`, the `> Status: **vX.Y.Z**` line of `STANDARDS.md`; add a `CHANGELOG.md` entry `## [X.Y.Z] - YYYY-MM-DD`.
4. Run `node scripts/validate.mjs` — it must pass.
