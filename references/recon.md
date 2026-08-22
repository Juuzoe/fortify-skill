# Recon & personalized threat model

Understand *this* project enough to test it intelligently. Prefer claude-security
`scan-inventory`/`explore`; this is the fallback + the threat-model overlay you add regardless.
Output → `.security/recon.md`.

## 1. Stack & shape
- Manifests → language/framework: `package.json`, `requirements.txt`/`pyproject.toml`, `go.mod`,
  `pom.xml`/`build.gradle`, `Gemfile`, `composer.json`, `Cargo.toml`, `*.csproj`.
- App type: web / API / CLI / library / desktop / worker (runtime exploitation applies to servers;
  else static+SCA+secrets+PoC, and say so).
- Run method: package scripts / Dockerfile / compose / Procfile / Makefile / framework default →
  feeds `sandbox.md`.

## 2. Attack surface
- Entry points: routes/controllers/handlers, GraphQL resolvers, CLI parsers, consumers, webhooks,
  uploads, template renderers.
- External inputs: query/body/headers/cookies/path/files/env/callbacks → trace each to its sink.
- Trust boundaries: anon↔auth, user↔admin, tenant↔tenant, service↔service, client-supplied IDs
  used for lookups (IDOR smell).
- Auth/session: mechanism + where verified and where **not**.
- Sinks: raw vs parameterized queries, shell/exec, HTTP clients (SSRF), deserializers, file paths,
  redirects, HTML sinks.

## 3. Deps & config
- Manifests+lockfiles → SCA (`scanners.md`). Secrets locations (`.env*`, config, CI, IaC) — locate,
  never print (rule 4). Dockerfiles/IaC for misconfig (web/API priority).

## 4. Personalized threat model (the "smart" part)
Per entry-point × sink: which OWASP/CWE classes are actually reachable in this code? **Business-logic**
(skip/reorder steps, tamper qty/price, abuse limits)? **Chained** attacks (IDOR→read tenant→escalate)?
Rank by **reachability × impact** — this ranking seeds `test-plan.md`.

## 5. Output `.security/recon.md`
Stack + app type + run cmd · attack-surface table (entry→input→sink→suspected class) · trust
boundaries + auth · candidate business-logic/chains · capability map (from `reuse-registry.md`) ·
prioritized shortlist.
