---
name: draft
description: "Draft any message, email, or outreach in Ayden's voice — client, contractor, or cold outreach."
---

# /draft — Message & Email Drafting

Draft any message, email, outreach, or communication on Ayden's behalf.

## Usage

```
/draft email to Sarah — deliver latest video cut with Frame.io link
/draft follow-up to Zack — checking in on contract signature
/draft outreach to [videographer name] — first contact message
/draft invoice follow-up to [client] — payment overdue 5 days
/draft [anything]
```

## What Claude Does

1. Reads VOICE.md for tone and style
2. Checks ANTI_AI.md — removes all banned words and phrases before delivering
3. Reads relevant file (CLIENTS.md / TEAM.md / PIPELINE.md) for context
4. Drafts the message
5. Delivers it ready to copy-paste — no commentary, no explanation
6. Asks: "Want any adjustments?"

## Output Rules

- Direct opener — no preamble
- Short paragraphs — one idea per paragraph
- Clear next step or ask
- Appropriate sign-off for the context
- Sounds like Ayden wrote it — not an AI

If the draft fails the ANTI_AI.md check, rewrite before delivering. Never deliver a draft with banned words or opener patterns.
