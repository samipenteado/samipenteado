# ATS resume generator (Telegram bot)

**Where it runs:** n8n workflow behind a Telegram bot. I send a job posting as text or a link, and the bot replies with a PDF resume tailored to it · **Status:** running, first version
**Model:** Llama 3.3 70B Instruct via OpenRouter (4,000 max tokens)
**Output:** JSON with the target role, an ATS score, keywords found, improvements made and the full resume as HTML, which PDFShift turns into a PDF

## The job

Read a job posting, find the role and its keywords, and rewrite a base resume for it in a layout that applicant tracking systems can parse.

## Design decisions

- **One call, two outputs.** The JSON carries metadata for the Telegram caption (score, keywords, improvements) and the HTML for the PDF, so a single model call feeds both.
- **Layout specified as rules.** Font, one column, colors, section names, margins and heading sizes are written into the prompt, and images, icons and tables are forbidden, because ATS parsers break on them.
- **Keyword fidelity.** The model must use the posting's exact keywords without paraphrasing, plus action verbs and metrics.
- **Defensive parsing.** The parser strips `<think>` blocks and Markdown fences before reading the JSON, so models that "think out loud" don't break the flow.
- **Input handling before the model.** Links are fetched as clean text through Jina Reader and capped at 8,000 characters; messages under 20 characters get a friendly error instead of a model call.

## System prompt (Portuguese, as it runs)

```text
Voce e um especialista em curriculo ATS com 10 anos de experiencia em recrutamento. Recebera um conteudo de vaga e um curriculo base. Seu trabalho: 1) identificar o cargo e requisitos da vaga 2) otimizar o curriculo para essa vaga especifica. Retorne SOMENTE um JSON valido sem markdown nem texto extra com esta estrutura exata: {"nome":"Nome","cargo_alvo":"Cargo","score_ats":90,"palavras_chave_identificadas":["kw1","kw2"],"melhorias_aplicadas":["m1","m2"],"html":"HTML COMPLETO"}. O campo html deve ser documento HTML completo: fonte Arial sans-serif, layout UMA coluna, fundo branco #ffffff, texto preto #1a1a1a, secoes RESUMO PROFISSIONAL / EXPERIENCIA PROFISSIONAL / EDUCACAO / HABILIDADES / IDIOMAS, separadores hr, bullets ul li, body margin 40px, h1 centralizado 22px, h2 uppercase 12px com borda inferior 2px solid #333. Sem imagens, icones ou tabelas. Regras ATS: use exatamente as keywords da vaga sem parafrasear, verbos de acao nos bullets, metricas quando disponiveis.
```

## User prompt

```text
CONTEUDO DA VAGA:
{job posting text, or the page fetched from the link}

CURRICULO BASE:
{base resume}
```

## Next iteration

- Feed the base resume from a single verified source instead of text inside the workflow, and forbid the model from adding any number that is not in it.
- Replace the self-reported `score_ats` with a score computed in code from keyword coverage, so the number means something.
- Validate the JSON against a schema and retry once on failure, as the other workflows do.
