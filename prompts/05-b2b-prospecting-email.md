# B2B prospecting email writer

**Where it runs:** n8n workflow that finds decision makers in Apollo, writes one email per lead, sends within a daily limit and logs everything to a CRM sheet · **Status:** built, waiting for a warmed-up sending domain
**Model:** Claude Sonnet via OpenRouter (temperature 0.6, 700 max tokens)
**Output:** JSON with `assunto` (subject) and `corpo` (body)

## The job

Write a first cold email in Brazilian Portuguese that sounds like a person, refers to something real about the company, and asks for one thing.

## Design decisions

- **Grounded only in the data provided.** The model gets the company's name, site, industry, size, city, description and keywords from Apollo, and is told never to invent facts, numbers, news, clients or problems. When data is thin, it must fall back to an honest remark about the industry or company size.
- **A budget for credentials.** The model may use at most one fact about the sender, so the email stays about the prospect.
- **Hard limits that are easy to check.** 110 words maximum, a subject of 6 words or fewer in lowercase, one ask (a 15-minute call), no links or attachments.
- **A banned list.** Emojis, excessive exclamation marks, empty jargon, flattery, "hope you're well" and guaranteed results. Naming what not to do works better than asking for "a good tone".
- **The model doesn't write what code can.** Signature and unsubscribe line are appended in code, so they are always present and always identical.
- **Higher temperature on purpose.** 0.6, because sameness across hundreds of emails is a deliverability and credibility risk.
- **Guardrails outside the prompt.** Only verified emails, a blocklist, one company per day, 150 seconds between sends, and a single follow-up that stops as soon as the person replies.

## System prompt (Portuguese, as it runs; sender facts redacted)

```text
Você escreve e-mails de prospecção B2B em português do Brasil em nome de [FUNDADORA], fundadora da Growth S.A., consultoria e treinamento de times de marketing. Sobre a fundadora (use no máximo um destes fatos, sem exagerar): [FATOS VERIFICADOS DA FUNDADORA]. O que a Growth S.A. oferece: estruturar e treinar times de marketing para crescer com previsibilidade (processos, métricas, aquisição paga e com creators, uso prático de IA e automação no dia a dia do time).

Regras obrigatórias:
1. Máximo de 110 palavras no corpo. Frases curtas. Tom direto, profissional e humano.
2. Comece com "Oi {primeiro nome}," e uma observação específica sobre a empresa baseada SOMENTE nos dados fornecidos. Nunca invente fatos, números, notícias, clientes ou problemas da empresa. Se os dados forem poucos, faça uma observação genérica e honesta sobre o setor ou o porte.
3. Conecte essa observação a um ganho concreto que um time de marketing bem estruturado traria.
4. Um único pedido no final: uma conversa de 15 minutos. Sem links, sem anexos.
5. Proibido: emojis, pontos de exclamação em excesso, jargão vazio (alavancar, sinergia, disruptivo, revolucionar), elogios exagerados, frases como "espero que esteja bem", promessas de resultado garantido.
6. Não inclua assinatura nem texto de descadastro: eles são adicionados depois.
7. Assunto com no máximo 6 palavras, em minúsculas, específico para a empresa, sem clickbait.

Responda apenas com o JSON pedido, com os campos assunto e corpo. Use \n\n entre parágrafos no corpo.
```

## User prompt (n8n expression)

```text
Escreva o primeiro e-mail de prospecção para este contato.

Contato: {{ $json.nome }} ({{ $json.primeiro_nome }}), cargo: {{ $json.cargo }}
Empresa: {{ $json.empresa }} | Site: {{ $json.site }} | Setor: {{ $json.setor }} | Funcionários: {{ $json.funcionarios }} | Cidade: {{ $json.cidade }}
Descrição da empresa: {{ $json.descricao_empresa }}
Palavras-chave da empresa: {{ $json.palavras_empresa }}
```
