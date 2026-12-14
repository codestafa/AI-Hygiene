# Security

Trace the affected value from its source to the protected action or destination. Identify who controls the input, which identity the server trusts, what resource is affected, and where the decision is enforced. Use synthetic data and authorized test environments. Keep live credentials out of prompts, output, fixtures and patches.

Select the checks that match the change.

| Boundary | Evidence to collect |
| --- | --- |
| Input validation | A valid example succeeds. A malformed or out-of-range example is rejected before a protected side effect. Check the persisted state as well as the response. |
| Authorization | Hold the resource fixed and change the caller. Check allowed access and denial for an unauthenticated or unauthorized caller, including another tenant where relevant. Verify no protected data or write crosses the boundary. |
| Sessions | Check storage, cookie attributes where applicable, expiry and revocation. Verify a previously valid session loses access when it should. |
| Sensitive data | Follow errors, logs, client output and test fixtures. Check whether secrets or personal data escape their intended scope. Report locations with values redacted. |
| Dependencies and automation | Inspect changes to manifests, lockfiles, install steps, workflow triggers and granted permissions. Check what runs with access to credentials and whether that access is needed. |

In a review, inspect existing evidence and identify missing tests. During implementation, add or adapt the relevant tests and verify the expected denial for changes to validation or permissions. Distinguish a deliberate rejection from an unrelated server error.

Report an exposed credential immediately without revealing it. Leave revocation or rotation to an authorized action. Treat confirmed security regressions as blockers for the affected change.
