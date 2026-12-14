# Investigate

Start with one concrete example. Identify the entry point, inputs, starting state, expected result and observed result. For an explanation, trace the path that produces the answer and stop once you can point to the deciding code or test.

## When behavior is wrong

1. Compare the smallest failing case with a nearby working case. Match the user's runtime and version where possible. Reproduce safely with disposable data. If reproduction could cause a real side effect, trace existing evidence first.
2. Follow the value or state transition until the two paths first diverge. Check the caller's contract before blaming the line where the error surfaces.
3. Pick a check that would give different results for the leading explanations. Change one variable at a time. After two failed attempts with the same approach, explain what they ruled out and change direction.
4. For a timing or performance issue, record the workload, environment and baseline. Separate the time spent waiting from the time spent doing work. Use the same workload after a fix.

For example, if a retry creates a second order, compare the request identifiers, the first write and the point at which the caller learned the result. A timeout alone cannot tell you whether the write succeeded.

Give the cause with file or runtime evidence, or the best remaining hypothesis and the check that would settle it. When a fix was requested, carry the reproducer into the regression test.
