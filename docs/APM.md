# APM decisions

Answers to the open questions from lineup#157, settled while setting this up (APM 0.35.0).

## What APM does for us

`apm install` reads `apm.yml`, fetches each dependency at its pinned ref (into
`apm_modules/`), and deploys its primitives into the target's folders. `apm.lock.yaml`
records the resolved commit and a SHA-256 for every deployed file. `apm audit` re-checks those
hashes (drift) and scans for hidden Unicode in the deployed content.

## Decisions

1. **Two packages in one repo.** `workflow` is installed per project; `guards` per machine.
   Hooks don't belong in a project: in a shared repo they would run on every contributor's
   machine. APM installs a sub-folder of a repo as a package
   (`LasterBergamot/ai-common/packages/<name>#<name>-v<version>`).
2. **Deployed files are committed in the project** (`.claude/skills/`, `.claude/agents/`), and
   `apm_modules/` is ignored. Without that, every contributor and CI would need APM and a
   fetch of this repo just to have the skills.
3. **Pinned by tag**, never a branch. The lock file holds the exact commit. *(Amended
   2026-12-16; was one plain tag for the whole repo.)* Each package has its own tags,
   `<package>-v<version>`. With the shared tags, all six releases from v0.2.0 to v0.6.0 changed only
   `learning`, and a version bot would have offered each of them to projects that only use
   `workflow`.
4. **Generic skills read project context files** (`.claude/context/*.md`). That is how one
   skill serves several projects, and why the project-specific skills (for example lineup's
   `compliance-audit` and `supabase-smoke`) stay in their project.
5. **Path-scoped rules stay in each project's `.claude/rules/`.** They are always
   project-specific. APM's `instructions` primitive (`applyTo` globs) would deploy to
   `.claude/rules/` for Claude, but nothing generic needs it yet.
6. **Target: `claude` only.** No second agent is planned (decided in #157 of lineup), so
   the skills keep Claude Code's frontmatter (`model:`, `effort:`, `tools:`) and the hooks
   parse Claude Code's payload. If that changes: other targets deploy skills to
   `.agents/skills/` as plain instructions and ignore the Claude-only keys; the hooks would
   need a payload adapter.
7. **Projects check the installed files in CI.** *(Amended 2026-12-16; was: CI does not run
   `apm audit` yet.)* Two commands, because each misses something (tested with APM 0.35.0, 0.37.0
   and 0.42.0):
   - `apm audit --ci` finds a skill edited by hand. From 0.37.0 on it no longer notices a
     Dependabot PR that nobody finished.
   - `apm install` followed by a check for changed files finds the unfinished PR. It leaves a
     hand-edited skill alone.

   `apm install --frozen` is no substitute: it passes with outdated files.
8. **Dependabot proposes new versions** (`package-ecosystem: "apm"`, weekly). See `USING.md`.

## Known limits

- Dependabot updates `apm.yml` and `apm.lock.yaml`, but not the installed files under `.claude/`
  (dependabot-core#16792 is the open change for that). Until it does, someone runs
  `apm install --force` on the PR's branch. The `triage-dependabot` skill has the steps.
- An older APM can't work with a lock file that a newer one wrote. CI must not use an older version
  than the machine that ran `apm install`.
- Dependabot doesn't cover the **guards**: they are installed per machine, not from a repo.
- `apm install` refuses to overwrite a skill it didn't write; delete the old copy first.
