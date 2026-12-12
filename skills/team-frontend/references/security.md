# Security — CSP, XSS, cookies/CSRF, Server Actions, secrets

Applies to both modes unless marked **Next** or **React (Vite)**. Token
storage and the HTTP clients are in `http-axios.md`; this file covers
everything around them.

## 1. Content Security Policy

Goal: no inline script runs unless we put it there; no script loads from an
origin we didn't allow-list.

### Next — nonce via `proxy.ts`

```ts
// proxy.ts (project root, next to app/)
import { NextResponse, type NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const isDev = process.env.NODE_ENV === "development";

  const csp = [
    `default-src 'self'`,
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${isDev ? ` 'unsafe-eval'` : ""}`,
    `style-src 'self' 'unsafe-inline'`, // Tailwind/Radix inline style attrs; scripts are what matter
    `img-src 'self' data: blob: https://cdn.example.com`,
    `font-src 'self'`, // next/font self-hosts
    `connect-src 'self' https://api.example.com https://*.ingest.sentry.io`,
    `frame-ancestors 'none'`,
    `base-uri 'self'`,
    `form-action 'self'`,
    `object-src 'none'`,
    `upgrade-insecure-requests`,
  ].join("; ");

  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-nonce", nonce); // Next applies it to its own scripts
  requestHeaders.set("Content-Security-Policy", csp);

  const response = NextResponse.next({ request: { headers: requestHeaders } });
  response.headers.set("Content-Security-Policy", csp);
  // auth redirect / locale logic goes in this same function (nextjs.md §7)
  return response;
}

export const config = {
  matcher: [
    {
      source: "/((?!api|_next/static|_next/image|favicon.ico).*)",
      missing: [
        { type: "header", key: "next-router-prefetch" },
        { type: "header", key: "purpose", value: "prefetch" },
      ],
    },
  ],
};
```

```tsx
// reading the nonce for a third-party <Script> (server component)
import { headers } from "next/headers";
import Script from "next/script";

export async function Analytics() {
  const nonce = (await headers()).get("x-nonce") ?? undefined;
  return (
    <Script src="https://analytics.example.com/a.js" strategy="afterInteractive" nonce={nonce} />
  );
}
```

- A nonce CSP makes every matched page **dynamic** (new nonce per request) —
  static/`"use cache"` page output can't carry it. For mostly-static sites use
  a static CSP header without nonces (`script-src 'self'` + allow-listed hosts)
  from `next.config.ts` and keep inline scripts out.
- Roll out with `Content-Security-Policy-Report-Only` first, then enforce.
- Origins in the policy come from env (`env.ts`), not hard-coded per page.

### React (Vite) — hosting headers, `<meta>` fallback

A Vite SPA build has no inline scripts, so a strict static policy works:
`script-src 'self'`. Set it as a **response header at the host/CDN**
(nginx `add_header`, `_headers` file, `vercel.json` `headers`, CloudFront
response-headers policy) together with the headers in §2.

If the host can't set headers, use a meta tag in `index.html` — note that
`frame-ancestors`, `report-uri` and `sandbox` are **ignored** in `<meta>`:

```html
<meta http-equiv="Content-Security-Policy"
  content="default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline';
           img-src 'self' data: https:; connect-src 'self' https://api.example.com;
           base-uri 'self'; form-action 'self'; object-src 'none'" />
```

The Vite dev server injects inline scripts (HMR) — apply the meta only in the
production build (e.g. a small `transformIndexHtml` plugin with `apply: 'build'`).

### Violation reports and Trusted Types (both modes)

- **Reports go somewhere.** Every policy — enforced or `-Report-Only` — has a
  `report-to` group plus `report-uri` (older browsers) pointing at the
  error tracker's CSP endpoint (Sentry "Security Header" URL from env), not at
  a home-made route handler. Without it Report-Only rollouts see nothing.

```ts
// added to the proxy.ts directive list / static header
`report-uri ${env.CSP_REPORT_URL}`,
`report-to csp`,
// and one more response header:
response.headers.set("Reporting-Endpoints", `csp="${env.CSP_REPORT_URL}"`);
```

- **Trusted Types** turn DOM-XSS sinks (`innerHTML`, `script.src`, `eval`)
  into errors unless the value went through a named policy. Roll out in two
  steps: (1) send `Content-Security-Policy-Report-Only: require-trusted-types-for
  'script'; report-to csp` and fix what reports; (2) enforce by moving the
  directive into the real CSP once reports are clean for a release. Code that
  writes HTML gets a named policy in `shared/lib`, never a `default` policy
  that passes strings through unchecked:

```ts
// shared/lib/trusted-types.ts — the only place that creates TrustedHTML
import DOMPurify from "dompurify";

