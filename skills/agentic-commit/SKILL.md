---
name: agentic-commit
description: Use when asked to create a Git commit. Format the subject and Why/What body, add agent attribution, and branch off default branch by default.
---

# Agentic commit

For authorized commits, follow repository conventions and leave author and committer metadata alone.

- **Branch:** If you are on `main` or `master`, first run `git pull --ff-only`, then create and switch to a new branch with `git switch -c <branch>` before committing, unless the user asks otherwise. Stop and report if either command fails.
- **Subject:** Use `ABC-123 Summary` when a ticket is supplied or found at the start of the branch description (after the first `/`, or the whole branch if no `/`). Match `[A-Z]+-[0-9]+` followed by `-`, `/`, or end.
- **Conventional prefix:** For `type/`, `type!/`, `type-scope/`, or `type!-scope/`, prepend `type(scope)!: ` as applicable, e.g. `fix(api)!: ABC-123 Summary`. Valid types: `build chore ci docs feat fix perf refactor revert test`. Build the full subject yourself with `-m`; the hook skips explicit messages.
- **Body:** Include `## Why` (why the change was needed) and `## What` (what changed), in that order. Use at most four concise sentences or bullet points per section. Pass the body in a separate `-m` with `--cleanup=whitespace` to preserve the headings.
- **Trailer:** Use `git commit --trailer "Assisted-by: <agent> - <model> (<thinking level>)"` with current session values or `unknown`. Example: Pi exposes `PI_MODEL` and `PI_REASONING_LEVEL` and might produce `Assisted-by: Pi - GPT 6.2 Sol (xhigh)`.
