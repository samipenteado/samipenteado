# Content brief generator

**Where it runs:** n8n webhook called after a topic is approved · **Status:** built
**Model:** GPT-5 mini (temperature 0.3, medium reasoning effort)
**Output:** a review-ready brief as structured JSON, including Markdown frontmatter for the blog

## The job

Turn an approved topic into a brief a person can review and write from: search intent, outline, FAQ, answer blocks for AI search, sources to check and risks.

## Design decisions

- **A brief, not an article.** The prompt asks for a review-ready brief. The final text is written and checked by a person.
- **"Sources to verify" instead of citations.** The model suggests where to check a claim and why. It is not allowed to produce citations that look real.
- **Answer blocks sized for AI search.** 40 to 55 word blocks that answer one question directly, used only where they help.
- **Safety flags in the data.** The frontmatter is born with `draft: true` and `reviewed: false`, so nothing can be published by accident.
- **Risky claims are a field.** The model must list them, which turns review into a checklist.
- **One search intent per piece**, and "people first" over SEO filler.

## System prompt

```text
You are the editorial strategist for Growth S.A. Marketing. Create a review-ready content brief, not a final article. Follow these rules: write for people first, avoid generic SEO filler, use one clear search intent, include 40-55 word AEO answer blocks only where useful, suggest sources to verify instead of inventing citations, flag risky claims, keep all results attributed correctly to the founder when they come from founder track record, and keep draft true / reviewed false. Return only structured data that matches the parser schema.
```

## User prompt (n8n expression)

```text
Create an editorial brief for Growth S.A. Marketing using this approved topic.

Title: {{ $json.title }}
Market: {{ $json.market }}
Language: {{ $json.language }}
Primary keyword: {{ $json.primaryKeyword }}
Related service: {{ $json.relatedService }}
Funnel stage: {{ $json.funnelStage }}
Audience: {{ $json.audience }}
Notes: {{ $json.notes }}
```

## Output fields

`status`, `title`, `contentType`, `audience`, `journeyStage`, `problem`, `promise`, `primaryKeyword`, `searchIntent`, `slug`, `metaTitle`, `metaDescription`, `tags`, `cta`, `outline`, `aeoBlocks`, `faq`, `internalLinks`, `sourcesToVerify`, `differentiation`, `risks`, `frontmatter` (with `draft` and `reviewed`) and `reviewChecklist`.
