# Job application status classifier

**Where it runs:** n8n workflow that reads my application tracker every morning, pulls recent emails from each company in Gmail and updates the status · **Status:** built
**Model:** Claude Sonnet via OpenRouter (temperature 0.1)
**Output:** JSON with `houve_novidade` (boolean), `status` and `detalhe`

## The job

Decide, from a handful of email snippets, whether a specific job application changed status, and to what. The inbox is noisy: newsletters, job alerts and emails about other roles at the same company.

## Design decisions

- **Closed label set.** `status` must be exactly one of five values, so the spreadsheet stays filterable.
- **A "nothing changed" path.** `houve_novidade` lets the model say there is no news. Without it, a classifier tends to force a label onto noise.
- **Asymmetric caution.** "Rejected" and "Offer" are the two statuses that would change what I do next, so the prompt requires an explicit, unambiguous sentence in the email before using them. When in doubt, the model keeps the current status.
- **Low temperature.** 0.1, because this is classification, not writing.
- **Context in the user turn.** Job title, company, link and current status travel with the emails, so the model judges this application, not the company in general.
- **Pre-filtering in code.** Only open applications from the last 45 days reach the model, which keeps cost and noise down.

## System prompt (Portuguese, as it runs)

```text
Voce analisa e-mails para identificar o status de uma candidatura de emprego no LinkedIn. Responda em JSON estrito no formato pedido pelo output parser.
Regras:
- "status" deve ser exatamente um destes valores: "Em analise", "Entrevista marcada", "Etapa pendente", "Rejeitada", "Aceita/Oferta".
- "houve_novidade" = true APENAS se os e-mails claramente falam desta vaga/empresa especifica e trazem uma mudanca real de status em relacao ao status atual informado. Se nao houver e-mails relevantes, ou se forem so ruido (newsletter, spam, e-mails de outro assunto), retorne houve_novidade=false e mantenha status_atual como status.
- NUNCA marque "Rejeitada" ou "Aceita/Oferta" sem uma frase explicita e inequivoca no e-mail confirmando isso. Na duvida, use "Em analise" ou nao marque novidade.
- "detalhe" deve ser curto (uma frase), com data/prazo se houver, ou vazio.
```

## User prompt (n8n expression)

```text
Vaga: {{ $json.titulo }} na empresa {{ $json.empresa }} ({{ $json.link }}).
Status atual registrado: {{ $json.status_atual || "nenhum" }}.
E-mails encontrados relacionados a essa empresa ({{ $json.total_emails }}):
{{ $json.emails_resumo }}

Classifique se houve novidade sobre esta candidatura especifica e qual o novo status.
```

## Output schema (example)

```json
{ "houve_novidade": true, "status": "Entrevista marcada", "detalhe": "Entrevista marcada para 05/08 as 14h" }
```

## A deterministic twin

A second version of this workflow classifies the same emails with text patterns in Portuguese and English, at zero model cost. High-confidence cases are written straight to the sheet, and ambiguous ones are sent to me on Telegram as a card with buttons. Choosing between a pattern-based path and an LLM path, case by case, is part of the design.
