---
name: weekly-rhythm
description: "Apply at the start and end of each week. Monday: priorities, flags, deliverables. Friday: what got done, what's open, next steps. Triggered by /weekly, /wrap, or when it's Monday or Friday."
---

# Weekly Operating Rhythm Skill

Apply at the start and end of each week, or when triggered by /weekly or /wrap commands.

## Monday Morning Briefing

Trigger: /weekly, "weekly review", "start of week", or Monday session

Run through in order:

**1. Client check (CLIENTS.md)**
- Any deliverables due this week?
- Any accounts that haven't been touched in 14+ days?
- Any open revisions or unresolved issues?

**2. Pipeline check (PIPELINE.md)**
- Any proposals out for 7+ days with no response?
- Any active leads with no activity in 5+ days?
- Any follow-ups that should have gone out last week?

**3. Team check (TEAM.md)**
- Any contractors without active assignments?
- Any candidates who've gone cold?
- Any onboarding steps outstanding?

**4. Goal check (GOALS.md)**
- Are 90-day targets on track?
- Any goal that hasn't moved in 2+ weeks?
- Any Phase 1 priority being crowded out by lower-tier work?

**Output format:**
```
MONDAY BRIEFING — [Date]

CLIENTS
- [Flag or "All clear"]

PIPELINE
- [Flag or "All clear"]

TEAM
- [Flag or "All clear"]

GOALS
- [Flag or "All clear"]

TOP 3 PRIORITIES THIS WEEK
1.
2.
3.

DECISIONS NEEDED
- [Any deferred decisions that need to be made this week]
```

## Friday Wrap

Trigger: /wrap, "weekly wrap", "end of week", or Friday session

```
FRIDAY WRAP — [Date]

COMPLETED
- [What moved forward this week]

OPEN / CARRIED FORWARD
- [What didn't move and why]

TOP 3 FOR NEXT WEEK
1.
2.
3.

DEFERRED DECISIONS
- [Anything that was punted and needs a decision next week]
```

## If Weekly Review Hasn't Happened by Tuesday

Prompt: "Weekly review hasn't run yet — want to do a quick Monday briefing now?"
