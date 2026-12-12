# Toolchain overlay `rsbuild-oxlint` (React SPA)

Use with **either** SPA profile when the toolchain is `rsbuild-oxlint`
(STANDARDS §1.2): Rsbuild instead of Vite, Oxlint instead of ESLint,
TypeScript 7. Run the profile's project template — `project.md` § A
(`shadcn-tailwind-tanstack-router`) or `antd-scss-react-router.md` § Project —
and replace only the steps listed below; every other step, file and rule
(in-place mode, providers, routes, HTTP client, stores, tests, Playwright,
husky, CI, Sentry, i18n) stays exactly as in the profile template. Rules and
the full configs: `../team-frontend/references/toolchain-rsbuild-oxlint.md`.

| Profile template step | Replaced by |
| --- | --- |
| "Create" (`npm create vite …` + installs) | § 1 below |
| `vite.config.ts` | `rsbuild.config.ts` (§ 2) |
| `tsconfig.app.json` / `src/vite-env.d.ts` | one `tsconfig.json` + `src/env.d.ts` (§ 3) |
| `eslint.config.mjs` + ESLint installs | `.oxlintrc.json` (§ 4) |
| `vitest.config.mts` | standalone variant (§ 5) |
| `package.json` scripts / lint-staged, `.env.example` | § 6 |
| "Record the profile" | § 7 (two lines) |

## 1. Create

Version check (`project.md`): add `@rsbuild/core`, `oxlint`,
`oxlint-tsgolint`, `typescript` (expect major 7) to the checked packages.

```bash
npm create rsbuild@latest -- --dir <name> --template react-ts --no-git
cd <name>
npm i
```

(`pnpm create rsbuild --dir <name> --template react-ts --no-git` ·
`yarn create rsbuild …` · `bun create rsbuild …`; in-place mode: `--dir`
points at the temp sibling, as in `project.md`.)

Then the profile's runtime dependencies **unchanged** (the `npm i …` line of
the profile template without its dev-only Vite packages), and the dev
dependencies:

```bash
# both profiles
npm i -D typescript@7 @types/node oxlint oxlint-tsgolint eslint-plugin-import \
  eslint-import-resolver-typescript @tanstack/eslint-plugin-query \
  @tanstack/react-query-devtools vitest vite jsdom
# shadcn-tailwind-tanstack-router
npm i -D @tanstack/router-plugin @tanstack/router-devtools @tanstack/eslint-plugin-router \
  eslint-plugin-boundaries @rsbuild/plugin-tailwindcss tailwindcss
# antd-scss-react-router
npm i -D @rsbuild/plugin-sass sass-embedded
```

Not installed in this toolchain: `@vitejs/plugin-react`, `@tailwindcss/vite`,
`babel-plugin-react-compiler`, `vite-tsconfig-paths`, `eslint`,
`typescript-eslint`, `eslint-config-prettier`, `eslint-plugin-react-hooks`,
`eslint-plugin-jsx-a11y`, `eslint-plugin-react-refresh`,
`eslint-plugin-unused-imports`. A peer warning about `typescript <6.1` from
`@tanstack/eslint-plugin-*` is expected (reference → "Install").

Delete the Rsbuild demo files (`src/App.tsx`, `src/App.css`, `src/index.tsx`,
the scaffold's `AGENTS.md` if the project already has a `CLAUDE.md`) — they
are replaced by the profile's files.

## 2. `rsbuild.config.ts`

Copy the reference config ("`rsbuild.config.ts`"):

- `shadcn-tailwind-tanstack-router`: as written —
  `source.entry.index: "./src/main.tsx"`, `pluginTailwindcss()`,
  `tanstackRouter()` in `tools.rspack.plugins`.
- `antd-scss-react-router`: `source.entry.index: "./src/app/main.tsx"`,
  `plugins: [pluginReact({ reactCompiler: true }), pluginSass()]`, no
  `tools.rspack` router plugin. AntD CSS-in-JS needs `'unsafe-inline'` in
  `style-src` (already in the CSP) or a nonce (`antd-scss-react-router.md`).
- `index.html` in the project root (`html.template`): `<html lang="en">`,
  `<meta charset>`, viewport, `<div id="root"></div>` — **no** `<script>` tag
  (Rsbuild injects the entry).

## 3. TypeScript 7

`tsconfig.json` exactly as in the reference ("TypeScript 7"); `src/env.d.ts`
with `ImportMetaEnv` declaring every `PUBLIC_*` variable (`PUBLIC_API_URL`,
plus `PUBLIC_SENTRY_DSN` / `PUBLIC_APP_ENV` if monitoring is on).

## 4. `.oxlintrc.json`

The reference's variant for the profile: "`.oxlintrc.json` —
`shadcn-tailwind-tanstack-router` (FSD)" or "… `antd-scss-react-router`
(feature folders)". Tree: `.oxlintrc.json` instead of `eslint.config.mjs`.

## 5. `vitest.config.mts`

The reference's standalone config; `setupFiles` and `coverage.include` as in
the profile template.

## 6. Scripts, lint-staged, env

- `package.json` `scripts` + `lint-staged`: the reference block
  ("`package.json` scripts and lint-staged") — `dev` `rsbuild dev`, `build`
  `rsbuild build`, `preview` `rsbuild preview`, `lint` `oxlint`, `typecheck`
  `tsc --noEmit`, the rest as in `tooling.md`.
- Playwright `webServer.command`:
  `npm run build && npm run preview -- --port 4173 --strict-port`.
- Rename every `VITE_*` of the profile template to `PUBLIC_*`:
  `.env.example` `PUBLIC_API_URL=http://localhost:8080/api`, `env.ts`
  `import.meta.env.PUBLIC_API_URL`, the CI `env:` placeholder, Sentry
  `PUBLIC_SENTRY_DSN` / `PUBLIC_APP_ENV`. Everything `PUBLIC_*` is public.
- Monitoring on → `@sentry/webpack-plugin` + hidden source maps instead of
  `@sentry/vite-plugin` (reference → "Sentry and bundle analysis").
- `.nvmrc`: `24`.

## 7. Record profile and toolchain — project `CLAUDE.md`

```md
## Frontend profile

- profile: shadcn-tailwind-tanstack-router
- toolchain: rsbuild-oxlint
```

(`antd-scss-react-router` likewise.) Then the profile template's "Finish"
step; its verify list runs `lint` (Oxlint), `typecheck` (`tsc` 7), `test`,
`build`.
