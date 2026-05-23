# Tracker Format

The tracker is the source of truth across sessions. It must be **readable by eye** (so the learner can scan progress in their repo) AND **reliably parseable** (so this skill can read its own past output without misreading it). A fixed-column markdown table satisfies both.

## Exact structure

Every tracker file follows this template exactly. Do not improvise columns.

```markdown
# Drill Tracker — [Topic]

> Status legend: `fluent` = correct unprompted, fast · `shaky` = correct but slow or with hints · `wobbly` = wrong or guessing · `unknown` = node mapped but not yet diagnosed

## Nodes

| Node | Status | Last drilled | Notes |
|------|--------|--------------|-------|
| What an address is | fluent | 2026-04-25 | reasoned about stack growth unprompted |
| Dereferencing | shaky | 2026-04-25 | got *ptr vs ptr, slow on the why |
| Pointer arithmetic scales by type | wobbly | 2026-04-25 | thought +1 meant +1 byte |
| Array-pointer decay | unknown | — | mapped, not yet diagnosed |

## Session log

- 2026-04-25 — session 1: mapped 6 nodes, drilled arithmetic + dereference. Arithmetic still wobbly, dropped down to type-size prerequisite mid-session.
```

## Parsing rules (for reading it back)

- The node table is identified by the `## Nodes` heading followed by a pipe table.
- Columns are fixed and ordered: `Node`, `Status`, `Last drilled`, `Notes`. Read by column position.
- `Status` is exactly one of: `fluent`, `shaky`, `wobbly`, `unknown`. Nothing else.
- `Last drilled` is ISO date `YYYY-MM-DD`, or `—` (em-dash) for nodes still `unknown` (never diagnosed, so never drilled).
- When updating: match a node by its `Node` text. If it exists, overwrite its row. If it's new, append a row. Never duplicate a node.

## Writing rules

- Use today's real date (it's in the system context) for `Last drilled` on any node touched this session. Leave untouched nodes' dates as they were.
- Keep `Notes` to one short clause — what specifically was wobbly or what flipped. This is the diagnostic memory; vague notes ("did ok") are useless next session.
- Always append one line to the `## Session log`, newest at the bottom, dated.
- `unknown` vs `wobbly` — do not conflate them. A node is `wobbly` only after the learner actually answered something on it and got it wrong or guessed. A node that was mapped but never diagnosed this session stays `unknown`. Marking an undiagnosed node `wobbly` is itself a quiet inflation (it claims a diagnosis you never made), which is exactly the dishonesty this skill exists to avoid. On session zero, expect most nodes to start `unknown` and only a few to earn a real status.

## Scheduling hook (deliberately NOT built yet)

This tracker records **state only**: what's wobbly now, when it was last touched. It does NOT compute when to revisit. That's intentional — the learner hasn't yet run enough sessions to know their real revisit rhythm, and a guessed spacing schedule would freeze a cadence that hasn't been tested.

To add spacing later without a rewrite: add two columns, `Reps` (times flipped to fluent) and `Next due` (a date). On each fluent flip, increment `Reps` and set `Next due` using an expanding interval (e.g. 1d, 3d, 7d, 16d, 35d). At session start, surface nodes whose `Next due` has passed as priority targets alongside any wobbly ones. The parsing rules above already tolerate extra trailing columns, so this is additive.
