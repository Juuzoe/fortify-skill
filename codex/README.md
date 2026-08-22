# fortify - OpenAI Codex CLI port

`/fortify` for the [Codex CLI](https://developers.openai.com/codex/cli): personalized white-hat
security testing and hardening. Maps a project's attack surface, proves real vulnerabilities by
exploiting them without causing damage, then - once you approve - patches each one and re-attacks
until nothing exploitable survives.

> **Authorized use only.** Test systems you own or have written permission to test. fortify stays
> non-destructive and scope-gated by default (see Safety), but you own how you use it.

## What it does
- **Personalized testing.** Reads the stack, threat-models the specific project, pairs that with
  scanners to pick the tests worth running: OWASP/CWE classes, business-logic flaws, chained attacks.
- **White-hat breakthrough.** Writes a working proof-of-concept, runs it in a sandbox to confirm the
  finding is real, proves impact with read-only canaries. No destruction, no denial-of-service.
- **Iterative fixes.** After you approve, the model authors each patch with `apply_patch`, then
  **re-attacks it in a fresh adversarial pass** (positive control first). The loop runs until nothing
  Medium or above survives.

## Codex vs the Claude Code skill
Same pipeline, same 8 safety rules. Two adaptations for Codex:
- **No Fable subagent.** Codex uses one model for build and judge. fortify keeps the discipline by
  splitting them into separate PASSES: author the fix, then verify it with a clean adversarial
  re-attack. Never grade code in the pass that wrote it.
- **No plugin dependency.** Instead of the `claude-security` plugin, fortify reuses whatever scanners
  and tools are already installed (semgrep, trivy, trufflehog, nuclei, the Kali toolset, ...) and
  routes to them; built-in judgment covers the gaps. Edits go through `apply_patch`; commands through
  `shell`.

## Install
Copy the slash-command prompt into your Codex prompts directory:
```bash
git clone https://github.com/Juuzoe/fortify-skill.git /tmp/fortify
mkdir -p ~/.codex/prompts
cp /tmp/fortify/codex/prompts/fortify.md ~/.codex/prompts/fortify.md
```
Open Codex in any project and run `/fortify`.

**Optional - always-on guardrails.** Drop `codex/AGENTS.md` where Codex reads always-on
instructions, so the 8 safety rules hold even outside a `/fortify` pass:
```bash
cp /tmp/fortify/codex/AGENTS.md ~/.codex/AGENTS.md        # global, all projects
# or, project-scoped, merge into the project's own AGENTS.md:
cat /tmp/fortify/codex/AGENTS.md >> ./AGENTS.md
```

## Usage
1. `cd` into the project (or provide a remote target you are authorized to test).
2. Run `/fortify`.
3. It runs Stages 0-4 autonomously (the non-local rule-2 gate is the only interrupt), writes
   `./.security/SECURITY-REPORT.md`, and **stops for your approval** before fixing.
4. Approve to enter the Stage 5 fix loop: patch -> re-attack -> until no Medium+ survives (capped;
   a stall escalates to you). Nothing is ever committed or pushed - review the diffs yourself.

State lives in `./.security/` (Markdown only, gitignored). Findings report location, never secret
values.

## Safety
Eight rules hold at every stage (full text in `prompts/fortify.md` and `AGENTS.md`):
1. Non-destructive proof only (read-only canaries, no DROP/DELETE, no DoS, rate-limited).
2. Local free; a remote target needs an ownership attestation + explicit host/path scope.
3. Fixes stay in the working tree - never commit/push/PR.
4. Secrets located, never exfiltrated - report `file:line`, not the value.
5. Judgment stays on the security model; building is a separate step, judged by a fresh pass.
6. Production passive by default - outward-effecting actions need their own opt-in.
7. No verdict without a positive control - a fix is verified only after the harness first reproduces
   the original vuln.
8. External recon scope-locked and passive-first - minimise/redact PII, never use a found credential.

## Deep references
`prompts/fortify.md` is self-contained. The full per-stage algorithms are **shared with the Claude
Code skill** in this repo's [`../references/`](../references/): `toolbox.md` (capability -> tool
routing), `recon-external.md` (Stage 0), `recon.md`, `scanners.md` (secrets history + rotation),
`exploit-playbook.md` (non-destructive PoCs + payloads), `appsec-classes.md` (advanced classes),
`sandbox.md`, `deployed-checks.md`, `fix-loop.md` (verification discipline), `report-template.md`,
`modes.md` (QUICK/STANDARD/DEEP run modes), `cloud-iac.md` (cloud/container/K8s/IaC). Clone the repo
and read them for depth.
