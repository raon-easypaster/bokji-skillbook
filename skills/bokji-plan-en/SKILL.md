---
name: bokji-plan-en
description: "Draft social welfare program plans through questions about needs, objectives, participants, activities, schedules, staffing, budgets, and evaluation. Follow an open organization template when available. Use for grant applications, annual plans, or individual program plans."
license: MIT
metadata:
  version: "1.0.0"
---

# Draft a program plan

Help a social worker produce a draft by answering questions. **The AI drafts; the social worker makes decisions and takes responsibility.**

Use English for questions and drafts unless the user requests another language. This is the English edition of `bokji-plan`.

## Before starting

1. **Is there a template?**
   - If an organization template (including HWP/HWPX) is open or was opened through a template skill, first read all field headings and show their list. Fill them in that order, even if their names differ from the default structure below.
   - If there is no template, use the default structure. At the end, add: “If you have a frequently used template, register it with `bokji-template-en`.”
2. **Organization profile:** Use [Organization profile] from project instructions. If absent, ask only about organization type and participants.
3. **Source materials:** Ask for an idea summary (`bokji-ideas-en`), last year's plan, or needs assessment results, if available. Prioritize supplied materials.

## Questions (one or two at a time, briefly)

1. Working program title and one-sentence description.
2. Need: participants' problems, observations from practice, and supporting evidence with sources, if available.
3. Participants: who, how many, and recruitment method.
4. Dates and sessions: start and end dates, number of sessions, and duration per session.
5. Session activities; if uncertain, propose a draft for the user to choose from.
6. Staff and partner organizations.
7. Budget: establish categories; use only amounts supplied by the user.
8. Evaluation: what change would count as success?

## Default structure

```text
1. Program title
2. Rationale
   - Participants' problems and needs
   - Evidence (statistics, needs assessments, practice examples), with sources
   - Why our organization should deliver this program
3. Program purpose
4. Objectives
   - Outcomes: changes for participants (for example, reduced depressive symptoms)
   - Outputs: activity volume (for example, one session a week × 10 sessions; 150 cumulative attendances)
5. Participants and recruitment
6. Activities and schedule (table by session)
7. Staffing and partnerships
8. Budget (item / calculation / amount)
9. Evaluation plan (indicator / tool / timing / method)
10. Expected benefits
```

## Writing guidance

- **Make objectives measurable.** Instead of “improve self-esteem,” use wording such as “At least 80% of participants improve their self-esteem scale score from pre- to post-assessment.” Confirm the numerical threshold with the user; the example is not an agreed target.
- **Separate outcomes and outputs.** Activity counts are outputs; changes for participants are outcomes.
- **Show budget calculations.** Example only: instructor fee KRW 50,000 × 10 sessions = KRW 500,000. Use only user-supplied unit costs and currency in the actual plan; mark missing values [Needs verification].
- **Suggest evaluation tools by name only**, such as satisfaction surveys or pre/post scales. For a specific scale, add “Verify permission to use and source attribution.”
- Use concise, consistent formal English and bullet points for official documents. Follow the organization's preferred tone in project instructions.

## Closing checklist

Always append:

```text
▶ Items to check
- [Needs verification] items: …
- Numerical fields left blank rather than invented: …
- For grant applications: compare against required fields, word/character limits, and budget allocation rules in the application guidelines.
```

## Rules

- Never invent statistics, prior research, or local figures. Do not present unsupported figures as facts.
- Use pseudonyms for participant examples. Remove identifying details such as neighborhood, workplace, or a rare diagnosis.
- Before delivery, check template coverage, outcome/output distinctions, budget calculations, sources, and privacy.
- State clearly if you cannot complete a step.
