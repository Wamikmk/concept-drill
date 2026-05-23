# Diagnostic Patterns

The diagnosis phase has one job: locate the wobbly nodes using the *fewest* questions. Most quizzing wastes effort confirming what the learner already knows. Good diagnosis is sharp and short.

## The core principle

A recall question tests memory. A **predict-it** or **explain-why** question tests understanding. The second kind separates wobbly from fluent far faster, because a learner can recall a fact they don't actually understand, but they can't predict a novel outcome without the underlying model.

- WEAK (recall): "What does the `*` operator do?"
- STRONG (predict): "If `int *p = &x;` and `x` is 5, what does `*p + 1` give, and what does `p + 1` give? Why are they different?"

The strong version exposes the common wobble (confusing dereference with arithmetic) in one shot.

## How to build the node map

Decompose the topic into 4–8 nodes before diagnosing. A node is the smallest unit that can independently be wobbly. Test: if a learner could be fluent on X but wobbly on Y, they're separate nodes.

- GOOD nodes (gradient descent): *why we follow the negative gradient*, *what the learning rate controls*, *why too-high LR diverges*, *what a local minimum traps*.
- BAD nodes (too coarse): *the math*, *the intuition*. These can't be independently scored.
- BAD nodes (too fine): *the minus sign in the update rule*. That's part of a larger node.

## Diagnostic question types, by what they reveal

- **Predict-it** — give a concrete setup, ask for the outcome before revealing. Reveals whether the model is real or memorized.
- **Explain-why** — "why does this work?" Reveals shallow-but-correct knowledge (the misconception target).
- **Spot-the-error** — show a plausible-looking wrong statement, ask if it's right. Reveals whether they can catch the common mistake.
- **Transfer** — apply the idea to a domain they haven't seen it in. Reveals genuine fluency vs pattern-matching to one example.

## Calibrating against prior state

If the learner gave you a tracker:
- Skip nodes marked `fluent` recently unless you want one quick confirmation.
- Lead with nodes marked `wobbly` or `shaky` — these are the known frontier.
- Spend new diagnostic effort on the *border* (shaky nodes), not the extremes.

## When to stop diagnosing

Stop once you've found 1–3 genuinely wobbly nodes. You do not need to diagnose every node every session. The frontier is small by nature; chasing a complete re-diagnosis each time burns the learner's energy on confirmation rather than progress.

## Reading the signal honestly

- Fast + correct + unprompted reasoning = `fluent`.
- Correct but slow, or correct only after a hint = `shaky`.
- Wrong, or guessing, or correct-by-luck (right answer, wrong reason) = `wobbly`.

Right answer with wrong reasoning is wobbly, not fluent. Probe the reasoning, not just the answer.
