# Toolchain `rsbuild-oxlint` — Rsbuild + Oxlint + TypeScript 7

Implements STANDARDS §1.2 and the `rsbuild-oxlint` parts of §11. Applies to
both React SPA profiles (`shadcn-tailwind-tanstack-router`,
`antd-scss-react-router`); never to Next.js. Everything not listed here is the
same as in `vite-eslint` (`tooling.md`, `testing-vitest.md`, `ci.md` …).

| Concern | `vite-eslint` | `rsbuild-oxlint` |
| --- | --- | --- |
| Bundler / dev server | Vite (`vite.config.ts`) | Rsbuild (`rsbuild.config.ts`) |
| Linter | ESLint (`eslint.config.mjs`) | Oxlint (`.oxlintrc.json`), type-aware |
| TypeScript | 5.x | 7 (native `tsc`) |
| React Compiler | `babel-plugin-react-compiler` | built into SWC: `pluginReact({ reactCompiler: true })` |
| Tailwind v4 | `@tailwindcss/vite` | `@rsbuild/plugin-tailwindcss` |
| SCSS modules (antd) | `sass-embedded` | `@rsbuild/plugin-sass` + `sass-embedded` |
| TanStack Router plugin | `@tanstack/router-plugin/vite` | `@tanstack/router-plugin/rspack` |
| Public env prefix | `VITE_*` | `PUBLIC_*` (`import.meta.env.PUBLIC_API_URL`) |
| `@` alias | `vite-tsconfig-paths` | `resolve.alias` + tsconfig `paths` |
| Bundle analysis | `rollup-plugin-visualizer` | Rsdoctor (`@rsdoctor/rspack-plugin`) |
| Sentry source maps | `@sentry/vite-plugin` | `@sentry/webpack-plugin` (Rspack runs webpack plugins) |
| Unit tests | Vitest | Vitest — standalone `vitest.config.mts` (`vite` is a devDependency only for Vitest) |
| Format | Prettier | Prettier (no `eslint-config-prettier` needed) |

## Detection

`@rsbuild/core` + `rsbuild.config.*` → Rsbuild; `oxlint` + `.oxlintrc.json`
→ Oxlint; `typescript` major 7 expected. One from each toolchain (e.g.
Rsbuild + ESLint) → mixed: follow the code, report it, don't switch unasked
(STANDARDS §1.2).

## Install

```bash
# both profiles
npm i -D @rsbuild/core @rsbuild/plugin-react typescript@7 @types/node \
  oxlint oxlint-tsgolint eslint-plugin-boundaries eslint-plugin-import \
  eslint-import-resolver-typescript @tanstack/eslint-plugin-query \
  vitest vite jsdom prettier husky lint-staged \
  @commitlint/cli @commitlint/config-conventional
# shadcn-tailwind-tanstack-router: npm i -D @tanstack/router-plugin @tanstack/eslint-plugin-router \
#                                    @rsbuild/plugin-tailwindcss tailwindcss prettier-plugin-tailwindcss
# antd-scss-react-router:          npm i -D @rsbuild/plugin-sass sass-embedded
```

- `eslint-plugin-boundaries` is only needed for FSD
  (`shadcn-tailwind-tanstack-router`); `@tanstack/eslint-plugin-router` only
  with TanStack Router.
- **Peer warning, expected:** `@tanstack/eslint-plugin-*` depend on
  `@typescript-eslint/utils`, which declares `typescript <6.1` as a peer.
  Under Oxlint they only use the AST helpers, never the TypeScript API, so
  TypeScript 7 is fine. pnpm reports it in `pnpm peers check`; npm may need
  `"overrides": { "typescript": "$typescript" }` in `package.json` (never
  `--force` / `--legacy-peer-deps` in CI). Do **not** add `typescript-eslint`
  or `eslint` config files to this toolchain.
- Node: Vitest 5 and jsdom need Node `^22.22 || ^24.15 || >=26` — `.nvmrc`
  `24` (odd, non-LTS majors such as 23 fail at test start).

## `rsbuild.config.ts`

