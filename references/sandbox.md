# Sandbox — stand up the target to confirm exploits

Turns "a scanner flagged it" into "here's the canary I read". Disposable, benign, isolated.

## Spin-up (container-first)
1. **Container** — `Dockerfile`/`compose` present → `docker compose up -d --build` (throwaway name,
   mapped high random port). Best isolation.
2. **Local port** — else run the detected command (`recon.md`) on a free high port (`PORT=<rand>`),
   killable.
3. **Static/PoC fallback** — can't run (missing services/secrets/hardware) → don't fake it; mark those
   findings **Static-only**, lower confidence.

## Benign environment (never touch real data)
- Fresh/ephemeral datastore (container DB / sqlite temp / seeded test DB) — never prod or the dev's real DB.
- **Seed canaries**: benign markers (`CANARY_<rand>`, a fake "secret", a marker user) so a read proves
  access with no real data.
- Throwaway creds; low- and high-priv test users for access-control/IDOR.
- Health-check (poll port/`/health`) before attacking — don't race.

## During / between rounds
- Non-destructive only (rule 1): read canaries, reach forbidden resources, benign markers; rate-limited.
  Trim evidence to what proves it (redact secrets). Non-local ⇒ rule 2; prefer local repro.
- Between fix-loop rounds: **reset clean** (recreate container / re-seed) and rebuild so a "fixed"
  verdict reflects the patch, not leftover state.

## Teardown (always)
Kill processes, `docker compose down -v`, free ports, delete temp stores. Note it in the report.
