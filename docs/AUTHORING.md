# Changing and releasing ai-common

## Where things live

- Workflow skills: `packages/workflow/.apm/skills/<name>/SKILL.md`
- Learning skills: `packages/learning/.apm/skills/<name>/SKILL.md`; its agent: `packages/learning/.apm/agents/socratic-reviewer.agent.md`
- Agents: `packages/workflow/.apm/agents/<name>.agent.md`
- Guard scripts: `packages/guards/scripts/`; their registration: `packages/guards/.apm/hooks/guards.json`

## Rules for a workflow skill

- **Generic procedure, project facts elsewhere.** A skill must not name a repo, a label set,
  a milestone, a board number, a command or a path that belongs to one project. Those go in
  the project's `.claude/context/*.md`, and the skill says which file to read. If a new value
  is needed, add it to the matching template in `templates/context/` too.
- Keep `model:` (and `effort:` where it matters) in the frontmatter. APM copies the file
  byte-for-byte, so Claude Code reads them as before.
- State-changing git/gh steps always ask first.

## Skills and agents that call each other

A skill should use another one instead of repeating its procedure: `repo-audit` is the umbrella
audit, `create-pr` runs `triage-dependabot`, `update-documentation` and `convention-reviewer`,
and `close-out` files through `new-issue`.

- **Name it exactly, and say which tool calls it.** A skill goes through the `Skill` tool, an
  agent through the `Agent` tool. One from a plugin carries the plugin's name:
  `engineering:tech-debt`, `pr-review-toolkit:silent-failure-hunter`.
- **Never make a plugin a requirement.** Write what happens when it isn't installed (carry on,
  and say what wasn't covered). Skills of this package may count on each other.
- **Keep the skills callable.** `disable-model-invocation: true` hides a skill from Claude, and so
  from every other skill and agent. Don't set it here. The "ask first" steps are the safeguard.
- **An agent needs `Skill` in its `tools:`** to call skills. It can't ask the user anything, so a
  read-only agent calls only skills that report. Say that in its text.
- **Agents return, skills act.** An agent here reports or drafts; the calling skill shows the
  result to the user and makes the change after approval.

## Extra rules for the learning package

- **Every skill and every agent declares both `model:` and `effort:`.** Here they are not
  optional: tutoring quality depends on them, and the package README lists them. Change the
  README table when you change a value.
- Claude Code honours `effort:` in skill frontmatter. For agents, `effort:` is declared too,
  but if a Claude Code version ignores it there, the agent runs at the session's effort.
  `model:` still applies. Check the Claude Code subagent docs when you upgrade.
- **No-code rule:** every primitive says that it never writes lab code, Dockerfiles, compose
  files, manifests, IaC, scripts or configs, and writes Markdown only. A change must not weaken
  that.
- Project facts come from `.claude/context/learning.md`. A new value goes into
  `templates/context/learning.md` too, under one of its existing headings. Projects copy those
  headings, so don't rename them.

## Test a change before releasing

1. Point a scratch project at your working copy:

   ```bash
   mkdir -p /tmp/apm-try && cd /tmp/apm-try && mkdir -p .claude
   printf 'name: try\nversion: 0.0.0\ntargets: [claude]\ndependencies:\n  apm:\n    - %s\n    - %s\n' \
     "$HOME/Work/repos/personal/ai-common/packages/workflow" \
     "$HOME/Work/repos/personal/ai-common/packages/learning" > apm.yml
   apm install && apm audit
   ```

2. For the guards, install under a throw-away home so your real settings are untouched:

   ```bash
   mkdir -p /tmp/fakehome/.claude && echo '{}' > /tmp/fakehome/.claude/settings.json
   HOME=/tmp/fakehome apm install -g "$HOME/Work/repos/personal/ai-common/packages/guards" --target claude
   ```

   And run `bash packages/guards/scripts/test-hooks.sh`, then the same with
   `VIA_DISPATCHER=1`. Both must end with `failed: 0`, on Linux and in Git Bash.

## Release

1. Bump `version` in the changed package's `apm.yml` (SemVer: a skill that now needs a new
   context-file value is a minor bump before 1.0).
2. Merge it to `main`, then tag the merge commit with **the package's name and version**, and push
   the tag:

   ```bash
   git fetch origin
   git tag workflow-v0.7.0 origin/main && git push origin workflow-v0.7.0
   ```

   The prefix must equal the package's folder name (`workflow`, `learning`, `guards`):
   Dependabot uses it to tell which package a tag belongs to. Tag only the package that changed.
   If two changed, push two tags.
3. Dependabot opens a PR in every project that installs the package. It can't install the files,
   so finish the PR as `USING.md` describes ("Updating a project"). To update a project at once,
   follow the same section by hand.

The plain tags `v0.1.0` to `v0.6.0` are from before this rule, when one tag covered every
package. Keep them, because lock files still refer to them, but don't add new ones.
