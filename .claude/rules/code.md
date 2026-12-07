---
paths:
  - "**/*.js"
  - "package.json"
  - "package-lock.json"
---

# Code

Andy's standing decisions for the paths above. Changing or removing one is Andy's call; see `decisions.md` beside this file.

- **judge-as-if-switches-on** (2026-11-29): Judge rules and code as if every feature switch is going live soon: every reachable path is handled in code and tests, even if the first handling is fail closed and escalate to staff in the app. Why: A path behind an off switch is still a path; post-Square failures should be caught and corrected by the webhook handler.
- **one-rule-set-one-code-path** (2026-12-04): Every surface (hub, Otto, dashboard, connector, apps) calls one shared implementation of a rule such as seen/answered/waiting or music search; no per-surface copies, and consolidating duplicates is part of the task. Why: Duplicated logic gave contradicting dashboard states and hid a sandbox dependency.
- **no-silent-defaults**: A failure that used to raise or log must not start returning a default silently.
- **caps-against-real-input**: Size limits, timeouts and caps are checked against the largest real input, not a guess. Why: The 1 MB body cap in PR 953 could not fit the Procell consent form.
- **top-level-imports**: Imports go at the top of the module; a function-level import needs a stated reason in a comment.
- **no-stack-downgrades**: Do not move backwards on tech stack versions to dodge an issue; research the upgrade path, and if a downgrade must happen document why and mark it to fix later.
- **prefer-built-in-tools** (2026-06-29): Reach for the official CLI or existing tool before hand-rolling one (for example supabase db dump --linked for backups); Supabase PITR was declined. Why: Andy asked repeatedly 'isn't there a built-in way?' while a custom dumper was being written.
