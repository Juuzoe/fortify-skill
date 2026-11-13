# Changelog

## v1.1.0, 2026-11-13

- **`references/vibe-coded-20.md`**, the twenty classes AI-written web apps get wrong first, each
  with what to grep, a non-destructive proof and the fix: the Next.js middleware bypass
  (CVE-2025-29927), a public `.git`, Supabase storage and RLS, prices taken from the browser,
  credential stuffing, open databases, third-party scripts without SRI (polyfill.io), SMS pumping,
  prompt injection, weak JWT secrets, races, account pre-hijacking, subdomain takeover, SSRF, path
  traversal, reset poisoning, public source maps, clickjacking, open redirects and user
  enumeration. Seven of them (middleware bypass, open databases, SRI, SMS pumping,
  pre-hijacking, reset poisoning, enumeration) had no recipe before. Stage 2 now seeds every web
  app's plan with the rows that apply.
- **Refuter pass.** Every static-only candidate goes to a fresh subagent briefed to refute it,
  following Cloudflare's security-audit skill. Only candidates that survive are reported as
  findings; "needs validation" is listed without a severity. Judgment stays on the security model.

## v1.0.0, 2026-08-22

First release: recon, personalized test plan, non-destructive proof in a sandbox, report,
then the patch and re-attack loop after the user confirms.
