# Report structure & visual style

The deliverable is a self-contained HTML **Artifact** modeled on the reference deck (Gauge). Load the `artifact-design` skill first, then build to this structure. The reader is a founder or GTM lead who needs to see, fast, that they're invisible in AI answers while competitors dominate — and what to do about it. Lead with the gap; make it concrete.

## Visual language (Gauge)

Match the deck's look so the report feels like the product it reproduces:

- **Palette:** sage-green canvas `#E7EDD6`; dark-olive section panels `#42482B`; bright chartreuse accent `#DEF10D` (highlights, key numbers, callouts); near-black ink `#12211C`; muted grey `#6B7280` for supporting copy. Sentiment/positive figures in a confident green.
- **Layout:** slide-like sections (16:9 feel), generous whitespace. Section pattern from the deck: a dark-olive left rail with the section title + one-sentence takeaway, and a light right panel holding the data (table/chart/screenshot-style card).
- **Type:** large, tight headlines; the single most important number per section set big (e.g. "shows up in **0.0%** of AI answers").
- **Charts:** inline (Chart.js inline or hand-built SVG) — no external requests (Artifact CSP blocks them). Horizontal bar charts for coverage/citations, grouped bars for domain rating.
- **Theme-aware:** style light and dark per the artifact-design skill, but keep Gauge's identity.

## Sections

Every section states its takeaway in one line, then shows the data. Fill only what the actor data supports; mark gaps "Not found."

### 1. Cover
Brand name + logo treatment, category label, framing line: **"Data we've found for [category]"**. Date.

### 2. Context (optional, short)
The "AI traffic is taking off" framing — one line + the shift from Google to AI answers — only if it strengthens the case. Don't fabricate a projection chart; cite the trend qualitatively unless the user supplies data.

### 3. Brand Coverage
*Takeaway line, e.g. "[Brand] shows up in 0.0% of AI answers tracked. [Leader] leads with 56.8%."*
- Horizontal bar chart: visibility / share-of-voice per brand (target highlighted, even at 0%).
- Table: rank, brand, visibility %, sentiment % — target vs. competitors, sorted desc.
- Source: `summary` + `competitors[]` from the visibility actor.

### 4. Prompt Capture
*"This is where [brand] should show up."*
- Show 1–3 real category prompts and how the AI answered them, per engine (ChatGPT / Perplexity / Gemini / Copilot / Google AI Overview), highlighting which brands appeared and which didn't.
- Use `per_query[]` excerpts and `per_platform_per_brand[]`. Render as answer cards with the competing brands called out.

### 5. Citations
*"The top sources AI relies on to build answers. [Brand] is cited in X% of answers."*
- Ranked table: domain, relationship (competitor / channel partner / owned — from `is_brand_owned` + citation role), citation rate, # URLs.
- Source: `top_cited_domains[]` (+ `cited_pages[]` for the brand's own cited URLs).

### 6. Traditional SEO
*"Domain Rating: [brand] vs. competitors" + the authority-gap line.*
- Grouped/again horizontal bar chart of domain rating (and/or authority score) across brand + competitors.
- Narrative: the DR gap, keyword footprint (branded vs. category), what it means for AI visibility.
- Source: `radeance/ahrefs-scraper` + `radeance/semrush-scraper`.

### 7. Action Center
*"The highest-value targets to go after."*
- 3–5 prioritized recommendation cards. Each: a concrete action (e.g. "Publish a cap-table comparison guide to close visibility gap"), impact tag, and supporting metrics — topic visibility %, top-competitor citation rate, keyword volume, keyword difficulty, projected lift.
- Derive from `per_query[]` gaps (`gap_class`, `opportunity_type`) cross-referenced with keyword data. Rank by impact × feasibility.

### 8. Sources & confidence
- Actors run + what each provided; dataset/run links; total Apify spend.
- Any empty signals or low-confidence figures — the report's blind spots. Be honest; this may go in a board deck.

## Framing reminders
- **Lead with the gap.** The emotional hook is "you're at 0% and here's who's winning." Make the target's absence visually undeniable.
- **Every number traces to data.** The visibility actor is ground-truth validated — don't let synthesis reintroduce guesses.
- **Actions are specific.** "Publish a comparison guide targeting 'cap table management'" beats "improve content."
