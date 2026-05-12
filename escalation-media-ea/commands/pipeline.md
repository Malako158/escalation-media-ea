---
name: pipeline
description: "Review lead and proposal status — flags what needs follow-up and what's gone cold."
---

# /pipeline — Pipeline Review & Follow-Up

Review current lead and proposal status. Surface what needs action.

## Usage

```
/pipeline
/pipeline review
/pipeline [lead name]
```

## What Claude Does

1. Reads PIPELINE.md
2. Flags every lead or proposal that needs action based on the rules in the proposal-pipeline skill:
   - Proposals 7+ days without response
   - Active leads 5+ days without activity
   - Nurture leads approaching re-engage date
3. For each flag: suggests the specific next action
4. Asks: "Want me to draft any of these follow-ups now?"

## Output Format

```
PIPELINE REVIEW — [Date]

ACTION NEEDED
- [Lead/Client] | [Status] | [Days since last activity] | Suggested action: [X]

ON TRACK
- [Lead/Client] | [Status] | [Last activity]

WINS TO LOG
- [Any deals that closed or advanced significantly]
```
