# fortify

A [Claude Code](https://claude.com/claude-code) skill for personalized white-hat security testing,
run with `/fortify`.

fortify maps a project's attack surface, proves real vulnerabilities by exploiting them without
causing damage, and then, once you approve, patches each one and re-attacks until nothing exploitable
survives.

> ⚠️ **Authorized use only.** Test systems you own or have written permission to test. fortify stays
> non-destructive and scope-gated by default (see Safety), but you own how you use it. No warranty;
> see [LICENSE](LICENSE).

## What it does

- **Personalized testing.** fortify reads the stack, threat-models the specific project, and pairs
  that with scanners to pick the tests worth running: OWASP and CWE classes, business-logic flaws, and
  chained attacks.
- **White-hat breakthrough.** It writes a working proof-of-concept, runs it in a sandbox to confirm
  the finding is real, and proves impact with read-only canaries. No destruction, no denial-of-service.
- **Iterative fixes.** After you approve, Fable writes each patch and the security model re-attacks it.
  The builder never grades its own work. The loop runs until nothing Medium or above survives.
- **Broad coverage.** Past the OWASP and CWE core, fortify covers cloud, containers, Kubernetes, and
  IaC, plus advanced classes: SSRF to cloud metadata, request smuggling, CORS, subdomain takeover,
  cache poisoning, prototype pollution, GraphQL, OAuth/OIDC/SAML, race conditions, and LLM prompt
  injection.

## Pipeline

| Stage | What happens |
|------:|--------------|
| **0** | External recon / OSINT and attack surface (gated, passive first) |
| **1** | Recon and personalized threat model |
| **2** | Scanners and threat model produce a prioritized test plan |
| **3** | Breakthrough: proof-of-concept, then sandbox-confirm, non-destructive |
| **3b** | Deployed-configuration verification (live headers, config drift, TLS) |
| **4** | Findings report and a human checkpoint (the only fix gate) |
| **5** | Fix loop: patch, then re-attack until flawless (capped, stall escalates) |

## Run modes

Pick a mode up front to match the time you have:

- **QUICK** runs recon, scanners, and static triage with no sandbox. Every finding stays
  static-only. Good for a CI or PR gate and a first look.
- **STANDARD** (default) adds a sandbox that confirms the top findings before you fix them.
- **DEEP** adds external recon and the full exploit and fix loop for a remote target or a release.

A mode sets how far the pipeline runs. It never buys past a safety gate.

## Safety

Eight rules hold at every stage:

1. Non-destructive proof only. Read-only canaries, no DROP or DELETE, no denial-of-service, rate-limited.
2. Local runs free. A remote target needs an ownership attestation and an explicit host and path scope.
3. Patches stay in the working tree. fortify never commits, pushes, or opens a PR. You decide what to keep.
4. fortify locates secrets and never copies them. It reports the location, not the value.
5. The security model owns every judgment. Fable only builds.
6. Production stays passive by default. Any action with an outward effect needs its own opt-in.
7. No verdict without a positive control. A fix counts as verified only after the same test first
   reproduces the original hole.
8. External recon stays inside the declared scope, passive first, with personal data minimized and redacted.

## Architecture

- **The security model judges; Fable builds.** Patch and harness authoring run on `claude-fable-5`
  subagents. Every security judgment stays on the main model. When Fable is unavailable, the main model
  builds instead.
- **Reuse before reinvent.** fortify detects the installed `claude-security` plugin, Kali and OSINT
  tooling, and standard scanners, and routes to them. Built-in logic covers the gaps.
- **Algorithmic.** Each reference file is a numbered procedure, and `toolbox.md` maps a needed
  capability to the tool that provides it, so fortify routes at runtime instead of reasoning from scratch.

## Install

```bash
git clone https://github.com/Juuzoe/fortify-skill.git ~/.claude/skills/fortify
```

Reload Claude Code, then run `/fortify` inside any project. Update later with:

```bash
cd ~/.claude/skills/fortify && git pull
```

## Codex version

The same skill runs in the OpenAI Codex CLI. It lives in [`codex/`](codex/) and ships the whole
pipeline and safety contract as a self-contained slash command.

```bash
git clone https://github.com/Juuzoe/fortify-skill.git
mkdir -p ~/.codex/prompts
cp fortify-skill/codex/prompts/fortify.md ~/.codex/prompts/fortify.md
```

Run `/fortify` in Codex. The Codex port uses one model for building and judging, so it authors a
fix and then re-verifies it in a separate adversarial pass. See [`codex/README.md`](codex/README.md).

## Layout

```
SKILL.md            # orchestration + safety contract (Claude Code)
references/
  modes.md            # QUICK / STANDARD / DEEP run modes, triage, parallelism, caching
  toolbox.md          # capability -> tool routing (Kali + OSINT + cloud + secret tools)
  reuse-registry.md   # detect installed capabilities, route, fall back
  recon-external.md   # Stage 0 external recon / OSINT (gated)
  recon.md            # inward recon and threat modeling
  cloud-iac.md        # cloud / container / K8s / IaC security (passive)
  scanners.md         # scanner roster, secrets (history + rotation ladder)
  exploit-playbook.md # per-class non-destructive PoCs + payload sourcing
  appsec-classes.md   # advanced classes (SSRF metadata, smuggling, CORS, OAuth, GraphQL, LLM...)
  vibe-coded-20.md    # the 20 classes generated apps get wrong first + the refuter pass
  sandbox.md          # spin-up, isolation, canary data, teardown
  deployed-checks.md  # passive live-deployment verification
  fix-loop.md         # verification discipline + patch/re-attack loop
  fable-delegation.md # Fable subagent contracts
  report-template.md  # report and finding format
codex/                # OpenAI Codex CLI port
  prompts/fortify.md    # self-contained /fortify slash command
  AGENTS.md             # always-on safety guardrails
  README.md             # Codex install + usage
```

## Credits

fortify composes with the `claude-security` plugin and open-source tools: semgrep, trivy, trufflehog,
nuclei, subfinder, and the Kali toolset. It builds on ideas from Strix, PentAGI, and open·kritt.
The refuter pass for static-only findings follows Cloudflare's security-audit skill; the
vibe-coded 20 list follows murphmaxxing's "20 ways someone hacks your vibecoded app".
