# Report & finding format

One consolidated `./.security/SECURITY-REPORT.md` (md-only, lightweight) + a tight chat summary.
Qualitative severity + evidence, no CVSS math.

## Rating (every finding)
- **Advisory severity** — what the CVE/CWE/scanner says in the abstract.
- **Effective severity** — what it means **here** (reachability × exposure × data). Drives ordering.
  If they differ, give the one-line reason ("High advisory; Low effective — DoS-class, dev tooling only").
- **Reachability verdict:** `Proven` (exploit ran, evidence) · `Reachable, unproven` (input reaches
  sink, no runtime confirm) · `Not reachable` (traced; guarded upstream) · `Static-only` (say why).
- **Latent findings** — a dangerous sink safe *only* by a distant invariant = **Low/Info**: report as
  latent/defense-in-depth, name the invariant protecting it and the edit that would break it. Don't
  inflate to active, don't discard.
- **Deployment findings** — exist only in the running deploy (platform headers, leaked config, TLS);
  label as such (re-reading code won't find or confirm them).

## `.security/SECURITY-REPORT.md`
```md
# Security Report — <project>
_fortify · <UTC> · target: <local sandbox | host in scope>_

## Executive summary
- Tested: <app type, stack>. Runtime: <performed | skipped because \<reason\>>. External recon: <yes/no/partial>.
- Found <N>: <c>C/<h>H/<m>M/<l>L/<i>Info (effective). Proven: <k>. Fixed: <f>. Escalated: <e>.
- Reused: <claude-security / scanners / tools> · Fable: <used | unavailable→session model>.
- Fix loop: <rounds>; stopped: <flawless | cap | stall→escalated>.

## Findings
### [ID] <Title> — <Effective> (advisory:<X>) — <Proven|Reachable,unproven|Not reachable|Static-only>
- Where: `file:line` (+chain) · Class: <OWASP/CWE> · Type: <code|dependency|deployment|latent>
- Proof (non-destructive): <steps + benign evidence>
- Impact here: <what it exposes; note advisory≠effective + why>
- Mitigated by: <latent only: the upstream invariant + what breaks it>
- Fix: <what changed; round-N diff> — author <Fable|patch-generator|session model>
- Verification: positive control <reproduced: y/n> · re-attack+mutations <failed> · build <pass> · lint/tests <pass>

## Fix-loop log
| Round | Targeted | Closed | Open | Notes |

## Residual / escalated
- <finding> — survived <n> attempts because <reason>; manual action.

## Not tested (never imply coverage you lack)
- <e.g. rate limiting — needs repeated submissions, out of scope — unverified>

## Housekeeping
- Scanners installed: <…>. Sandbox torn down: <yes>. Nothing committed/pushed.
```
Supporting md (gitignored): `recon.md` · `recon-external.md` · `test-plan.md` · `findings.md` · `round-N.md`

## Chat summary (5–8 lines)
Counts by **effective** severity · proven · fixed · escalated + why · **not tested** · reused/Fable ·
"nothing committed". Point to the report.

## Honesty rules
Never imply coverage you didn't achieve (list it under **Not tested**). Unconfirmed = Static-only,
not Proven. A check on one route only isn't the whole app — say so.
