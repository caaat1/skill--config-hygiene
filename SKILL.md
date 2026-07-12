---
name: config-hygiene
description: Periodic audit and sanitation of a repo's service/config files — .gitignore, .env.example, .depcheckrc, tsconfig, package.json scripts/deps, editor and lint configs. Finds entries with no living justification (stale keys, shadowed patterns, phantom deps, dead scripts), washes provable rot, surfaces intentional ambiguity for the user's call. Use when the user asks to clean up, revisit, audit, or sanitize config files, or complains about leftovers piling up.
---

# config-hygiene — keep service files true

Config rot is invisible: nothing fails when `.env.example` lies, an ignore
goes stale, or a dependency outlives its consumer. This skill audits the
repo's service files against reality and repairs the divergence.

## Doctrine

**Every manifest entry must trace to a live justification.**

- env key → a consumer reading it
- ignore pattern → a path it actually matches, or a documented convention
- dependency → an import, a bin used by a script, or a config reference
- npm script → an existing target and a reason to run it
- suppression/ignore-list entry → a documented tool-blindness or a dated,
  self-expiring "STAGED" reason

An entry that traces to nothing is rot. An entry that traces to an
*intention* is staged — legitimate only when the intention is written down
next to it (dated comment, project CLAUDE.md, or agent memory).

## Graduated actions

1. **Provable rot** — duplicates, patterns shadowed by broader ones,
   zero-consumer entries with no recorded intent, references to deleted
   files: wash immediately, itemize in the report.
2. **Suspected intent** — plausible future use, unclear ownership, anything
   the user hand-wrote: surface with evidence, ask adopt/keep/remove. Never
   guess an intention into the trash.
3. **Documented exceptions** — deliberate oddities recorded in the project's
   CLAUDE.md (e.g. "`.tmp/` is type-checked on purpose — don't 'fix'"):
   never touch, echo in the report as respected.

Read the project's CLAUDE.md **first**; it is the registry of category 3.

## Audit roster

Work through what exists; skip what doesn't. For each file: read it, trace
every entry, classify per the graduated scale.

- **.gitignore / .prettierignore / eslint ignores / tsconfig exclude** —
  cross-tool alignment (one intent, per-tool dialects); anchoring mistakes
  (`/tmp/` root-only vs `tmp/` any-depth); duplicates and shadowed lines;
  entries matching nothing on disk (verify with `git check-ignore -v` and
  recursive existence checks — a root probe is not enough, patterns are
  usually unanchored).
- **.env.example vs code** — grep `process.env` consumers; every example key
  needs a consumer, every consumer needs an example key; document
  required-vs-optional and true defaults from the code, not convention.
- **Dependencies** — run `npx depcheck` honoring the repo's `.depcheckrc`;
  classify false positives (alias indirection, string references, bin/hook
  wiring) into the rc file *with reasons*; report true positives. Also check
  for deprecated `@types/*` stubs whose runtime package ships its own types
  (depcheck cannot see these).
- **package.json scripts** — every script's binary exists and its file
  targets exist; no two writers competing for one artifact.
- **tsconfig include/exclude** — include entries that match nothing;
  exclude/include collisions (exclude filters include — flag, don't assume).
- **.editorconfig / .prettierrc / .gitattributes** — one consistent
  line-ending and indent story across all three; editorconfig must cover the
  files Prettier ignores.
- **.vscode/settings.json + extensions.json** — settings referencing absent
  files/paths; missing `files.associations` for extensionless rc files.
- **CLAUDE.md** — statements contradicted by current reality (rosters,
  paths, conventions); staleness is rot here too.
- **cSpell configuration** — dictionaries/words can be declared in multiple
  independent sources: repo `.cspell.config.yml` / `.cspellrc.*` /
  `package.json` "cSpell" key, workspace `.vscode/settings.json`, and the
  user's VS Code *profile* `settings.json` — outside the repo entirely (e.g.
  `%APPDATA%\Code\User\settings.json`, or
  `...\User\profiles\<id>\settings.json` for a named profile). The extension
  merges all of them silently: the same dictionary defined divergently in two
  places, or a broken `dictionaryDefinitions[].path` /
  `customDictionaries[].path`, raises no editor diagnostic — cSpell just
  drops what it can't resolve. Check:
  - every dictionary path referenced from any discovered source resolves to
    an existing file (explicit existence check; don't trust the extension to
    surface a missing-path error)
  - the same logical dictionary isn't defined with diverging path/content in
    more than one source — prefer the repo-level config file as the single
    source of truth (it travels with the project; profile settings don't). A
    profile-level dictionary is legitimate only if it's genuinely personal or
    cross-project — that's outside repo scope, so surface as suspected-intent
    (category 2), never wash it as rot
  - word-level duplication *across* multiple dictionary/config files —
    nested per-folder `.cspell.config.yml`s, a root `words:` list, a
    `dictionaryDefinitions`/`customDictionaries` txt file, or a
    settings.json-embedded list. The same word declared at more than one
    scope is noise: keep it at the location closest to where the word
    actually occurs and remove it from broader/upper-level ones. This is
    provable rot (wash it), and it matters beyond tidiness — it's what lets
    a word list get deleted atomically with the folder it belongs to,
    instead of leaving an orphaned duplicate stranded at a higher scope
    after that folder is gone.
  - `words:` entries no longer appearing anywhere in the codebase (cheap grep
    sample; low priority)

## Verification invariants

Run before/after checks so the audit cannot silently change behavior:

- git: `git ls-files --others --exclude-standard` and `git status --short`
  must be identical before and after ignore-file edits (nothing newly
  exposed, nothing newly hidden).
- Spot-check rewritten ignores with `git check-ignore -v` on representative
  paths, including previously-ignored ones.
- cSpell dictionary paths: resolve every path referenced by any discovered
  cSpell config source (repo config, workspace settings, user/profile
  settings) and confirm the file exists on disk before reporting the audit
  clean — the extension won't tell you when one is broken.
- After config edits, run the repo's own gates on affected surfaces (lint,
  format check, targeted tsc) — the repo defines green, not this skill.
- Never hand-derive facts a tool can state: consumers via grep, ignore
  matches via git, dep usage via depcheck.

## Report

End with: washed (itemized, with the proof), asked-and-decided, respected
exceptions, and new findings beyond the roster. Plain prose tables; the user
consents to category-2 actions before they happen, never after.

## Self-amendment — this skill stays alive

This skill is a living document; every run feeds it:

- Encountered a service file **not in the roster**? Audit it anyway from the
  doctrine, then propose adding a recipe for it here.
- Found a **new rot class**, false-positive class, or verification trick?
  Propose the corresponding recipe amendment.
- A recipe proved **wrong or harmful**? Propose its correction with the
  evidence.

With the user's consent, apply such amendments to this SKILL.md in its own
repo and commit there with a message stating the lesson. Boundary: only
*generalizable* lessons enter the skill; project-specific facts go to that
project's CLAUDE.md (deliberate exceptions) or agent memory (intentions).
The skill's git history is its changelog.
