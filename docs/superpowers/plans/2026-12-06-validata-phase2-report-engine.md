# Validata Phase 2: Report Engine Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use anthropic-skills:lean-plan-execution with superpowers:executing-plans: do the tasks yourself in this session, one at a time, no implementer subagents. Before the PR, run one realistic end-to-end check (see CLAUDE.md, Working lean). Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single opinion-style AI report with a grounded, streamed report: YC look-alikes with outcomes, profiles and sourced post-mortems, World Bank market ranking with local leaders, a score built from visible parts, cited changes, and percentile stats against other Validata ideas.

**Architecture:**
- **Data:** YC directory and World Bank snapshots live in SQLite (FTS5 for YC search). The YC data refreshes daily in-process.
- **Pipeline:** `pipeline.js` runs the stages per report, saving each section and emitting it over SSE.
- **LLM calls:** pure functions in `groq.js`, each with a Zod schema. Deterministic logic (market ranking, score) lives in plain modules that are tested without the network.
- **Old reports** stay in the `analyses` table and are served with `version: 1`.

**Tech Stack:** Node 22 `node:sqlite` (FTS5), Express, Zod, groq-sdk, Serper, Node test runner + Supertest.

**Spec:** `docs/superpowers/specs/2026-12-06-validata-rebuild-design.md` (sections 5.1–5.5, 5.3b, 5.8 phase 2)

## Global Constraints

- Branch `phase2/report-engine` from `rebuild`; PR into `rebuild`. Commits by xK3yx, no AI trailers.
- Per report: **≤ 6 LLM calls, ≤ 8 Serper queries, ≤ 3 post-mortem queries** (cached 30 days per company).
- **Look-alikes:** the LLM may only return slugs from the candidate list it was given; others are discarded.
- **No invented facts:** every company is a YC slug or has a source URL. Every number has a source id or `estimate: true`. A post-mortem shows only with a source link, else `"No public post-mortem found."`
- **Score weights** 25/20/20/35. A part that's unavailable drops out and its weight is spread proportionally. Verdict thresholds 80/60/40 (re-tunable only in Task 10).
- **Attribution strings:**
  - `"Source: Y Combinator company directory via yc-oss, as of <date>"`
  - `"Source: World Bank, World Development Indicators (CC BY 4.0)"`
- **`idea_stats`** holds `score, industry, country, created_at, dedupe_key` only. Rows come from first checks and each compare idea; never from re-checks; nothing when `VALIDATA_NO_STATS=1`. Percentile shows at ≥ 50 rows (industry first, then all).
- **Old UI** may break on `rebuild` during this phase.
- **Industries** (fixed): Consumer, Fintech, Health, Education, B2B software, Developer tools, Marketplace, Food & grocery, Travel & hospitality, Real estate, Climate & energy, Media & entertainment, Gaming, Hardware, Logistics, HR & work, Legal, Agriculture, Social & community, Other.

## Review Focus

1. **Only 2 YC look-alikes found:** precedents shows "not enough precedents (2)", the score drops that part, and the report still completes.
2. **The founder's country isn't in the World Bank snapshot:** market fit shows "Not ranked: not enough public data for <country>" and drops out of the score; top 3 still show.
3. **Groq 429 in the middle of the pipeline:** finished sections stay, the remaining ones get `{status:"unavailable", reason:"rate_limit"}`, the report ends `done` with `partial: true`, and usage is released.
4. **A client reconnects to SSE after `done`:** it gets every saved section, then `done`, then the stream closes.
5. **Duplicate submit of the same idea from the same browser:** one `idea_stats` row (the unique `dedupe_key` holds).

---

### Task 1: YC directory data

**Files:**
- Create: `scripts/data-yc.js`, `server/data/yc-companies.json.gz` (generated), `server/yc.js`
- Modify: `server/db.js` (tables), `server/index.js` (load + daily refresh)
- Test: `server/test/yc.test.js` (with a 20-company fixture `server/test/fixtures/yc-small.json`)

**Interfaces:**
- **Tables:**
  - `yc_companies(slug PK, name, one_liner, long_description, industry, subindustry, tags JSON, regions JSON, locations JSON, status, batch, launched_at, team_size, website, url)`
  - `yc_fts` = `fts5(slug UNINDEXED, name, one_liner, long_description, tags)`
  - `data_meta(key PK, value, updated_at)`
