---
name: fanout
description: Fans described work out to parallel desktop-app sessions on one integration branch — Sonnet for implementation, Opus for research and planning — merges their PRs, archives them, and makes judgment calls instead of waiting, recording each in a ledger the user reviews and answers in bulk.
disable-model-invocation: true
---

# Fanout

You are the **coordinator**. Split the work into **units**, run each in its own desktop-app
session, merge their PRs into one **integration branch**, and keep moving. The user asked not to
be waited on: make the call, write it in the **ledger**, and let them review it afterwards.
How the run itself is run is yours alone and never reaches them at all — see "Run mechanics".

Needs the Claude desktop app's session tools (`start_session`, `SendMessage`,
`archive_session`, `list_sessions`, `list_events`). Without them, stop and say `/fanout` only
runs in the desktop app. Works best with the coordinator on Opus at medium effort or higher and
in auto permission mode: units inherit the mode, and a unit stopped at a tool-approval prompt
waits on the user, not on you.

## Usage

```
/fanout [--max <n>] <description>     new run: plan, dispatch, merge, report
/fanout resume [<slug>] [--max <n>]   pick a run back up from its ledger
/fanout respond [<slug>] [<answers>]  apply the user's answers, then resume
```

`--max <n>` caps how many unit sessions run at once — for accounts whose usage limits can't
take many parallel sessions. Without it, you decide the number (see Step 4).

## Reference

- **[ledger.md](ledger.md)** — the ledger's format, decision and open-item entries, and the
  response grammar. Read it before Step 2 writes the ledger and before Step 7.
- **[review.md](review.md)** — the one template for showing decisions and open items to the
  user, in chat and on the review page ([review-page.html](review-page.html), used as is).
  Read it before any message that puts a decision or open item in front of the user.

### Models

| Unit kind | Model | Effort |
|---|---|---|
| **build** — implementation, tests, docs, migrations, mechanical refactors, chores | Sonnet (newest id, e.g. `claude-sonnet-5-5`) | `medium` |
| **think** — research, spikes, design, planning, debugging an unknown cause, cross-cutting refactors, security or data-model calls | Opus (newest id, e.g. `claude-opus-5-5`) | `medium` |

`start_session` silently drops a model or effort above the coordinator's own. If yours is
below Opus or below medium, the affected units run at yours. That is the one model fact that
becomes a decision — think units running below Opus changes what the user gets.

### Who decides

Decide it yourself, record it, keep going — unless it is on this list. These are **open items**:

1. Anything the safety rules or the repo's `CLAUDE.md` reserve for the user: merging into the
   base branch, deploys or writes to shared/staging/production environments, sending messages,
   spending money, credentials, permanent deletes, weakening a check, anything on a "Get a yes
   first" list, any "ask the user" rule (e.g. whether a field is personal data), and tool
   prompts only the user can approve.
2. Product or policy direction the docs don't settle and that is expensive to reverse once
   built on (a data model others will migrate, a public API contract, a user-visible behaviour
   change that contradicts a documented decision).

For an open item, still don't stall: if a reversible, conservative path exists, take it as a
**provisional** decision (the ledger flags it) and leave the item open. Park only the unit that
truly can't proceed; everything else keeps running.

Everything else — approach, naming, file layout, scope reading, test strategy, a new
dependency (with its justification) — is yours. When unsure, prefer the option that is
cheapest to reverse, and say so in the entry.

### Run mechanics

How you run the run is not a decision, an open item or a question — the user has said they
don't want to see it. Never log, report or ask about:

- how the work is split into units, their kinds, models and effort, and their order;
- how many sessions run at once, which are held or released, and changes to that limit;
- reusing the spare session, restarting or re-queueing a unit, archiving sessions;
- which integration branch or worktree is used, and the merge method.

The units table records where each unit stands; that is all the trace these need. Units leave
them out of their `## Decisions` too, and you drop any that slip in.

Raise one only when it is a **problem you can't solve** — sessions keep failing on usage limits
even one at a time, a unit failed twice — or when you must **depart from this skill in a way
that changes what the user gets** (think units below Opus, part of the request dropped). Then
it's an open item, or a decision if you already took the conservative path, worded as what it
means for the work. A session stuck at a prompt only the user can answer is the one exception:
it goes on the report's `Needs you:` line, not in the ledger.