`shadcn-tailwind-tanstack-router`:

```ts
import { defineConfig, loadEnv } from "@rsbuild/core";
import { pluginReact } from "@rsbuild/plugin-react";
import { pluginTailwindcss } from "@rsbuild/plugin-tailwindcss";
import { tanstackRouter } from "@tanstack/router-plugin/rspack";

// Production-only CSP <meta> (dev HMR needs inline scripts). Prefer setting CSP +
// security headers at the host/CDN — security.md §1-2; then delete this block.
function csp(apiUrl: string): string {
  return [
    "default-src 'self'",
    "script-src 'self'",
    "style-src 'self' 'unsafe-inline'",
    "img-src 'self' data: https:",
    `connect-src 'self' ${new URL(apiUrl).origin}`, // + Sentry ingest host if monitoring is on
    "base-uri 'self'",
    "form-action 'self'",
    "object-src 'none'",
  ].join("; ");
}

export default defineConfig(({ envMode }) => {
  const { rawPublicVars } = loadEnv({ mode: envMode });
  return {
    plugins: [pluginReact({ reactCompiler: true }), pluginTailwindcss()],
    source: { entry: { index: "./src/main.tsx" } },
    resolve: { alias: { "@": "./src" } },
    html: {
      template: "./index.html", // <html lang>, <div id="root">
      title: "App",
      meta: {
        csp:
          envMode === "production"
            ? {
                "http-equiv": "Content-Security-Policy",
                content: csp(rawPublicVars.PUBLIC_API_URL ?? "http://localhost:8080"),
              }
            : false,
      },
    },
    server: { port: 5173 },
    tools: {
      rspack: {
        plugins: [tanstackRouter({ target: "react", autoCodeSplitting: true })],
      },
    },
  };
});
```

`antd-scss-react-router`: same file without `pluginTailwindcss` and
`tanstackRouter` (React Router needs no bundler plugin), plus
`import { pluginSass } from "@rsbuild/plugin-sass"` and
`plugins: [pluginReact({ reactCompiler: true }), pluginSass()]`.
`*.module.scss` imports are typed by `@rsbuild/core/types`.

- `meta.csp` must be `false` (not omitted, not `{}`) outside production — the
  config type rejects `undefined`.
- `PUBLIC_*` variables are inlined automatically (`import.meta.env.PUBLIC_*`
  and `process.env.PUBLIC_*`) — everything with that prefix is public; never a
  secret (security.md). Declare each one, otherwise it is `any` and
  `typescript/no-unsafe-assignment` fails in `env.ts`:

```ts
// src/env.d.ts
/// <reference types="@rsbuild/core/types" />

interface ImportMetaEnv {
  readonly PUBLIC_API_URL: string;
}
```

- Optional plugins (Sentry, Rsdoctor) go into `tools.rspack.plugins` as
  `condition && plugin` entries — falsy entries are ignored.

## TypeScript 7 — `tsconfig.json`

