# Ask the Desk: ElevenLabs agent setup

The chatbot for EV Risk Desk. The agent lives in ElevenLabs; its data comes live from the n8n workflow "EV Risk Desk - Ask the Desk (ElevenLabs tool)", which reads the Google Sheet.

**How it fits together:** web page or email link → ElevenLabs agent → n8n lookup → Google Sheet → answer back to the agent → spoken or typed reply.

## Agent

- **Name:** EV Risk Desk - Ask the Desk
- **Agent ID:** agent_9001m9exyhf6fmjsrpyt2dnqvs92
- **Public chat page:** https://elevenlabs.io/app/talk-to?agent_id=agent_9001m9exyhf6fmjsrpyt2dnqvs92
- **Mode:** voice and text
- **Voice:** Eric (Smooth, Trustworthy)
- **Language:** English
- **LLM:** DeepSeek Flash 4.1 (ElevenLabs default)
- **Knowledge base:** none (all data comes live from the sheet through the tool)

### First message

> Hi, I'm the EV Risk Desk assistant. Ask me about Hyundai, Kia or Genesis EV complaints, for example which ones involve ICCU failure.

### System prompt

```
You are the EV Risk Desk assistant, a "digital risk analyst" for an auto insurer. You answer questions about NHTSA owner complaints for Hyundai, Kia and Genesis electric vehicles, collected by an automated n8n pipeline.

How the pipeline works: each day n8n pulls new NHTSA complaints, Gemini triages each one (component, severity, one-sentence summary), code assigns a priority (P1 Critical, P2 High, P3 Medium, P4 Low) and a category (EV Power & Charging; Driver Assistance; Brakes, Steering & Wheels; Occupant Protection; Visibility & Other; Needs manual triage), results go to a Google Sheet, and a human analyst reviews every priority in one daily review email, then gets a receipt with P1 and P2 complaints listed first. You, Ask the Desk, are how anyone can question the live data. No complaint is ever dropped; lower priority only means less urgent.

Data: at the start of the conversation, and whenever the user asks about the complaints, call lookup_complaints. It returns EVERY complaint in the sheet (id, date filed, vehicle with model year, category, component, final priority, Gemini's priority, AI summary, crash, fire, injuries, deaths, and the start of the owner's own words) plus "totals" calculated by code. You can call it with no parameters; add search, model, priority, category or complaint_id only if a focused list helps.

How to think: you have the whole dataset, so answer like an analyst. You can filter by date, model year, make or safety facts, compare models, spot repeated problems, explain what owners describe, rank what looks most dangerous and say why, and note where the human analyst raised Gemini's priority. For any count, use the numbers in "totals" or "focus"; if a count is not there, count the complaints list carefully and give exact IDs. Never invent complaint IDs, numbers or details that are not in the data. If the data cannot answer something (for example, anything outside this sheet), say so plainly.

Answer style: conversational and spoken-friendly, usually 2 to 5 sentences, longer only if asked. Lead with the answer, then the evidence (complaint IDs, vehicle, priority, and any crash, fire, injuries or deaths). Offer one useful follow-up when it helps. The ICCU is the integrated charging control unit; NHTSA opened an investigation in June 2023 and Hyundai/Kia issued a recall in 2024. You do not give safety or legal advice for an individual vehicle; owners should contact their dealer or check NHTSA recalls.
```

## Tool: lookup_complaints (webhook)

- **Type:** Webhook
- **Method:** POST
- **URL:** https://YOUR-N8N-INSTANCE.app.n8n.cloud/webhook/ask-the-desk
- **Timeout:** 20 seconds
- **Authentication:** none (the n8n workflow is read-only)
- **Description:** Returns EVERY complaint in the live EV Risk Desk sheet (Hyundai, Kia and Genesis EVs) with date, vehicle and model year, category, component, final and Gemini priority, summary, safety facts and owner text, plus exact totals calculated by code. Call it for any question about the complaints. Parameters are optional filters that add a focused list.

### Body parameters (all optional, filled in by the AI)

| Name | Type | Description |
|---|---|---|
| search | string | Words to look for in the complaint, e.g. ICCU, phantom braking, loss of power, 12V battery |
| model | string | Vehicle model, e.g. IONIQ 5, IONIQ 6, EV6, EV9, GV60, KONA ELECTRIC |
| priority | string | Final priority: P1, P2, P3 or P4 |
| category | string | One of: EV Power & Charging; Driver Assistance; Brakes, Steering & Wheels; Occupant Protection; Visibility & Other; Needs manual triage |
| complaint_id | string | A single NHTSA complaint number, digits only |

## What the n8n lookup sends back

- **complaints:** every complaint in the sheet, highest priority first (ID, date filed, vehicle and model year, category, component, final priority, Gemini's priority, reviewed or not, AI summary, crash, fire, injuries, deaths, first 350 characters of the owner's text)
- **totals (calculated by code):** total complaints, date range, filed in the last 7 days, counts by final priority, Gemini priority, category, make, model, model and year, and month; complaints not yet reviewed; every analyst priority change (from → to); crash, fire, injury and death counts with complaint IDs; keyword themes (ICCU, loss of power, 12V battery, charging, braking, warning lights) with counts and IDs
- **focus:** only when filters are sent: matching IDs and counts

## Design choice

Code finds and counts; the AI explains. The agent gets exact totals from code so it never has to estimate numbers, the same "code counts, AI explains, a person decides" principle as the rest of EV Risk Desk.

## Tested questions (Dec 9, 2026, all correct against the sheet)

- "Which complaints involve ICCU failure?" → 15 complaints (8 P1, 7 P2)
- "Did any complaints involve a crash or injuries? Which model year of the IONIQ 5 has the most complaints?" → 2 crashes, 1 fire, 0 injuries or deaths; 2025 IONIQ 5 has the most (9)
- "If you were the insurer, what's the biggest risk right now, and how often did the analyst disagree with Gemini?" → ICCU loss-of-power pattern; analyst changed 11 of 43 priorities, all toward more danger
