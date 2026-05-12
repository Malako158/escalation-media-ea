# Escalation Media — Executive Assistant Plugin

Executive Assistant plugin for Ayden, CEO of Escalation Media Inc. Handles communication drafting, client management, contractor hiring, pipeline tracking, weekly operating rhythm, strategic decisions, and meeting prep.

## Quick Start

Type `/` to see all available commands, or just work naturally — skills fire automatically when relevant.

## Slash Commands

| Command | What it does |
|---|---|
| `/brief` | Prep for any call or meeting |
| `/weekly` | Monday morning briefing — priorities, flags, deliverables |
| `/draft` | Draft any message, email, or outreach |
| `/pipeline` | Review lead and proposal status |
| `/hire` | Hiring workflow — outreach, interview, onboarding |
| `/decision` | Structured decision support |
| `/wrap` | Friday wrap — what got done, what's open, next steps |
| `/sop` | Document a recurring process as an SOP |

## Skills (auto-triggered)

Skills fire automatically when relevant — no slash command needed:

- **Communication** — every draft matches Ayden's voice, checked against ANTI_AI.md
- **Task triage** — every session surfaces highest-leverage work first
- **Decision support** — every problem gets a recommendation + next step
- **Client management** — flags overdue deliverables and cold accounts
- **Hiring ops** — tracks candidate pipeline, flags stale outreach
- **Weekly rhythm** — Monday briefings and Friday wraps
- **Proposal pipeline** — flags proposals needing follow-up
- **Meeting prep** — brief before every call
- **Phase alignment** — filters decisions through Phase 1 goals
- **Financial awareness** — tracks invoices and contractor payments

## Context Files Required

Place these files in your linked Cowork folder:

- `CONTEXT.md` — core EA brief and operating rules
- `CLIENTS.md` — client roster and account status
- `TEAM.md` — contractor and candidate roster
- `PIPELINE.md` — leads and proposals
- `GOALS.md` — 90-day targets and phase roadmap
- `VOICE.md` — Ayden's writing style
- `ANTI_AI.md` — banned words and phrases

## Connectors

- **ClickUp** — task creation, pipeline tracking (workspace: Prospect Labs / Studio 910)
- **Google Drive** — file access, deliverable management
- **Gmail** — email drafting and sending
- **Google Calendar** — scheduling and meeting prep
