---
name: build
description: Build one behaviour through the red-green workflow — the user reviews Gherkin feature files, a stubbed public API, failing tests, then the implementation, one at a time. Use when the user invokes it or asks to build a behaviour this way.
argument-hint: <behaviour>
---

# Red-green

Build one behaviour in five steps. Each ends with the user approving one
kind of change.

Read `${CLAUDE_PROJECT_DIR}/.claude/red-green.md` first: it names the
features, tests, source, public API, stub and commands. Write it with the
user if it is missing.

1. **Discuss.** Decide the behaviour. Write nothing.
2. **Features.** Scenarios in a person's words. If a person would notice it
   breaking it is a scenario; the rest are plain tests.
3. **Public API.** Signatures and doc comments, every body the stub. Alone
   in the diff, and it must build. No change is a normal outcome.
4. **Red.** A definition for every step. Every scenario runs, none skipped,
   each failing on the stub — not on a compile error or a missing step. Say
   so when they all die on the same one.
5. **Green.** Fill the bodies. The tests are the spec — never bend one to
   pass. The diff must show no change to the API, a test or a feature.

- Stop for review after 2, 3, 4 and 5. A failed review goes back to the
  earliest step it affects.
- Stage each approval with `git add`, so `git diff` shows only what came
  after. The staged tree survives a cleared context.
- Run every check yourself, and format before each review.
- Never commit. Once step 5 is approved, the user commits.
