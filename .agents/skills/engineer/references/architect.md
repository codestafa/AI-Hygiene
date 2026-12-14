# Design

Describe one end-to-end example in the user's terms. Name the input, output, owner of each state change and the invariant that must survive failure. Check current callers and stored data for compatibility constraints.

Locate the boundary that already owns the decision. Consider extending it before introducing another interface, service or dependency. For a contested decision, compare the viable options against the same criteria.

- Eliminate options that fail the security or correctness requirements.
- For the remaining choices, compare the consequences that matter here, such as consistency under retries, migration cost, latency or ease of recovery.
- State which constraint decides the choice and what evidence would change it.

For example, an order submission may time out after the write succeeds. Decide how the server recognizes the same operation, what happens if its payload changes, and how concurrent callers learn the result. Preserve independent orders that happen to contain the same items.

Identify the smallest reversible slice that demonstrates the decision through the real entry point. Include a check that would disprove the design. For a planning request, stop with the recommendation, verification plan and any unresolved decision. For implementation, use the slice as the first change.
