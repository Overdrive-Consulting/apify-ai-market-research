# Apify actors for the AI-presence report

Exact inputs/outputs for each actor this skill uses. Run everything through the `apify-ultimate-scraper` skill (it handles auth + CLI flags). Always pass `--user-agent apify-agent-skills/apify-ultimate-scraper --json` and redirect stderr with `2>/dev/null`.

**CLI gotcha (observed):** `apify actors start` / `datasets get-items` reliably do their work but sometimes don't exit cleanly (the process hangs after writing). Always redirect output to a file (`> run.json`) and read the file rather than trusting the pipe's exit — the data is written even when the command later times out. `apify runs ls` / `actors info` can hang outright; prefer `apify runs info <RUN_ID> --json > f.json` and validate input cheaply by just attempting the run (validation errors are free and pre-billing). Fetch a live schema anytime with:

    apify actors info "ACTOR_ID" --user-agent apify-agent-skills/apify-ultimate-scraper --readme

---

## 1. AI visibility — the core engine

**`doesaiknow/ai-brand-visibility-tracker-chatgpt-perplexity-gemini`** · PPE **$0.30/query** (one query fans out to 3–5 variants × 5 engines = 15–25 ground-truth-validated datapoints). Runtime ~3–15 min.

One call produces the data for Brand Coverage, Prompt Capture, and Citations — for the brand *and* every tracked competitor. Run it once with the full competitor list; don't run per-competitor.

### Input
```json
{
  "brand": "Overdrive",
  "category": "Venture Capital Operating Software",
  "competitors": ["Carta", "Affinity", "Visible.vc", "Standard Metrics", "Juniper Square"],
  "language": "us",
  "queries": [
    "best venture capital CRM",
    "cap table management software",
    "LP reporting tools for VC funds",
    "portfolio analytics for venture capital",
    "Carta alternatives"
  ],
  "includePerception": true
}
```
- `competitors`: **hard cap of 5.** More than 5 fails validation (`must NOT have more than 5 items`). This set is also the share-of-voice denominator — pick deliberately.
- `queries`: 5–10 buyer-intent seeds. Each fans out automatically — breadth of topics matters more than raw count.
- `includePerception: true`: adds HOW each engine describes each brand (attributes, recommend-vs-warn stance). Worth it for the sentiment/positioning narrative.
- Default engines: ChatGPT, Perplexity, Gemini, Copilot, Google AI Overview. Add Grok / Google AI Mode only if asked via `platforms: [...]` (overrides the default mix).

### Output (dataset) — maps to report sections
| Field | Contents | Report section |
|---|---|---|
| `summary` | brand's `ais` (AI Visibility Score 0–100), `mention_rate`, `share_of_voice`, `consistency_score`, `avg_position`, `top3_rate_pct`, sentiment breakdown, owned/earned citation split, top-10 strengths & weaknesses, `dominant_framing` | Brand Coverage (headline), narrative |
| `competitors[]` | same metrics, one row per tracked competitor | Brand Coverage table (visibility % + sentiment, sorted desc) |
| `per_platform[]` | each engine's coverage %, mention rate, AIS, avg position, sentiment | Prompt Capture (per-engine) |
| `per_platform_per_brand[]` | (engine × brand) matrix with platform-local SoV | Prompt Capture (where winning/losing) |
| `per_query[]` | every (query × engine): `framing` (7-class: leader/compared/…), sentiment, position, `gap_class` (5-class w/ severity), `opportunity_type`, markdown excerpt, citations | Prompt Capture (real answers) + **Action Center** (the gaps + opportunities) |
| `top_cited_domains[]` | ranked domains AI trusts, `is_brand_owned`, citation role, engine coverage | Citations (tag competitor / channel partner / owned) |
| `cited_pages[]` | YOUR URLs that AI cited, per-engine counts, avg position | Citations / Action Center (double-down pages) |

**Gotcha:** it's ground-truth validated (discards hallucinated brand mentions). Trust its numbers over anything an LLM re-derives from raw text. `share_of_voice` uses tracked-only denominators (brand + defined competitors), so define the competitor set deliberately — it's the SoV denominator.

### Alternatives / depth
- `johnvc/Google-AI-Overview-API` (85 users) — deeper Google AI Overview citation blocks (paragraphs, headings, ordered sources) if the user wants Google-AI-Overview detail beyond the core actor.
- `automationnation/aeo-auditor` — Google AI Overview citation + competitor tracker.
- `khadinakbar/ai-search-brand-monitor`, `khadinakbar/llm-visibility-tracker` — comparable brand monitors; fallbacks if `doesaiknow` is unavailable.
- `fayoussef/bulk-llm-runner` — raw multi-LLM prompt runner (no API key); use only if you need custom prompts the trackers don't support.

---

## 2. Traditional SEO — domain rating & keywords

Run per domain (brand + each competitor). All PPE, ~$0.005–0.0275/result; all three for one domain ≈ $0.05–0.08.

| Actor | Key input | Key output |
|---|---|---|
| `radeance/ahrefs-scraper` | `urls` (domains) | `domainRating`, `backlinks`, `referringDomains`, `organicKeywords` |
| `radeance/semrush-scraper` | `urls` | `authorityScore`, `organicSearchTraffic`, `paidSearchTraffic` |
| `radeance/similarweb-scraper` | `urls` | `globalRank`, `monthlyVisits`, `trafficSources` (optional traffic context) |

Feeds the Traditional SEO section: the domain-rating-vs-competitors bar chart and the "authority gap" narrative (e.g. "brand sits at DR 24 vs competitors clustered at 71–79").

---

## 3. Competitor discovery & positioning

| Actor | Key input | Use |
|---|---|---|
| `apify/google-search-scraper` | `queries`: `"best <category>"`, `"<brand> alternatives"`; `maxResultsPerPage` | Discover competitor names + see who ranks; also `peopleAlsoAsk` seeds visibility prompts |
| `apify/website-content-crawler` | `startUrls` (homepage + /pricing + /product), `maxCrawlDepth: 1`, `includeUrlGlobs` | Clean text/markdown of brand + top competitors → positioning narrative. Restrict globs to pricing/product/about or cost balloons |

Use `crawlerType: "cheerio"` for static sites (10× faster), `"playwright"` for JS-heavy SPAs.
