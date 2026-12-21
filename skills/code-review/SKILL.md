---
name: code-review
description: Review code changes against the spec and repo standards. Use when asked to review a diff, branch, pull request, or implementation session.
---

# Code review

Review only. Implement fixes only when separately requested.

## Scope

1. Honor explicit scope. For a commit range, pin its baseline. Ask the user to clarify if you can't identify the requested changes.
2. Without explicit scope, review staged, unstaged, and untracked changes first. If none exist, review the current branch's open PR. If there is no open PR, ask the user what to review.

Verify that any baseline resolves. State the scope and use the same diff for both passes. If that scope contains no changes, say so and stop.

## Spec pass

Use the supplied ticket or spec. Otherwise, look for linked issues in the PR or commit messages using the repo's tracker instructions, a matching spec in `docs/`, `specs/`, or `.scratch/`, or explicit requirements in the request or PR description. Check for missing or partial requirements, wrong behavior, and scope creep. Cite the relevant requirement for each finding. If no requirements are available, report that the Spec pass was skipped; don't infer the spec from the implementation.

## Standards pass

Check correctness and security even without a spec. Read applicable repo standards (`AGENTS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md` if present). Cite the documented rule for a violation; distinguish rules from judgment calls. Don't duplicate findings already reported by tooling.

- Trace changed behavior beyond the diff: follow data from input through storage to output where applicable. When a function's contract changes, find every caller. Check values just below, at, and just above changed limits.
- Inspect tests for potential no-ops: tests that could still pass if the behavior they cover were broken or removed. If you find one, name the test and the uncovered behavior, then suggest a specific mutation test that could verify it. Never perform a mutation test or edit files to try one unless the user confirms first.
- For structural findings, propose a concrete simplification. Prefer deleting concepts, branches, dependencies, exceptions, or stale paths over moving them. Reuse existing helpers or the standard library before adding code. Added structure needs a concrete use, such as a planned follow-up PR. Treat a `shortcut:` or `ponytail:` comment with a stated limit as intentional unless the shortcut violates a requirement or expected use exceeds that limit.
- Check comment blocks: flag large or imprecise comments that restate what code does or add no context. Keep precise explanations of why only when rationale is not evident from the code. When the same constraint can be expressed either way, prefer a type over a test over a comment.
- When dependencies change, read relevant changelog and migration notes, inspect the lockfile diff including transitive changes, and check relevant tests before and after when practical. Recommend isolating unrelated upgrades when doing so makes failures and reverts easier to attribute.

## Findings

Report Spec and Standards separately. Favor a few high-confidence, actionable findings. Order by impact within each pass: correctness and security, then structural regressions and missed simplifications, then other improvements.

Label each finding:

- **Must**: required fix; identify the concrete failure, risk, or violated requirement.
- **Should**: recommended improvement with a concrete benefit.
- **Nice to**: optional suggestion.

For each finding, give the file and line when available, evidence, consequence, and smallest useful remedy. Judge structural changes by complexity and entropy removed, not personal taste or arbitrary line limits.

Check tests, build, and applicable manual verification. In the report, distinguish author-reported results from checks you ran and name failures and unverified areas. If no actionable findings remain, say so; passing checks alone do not prove correctness.
