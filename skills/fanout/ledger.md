# Fanout ledger

One file per fanout: `<config-root>/plans/fanout-<slug>.md`, committed on the integration
branch so units can read it and the user can watch it fill. The coordinator is its only
writer — units report decisions in their PR bodies and the coordinator copies them in, so
parallel sessions never edit it.

It goes through `git push` to the remote: no personal data, secrets, or tokens in it. Name a
record by its id, not its contents. Remove it from the branch before the integration PR merges.

## Layout

```markdown
# Fanout: <goal>

Base: `<base>` · Integration: `<branch>` (new, or existing from `<start sha>`) · PR: #<n> · Coordinator: `<session id>` (<title>)
Status: <planning | running | done | blocked> · Max sessions: <n from --max, or "coordinator's call"> · Updated: <YYYY-MM-DD HH:MM>

## Request

<the user's request, paraphrased closely; names, contact details and other personal data left out>

## Units

| ID | Name | Kind | Model | After | Session | PR | Status |
|---|---|---|---|---|---|---|---|
| u1 | sync-lock | build | sonnet/medium | — | `local_…` | #12 | merged |

Status: queued · held · running · review · parked (Qn) · merged · done (think unit, no PR) ·
dropped.
A dropped unit says why in a decision.

## Open items

<entries, most consequential first>

## Decisions

<entries, in the order made>

## How to respond

<the answer table and example below, so the file stands alone>
```

## Decision entry

```markdown
### D7 · Squash unit PRs into the integration branch
Source: coordinator (planning) · Unit: — · PR: — · Reversal cost: low · Provisional: no

- **Chose:** squash-merge each unit PR.
- **Alternatives:** merge commits (keeps per-commit history).
- **Why:** one commit per unit, so reversing a unit is a single `git revert`.
- **Response:**
```

- **ID** — `D<n>`, never reused or renumbered.
- **Source** — `coordinator (<step>)` or the unit id that made it.
- **Reversal cost** — low (a revert, no one affected), medium (rework in other units), high
  (data, contracts, or outward effects). Every high one is in the final report's summary.
- **Provisional: yes** — taken in place of an open item; links it (`for Q2`).
- Two to five lines of body. Enough for the user to disagree in one line.

## Open-item entry

```markdown
### Q2 · Should archived records stay visible in search?
Raised by: u3 · Blocking: nothing (provisional path taken, see D11) · Raised: <date>

- **Context:** <what's at stake, why it can't be decided here (which rule), what has been
  built so far around it — written for someone who hasn't seen any of the sessions.>
- **Options:**
  - **A** — hide them, with an "include archived" filter. (recommended — matches the list views)
  - **B** — show them, greyed out.
- **If unanswered:** u3 stays merged with A; nothing else waits.
- **Response:**
```

- **ID** — `Q<n>`, never reused.
- **Options** — lettered, one marked recommended, each with its consequence. Always at least
  two; "do nothing" counts when it's real.

## Response grammar

The user answers either by filling `Response:` lines in the file or by pasting a block into
`/fanout respond`. One line per item; items not mentioned keep their current state
(decisions stand, open items stay open).

```
fanout <slug>
D3: ok
D7: reverse — keep merge commits, I want the history
D9: change — call it `archived_at`, not `archived`
Q1: B
Q2: A — and note it in the feature doc
Q4: defer
Q5: other — skip the feature flag, ship it on
```

| Answer | On a decision | On an open item |
|---|---|---|
| `ok` | accept | take the recommended option |
| `reverse` | undo it, back to the listed alternative (or the note) | — |
| `change — <note>` | redo it per the note | — |
| `<letter>` | — | take that option |
| `other — <note>` | — | do what the note says instead |
| `defer` | leave unreviewed | leave open, stop asking this run |
| `— <note>` after any answer | extra instruction, quoted into the follow-up brief | same |

In the `Response:` lines, write only the part after the colon (`reverse — keep merge
commits`). Case and spacing don't matter; an unreadable line is echoed back and skipped, not
guessed at.