export const htmlPolicy =
  typeof window !== "undefined" && window.trustedTypes
    ? window.trustedTypes.createPolicy("app-html", {
        createHTML: (dirty) => DOMPurify.sanitize(dirty, { USE_PROFILES: { html: true } }),
      })
    : null;
```

  Next dev mode and some third-party scripts violate Trusted Types — keep the
  directive Report-Only in development and list blocking third parties in the
  PR that enforces it.

## 2. Security headers

Set on every HTML response (Next: `headers()` in `next.config.ts`; Vite: host).

| Header | Value |
| --- | --- |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `X-Frame-Options` | `DENY` (legacy twin of `frame-ancestors 'none'`) |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(), browsing-topics=()` (enable only what's used) |
| `Cross-Origin-Opener-Policy` | `same-origin` |
| `Cross-Origin-Resource-Policy` | `same-origin` (`same-site` if a sibling subdomain must embed the app's resources) |

```ts
// next.config.ts (excerpt)
const securityHeaders = [
  { key: "Strict-Transport-Security", value: "max-age=63072000; includeSubDomains; preload" },
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
  { key: "X-Frame-Options", value: "DENY" },
  { key: "Permissions-Policy", value: "camera=(), microphone=(), geolocation=()" },
  { key: "Cross-Origin-Opener-Policy", value: "same-origin" },
  { key: "Cross-Origin-Resource-Policy", value: "same-origin" },
];

const nextConfig: NextConfig = {
  poweredByHeader: false,
  async headers() {
    return [{ source: "/(.*)", headers: securityHeaders }];
  },
};
```

## 3. XSS

React escapes text output — the holes are the escape hatches.

- **`dangerouslySetInnerHTML` is banned** unless the HTML is sanitised with
  DOMPurify in a `shared/lib` helper (in Next server code use
  `isomorphic-dompurify`). Never sanitise inline at the call site.

```ts
// shared/lib/sanitize.ts
import DOMPurify from "dompurify";

export const sanitizeHtml = (dirty: string) =>
  DOMPurify.sanitize(dirty, { USE_PROFILES: { html: true } });
```

```tsx
<div dangerouslySetInnerHTML={{ __html: sanitizeHtml(post.bodyHtml) }} />;
```

- **No `javascript:` / `data:` URLs** from user data in `href`, `src`,
  `formAction`. Pass user-supplied links through an allow-list:

```ts
// shared/lib/safe-url.ts
const ALLOWED = new Set(["http:", "https:", "mailto:", "tel:"]);

export function safeHref(input: string): string | undefined {
  try {
    const url = new URL(input, "https://placeholder.invalid");
    return ALLOWED.has(url.protocol) ? input : undefined;
  } catch {
    return undefined;
  }
}

/** Open-redirect guard for ?next= / ?returnTo= params: same-origin paths only. */
export function safeRedirect(target: string | null | undefined, fallback = "/"): string {
  if (!target || !target.startsWith("/") || target.startsWith("//") || target.startsWith("/\\")) {
    return fallback;
  }
  return target;
}
```

- Every `redirect()`, `router.navigate()`, `window.location` assignment that
  uses a query param or API value goes through `safeRedirect`.
- No `eval`, `new Function`, string `setTimeout`, or `innerHTML`/`outerHTML`/
  `insertAdjacentHTML` on refs.
- `postMessage` listeners check `event.origin` against an allow-list.
- Markdown/rich text: render with a library that doesn't emit raw HTML by
  default (e.g. `react-markdown` without `rehype-raw`), or sanitise.
- Don't serialise untrusted data into `<script>` tags yourself; use the
  framework's data passing (RSC props, loaders).

## 4. Cookies and CSRF

- Auth cookies are always `httpOnly; Secure; Path=/`. `SameSite` depends on
  whether app and API are same-site — table in `http-axios.md` ("Cookies").
- **Cross-site API → prefer a BFF**: a route handler on the app origin
  (`app/api/[...path]/route.ts`, `serverFetch` upstream) so cookies stay
  same-site and `SameSite=Strict|Lax` works. In React (Vite) mode the BFF is
  the host's reverse proxy (`/api` → API) — never `SameSite=None` just to
  avoid setting one up.
- `SameSite=None` is allowed only with `Secure` + a CSRF token on every
  state-changing request + a credentialed CORS allow-list (no `*`).
- CSRF token pattern for cookie-auth mutations:
  - Same-site: double-submit — backend sets a readable `csrf_token` cookie;
    axios sends it back automatically:
    `axios.create({ xsrfCookieName: 'csrf_token', xsrfHeaderName: 'X-CSRF-Token' })`.
  - Cross-site: the app can't read the API's cookies — fetch the token from
    `GET /auth/csrf`, keep it in memory next to the access token, attach it in
    the request interceptor.
- Never perform state changes on `GET`.
- Bearer-token requests (`Authorization` header) aren't CSRF-able; the refresh
  call is cookie-auth, so it needs the rules above.

### BFF proxy (Next) — guarded catch-all

A catch-all proxy turns the app origin into a gateway to the API. Unguarded it
is an SSRF / path-traversal hole (`..`, `%2F`, `//evil.example.com`), leaks
browser headers upstream and upstream `Set-Cookie` back. Every BFF must have:

- an **allow-list of first path segments** (only the API areas the UI uses);
- segment checks (no `.`/`..`, no `/` or `\` after decoding) and
  re-encoding, then a **same-origin check** of the built URL against
  `serverEnv.API_URL`;
- an allow-list of **methods**, **request headers** and **response headers**
  (never forward `Host`, `X-Forwarded-*`, `X-Middleware-*` or upstream `Set-Cookie`
  unless that endpoint is meant to set one);
- an `Origin` check on non-`GET` requests (CSRF), a **body size limit**,
  a timeout and `redirect: "manual"` (never follow upstream redirects).

It streams bodies through, so it uses `fetch` directly instead of
`serverFetch` (still never axios); it is the only such place.

```ts
// app/api/[...path]/route.ts
import { type NextRequest, NextResponse } from "next/server";
import { cookies } from "next/headers";
import { serverEnv } from "@/shared/config/env.server";

const ALLOWED_PREFIXES = new Set(["products", "orders", "me"]); // first segment only
const METHODS = new Set(["GET", "POST", "PUT", "PATCH", "DELETE"]);
const REQUEST_HEADERS = ["accept", "accept-language", "content-type", "x-csrf-token"];
const RESPONSE_HEADERS = ["content-type", "cache-control", "etag", "last-modified"];
const MAX_BODY_BYTES = 1_000_000;
const TIMEOUT_MS = 10_000;

type Ctx = { params: Promise<{ path: string[] }> };
const fail = (status: number) => new NextResponse(null, { status });
const badSegment = (s: string) => s === "" || s === "." || s === ".." || /[/\\]/.test(s);

function buildTarget(path: string[], search: string): URL | null {
  if (!ALLOWED_PREFIXES.has(path[0] ?? "") || path.some(badSegment)) return null;
  const base = new URL(serverEnv.API_URL.endsWith("/") ? serverEnv.API_URL : `${serverEnv.API_URL}/`);
  const target = new URL(path.map(encodeURIComponent).join("/") + search, base);
  return target.origin === base.origin && target.pathname.startsWith(base.pathname) ? target : null;
}

async function handler(req: NextRequest, { params }: Ctx) {
  if (!METHODS.has(req.method)) return fail(405);
  const target = buildTarget((await params).path, req.nextUrl.search);
  if (!target) return fail(404);

  const unsafe = req.method !== "GET";
  if (unsafe && req.headers.get("origin") !== req.nextUrl.origin) return fail(403);

  const headers = new Headers();
  for (const name of REQUEST_HEADERS) {
    const value = req.headers.get(name);
    if (value) headers.set(name, value);
  }
  const cookieHeader = (await cookies()).toString(); // same rule as serverFetch
  if (cookieHeader) headers.set("cookie", cookieHeader);

  let body: ArrayBuffer | undefined;
  if (unsafe) {
    if (Number(req.headers.get("content-length") ?? 0) > MAX_BODY_BYTES) return fail(413);
    body = await req.arrayBuffer();
    if (body.byteLength > MAX_BODY_BYTES) return fail(413);
  }

  let upstream: Response;
  try {
    upstream = await fetch(target, {
      method: req.method,
      headers,
      body,
      redirect: "manual",
      cache: "no-store",
      signal: AbortSignal.timeout(TIMEOUT_MS),
    });
  } catch {
    return fail(502);
  }

  const out = new Headers();
  for (const name of RESPONSE_HEADERS) {
    const value = upstream.headers.get(name);
    if (value) out.set(name, value);
  }
  return new NextResponse(upstream.body, { status: upstream.status, headers: out });
}

export { handler as GET, handler as POST, handler as PUT, handler as PATCH, handler as DELETE };
```

- Keep `ALLOWED_PREFIXES` as narrow as the UI needs; admin/internal API areas
  are never proxied.
- Upstream status `3xx` comes back as-is (no `Location` forwarded); map it to
  an error if the UI can't use it.
- `api/` is excluded from the CSP matcher (§1); add the security headers from
  §2 to API responses too (the `next.config.ts` `source: "/(.*)"` rule covers it).

## 5. Server Actions and route handlers (Next)

Every Server Action is a **public POST endpoint** — anyone can call it with
any payload, regardless of which UI renders it.

```ts
// features/delete-product/api/delete-product.action.ts
"use server";
import { z } from "zod";
import { updateTag } from "next/cache";
import { requireSession } from "@/entities/session/api/session.server";
import { serverFetch } from "@/shared/api/http.server";

const Input = z.object({ id: z.string().uuid() });

export async function deleteProduct(_prev: unknown, formData: FormData) {
  const session = await requireSession(); // reads cookie, redirects to /login if absent
  if (!session.permissions.includes("product:delete")) {
    return { ok: false as const, error: "Forbidden" };
  }

  const parsed = Input.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { ok: false as const, error: "Invalid input" };

  await serverFetch(`/products/${parsed.data.id}`, { method: "DELETE" });
  updateTag("products");
  return { ok: true as const };
}
```

- **Authenticate and authorise inside the action** (and inside each route
  handler) — never rely on the page/proxy having checked. `proxy.ts` is for
  redirects, not authorization.
- **Authorise the object, not just the action (no IDOR).** A permission like
  `product:delete` says the user may delete products, not *this* product. Load
  the resource (or let the API scope it) and check ownership / tenant /
  membership before acting; ids from the client are attacker-controlled.
  When the backend owns authorisation, the BFF/action must call the
  user-scoped endpoint (`/me/orders/:id`), never an admin or unscoped one.

```ts
const order = await serverFetch<Order>(`/orders/${encodeURIComponent(parsed.data.id)}`);
if (order.ownerId !== session.userId && !session.permissions.includes("order:manage")) {
  return { ok: false as const, error: "Not found" }; // don't reveal that it exists
}
```

- **Validate all input with zod** (`safeParse`), including ids from hidden
  fields and bound arguments. `serverFetch` concatenates `path` onto the base
  URL: ids put into a path are zod-validated (`uuid()`, `int()`) or
  `encodeURIComponent`'d — never raw (`../admin`).
- Return minimal, serialisable results — never whole backend objects,
  stack traces or secrets. Map errors to user-safe messages.
- Next checks `Origin` vs `Host` for actions; set
  `experimental.serverActions.allowedOrigins` only for known reverse proxies.
- Don't capture secrets in closures of inline actions; read them from
  `serverEnv` inside the action body.
- Route handlers that mutate check `Origin`/CSRF token themselves.

## 6. Env and secrets

- Secrets live only in server env: `shared/config/env.server.ts` with
  `import 'server-only'` (Next). A React (Vite) SPA has **no** secrets — every
  value the build reads is public.
- `NEXT_PUBLIC_*`, `VITE_*` and Rsbuild `PUBLIC_*` are inlined into the JS
  bundle at build time. Only public values (API base URL, Sentry DSN, feature
  flags) get the prefix. Never change Vite's `envPrefix` or Rsbuild's
  `loadEnv` `prefixes` to `''`, and never pass all of `process.env` to
  Rsbuild `source.define`.
- Never pass secrets or full server config as props to client components.
- `.env*.local` is git-ignored; commit `.env.example` with placeholder values.
- Any secret that reached a bundle, log or repo is rotated, not just removed.

## 7. Dependencies and supply chain

- Lockfile committed; CI installs with the frozen command
  (`npm ci` / `pnpm install --frozen-lockfile` / `yarn install --immutable` /
  `bun install --frozen-lockfile`).
- Audit in CI, failing on high+ for production deps:
  `npm audit --audit-level=high --omit=dev` ·
  `pnpm audit --audit-level high --prod` ·
  `yarn npm audit --severity high --environment production` · `bun audit`.
- Unfixable advisory → documented, time-boxed exception, not a disabled job.
- Restrict install scripts (pnpm `onlyBuiltDependencies`); review new deps
  before adding them (`dependency-updates.md`).
- **Secret scanning** on every push/PR over the diff (gitleaks, job in
  `ci.md`) plus the host's push protection if available. A hit fails the job;
  the secret is rotated ("Env and secrets" above), not just deleted from the branch.
- **SAST** on every PR: CodeQL `javascript-typescript` (`ci.md`) — new
  high/critical alerts block merge. Optional in-editor complement: ESLint
  `eslint-plugin-no-unsanitized` for `innerHTML`-style sinks.
- Third-party GitHub Actions are pinned to a **full commit SHA**
  (`uses: owner/action@<sha> # vX.Y.Z`), not a tag; the dependency bot keeps
  them updated.
- **Security-patch SLA** for the runtime framework packages (`next`, `react`,
  `react-dom`, the router, the HTTP client, `dompurify`): critical advisory →
  patched and deployed within **48 h**, high → within **7 days**; others with
  the regular update cycle (`dependency-updates.md`). Until a patch ships,
  apply the advisory's mitigation at the edge (e.g. for the Next middleware
  bypass CVE-2025-29927: the CDN/proxy strips the `x-middleware-subrequest`
  request header) — and `proxy.ts` is never the only auth check (§5).
- A dependency bot (Dependabot or Renovate) is enabled with **security
  updates on** for `npm` and `github-actions` (`dependency-updates.md`).

## 8. Third-party scripts

- Every external script is a full XSS vector — needs team sign-off and an
  entry in the CSP allow-list.
- Next: load via `next/script` with the CSP `nonce` and the latest acceptable
  `strategy` (`afterInteractive` / `lazyOnload`). Vite: add in `index.html` or
  load dynamically after consent.
- Pin versions; static CDN files get `integrity` (SRI) + `crossorigin="anonymous"`;
  prefer self-hosting.
- Tag managers and analytics load only after consent; embeds go in
  `<iframe sandbox>` with the minimum `allow-*` flags.
- Error reporting/analytics scrub PII and tokens (`sendDefaultPii: false`,
  `beforeSend` redaction).

## 9. Abuse protection — rate limits and brute force

Every endpoint an anonymous or cheap caller can hit repeatedly needs a limit:
login, registration, password reset, OTP/2FA verification, "resend email/SMS",
search/export, and any Server Action or route handler that sends mail, costs
money or is expensive. Server Actions are public POST endpoints (§5).

- **Where:** prefer the edge/API gateway/WAF or the backend. When the Next
  server is the only layer that sees the request (BFF, Server Action), limit
  there with a **shared store** (Redis/KV) — never module memory: serverless
  and multi-instance deployments each have their own copy.
- **Keys:** per IP **and** per account/identifier (email, phone) — IP-only
  limits fail against botnets, account-only limits let one IP spray many accounts.
- **Client IP:** read only the header your own proxy/CDN sets and overwrites
  (e.g. `x-real-ip`); the left-most `x-forwarded-for` hop is client-controlled.
- **Responses:** `429` with `Retry-After`; login/reset/register return the
  **same message and timing** whether or not the account exists (no user
  enumeration). After N failures add progressive delay or a CAPTCHA; account
  lockout only with a self-service unlock (lockout alone is a DoS lever).

```ts
// shared/lib/rate-limit.server.ts
import "server-only";
import { headers } from "next/headers";

/** Shared counter store (Redis INCR + EXPIRE, KV, gateway API). */
export interface RateLimitStore {
  hit(key: string, windowSec: number): Promise<number>; // count in the current window
}

export async function clientIp(): Promise<string> {
  return (await headers()).get("x-real-ip") ?? "unknown"; // set by our proxy only
}

export async function isLimited(
  store: RateLimitStore,
  rules: { key: string; limit: number; windowSec: number }[],
): Promise<boolean> {
  const counts = await Promise.all(rules.map((r) => store.hit(`rl:${r.key}`, r.windowSec)));
  return counts.some((count, i) => count > rules[i].limit);
}
```

```ts
// features/login/api/login.action.ts (excerpt)
const ip = await clientIp();
const limited = await isLimited(rateLimitStore, [
  { key: `login:ip:${ip}`, limit: 20, windowSec: 600 },
  { key: `login:acct:${parsed.data.email.toLowerCase()}`, limit: 5, windowSec: 600 },
]);
if (limited) return { ok: false as const, error: "Too many attempts. Try again later." };
```

React (Vite) SPAs have no server layer: limits live in the backend/gateway;
the SPA only handles `429` (show `Retry-After`, disable the submit button).

## 10. File uploads

Client-side checks (`accept`, size in zod) are UX only — the server decides.

- **Size limit** on the server: Next Server Actions
  `experimental.serverActions.bodySizeLimit` (default 1 MB — raise only for
  the upload action's needs), route handlers check `content-length` and the
  bytes read (BFF template above), gateway/body-parser limits on the API.
- **Type by content, not by name:** allow-list MIME types, verify the magic
  bytes, ignore the client `Content-Type` and extension.

```ts
// shared/lib/file-signature.server.ts
import "server-only";

const SIGNATURES: Record<string, number[]> = {
  "image/png": [0x89, 0x50, 0x4e, 0x47],
  "image/jpeg": [0xff, 0xd8, 0xff],
  "application/pdf": [0x25, 0x50, 0x44, 0x46],
};

export async function sniffType(file: File): Promise<string | null> {
  const head = new Uint8Array(await file.slice(0, 8).arrayBuffer());
  for (const [type, sig] of Object.entries(SIGNATURES)) {
    if (sig.every((byte, i) => head[i] === byte)) return type;
  }
  return null; // not on the allow-list → reject
}
```

- **Never serve user files as active content from the app origin.** SVG,
  HTML and XML run script when opened. Store uploads in object storage on a
  separate (cookie-less) domain, serve with `Content-Disposition: attachment`
  (or `inline` only for allow-listed image types), `X-Content-Type-Options:
  nosniff` and the stored, verified `Content-Type`. SVG from users: reject or
  rasterise.
- Generate the stored file name (UUID); never use the client's name in a path.
- Direct-to-storage uploads use **pre-signed URLs** scoped to one key, short
  expiry, and `content-length-range` + `Content-Type` conditions; the
  presign endpoint authenticates and rate-limits (§9).
- Image metadata (EXIF GPS) is stripped before files become public.

## 11. Images — `next/image` (Next)

The image optimizer fetches remote URLs server-side, so its config is an
SSRF / cost surface.

```ts
// next.config.ts (excerpt)
images: {
  remotePatterns: [
    { protocol: "https", hostname: "cdn.example.com", pathname: "/products/**" },
  ],
  dangerouslyAllowSVG: false, // default; SVG can carry script
},
```

- `remotePatterns` lists exact hosts with `protocol: "https"` and a
  `pathname`; no `hostname: "**"`, no user-controlled hosts, no deprecated
  `images.domains`.
- If SVG is unavoidable: `dangerouslyAllowSVG: true` **only** together with
  `contentDispositionType: "attachment"` and
  `contentSecurityPolicy: "default-src 'self'; script-src 'none'; sandbox;"`.
- User-supplied image URLs are not passed to `next/image` — upload them
  (§10) or render them `unoptimized` from the storage domain.

## 12. Sessions

Token storage and refresh are in `http-axios.md`; this is the lifecycle.

- **Logout revokes server-side** (backend logout endpoint invalidates the
  refresh token / session), then clears client state — the
  `tokenStorage.logout()` sequence in `http-axios.md`. Clearing cookies or
  state client-side alone is not logout.
- **Lifetimes are enforced by the backend:** short access token (≤ 15 min),
  idle timeout and an absolute session lifetime on the refresh token. The UI
  may warn before idle expiry; it never extends a session by itself.
- **Password change, role change, "log out everywhere":** the backend revokes
  the user's other sessions; the UI then re-authenticates the current one.
- **Sensitive actions** (change email/password, delete account, payment
  details, show recovery codes) require recent re-authentication (step-up),
  checked by the backend.
- **Cross-tab logout:** a logout in one tab ends the session in all tabs.

```ts
// entities/session/model/cross-tab.ts — used by the session provider
const channel = typeof BroadcastChannel !== "undefined" ? new BroadcastChannel("session") : null;

export const broadcastLogout = () => channel?.postMessage("logout");

export const onRemoteLogout = (fn: () => void) => {
  if (!channel) return () => {};
  const handler = (e: MessageEvent) => {
    if (e.data === "logout") fn();
  };
  channel.addEventListener("message", handler);
  return () => channel.removeEventListener("message", handler);
};
```

The logout handler calls `broadcastLogout()`; the provider subscribes with
`onRemoteLogout(...)` to run the local logout sequence without broadcasting
again (effect justified: external subscription).

## 13. Server → client data (Next RSC)

Everything passed from a Server Component to a Client Component — props,
Server Action return values — is serialised into the HTML/RSC payload and is
readable by the user.

- Server data for the client goes through a **DTO**: a zod schema of only the
  fields the UI needs, parsed in the `*.server.ts` API function. `z.object`
  strips unknown keys, so new backend fields don't leak by default.

```ts
// entities/user/api/user.server.ts
import "server-only";
import { z } from "zod";
import { serverFetch } from "@/shared/api/http.server";

const UserCard = z.object({ id: z.string(), name: z.string(), avatarUrl: z.string().url().nullable() });
export type UserCard = z.infer<typeof UserCard>;

export const getUserCard = (id: string) =>
  serverFetch<UserCard>(`/users/${encodeURIComponent(id)}`, { schema: UserCard });
```

- Never pass whole backend/DB objects, sessions, tokens or `serverEnv` to a
  client component.
- Optional guard rail: enable `experimental.taint` and mark secrets with
  React's taint APIs so passing them to the client throws —
  `experimental_taintUniqueValue("Session token must not reach the client", session, session.token)`,
  `experimental_taintObjectReference("Pass a DTO, not the raw user", rawUser)`.
  Taint is a safety net, not a replacement for DTOs.

## Reviewer checklist

- [ ] No `dangerouslySetInnerHTML` without `sanitizeHtml`; no `innerHTML`/`eval`
- [ ] User-supplied URLs pass `safeHref`; redirect targets pass `safeRedirect`
- [ ] CSP present (nonce in `proxy.ts` for Next, host header for Vite); no `'unsafe-inline'` in `script-src`
- [ ] Security headers from §2 set; `poweredByHeader: false`
- [ ] Tokens only in memory / `httpOnly` cookies; nothing in `localStorage`
- [ ] `SameSite` matches topology; cross-site API goes through a BFF or has `SameSite=None; Secure` + CSRF token
- [ ] Every Server Action / mutating route handler authenticates, authorises and zod-validates its input
- [ ] Object-level authorisation: the user may access *this* record (owner/tenant), not just the action type; path ids validated or encoded
- [ ] BFF proxy: path-prefix allow-list, segment + same-origin check, method/header allow-lists, `Origin` check, body limit, `redirect: "manual"`
- [ ] Server code uses `serverFetch`, never axios; server modules have `import 'server-only'`
- [ ] No secrets in `NEXT_PUBLIC_*` / `VITE_*` / `PUBLIC_*`; `process.env` read only in `shared/config/env*.ts`
- [ ] CI runs the package manager's audit and a frozen install
- [ ] CI runs secret scanning (gitleaks) and SAST (CodeQL); Actions pinned to commit SHAs
- [ ] New third-party script: approved, CSP-listed, nonce/SRI, consent-gated
- [ ] Errors/logs don't leak PII, tokens or stack traces to the client
- [ ] CSP has `report-to`/`report-uri`; Trusted Types at least Report-Only; `Cross-Origin-Resource-Policy` set
- [ ] Login/reset/OTP/expensive actions rate-limited per IP + per account (shared store); no user enumeration
- [ ] Uploads: server-side size + magic-byte check, generated names, served as attachment from a separate domain; no user SVG/HTML inline
- [ ] `next/image` `remotePatterns` exact https hosts + pathname; `dangerouslyAllowSVG` off
- [ ] Logout revokes server-side and propagates across tabs; sensitive actions need step-up
- [ ] Server → client data goes through a DTO, never whole backend objects or secrets
- [ ] Framework security patches within SLA (critical 48 h, high 7 days); dependency bot with security updates on