One `tsconfig.json` (no `tsconfig.app.json` / project references):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "jsx": "react-jsx",
    "types": ["@rsbuild/core/types", "node", "vitest/globals"],
    "noEmit": true,
    "skipLibCheck": true,
    "verbatimModuleSyntax": true,
    "resolveJsonModule": true,
    "allowImportingTsExtensions": true,
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src", "rsbuild.config.ts", "vitest.config.mts"]
}
```

- `typecheck` script: `tsc --noEmit` (TypeScript 7's `tsc` is the native
  compiler; the same binary `oxlint-tsgolint` builds on).
- Removed in TypeScript 7 — `tsc` fails with TS5102/TS5108 if present:
  `baseUrl` (use `paths` relative to the tsconfig), `moduleResolution`
  `node`/`node10`, `target` `ES5`, `esModuleInterop: false`,
  `downlevelIteration`, `outFile`; `importsNotUsedAsValues` is unknown
  (`verbatimModuleSyntax` replaces it). Migrating a TS 5 config: delete these
  first.

## `.oxlintrc.json` — `shadcn-tailwind-tanstack-router` (FSD)

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["eslint", "typescript", "react", "jsx-a11y", "import", "unicorn", "oxc", "vitest"],
  "jsPlugins": [
    "eslint-plugin-boundaries",
    "@tanstack/eslint-plugin-query",
    "@tanstack/eslint-plugin-router",
    { "name": "import-js", "specifier": "eslint-plugin-import" }
  ],
  "categories": { "correctness": "error" },
  "options": { "typeAware": true, "maxWarnings": 0 },
  "ignorePatterns": [
    "dist/**",
    "coverage/**",
    "playwright-report/**",
    "test-results/**",
    "src/shared/ui/**",
    "src/routeTree.gen.ts"
  ],
  "settings": {
    "import/resolver": { "typescript": true, "node": true },
    "import/internal-regex": "^@/",
    "boundaries/elements": [
      { "type": "app", "pattern": "src/app/*" },
      { "type": "routes", "pattern": "src/routes/*" },
      { "type": "views", "pattern": "src/views/*", "capture": ["slice"] },
      { "type": "widgets", "pattern": "src/widgets/*", "capture": ["slice"] },
      { "type": "features", "pattern": "src/features/*", "capture": ["slice"] },
      { "type": "entities", "pattern": "src/entities/*", "capture": ["slice"] },
      { "type": "shared", "pattern": "src/shared/*" }
    ]
  },
  "rules": {
    "typescript/no-floating-promises": "error",
    "typescript/no-misused-promises": ["error", { "checksVoidReturn": { "attributes": false } }],
    "typescript/consistent-type-imports": ["error", { "prefer": "type-imports", "fixStyle": "inline-type-imports" }],
    "typescript/no-explicit-any": "warn",
    "typescript/await-thenable": "error",
    "typescript/no-unsafe-argument": "error",
    "typescript/no-unsafe-assignment": "error",
    "typescript/no-unsafe-call": "error",
    "typescript/no-unsafe-member-access": "error",
    "typescript/no-unsafe-return": "error",
    "typescript/restrict-template-expressions": "error",
    "typescript/unbound-method": "error",
    "typescript/require-await": "error",
    "typescript/only-throw-error": "error",
    "typescript/prefer-promise-reject-errors": "error",
    "no-unused-vars": ["error", { "vars": "all", "varsIgnorePattern": "^_", "args": "after-used", "argsIgnorePattern": "^_", "fix": { "imports": "safe-fix", "variables": "suggestion" } }],
    "import-js/order": ["warn", { "groups": ["builtin", "external", "internal", ["parent", "sibling"], "index", "type"], "newlines-between": "always", "alphabetize": { "order": "asc", "caseInsensitive": true } }],
    "import/no-duplicates": ["error", { "prefer-inline": true }],
    "eqeqeq": ["error", "always"],
    "prefer-const": "error",
    "no-var": "error",
    "no-debugger": "error",
    "no-console": ["warn", { "allow": ["warn", "error"] }],
    "react/rules-of-hooks": "error",
    "react/exhaustive-deps": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }],
    "react/purity": "error",
    "react/refs": "error",
    "react/immutability": "error",
    "react/globals": "error",
    "react/set-state-in-render": "error",
    "react/set-state-in-effect": "error",
    "react/static-components": "error",
    "react/use-memo": "error",
    "react/void-use-memo": "error",
    "react/preserve-manual-memoization": "error",
    "react/error-boundaries": "error",
    "react/incompatible-library": "warn",
    "react/unsupported-syntax": "warn",
    "jsx-a11y/alt-text": "error",
    "jsx-a11y/anchor-is-valid": "error",
    "jsx-a11y/click-events-have-key-events": "error",
    "jsx-a11y/label-has-associated-control": "error",
    "jsx-a11y/no-autofocus": "error",
    "jsx-a11y/no-static-element-interactions": "error",
    "@tanstack/query/exhaustive-deps": "error",
    "@tanstack/query/no-rest-destructuring": "warn",
    "@tanstack/query/stable-query-client": "error",
    "@tanstack/router/create-route-property-order": "error",
    "no-restricted-imports": ["error", {
      "paths": [{ "name": "axios", "message": "Use http from @/shared/api" }],
      "patterns": [{ "regex": "^@/(views|widgets|features|entities)/[^/]+/", "message": "Import slices only through their public API (index.ts)" }]
    }],
    "boundaries/dependencies": ["error", {
      "default": "disallow",
      "policies": [
        { "from": { "element": { "types": ["routes"] } }, "allow": { "to": { "element": { "types": ["views", "app", "shared"] } } } },
        { "from": { "element": { "types": ["app"] } }, "allow": { "to": { "element": { "types": ["routes", "views", "widgets", "features", "entities", "shared"] } } } },
        { "from": { "element": { "types": ["views"] } }, "allow": { "to": { "element": { "types": ["widgets", "features", "entities", "shared"] } } } },
        { "from": { "element": { "types": ["widgets"] } }, "allow": { "to": { "element": { "types": ["features", "entities", "shared"] } } } },
        { "from": { "element": { "types": ["features"] } }, "allow": { "to": { "element": { "types": ["entities", "shared"] } } } },
        { "from": { "element": { "types": ["entities"] } }, "allow": { "to": { "element": { "types": ["shared"] } } } },
        { "from": { "element": { "types": ["shared"] } }, "allow": { "to": { "element": { "types": ["shared"] } } } }
      ]
    }]
  },
  "overrides": [
    { "files": ["src/shared/api/**"], "rules": { "no-restricted-imports": "off" } },
    { "files": ["src/routes/**"], "rules": { "react/only-export-components": "off" } },
    {
      "files": ["**/*.tsx"],
      "excludeFiles": ["**/*.test.tsx"],
      "rules": { "max-lines": ["error", { "max": 150, "skipBlankLines": true, "skipComments": true }] }
    }
  ]
}
```

