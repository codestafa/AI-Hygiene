# Review

Define what is under review. For a local change, distinguish staged, unstaged and relevant new files. For a PR, confirm the intended base and head, then review the combined diff from the merge base. If only an excerpt is available, say which conclusions depend on missing context.

Read the changed path from a caller's perspective. Check how the previous behavior handled the same input. Follow each changed assumption into callers, storage, error handling and tests where relevant. For sensitive paths use the [security checks](security.md).

## Challenge each finding

- Identify the triggering condition, the line that changes the outcome, and the consequence a user or maintainer would see.
- Look for an upstream guard, an invariant, or a test that rules out the proposed failure. Check whether an existing issue is actually affected by this diff.
- Use a focused, safe reproduction when possible. Separate findings supported by the code from risks requiring more evidence.

Lead with confirmed findings ordered by impact. Give a file and line, the failing scenario and the smallest useful correction or test for each. If there are none, say so and identify material coverage gaps. Keep review comments local unless asked to publish them.

For a required independent review, give an authorized separate reviewer the exact revision, intended behavior, scope and security results. Validate each finding yourself. If independence is unavailable, identify the outstanding review. A second pass by the author is a self-review.
