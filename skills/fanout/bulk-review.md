# Bulk review page

An interactive page for answering many decisions and open items at once. It writes the
[ledger.md](ledger.md) response block; the user pastes that into `/fanout respond`. The
ledger file stays the source of truth — the page is a view of it.

Publish it with the `Artifact` tool, following that tool's own steps (`quickstart` with
`intent: "other"`, its design guidance, then publish). Write the HTML in the scratchpad
directory as `fanout-<slug>-review.html`. Republish to the same path when the ledger changes.
No runtime capabilities: the page needs none.

## Data

Embed the ledger's items as one JSON block, generated from the ledger, never hand-typed twice:

```html
<script type="application/json" id="fanout-data">
{"slug": "…", "goal": "…", "branch": "…", "pr": "…", "ledger": "<repo path>",
 "items": [
   {"id": "Q2", "kind": "open", "title": "…", "source": "u3", "blocking": "…",
    "context": "…", "options": [{"key": "A", "text": "…", "recommended": true}, …],
    "ifUnanswered": "…"},
   {"id": "D7", "kind": "decision", "title": "…", "source": "coordinator",
    "reversal": "low", "provisional": false, "chose": "…", "alternatives": "…", "why": "…"}
 ]}
</script>
```

Fields carry the ledger text as plain strings; render them with `textContent`, never as HTML.

## Page

- **Header** — goal, branch, draft PR, counts: open items, decisions, high-reversal-cost,
  provisional, and how many have an answer so far.
- **Filters** — all · open items · provisional · high reversal cost · by source unit.
- **Open items first**, then decisions, each a card with every field of its ledger entry.
  - Open item: one radio per option (recommended labelled), plus *Defer*; nothing selected by
    default.
  - Open item: also *Other*, which requires a note.
  - Decision: *Not reviewed* (default) · *Keep* · *Reverse* · *Change*. *Change* requires a
    note.
  - Every card: an optional note field. A note on an open item with no option picked emits
    `other — <note>`.
- **Response block** — a sticky panel with a read-only `<textarea>` that updates live, in the
  exact ledger grammar: the `fanout <slug>` line, then one line per answered item (*Keep* →
  `ok`). Unreviewed decisions and unanswered open items are omitted. Notes append as
  ` — <note>`, newlines flattened to spaces.
- **Copy** button (Clipboard API, falling back to selecting the textarea), with an
  `aria-live` confirmation.
- The `artifact-design` contract covers theming and layout; on top of it, every control is a
  labelled native input reachable by keyboard.
- Save in-progress answers to `localStorage` keyed by slug, wrapped in `try/catch`, so a
  reload doesn't lose them; a *Clear answers* button resets.

## Check before sharing

Open it in the browser pane: pick one option on an open item, reverse one decision, keep
one, add a note with no option picked, and confirm the response block reads exactly as [ledger.md](ledger.md) specifies.
