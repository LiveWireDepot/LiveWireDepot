# Signal Stack Teardown Engine

**What would a good demand gen consultant notice about this company before the first call?**

Give the engine a company's web address and a work email. It researches the company through Google Search and builds an interactive go-to-market teardown with its own link to share. Name a competitor and it researches that company too.

**[Run one on a company you know](https://teardown.signalstackadvisory.com)** · [How it works](#how-it-works) · [The harder engineering decisions](#the-harder-engineering-decisions) · [What it can't tell you](#what-it-cant-tell-you)

## What comes back

- **The research:** An executive snapshot, recent market and hiring signals and links to the sources Google returned.
- **The diagnosis:** A five-part scorecard drawn as a radar chart and three blind spots, each with a root cause and a timeline to fix it.
- **The people:** The likely buying committee. Each role gets a pain point, the proof that would convince them and the best channel to reach them.
- **The competitor:** Where they're weak and how to displace them.
- **The plan:** Three plays that coordinate email, phone, LinkedIn, events and direct mail. The first is a 21 to 28 day outbound sequence. One click writes the full copy for every touch.
- **The math:** A 90-day pipeline model with sliders for account volume, contract value and meeting rate.

## How it works

```mermaid
flowchart TD
    A[Company, optional competitor and work email] --> B{Valid work email?}
    B -->|No| X[Ask again]
    B -->|Yes| C[Save the lead]
    C --> N[Send an alert to n8n]
    C --> D{Teardown saved in the last 24 hours?}
    D -->|Yes| K[Interactive dashboard and shareable link]
    D -->|No| E{Under the visitor and sitewide limits?}
    E -->|No| Y[Ask them to come back tomorrow]
    E -->|Yes| F[Gemini researches with Google Search]
    F --> G[Parse the structured report and collect sources]
    G --> H[(Firestore)]
    H --> K
    K --> P[Visitor opens a play]
    P --> Q{Copy already written?}
    Q -->|Yes| K
    Q -->|No| R[Check limits, write it and save it]
    R --> K
```

| Layer | What it does | Built with |
| --- | --- | --- |
| Interface | Dashboard, charts, pipeline model, PDF export | JavaScript, Tailwind CSS and Chart.js on Netlify |
| Service | Lead capture, limits, caching, prompts, admin tools | Python and FastAPI in a container on Google Cloud Run |
| Research | Live search and structured analysis | Gemini on Vertex AI with Google Search |
| Memory | Reports, leads and usage counts | Firestore |
| Automation | Alerts for new leads, finished teardowns and report views | n8n webhooks |
| Monitoring | Email when a limit is hit or traffic jumps | Google Cloud Monitoring |

## The harder engineering decisions

**Letting strangers run a paid AI model.** Every new teardown costs money, so the cheap checks come first. The service validates the email, looks for a saved report and checks two daily limits before it calls Gemini. The counts are updated in Firestore transactions, so they hold when Google runs several copies of the service at once.

**Keeping it from becoming somebody's free chatbot.** When a visitor asks for the full copy of a play, the browser sends only the report's name and the play's number. The service looks up the play itself. Accepting the text from the browser would have let anyone send Gemini whatever they liked at my expense.

**Treating the AI's answer as untrusted.** The model reads the open web, and anything on the open web could end up in its answer. The page escapes that text and sanitizes the long-form copy before displaying it.

**Getting a dashboard out of a language model.** The prompt asks for a fixed structure, down to the number of plays and the roles on the buying committee. The service parses the response and the page turns it into charts, tables and tabs.

**Asking for the lead before spending the money.** Personal email domains are turned away and the lead is saved before the AI runs. If the research fails, the lead is still there. The visitor's IP address is stored only as a hash.

**One engine, two jobs.** A private admin mode adds custom context and links, report editing and a second format that turns the same research into a 90-day growth plan for a hiring team.

## What it can't tell you

The report is built from public information. It can misread a company, particularly a small one that doesn't say much online, so I'd check the sources before acting on it. The model assigns the scorecard numbers and they haven't been validated against outcomes. The pipeline model assumes half of meetings become qualified opportunities and a quarter of those close. I haven't yet measured whether a teardown leads to more meetings.

The source code is private. The tool is live and you're welcome to [try it](https://teardown.signalstackadvisory.com).
