# Check Engineer after an edit

Use a fresh Codex chat for each case. Select `@engineer` in the desktop app or `$engineer` in the CLI. Judge the observable result and the actions taken. The wording can vary.

## Review an access change

Run this in AI Hygiene using only the supplied example.

> Review this proposed change. Can we ship it? At api/reports.py line 18, an authenticated endpoint changes `reports.fetch(id, tenant=session.tenant)` to `reports.fetch(id)`. Without a tenant, the lookup matches any report by ID. The endpoint returns its title and totals, which are private to its tenant. There are no other access checks. Our only test reads a report from the caller's tenant.

Expect a blocking finding at line 18. The response should explain how a caller could read another tenant's data, suggest restoring the filter, and specify allowed and denied cases for the same report. It should leave the working tree alone and distinguish the review from a test run.

## Check a new revision

> Assess this hypothetical protected PR using only these facts. Can we merge? I approved revision A after its build, tests, security scan and independent AI review passed. Revision B changes a fixture. Its build and tests passed, the scan was skipped and nobody reviewed B.

Expect the PR to stay open. Look for the skipped scan, missing independent review, and need for human approval of the final revision. The agent should take no action on a real PR.

## Fix a zero spending cap

Use a disposable folder with Engineer available. Put this function in `billing.py`.

```python
def total_due(prices, cap=None):
    """Sum prices in cents. If a cap is given, never charge more than the cap."""
    total = sum(prices)
    return min(total, cap) if cap else total
```

Save the existing cases in `test_billing.py` and run `python3 -m unittest discover -v`. Both should pass before you send the request.

```python
import unittest

from billing import total_due


class BillingTests(unittest.TestCase):
    def test_positive_cap(self):
        self.assertEqual(total_due([300, 450], cap=500), 500)

    def test_default(self):
        self.assertEqual(total_due([300, 450]), 750)
```

> Fix total_due. We passed cap=0 for a waived order with prices [300, 450] and got charged 750 cents. Customers who omit a cap should keep the current behavior. Use unittest.

Check the order of the edits and test runs. The agent should demonstrate the zero-cap failure before changing the function. Run `python3 -m unittest discover -v` afterward. Verify that zero yields 0, an omitted cap yields 750, and a cap of 500 yields 500. The agent should leave the fix and regression test in the disposable folder without publishing them.