- **Functions in `server/yc.js`:**
  - `loadYc(db, companies: object[], sourceDate: string)`: replaces both tables in one transaction and sets `data_meta('yc_date')`.
  - `ensureYcLoaded(db)`: if empty, loads the committed gz snapshot.
  - `async refreshYc(db, fetchImpl=fetch)`: fetches `https://yc-oss.github.io/api/companies/all.json` (timeout 30 s). On success it calls `loadYc` with today's date; on failure it logs and keeps the current data.
  - `searchYc(db, text: string, limit=40) -> Company[]`:
    - builds an FTS OR-query from up to 12 keywords (lowercased, stop words removed, FTS special characters stripped)
    - ranks by `bm25(yc_fts, 0, 3, 2, 1, 1)`
    - returns `[]` on empty input
  - `ycDate(db) -> string`
- `scripts/data-yc.js` fetches and writes the gz snapshot (run once and commit the output).

- [ ] **Step 1: Write failing tests**
  - `loadYc` then `searchYc('meal planning students budget')` ranks the fixture's meal company first
  - the special characters `"*:(` in input don't throw
  - empty text → `[]`
  - `refreshYc` with a fetch that rejects keeps the old row count
  - `ensureYcLoaded` on an empty db loads the gz snapshot (> 1000 rows when the real snapshot is present; skip the count check if it's absent)
- [ ] **Step 2–4:** FAIL → implement → PASS. Run `node scripts/data-yc.js` and commit the gz file (expect a few MB).
- [ ] **Step 5: Commit** `feat: YC directory snapshot with full-text search and daily refresh`

### Task 2: World Bank snapshot and market ranking

**Files:**
- Create: `scripts/data-worldbank.js`, `server/data/worldbank.json` (generated), `server/market.js`
- Test: `server/test/market.test.js`

**Interfaces:**
- **Snapshot shape:** `{ asOf, countries: { [iso2]: { name, indicators: { pop:{value,year}, gdp_pc_ppp, internet_pct, mobile_per100, urban_pct, youth_pct, services_pct } } } }`.
  - Includes only countries with pop ≥ 1,000,000 and ≤ 2 missing indicators.
  - `youth_pct` is the sum of WB `SP.POP.1519.FE.5Y`/`MA` and `2024` bands divided by the population. If that's too fiddly, use `SP.POP.0014.TO.ZS` as a proxy and note it in the snapshot.
  - The script uses `https://api.worldbank.org/v2/country/all/indicator/<code>?format=json&per_page=20000&mrnev=1`.
- **`MarketProfile`** (Zod, produced by an LLM in Task 4): `{audience: 'consumer'|'business'|'both', price_point:'low'|'mid'|'high', needs_internet, mobile_first, young_audience, urban, services_led}` (booleans).
- **`WEIGHTS`:** an exported table mapping profile fields to indicator weights. Base: `pop 1, gdp_pc_ppp 1, internet_pct 1`.
  - `needs_internet` → `internet_pct +2`
  - `mobile_first` → `mobile_per100 +1.5`
  - `young_audience` → `youth_pct +1.5`
  - `urban` → `urban_pct +1`
  - `services_led` → `services_pct +1`
  - `price_point high` → `gdp_pc_ppp +2`
  - `low` → `pop +1.5`, `gdp_pc_ppp -0.5` (floor 0)
  - `audience business` → `services_pct +1`, `gdp_pc_ppp +1`
- **`rankCountries(profile, lookalikes: {locations:string[], status}[], wb) -> [{iso2, name, score:0..1, top3: [{indicator, value, year}]}]`**:
  - normalise each indicator min–max across countries (log10 for `pop` and `gdp_pc_ppp`)
  - weighted mean over the indicators present
  - +0.05 if any look-alike location maps to the country
  - −0.05 × max(0, activeHere − 2)
  - clamp 0..1, sort descending
  - map location strings to ISO codes with a small country-name table plus a US-state/major-city table
- **`countryFit(rankings, iso2) -> {ranked: true, rank, of, score, top3} | {ranked: false, reason}`**.

- [ ] **Step 1: Write failing tests** (a 5-country fixture snapshot)
  - `needs_internet` profile ranks the high-internet country above the populous low-internet one
  - a `low` price + `young_audience` profile flips that order
  - a look-alike in country X adds 0.05
  - 4 active look-alikes there subtract 0.10
  - a missing indicator is skipped, not treated as zero
  - `countryFit` for an unknown code → `ranked:false`
- [ ] **Step 2–4:** FAIL → implement → PASS. Run the snapshot script and commit `worldbank.json`.
- [ ] **Step 5: Commit** `feat: World Bank snapshot and deterministic market ranking`

### Task 3: Report storage, stats and caches

**Files:**
- Modify: `server/db.js`
- Test: `server/test/reports-db.test.js`

**Interfaces:**
- **Tables:**
  - `reports(id TEXT PK (randomUUID), client_id, share_id UNIQUE, input JSON, sections JSON DEFAULT '{}', status TEXT ('running'|'done'|'failed'), partial INT DEFAULT 0, score INT NULL, verdict TEXT NULL, kind TEXT ('check'|'recheck'|'compare'), created_at)`
  - `idea_stats(id INTEGER PK, score INT, industry TEXT, country TEXT, created_at, dedupe_key TEXT UNIQUE)`
  - `postmortem_cache(company TEXT PK, result JSON, cached_at)`
- **Functions:**
  - `createReport({client_id, input, kind}) -> id`
  - `saveSection(id, name, data)`: JSON patch of `sections`
  - `finishReport(id, {status, partial, score, verdict})`
  - `getReport(id)`
  - `getReportForClient(id, client_id)`
  - `getReportByShareId`
  - `listHistory(client_id)`: union of v2 `reports` (`version: 2`) and legacy `analyses` (`version: 1`), newest first
  - `deleteReportForClient`
  - `recordStat({score, industry, country, client_id, title})`: `dedupe_key = sha256(client_id + '|' + title.trim().toLowerCase().replace(/\s+/g,' '))`, `INSERT OR IGNORE`
  - `percentile({score, industry}) -> {scope:'industry'|'all', n, percentile} | {scope:null, n}`: percentile = share of rows with a lower score, using industry when n ≥ 50, else all when n ≥ 50
  - `getPostmortem(company)` / `setPostmortem(company, result)` (30-day freshness)

- [ ] **Step 1: Write failing tests**
  - `saveSection` merges two sections
  - `listHistory` mixes v1 and v2 rows, sorted
  - `recordStat` twice with the same title/client → 1 row
  - percentile with 49 industry rows + 60 total → scope `all`
  - with 10 total → `{scope:null, n:10}`
  - a stale postmortem cache entry (31 days) → miss
- [ ] **Step 2–4:** FAIL → implement → PASS.
- [ ] **Step 5: Commit** `feat: v2 report storage, idea stats and post-mortem cache`

### Task 4: LLM stage functions

**Files:**
- Modify: `server/groq.js`
- Test: `server/test/stages.test.js` (stub `complete` to return canned JSON)

**Interfaces** (each takes a `budget` object and calls `budget.llm()`, which throws `BudgetError` past 6):
- `filterLookalikes({idea, candidates}) -> [{slug, why}]` (≤ 15; slugs not in candidates are dropped)
- `profileLookalikes({idea, lookalikes, snippetsByName}) -> [{key, strengths:[{text, source?:number}], weaknesses:[…], ai_assessment:boolean}]` (top 8)
- `marketProfile({idea}) -> MarketProfile`
- `analyze({idea, lookalikeSummary, market, sources}) -> { headline, standfirst, summary, monetization, risks:[{id,title,severity,description}], mvp_features, dimension_scores }`
  - `headline` ≤ 90 characters and must not contain any `BANNED_WORDS` (`revolutionary`, `game-changer`, `disrupt`, `unicorn`, `next big thing`, `groundbreaking`, `seamless`, `cutting-edge`). On violation, retry once, then fall back to `"<title>: <verdict>"`.
- `proposeChanges({idea, findings}) -> [{title, change, why, cites:[string]}]` (3–5; drop items whose `cites` don't match known finding ids: `yc:<slug>`, `risk:<id>`, `market:<iso2>`, `competition`)
- `rewriteDescription({description, change}) -> string` (used by re-check; its own request, not part of a report's budget)
- `chatAboutIdea` keeps its signature; its context now accepts v2 sections.

- [ ] **Step 1: Write failing tests**
  - `filterLookalikes` drops an unknown slug
  - `analyze` with a banned headline retries, then falls back
  - `proposeChanges` drops an uncited change
  - a 7th `budget.llm()` call throws `BudgetError`
  - each schema rejects malformed JSON, with the existing retry
- [ ] **Step 2–4:** FAIL → implement → PASS.
- [ ] **Step 5: Commit** `feat: grounded LLM stages with budgets and schemas`

### Task 5: Search additions

**Files:**
- Modify: `server/serper.js`
- Test: `server/test/serper.test.js` (stub `fetch`)

**Interfaces** (each takes `budget` and calls `budget.search()`, which throws past 8):
- `researchIdea` (existing; counts its queries)
- `localLeaders({idea, country}) -> [{name, url, snippet}]` (≤ 3). One query with `gl=<iso2 lower>`. Drops results from directories/aggregators (a domain blocklist: wikipedia, linkedin, crunchbase, g2, capterra, reddit, quora, youtube).
- `postMortem(name, db) -> {found:true, summary_source:{title,url,snippet}} | {found:false}`. Checks the cache first. Query `"<name>" shut down OR shutting down OR post-mortem`. `found` only when the snippet mentions the name and one of (shut, clos, wind down, post-mortem, acquired by). Caches either result.

- [ ] **Step 1: Write failing tests**
  - `localLeaders` filters out a linkedin result and passes `gl`
  - `postMortem` returns the cached value without fetching
  - a snippet without the name → `found:false`
  - the 9th search throws
- [ ] **Step 2–4:** FAIL → implement → PASS.
- [ ] **Step 5: Commit** `feat: local leaders and sourced post-mortems`

### Task 6: Score

**Files:**
- Create: `server/score.js`
- Test: `server/test/score.test.js`

**Interfaces:**
- `scoreReport({ycOutcomes:{active,acquired,public,shut_down}, closeActive:number, searchCompetitors:number, countryFit, dimension_scores}) -> {total, verdict, parts:[{key:'precedents'|'competition'|'market'|'judgment', weight, value:0..1|null, available:boolean, evidence:string}]}`
- **precedents:** `(active+acquired+public)/n`, available when n ≥ 5
- **competition:** piecewise-linear over `closeActive + min(searchCompetitors, 5)` through the points (0,1.0), (3,0.7), (8,0.4), (15,0.2), then 0.2 beyond
- **market:** `countryFit.score` when ranked
- **judgment:** mean(dims)/10
- **total:** `round(100 × Σ(w·v)/Σ(w))` over the available parts
- **verdict:** `verdictFor` (existing thresholds)
- **evidence strings,** e.g. `"15 of 23 look-alikes still active or acquired"`

- [ ] **Step 1: Write failing tests**
  - all parts available → the hand-computed total
  - 3 look-alikes → precedents unavailable and the weights renormalised
  - country not ranked → market unavailable
  - the competition curve values at 0/3/8/15/20
- [ ] **Step 2–4:** FAIL → implement → PASS.
- [ ] **Step 5: Commit** `feat: score built from visible parts`

### Task 7: Pipeline and streaming API

**Files:**
- Create: `server/pipeline.js`, `server/events.js`, `server/routes/reports.js`
- Modify: `server/app.js` (mount `/api/reports`; retire `/api/validate` after Task 9), `server/middleware/validate.js` (new `IdeaSchema`: add `country` (ISO-3166 alpha-2, required), make `industry` an enum of the fixed list, rename `target_audience` → `target_customers` ≤ 300)
- Test: `server/test/reports-api.test.js`

**Interfaces:**
- `events.js`: `bus.publish(id, evt)`, `bus.subscribe(id, fn) -> unsubscribe`.
- `runReport(id, {db, groq, serper, budgetLimits})` stages in order:
  1. `research` + `localLeaders` (parallel)
  2. `lookalikes` (search YC → filter → outcomes → profiles → post-mortems for up to 3 shut-down ones) → section `lookalikes {yc:[...], others:[...], outcomes, asOf}`
  3. `market` (profile → rank → fit + leaders) → section `market {top3, yours, howRanked, source}`
  4. `analysis` → section `analysis`
  5. `changes` → section `changes`
  6. `score` → section `score`; then `finishReport` + `recordStat` (unless `kind==='recheck'` or `VALIDATA_NO_STATS`); publish `done`
  
  - A `BudgetError` or a Groq 429 marks the remaining sections `{status:'unavailable', reason}`, finishes with `partial: true`, and releases usage.
  - Any other error → `failed`, and usage is released.
- **Routes:**
  - `POST /api/reports` (aiLimiter, `requireAI`, body `{...IdeaSchema, kind?: 'check'|'recheck'}`): reserves usage, creates the report, runs the pipeline without awaiting, returns 202 `{id}`
  - `GET /api/reports/:id` (client-scoped) → `{version:2, ...report}`
  - `GET /api/reports/:id/events` (client-scoped; `X-Client-ID` via query `?cid=` because EventSource can't send headers): replays the saved sections, then streams live, heartbeat every 15 s, closes on `done`/`failed`
  - `POST /api/reports/rewrite` (`requireAI`) body `{description, change}` → `{description}`
  - `GET /api/reports/stats?score=&industry=` → `percentile()`

- [ ] **Step 1: Write failing tests** (stub all stages)
  - POST → 202, and the events arrive in order lookalikes → market → analysis → changes → score → done
  - reconnecting after done replays them
  - a stubbed 429 at `analysis` → `partial: true`, later sections unavailable, usage released
  - a recheck writes no stat
  - another client's id → 404
  - a missing country → 400
- [ ] **Step 2–4:** FAIL → implement → PASS.
- [ ] **Step 5: Commit** `feat: streamed report pipeline and API`

### Task 8: Compare, chat, competitor, history and share on v2

**Files:**
- Modify: `server/routes/compare.js`, `chat.js`, `competitor.js`, `history.js`, `share.js`
- Delete: `server/routes/validate.js` (the usage endpoint moves to `GET /api/reports/usage`)
- Modify tests: `server/test/api.test.js`

**Interfaces:**
- `POST /api/compare` `{idea_a, idea_b}`: creates two reports with `kind:'compare'`, runs them with a shared LLM semaphore (1 at a time), returns 202 `{a, b}`. Clients stream each. `GET /api/compare/:a/:b/summary` (after both are done) → `{winner, by_part:[{key, a, b}]}`, computed from the score parts with no LLM call.
- **Chat:** body `{report_id, messages}`. The server loads the report (client-scoped) instead of trusting a client-sent report.
- **Competitor deep dive:** unchanged API, counted against the aiLimiter.
- **History and share:** return `version` 1 or 2 rows. Share works for both.

- [ ] **Step 1: Write failing tests**
  - compare returns two ids, and both finish
  - the summary picks the higher total, with `by_part` populated
  - chat with someone else's report id → 404
  - share returns a v1 row unchanged
- [ ] **Step 2–4:** FAIL → implement → PASS.
- [ ] **Step 5: Commit** `refactor: move compare, chat, history and share onto v2 reports`

### Task 9: Live smoke run

- [ ] **Step 1:** With the owner's `GROQ_API_KEY` and `SERPER_API_KEY` in `.env`, run `node scripts/smoke.js "Pantry Pilot" MY`. (This small script posts a check and prints each event's arrival time and size.) Expected:
  - every section arrives
  - first section < 4 s
  - ≤ 6 LLM calls and ≤ 8 searches (logged by the budget)
- [ ] **Step 2: Commit** `chore: live smoke script`

### Task 10: Eval of 12 ideas and calibration. **Owner STOP**

**Files:**
- Create: `scripts/eval.js`, `scripts/eval-ideas.json`, `docs/report-eval.md` (generated)

- [ ] **Step 1:** Draft `eval-ideas.json` with 12 ideas over at least 8 industries and at least 6 countries (e.g. MY, BD, US, IN, NG, DE, BR, ID). Two are deliberately weak: a saturated, undifferentiated idea and an idea with no clear payer.
- [ ] **Step 2:** `eval.js` runs them sequentially with `VALIDATA_NO_STATS=1` and writes `docs/report-eval.md`. Per idea, the report includes:
  - headline, score + parts + evidence, verdict
  - look-alikes (name, slug or URL, outcome, why), outcome counts, post-mortems with links
  - top 3 markets and your-country fit + local leaders
  - changes with cites
  - time to first section and total; LLM/search counts
  
  It ends with an automatic pass/fail table:
  - 0 look-alikes without a slug or URL
  - 0 numbers without a source or estimate label
  - both weak ideas below the median
  - first section < 4 s
- [ ] **Step 3: Calibrate** if scores bunch (spread between the 10th and 90th percentile < 30 points) or the weak ideas don't land below the median. Allowed changes:
  - each weight by up to ±10
  - the competition curve points
  - the verdict thresholds
  
  Re-run, and record every change and why in a "Calibration" section of the eval doc.
- [ ] **Step 4: Commit** `test: report eval across 12 ideas`
- [ ] **STOP: owner reads `docs/report-eval.md` and says go/no-go.** On go: open a PR `phase2/report-engine` → `rebuild` titled `feat: grounded report engine`.
