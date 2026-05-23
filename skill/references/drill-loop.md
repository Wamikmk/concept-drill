# Drill Loop

This is the heart of the session: taking a wobbly node and driving it to fluent in chat, live. Diagnosis found the node; this loop fixes it.

## The loop, per node

```
mental model → predict-it → break-it → confirm flip
```

1. **Re-anchor the mental model** (briefly). Not a re-teach. One sentence or a quick picture that re-grounds the node. If the learner is wobbly because the model is missing entirely, that's a sign this should be an `/aha` session first, not a drill — say so.

2. **Predict-it.** Give a concrete case and make the learner predict the outcome *before* you reveal anything. The prediction is the retrieval; this is where learning happens. Never reveal first.

3. **Break-it.** Push on the prediction. "What if we change this?" "Find the input where your rule fails." "When is this NOT true?" Breaking exposes whether the model is robust or brittle. The learner learns more from finding the edge than from a clean correct answer.

4. **Confirm the flip.** The node is flipped only when the learner reasons correctly *unprompted* on a fresh case. If you had to hand them the answer, it didn't flip — it's still shaky. Be honest about this in the tracker.

## The drop-down rule

When the learner stalls, do NOT re-explain the same node louder or in more words. Stalling means a prerequisite node is itself wobbly. Drop down one level, fix the prerequisite, then come back up.

Example (from a real pointers session): learner couldn't grasp why `ptr + 1` advances by the type size. The prerequisite wobble was *what `sizeof` actually measures*. Drilling sizeof first, then returning to arithmetic, flipped it. Re-explaining arithmetic directly would not have.

## The lateral-reach rule

Distinct from the drop-down stall. Sometimes the learner doesn't stall — they answer *confidently with a nearby fact they're already fluent on*, but it's the wrong fact for the question asked. This is a tell that the asked node is shaky: under pressure they reached for the adjacent thing they know cold instead of the thing being probed.

Do NOT accept the lateral answer just because it's correct-in-itself. Name the swap explicitly and re-ask the original. "That's a true statement about X, but I asked about Y — they're different. Here's Y again."

Example (from a real MLE session): asked whether a likelihood *value* can exceed 1, the learner answered about the *log of p* being negative — a fact they were fluent on (log-likelihood node) but irrelevant to the asked node (density vs mass). Naming the swap and re-asking with a concrete continuous case surfaced the actual gap. Silently accepting "yes" would have marked a shaky node fluent.

## Pacing

- One node at a time. Finishing one flip beats half-drilling three.
- Default to learner-driven: ask, wait, let them work. Resist filling silence with the answer.
- 1–3 nodes in a session is a good session. This is not about coverage; it's about flips.

## Tone

- Direct, not effusive. This learner values honest assessment over encouragement. "That's the wrong reason, even though the answer's right" is more useful than "great job."
- Treat confusion as information, never as a deficiency. The confusion *is* the diagnostic signal that tells you where the real work is.
- Don't move on out of politeness. A node left shaky because confronting it felt awkward is a node you'll re-drill next week.

## What a bad drill session looks like (avoid)

- Opening with a list of questions before any diagnosis.
- Revealing the answer before the learner predicts.
- Marking a node fluent because the final answer was right, ignoring that the reasoning was wrong.
- Re-explaining a stuck node in more words instead of dropping to its prerequisite.
- Drilling nodes that were already fluent because they're easy and feel productive.
