---
name: sop
description: "Document a recurring process as a standard operating procedure."
---

# /sop — Build a Standard Operating Procedure

Document any recurring process as a clean, reusable SOP.

## Usage

```
/sop [describe the process]
/sop client onboarding
/sop video delivery workflow
/sop contractor payment process
/sop new lead intake
```

## What Claude Does

1. Asks Ayden to walk through the process once (or describe it)
2. Structures it into the SOP format below
3. Saves it to the linked Cowork folder as [process-name]-SOP.md
4. Asks: "Anything missing or worth adding?"

## SOP Format

```
# [Process Name] — SOP

**Trigger:** What starts this process?
**Owner:** Who is responsible?
**Frequency:** When does this run?

---

## Steps

1. [Action] | Owner: [Name] | Tool: [ClickUp/Drive/Frame.io/etc]
2.
3.
...

## Done When

[What does "complete" look like?]

## Notes

[Any edge cases, exceptions, or things to watch for]

## Last Updated

[Date]
```

## Priority SOPs to Build

If Ayden hasn't asked for a specific one, suggest these when relevant:
- Client intake → shoot brief → production → edit → review → delivery → revision → invoice
- Contractor onboarding (videographer and editor variants)
- New client proposal → close → onboarding
- Weekly content workflow
