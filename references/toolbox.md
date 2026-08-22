# Toolbox — capability → tool routing (the fast path)

Route by this table instead of re-deriving tool choices each run. Rule: **try preferred; if
`command -v` misses, try the next; else the passive/curl fallback; else note "degraded".**
On Kali most of these are preinstalled. Auto-install only common free ones (npx/pipx/go/pip);
never anything needing root beyond a package manager. Record what ran in `.security/`.

**Posture tags:** `[P]` passive/no packets to target · `[L]` light active (rate-limited, safe)
· `[A]` active/aggressive → **gated**: needs the engagement authorization AND stays
non-destructive + rate-limited. Never run `[A]` on a target you can't prove is in scope.

## Detection one-liner
```bash
for t in subfinder amass assetfinder dnsx naabu nmap httpx whatweb nuclei ffuf gobuster \
         katana gau waybackurls theHarvester holehe maigret spiderfoot recon-ng trufflehog \
         gitleaks sops infisical wafw00f testssl.sh sslscan gowitness semgrep trivy prowler \
         wpscan; do command -v "$t" >/dev/null 2>&1 && echo "have: $t"; done
```

## Routing matrix

| Capability | Preferred | Fallbacks | Passive fallback (no install) |
|---|---|---|---|
| Subdomains | `subfinder -silent -d D` `[P]` | `amass enum -passive -d D`, `assetfinder D` | `curl -s "https://crt.sh/?q=%25.D&output=json"` |
| DNS records | `dnsx -silent` `[P]` | `dnsrecon -d D` | `dig +short any D`, `host D` |
| Live hosts + tech | `httpx -silent -td -title -sc` `[L]` | `whatweb -q`, `httprobe` | `curl -sSI` per host |
| Ports/services | `nmap -sV -T2 --top-ports 200 IP` `[L]` | `naabu -silent -host IP` `[L]`, `rustscan` | `nc -zv` a few known ports |
| WAF detect | `wafw00f URL` `[P]` | — | header inspection |
| Content/URLs (passive) | `gau D` `[P]` | `waybackurls D`, `katana -silent -u URL` `[L]` | `curl` robots.txt/sitemap |
| Dir/endpoint brute | `ffuf -w LIST -u URL/FUZZ -rate 20` `[A]` | `feroxbuster`, `gobuster dir` `[A]` | — (skip; note it) |
| Vuln templates | `nuclei -silent -rl 20 -u URL` `[A]` | — | manual per-class checks |
| Email/employee OSINT | `theHarvester -d D -b bing,crtsh` `[P]` | `recon-ng` | `curl` search/crt.sh |
| Email → account enum | `holehe EMAIL` `[P]` (PII-sensitive) | `maigret USER`, `sherlock USER` | — |
| OSINT automation | `spiderfoot -s TARGET -m <passive modules>` `[P/L]` | `recon-ng` | manual |
| Secrets (repo+history) | `trufflehog git file://. --only-verified` `[P]` | `gitleaks detect`, `infisical scan` | `git log -p -S` pickaxe |
| Secrets remediation | `sops` (encrypt at rest), `infisical` (managed) | vault/1Password | env + rotate |
| Screenshots | `gowitness scan -f hosts.txt` `[L]` | `aquatone`, `eyewitness` | — |
| TLS posture | `testssl.sh URL` `[L]` | `sslscan`, `nmap --script ssl-enum-ciphers` | `curl -sv` cert |
| CMS (WordPress) | `wpscan --url URL --enumerate vp,u --throttle 500` `[A]` | — | version fingerprint |
| Cloud config | `prowler`, `scoutsuite` `[P/L]` (needs read creds) | — | manual IAM review |
| SAST | `semgrep --config auto` | `bandit`, `gosec` | LLM threat-model |
| SCA / IaC / images | `trivy fs/image/config` | `osv-scanner`, `npm audit`, `govulncheck` | manifest review |

## Cloud / IaC / container / K8s (passive) — see `cloud-iac.md`
| Capability | Preferred | Fallbacks | Passive fallback |
|---|---|---|---|
| IaC misconfig (TF/CFN/ARM/Bicep) | `checkov -d . -o sarif` `[P]` | `tfsec .`, `trivy config .`, `kics scan -p .` | grep (`0.0.0.0/0`, `public-read`, `"*"`) |
| Container image scan | `trivy image IMG --scanners vuln,secret,misconfig` `[P]` | `grype IMG` | `docker history --no-trunc` |
| SBOM | `syft IMG -o spdx-json` `[P]` | `trivy image IMG --format cyclonedx` | lockfile/manifest list |
| Built-image CIS / Dockerfile | `dockle IMG` `[P]` · `hadolint Dockerfile` `[P]` | `dive IMG --ci` | manual review |
| K8s CIS / posture | `kube-bench run` `[L]` · `kubescape scan .` `[P]` | `trivy k8s` `[L]`, `kube-hunter --passive` `[P]` | RBAC/privileged/hostPath grep |
| Cloud config posture | `prowler aws -M json` `[gated]` | `scout aws\|azure\|gcp`, `cloudsploit scan` | manual IAM/SG/bucket review |
| Secrets in IaC/state | `trufflehog filesystem . --only-verified` `[P]` | `gitleaks detect` over `*.tfstate`/`*.tfvars` | `git log -p -S` pickaxe |

`[gated]` = reads a live cloud account → READ-ONLY creds + in-scope account only (rules 2, 6, 8).
Never `apply`/`destroy`/create/mutate a resource or call a write API.

## Advanced-class tools — see `appsec-classes.md`
| Capability | Preferred | Fallbacks | Passive fallback |
|---|---|---|---|
| CORS misconfig | `corsy -u URL` `[L]` | `nuclei -tags cors` | curl with `Origin:` reflection test |
| Subdomain takeover | `nuclei -t takeovers -u URL` `[L]` | `subjack`, `subzy` | CNAME + provider fingerprint |
| GraphQL abuse | `graphql-cop -t URL` `[L]` | `nuclei -tags graphql`, introspection query | manual introspection POST |
| Request smuggling / cache | `nuclei` workflows `[A]` | `smuggler.py` (detect only) | header/cache-key probes |

## Repo-tool notes (from the requested references)
- **trufflehog** — prefer `--only-verified`: it confirms a secret is *live*, cutting noise. Scans
  history/filesystem/S3/GCS. A verified hit is **High**, remediation = **rotate**, not delete.
- **holehe / spiderfoot** — external identity/breach OSINT. Powerful and **PII-heavy**: run only
  in an authorized engagement, passive modules first, and minimise/redact personal data captured.
- **sops / infisical** — remediation targets, not scanners (infisical also has `scan`). When
  secrets are found in code, the fix is "rotate + move to `sops`-encrypted files or `infisical`/
  vault", and detect whether either is already adopted (good sign) vs plaintext env.
- **PayloadsAllTheThings** — payload/technique corpus; see `exploit-playbook.md` "Payload sourcing".
- **strix / pentagi / open-kritt** — autonomous-pentest methodology fortify already embodies
  (specialised recon/exploit/post-exploit agents, validate-with-PoC, dedup, ranked export). Borrow
  the *structure*, not a dependency.
```
