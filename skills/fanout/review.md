# Fanout review template

How decisions and open items are shown to the user. **One format, everywhere**: the final
report, a mid-run turn that surfaces a blocking open item, a `/fanout resume` summary, and the
review page. Never improvise a layout, never ask through `AskUserQuestion`, `wrap_up` or any
other dialog — the user answers only by pasting into `/fanout respond`.

## What goes in it

Only what the user would want a say in: open items, and decisions about the work itself.
Run mechanics never appear — see "Run mechanics" in [SKILL.md](SKILL.md). If a ledger entry
is about how the run was run (models, session counts, held/released, spares, restarts,
branches, merge method), it shouldn't be in the ledger; leave it out here too.

## Chat block

Fill this in exactly — same headings, same order, same punctuation. Omit a section that would
be empty; never add one.

````markdown
### Fanout `<slug>` · your call on <n> open items, <m> decisions

**Q1 · <title>**
<Context: what's at stake and why it couldn't be decided here, 2–4 sentences — enough to
answer without opening the ledger.>
- **A** — <option and its consequence> *(recommended: <why, one clause>)*
- **B** — <option and its consequence>

Blocking: <unit, or nothing>. If unanswered: <what happens>.

**Q2 · <title>**
…

**Decisions to glance at**
- **D4** · <title> — <what was chosen> · *provisional for Q1*
- **D9** · <title> — <what was chosen> · *high reversal cost*
- **D2** · <title> — <what was chosen>
- …and <k> more in [the ledger](<ledger link>). All stand unless you answer them.

Answer one line per item: `Q1: B` · `Q1: ok` (take recommended) · `D4: reverse` ·
`D9: change — <note>` · `Q2: defer`. Anything you skip keeps its current state.
<If a review page was built:> Or pick answers on the [review page](<link>) and use its Copy button.

```text
/fanout respond <slug>

```
````

Rules:

- **Open items first**, most consequential first, every one in full. Options are lettered,
  exactly one marked recommended.
- **Decisions**: every provisional and every high-reversal-cost one, then the rest in ID order
  up to 10 lines total, then the "…and <k> more" line. One line each.
- **The copy block is always last** and always holds exactly the `/fanout respond <slug>` line
  followed by an empty line, so its Copy button carries the trailing newline: the user pastes
  it and types answers straight onto the next line. Nothing else goes inside the fence.

## Review page

Built when Step 6 says (more than 8 items, or more than 3 open items) and republished when the
ledger changes. It is **[review-page.html](review-page.html), used as is** — never redesigned,
restyled or rewritten. Only its data block changes.

1. Copy `review-page.html` to the scratchpad as `fanout-<slug>-review.html`.
2. Replace the JSON inside `<script type="application/json" id="fanout-data">`, generated
   from the ledger (never retyped by hand), with this shape:

   ```json
   {"slug": "…", "goal": "…", "branch": "…", "pr": "#12", "ledger": "<repo path>",
    "items": [
      {"id": "Q2", "kind": "open", "title": "…", "source": "u3", "blocking": "…",
       "context": "…", "options": [{"key": "A", "text": "…", "recommended": true}],
       "ifUnanswered": "…"},
      {"id": "D7", "kind": "decision", "title": "…", "source": "coordinator",
       "reversal": "low", "provisional": false, "provisionalFor": "",
       "chose": "…", "alternatives": "…", "why": "…"}
    ]}
   ```

   Fields are the ledger's text as plain strings; the page renders them with `textContent`.
   Escape `</` as `<\/` so no value can close the script tag.
3. Publish it with the `Artifact` tool as a page (no runtime capabilities), and put its link
   in the chat block's "Or pick answers on the review page" line.

The page's Copy button copies the same thing the chat block's does — `/fanout respond <slug>`
and a newline — plus one line per answered item, each ending in a newline. With nothing
answered yet it copies just the command line and its newline.
