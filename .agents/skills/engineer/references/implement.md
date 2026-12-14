# Implement

Inspect the working tree and preserve existing edits. Find the closest production path and test that follow the project's conventions. Define the observable result and one nearby behavior to preserve.

## Pick the starting test

- **Bug fix.** Turn the reproducer into a regression test. Run it against the unchanged implementation and confirm it fails for the reported reason. A broken fixture or failure to compile proves nothing about the defect. If the test already passes, revisit the diagnosis. Record the failing observation before changing production code.
- **Feature.** Exercise a representative input through the public interface. Specify the result, a relevant boundary case and how existing callers behave when they omit the new option.
- **Refactor.** Establish the current behavior with passing tests or captured outputs before restructuring. Keep intended behavior changes separate.
- **Performance.** Preserve the baseline workload and correctness checks. Look for a change large enough to distinguish from run-to-run variation.

## Make and check the change

Change the code that owns the decision. Keep validation at the boundary and reuse the resulting typed value inside. Follow the existing error and cleanup paths. Leave unrelated cleanup for a separate task.

Run the starting check again, then the neighboring case. For a fix, retain the regression test. If a check is blocked, record the exact missing prerequisite and what evidence is still available. Complete [verification](verify.md) on the final diff.
