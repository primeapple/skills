---
name: agent-commit
description: Add ticket prefixes and agent attribution to Git commits. Use when asked to create a Git commit.
---

# Agent commit

For authorized commits, follow repository conventions and leave author and committer metadata alone.

- **Subject:** Use `ABC-123 Summary` when a ticket is supplied or found at the start of the branch description (after the first `/`, or the whole branch if no `/`). Match `[A-Z]+-[0-9]+` followed by `-`, `/`, or end.
- **Conventional prefix:** For `type/`, `type!/`, `type-scope/`, or `type!-scope/`, prepend `type(scope)!: ` as applicable, e.g. `fix(api)!: ABC-123 Summary`. Valid types: `build chore ci docs feat fix perf refactor revert style test`. Build the full subject yourself with `-m`; the hook skips explicit messages.
- **Body:** Explain why the change was needed and what changed in at most four short, plain sentences.
- **Trailer:** Use `git commit --trailer "Assisted-by: <agent> - <model> (<thinking level>)"` with current session values or `unknown`. Example: Pi exposes `PI_MODEL` and `PI_REASONING_LEVEL` and might produce `Assisted-by: Pi - GPT 6.2 Sol (xhigh)`.
