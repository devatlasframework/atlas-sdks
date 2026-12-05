---
description: Fill the ATLAS MR template from the branch diff
argument-hint: [optional - target branch, default develop]
---

Write the merge-request description for this branch against the target (`$ARGUMENTS` if
given, else `develop`). Base it on the full branch diff and commit list, not just the latest
commit.

**Title:** same convention as a commit — `type(scope): summary`.

**Body**, using the fixed ATLAS template:

- **What** — the change in 2–4 sentences
- **Why** — the problem/ticket it solves (link `ATLAS-###`)
- **How to test** — numbered steps a reviewer can actually follow, including test commands. For a step with
  a UI, this is the **executed pre-push click-through**: read `.qa-scratch/<ticket>/click-through.md` and
  carry over its numbered steps with their `Result` column, plus any fix made because a step failed
  (see `docs/runbooks/pre-push-click-through.md`). A UI step with no executed guide is not ready for a PR.
- **Screenshots** — the screens the click-through captured (UI changes only; placeholder otherwise)
- **Risk / rollback** — blast radius, migration notes, how to revert safely
- **Ticket** — `ATLAS-###`
