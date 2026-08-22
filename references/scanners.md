# Scanners — breadth layer + secrets

Run established scanners for coverage, fuse with the threat model (`recon.md`) into a prioritized
`.security/test-plan.md`. Prefer claude-security's `scan-researcher`+`scan-verifier` panel; these are
the fallback/complement. Route via `toolbox.md`.

## Roster (by detected stack)
| Area | Tool | Run |
|---|---|---|
| Multi-lang SAST | semgrep | `semgrep --config auto --sarif -o .security/_semgrep.sarif .` |
| JS/TS deps | npm audit | `npm audit --json` (pnpm/yarn equiv) |
| Any deps | osv-scanner | `osv-scanner --format json -r .` |
| Python | bandit / pip-audit | `bandit -r . -f json` · `pip-audit -f json` |
| Go | govulncheck / gosec | `govulncheck ./...` · `gosec -fmt=json ./...` |
| Secrets | trufflehog / gitleaks | see below |
| IaC/containers | trivy | `trivy fs --scanners vuln,secret,misconfig --format json .` |
| Web DAST | nuclei `[A]` | in-scope targets only, `-rl 20` |

**Auto-install** the missing common free ones (`pipx install semgrep bandit pip-audit`; go/pkg for the
rest); on failure, LLM-only for that area and note it. Record every install.

## Secrets — scan history, not just the tree
A secret deleted in the latest commit is still in history and still compromised. Checking `.env` is
gitignored is NOT a secret scan.
- **Preferred:** `trufflehog git file://. --only-verified` (live-checks → a hit is a real leak) or
  `gitleaks detect` / `infisical scan` (full history).
- **Fallback (don't skip):**
  ```bash
  git log -p -S'PRIVATE KEY' --oneline | head
  git grep -nIE '(api[_-]?key|secret|token|password|BEGIN [A-Z ]*PRIVATE KEY|AKIA[0-9A-Z]{16})' $(git rev-list --all) 2>/dev/null | head
  git log --all --diff-filter=D --name-only | grep -iE '\.env|\.pem|credentials'   # once-committed then removed
  ```
- Report location/commit, **never the value** (rule 4). Verified/live = **High**.
- **Remediation ladder:** (1) **rotate** at the provider — non-negotiable; (2) purge history
  (`git filter-repo`) knowing it's already burned; (3) move out of code — **`sops`** (encrypt at rest)
  or **`infisical`**/vault/cloud manager (runtime injection); (4) adoption check: `.sops.yaml`/
  `infisical`/vault present = positive; plaintext committed `.env`/hardcoded = the finding.

## Parse → dedupe → prioritize → `.security/test-plan.md`
Normalize each tool to `class/severity/file:line/why`. Dedupe against threat-model findings.
Prioritize by **reachability × impact** (scanner "critical" in dead code drops; Medium in a hot auth
path rises). Mark exploit-to-prove candidates vs static-only. Cover OWASP/CWE **+ business-logic +
chained**. Autonomous into Stage 3.
Each item: `[P1] <class> @ file:line — why here — proof method (exploit/static) — source (scanner/model)`