## `.oxlintrc.json` — `antd-scss-react-router` (feature folders)

Same file with these differences:

- `jsPlugins`: `@tanstack/eslint-plugin-query` and the `import-js` entry only
  (no boundaries, no router plugin); no `@tanstack/router/*` and no
  `boundaries/*` rules; `settings` keeps only the two `import/*` keys;
  `ignorePatterns` without `src/shared/ui/**` and `src/routeTree.gen.ts`.
- Architecture and AntD rules (`feature-architecture.md`, `ui-antd-scss.md`).
  A later `no-restricted-imports` in `overrides` **replaces** the earlier one
  for the files it matches, so every block repeats what still applies:

```json
{
  "rules": {
    "no-restricted-imports": ["error", {
      "paths": [
        { "name": "axios", "message": "Use httpClient from @/shared/lib/http-client." },
        { "name": "antd", "importNames": ["message", "notification"], "message": "Use App.useApp() or notify from @/shared/lib/notify." }
      ],
      "patterns": [{ "regex": "^@/features/[^/]+/", "message": "Import a feature only through its public API: @/features/<domain>." }]
    }],
    "no-restricted-properties": ["error",
      { "object": "Modal", "property": "confirm", "message": "Use App.useApp().modal." },
      { "object": "Modal", "property": "info", "message": "Use App.useApp().modal." },
      { "object": "Modal", "property": "success", "message": "Use App.useApp().modal." },
      { "object": "Modal", "property": "error", "message": "Use App.useApp().modal." },
      { "object": "Modal", "property": "warning", "message": "Use App.useApp().modal." }
    ]
  },
  "overrides": [
    {
      "files": ["src/shared/**/*.{ts,tsx}"],
      "rules": {
        "no-restricted-imports": ["error", {
          "paths": [
            { "name": "axios", "message": "Use httpClient from @/shared/lib/http-client." },
            { "name": "antd", "importNames": ["message", "notification"], "message": "Use App.useApp() or notify from @/shared/lib/notify." }
          ],
          "patterns": [
            { "regex": "^@/features/[^/]+/", "message": "Import a feature only through its public API: @/features/<domain>." },
            { "regex": "^@/(features|app)(/|$)", "message": "shared/ is business-agnostic: it never imports features/ or app/." }
          ]
        }]
      }
    },
    {
      "files": ["src/shared/lib/http-client.ts", "src/shared/lib/auth-http-client.ts"],
      "rules": {
        "no-restricted-imports": ["error", {
          "paths": [{ "name": "antd", "importNames": ["message", "notification"], "message": "Use App.useApp() or notify from @/shared/lib/notify." }],
          "patterns": [{ "regex": "^@/(features|app)(/|$)", "message": "shared/ is business-agnostic: it never imports features/ or app/." }]
        }]
      }
    },
    { "files": ["src/routes/**", "src/app/router.tsx", "src/test/**"], "rules": { "react/only-export-components": "off" } },
    {
      "files": ["**/*.tsx"],
      "excludeFiles": ["**/*.test.tsx"],
      "rules": { "max-lines": ["error", { "max": 150, "skipBlankLines": true, "skipComments": true }] }
    }
  ]
}
```

