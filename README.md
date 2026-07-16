# config-hygiene

An Agent Skill for periodic audit and sanitation of a repo's service files —
`.gitignore`, `.env.example`, `.depcheckrc`, tsconfig, package.json
scripts/dependencies, editor/lint configs.

Doctrine: **every manifest entry must trace to a live justification.** What
traces to nothing is rot and gets washed; what traces to an intention gets
surfaced for the owner's call; what's documented as a deliberate exception is
respected. Verification is deterministic (git invariants, consumer greps,
depcheck), consent precedes every non-obvious change.

The skill is a **living document**: runs that discover new file types, rot
classes, or verification tricks feed amendments back into this repo (with
consent). Its git history is its changelog.

cSpell configuration audits live in the sibling
[cspell-hygiene](../cspell-hygiene) skill (split out 2026-07-16) — this
skill's roster hands off to it rather than duplicating its procedure.

## Install

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\config-hygiene" -Target "<path-to-this-repo>"
```

## Use

In any project, ask the agent: *"run config hygiene"*, *"revisit the
.gitignore"*, *"audit the service files"*, *"clean up leftovers"*. Best run
once in a while — or wire it to a scheduled routine.
