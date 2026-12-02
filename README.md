# Samira Penteado

**Growth leader who builds with AI.** 15+ years in growth, product and go-to-market in Brazil and Portugal. I design AI workflows and agents that do real marketing and operations work, and I judge them by business results, not by demos.

Head of Marketing & Growth at GGPoker Brazil · Head of Marketing, Growth & Product at Frota 162 (B2B SaaS) · Head of Marketing at Ubirider (Porto) · Product Marketing at Deca and Faber-Castell · Founder of Growth S.A.

[LinkedIn](https://www.linkedin.com/in/samira-penteado) · [sami.penteado@gmail.com](mailto:sami.penteado@gmail.com)

---

## How I build with AI

- **Human in the loop, on purpose.** The model suggests, a person decides, and every disagreement becomes a rule that improves the next run.
- **Structured outputs over free text.** Scores, classifications and JSON schemas, so what the model returns can plug straight into the next step of a workflow.
- **Automation is measured in people's time.** Automation doesn't create results by itself. It frees people to work on the decisions that do.

---

## AI projects

| # | Project | What it shows | Status |
|---|---|---|---|
| 1 | [Growth Agent OS](#1-growth-agent-os) | AI agents for local businesses, product prioritization, end-to-end build | First module built |
| 2 | [AI job-matching system with a human feedback loop](#2-ai-job-matching-system-with-a-human-feedback-loop) | LLM scoring, learning from human overrides | MVP 1 running |
| 3 | [AI content automation pipeline](#3-ai-content-automation-pipeline) | Source curation, relevance scoring, script drafting | In progress |
| 4 | [ATS resume generator bot](#4-ats-resume-generator-bot) | LLM document generation delivered through Telegram | Built |
| 5 | [AI brand kit pipeline for local businesses](#5-ai-brand-kit-pipeline-for-local-businesses) | Generation on top of a JSON component catalog | Built |
| 6 | [Automated blog generation](#6-automated-blog-generation) | Content product, SEO drafts | Built |
| 7 | [AI in marketing operations at GGPoker](#7-ai-in-marketing-operations-at-ggpoker) | AI in production inside a 15-person marketing team | Used in production |

---

## 1. Growth Agent OS

**What it is.** A platform with AI agents for marketing, customer service and sales for small local businesses. It turns the acquisition and customer service blocks of my consulting methodology into a product.

**Product decision.** I started with Google Business Profile, because it is the fastest way for a local business to generate demand.

**What I built.** The first module, end to end:
- A guided wizard that collects the business information
- A profile-readiness score
- AI content generation orchestrated in n8n
- A Supabase database with row-level security (RLS)
- Separate dashboards for the client view and for operations

**Stack:** n8n (self-hosted) · LLMs · Supabase · webhooks

---

## 2. AI job-matching system with a human feedback loop

**Status:** MVP 1, built and running on self-hosted n8n

**Problem.** Job search is a high-volume, low-signal funnel. Reading every posting manually doesn't scale, and keyword filters miss context.

**What I built.**
- **Discovery:** collects job postings automatically (LinkedIn guest jobs API).
- **Scoring:** an LLM (via OpenRouter) scores each posting's fit against a structured profile.
- **Classification and alerts:** results are stored in Google Sheets and pushed to Telegram.
- **Learning loop:** when I override a rejected job, I add a justification. The system turns it into a general fit rule, so the next scoring round gets better.

**Product decisions.**
- Human in the loop on purpose: every disagreement becomes material for the rules.
- Sheets and Telegram instead of a custom UI, so the MVP ran with zero front-end work.

**Stack:** n8n · OpenRouter · Google Sheets · Telegram · webhooks

---

## 3. AI content automation pipeline

**Status:** in progress, built for my own content on AI, marketing and startups

**What it does.**
- Collects sources automatically with n8n
- Uses Claude to score each item's relevance and organize a content backlog
- Drafts hooks and scripts for the selected topics

**Design decision.** Nothing is published without human review. The AI does the research and the first draft; the voice and the final call stay with me.

**Stack:** n8n · Claude · Google Sheets

---

## 4. ATS resume generator bot

**What it does.** A Telegram bot that generates personalized, ATS-optimized resumes.

**Stack:** Telegram · OpenRouter · PDFShift · n8n

---

## 5. AI brand kit pipeline for local businesses

**What it does.** Generates a logo, a one-page website and a digital business card for a local business through an AI pipeline built on a component catalog defined in JSON. A companion brandbook wizard uses a versioned JSON schema and n8n automation.

**Stack:** n8n · LLMs · JSON schemas

---

## 6. Automated blog generation

**What it does.** An automated blog generation product with source curation and SEO-oriented drafts, in the style of tools like Automarticles.

**Stack:** n8n · LLMs

---

## 7. AI in marketing operations at GGPoker

**Role:** Head of Marketing & Growth · 02/2025 to 04/2026 · team of 15, including 5 managers

**What I did.**
- Used LLMs to generate and evaluate offer variations, and generative AI for multichannel content.
- Prioritized tests with ICE.
- Built competitor monitoring with n8n and AI.
- Used AI for paid media and CRM insights.
- Replaced one-off CRM campaigns with automated flows.

**Results.** Automated CRM removed the need for a new hire, and AI in copy and design avoided further hires during my tenure.

---

## Growth case studies

### Self-onboarding MVP for a B2B SaaS (Frota 162)

**Role:** Head of Marketing, Growth & Product · 05/2022 to 08/2024 · B2B logistics SaaS

**Context.** Joined at 4 people and about R$20k in monthly revenue. Activating a customer depended on assisted onboarding, and sales cycles could take up to 6 months.

**What I did.**
- Built a self-onboarding MVP myself in **Bubble.io**, so we could test the hypothesis without waiting for the engineering roadmap.
- Unified Google, RD Station, ExactSales and Pipedrive into a single lead base with **Make and Zapier**.
- Built inbound (Google Ads, SEO, email) and a Marketing and CS team of up to 9 people.

**Results.**
- **Onboarding time down 80%** and **CAC nearly halved** with the self-onboarding MVP
- **Sales cycle from 6 months to 60 days** in the first 4 months (including a 30-day trial)
- Inbound brought in **70% of leads** three months after the campaigns started, with **ROAS 12** on Google Ads
- **Churn below 2%**
- MRR from **about R$20k to R$400k**, company from **4 to 40 people**

**Learning.** A no-code MVP is a product decision, not a shortcut. It let us validate the flow with real customers first, and only then ask engineering for scarce time.

### Attribution at scale (GGPoker)

- Signups with no tracked origin from **70% to 16%**, with GA4 events and dashboards
- **+99% signups in 12 months** (8,553 to 17,036)
- Meta Ads scaled from **US$32k to US$129k per month** (about US$881k in 12 months), with **CAC per depositor 33% lower in the first months**
- Referral program with **CPA around US$5**

### Mobility app launch (Ubirider / Pick, Porto)

**Role:** Head of Marketing · 04/2019 to 12/2019

Go-to-market for the Pick app launch up to the **first 1,000 users**, with SEO and ASO as organic levers and the company's first CAC calculation.

---

## Toolbox

**AI:** Claude, GPT, OpenRouter, Ollama, Codex, MCP · prompt design for scoring, classification and structured generation
**Automation & build:** n8n (self-hosted), Make, Zapier, webhooks, API integrations, Supabase, Bubble.io
**Data & product:** GA4, Hotjar, Tableau, Notion, Jira, A/B testing, SQL (basic), Python (basic)
**Growth & CRM:** Meta Ads, Google Ads, LinkedIn Ads, SEO, ASO, HubSpot, Salesforce, GoHighLevel, RD Station, Pipedrive

## Education

- MBA in Software Engineering, USP (in progress, expected Feb 2028)
- MSc in Innovation and Technological Entrepreneurship, FEUP, University of Porto
- Co-author of *Mulheres no Marketing Vol. 2* · Mentor on ADPList (1,000+ certified minutes)

EU citizen, authorized to work in the EU and Brazil · Based in São Paulo (GMT-3)

## Contact

[LinkedIn](https://www.linkedin.com/in/samira-penteado) · [sami.penteado@gmail.com](mailto:sami.penteado@gmail.com)
