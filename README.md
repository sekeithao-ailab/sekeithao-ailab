# Sekeitha Osborne

AI operations and automation projects: AI agents that do real work, the workflows around them, and the checks that keep a person in control.

## Projects

### AI agents and automation

**[Content Engine](https://github.com/sekeithao-ailab/content-engine)**
A multi-agent content system on Claude Code that I run weekly. Five research agents work in parallel across X, Instagram, TikTok, YouTube and the web, a curator tracks which formats are working, and the output is validated by code before I see it. I pick the topic; a script writer produces the beat sheet; four writers turn the finished episode into 54 drafts. Brand rules are enforced by a hook, not by memory, and every paid run asks first.
`Claude Code` `Multi-agent` `Python` `Bash` `Apify` `YouTube Data API`

**[HeyJordy CX Engine](https://github.com/sekeithao-ailab/JordyCX_Engine)**
A multi-tenant customer support platform. An AI agent replies to customer conversations using the conversation history, and a workflow builder automates the routine steps with five trigger types. Includes outbound webhooks with signing secrets and a delivery log, channel setup, analytics with CSV export, Stripe subscriptions and role-based admin.
`TypeScript` `React` `Express` `PostgreSQL` `OpenAI API` `Stripe`

**[ARDRA](https://github.com/sekeithao-ailab/ARDRA-Pre-attrition-reduction)**
A pre-onboarding diagnostic that scores a student's reading comprehension, fluency and digital skills, then places them in a support cohort automatically. An LLM scores written answers against a rubric, a deterministic rules engine makes the placement so every decision can be explained, and low-confidence results go to a human review queue.
`TypeScript` `React` `Express` `PostgreSQL` `Gemini API` `Zoom API`

**[Your Chat World](https://github.com/sekeithao-ailab/AdGPTFree)**
An ad-supported AI chat app. Free access to paid models, with a sponsored message shown while each response generates. Includes weighted ad rotation, a daily usage limit enforced before the model is called, saved history with search, and a usage dashboard.
`TypeScript` `React` `Express` `PostgreSQL` `OpenAI API`

### AI skills

**[Website Check](https://github.com/sekeithao-ailab/website-check)**
A Claude skill that audits a business website the way a conversion specialist would, then builds the fixes. Python scripts run the measurable checks (search, AI search, agent usability, accessibility basics), a written 16-point rubric scores conversion, and the skill produces three ready-to-test experiments, an `llms.txt` with Markdown page twins, and a client report. Its rules forbid invented proof and put the owner's constraints above the audit.
`Claude skill` `Python` `Accessibility` `AI search`

**[AI QA Support Scorer](https://github.com/sekeithao-ailab/ai-qa-support-scorer)**
A Claude skill that scores every closed support conversation against a seven-criterion weighted rubric and writes a rationale for each rating. One essential criterion, SOP accuracy, zeroes the score when guidance contradicts the approved procedure. Runs read-only, redacts personal information, tracks promises that fall due after a conversation closes, and outputs a nightly CSV and summary for coaching.
`Claude skill` `LLM evaluation` `Rubric design`

**[Support SOP / KB Article Writer](https://github.com/sekeithao-ailab/support-kb-article-writer)**
A Claude skill that turns a support ticket, chat, meeting notes or video walkthrough into one searchable Q&A-style SOP or help article. It strips personal information before drafting, writes the title as the question people search for, and refuses to invent a procedure or an escalation path that the team has not confirmed.
`Claude skill` `Prompt design` `Knowledge management`

### Tools

**[Medication Lookup](https://github.com/sekeithao-ailab/MedicationLookup)**
A plain-language, mobile-first medication lookup tool built from a product brief for a community health clinic. Search by generic or brand name, with an admin page for managing the data and accessibility built in from the start.
`TypeScript` `React` `Express` `PostgreSQL`

**[Retro Threads Vinyl](https://github.com/sekeithao-ailab/RetroThreadsVinyl)**
A responsive t-shirt storefront with a cart and checkout. [Live demo](https://retro-threads-vinyl-sekeithaosborne.replit.app).
`HTML` `CSS` `JavaScript`
