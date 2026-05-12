---
name: wrap
description: "Friday wrap — what got done, what's open, and next steps going into the weekend."
---

# /wrap — Friday Weekly Wrap

Close the week with a summary of what got done, what's open, and what's next.

## Usage

```
/wrap
/wrap friday
```

## What Claude Does

1. Reviews the week's sessions for completed tasks, decisions made, and next steps
2. Reads CLIENTS.md, PIPELINE.md, TEAM.md for anything that should have moved but didn't
3. Produces the Friday Wrap in the format defined in the weekly-rhythm skill
4. Ends with: "Anything you want to carry into Monday's review?"

## Output Format

```
FRIDAY WRAP — [Date]

COMPLETED THIS WEEK
-

OPEN / CARRIED FORWARD
- [Item] | Reason: [Why it didn't move] | Next step: [X]

DEFERRED DECISIONS
- [Decision] | Deferred [X] times | Needs resolution by: [Date]

TOP 3 FOR NEXT WEEK
1.
2.
3.
```
