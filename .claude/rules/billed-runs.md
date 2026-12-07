---
paths:
  - "src/tests.js"
  - "cli.js"
  - "README.md"
---

# Billed test runs

Andy's standing decisions for the paths above. Changing or removing one is Andy's call; see `decisions.md` beside this file.

- **billed-simulations-need-andy** (2026-09-26): `test run` starts Retell batch simulations, and every simulation is billed: state the simulation count first, run only the cases that cover the change, and ask Andy before a repeat or a full run. Why: about 190 simulations ran in one day; Andy, 2026-09-29: "it costs me a fortune".
- **local-harness-before-billed** (2026-10-21): Run the same scenarios through the local harness before any billed playground or Retell run; billed runs confirm, they don't discover.
