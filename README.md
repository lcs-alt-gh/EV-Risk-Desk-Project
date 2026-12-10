# EV Risk Desk

**An automated "digital risk analyst" for EV safety complaints. AI triages, a person decides, and anyone can ask the desk.**

EV Risk Desk is an n8n automation that runs every day. It pulls new owner complaints about Hyundai, Kia and Genesis electric vehicles from the NHTSA (National Highway Traffic Safety Administration) Complaints API, uses Google Gemini to triage each one, logs the results to Google Sheets, and sends one email form where a human analyst reviews every priority. **Ask the Desk**, a voice and chat agent built with ElevenLabs, answers plain-English questions about the live data.

Built as the final MVP project for BUS/FIN 241A *Machine Learning and Data Analysis for Business and Finance* at Brandeis University (Fall 2026).

> **Slides:** [EV Risk Desk pitch](https://docs.google.com/presentation/d/1bWhGJhvS1UlB0M28XBCTqu6Gr7jwhMFj/view) · **Live data:** [Google Sheet](https://docs.google.com/spreadsheets/d/1UR9_tk7MiURWNLvceZwqkqAlPzMBFNIDmDU9NXsyeIw/edit) · **Screenshots:** [docs/screenshots](docs/screenshots)
> · **Live data:** [Google Sheet](https://docs.google.com/spreadsheets/d/1UR9_tk7MiURWNLvceZwqkqAlPzMBFNIDmDU9NXsyeIw/edit) · 

---

## The problem

An auto insurer that covers EVs needs to know about safety problems early, before they show up as claims. NHTSA publishes every owner complaint, but reading them one by one is slow, and the serious ones (loss of power at highway speed, fires) are easy to miss in the volume.

## What it does

1. **Fetch.** Each day the workflow checks NHTSA for new complaints on 31 EV model-years (see [Scope](#scope)). Only complaints it hasn't seen before go forward. VINs are dropped.
2. **Triage with AI.** Gemini reads each complaint and returns the affected component, a severity call and a one-line summary.
3. **Prioritize with code.** Code (not the AI) turns Gemini's output into a priority (P1 Critical, P2 High, P3 Medium, P4 Low) and a complaint category based on NHTSA's own component labels.
4. **Log.** Every complaint is written to a Google Sheet with Gemini's suggestion, the category and the safety facts (crash, fire, injuries, deaths).
5. **Human review.** One daily email links to a review form. Every complaint appears with its summary, safety facts and a dropdown pre-filled with Gemini's priority. The analyst confirms or changes each one.
6. **Receipt.** After the review is submitted, a receipt email lists P1 and P2 complaints first and highlights every priority the analyst changed.
7. **Ask the Desk.** An ElevenLabs voice/chat agent calls an n8n webhook that returns the full dataset plus totals computed in code, then explains the answer. Sample questions:
   - "If you were the insurer, what's the biggest risk right now?"
   - "Did any complaints involve a crash or injuries?"
   - "Which IONIQ 5 model year has the most complaints?"
   - "How often did the analyst disagree with Gemini?"

## Design principles

- **No complaint is ever left out.** A lower priority doesn't mean dropped. If the AI fails on a complaint, it goes to *Needs manual triage* as P2 and is listed first.
- **A person reviews every priority.** Gemini suggests; the analyst decides.
- **Code counts, AI explains.** In testing, Gemini miscounted, cited the wrong complaint and invented IDs when asked to summarize. So every count and total comes from code, and the AI only explains them.
- **Categories come from the data**, not from guesses about how an insurer's teams are organized.
- **Few emails.** One daily review email and one receipt.
- **Triage only.** The tool doesn't track how complaints are resolved.

## Results

Tested on 43 real complaints:

| Measure | Result |
|---|---|
| Gemini component matched the owner's own NHTSA label | 33 of 43 (77%) |
| Matched at the category level | 38 of 43 (88%) |
| Complaints skipped | 0 |
| Gemini's priority kept by the analyst | 32 of 43 (74%) |
| Priorities changed by the analyst | 11, all toward *more* serious |
| Time for the automated part of a live run | ~32 seconds |
| Manual vs. automated triage time | [fill in from Step 9] |

**Live proof (Dec 9, 2026):** two new ICCU (Integrated Charging Control Unit) failures filed on Dec 7 were picked up automatically, rated P1 and confirmed by the analyst. ICCU failures, which can cause sudden loss of power, show up in 15 of the 43 complaints and were the subject of an NHTSA investigation (2023) and a recall (2024).

**Takeaway:** the AI handles the volume, and the human catches the risks it under-rates. Every change the analyst made raised the priority, which is the case for keeping a person in the loop.

## Architecture

```
NHTSA Complaints API
        │  (daily schedule)
        ▼
n8n Workflow 1: Triage ──► Gemini (component, severity, summary)
        │                        │
        │◄── code: priority P1–P4 + category
        ▼
Google Sheet ("Complaints" tab) ◄──── analyst decisions saved
        │                                   ▲
        ├──► Daily review email + form ─────┘──► Review receipt email
        │
        ▼
n8n Workflow 3: Ask the Desk webhook (read-only) ◄── ElevenLabs voice/chat agent ◄── user
```

### Where the AI prediction happens

| Step | Who does it |
|---|---|
| Read complaint, identify component, judge severity, summarize | **Gemini** (AI) |
| Assign priority and category, count and total everything | **Code** |
| Final priority | **Human analyst** |
| Answer questions in plain English | **ElevenLabs agent** (AI), using totals from code |

## Tech stack

All free tiers ($0 to run):

| Tool | Role |
|---|---|
| [n8n Cloud](https://n8n.io) | Workflow automation (scheduling, API calls, forms, webhooks) |
| [NHTSA Complaints API](https://www.nhtsa.gov/nhtsa-datasets-and-apis) | Data source (`complaintsByVehicle`, no API key needed) |
| Google Gemini (Flash-Lite, temperature 0) | Complaint triage |
| Google Sheets | Data store |
| Gmail | Review email, form link and receipt |
| [ElevenLabs Agents](https://elevenlabs.io) | Ask the Desk voice/chat agent |
| JavaScript (n8n Code nodes) | Priority rules, categories, totals |

## Scope

31 model-year combinations:

| Make | Models |
|---|---|
| Hyundai | IONIQ 5 (2022–2026), IONIQ 5 N (2025), IONIQ 6 (2023–2025), IONIQ 9 (2026), KONA ELECTRIC (2022–2025) |
| Kia | EV6 (2022–2025), EV9 (2024–2026), NIRO ELECTRIC (2022), NIRO EV (2023–2025) |
| Genesis | GV60 (2023–2025), ELECTRIFIED G80 (2023–2024), ELECTRIFIED GV70 (2023) |

Excluded: NEXO (hydrogen), gas KONA, GV70 2024+.

### Priority levels

| Priority | Meaning |
|---|---|
| P1 Critical | Immediate safety risk (e.g. loss of power while driving, fire, crash) |
| P2 High | Serious issue, or anything the AI couldn't triage (*Needs manual triage*) |
| P3 Medium | Notable defect, lower immediate risk |
| P4 Low | Minor or cosmetic |

### Categories

EV Power & Charging · Driver Assistance · Brakes, Steering & Wheels · Occupant Protection · Visibility & Other · Needs manual triage

## Repository contents

```
├── README.md
├── workflows/
│   ├── ev-risk-desk-triage.json        # Workflow 1: fetch, triage, log, review, receipt
│   └── ev-risk-desk-ask-the-desk.json  # Workflow 3: webhook lookup for the agent
├── agent/
│   └── ask-the-desk-agent-setup.md     # ElevenLabs agent prompt + tool setup
├── demo/
│   └── index.html                      # Ask the Desk demo page (open in a browser)
├── docs/
│   ├── screenshots/                    # Review email, form, receipt, sheet, chatbot
│   └── ai-use-log.md
└── LICENSE
```

## How to run it yourself

1. **Create accounts** (free): n8n Cloud, Google (Sheets + Gmail), Google AI Studio for a Gemini API key, and ElevenLabs.
2. **Make the sheet.** Create a Google Sheet with a tab named `Complaints`. Use the column headers from the [live sheet](https://docs.google.com/spreadsheets/d/1UR9_tk7MiURWNLvceZwqkqAlPzMBFNIDmDU9NXsyeIw/edit) (File → Make a copy is the quickest way).
3. **Import the workflows.** In n8n, choose *Import from file* for each JSON in `workflows/`.
4. **Connect credentials** in n8n: Google Sheets, Gmail and Gemini.
5. **Replace placeholders** in the workflows: `REVIEWER_EMAIL@example.com` (where review emails go), the Google Sheet URL (point it to your own sheet), and the ElevenLabs `agent_id` in the email links.
6. **Publish Workflow 3** and copy its production webhook URL.
7. **Create the ElevenLabs agent.** Follow `agent/ask-the-desk-agent-setup.md`: paste in the system prompt and add a webhook tool named `lookup_complaints` that sends a POST request to your webhook URL.
8. **Run Workflow 1 once by hand** to fill the sheet, then turn on its daily schedule.

> **Note:** Gemini's free tier has a per-minute rate limit. Don't run the triage workflow back-to-back.

## Limitations

- Owner complaints are self-reported and unverified. They're an early signal, not proof of a defect.
- Tested on 43 complaints, a small sample.
- Gemini's priority isn't calibrated against real claims data.
- The free tiers (n8n trial, Gemini, ElevenLabs) cap volume.

## Future work

- Replay the 2023 ICCU complaints to see how early the desk would have flagged the pattern before the recall
- A spoken daily audio brief from ElevenLabs
- A Looker Studio dashboard
- Comparing Gemini with other models on the same complaints
- Retrieval (RAG) over full complaint text and recall notices
- Optional escalation alerts and a weekly digest for larger teams

## AI use

AI tools were used to build this project as well as inside it. See [`docs/ai-use-log.md`](docs/ai-use-log.md) for which tool was used for what, what output was kept, and how it was checked.

## Author

Built by **Laura Solarz** and **Sriya Maroju**, MSBA candidates at Brandeis International Business School.

Laura Solarz: [LinkedIn](link) · [Portfolio](link)

## License

MIT. NHTSA complaint data is public U.S. government data.
