---
paths:
  - "cli.js"
  - "src/**"
  - "README.md"
  - "examples/**"
  - "tests/secrets.test.js"
---

# Pulling, deploying and secrets

Andy's standing decisions for the paths above. Changing or removing one is Andy's call; see `decisions.md` beside this file.

- **cli-is-the-deploy-path** (2026-10-11): Retell agents and flows are pulled and deployed only through this CLI (prod through the platform's `promote-to-production.sh`, which needs Andy's go); never a one-off `apply_*.py`, a raw PATCH to the Retell API (curl or a script), or an edit in the dashboard. When the CLI cannot do something, change and version the CLI. Why: only the CLI injects secrets; a raw curl PATCH on 2026-05-18 stored 23 tool URLs and headers as literal `{{...}}` placeholders. Andy, 2026-10-11: "I DO NOT NEED you to create a pointless .py file for every single change".
- **env-retell-sticky** (2026-10-11): The `.env.retell` beside a JSON file is sticky: a pull adds new keys but keeps every value already in the file (`saveEnvFile`), and a deploy injects from that file, so a deploy can carry the other environment's URLs. A pulled copy shows placeholders, not live values, so after every deploy count the tool URL hosts in the live config from a raw GET. Why: on 2026-08-11 a deploy from a directory holding sandbox values put `devapi` URLs into 18 tool references of a prod flow; the post-deploy URL count caught it.
