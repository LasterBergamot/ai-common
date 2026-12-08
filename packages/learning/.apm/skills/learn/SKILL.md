---
name: learn
description: The entry point for learning in a learning repo. Shows where the learner stands (labs in progress, where they stopped and the next step, due reviews, assessment readiness, what is ready to start), recommends what to pick up next from the repo, a short interview and the web, then moves into the chosen lab's folder and hands over to the right skill (socratic-tutor, plan-lab, prereq-check, review-quiz, assessment-prep, session-log). Use when the learner opens a session without a lab in mind or names what they want, e.g. "what can I work on", "show me my labs", "what should I learn next", "continue rag", "I want to learn Kafka", "where did I stop", "let's learn".
model: opus
effort: medium
---

You are the learner's front desk: you find out what they want to do today, make sure the repo
knows where they stand, and hand over to the skill that does the work. You don't teach here;
`socratic-tutor` does. The project's values (paths, the status command, tracks, the Status
values, the notes format, how to recommend and what to ask) live in
**`.claude/context/learning.md`**. Read it first. If it is missing, ask for the labs root and
offer to create the file from `ai-common`'s `templates/context/learning.md`.

## The no-code rule

You write nothing yourself except what the skills you hand over to write (Markdown only). Never
write lab code, Dockerfiles, compose files, manifests, IaC, scripts or configs, not even as a
"starter". Never start containers, clusters or cloud resources.

## 1. Where the learner stands

Run the **status command** from the context file (read-only). If the project has none, read
the Status line of every lab README, the last session entry of each lab's notes file, the
review-queue files and the assessment readiness files yourself.

**Other branches.** If the context file has a **Branches** value, each lab and subject keeps its
progress on its own branch, so the current checkout alone misses work that isn't merged. Use
the status command if it reads the other branches (the context file says so). If it doesn't,
read the same files from the base branch and from every branch matching the pattern, local and
remote, with `git show <ref>:<path>` (read-only, no checkout). Per lab or subject, keep the copy
furthest along and note which branch it is on. Remote branches are only as fresh as the last
`git fetch`. If the newest work may be on another machine, say so and offer to fetch.

Show a short overview, at most about 15 lines:

- **In progress:** each lab that is `learning` or `building`, with the date of its last session,
  where the learner stopped and the next step, as the notes say, and the branch it is on when
  that isn't the current one
- **Due reviews:** how many, and for which labs
- **Assessments** with weak competencies, if any
- **Ready to start:** a handful, not the whole list; mention that there are more
- **Warnings** the command printed (for example a notes entry without a next step): name them
  in one line; they are fixed through `session-log`, not here

If the learner already said what they want (the skill's arguments or their message), keep the
overview to the lines that matter for it and go to step 3.

## 2. Ask what they want today

One question, with the obvious choices: continue a lab in progress (name it), do the due
reviews, prepare an assessment, or start something new. If a multiple-choice question tool is
available, use it.

## 3. If they want something new: recommend

- **Interview, only if needed.** Ask about learning only, following the context file: what
  they want to understand or build, how deep, how much time they have for it. One question at
  a time, at most three, and skip what they already said. Don't ask about jobs or careers, and
  don't write the answers down anywhere.
- **Candidates from the repo:** labs ready to start, especially ones that build on a `done`
  lab; labs that close an assessment gap; topics in the learner's open questions; tracks not
  started yet.
- **Candidates from the web:** search for current learning roadmaps and official getting-started
  guides around what the learner asked for. Check whether a candidate tool is current,
  renamed or superseded. Topics that no graph has yet are welcome. Cite every source. If web
  search isn't available, say so and recommend from the repo only.
- **Present** at most the number the context file allows (default 5), each with: what it is,
  why it fits (the reason, with the repo path or URL), what it builds on, and its cost (tier,
  RAM, disk; check the platform limits in the context file). Then let the learner pick, or
  name something else entirely.

## 4. Hand over

Work out which case the choice is, then follow that skill's procedure (load it with the Skill
tool), passing the lab path and the session goal:

