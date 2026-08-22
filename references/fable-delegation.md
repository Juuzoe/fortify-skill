# Fable delegation — the "build" hands, not the "judge"

Judgment stays on the security model; only **building** goes to Fable (`claude-fable-5` via
`model:'fable'` subagents). This is "use Fable for the non-cybersecurity parts".

**To Fable (build):** author a fix/patch · ideate a test approach · implement an approved harness
(only after the security model judges the idea worth building — the "if positive, implement" gate).
**Never to Fable (judgment):** is it vulnerable · craft exploit PoCs · did the exploit work · does the
fix hold · severity · which ideas are "positive".

## Invocation
```
// Author a fix
Agent({ subagent_type:'general-purpose', model:'fable', description:'Write security fix', prompt:
`You are the BUILDER — do NOT judge exploitability (confirmed). Write the minimal idiomatic fix,
matching surrounding style.
Finding: <class, file:line>
Vulnerable code: <snippet>
Proven by: <non-destructive proof>
Remediation direction: <from findings.md>
Edit the working-tree file(s). Don't touch unrelated code, don't weaken tests, don't commit.
Return: files changed + a 1–2 line explanation.` })
```
Then the security model **independently re-attacks** (`fix-loop.md`).

```
// Ideate  → security model picks which to build
Agent({ subagent_type:'general-purpose', model:'fable', description:'Ideate test approach',
  prompt:`Propose concrete ways to TEST for <area>. Each: what it checks, how implemented, expected signal. Design only.` })

// Implement an approved harness
Agent({ subagent_type:'general-purpose', model:'fable', description:'Implement test harness',
  prompt:`Implement this approved harness: <design>. Self-contained under .security/ or the test dir; non-destructive; return files created.` })
```

## Fallback (Fable unavailable)
Probe once at Setup. If `model:'fable'` errors → route the same prompts to the **session model** and
**note it in the report**. Skill stays fully functional; only the Fable flavor is lost.

## Notes
`model:'fable'` = `claude-fable-5`. Fable edits the working tree; the security model captures `git diff`,
runs regression, decides accept/reject. Fable never has the last word on security.
