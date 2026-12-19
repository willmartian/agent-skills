---
name: resume
description: Pick a red-green build back up after a cleared context, working out which step is next from what is staged. Use when the user invokes it, or asks where a red-green build got to.
---

# Resume a red-green build

Read `${CLAUDE_PROJECT_DIR}/.claude/red-green.md`, then `git status --short`
and `git diff --cached --stat`. The staged tree is the workflow's memory:
everything approved so far is staged, and anything unstaged is awaiting
review.

Work out where the build got to, newest staged change first:

- Nothing staged — no build in progress. Say so.
- Feature files — step 3 is next.
- Source with stub bodies only — step 4 is next.
- Tests — step 5 is next.
- Source with the stubs filled — the build is done and ready to commit.
- Anything unstaged — that step is awaiting review, not done.

Report in a few lines: the behaviour being built, what is staged, what is
unstaged, and which step comes next. Read the staged feature file so the
behaviour is named from it rather than guessed.

Then stop. Do not start the next step until the user says to.
