---
description: Start an implementation-plan step the right way — resolve the target repo, file the ticket, branch off fresh develop, then plan
argument-hint: <plan step id, e.g. A2 or B1>
---

You are starting **plan step `$ARGUMENTS`** from the ATLAS implementation plan. Do the
**front-half of the workflow deterministically first** — this exists because a cold session
handed "implement step X" tends to skip the ticket/branch/plan gate and can start on a stale or
wrong branch (that is exactly what happened on ATLAS-21). Follow these steps in order; **stop
and ask the user** at the first thing that isn't clean. Do not write any implementation code
until step 6.

Sessions normally open at the **ATLAS workspace root** — the folder holding the five repos
side by side plus the specs (`docs/`). This command resolves which repo the step targets and
does all git work **inside that repo's directory**.

If `$ARGUMENTS` is empty, ask the user which step id to start, then continue.

## 1. Locate the plan step

Read the implementation plan and extract the block for id `$ARGUMENTS`:

- From the workspace root it is `atlas/docs/IMPLEMENTATION_PLAN.md`.
- (Inside the `atlas` repo it is `docs/IMPLEMENTATION_PLAN.md`; inside a sibling repo it is
  `../atlas/docs/IMPLEMENTATION_PLAN.md`.)

If the step id is not found, **stop** and tell the user. Quote the step's **Title**, **Repo**,
**What**, **Governing**, **Depends on**, **Acceptance**, and **Verify** back so both of you
agree on scope. If it is a release step (`REL`), follow `CONTRIBUTING.md` stages 6–7 instead of
this command: a phase's REL cuts the release and signs it off on QA, and only `J11` goes on to
stage 8, the one Prod promotion.

**Then sanity-check the block against reality** — the plan is a living document and a block can
go stale as earlier steps land: any **ticket numbers it references** (carried follow-ups,
cross-step notes) may already be closed or resolved; a `Depends on` step may have been reworked
or renumbered; the stated scope may no longer match the **Governing** spec sections. Skim those
now — `gh issue view <n>` for referenced tickets, the governing spec for scope — and note any
**drift** to the user. This is just a read here; the fix (if any) happens on the branch in step
5.5, so it ships with this step's PR instead of lingering as a silent divergence.

## 2. Resolve the target repo (the ATLAS-21 failure)

Work out the step's target repo from its **Repo** field and map it to a git repo: anything like
`atlas`, `atlas/api`, `atlas/web`, `atlas/ingestion`, `atlas (…)` → the **`atlas`** monorepo;
`atlas-infra` / `atlas-sdks` / `atlas-docs` / `atlas-research` → that sibling repo. From here
on, run every git/build/test command **inside that repo's directory** (cd into it, or
`git -C <repo> …`) — never at the workspace root, which is not a git repository. Check:

- The target directory exists and is the right clone: `git -C <repo> remote get-url origin`
  names `devatlasframework/<repo>`. If not, **stop** and tell the user.
- If this session was opened **inside** one specific repo and it is _not_ the target, **stop**:
  tell the user to reopen at the workspace root (preferred) and re-run
  `/start-step $ARGUMENTS`. Do not work on a repo from a session rooted in a different one.

(A step may touch a companion repo too — e.g. an `atlas` feature with a small `atlas-infra`
change; handle that as a companion PR per `CONTRIBUTING.md`, but branch in the primary repo
first.)

## 3. Clean, fresh develop (in the target repo)