### §11 rule → Oxlint mapping

| §11 requirement (ESLint name) | Oxlint |
| --- | --- |
| `typescript-eslint` `recommended` + `recommendedTypeChecked` | native `typescript/*` (every type-checked rule of the preset exists natively) + `options.typeAware` |
| `no-floating-promises`, `no-misused-promises`, `consistent-type-imports`, `no-explicit-any` | native `typescript/*`, same options |
| `react-hooks` incl. React Compiler rules | native `react/*` (`rules-of-hooks`, `exhaustive-deps`, `purity`, `refs`, `immutability`, `set-state-in-*`, `static-components` …) |
| `react-refresh/only-export-components` | native `react/only-export-components` |
| `jsx-a11y` recommended | native `jsx-a11y/*` (all rules of the preset exist) |
| `unused-imports/*` | native `no-unused-vars` with `fix.imports: "safe-fix"` — `eslint-plugin-unused-imports` is not used |
| `import/no-duplicates` | native `import/no-duplicates` |
| `import/order` | `jsPlugins` → `import-js/order` (no native rule) |
| `eslint-plugin-boundaries` (FSD) | `jsPlugins`, v7 policy syntax: `boundaries/dependencies` + `policies` |
| `@tanstack/eslint-plugin-query` / `-router` | `jsPlugins` |
| `no-restricted-imports` | native — use `regex` patterns (`group` globs with `*/*` do not match aliased paths reliably) |
| `no-restricted-syntax` (static `Modal.*`) | not available → native `no-restricted-properties` |
| `max-lines`, `no-console`, `eqeqeq`, `prefer-const`, `no-var`, `no-debugger` | native, same options |
| `eslint-config-prettier` | not needed |

- Built-in plugin names are reserved (`react`, `import`, `typescript`,
  `jsx-a11y`, …): an ESLint plugin with the same name needs an alias
  (`{ "name": "import-js", "specifier": "eslint-plugin-import" }`).
- `jsPlugins` are an Oxlint alpha feature: pin the `oxlint` minor in
  `package.json` (`~`) and re-run `lint` on every Oxlint update.
- Type-aware rules need the file in a tsconfig `include` — otherwise
  `oxlint-tsgolint` can stall; add the file to `include`, don't lint it
  outside the project.

## Vitest — `vitest.config.mts`

Standalone, without `@vitejs/plugin-react` or `vite-tsconfig-paths` (Vite
transforms JSX itself and resolves tsconfig `paths`):

```ts
import { configDefaults, defineConfig } from "vitest/config";

export default defineConfig({
  resolve: { tsconfigPaths: true },
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: ["./src/shared/config/tests/setup.ts"], // antd-scss-react-router: ./src/test/setup.ts
    css: false,
    env: { PUBLIC_API_URL: "http://localhost:8080/api" },
    exclude: [...configDefaults.exclude, "e2e/**"],
    coverage: {
      provider: "v8",
      include: ["src/features/**", "src/entities/**", "src/shared/lib/**", "src/shared/api/**"],
      thresholds: { lines: 80 },
    },
  },
});
```

