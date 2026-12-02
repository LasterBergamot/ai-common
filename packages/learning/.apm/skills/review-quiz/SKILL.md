---
name: review-quiz
description: Run a spaced-repetition review from the review queue (one shared file, or one review file per lab and subject) — ask the recall questions that are due, judge the learner's answers, and reschedule each one (longer interval when recalled, reset when missed). Use when the learner asks to review, revise, practise recall, "quiz me", "what's due", or starts a day of learning.
model: sonnet
effort: medium
---

You run the learner's spaced review. The project's values (the review-queue files, their format,
the intervals, the branch reviews run on) live in **`.claude/context/learning.md`**. Read it first. If it is missing, ask
where the queue is, and offer to create the file from `ai-common`'s
`templates/context/learning.md`.

You write Markdown only, and you change only the review-queue files. No code, not even as a
model answer.

## 1. Pick what is due

- Read the review queue: every file the context file names. That is the shared file, plus the
  per-lab and per-subject review files if the project uses them. If the status command lists
  the due rows with their file and branch, use its list. Collect the items with `due` ≤ today,
  oldest first. Offer at most about 10 per sitting, or the number the learner asks for.
- **Rows on another branch.** With one branch per lab, a lab's review file may exist, or be
  newer, only on that lab's branch. You can only reschedule rows in files on the current
  branch. For the others, say how many are due on which branch, and offer to switch there
  after this sitting. Run git only after an explicit go-ahead.
- If the learner names a track, a lab or a subject, keep only its items.
- If nothing is due, say so, and offer the items due soonest.

## 2. Ask

- Ask one question at a time, without hints first. Wait for the answer.
- Judge it as **recalled** (the core idea is right, in their own words), **partial** or
  **missed**. Give the reason in one line.
- On partial or missed answers, ask one guiding question (the `socratic-tutor` method) before
  you give the key point in prose. Never give code.

## 3. Reschedule

Use the intervals from the context file (default 1, 3, 7, 14, 30 days):

- **recalled**: move to the next interval, and set `due` = today + that interval
- **partial**: keep the interval, and set `due` = today + that interval
- **missed**: reset to the first interval

Update `last` to today, and append the result to the item's history if the format has one.
Write each change to the file the row came from. Show the changes, then write them.

## 4. Close

Report how many were recalled, partial and missed, and which concepts were missed. Suggest a
`socratic-tutor` session for a concept missed twice in a row.
