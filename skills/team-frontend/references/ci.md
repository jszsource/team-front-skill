# CI — GitHub Actions template for target projects

`.github/workflows/ci.yml` gates every PR and push to `main`:
`lint` → `typecheck` → `test:coverage` → `build`, plus `audit` and Playwright
E2E as separate jobs. `.github/workflows/security.yml` adds secret scanning
and SAST. Same scripts as `tooling.md`; nothing runs in CI that
can't be run locally.

## Prerequisites

- Lockfile committed; package manager detected as in `tooling.md`.
- `.nvmrc` committed (CI reads the Node version from it).
- `package.json` scripts: `lint`, `typecheck`, `test:coverage`, `build`,
  `test:e2e` (Playwright `webServer` builds and starts the production app —
  `e2e-playwright.md`). Browsers installed in CI must match the config's projects.
- Build-time env vars: env validation (`shared/config/env.ts`) runs during
  `build`, so CI needs values. Use non-secret placeholders in `env:` for
  public URLs; real secrets via `${{ secrets.X }}` — never commit them.
  Placeholder names follow the toolchain: `VITE_API_URL` (Vite),
  `PUBLIC_API_URL` (Rsbuild), `NEXT_PUBLIC_API_URL` (Next).
- Toolchain `rsbuild-oxlint` (STANDARDS §1.2) uses the same scripts and the
  same workflow: `lint` runs Oxlint (`--max-warnings 0` is accepted as with
  ESLint), `typecheck` runs TypeScript 7's `tsc`; Node from `.nvmrc` (24).

## `ci.yml` (npm)

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

env:
  NEXT_TELEMETRY_DISABLED: 1
  # NEXT_PUBLIC_API_URL: https://api.example.test   # placeholders for env validation

jobs:
  quality:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run lint -- --max-warnings 0
      - run: npm run typecheck
      - run: npm run test:coverage
      - run: npm run build
      # Optional — bundle budget (fails when a budget in .size-limit.json is exceeded)
      # - run: npx size-limit

  audit:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
      - run: npm audit --audit-level=high --omit=dev

  e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium webkit
      # webServer in playwright.config.ts builds and starts the production app
      - run: npm run test:e2e
        env:
          CI: true
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: |
            playwright-report/
            test-results/
          retention-days: 7
```

Jobs run in parallel; branch protection should require `quality`, `audit`,
`e2e` and the two `security.yml` jobs below (`secrets`, `codeql`).

## `security.yml` — secret scanning + SAST (STANDARDS §13)

Separate workflow so CodeQL can get `security-events: write` without widening
`ci.yml`. Both jobs run on every PR and push to `main`, CodeQL also weekly.

```yaml
name: Security

on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "0 3 * * 1"

permissions:
  contents: read

jobs:
  secrets:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # full history: a secret removed in a later commit is still leaked
      - name: gitleaks
        run: |
          docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.21.2 \
            git /repo --redact --verbose --exit-code 1

  codeql:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript-typescript
          queries: security-extended
      - uses: github/codeql-action/analyze@v3
```

- False positive in gitleaks → a `.gitleaks.toml` allow-list entry with a
  comment saying why (or `gitleaks:allow` on that line) — never disable the job.
- A real hit: rotate the secret first, then clean history if needed
  (`security.md`, "Env and secrets"). Removing it from the branch is not enough.
- CodeQL alerts are triaged in the repo's code-scanning view; new
  high/critical alerts block merge (branch protection → code scanning rule).
- Docker image tag pinned to an exact version (or `@sha256:` digest), never
  `latest`.

## Package-manager variants

Change only the setup + install/run lines:

| Manager | Setup steps | Install | Run |
| --- | --- | --- | --- |
| npm | `actions/setup-node@v4` with `cache: npm` | `npm ci` | `npm run x` / `npx` |
| pnpm | `pnpm/action-setup@v4` **before** `actions/setup-node@v4` with `cache: pnpm` | `pnpm install --frozen-lockfile` | `pnpm x` / `pnpm exec` |
| yarn (Berry) | `corepack enable` step, then `actions/setup-node@v4` with `cache: yarn` | `yarn install --immutable` | `yarn x` |
| bun | `oven-sh/setup-bun@v2` (+ `actions/setup-node@v4` for Node-only tools) | `bun install --frozen-lockfile` | `bun run x` / `bunx` |

pnpm setup (reads the version from the `packageManager` field):

```yaml
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint --max-warnings 0
      - run: pnpm typecheck
      - run: pnpm test:coverage
      - run: pnpm build
```

Audit per manager: `pnpm audit --audit-level high --prod`,
`yarn npm audit --severity high --environment production` (Berry),
`bun audit --audit-level=high`.

## Next.js build cache

Add to `quality` before `build` and to `e2e` before `test:e2e` (faster rebuilds):

```yaml
      - uses: actions/cache@v4
        with:
          path: .next/cache
          key: nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('src/**', 'app/**') }}
          restore-keys: nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-
```

Swap the lockfile name for the detected manager (`pnpm-lock.yaml`, `yarn.lock`,
`bun.lock`).

## Optional — bundle budget

`.size-limit.json` (React/Vite):

```json
[{ "path": "dist/assets/*.js", "limit": "200 kB", "gzip": true }]
```

Install `size-limit @size-limit/file`, add `"size": "size-limit"` and uncomment
the step. Next: point `path` at `.next/static/chunks/**/*.js` or keep
`@next/bundle-analyzer` for manual review. Budget values follow STANDARDS.

## Rules

- Actions are pinned to a **full commit SHA** with the version as a comment:
  `uses: actions/checkout@<40-char sha> # v4.x.y`. A tag can be moved by
  whoever controls the action repo; a SHA can't. The templates above show
  major tags (`actions/checkout@v4`, `actions/setup-node@v4`,
  `actions/upload-artifact@v4`, `actions/cache@v4`, `pnpm/action-setup@v4`,
  `oven-sh/setup-bun@v2`, `github/codeql-action/*@v3`) for readability —
  resolve each to the SHA of its latest release when writing the real file.
  Dependabot/Renovate (`github-actions` ecosystem) keeps the SHAs current.
- Always frozen/immutable installs — CI never rewrites the lockfile.
- `permissions: contents: read` by default; widen per job only when needed.
- Never `continue-on-error` on lint/typecheck/test/build to "get green".
- Upload the Playwright report only on failure; keep retention short.
- Secrets only via `secrets.*`; never echo env values in logs.
