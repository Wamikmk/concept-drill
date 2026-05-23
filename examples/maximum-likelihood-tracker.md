# Drill Tracker — Maximum Likelihood Estimation

> Status legend: `fluent` = correct unprompted, fast · `shaky` = correct but slow or with hints · `wobbly` = wrong or guessing

## Nodes

| Node | Status | Last drilled | Notes |
|------|--------|--------------|-------|
| Likelihood vs probability (what varies, what's fixed) | fluent | 2026-05-23 | flipped on exercise 3: stated which column sums to 1 in terms of what's held fixed (p fixed -> sweep data -> sample space sums to 1; data fixed -> sweep p -> no constraint), unprompted and correct |
| Why we maximize likelihood | wobbly | 2026-05-23 | not yet diagnosed this session |
| Log-likelihood (why allowed, what it solves) | fluent | 2026-05-23 | monotonic preserves argmax; named underflow + product-to-sum unprompted, both parts correct |
| MLE mechanics (derivative, set to zero, solve) | wobbly | 2026-05-23 | not yet diagnosed this session |
| MLE assumptions (i.i.d.) | wobbly | 2026-05-23 | not yet diagnosed this session |
| MLE vs least-squares / MAP | wobbly | 2026-05-23 | not yet diagnosed this session |

## Session log

- 2026-05-23 — session 1: mapped 6 nodes. Diagnosed nodes 1 and 3. Node 3 (log-likelihood) fluent on first pass. Node 1 (likelihood vs probability) was wobbly ("probability that p was 0.5"); flipped the integrate-to-1 half via predict-it, but density-vs-mass break-it left it shaky. Nodes 2, 4, 5, 6 not yet touched — next session's frontier. Lead next session with one fresh density-vs-mass case to close node 1.
- 2026-05-23 — session 1 (cont.): learner did FIRE exercise 3, stated the two-sweeps distinction correctly and unprompted. Node 1 flipped wobbly -> fluent within the session. One residual to watch: the density-can-exceed-1 framing (from break-it) was never re-tested after the lateral-reach slip; confirm it next session with a one-line "mass vs density" check before declaring node 1 fully closed.
