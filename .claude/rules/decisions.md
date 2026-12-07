# Standing decisions (every change)

These are Andy's standing decisions for retell-cli. A design that goes against one is wrong
even when the tests pass. This file loads in every session and binds every change; the topic
files beside it bind the paths in their `paths:` header. Changing or removing a decision is
Andy's call, and the PR must say so. The factory reviewer uses the base branch's copy of
`.claude/`, so a PR cannot strike the decision it breaks. A line carries its date and reason
where the source gave one.

- **zero-guessing** (2026-08-05): Zero guessing: every name, column, shape, env var, path and expected value is read from a live source before use, and a new query against a live table needs a select=*&limit=1 probe first; 'I couldn't verify X' is acceptable, a guess never is. Why: Guessed column names paged Andy three times.
- **policy-only-from-andy** (2026-10-21): Policy changes only when Andy explicitly decides one; never write policy into code, prompts, the rules registry or memory from a paraphrase, and settled wording that carries his intent stays (for example 'the team will follow up'). Why: An agent rewrote settled rules from his paraphrase; 'Why are we relitigating the easy stuff?'
- **no-unasked-key-changes** (2026-11-12): Never rotate, replace or regenerate a key, token or credential unless Andy asks in the current conversation; when moving a service, copy credentials as they are. Why: A replaced connector key broke Hannah's setup after Andy had said to keep it.
- **never-reduce-logging**: Never reduce logging: no removed error-path log lines, lowered levels, shorter retention or swallowed exceptions; prod is debugged by reading logs, never by changing them. Why: Early-2026 incidents (docs/incidents.md).
- **regular-prs-not-drafts** (2026-10-03): Open regular PRs, never drafts, including from subagents. Why: Drafts only waste time.
- **no-em-dashes**: No em dashes in code comments, docs or anything a person reads.
