---
name: hire
description: "Hiring workflow — outreach drafts, interview prep, offer letters, and contractor onboarding."
---

# /hire — Hiring Workflow

Manage the full hiring process for videographers and editors.

## Usage

```
/hire outreach [candidate name] — [role]
/hire interview [candidate name]
/hire onboard [candidate name]
/hire status — review full candidate pipeline
/hire decline [candidate name]
```

## What Claude Does

**`/hire outreach [name] — [role]`**
1. Reads TEAM.md for candidate details
2. Drafts an outreach message matched to platform (Facebook / Indeed / direct)
3. Confirms requirements are stated upfront
4. Delivers draft — ready to send

**`/hire interview [name]`**
1. Produces a pre-interview brief: candidate summary, key questions, red flags to watch for, decision criteria
2. After the interview (when triggered): captures assessment and recommendation

**`/hire onboard [name]`**
1. Runs through the full onboarding checklist from TEAM.md
2. Tracks each step
3. Flags when checklist is complete and first assignment can begin

**`/hire status`**
1. Reads TEAM.md
2. Produces a snapshot of the full candidate pipeline — every person, their status, and next action

**`/hire decline [name]`**
1. Drafts a polite, professional decline message
2. Updates TEAM.md status to Declined
