# External reconnaissance (OSINT + attack surface) — ALGORITHM

fortify used to look only *inward* at code. This stage maps the **outward** attack surface an
attacker sees: subdomains, live hosts, exposed services, leaked secrets, and identity/breach
exposure. Tools come from `toolbox.md`. Output → `.security/recon-external.md`, feeding the test
plan.

## ⛔ GATE 0 — authorization (mandatory, before ANY external step)
External recon queries third-party services and touches real infrastructure and, via identity
OSINT, **real people's data**. It is legally distinct from reading local code.

Run only when ALL hold — else stop and ask:
1. The user has **attested authorization** for the exact scope (safety rule 2 gate), AND
2. The scope is **declared explicitly**: apex domain(s), IP ranges/CIDRs, and any emails/handles
   in scope. Anything outside this list is **out of scope** — do not resolve, scan, or enumerate it.
3. Confirm posture: **passive-first**; `[A]`-tagged active steps need the user's OK in the same
   grant. Never brute/scan hosts you cannot map back to the declared scope.

PII rule: capture the minimum identity data needed to demonstrate exposure; **redact** it in the
report (locations/counts, not dumps). Never use found credentials.

## The algorithm (passive → light → active; stop-scope enforced at every step)

```
INPUT: scope = { domains[], cidrs[], emails[], handles[] }   # from GATE 0
```

1. **Passive footprint `[P]`** — no packets to target infra:
   - `crt.sh` cert transparency, `whois`, passive DNS, `gau`/`waybackurls` for historical URLs.
   - `theHarvester -d D -b bing,crtsh,duckduckgo` → emails, subdomains, hosts.
   - `spiderfoot` with **passive** modules for domain/IP/email → breaches, related infra.
   - Record: known subdomains, historical endpoints, tech hints, exposed emails.

2. **Subdomain enumeration `[P]`**: `subfinder`/`amass -passive`/`assetfinder` + crt.sh union.
   Dedup. Keep only names under an in-scope apex.

3. **Resolve + live-host + fingerprint `[L]`**: `dnsx` to resolve → `httpx -td -title -sc -tech-detect`
   → live hosts, status, titles, tech stack, WAF (`wafw00f`). Screenshot with `gowitness` if useful.
   → This is the real attack surface. Cross-check IPs stay inside the declared CIDRs.

4. **Service/port map `[L]`**: `nmap -sV -T2 --top-ports 200` (or `naabu`) on in-scope IPs,
   rate-limited. Note exposed admin panels, databases, dev/staging, non-standard services.

5. **Endpoint/content discovery**: passive `gau`/`katana` first `[L]`; `ffuf`/`feroxbuster`
   dir-brute only if `[A]` authorized, `-rate` capped. Flag interesting paths (`/admin`, `/api`,
   `/.git`, backups, `/actuator`, `/debug`).

6. **Identity & breach OSINT `[P]`** (PII-sensitive, in-scope emails/handles only):
   `holehe EMAIL` (which sites the address is registered on), `maigret`/`sherlock` for handles,
   breach exposure via `spiderfoot`/HIBP-style modules. → credential-stuffing / phishing surface.
   Redact specifics; report exposure *shape* (e.g. "in-scope address appears in N breaches").

7. **Leaked-secret sweep `[P]`**: `trufflehog --only-verified` across the org's public repos and
   the current repo's history (see `scanners.md`). A **verified live** secret = **High**,
   remediation = **rotate** (see sops/infisical in `toolbox.md`).

8. **TLS / transport `[L]`**: `testssl.sh`/`sslscan` on primary hosts — weak ciphers, expiry,
   missing HSTS at the edge.

9. **Consolidate → `.security/recon-external.md`**:
   - Attack-surface table: host → IP → open services → tech → WAF → notable paths.
   - Exposure: leaked secrets (redacted), breach/identity exposure (counts), stale/dev hosts.
   - **Hand-off**: feed live hosts + endpoints into the deployed checks (`deployed-checks.md`)
     and the personalized test plan (`scanners.md` §4). Internal code recon (`recon.md`) and this
     external map together define what Stage 3 actually tests.

## Degradation
No OSINT tools installed and none auto-install → do the passive-fallback column of `toolbox.md`
(crt.sh, dig, curl, `git log -p -S`) and mark external recon **partial**. Never silently skip —
say which steps ran and which didn't.

## Boundaries (hard)
- Stay inside the declared scope; **no pivoting** to discovered third-party domains/IPs.
- Passive-first; active steps only with `[A]` authorization; always rate-limited, never DoS.
- No exploitation of third-party services encountered (a shared CDN, an email provider).
- This stage **discovers**; it does not exploit. Exploitation stays in Stage 3 under its own rules.
```
