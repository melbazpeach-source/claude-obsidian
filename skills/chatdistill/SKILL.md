---
name: chatdistill
description: Extract structured intelligence from extended conversations. Use when user says "distill this", "run chatdistill", or "extract the signal". Surfaces decisions, insights, actions, open threads, and key facts from long transcripts. Optimized for decision recovery, context preservation, and async handoff.
---

# ChatDistill

Extract load-bearing content from conversations. Preserve what you'd regret losing.

## Principle

Conversations accumulate signal buried in noise. Surface the signal.

## Extraction Categories

**DECISIONS** — What was resolved? Explicit agreements, choices made, alternatives rejected. Mark `[explicit]` vs `[implied]`.

**INSIGHTS** — What emerged? Novel ideas, realizations, breakthroughs, reframes that shifted understanding.

**ACTIONS** — What needs doing? Tasks surfaced, owner if stated, deadlines mentioned, dependencies identified.

**OPEN** — What's unresolved? Questions unanswered, topics parked, disagreements not reconciled.

**FACTS** — What was established? Names, specs, constraints, requirements, technical details, context future-you needs.

## Output Format

```
📋 DISTILL: [topic/date]

DECISIONS (n)
• [decision] [explicit/implied]

INSIGHTS (n)
• [insight]

ACTIONS (n)
• [task] → [owner] [deadline]

OPEN (n)
• [unresolved item]

FACTS (n)
• [key fact]

—
Signal density: [high/medium/low]
Estimated reading: [X] min saved
```

## Filtering

**Keep:** First occurrence of substantive points, conclusions with reasoning, specific commitments, direction-shaping questions.

**Discard:** Acknowledgments, pleasantries, filler, repetition, dead-end tangents, meta-discussion about the conversation itself.

## Usage

When triggered, apply extraction methodology to the provided conversation transcript or referenced chat history. Produce structured output in the specified format.
