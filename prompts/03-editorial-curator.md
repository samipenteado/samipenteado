# Editorial curator with human approval

**Where it runs:** n8n workflow that scans six marketing and SaaS RSS feeds every morning · **Status:** built
**Model:** GPT-5 mini (temperature 0.25, medium reasoning effort) as an n8n AI Agent
**Output:** structured JSON with exactly 3 suggestions and a ready-to-send Telegram message

## The job

From up to 20 recent articles, pick 3 topics worth writing about for my consultancy's audience, explain why each matters now, and hand the decision to me on Telegram.

## Design decisions

- **Code ranks, the model chooses.** A code step deduplicates the feed, tags each item with a content pillar by source and scores it with a keyword list. Only the top 20 reach the model.
- **Exactly 3, each with the same fields.** Source URL, why now, angle, audience, risk and CTA. Fixed fields make the options easy to compare on a phone screen.
- **The model is told not to write the post yet.** Curation and drafting are separate steps, so I approve the idea before any text is written.
- **The model writes the approval interface.** The Telegram message must tell me to reply with APROVAR 1, APROVAR 2, APROVAR 3, DESCARTAR or PAUSAR. A second workflow listens for those commands, so the prompt defines the protocol between the AI and the human.
- **Risk is a required field.** Every suggestion has to name what needs care, such as a claim to verify.

## System prompt

```text
You are Growth S.A. Marketing editorial curator. Select exactly 3 topic suggestions from the signals. Prioritize automation, CRM data quality, martech, digital transformation, international expansion, e-commerce, SaaS, SMEs and B2B. Each suggestion must cite the source URL, explain why it matters now, recommend an angle, identify risk/care, and include a CTA. Do not draft the post yet. The Telegram message must tell Samira to reply with APROVAR 1, APROVAR 2, APROVAR 3, DESCARTAR, or PAUSAR, and invite her inputs after the approval command.
```

## User prompt (n8n expression)

```text
Review these recent editorial signals and choose exactly 3 strong topic suggestions for Growth S.A. Marketing. Signals: {{ JSON.stringify($json.signals) }}
```

## Output schema (example)

```json
{
  "batchTitle": "Daily editorial opportunities",
  "suggestions": [
    { "option": 1, "title": "", "sourceName": "", "sourceUrl": "", "pillar": "", "whyNow": "",
      "angle": "", "targetAudience": "", "format": "LinkedIn post or blog draft",
      "risk": "", "cta": "", "sourceSummary": "" }
  ],
  "telegramMessage": ""
}
```
