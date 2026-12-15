# Skills

Slash-command definitions for the Claude Code CLI. Each subdirectory holds a `SKILL.md`
(frontmatter + prose) that the CLI loads when the user types `/<name>`. `setup-symlinks.sh`
symlinks this directory into `~/.claude/skills/`, alongside the upstream engineering skills,
which are installed separately and not managed here.

Detail per skill lives in [../docs/features/skills.md](../docs/features/skills.md); the
upstream siblings are covered in
[../docs/features/third-party-skills.md](../docs/features/third-party-skills.md).

## Language

**Skill**:
A named, user-invocable procedure the CLI loads on `/<name>`. Prose instructions, not code.
_Avoid_: command, macro, prompt template

**Iteration**:
One pass of the plan-then-run cycle: `/plan-iteration` grooms the backlog into plans,
`/run-iteration` drives the Ralph loop that implements them on a single integration branch and
PR (then reviews and verifies the result), `/close-iteration` merges and tears down. Bounded by
one integration branch.
_Avoid_: sprint, cycle, batch

**Plan**:
A single `<slug>.md` file under the config root's `plans/` directory describing one cluster of
issues to implement. The unit of work the Ralph loop selects and drives to `done`.
_Avoid_: task, ticket, story

**Cluster**:
The grouping step: several `ready-for-agent` issues that share a seam, folded into one plan.
_Avoid_: epic, group, bundle

**Gate check**:
A hard stop a skill performs before doing anything irreversible — `/close-iteration` refuses
to merge unless every plan is terminal and the SDLC review is complete.
_Avoid_: precondition, guard

**Finding**:
One defect a review agent reports. Findings are filed as GitHub issues labelled
`sdlc-finding` and labeled at filing (category + state), so they never need `/triage`.
_Avoid_: comment, remark, issue (a finding *becomes* an issue; the words are not interchangeable)

**Fanout**:
One `/fanout` run: a coordinator session splits a request into units and runs each in its own
desktop-app session against a single integration branch. Unlike an iteration, it has no
`prd.json` and no Ralph loop; the ledger is its only state.
_Avoid_: swarm, batch

**Unit**:
One piece of a fanout, owned by one session and one PR into the integration branch. Either
*build* (Sonnet) or *think* (Opus).
_Avoid_: task, plan (a plan is the Ralph loop's unit)

**Ledger**:
The fanout's record of every decision (`D<n>`) and open item (`Q<n>`) about the work, with a
`Response:` line each for the user's bulk answers.
_Avoid_: log, decision record (an ADR is the durable kind)

**Run mechanics**:
How a fanout coordinator runs its run — unit split, models, how many sessions run or are held,
spares, restarts, branches, merge method. Never a decision or open item; the user doesn't see it.
_Avoid_: orchestration decisions

## Boundaries

- Skills describe *what to do*; they do not contain the implementation. `scripts/` and
  `demo-gen/` are where real code lives.
- A skill may dispatch agents from `agents/`, but agent definitions never reference skills —
  the dependency runs one way.
- Skills that read a repo's project-scoped config must accept **both** layouts
  (`docs/agents/` and `meta/`). See
  [ADR 0001](../docs/adr/0001-scaffolding-layout-with-dual-read-fallback.md); the three
  skills with a hard-stop on a missing context index are `/plan-iteration`,
  `/close-iteration`, and `/triage-pr-comments`.
