---
paths:
  - "tests/**"
---

# Tests

Andy's standing decisions for the paths above. Changing or removing one is Andy's call; see `decisions.md` beside this file.

- **tests-must-fail-on-bug** (2026-10-03): A test counts only when it fails with the fix reverted: real routes, real SQL, live probes, autospec mocks; a mock chain that mirrors the implementation, or mocks not built from real source-system responses, is not evidence. Why: Andy: 'Deny useless tests, demand evidence based tests'; 'mocks suck and give false positives unless they are from actual source system request/responses' (2026-11-16).
- **tests-proven-patterns**: Use well-known test patterns, read the code before writing cases, and delete scratch test files when done.
