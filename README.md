# Apify AI Market Research

A Claude Code skill package that turns a company website into a **Gauge-style AI-presence report**: how the brand shows up in ChatGPT, Perplexity, Gemini, Copilot, and Google AI Overview versus competitors — plus citations, traditional SEO, and prioritized actions to close the gap.

Live data comes from Apify actors. The deliverable is a branded, shareable HTML report.

## Getting Started

1. Get an [Apify](https://apify.com/) account and set `APIFY_TOKEN`.
2. Install the [Apify CLI](https://docs.apify.com/cli) and authenticate.
3. Open this repo in Claude Code:

```bash
cd apify-ai-market-research
claude
```

4. Start with a URL, for example:

```
Run an AI visibility / GEO report for https://enteroverdrive.com
```

## What's included

| Path | Purpose |
|------|---------|
| `.agents/skills/apify-ai-market-research` | Main orchestration skill (scope → scrape → synthesize → report) |
| `.agents/skills/apify-ultimate-scraper` | Apify CLI mechanics (auth, actors, datasets) |
| `.agents/skills/apify-*` | Supporting Apify agent skills (actorization, SDK, schemas) |
| `.claude/skills/` | Symlinks so Claude Code discovers the skills |
| `overdrive-run/` | Example run outputs (JSON + `report.html`) |
| `skills-lock.json` | Pinned skill sources |

## Report sections

1. **Cover** — brand + category
2. **Brand Coverage** — visibility / share-of-voice + sentiment vs. competitors
3. **Prompt Capture** — real AI answers to buying-intent prompts, per engine
4. **Citations** — domains AI cites (competitor / partner / owned)
5. **Traditional SEO** — domain rating & organic keyword strength
6. **Action Center** — prioritized recommendations to close the gap

## Workflow

```
scope brand + category
  → discover competitors & buying-intent prompts
  → AI visibility scan (+ SEO + site crawl in parallel)
  → synthesize into HTML report Artifact
```

Confirm category, competitors, and prompts before the visibility scan — that step is the main cost driver.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Apify CLI](https://docs.apify.com/cli) with `APIFY_TOKEN`
- Apify actors used by the skill:
  - `doesaiknow/ai-brand-visibility-tracker-chatgpt-perplexity-gemini` — AI visibility (core)
  - `radeance/ahrefs-scraper` / `radeance/semrush-scraper` — SEO
  - `apify/website-content-crawler` — positioning
  - `apify/google-search-scraper` — competitor discovery (when not supplied)

## Cost notes

- AI visibility actor: **~$0.30 / query** (each seed fans out across engines)
- SEO actors: **~$0.05–0.08 / domain**
- Visibility scan runtime: ~3–15 minutes

Ask Claude to estimate spend before a large run.

## Example prompts

```
Who are Overdrive's competitors in AI search / ChatGPT?
```

```
GEO/AEO report for https://example.com — category: venture capital CRM
```

```
Why don't we appear in AI answers for [category]?
```

## Example output

See `overdrive-run/report.html` and the JSON under `overdrive-run/data*` for a completed run.

## License

Use freely within your org; Apify actor usage is billed to your Apify account.
