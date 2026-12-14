---
name: engineer
description: Use AI Hygiene to trace a defect, compare designs, implement and verify a change, review code or security risks, or assess whether a revision is ready to commit, publish or merge.
---

# Engineer

Identify the requested outcome, the behavior that must stay intact, and how to tell whether the work succeeded. Read the relevant code, tests, and local instructions before choosing a change. For an ambiguous request, ask only if the answer would change the work.

## Use the working agreements

Follow the active user and project instructions. Consult the [AI Hygiene agreements](../../../AGENTS.md) for the checks that apply to the requested stage. Where instructions differ, the active instructions take precedence. Resolve links relative to each file's real location, including when the skill is symlinked.

Apply the relevant section of `~/.codex/pragmatic-principles.md` when present, otherwise use the [repository guide](../../../pragmatic-principles.md). For explanations and drafts, use `~/.codex/semantics.md` once per chat if present. Keep personal examples private. If a guide is unavailable, continue with the instructions you have.

## Choose the work

Read only the linked workflows needed for this request. Carry the example, decision and evidence from one step into the next. For a combined request such as “review and fix”, confirm the findings before implementing corrections.

| User's goal | Workflow |
| --- | --- |
| Explain behavior or diagnose a failure | [Investigate](references/investigate.md) |
| Compare designs or plan a change | [Design](references/architect.md) |
| Fix a defect | [Investigate](references/investigate.md), [implement](references/implement.md), then [verify](references/verify.md) |
| Improve performance | [Measure the baseline](references/investigate.md), [implement](references/implement.md), then [verify](references/verify.md) against the same workload |
| Add behavior or refactor | [Design](references/architect.md) if the contract is unclear, then [implement](references/implement.md) and [verify](references/verify.md) |
| Review a patch or assess a risk | [Review](references/review.md) |
| Check a trust boundary | [Security](references/security.md) |
| Check readiness, commit, open a PR or merge | [Verify](references/verify.md) for the requested stage |

Include [security](references/security.md) when the work touches untrusted input, authorization, sensitive data, sessions, dependencies or privileges. Review a proposed fix when requested or when the impact warrants a second pass. Verify the final version after any corrections.

Questions, plans, reviews and readiness checks stay read-only unless the user requests changes. An implementation request permits the scoped change and its checks. Keep commits, publication and deployment within the user's authorization. Ask before destructive or hard-to-reverse actions. Never merge without explicit human approval of the current revision.

For completed changes, report the outcome, deciding tradeoff, checks actually run, and remaining risk or blockers. For read-only tasks, answer the question directly and cite the evidence. Distinguish observed results from assumptions.
