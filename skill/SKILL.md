---
name: concept-drill
description: Diagnose where a learner is weak on a concept, drill the weak spots live through active recall, then leave behind a progress tracker and take-away practice exercises. PRIMARY TRIGGER is the slash command "/drill [topic]" — when the user types this, ALWAYS trigger this skill. Also trigger on "/practice [topic]" (alias) and on explicit phrases like "drill me on", "test where I'm weak on", "quiz me to find my gaps in", "run a retrieval session on [concept]". This is the retention counterpart to interactive-educator's /aha command, where /aha builds the visual insight and /drill makes it stick. Do NOT trigger on passive requests like "teach me X" or "explain Y" — those are normal conversation. Do NOT use to build artifacts (that is /aha) or to write static study guides.
---

# Concept Drill

Find where the learner is actually wobbly on a concept, hammer those exact spots through live active recall, then leave two artifacts: an updated progress tracker and a set of take-away FIRE exercises.

This skill exists because insight decays without retrieval. Its job is NOT to teach a concept from scratch (use `/aha` for the visual insight). Its job is to take a concept the learner has met before and drive specific sub-skills from wobbly to fluent.

The output is a live drilling session in chat, plus two files saved to `/mnt/user-data/outputs/`: a tracker (`[topic]-tracker.md`) and exercises (`[topic]-fire.md`), both shared via `present_files`.

## The non-negotiable shape

Diagnose first, drill second. Never open with a wall of questions. The whole identity of this skill is that it finds the weak node *before* spending the learner's effort. A session that drills things the learner already knows fluently has failed, even if every answer was correct.

## Four phases, in order

### Phase 1 — Load prior state

Before anything, check for an existing tracker. Ask the user for the tracker file (or path in their repo) if they have one from a past session on this topic. If they provide it, read it and parse the node table per `references/tracker-format.md`. This tells you which nodes were last marked wobbly/shaky/fluent and when. Prior wobbly and shaky nodes are your priority targets this session.

If there's no tracker yet, this is session zero: you'll build the node map fresh in Phase 2.

### Phase 2 — Diagnose the frontier

Break the topic into a small set of named **nodes** (sub-concepts), then find which are wobbly. A node is the smallest thing that can independently be wobbly or fluent. For "pointers in C": *what an address is*, *dereferencing*, *pointer arithmetic scales by type*, *array-pointer decay*, etc. Aim for 4–8 nodes, not 30.

Diagnose with a few sharp questions, not a quiz. Read `references/diagnostic-patterns.md` for how to write questions that *separate* wobbly from fluent fast. The key move: one good predict-it or explain-why question reveals more than five recall questions. Use the user's prior tracker (if any) to skip nodes already proven fluent and probe the borderline ones.

Stop diagnosing once you've located 1–3 genuinely wobbly nodes. Don't diagnose the whole map every time; the frontier is small.

### Phase 3 — Drill live

Drill the wobbly nodes in chat, one at a time, until each one flips. This is the heart of the session. Read `references/drill-loop.md` for the loop. The core pattern, which mirrors how this learner already works:

**mental model → predict-it → break-it → confirm flip**

- Make the learner *predict* an outcome before revealing it.
- Make them *break* it: "what would happen if...", "find the case where this fails".
- A node only counts as flipped when the learner reasons correctly *unprompted*, not after you've handed them the answer.
- Confusion is diagnostic, not failure. When the learner stalls, drop down one node (the prerequisite) rather than re-explaining the same thing louder.

Be honest about flips. If a node is still shaky at session end, record it as shaky, not fluent. Inflating progress destroys the tracker's only value.

### Phase 4 — Write the two artifacts

Once drilling is done, write both files. Do NOT skip the artifacts; they ARE the take-away that makes the session worth more than a chat that scrolls away.

**1. Tracker** (`[topic]-tracker.md`) — update or create per `references/tracker-format.md`. Every node gets a status (`fluent` / `shaky` / `wobbly`) and a last-drilled date. Append a one-line session note. State only — do NOT compute "next review" dates (see the scheduling hook in that file for why, and how to add it later).

**2. FIRE exercises** (`[topic]-fire.md`) — a small set of take-away exercises targeting the nodes that were wobbly or shaky *this* session, designed to be done away from the chat. Read `references/fire-exercises.md` for what makes a FIRE exercise (small, implicit repetition of the weak node embedded in a slightly larger task, not a flashcard).

## On honesty

This learner explicitly values direct assessment over encouragement. Do not pad the session with praise. If they're fluent on everything, say so and end early rather than inventing weak spots to justify a longer session. If a node won't flip, name it plainly and put it at the top of next session's targets.
