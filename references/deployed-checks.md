# Deployed-config verification (passive)

Source shows *intent*; the deployment shows *reality* — platforms inject/strip/override headers and
dev-only exceptions can leak to prod. These findings exist only against the running deploy.
**Strictly passive** (read-only requests a browser already makes); non-local ⇒ rule 2 gate first.

**Side-effects need their own opt-in** (rule 6): form submits, anything that writes/mails/charges/
notifies, or **repeated** requests to probe rate-limits. Most-privacy option on consent banners.

## Checklist
1. **Headers actually shipped** — diff live vs config: CSP (present? identical? note every diff),
   HSTS (max-age/includeSubDomains/preload), `X-Content-Type-Options`, `Referrer-Policy`,
   `X-Frame-Options`/`frame-ancestors`, `Permissions-Policy`, COOP/CORP, `X-Powered-By`/`Server` off.
2. **Dev exceptions leaked to prod** ← high-value — shipped CSP must NOT contain `'unsafe-eval'`,
   dev-tool origins, debug/telemetry hosts, `*`, permissive `connect-src`.
3. **Platform-injected headers the app never set** ← how L1 was found — headers live but absent from
   code: `Access-Control-Allow-Origin` (esp. `*`; check `Allow-Credentials` — wildcard+creds =
   serious), `Cache-Control: public` on personalised content, anything contradicting stated posture
   (`ACAO:*` beside `CORP:same-origin`) → **config drift**; material once a gated route ships.
4. **Transport** — http→https redirect; TLS chain verifies; HSTS long-lived + preload if claimed.
5. **Artifact/path exposure** (read-only GET, follow redirects to terminal status): `/.env`,
   `/.git/config`, `/package.json`, `/*.js.map`, `/.well-known/`, backup exts (`.bak/.old/.sql/.zip`),
   framework debug routes → expect 403/404.
6. **Routing/redirects** — unknown path → 404 (not 500). Open-redirect probes (all must stay
   same-origin, judge final `Location`): `//evil.example`, `/\/evil.example`, `//evil.example/%2e%2e`,
   `/<prefix>//evil.example`, encoded variants.
7. **Cookies/consent** — any `Set-Cookie` before consent? Flags: `Secure`, `HttpOnly`, `SameSite`.
8. **Client-side** — console errors + CSP violations on load AND interaction; check >1 page type
   (static, dynamic, form) before concluding "clean".

## Reporting
Label **Deployment** findings clearly (not in code, not confirmed by re-running static). Include the
observed header/response. If the platform (not the app) is the source, say so and recommend pinning
the value in app config.

## Limit — rate limiting
Proving a rate limit needs **repeated** requests (consumes quota, looks like an attack). Untestable at
single-request scope — **say so**, don't imply coverage. Offer: test it on the local sandbox, or have
the user confirm from platform config.
