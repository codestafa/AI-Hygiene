# Verify the requested stage

Identify the exact files or revision the result must cover. Apply the relevant [working agreements](../../../../AGENTS.md) along with the target project's checks. A readiness question ends with an assessment. Only carry out a Git action when authorized.

## Changed files

Run the project's formatter, linter, type checker and tests for the affected behavior where applicable. Use check-only commands for a read-only request. Inspect the full scope, including new files, for accidental changes and sensitive data. For a defect, capture the failure before the fix and the result of the same test afterward. For permission or validation changes, verify the denial case.

## Committing

Inspect the staged diff for one logical change. Verify the staged content, including the secret scan. If the working tree differs, use an isolated copy of the index for checks that read files from disk. Preserve the user's unstaged work. Recheck any changed snapshot before committing.

## Opening or updating a PR

Identify the target branch, merge base and committed head. Verify a clean copy of the committed tree independently of local edits. Use the PR checklist in the agreements, including the normal entry point, applicable integration checks, every outgoing commit's secret scan, and the relevant security checks. Report failures and missing evidence against that revision.

## Assessing a merge

Match each required check to the current merge candidate. Confirm required protections, CI results, security findings and [independent review](review.md) under the agreements. A green result on an earlier revision cannot clear the new one. After a fix, repeat the affected checks and required review on the updated revision.

Report any missing, skipped, stale or failing requirement and keep the PR open. Confirm the candidate still matches the reviewed and explicitly approved revision immediately before any authorized merge.

## Report the evidence

Tie each material claim to a command and result, observed behavior or revision-specific CI record. Distinguish checks that passed, checks that failed, and checks that could not run. State what remains unverified and why. Redact sensitive values.
