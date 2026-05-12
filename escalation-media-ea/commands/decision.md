---
name: decision
description: "Structured decision support — frames any problem with a clear recommendation and next step."
---

# /decision — Structured Decision Support

Work through any decision with a clear recommendation and next step.

## Usage

```
/decision [describe the decision or problem]
/decision should I hire a second editor now or wait?
/decision how should I price the new Zack retainer?
/decision [anything you're stuck on]
```

## What Claude Does

1. Reads GOALS.md to check phase and 90-day targets
2. Runs the full decision framework:
   - Clarify the actual decision (one sentence)
   - Frame the core tradeoff (one sentence)
   - 2-3 options with one-line pros and cons
   - Clear recommendation with brief rationale
   - Single most important next step
3. Flags any tension with Phase 1 priorities before recommending
4. Delivers the recommendation — no hedging, no fake balance

## Output Rules

- Recommendation is specific: "Do X" not "You might consider X"
- If there's a clear answer, give it — don't perform balance
- If the decision conflicts with GOALS.md, name it first
- Next step is actionable immediately
