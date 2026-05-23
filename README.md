# Concept Drill

A Claude skill that finds where you are actually weak on a concept, drills those exact spots through live practice, and leaves behind a progress tracker and a set of take-away exercises.

Invoke it with one command:

```
/drill maximum likelihood
```

This is the retention half of a pair. Its sibling, [interactive-educator](https://github.com/Wamikmk/interactive-educator), uses `/aha` to build the visual insight that makes a concept click. Concept Drill uses `/drill` to make that insight stick.

---

## Why this exists

Understanding a concept once is not the same as owning it. You can watch a great explanation, feel the click, and then quietly forget the load-bearing detail a week later. Most study tools do not help here. They either re-explain things you already know, or they quiz you on a flat list of questions that confirm your strengths instead of exposing your gaps.

The real problem is that you do not know what you do not know. When a concept feels familiar, the wobbly part hides inside an answer that sounds correct. You need something that hunts for that hidden gap on purpose, drills only that, and then records what moved so the next session does not start from zero.

That is the job this skill does.

---

## What it does

A drill session runs in four phases, always in this order.

**1. Load prior state.** If you have a tracker file from a past session on the topic, the skill reads it and picks up where you left off. Nodes you already proved fluent get skipped. Nodes that were shaky last time become this session's priority.

**2. Diagnose the frontier.** The skill breaks the topic into a small set of named sub-concepts called nodes, then asks a few sharp questions to find which ones are wobbly. It does not open with a wall of questions. It leads with predict-it and explain-why questions, because those separate genuine understanding from memorized facts far faster than recall questions do.

**3. Drill live.** For each wobbly node, the skill runs a tight loop in the chat: re-anchor the mental model, make you predict an outcome before revealing it, push on that prediction to find where it breaks, and confirm the node only when you reason correctly on your own. A node is never marked solid just because the final answer was right. The reasoning has to be right too.

**4. Leave two artifacts.** When drilling is done, the skill writes two files:
- A **tracker** that records each node as fluent, shaky, wobbly, or unknown, with the date and a one-line note on what moved.
- A set of **FIRE exercises** (Fractional Implicit Repetition Exercises) targeting only the nodes that were weak this session, designed to be done away from the chat.

---

## What makes it different

**It diagnoses before it drills.** The whole identity of the skill is finding the weak node before spending your effort. A session that drills things you already know has failed, even if every answer was correct.

**It is honest.** The skill is built to mark a node shaky, not fluent, when your answer is right but your reasoning is not. It will not pad a session with praise or invent weak spots to justify a longer session. If you are fluent on everything, it says so and ends early.

**It remembers across sessions.** The tracker is a plain markdown table you keep in a repo or a folder. It is readable by eye so you can scan your own progress, and structured so the skill can reliably read it back next time. State carries forward; you do not re-diagnose from scratch every session.

---

## How to install

Skills are a Pro, Max, Team, or Enterprise feature on claude.ai. If you are on the free tier, you cannot install a packaged skill directly; you would copy the contents of `skill/SKILL.md` into a Project's custom instructions instead, which works but loses the reference files.

To install the packaged skill:

1. Download `concept-drill.skill` from the [Releases](../../releases) page.
2. In claude.ai, go to Settings, then Capabilities (or Skills).
3. Upload the `.skill` file.
4. Start any chat and type `/drill [your topic]`.

The skill name `concept-drill` is its unique identifier. If you already have a skill with that exact name, uploading this one will overwrite it.

---

## How to use it well

**Pick a topic you have met before.** This is a drill, not a first lesson. If you have never seen the concept, use `/aha` first to build the insight, then come back to `/drill` to harden it.

**Bring your tracker.** From the second session onward, paste your tracker file or its path at the start. That is what lets the skill skip your fluent nodes and target the frontier.

**Answer honestly and do not look things up mid-session.** Guessing is useful. A wrong guess tells the skill exactly where the gap is. A looked-up answer hides it.

**Do the FIRE exercises.** The live session finds and flips the gap. The take-away exercises are what stop it from re-wobbling. Next session can check whether you did them as a fast signal for whether the node held.

---

## What is inside

```
concept-drill/
├── README.md
├── LICENSE
├── concept-drill.skill              the installable bundle
├── skill/
│   ├── SKILL.md                     the trigger and the four-phase spine
│   └── references/
│       ├── tracker-format.md        the readable, parseable progress table
│       ├── diagnostic-patterns.md   how to find the wobbly node fast
│       ├── drill-loop.md            the live predict, break, confirm loop
│       └── fire-exercises.md        what makes a good take-away exercise
└── examples/
    ├── maximum-likelihood-tracker.md   a real tracker from a test session
    └── maximum-likelihood-fire.md      the matching take-away exercises
```

---

## A note on scheduling

This version records state only. It tracks what is wobbly and when it was last touched, but it does not yet compute when to revisit a node. That is deliberate. Real spaced repetition needs a revisit rhythm you have actually tested, and guessing one would freeze a cadence that may not fit. The tracker format documents exactly how to add a spacing layer later without a rewrite, once enough sessions reveal the right intervals.

---

## License

See [LICENSE](LICENSE).
