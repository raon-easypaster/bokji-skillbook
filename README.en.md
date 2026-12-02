# Social Welfare Skillbook

[한국어](README.md) | **English**

A collection of practical AI skills that help social workers spend less time on brainstorming and repetitive paperwork, using **the AI they already subscribe to** (Claude, ChatGPT, or Gemini).

These skills are instructions that teach an AI how to support your work. They were designed for importing into the free office application [IeumOffice](https://ieumoffice.com/), and can also be used in Claude and Claude Code.

The English edition covers the same six workflows as the Korean edition. It retains the original South Korean service context, including HWP/HWPX forms and KakaoTalk; it does not substitute another country's funding or reporting requirements.

## Included skills

| English command | Korean command | What it does |
|---|---|---|
| `/bokji-org-en` | `/bokji-org` | Create a **one-page organization profile** during initial setup |
| `/bokji-ideas-en` | `/bokji-ideas` | **Brainstorm program ideas**, compare options, and create a one-page concept |
| `/bokji-plan-en` | `/bokji-plan` | Draft a **program plan** through questions, from needs to evaluation |
| `/bokji-report-en` | `/bokji-report` | Draft a **results report** comparing plans with actual results, achievement rates, evaluation, and recommendations |
| `/bokji-promo-en` | `/bokji-promo` | Write **outreach messages and notices** for text, KakaoTalk, blogs, families, and posters |
| `/bokji-template-en` | `/bokji-template` | **Register your own template** from an organization's HWP/HWPX or Word form |

English skills live in `skills/bokji-*-en/`; the original Korean skills remain in `skills/bokji-*/` without the `-en` suffix. English skills use English by default unless you request another language. Use the explicit command to select the edition you want.

Every skill follows these principles:

- Never invent unknown figures or statistics; mark them **[Needs verification]**.
- Use **pseudonyms** and omit participants' real names, contact details, resident registration numbers or other national identifiers, and diagnoses.
- The AI drafts; the social worker makes decisions and takes responsibility.

## Getting started (IeumOffice, about 20 minutes)

The Korean interface labels below are included so you can find the controls. English descriptions explain their meaning; actual labels may vary by version.

1. **Install IeumOffice:** Download it from [ieumoffice.com](https://ieumoffice.com/).
2. **Connect an AI:** Follow the first-launch guide to connect your Claude or ChatGPT subscription. The Korean guide also describes connecting free Gemini if you do not have a subscription; check the options available in your version.
3. **Import the skillbook:** Open Settings → Skills (설정 → 스킬), select **[추가]** (“Add”) at the upper right, and paste this GitHub URL. Review the preview before installing:
   ```text
   https://github.com/raon-easypaster/bokji-skillbook
   ```
   This repository contains **12 skills: six Korean and six English**. For English, look for the six names ending in `-en` under My Skills (내 스킬). If both editions are installed, you can turn off the Korean ones to reduce overlap in automatic selection.
4. **Choose a work folder as your project:** In the AI panel, select a folder such as `Documents/Our organization`.
5. **Add your organization profile:** Enter `/bokji-org-en` and answer the questions. Paste the resulting summary into your project's **instructions**.
6. **Register your template:** Open a frequently used program plan form and follow `/bokji-template-en`.
7. **Try it:** Invoke `/bokji-plan-en` or your registered `/my-plan-en` and say, “Draft a digital literacy program plan for older adults.”

When a new edition is available, use Check for updates (업데이트 확인) in Settings → Skills.

## Using the skills elsewhere

Install only the language edition you need, or keep both and invoke the appropriate command explicitly.

| Environment | Method |
|---|---|
| Claude app | In Settings → Capabilities → Skills, upload each desired skill folder as a ZIP file |
| Claude Code | Copy the desired folders from `skills/` into `~/.claude/skills/` |
| Codex · Gemini CLI | Copy the desired folders from `skills/` into `~/.agents/skills/` |
| ChatGPT · Gemini web | The Korean guide uses a manual setup: paste the desired `SKILL.md` contents into the instructions for a custom GPT or Gem. Slash commands in this guide refer to skill-enabled environments; when pasting instructions manually, ask for the task in ordinary language |

IeumOffice's template registration workflow is specific to IeumOffice. In other environments, attach the template and ask the AI to fill its fields in order.

## Privacy

Content you send to an AI is transmitted to the provider you connect. Do not include participants' personal information, such as real names, national identifiers, contact details, or health information. Use pseudonyms and remove identifying details from case examples. Follow your organization's privacy rules first.

## License

MIT. You may adapt and share these skills. See [LICENSE](LICENSE).
