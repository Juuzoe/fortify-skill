# Fix loop — patch → re-attack until flawless

Runs after the Stage 4 checkpoint. Autonomous, capped, adversarial: **Fable authors, the security
model independently re-attacks.** Builder never grades its own work. Drives on confirmed **Medium+**;
Low/Info reported only. Working tree only, never commit/push (rule 3).

## Verification discipline (read before writing any re-attack)
A false verdict is the loop's worst failure: a false negative burns a round on correct code; a
false positive ships a live vuln.

- **Positive control FIRST.** Before believing a "pass": (1) exploit vs **pre-patch** code MUST
  succeed; (2) same exploit vs **post-patch** MUST fail. Both required — a broken harness passes
  against everything. If (1) doesn't reproduce, the **harness is broken → fix the harness, not the
  code**. Use `git stash`/a copy for the baseline.
- **Triage a "failed" before re-patching.** Check: is the fix actually on disk (`grep` the real
  file — don't trust the builder's summary)? does the harness reproduce the baseline? does it mirror
  the real code path? **Harness output that contradicts the on-disk code means the harness is wrong
  until proven otherwise.**
- **Harness hygiene.** Never verify via inline `-e`/`-c` one-liners with escapes/quotes (shells
  mangle them silently) — write a file. Keep harness source ASCII (build U+2028 etc. via
  `String.fromCharCode`/`\u`). Copy the real function under test; assert on the real artifact.

## Round algorithm
1. **Baseline** — preserve pre-patch code (`git stash`/copy); confirm the exploit reproduces here.
2. **Author fix — Fable** (`fable-delegation.md`); fallback `patch-generator` → session model.
   Give it finding + vulnerable code + proof + remediation direction; not authority over "secure".
3. **Apply**, then **verify on disk** (`grep`).
4. **Reset+rebuild sandbox** (`sandbox.md`) so verification reflects the patch.
5. **Re-attack independently** — exact PoC under the discipline above + 1–2 **bypass mutations**
   (encodings, alt vectors, nesting).
6. **Regression** — (a) the project's **real build** (`next build`/`cargo build`/… — a typecheck is
   NOT a substitute); (b) typecheck+lint; (c) `code-review` skill / claude-security `patch-verifier`
   on the diff; (d) test suite if present.
7. **Verdict** — *Closed*: positive control held, exploit+mutations fail, all regression passes →
   record diff. *Open*: any variant still proves (harness passed triage) → carry to next round.

## Stopping
- **Success:** zero Medium+ survive → flawless. Stop.
- **Cap:** ~5 rounds.
- **Stall:** finding survives repeated patches (≥2 no-progress rounds) or reappears after "fixed"
  → **escalate to user**, don't churn.
- **Harness-instability guard:** ≥2 rounds lost to harness bugs → stop, flag for manual verification.

## Bookkeeping (`.security/round-N.md`)
Findings targeted · patch + diff ref · **positive-control result** · re-attack per finding ·
regression (build/typecheck/lint/tests) · verdicts · carry-forward. Update the report's status table.

## Invariants
Author ≠ verifier · no verdict without a positive control · non-destructive re-attacks (rule 1) ·
working tree only, diffs surfaced.
