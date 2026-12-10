# AI use log

How AI tools were used to build EV Risk Desk and inside it, and how each output was checked.

## AI inside the product

| Tool | Purpose | Output used | How it was checked |
|---|---|---|---|
| Google Gemini (Flash-Lite, temperature 0) | Reads each NHTSA complaint and returns the component, severity and a one-line summary | Component, severity and summary are logged to the sheet. Code turns them into a priority and category. | Compared with the owner's own NHTSA component label: 33 of 43 exact matches (77%), 38 of 43 at the category level (88%). A human analyst reviews every priority: 32 of 43 were kept and 11 were raised. |
| ElevenLabs agent ("Ask the Desk") | Answers plain-English questions about the complaint data by voice or chat | Spoken and written answers for users | Every count comes from code in the n8n lookup workflow, not from the AI. Live test answers (ICCU count, crash and fire cases, IONIQ 5 by model year) were checked against the sheet. |

## AI used to build the project

| Tool | Purpose | Output used | How it was checked |
|---|---|---|---|
| Claude | Planning, n8n workflow design and edits (through the n8n connector), JavaScript code nodes, email wording, agent prompt, slides, README | Workflow logic, code nodes, prompts and written materials | Each workflow change was test-run in n8n and the results checked in the sheet and inbox. Counts in the slides were checked against the sheet. |
| n8n AI builder | Scaffolding the Ask the Desk lookup workflow | Workflow structure | Test-run with real questions from the ElevenLabs agent |

## Lessons learned

- **AI is unreliable at counting.** An early weekly digest asked Gemini to summarize trends. It miscounted complaints, cited the wrong complaint, called a single complaint a "pattern" and invented complaint IDs. The fix was to have code compute every count and list of IDs and have the AI only explain them. The same rule was applied to the chatbot.
- **A human still matters.** Every priority change the analyst made raised the priority. Gemini tended to under-rate risk, especially on loss-of-power (ICCU) complaints.
- **Free tiers have limits.** Gemini's free tier has a per-minute rate limit, so the triage workflow can't be run back-to-back.
