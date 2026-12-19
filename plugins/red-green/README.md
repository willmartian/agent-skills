# red-green

Build one behaviour at a time with Claude Code, reviewing each step before
the next begins:

1. **Discuss** the behaviour. Nothing is written.
2. **Features** — Gherkin scenarios in a person's words.
3. **Public API** — signatures and doc comments, every body a stub.
4. **Red** — step definitions and tests, all failing on the stubs.
5. **Green** — the implementation, which may not touch the API, the tests or
   the features.

The order is the point. Behaviour is agreed before it is specified, the
interface before it is tested, and the tests before any code exists to bend
them toward. Because step 5 can change none of what came before, a passing
build means the implementation meets the spec you approved, not one it
rewrote along the way.

## Usage

```
/red-green:build <behaviour>
```

Each approval is staged with `git add`, so `git diff` always shows only the
step under review, and the staged tree records how far the build has got.
After clearing the context mid-build:

```
/red-green:resume
```

reads the staged tree and reports which step is next. Claude never commits;
that's left to you once step 5 is approved.

## Setup

The workflow is language-agnostic. It needs Git and a test runner that runs
Gherkin `.feature` files (Cucumber or similar). Describe the project in
`.claude/red-green.md`:

```markdown
- **Features:** where the `.feature` files live
- **Tests:** where step definitions and other tests live
- **Source:** where the implementation lives
- **Public API:** what counts as public, and how to read it without bodies
- **Stub:** the body of an unimplemented function, such as `todo!()`
- **Test:** the command that runs the tests
- **Format:** the command that formats the code
- **Notes:** anything else worth knowing
```

If the file is missing, `/red-green:build` writes it with you first. See
[`examples/rust-cucumber.md`](examples/rust-cucumber.md) for a filled-in one.

## Install

```
/plugin marketplace add willmartian/claude-plugins
/plugin install red-green@willmartian
```
