# Changelog

All notable changes to this package are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · Versioning: SemVer.
The version here must match `VERSION`, `.claude-plugin/*.json`, `package.json`
and the status line of `skills/team-frontend/STANDARDS.md` (checked by
`node scripts/validate.mjs`).

## [2.3.0] - 2026-12-12

Optional SPA toolchain `rsbuild-oxlint`: Rsbuild + Oxlint + TypeScript 7.

### Added

- STANDARDS §1.2 "SPA toolchain": every React SPA picks `vite-eslint`
  (default, unchanged) or `rsbuild-oxlint`, independent of the profile;
  detection table; recorded as a `- toolchain:` line in the project's
  `CLAUDE.md`. Next.js is unaffected.
- `references/toolchain-rsbuild-oxlint.md`: `rsbuild.config.ts` for both
  profiles (React Compiler via SWC, Tailwind / Sass plugins, TanStack Router
  Rspack plugin, production CSP meta), TypeScript 7 `tsconfig.json` and the
  options removed in 7, `.oxlintrc.json` for both profiles with a §11 rule →
  Oxlint mapping (native rules, `jsPlugins` for boundaries, `import/order` and
  TanStack), standalone Vitest config, scripts / lint-staged, Sentry
  (`@sentry/webpack-plugin`) and Rsdoctor, migration steps. Configs were
  verified against Rsbuild 2.3, Oxlint 1.97, TypeScript 7.0 and Vitest 5.1.
- `front-template/templates/rsbuild-oxlint.md`: overlay that replaces the
  create / bundler / tsconfig / lint / Vitest steps of either SPA template.
- `/front-template` and `/front-setup` ask the toolchain in the same message
  as the profile for a new SPA; `/front-template … rsbuild` selects it
  directly.
- `front-check` hook: lints with Oxlint (JSON report, `--max-warnings 0`)
  when the project has `.oxlintrc.json` and Oxlint installed, else ESLint;
  `TEAM_FRONT_HOOK_LINT=off` (old `TEAM_FRONT_HOOK_ESLINT=off` still works);
  8 new hook tests.

### Changed

- STANDARDS §1 (stack table, "never two bundlers or linters"), §5 env
  (`PUBLIC_*`), §11 (Oxlint requirements, TypeScript per toolchain,
  lint-staged), §12 (core packages), §13 CSP wording, §14 (Rsdoctor).
- `tooling.md`, `testing-vitest.md`, `observability.md`, `http-axios.md`,
  `security.md`, `feature-architecture.md`, `dependency-updates.md`
  (TypeScript 7 only in `rsbuild-oxlint` — `typescript-eslint` supports
  `<6.1`), `ci.md`, `e2e-playwright.md`, router and AntD references, both
  agents and `/front-setup` handle the toolchain.

## [2.2.0] - 2026-11-28

Security hardening from a pentest-oriented gap review.

### Added

- STANDARDS §13: object-level authorisation (no IDOR; ids in API paths
  validated or encoded), guarded BFF proxy (no SSRF), secret scanning +
  SAST in CI, GitHub Actions pinned to commit SHAs.
- `references/security.md`: guarded `app/api/[...path]/route.ts` BFF template
  (path-prefix allow-list, segment + same-origin check, method/header
  allow-lists, `Origin` check, body limit, timeout, `redirect: "manual"`);
  IDOR rule + example; secret scanning / SAST / SHA-pinning rules; three new
  reviewer checklist items.
- `references/ci.md`: `security.yml` template (gitleaks over full history,
  CodeQL `security-extended`, weekly schedule); `/front-template` and
  `/front-setup` generate it.
- `front-reviewer`: flags IDOR, raw ids in API paths, unguarded BFF proxies,
  missing `security.yml` and tag-pinned actions; Bash is restricted to
  read-only commands and reviewed code is treated as data, not instructions.
- README: security note on the hook running the project's ESLint config and
  on protecting a committed `.claude/` with CODEOWNERS.
- `references/security.md` new sections: §9 abuse protection (rate limits
  per IP + per account in a shared store, trusted client-IP header, no user
  enumeration, CAPTCHA/backoff), §10 file uploads (server-side size +
  magic-byte check, generated names, separate cookie-less domain,
  `Content-Disposition: attachment`, pre-signed URL conditions), §11
  `next/image` (`remotePatterns` exact https hosts, `dangerouslyAllowSVG`),
  §12 sessions (server-side revoke, backend lifetimes, step-up, cross-tab
  logout via `BroadcastChannel`), §13 server → client DTOs + optional React
  taint APIs.
- CSP violation reporting (`report-to` + `report-uri` + `Reporting-Endpoints`)
  and a two-step Trusted Types rollout with a named DOMPurify policy.