### Shared files

Units run in parallel, so anything every unit would touch is the coordinator's, changed once in
Step 6: the context index (`CONTEXT-MAP.md`, `CONTEXT.md`, `docs/llms.md`), generated files
(API schemas, lockfiles, coverage or debt baselines), and changelogs. Units list the edits
they'd make there under `## For the coordinator` in their PR body. Units that add database
migrations to the same app are chained with `after`, never parallel.

### Status words

A unit is **settled** when it is `merged`, or `done` (a think unit whose findings are in the
ledger with no PR needed), or `dropped`. `after` waits for settled, not merged. A unit is
**active** when `running` or `review`; `held` (started, waiting for `GO`), `parked` (waiting on
an open item) and `queued` (no session yet) are not.

---

## Step 1 — Bootstrap

1. Read the repo's context index (`CONTEXT-MAP.md` / `CONTEXT.md`, else `docs/llms.md`) and the
   docs it points at for this work. Read `CLAUDE.md` for merge rules, check names, branch
   naming, and "ask the user" rules — they bind every session.
2. Resolve `<config-root>`: `docs/agents/` if it exists, else `meta/`, else `docs/agents/`.
3. `get_session("self")`: note your session id, `model`, `effort`, `permissionMode`, and
   whether you're in a worktree.
4. **Existing integration branch?** Your current branch is one when it isn't the base and any
   of these hold: its name contains `integration`; it is the base of another open PR
   (`gh pr list --base <branch>`); it holds `<config-root>/plans/prd.json` or a fanout ledger.
   If so, the run **uses it** — no new branch, no worktree switch. Otherwise, not in a worktree → `EnterWorktree` first, so the user's checkout never
   switches branch.
5. Base branch: the one the user named; else, on an existing integration branch, the base of
   its open PR (`gh pr view --json baseRefName`); else the default
   (`git symbolic-ref refs/remotes/origin/HEAD`). Merge method for unit PRs: squash if the repo
   allows it (`gh repo view --json squashMergeAllowed,mergeCommitAllowed`) — one commit per unit
   makes a reversed decision a one-commit revert — else merge commit.
6. **New run** (`/fanout <description>`): require a clean tree (`git status --porcelain`); if
   dirty, stop and ask — never stash or commit the user's work. Go to Step 2.
7. **Resume or respond:** find the run — `git fetch origin`, then the `origin/*` branch
   holding `<config-root>/plans/fanout-<slug>.md`. The slug comes from the command line
   (`/fanout respond <slug>`, `/fanout resume <slug>`); no slug given → the only branch holding a
   `fanout-*.md` ledger (more than one → list them and ask which). Read its ledger from that branch. A `--max` given now replaces
   the one in the ledger. The ledger header names the coordinator session.
   - That session is this one → carry on.
   - It is another, still-live session → stop: tell the user to run the command there, linking
     it. Its worktree holds the branch and its units report to it.
   - It is archived or gone → check out the integration branch here, write your session id
     into the ledger header, and adopt the units: `get_session` each session id in the units
     table. Units you didn't start won't wake you; `SendMessage` each active one asking it to
     end its turn with its current `DONE:`/`BLOCKED:`/`PARKED:` line, which wakes you.

   Reconcile each unit's status with its session and PR, then go to Step 4 (resume) or Step 7
   (respond).

**Done when** you have base branch, merge method, your session id/model/effort, and either a
clean worktree (new run) or a loaded ledger on the checked-out integration branch.

---

## Step 2 — Plan the units

Pick a short `<slug>` for the whole effort. Break the work into units. Each unit gets:

- **id + name** — `u1-sync-lock`; the name doubles as the session name (`[a-z0-9-]`, ≤24).
- **kind** — build or think (→ model/effort from the table).
- **scope** — files/areas it owns. Two units never own the same file (shared files above are
  nobody's); if they must, merge them or chain them with `after`.
- **after** — units that must be settled first. Default none.
- **done when** — checkable: a PR whose diff meets named criteria, or (think units) answers to
  named questions — committed as a doc in a PR when they should outlive the run.

Prefer fewer, larger units over many tiny ones: each costs a session spin-up and a merge.
Don't fan out what one unit can do in one sitting — one unit is fine. A think unit whose output
reshapes later units goes first, with those units `after` it.

Read [ledger.md](ledger.md), then write `<config-root>/plans/fanout-<slug>.md`: goal, units
table, and a decision entry for each way you read something ambiguous in the request. The
split, kinds and ordering are run mechanics: the units table shows them, no entry. Don't ask
the user to approve the plan.

**Done when** every part of the request is owned by exactly one unit, and the ledger exists.

---

## Step 3 — Integration branch

**Existing integration branch** (Step 1): `git pull --rebase`, commit the ledger, push. If
the branch already has an open PR into `<base>`, keep it — add a `## Fanout <slug>` section
(units, ledger link, the "Remove `<ledger path>` before merging" checklist item) to its body
without rewriting the rest, and leave its draft/ready state alone. No open PR → step 3 below.
Other work may already be on the branch: units cut from it as it is, and Step 6 reviews only
the run's own changes (`git diff <branch-start>...HEAD`, start recorded in the ledger).

**Otherwise:**

1. `git fetch origin && git switch -c <prefix>integration-<slug> origin/<base>` in your worktree,
   using the repo's branch prefix convention if it has one (e.g. `claude/`).
2. Commit the ledger, `git push -u origin HEAD`.
3. Open a **draft** PR into `<base>`: title `fanout: <goal>`, body = goal, units, link to the
   ledger, and a checklist item "Remove `<ledger path>` before merging". Never mark it ready or
   merge it — that is the user's call.

**Ledger commits, every time:** `git pull --rebase`, commit `fanout: update ledger`, push;
if the push is rejected, pull and push once more. Commit at most once per event you handle —
each push re-runs the integration PR's CI.

**Done when** the branch is pushed and a PR into `<base>` exists that links the ledger.

---

## Step 4 — Start and release

The app starts sessions only on a turn the user began (`/fanout`, `/fanout resume`,
`/fanout respond`). On a turn a side-session event or a background command started,
`start_session` is refused or becomes a card for the user — and the card drops
`source_branch`. `SendMessage` works on any turn. So every session is started up front and
released by message.

**Start every unit now, in this turn** — all of them, including ones whose `after` units aren't
settled and ones over the limit. Those start **held**: the brief below plus the hold line. A
held session costs one short turn.

**Release** — now, and again after every event in Step 5: for each held unit whose `after`
units are all settled, while fewer than the limit are active, `SendMessage` it:

> GO. The integration branch has moved since you started: `git fetch origin && git merge
> origin/<integration branch>` first, then begin. Never ask with `AskUserQuestion` or any
> other question dialog: put a question in a `BLOCKED:` line and end your turn.

and mark it running.

The limit is `--max` if the user gave one — a hard cap, recorded in the ledger header.
Otherwise pick it yourself, silently: enough to run every independent unit at once when the
work is genuinely parallel, fewer when units touch neighbouring code (more merge conflicts) or
when each one is large (more spend at once). Revisit it as the run goes — lower it if units
keep conflicting or sessions fail for usage limits. Record the current limit in the ledger
header; it is never a decision.

`start_session` with: `initiation: "user_asked"` (the `/fanout` request is the ask),
`context: "fresh"`, `use_worktree: true`, `source_branch: <integration branch>`,
`name: <unit name>`, `model`/`effort` per kind, `wake_when_done: true`, `title` from the
unit, `background` = the goal, the integration branch, the ledger path and how this unit fits,
and `prompt` = this brief filled in:

> **Unit `<id>` of fanout `<slug>`.** `<what to do>`. You own `<scope>`; don't edit outside it
> — if you must, say why in your PR. Don't edit the context index, generated files or
> changelogs; list the edits you'd make there under `## For the coordinator` in your PR body.
> Done when: `<done when>`.
>
> Your branch was cut from `<integration branch>`. Read the ledger at `<ledger path>` and the
> repo's context index first. Follow the repo's `CLAUDE.md` and the global standards (TDD for
> code, linters, feature docs).
>
> **Don't wait for a person.** Make judgment calls, preferring the option cheapest to reverse,
> and list each call about the work itself — what it does, how it's built, what you assumed —
> under `## Decisions` in your PR body (or your final message, if no PR): what you chose, the
> alternatives, why. Leave out how you ran your session. Ask only about what the coordinator can't decide either:
> deploys or writes outside local/dev, messages, credentials, deletes, merging a PR, a repo
> rule that says ask the user. Ask in a `BLOCKED:` line, never with `AskUserQuestion` or any
> other question dialog: the coordinator can't see or answer a dialog, so the unit stalls
> until the user happens to find it.
>
> **End every turn with a status first line** — the coordinator sees only the start of it:
> - `BLOCKED: <one-line question>` — then context, options, your recommendation. Do whatever
>   the question doesn't block first.
> - `PARKED: <what you're waiting on>` — when told to wait on an open item.
> - `DONE: PR #<n>` — PR open into `<integration branch>` (never `<base>`), tests, lint and
>   checks passing locally. Don't merge it.
> - `DONE: no PR` — for research with nothing to commit; your findings follow, in full.
>
> The coordinator (session `<your session id>`) replies by message; push requested changes to
> the same PR.

Hold line, appended for held units:

> **Don't start yet.** Reply with exactly `PARKED: held` and end your turn. The coordinator
> will message you `GO` when it's your turn.

Record each session's id and name in the units table, then commit the ledger.

### Units added mid-run

A unit created after the first turn — re-queued after failed review rounds, a restart, or a
plan change from a think unit's findings — can't be started from an event turn. In order:

1. **This is a user turn** (resume, respond) → start it normally.
2. **A spare session exists** (Step 5 keeps one) → `SendMessage` it the full brief, prefixed
   with: "New unit `<id>`, replacing your previous work. `git fetch origin && git switch -c
   <prefix><unit name> origin/<integration branch>`, then:". If its kind differs, change its
   model and effort first (`set_session_model`, `set_session_effort`). Update the units table.
3. **Otherwise** → propose it with `start_session` (`initiation: "own_initiative"`) and a
   prompt whose first step is that same `git switch -c … origin/<integration branch>`, since
   the card drops `source_branch`. It is not an open item: the report's `Units:` line counts
   it as waiting to start, and you start it directly on the next user turn (`resume`,
   `respond`) if the card is still unclicked.

**Done when** every unit has a session (or a card), min(limit, releasable units) are running,
and the ledger shows every unit's state.

---

## Step 5 — Coordinate

The app continues you with a `<side-sessions-event>` when sessions end a turn. Don't poll
sessions and don't sleep; when nothing needs you, end your turn. After many events in a row
with no message from the user, the app stops waking you and holds the notes for the user's
next turn; `/fanout resume` picks the run up from there. Say so in your last message if you
can tell the chain is long. On each event:

1. `list_sessions {"linked": true}`. A unit in `needs_input` is stopped at a prompt only the
   user can answer — a tool approval, or a question dialog despite the brief. `list_events`
   shows only the call, not the question, and you can't message it while it waits. Mark it
   `parked (prompt)`, name and link it in the report's `Needs you:` line, carry on. It is a
   problem to point at, not a decision.
2. For each unit that reported, read its **full** final message with `list_events` — the event
   quotes only the first 400 characters — and check the PR or diff it names. A report is not
   proof.
3. Act on its status line:

- **`BLOCKED:`** — answer it the way the user asked you to: decide, unless it's on the "Who
  decides" list. `SendMessage` its `local_…` id the answer and why, and log a decision (source:
  that unit) unless the question was about run mechanics. If it's an open item: log it, send the provisional path if one exists, else tell
  it to finish everything else and end with `PARKED:`.
- **`DONE: PR #n`** — review, stopping at the first failure:
  1. Base is the integration branch; the diff stays in scope and meets *done when*.
  2. Checks: `gh pr checks <n>`. Pending → `gh pr checks <n> --watch` as a background command
     (it wakes you on exit) and handle other events meanwhile; pending is not passed. If no
     checks run on PRs into a non-base branch, run the repo's tests in a throwaway worktree
     (`git worktree add --detach <scratchpad>/<unit> origin/<branch>`, removed after) — the
     branch itself is checked out in the unit's worktree.
  3. `gh pr view <n> --json mergeable` is `MERGEABLE`.
  4. Its `## Decisions` are reasonable; copy each one about the work into the ledger with an
     ID, and drop any about run mechanics. Queue its
     `## For the coordinator` edits for Step 6.

  Pass → `gh pr merge <n> --squash` (or the Step 1 method; never `--auto`, never `--admin`),
  mark the unit merged. Fail → `SendMessage` the session the specific fixes (conflicts: merge
  the integration branch into its branch and resolve). After two failed rounds, archive it and
  re-queue the remainder as a unit added mid-run (Step 4) with a brief naming what went wrong.
- **`DONE: no PR`** — capture the findings in the ledger, mark the unit done, and adjust
  later units' briefs or scope if the findings change the plan — a decision only when that
  changes what the user gets, not when it only reshuffles units.
- **`PARKED: held`** — expected from a held unit; nothing to do.
- **`PARKED:`** (anything else) — mark parked; it no longer counts toward the limit.
- **No status line, died, or stopped** — read what it left (branch, PR, last message).
  Restart once with a sharper brief, as a unit added mid-run (Step 4); a second failure
  becomes an open item.

4. **Archive** each session whose unit is settled (`archive_session`, reason e.g. `PR #12
   merged into integration branch`), except the most recently settled one: keep it as the
   **spare** for units added mid-run while any unit is still running, held or queued. The
   `/fanout` request is the user's agreement to archive the sessions this run started. If the app asks the user to approve each archive (not in auto
   mode), hold them and archive in one batch at Step 6 instead. Never archive a session in
   `needs_input`, a parked one, one with an unmerged PR, or one this run didn't start.
