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

## Prompt engineering

Six production prompts, documented with the prompt as it runs, the output contract and the design decisions, across Claude, GPT, Gemini and Llama. **[See the prompt portfolio](prompts/README.md)**

Techniques used: structured outputs with JSON Schema, closed label sets, grounding and anti-hallucination rules, bilingual few-shot examples, model fallback, temperature by task, and human approval gates.

---

## AI projects

| # | Project | What it shows | Status |
|---|---|---|---|
| 1 | [Growth Agent OS](#1-growth-agent-os) | AI agents for local businesses, product prioritization, end-to-end build | First modules running |
| 2 | [Lead Leak Audit and AI prospecting](#2-lead-leak-audit-and-ai-prospecting) | AI-written audits, automated outbound with a human preview | Running |
| 3 | [AI job-matching system with a human feedback loop](#3-ai-job-matching-system-with-a-human-feedback-loop) | LLM scoring, Telegram decision center, learning from human overrides | Running |
| 4 | [AI editorial pipeline with Telegram approvals](#4-ai-editorial-pipeline-with-telegram-approvals) | Source curation, AI topic selection, human approval gates | In progress |
| 5 | [ATS resume generator bot](#5-ats-resume-generator-bot) | LLM document generation delivered through Telegram | Running |
| 6 | [AI brand kit pipeline for local businesses](#6-ai-brand-kit-pipeline-for-local-businesses) | Generation on top of a JSON component catalog | Built |
| 7 | [AI in marketing operations at GGPoker](#7-ai-in-marketing-operations-at-ggpoker) | AI in production inside a 15-person marketing team | Used in production |
| 8 | [Websites built with Claude Code](#8-websites-built-with-claude-code) | Production sites shipped with an AI coding agent | Live |
| 9 | [Telegram bots and operational automations](#9-telegram-bots-and-operational-automations) | Open Finance bank sync, bots with buttons, monitoring, alerts | Running |
| 10 | [Product specs and prototypes](#10-product-specs-and-prototypes) | Travel agency app, NomadStack, marketing team planner, apps and sites built with Lovable | Specs and prototypes |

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

**Modules running as n8n APIs:**
- **GBP Builder:** generates the Google Business Profile kit and saves it to Supabase through a secure RPC
- **Blog Automation:** stores briefing, sources and curation, and generates a structured SEO draft
- **Dashboard Snapshot:** returns real data on clients, setups, posts and events to the dashboard

**Stack:** n8n (self-hosted) · LLMs · Supabase · webhooks

---

## 2. Lead Leak Audit and AI prospecting

**Lead Leak Audit.** A free audit offered on [growth-sa.com](https://www.growth-sa.com). When a business requests it, an n8n workflow checks its Google profile, its competitors and its website, writes the report with Gemini, saves it to Supabase and emails it to the client.

**Automated prospecting on top of the audit.**
- Every Monday, finds new pool service companies in three Florida cities through the Google Places API and adds them to a queue.
- Every business day, finds the contact email and the ad pixels on each company's website, runs the Lead Leak Audit and writes a personalized email.
- Runs in preview mode: emails go to me first, so nothing reaches a prospect without review.

A second flow for B2B prospecting in Brazil finds decision makers in Apollo, writes a personalized email with AI, sends within a daily limit, logs to the CRM and sends a single follow-up that stops if the person replies.

**Stack:** n8n · Gemini · OpenRouter · Google Places API · Apollo · Supabase · Gmail

---

## 3. AI job-matching system with a human feedback loop

**Status:** running on self-hosted n8n, with more than 20 workflows

**Problem.** Job search is a high-volume, low-signal funnel. Reading every posting manually doesn't scale, and keyword filters miss context.

**What I built.**
- **Discovery:** collects postings from LinkedIn and job boards such as We Work Remotely, Remotive, Hiring Cafe, Arbeitnow, NoDesk, Jobicy, The Muse and Working Nomads, with deduplication.
- **Classification and scoring:** classifies each posting by application type and language, and an LLM (via OpenRouter) scores fit against a structured profile.
- **Telegram decision center:** daily cards with real buttons to approve, reject or see details, which update the sheet and feed the application queue.
- **Status tracking:** a daily Gmail sweep reads replies from companies and updates each application's status; ambiguous cases arrive on Telegram as a card for me to decide.
- **Learning loop:** when I override a rejected job, I add a justification. The system turns it into a general fit rule, so the next scoring round gets better.
- **Reliability:** a dedicated workflow alerts me on Telegram whenever any other workflow fails, with the error and the likely cause.

**Product decisions.**
- Human in the loop on purpose: every disagreement becomes material for the rules.
- Sheets and Telegram instead of a custom UI, so the MVP ran with zero front-end work.

**Stack:** n8n · OpenRouter · Google Sheets · Gmail · Telegram · webhooks

---

## 4. AI editorial pipeline with Telegram approvals

**Status:** in progress, built for my own content on AI, marketing and startups

**What it does.**
- Scans approved RSS sources and uses AI to select 3 strong topic suggestions
- Sends the options to Telegram for my approval
- After a topic is approved, generates a review draft and a structured editorial brief, and accepts improvement requests
- Marks a piece as final only after an explicit approval command

**Design decision.** Nothing is published automatically. The AI does the research and the first draft; the voice and the final call stay with me.

**Stack:** n8n · LLMs · RSS · Telegram

---

## 5. ATS resume generator bot

**What it does.** A Telegram bot that receives a job posting, as text or a link, and returns a PDF of my resume optimized for that posting's ATS.

**Stack:** Telegram · OpenRouter (Qwen) · PDFShift · n8n

---

## 6. AI brand kit pipeline for local businesses

**What it does.** Generates a logo, a one-page website and a digital business card for a local business through an AI pipeline built on a component catalog defined in JSON. A companion brandbook wizard uses a versioned JSON schema and n8n automation.

**Stack:** n8n · LLMs · JSON schemas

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

## 8. Websites built with Claude Code

I build and ship production websites using Claude Code as my coding agent, from structure and copy to SEO, forms and deployment.

- **[growth-sa.com](https://www.growth-sa.com):** my consultancy's site in three languages (English, Brazilian Portuguese and European Portuguese), connected to the Lead Leak Audit workflow.
- **[lgkservicellc.com](https://lgkservicellc.com):** site for a pool service company in Florida, with service plans, service area, FAQ, a quote request form and a promotion banner the owner can edit himself through Pages CMS, hosted on Cloudflare.
- **Therapy landing page (in progress):** focused on booking the first session, with SEO built for AI search.

Also built with Lovable: a published 18-month growth proposal for Lovable in Brazil, and a bilingual site for an international wealth consultancy.

**Stack:** Claude Code · Lovable · GitHub · Cloudflare · Pages CMS

---

## 9. Telegram bots and operational automations

- **Personal finance bot on Open Finance:** a Cloudflare Worker syncs my bank accounts and transactions twice a day through the Pluggy Open Finance API into a Cloudflare D1 database. It reconciles purchases I logged on the spot with what the bank sends, and the Telegram bot only asks "what is this?" about transactions I haven't explained yet. A Telegram Mini App shows the dashboard, protected by Telegram's signed login, and every error is logged. No keys live in the code.
- **Flight price alerts:** a Telegram bot with buttons to add, list, remove and check flight searches. A monitor runs every 6 hours, checks prices through the Travelpayouts/Aviasales API and alerts me to the reference price, drops of 3% or more and prices below my ceiling. A web form with a calendar also registers new searches.
- **Corporate events radar:** delivers a weekly list of free corporate events in São Paulo to Telegram and as a responsive HTML email.
- **Failure alerts:** every workflow reports errors to Telegram with the failing step and the likely cause.

**Stack:** n8n · Cloudflare Workers · Cloudflare D1 · Pluggy (Open Finance) · Telegram Bot API and Mini Apps · Travelpayouts API · Gmail

---

## 10. Product specs and prototypes

- **S.A. Roteiro, travel agency app:** product spec for an app that turns a lead into an interactive itinerary, the itinerary into a sale and the sale into an accompanied trip. 41 features in 10 modules (lead capture, CRM, itinerary editor, client experience and more), scored on sales impact, time saved and effort and risk, with 19 P0 features forming the MVP. Key decision: AI only behind the scenes, so the client never reads generated text. The flight price alert bot is part of this project.
- **NomadStack:** plan for a platform for travel creators: an app that records the trip on its own (route, stops, photos, tips and expenses), an editor that turns it into an interactive itinerary, and a page that sells the itinerary and shows the creator how travelers use it. Includes the technical plan and a staged backlog.
- **Marketing Team Planner:** clickable prototype for Growth S.A. that takes a business's customer goal, context and bottleneck and recommends a marketing team structure, with deliverables, hours, costs and trajectory. Three iterations.
- **Guardian Angel SOS:** mobile app prototype for one-tap emergency help, sending location and a custom message to emergency contacts by SMS, WhatsApp or email.
- **The Ring:** relationship app in validation, with a market study, a paywall model and a validation roadmap.
- **GrowthOS:** PRD for a market-expansion platform for SMBs, with personas, ICE-prioritized epics, architecture and delivery phases.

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

**AI:** Claude, Claude Code, GPT, Gemini, Llama, Qwen, OpenRouter, Ollama, Codex, MCP
**Prompt engineering:** structured outputs and JSON Schema, classification with closed labels, grounding and anti-hallucination rules, few-shot, model fallback, n8n AI Agents and output parsers
**Automation & build:** n8n (self-hosted), Make, Zapier, webhooks, API integrations, Supabase, Bubble.io, Cloudflare Workers and D1, Pages CMS
**Data & product:** GA4, Hotjar, Tableau, Notion, Jira, A/B testing, SQL (basic), Python (basic)
**Growth & CRM:** Meta Ads, Google Ads, LinkedIn Ads, SEO, ASO, HubSpot, Salesforce, GoHighLevel, RD Station, Pipedrive

## Education

- MBA in Software Engineering, USP (in progress, expected Feb 2028)
- MSc in Innovation and Technological Entrepreneurship, FEUP, University of Porto
- Co-author of *Mulheres no Marketing Vol. 2* · Mentor on ADPList (1,000+ certified minutes)

EU citizen, authorized to work in the EU and Brazil · Based in São Paulo (GMT-3)

## Contact

[LinkedIn](https://www.linkedin.com/in/samira-penteado) · [sami.penteado@gmail.com](mailto:sami.penteado@gmail.com)