- `git status` must be clean and the repo must not already be on a `feature/`, `bugfix/`,
  `docs/`, or `chore/` branch. If the tree is dirty or a work branch is checked out, **stop**
  and ask how to proceed (don't stash or clobber without consent).
- `git fetch origin`, `git checkout develop`, `git pull` — start from the latest develop.

## 4. Check dependencies

If the step lists `Depends on:` prior steps, confirm those are merged (their PRs closed / their
work present on develop). If a dependency looks unmet, **flag it** to the user before continuing.

## 5. File the ticket, then branch

- Create the GitHub issue on **`devatlasframework/atlas`** (tickets always live on `atlas`, even
  when the work lands in a sibling repo — see the CONTRIBUTING cross-repo note). Title = the
  step's title; body = the step block plus a line `Implements plan step $ARGUMENTS`; pick a
  fitting label (`feature`/`infra`/`documentation`/`research`). Capture the issue number `N`.
- Cut the branch off develop: `<type>/ATLAS-<N>-<slug>` where `<type>` maps from the step
  (feat→`feature`, docs→`docs`, chore→`chore`, fix→`bugfix`) and `<slug>` is a short kebab-case
  of the title. Confirm you are on it.

## 5.5 Reconcile plan drift back into the plan (only if step 1 found any)

If the accuracy check in step 1 surfaced drift, fix `atlas/docs/IMPLEMENTATION_PLAN.md`
**now, on the branch you just cut**, so the correction ships with this step's PR rather than
lingering — the plan is the durable source of truth every future session reads. Keep it a
**note the user confirms**, never an automatic rewrite: show the exact edit (e.g. mark a
carried follow-up _resolved in ATLAS-NN_, correct a `Depends on`, realign scope wording with
the governing spec), get their nod, then write it. Mirror the plan's own in-place style — the
`Delivered (…)` / `Resolved in …` inline notes A5/A9/B10/B12 use. If the block was already
accurate, say so and change nothing. (Substantive plan _content_ for the step's own work still
lands in step 6; this is only reconciling drift the block already had before you started.)

## 6. Hand off to implementation

Now enter **plan mode** and propose the implementation for the step (files, approach, how you'll
verify the acceptance criteria live), citing the step's **Governing** spec sections. After the
user approves the plan, implement it and run the rest of the documented flow: `/write-tests` ·
`/pre-commit-check` · independent review (the `reviewer` / `security-reviewer` agents, or the
built-in `/code-review` if the agents aren't in this repo) · `/commit-message` · **wait for the
user's commit approval** · **commit locally — and do not push yet** · **the pre-push
click-through** (below) · `/mr-description` · push and open the PR · **`/verify-step`** (live
acceptance verification against a real stack — plan the checks, run them, separate
implementation bugs from verification-process issues; the DoD's "acceptance criteria verified
live" gate). Then close out **in order**:

1. **Ask the user to merge, and wait for their explicit consent.** Green CI + a passed
   `/verify-step` are necessary, not sufficient — never merge on your own initiative. Surface
   the PR, the CI state, and the verification result, then stop for the user's go-ahead.
2. **On consent, merge to `develop`** (merge on green CI only) and sync/close out (issue,
   local `develop`, delete the branch).
3. **Dev smoke** once CD lands the merge on `atlas-dev`: confirm the new image SHA is running
   and the step's key behaviour actually works there (not just that pods are up).
4. **If the step is visible in the browser UI, hand the user a detailed, numbered
   click-through guide** to exercise the feature themselves in the running app — the one already
   executed before the push (`.qa-scratch/<ticket>/click-through.md`), adapted to Dev: name the
   exact environment/host to open (Dev, or local), and for each step give the screen, the control
   to click, the data to enter, and the concrete result to expect. Make it copy-followable with no
   guesswork. Skip this **only** when the change has no user-visible surface (pure API/infra/
   migration) — say so explicitly rather than omitting it silently.

### The pre-push click-through (the gate between "committed" and "pushed")

**A step with anything to see in the browser is not pushed until its click-through guide has been
executed in the running BRANCH build, step by step, and every step passed.** Follow
`atlas/docs/runbooks/pre-push-click-through.md` exactly; in short:

1. **Run the branch build locally** (never Dev, which runs `develop`): the compose stack's `apps`
   profile built from the commits just made, after the preflight in the runbook (port 5432,
   memory, stack proven healthy before the first click).
2. **Write the numbered guide** at `.qa-scratch/<ticket>/click-through.md`: for each step the
   screen, the exact control and data, and the concrete result to expect — covering every
   acceptance criterion, every state the diff added (including fault and unavailable states),
   what must survive a reload and what must not, the keyboard path, and what must **not**
   happen (text that must not leave the screen, a request that must not be made).
3. **Execute it yourself with Claude in Chrome** (a new tab; disposable accounts; test values
   only), reading the page rather than assuming, recording PASS/FAIL with evidence in the
   guide's `Result` column, and showing the user the table.
4. **On a FAIL, fix before anything is pushed:** classify process vs implementation as
   `/verify-step` does; an implementation bug is fixed in code with a test that would have
   caught it, the affected gates re-run, the fix committed as a **new** commit, the stack
   rebuilt, and the guide re-run from the first step the fix could affect. **Never push with a
   FAIL, a skipped step or an unclassified surprise.**
5. Put the executed guide in the PR description (`/mr-description` reads it), clean up (disposable
   accounts, port override, `docker compose down -v`, restart what you stopped), then push.

Skip it **only** when the step has no user-visible surface (pure API/infra/migration/docs/
tooling), and say so explicitly in the summary and the PR — never silently. The guide you wrote
here is also what step 4 of the close-out hands the user after the Dev smoke, adapted to Dev.

The Definition of Done and gates are in `CONTRIBUTING.md`.

**Summary to print before step 6:** the resolved step, the created issue (`ATLAS-<N>`), and the
branch name — so the user can confirm the front-half is correct before any code is written.