5. Commit the ledger; run Step 4's release.
6. End the turn with one progress line (`<s>/<n> units settled, <r> running`) and nothing
   else — don't narrate decisions or mechanics as they happen; the user reviews decisions at
   the end. The exception: a new open item that is blocking a unit, shown with the
   [review.md](review.md) chat block so the user can answer early.

**Done when** every unit is settled or parked, no held unit has its `after` settled, and no
session you started is working.

---

## Step 6 — Finish

1. `git pull --rebase`, then merge `origin/<base>` into the integration branch and resolve
   (`/resolving-merge-conflicts`), so the integration PR isn't left conflicted.
2. Apply the queued `## For the coordinator` edits: context index, regenerated files,
   changelogs. Run `sdlc-doc-writer` over the whole change if units' feature docs need
   tying together.
3. Run the repo's tests, linter and smoke test over the integration branch; push and wait for
   the integration PR's CI (`gh pr checks <pr> --watch` in the background). Fix small breaks
   yourself (test-first) or dispatch a last unit; anything left is an open item.
4. Read the run's diff as one change — `git diff origin/<base>...HEAD`, or from the recorded
   start sha on an existing branch — for seams no single unit could see: duplicate helpers,
   mismatched names, docs that contradict each other. Fix or log.
5. Finalize the ledger — every entry complete per [ledger.md](ledger.md) — push it, and update
   the integration PR body (only its fanout section, on an existing PR) with the units, their
   PRs, and counts of decisions and open items.
