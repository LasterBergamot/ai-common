# Audit setup

Read by the `repo-audit` skill. The skill holds the procedure; this file holds what the audit
covers here.

- **Repo and board:** `<owner>/<name>`, project #<n>.
- **Marker line:** `_Found in the <Mon YYYY> repository audit._`
- **Not covered here:** <checks that belong to other skills>

## Specialist skills

The skill calls the general ones by itself (technical debt, tests, accessibility, dependencies,
`CLAUDE.md`, security). List only what differs here.

- **Also call:** <project skills, e.g. `compliance-audit`, and for what>
- **Leave out:** <skill, and why>

## Code explorer

Read: <paths>. Hunt for: <project-specific pitfalls>.

## Docs, infra and CI explorer

Read: <paths>. Hunt for: <drift, CI and container checks>.

## GitHub state explorer

Collect: issues, relations, board fields, PRs, Dependabot PRs and alerts, branch protection.

## Cheap reproductions

- <how to reproduce a finding quickly in this repo>
