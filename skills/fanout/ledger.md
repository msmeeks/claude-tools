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

<entries, in the order made — about the work only; run mechanics never appear here>

## How to respond

<the answer table and example below, so the file stands alone>
```

Run mechanics — the unit split, kinds, models, session counts, held or released, spares,
restarts, branches, merge method — are never entries. The units table and header show where
things stand; see "Run mechanics" in [SKILL.md](SKILL.md).

## Decision entry

```markdown
### D7 · Soft-delete archived records instead of removing them
Source: u2 · Unit: u2 · PR: #14 · Reversal cost: medium · Provisional: no

- **Chose:** an `archived_at` timestamp; archived rows stay in the table.
- **Alternatives:** move them to an `archive` table; hard delete.
- **Why:** reversible, and keeps the foreign keys other units rely on intact.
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

The user answers either by filling `Response:` lines in the file or by sending
`/fanout respond <slug>` followed by one line per item — the copy block in every
[review.md](review.md) chat block and the review page's Copy button both start it that way.
Items not mentioned, and lines with nothing after the colon, keep their current state
(decisions stand, open items stay open). A first line of `fanout <slug>` (the older form) is
read the same as the slug on the command line.

```
/fanout respond <slug>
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