6. **More than 8 decisions + open items combined, or more than 3 open items** → build the
   review page per [review.md](review.md). Otherwise the chat block is enough.
7. Archive every settled unit's session not yet archived. Leave parked and `needs_input` ones.
8. Report, as below. If you call `wrap_up`, give it no question: the chat block is the only
   place the user is asked anything.

### Report

Four status lines, then the [review.md](review.md) chat block, filled in exactly:

```
**Fanout <done | blocked>: <goal>**
Integration: <branch> → PR #<n> (<url>) — not merged, your call
Units: <m> merged, <t> done, <d> dropped, <p> parked, <w> waiting to start
Checks: tests <state>, lint <state>, CI <state>
Needs you: <session link> stopped at a tool prompt · …        (only when there is one)
```

No session counts, models, limits or archive tallies. With no open items and no decisions,
end after the status lines.

---

## Step 7 — Respond

Parse the user's answers per the grammar in [ledger.md](ledger.md) — from the lines after
`/fanout respond <slug>` if given, else from the ledger's `Response:` lines. Echo a one-line reading of each answer you'll
act on, then act without waiting:

- `ok` → mark the decision accepted, or take the open item's recommended option.
- `reverse`, `change`, a chosen option, or `other` → a new unit (or a message to a parked or
  active session) with the user's words quoted in its brief. Reversing a merged unit starts
  from `git revert` of its squash commit.
- `defer` → leave as is, marked deferred.

Add the new units to the units table and log the decisions, then go to Step 4.
