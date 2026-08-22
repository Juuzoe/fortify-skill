# Reuse registry — detect, route, fall back

Reuse before reinvent. Detect capabilities at startup, route each stage to the best one, record the
map in `.security/recon.md`. Built-in logic is the fallback.

## Detect
```bash
ls -d "$HOME"/.claude/plugins/marketplaces/*/plugins/claude-security 2>/dev/null && echo "claude-security: present"
```
Scanners/tools: see the detection one-liner in `toolbox.md`. `code-review`: assume available via the
`Skill` tool. Fable: probe once with a trivial `Agent({model:'fable',...})`.

### ⚠️ Probe, don't assume
A capability is "unavailable" **only after a real invocation failed** — never because a dir looks
inactive or a name looks unregistered. Presence on disk ≠ registered this session; absence from your
expectations proves nothing. For each candidate make **one real call**, record `available` /
`failed:<err>` / `not installed`, and report what was *actually* probed. "claude-security not used"
without attempting it is an untested assumption reported as fact — the error this skill exists to avoid.

## Routing — claude-security is the static+verify+patch backbone
Reuse at the **component level** (its front-desk skill is `disable-model-invocation`, so use the pieces):

| Stage / task | Reuse | Fallback |
|---|---|---|
| Recon/inventory | `scan-inventory`,`explore` agents; `claude-security:scan` workflow | `recon.md` |
| Static findings | `scan-researcher` + **`scan-verifier` panel** | scanners (`scanners.md`) + threat model |
| CWE/secrets/SARIF | scripts `cwe.py`,`secret.py`,`sarif.py`,`finding.py` | built-in judgment |
| Fix authoring | **Fable** (`fable-delegation.md`) | `patch-generator` → session model |
| Fix verification | **`patch-verifier` panel** + your re-attack | your re-attack only |
| Regression | `code-review` skill | manual diff review |
| Report shape | `report-spec.md`/`patch-spec.md` | `report-template.md` |

Invoke: agents `Agent({subagent_type:'claude-security:scan-researcher',...})` (also `scan-inventory`,
`scan-verifier`, `patch-generator`, `patch-verifier`, `explore`); workflow
`Workflow({name:'claude-security:scan',...})`; scripts via Bash under the plugin root.

## Divergence rules
- claude-security **never auto-applies** patches. fortify borrows its generation+verification+tooling
  but **owns the apply→re-attack→loop** (working-tree only, never commit).
- Don't duplicate its `CLAUDE-SECURITY-*` report tree — **consume** its findings, render fortify's own
  lightweight md.
- Its output is an **input** to fortify's judgment, not the last word.

## Never delegated away
Runtime exploit-to-prove · the auto patch→re-attack loop · personalized prioritization · external
recon · the non-local gate. No external skill provides these.
