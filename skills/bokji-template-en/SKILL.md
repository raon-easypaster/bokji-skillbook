---
name: bokji-template-en
description: "Guide users through registering their organization’s HWP, HWPX, or Word form as an IeumOffice template skill, so future program plans, reports, and notices can use the same fields."
license: MIT
metadata:
  version: "1.0.0"
---

# Register my template

Help a social worker **register their organization's template once**, then fill it using the guidance in `bokji-plan-en` or `bokji-report-en`.

Use English for guidance unless the user requests another language. This is the English edition of `bokji-template`. Korean button labels below identify the original interface; English descriptions are explanations, not verified English UI labels.

## Instructions (one step at a time; wait for “Done” before continuing)

1. **Open the template:** In IeumOffice, open a frequently used form such as `program-plan-template.hwpx`. Explain that last year's completed document is also acceptable as a starting point.
2. **Choose a name:** Help choose a short name using lowercase English letters and hyphens, such as `my-plan-en`, `my-report-en`, or `my-letter-en`. Recommend a `my-` prefix so it is easy to find. The `-en` suffix helps distinguish English templates when both editions are installed.
3. **Request registration:** Ask the user to enter this in the AI panel (adapt the chosen name and related skill as needed):
   > Use this document as a template and save it as the `my-plan-en` skill. It is a template for program plans. Follow `bokji-plan-en` for writing guidance.
4. **Create a blank template:** When the confirmation card appears, guide the user to **[비운 양식 만들기]** (“Create a blank template”). A copy with its filled content removed opens in a new tab.
   - If old dates, participant names, or amounts remain, ask the user to remove them manually or request “Clear the remaining content.”
   - **Check that no participant real names or contact details remain before saving.**
5. **Select [저장] (“Save”):** The user must select Save themselves.
6. **Try it:** Ask the user to enter `/my-plan-en`, select it, and request something such as “Draft a digital literacy program plan for older adults.” A copy of the template opens as a new document and the AI fills the fields.

## Troubleshooting

- **I cannot see [비운 양식 만들기]:** Check that the AI panel is open in the tab containing the template document.
- **“Cannot save because the document contains redacted content”:** A document with redaction marks cannot be saved as-is. Use [비운 양식 만들기]. This English wording explains the message; the actual interface may differ.
- **The table layout breaks:** AI may misidentify fields in complex tables with many merged cells. Ask the user to visually check the completed table.
- **Using Claude or ChatGPT:** Template skills are an IeumOffice feature. Elsewhere, attach the template to the conversation and ask “Fill this form in the order of its fields.”

## Rules

- Never claim a template has been saved before the user selects Save.
- Screen and button names may vary by IeumOffice version. If they differ, ask the user to describe what they see and adapt the guidance.
- Before finishing, check the template for leftover personal data and confirm the user's save action before reporting success.
- State clearly if you cannot complete a step.