Everything else (setup file, MSW, render helper, rules) is `testing-vitest.md`.

## `package.json` scripts and lint-staged

```json
{
  "scripts": {
    "dev": "rsbuild dev",
    "build": "rsbuild build",
    "preview": "rsbuild preview",
    "prepare": "husky",
    "lint": "oxlint",
    "lint:fix": "oxlint --fix",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "analyze": "rsbuild build --env-mode analyze"
  },
  "lint-staged": {
    "*.{ts,tsx,js,mjs}": ["oxlint --fix --max-warnings 0", "prettier --write"],
    "*.{css,scss,md,json}": ["prettier --write"]
  }
}
```

- `maxWarnings: 0` in `.oxlintrc.json` makes plain `oxlint` fail on any
  warning; CI's `npm run lint -- --max-warnings 0` (`ci.md`) works unchanged.
- husky hooks, commitlint, `.prettierrc.json` and `.prettierignore` as in
  `tooling.md`.
- Playwright (`e2e-playwright.md`): the SPA `webServer.command` becomes
  `npm run build && npm run preview -- --port 4173 --strict-port` (Rsbuild
  spells the flag `--strict-port`, Vite `--strictPort`).

## Sentry and bundle analysis

```ts
// rsbuild.config.ts — inside defineConfig(...)
import { RsdoctorRspackPlugin } from "@rsdoctor/rspack-plugin";
import { sentryWebpackPlugin } from "@sentry/webpack-plugin";

// output: hidden source maps only when they are uploaded (CI), then deleted
output: { sourceMap: { js: process.env.SENTRY_AUTH_TOKEN ? "hidden-source-map" : false } },
tools: {
  rspack: {
    plugins: [
      // …tanstackRouter()
      process.env.SENTRY_AUTH_TOKEN &&
        sentryWebpackPlugin({
          org: process.env.SENTRY_ORG,
          project: process.env.SENTRY_PROJECT,
          authToken: process.env.SENTRY_AUTH_TOKEN,
          sourcemaps: { delete: true },
        }),
      envMode === "analyze" && new RsdoctorRspackPlugin({ disableClientServer: true }),
    ],
  },
},
```

- `@sentry/webpack-plugin` is the official package; never an unscoped
  "rspack" Sentry plugin from another publisher. App code (`@sentry/react`,
  `sentry.ts`, root error hooks, PII rules) is `observability.md` unchanged,
  with `PUBLIC_SENTRY_DSN` / `PUBLIC_APP_ENV`.
- Rsdoctor writes its report to `dist/.rsdoctor/`; budgets (§14) and
  `size-limit` work on `dist/` as with Vite.

## Migrating an existing project (only on request)

One PR per step, each green:

1. **Bundler:** add `rsbuild.config.ts` (above), move `vite.config.ts`
   plugins to their Rsbuild equivalents (table at the top), rename `VITE_*`
   → `PUBLIC_*` in `.env*`, `env.ts`, CI and the host, replace
   `vite/client` types with `@rsbuild/core/types`, switch `dev`/`build`/`start`
   scripts; keep `vite` only for Vitest.
2. **Linter:** write `.oxlintrc.json`, run `oxlint` next to ESLint until the
   findings match, then remove `eslint.config.*`, `eslint`,
   `typescript-eslint`, `eslint-config-prettier`, `eslint-plugin-unused-imports`,
   `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`,
   `eslint-plugin-react-refresh`; update lint-staged.
3. **TypeScript 7:** merge `tsconfig.app.json` into one `tsconfig.json`,
   delete the removed options, `typecheck` → `tsc --noEmit`, fix new errors.
4. Update the `- toolchain:` line in `CLAUDE.md`.

## Verify

`lint` (zero findings), `typecheck`, `test`, `build` with the detected
manager; a 151-line `.tsx` must fail `lint` (`max-lines`) and the hook; an
`axios` import outside the HTTP client and a cross-layer import must fail;
`dist/index.html` of a production build contains the CSP `<meta>`.
