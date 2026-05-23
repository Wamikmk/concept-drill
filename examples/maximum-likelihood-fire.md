# FIRE Exercises — Maximum Likelihood Estimation

Generated 2026-05-23. Targets the node that was shaky this session: **Likelihood vs probability** (specifically the density-vs-mass distinction that didn't fully lock in).

## Exercise 1 — likelihood as a function of the parameter (targets: likelihood vs probability)

Take a single coin flip that landed heads. Write the likelihood `L(p | heads) = p`. Now compute it at p = 0.1, 0.3, 0.5, 0.7, 0.9 and plot the five points by hand (a rough sketch is fine).

**Predict before you check:** the shape of L(p) as p goes from 0 to 1 — increasing, decreasing, or a hump? Then check against your five points.

**Break it:** add up your five values, then ask yourself whether L(p) integrating to 1 over p would even matter here. State in one sentence what L(p) *is* a function of, and what it is *not* a distribution over.

## Exercise 2 — density can exceed 1 (targets: the part that stayed shaky)

Take a normal distribution with mean 0. The peak density value is `1 / (σ·√(2π))`. Compute that peak for σ = 1, σ = 0.5, σ = 0.1.

**Predict before you check:** at which σ does the peak density first cross 1? Predict, then compute all three.

**Break it:** the area under each curve is still exactly 1. Reconcile that with a peak value above 1 in one sentence. Then finish the phrase you didn't finish in the session: "likelihood can exceed 1 because it is a probability ______, not a probability ______." Fill both blanks from memory.

## Exercise 3 — the two sweeps (targets: what's fixed vs what varies)

Make a 2-column table. Left column: `P(k heads | p = 0.5)` for k = 0..10 (you can leave these as formulas, don't compute). Right column: `L(p | 7 heads)` for p = 0, 0.25, 0.5, 0.75, 1.

**Predict before you check:** which column is guaranteed to sum to 1, and which is not? State the reason in terms of *what is being held fixed* in each.

This is the cleanest single test of node 1. If you can fill the table and state which sums to 1 and why, without re-reading anything, the node has flipped to fluent and we'll confirm it at the top of next session.
