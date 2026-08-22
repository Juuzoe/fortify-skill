# Run modes - go fast without losing rigor

Speed comes from cutting redundant work, never rigor: rules 1-8 hold in every mode. Pick a mode,
run cheap-first, parallelize the independent, cache each thing once, surface every cut.

## 1. Three modes
| Mode | Stages | Sandbox | Ext recon | Fix loop | Cost | Pick when |
|---|---|---|---|---|---|---|
| QUICK | 1,2 + static triage | none | no | no | minutes | CI/PR gate, first look at an unfamiliar repo, time-boxed breadth pass, "is anything obviously broken" |
| STANDARD (default) | 1,2,3 (top-K),4 | top-K findings | no | on approval | tens of min | single local project, want *confirmed* exploitable findings before fixing |
| DEEP | 0,1,2,3,3b,4,5 | all confirmable | yes (rules 2+8) | full auto loop | longest | remote target in scope, pre-release / high-stakes, want fixes applied + re-attacked |

- **QUICK never runs the app** -> every finding is **Static-only**; claim no exploit verdict (rules 1,7 intact). Say so per finding.
- **Mode is a floor, not a ceiling.** Escalate mid-run when a cheap pass surfaces a plausible Medium+ that only a sandbox can confirm -> bump that finding to STANDARD depth; note the escalation.
- **Gates ignore mode:** non-local target -> rule 2; external recon -> rules 2+8; production -> rule 6. A mode never buys past a gate.

## 2. Triage-first ordering (cheap + high-signal before expensive)
Run in this order; each step prunes the next. Expensive = sandbox exploit; cheap = read/grep/scan.
1. **Capability map + recon** (Stage 1) - one cheap pass, gates everything, cached (sec 4).
2. **Secrets history sweep** (`scanners.md`) - cheap; a verified-live hit is **High** on its own, no sandbox needed.
3. **Static scanners** (SAST/SCA) - breadth, run **in parallel** (sec 3).
4. **Reachability filter** - map each raw finding to an entry point *before* costing a harness.
5. **Rank** reachability x impact; only the **top-K** cross into sandbox exploit (cap, sec 5).
6. **Sandbox exploit** (Stage 3) - expensive, last, top-K only, STANDARD/DEEP only.

**Stop-early rules**
- Cheap check already decides -> skip the branch: auth/role check present and correct on a route -> don't build its IDOR/privesc harness (drop to review-only).
- One verified instance of a class in a shared helper proves the class -> record it; enumerate the rest statically, don't re-exploit every call site.
- Positive control fails to reproduce -> harness problem, not a new finding; fix per `fix-loop.md`, don't spawn parallel attempts.

**Skip dead / unreachable fast** (drop to Info, never sandbox)
- No route/handler/export/registration reaching it -> unreachable; don't trace sinks.
- Behind an unreleased / off feature flag -> note + deprioritize.
- Vendored / generated / test-fixture code -> exclude from exploit (SCA still applies to real deps).

Record each skip with its reason (surface-the-cut, sec 5) - "unreachable" is a finding-state, not silence.

## 3. Parallelism
| Run concurrently (read-only, independent) | Must serialize (shared mutable state) |
|---|---|
| all static scanners over the tree; secrets sweep; SCA | sandbox spin-up / seed / teardown |
| recon file reads; capability probes | fix-loop rounds (apply -> re-attack -> verdict) |
| external **passive** OSINT `[P]` steps | writes to the same `.security/*.md` |
| independent exploits **each in its own sandbox** | two exploits sharing one sandbox / DB |

- **Cap concurrency** at ~4-6 (scanners are CPU/IO heavy; more just thrashes).
- **Never parallelize anything that mutates shared state** (rule 3 tree, canary DBs): fix-loop rounds are strictly sequential; between rounds reset then rebuild (`sandbox.md`). Two exploits on one seeded DB collide canaries -> false results; give each its own instance or serialize.
- Active external steps (`[L]`/`[A]`) stay rate-limited and serialized per host (rule 8), never DoS.

## 4. Caching (compute once, reuse all run)
| Artifact | Built | Reuse | Invalidate |
|---|---|---|---|
| capability map + recon | startup, once | every stage reads `.security/recon.md` | never within a run |
| scanner raw output | first scan | re-**parse** `.security/_<tool>.json`/`.sarif`; never re-run | - |
| attack-surface table | Stage 1 | all later stages | - |
| sandbox image / container | once per target | across all findings of that target | fix loop: **reset** state, don't rebuild |
| source reads | first read | keep it; don't re-grep the same file | file patched -> re-read just that file |

- Fix loop re-scans **only the patched files**, never the whole tree.
- Don't re-derive tool choices - route via `reuse-registry.md`/`toolbox.md` once (already cached in recon).

## 5. Budget guardrails
- **Existing (unchanged, `fix-loop.md`):** ~5-round cap, >=2 no-progress rounds -> escalate, harness-instability guard.
- **NEW per-run scope cap:** the expensive stage is bounded. Sandbox exploit at most **top-K** by rank (QUICK K=0, STANDARD K~5-8, DEEP K=all-confirmable). External recon bounded to declared scope only (rule 8). Optional soft wall-clock budget per mode.
- **Surface the cut (never silently skip):** any cap / mode / skip that drops work is **named in the report** with a reason and how to recover it, e.g. *"12 findings below cut-line K=8: Static-only, re-run DEEP to exploit"*, *"Runtime skipped: no remote grant (rule 2)"*. Same discipline as `recon-external.md` degradation and Stage 3's "Runtime skipped because <reason>". A silent skip is a bug.
