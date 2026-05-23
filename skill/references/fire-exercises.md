# FIRE Exercises

FIRE = Fractional Implicit Repetition Exercise. The take-away file gives the learner exercises to do away from the chat that repeat the weak node *implicitly*, embedded inside a slightly larger task, rather than drilling it as a naked flashcard.

## Why implicit, not flashcards

A flashcard ("what does `*` do?") rehearses recognition. A FIRE exercise forces the weak node to be *used* as a step inside a real-ish task, which is how the skill actually shows up in practice. The repetition is "fractional" because the target node is only a fraction of the task; the learner can't isolate and rote-memorize it, they have to deploy it.

- FLASHCARD (weak): "Define cosine similarity."
- FIRE (strong): "Here are 3 user vectors and 4 movie vectors. Rank the movies for user 2. Then change user 2's vector length by 10x and re-rank. Explain what changed and what didn't." (The target node — that cosine ignores magnitude — is used, not recited.)

## What makes a good FIRE exercise

- **Targets a node that was wobbly or shaky THIS session.** Don't write exercises for fluent nodes; that's busywork.
- **The weak node is a necessary step, not the whole task.** The learner must use it to get the answer, but the task is framed around something slightly bigger.
- **Has a checkable outcome.** The learner should be able to tell if they got it right without you. A predict-then-verify structure works well: "predict X, then run/compute it, then explain any gap."
- **Small.** One sitting, no setup overhead. The point is repetition, not a project.
- **Includes a break-it variant where natural.** "Now find the input where your answer would flip." Edges cement understanding.

## File structure

```markdown
# FIRE Exercises — [Topic]

Generated [date]. Targets nodes that were wobbly/shaky this session: [list].

## Exercise 1 — [target node]

[The task. Concrete, small, with a checkable outcome.]

**Predict before you check:** [what to predict first]
**Break it:** [the edge-case twist]

## Exercise 2 — [target node]
...
```

## How many

2–4 exercises. One per wobbly/shaky node from the session, occasionally two for the most stubborn node. More than 4 and they won't get done, which defeats the purpose.

## Tie back to the tracker

Each exercise names which tracker node it targets. Next session, the diagnosis phase can ask whether the learner did the exercise and use that as a fast signal for whether the node moved.