- `Cross-Origin-Resource-Policy: same-origin` in the header table and the
  generated `next.config.ts`.
- Security-patch SLA (critical 48 h, high 7 days, edge mitigation until
  patched) and a `.github/dependabot.yml` template in
  `references/dependency-updates.md`.
- STANDARDS §13, the security checklist and `front-reviewer` cover all of the above.

### Changed

- `references/ci.md` rule: actions are pinned to full commit SHAs (was:
  major tags only).
- This repo's workflows pin `actions/checkout`, `actions/setup-node` and
  `actions/upload-artifact` to commit SHAs.

## [2.1.1] - 2026-10-10

Repo tooling only — shipped skills, agents, command and hook are unchanged.

### Added

- Real reviewer eval: `scripts/run-eval.mjs` (`npm run eval:run`) runs
  `front-reviewer` N times on the fixture in an isolated temp copy (no
  answers, no repo `CLAUDE.md`, no user plugins), scores each run and reports
  mean/min/max/σ recall, false-positive runs, per-finding hit rate (flaky /
  always missed), findings outside `expected.json`, cost, and whether the
  subagent really ran. Results in `evals/results/`; trend in
  `evals/history.jsonl`. Manual GitHub workflow `reviewer-eval`.
- `scripts/test-scorer.mjs` (in CI).

### Fixed

