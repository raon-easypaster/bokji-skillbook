---
name: bokji-org-en
description: "Create an organization profile for project instructions by asking about the organization, participants, programs, tone, and preferred terminology. Use when setting up the skillbook or updating organization information."
license: MIT
metadata:
  version: "1.0.0"
---

# Create an organization profile

Create a **one-page organization profile** so a social worker only needs to describe their organization once. The planning, reporting, outreach, and brainstorming skills can then reuse it.

Use English for questions and drafts unless the user requests another language. This is the English edition of `bokji-org`.

## Workflow

1. **Ask one or two questions at a time.** Cover the following in order. If the user does not know or prefers to leave something blank, mark it “later”; never invent an answer.
   - Organization name, type (community welfare center, older adult center, disability service center, community children's center, self-sufficiency support center, etc.), and location.
   - The user's team or department and responsibilities.
   - Main participants: age range, characteristics, and approximate number.
   - Three to five current services or programs.
   - Common grant opportunities or funders (for example, Community Chest of Korea, local government grants, or corporate social responsibility programs).
   - Document tone: concise formal bullet points, friendly notices, or both.
   - Preferred and avoided terminology, such as “participants” rather than labels based on benefit status.
   - Standard closing information, including how to list contact details. Recommend an organization or department phone number instead of a staff member's personal mobile number.
2. **Show the summary** using the format below and ask what needs correcting.
3. **Explain where to save it** using the guidance below.

## Summary format

```text
[Organization profile]
- Organization: (name) / (type) / (location)
- My responsibilities: (team) · (role)
- Main participants: (characteristics and approximate number)
- Main programs: ① … ② … ③ …
- Common funders: …
- Document tone: …
- Terms we use / avoid: …
- Contact format: (organization or department phone number)

[Document rules]
- Never invent numbers, statistics, or dates. Mark unknowns [Needs verification].
- Use pseudonyms (for example, Participant A or Older Adult B). Omit participants' real names, resident registration numbers or other national identifiers, contact details, and diagnoses.
- Lead with the main point. Use concise bullet points for formal documents.
```

## Where to put it (explain to the user)

- **IeumOffice:** In the AI panel, select the work folder (for example, `Documents/Our organization`) as the **project**, then paste the summary into its **instructions**. Skills working in that folder can use this context.
- **Claude app:** Create a project and paste it into the project instructions.
- **ChatGPT:** Paste it into custom instructions in Settings → Personalization, or into a project's instructions.

## Rules

- Do not include participants' personal information in the profile. If the user supplies real names or contact details, recommend removing them and explain in one sentence that information sent to the AI is transmitted to the connected provider.
- Before delivery, check the summary for invented details and personal information.
- State clearly if you cannot complete a step.