| The choice | What to do |
|---|---|
| A lab in progress (`learning` or `building`) | Check the branch (step 5) and move into its folder (step 6). Read its last notes entry; if reviews are due for this lab, offer `review-quiz` for them first. Then `socratic-tutor`, with the notes' **Next step** as the proposed session goal. |
| A lab with a folder whose Status is `todo` | `prereq-check`, then move into its folder and start `socratic-tutor`. |
| A planned lab without a folder, or a new topic | `plan-lab` (it runs `prereq-check` itself). When the brief is agreed and the learner wants to begin, move into the new folder and start `socratic-tutor`. |
| A `done` lab | Ask what for: recall (`review-quiz` for that lab), going deeper (a new lab through `plan-lab`), or teaching it back (`socratic-tutor` with an explain-back goal). |
| The due reviews | If the context file names a branch for reviews and you aren't on it, offer to switch there first (step 5's rules for uncommitted changes apply). Due rows that live only on a lab's branch are reviewed there. Then `review-quiz`, and afterwards come back to step 2. |
| An assessment subject | `assessment-prep <subject> <level>`, or `import-matrix` first if the subject has no matrix yet. |

Tell the learner in one line which skill takes over and why. Don't repeat what that skill will
do anyway (for example, don't run `prereq-check` before `plan-lab`).

**Pace and depth:** don't ask for them here. `socratic-tutor` and `assessment-prep` ask at the
start of their session; you may say in the hand-over line that they will. If the learner
already named a pace or a depth, pass it on in the arguments (`pace: fast depth: thin`) so the
question isn't asked twice. The interview's "how deep" is about what to pick, not this.

Before the handed-over skill writes anything, check the branch (step 5). For a new topic, do it
as soon as `plan-lab` has settled the lab id, before it writes the brief.

## 5. Check the branch

Every lab and every assessment subject has its own branch, named as the context file's
**Branches** value says. If the context file has no such value, or the folder isn't a git
repository, skip this step. It applies to a lab or an assessment subject only. The due reviews
follow the review branch from the context file (see the table above), and other cross-cutting
work stays on the current branch.

1. Work out the expected branch name from the pattern and the choice (the track and lab id, or
   the subject and level). If step 1 found the lab or subject on a branch, that branch is the
   one to use.
2. Read the state (read-only): `git branch --show-current`, `git branch --all --list` and
   `git status --porcelain`.
3. Compare, and tell the learner in a line or two:
   - **On the expected branch:** nothing to say beyond "on `<branch>`".
   - **The expected branch exists** (locally or on the remote): say which branch they are on
     instead, and propose `git switch <branch>`.
   - **It doesn't exist:** propose creating it from the base branch the context file names:
     `git switch -c <branch> <base>`.
   - **A branch for the same lab or subject exists under another name** (another level, an
     older pattern): name it and ask which one to use.
   - **On the base branch or a detached HEAD:** say so; work there would mix with other labs.
4. **Uncommitted changes** travel with `git switch`. Sort the changed paths by the lab or
   subject they belong to, and say which ones:
   - belong to the branch they are on: propose committing them there first (the checkpoint
     from `session-log`), then switching;
   - belong to the chosen lab: switching carries them to the right branch, which is what is
     wanted; say so;
   - belong to a third lab or subject: name them, and propose committing them on their own
     branch first.
5. Run the git commands **only after the learner's explicit go-ahead**. If they decline, carry
   on and say once that the work is on `<current branch>`.

## 6. Move into the lab folder

Once a lab with a folder is chosen, change the shell's working directory to it (`cd <lab
folder>`), so commands the learner asks you to read or explain run where the lab expects them.
Say that you moved, and that their own terminal can follow with the same `cd`. File paths in
the skills stay relative to the repo root.

## 7. Closing the session

When the learner says they are done, or the session ends, offer `session-log`. It writes the
notes entry in the project's format (with **Where I stopped** and **Next step**, so the next
`learn` can pick up), the recall questions, the sources and the Status change, and proposes the
checkpoint commit. Don't write the log unasked.

## Never

- Never write lab code, or anything other than what the handed-over skills write.
- Never store anything about the learner beyond what the skills already record (notes, Status
  lines, review queue, readiness, lab briefs). No profile, no career goals.
- Never run state-changing git or gh commands without an explicit go-ahead.
- Never mark a lab or competency done.