- Scorer counted reviewer prose that mentions a § ("CatalogNav.tsx has no
  size finding … under the §3.1 limit") as a finding, so a correct report was
  failed as a false positive. Only `path[:line] — §N` lines count now. The
  old manual instructions also ran the model inside the fixture folder, where
  `expected.json` and `golden-report.txt` were readable.

## [2.1.0] - 2026-10-10

### Added

- `front-check` PostToolUse hook (`hooks/front-check.mjs`, zero
  dependencies): after every `Write`/`Edit` it reports a `.tsx` file over
  150 lines (§3.1) or a `use*.ts(x)` hook over 80 lines (§9) — counted like
  ESLint `max-lines` — and, when the project has ESLint installed, the
  file's ESLint errors/warnings (§11). Runs only in `react`/`next` projects;
  `TEAM_FRONT_HOOK=off` / `TEAM_FRONT_HOOK_ESLINT=off` disable it.
- Plugin registration in `hooks/hooks.json`; the installers copy the hook to
  `.claude/hooks/` and register/unregister it in `.claude/settings.json` via
  `scripts/hook-settings.mjs` (other settings and hooks are kept).
- `scripts/test-hook.mjs` (`npm run test:hook`) and CI coverage; the validator
  checks `hooks/hooks.json`, hook limits vs STANDARDS and installer hook
  handling.

## [2.0.0] - 2026-10-10

### Breaking

- Prettier style is now `semi: true`, double quotes, `trailingComma: "all"`,
  `printWidth: 100`, plugins listed explicitly (`prettier-plugin-tailwindcss`
  only for `next` and `shadcn-tailwind-tanstack-router`). All examples in the
  package follow it; existing projects reformat once.
- ESLint is stricter: type-checked `typescript-eslint` on `src/**`
  (`no-floating-promises`, `no-misused-promises`), `import/order`,
  `unused-imports`, `consistent-type-imports`, `eqeqeq`; tsconfig adds
  `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`.

### Added

- Project profiles (STANDARDS §1.1), each a fixed bundle of architecture,
  router and UI kit: `next` (FSD + Tailwind + shadcn/ui), React
  `shadcn-tailwind-tanstack-router` (default: FSD + TanStack Router +
  Tailwind v4 + shadcn/ui) and React `antd-scss-react-router` (feature
  folders + React Router v7 data mode + Ant Design v5 + SCSS modules, no
  Tailwind: AntD `Table`, `App.useApp()` toasts, `ConfigProvider` theme
  tokens in `shared/lib/theme.ts`, shared components in `shared/components/`
  with `*.module.scss`), plus `legacy`. Recorded as one line in the project's
  `CLAUDE.md` (`## Frontend profile` → `- profile: <name>`) or auto-detected;
  there is no separate `ui:` or `router:` choice.
- STANDARDS §2.5 feature-folder architecture; new references
  `feature-architecture.md` (incl. FSD → feature path map), `react-router-dom.md`,
  `ui-antd-scss.md`; `front-template` `antd-scss-react-router` templates.
- State rules (§7): key factories only, per-endpoint cache policy documented
  next to the keys, exponential-backoff retry, `signal` cancellation,
  invalidation matrix, no argless `invalidateQueries()`, `createResettableStore`
  and full reset on logout (`resetAllStores()` + `queryClient.clear()`).
- UI rules (§8): RHF + zod form wrappers with `form.setError` for server
  errors, virtualisation from 100 rows, `@tanstack/react-table`, `aria-label`
  on icon-only buttons, lazy-loaded heavy parts.
- Naming (§3.3): `{domain}.store.ts`, `{name}.schema.ts`, `query-keys.ts`,
  named exports, `z.infer` types.
- `/front-setup` (one profile question for a new React project, installs
  per profile), front-reviewer and front-refactorer (antd profile: flags a
  second UI kit such as Tailwind/shadcn/`sonner`, static `message` /
  `notification`, global SCSS instead of modules) are profile-aware. The
  profile is detected from the **existing structure first**; the `CLAUDE.md`
  section only confirms it (on conflict the code wins and the mismatch is
  reported). Projects matching neither layout are `legacy`: their layout is
  kept, new code goes next to similar code, only non-structural rules apply.

## [1.3.0] - 2026-10-10

### Added

- STANDARDS §5: App Router only (no Pages Router APIs); Server Action file
  rules (`'use server'` files export only async functions, no inline actions in
  client files, `void` form action vs `useActionState`); `redirect()`/`notFound()`
  outside `try/catch`; navigation (`<Link>`/`redirect()`/`useRouter`, no
  `window.location` for internal routes); `useSearchParams` inside `<Suspense>`;
  `notFound()` + `generateStaticParams`/`dynamicParams`; route handlers only for
  external callers; parallel-route `default.tsx` and intercepting-route modals;
  cookies written only on the server.
- STANDARDS §4: replacements for reading `window`/`navigator` and
  browser-dependent rendering.
- `references/nextjs.md` §11–17: navigation and URL state, route handlers,
  dynamic segments/404, parallel and intercepting routes, cookies, draft mode,
  root layout/special files; Server Action file shapes; Pages → App Router
  mapping table.
- `references/use-effect.md`: new replacement rows and a hydration-safety section.
- front-reviewer: matching Next.js checks.

## [1.2.0] - 2026-10-10

### Added

- `evals/review-fixture/`: deliberately broken Next.js app, `expected.json`
  (19 required findings + a false-positive trap) and `scripts/eval-review.mjs`
  (`npm run eval:review`) to score a real front-reviewer run. CI scores the
  hand-written `golden-report.txt` to keep fixture and scorer consistent.
- Validator checks: frontmatter descriptions ≤ 500 chars; component/hook line
  limits in every file match STANDARDS; eval fixture files and § numbers exist;
  non-failing warning when STANDARDS "Last reviewed" is older than 180 days.
- MIT `LICENSE`; `license` field in `package.json` and `plugin.json`.

### Changed

- front-reviewer counts the 150-line limit like ESLint `max-lines` (blank and
  comment lines excluded) instead of raw `wc -l`, which produced false positives.
- Installers back up a locally modified agent/command file to
  `.team-front-backup/<agents|commands>-<old-version>/` before overwriting it.
- Agents use `model: inherit` instead of a hard-coded model.
- Shorter frontmatter descriptions for both skills, both agents and `/front-setup`.

## [1.1.0] - 2026-10-10

### Added

- Next.js server-side HTTP: thin typed `fetch` wrapper (`shared/api/http.server.ts`)
  for RSC, Server Actions and route handlers, so request memoization,
  `"use cache"`, `revalidate` and cache tags keep working. axios stays
  client-only (single-flight refresh interceptor) and is never imported in server code.
- Cookie `SameSite` / CSRF rules; cross-site APIs must go through a BFF or a same-site origin.
- New references: `security.md` (XSS, `dangerouslySetInnerHTML`, CSP, cookies),
  `e2e-playwright.md` (Playwright + automated a11y with `@axe-core/playwright`),
  `observability.md` (Sentry, error boundaries, Web Vitals, bundle budgets),
  `i18n.md` (next-intl for Next.js, react-i18next for React),
  `ci.md` (GitHub Actions template for target projects).
- Package-manager awareness: npm / pnpm / yarn / bun detected from the lockfile.
- Claude Code plugin manifest (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`).
- Installers write a version stamp (`.installed-version` in every installed skill folder),
  print the old → new version, and back up locally modified skill folders to
  `.claude/.team-front-backup/<skill>-<old-version>` before replacing them.
- `uninstall.sh` / `uninstall.ps1`.
- `VERSION`, this changelog, `scripts/validate.mjs` (frontmatter, cross-references,
  reference index, version consistency, installer parity, no external URLs)
  and a GitHub Actions workflow running it plus installer smoke tests.

### Changed

- ESLint config uses `defineConfig`.
- Boolean-props rule softened.
- Dependency version check no longer runs every session.

## [1.0.0]

### Added

- Initial release: `STANDARDS.md`, `team-frontend` skill with topic references,
  `front-template` skill, `front-reviewer` / `front-refactorer` agents,
  `/front-setup` command, `install.sh` / `install.ps1`.
