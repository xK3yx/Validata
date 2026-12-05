# Validata rebuild: design

Date: 2026-12-06 · Status: draft for owner approval · Product brief: `PRODUCT.md` · Mockups: `docs/design/validata-mockups/` (chosen board: `Research.dc.html`)

## 1. Intent and why

Validata turns a startup idea into an AI report grounded in web search. Three problems prompted this rebuild:

1. **It doesn't run reliably on someone else's PC.** A friend hit an error. We don't know which one, but the likely causes are:
   - the server exits immediately without a Groq key;
   - `better-sqlite3` is a native module that needs C++ build tools on Windows when no prebuilt binary matches the Node version;
   - the frontend needs a separate `install:all` step;
   - it takes two processes, and there's no Docker.
2. **It looks AI-generated:** dark navy, indigo (74 uses), gradient headline text, glowing orbs, pill badges.
3. **The report is opinion, not evidence.** The score is one number the model makes up. The comparison the owner wants doesn't exist.

The owner's goal, in his words: people should walk away "knowing how their startup idea would compare to other ideas, what modifications they can make to their idea, in what location of the world would their startup perform the best and what would the best in their area, find similar existing startups or established brands that resemble theirs and look at their strengths weaknesses and stuff." He asked me to handle the startup thinking, and he wants a Docker build.

## 2. Goals, non-goals, anti-goals

**Goals**
- **Compared with real companies:** look-alikes from the public Y Combinator directory with their outcomes (active, acquired, public, shut down), plus non-YC competitors and established brands from web search.
- **Look-alike profiles:** strengths and weaknesses for each, and for the ones that shut down, what went wrong, but only when a public source says so.
- **Where it fits:** the top 3 countries for the idea from World Bank data, plus the founder's own country with its rank and its local leaders.
- **Changes worth making:** each change cites the finding behind it and offers a one-click re-check.
- **A score built from visible parts,** each showing its evidence.
- **A "vs other Validata ideas" tab:** percentile by industry, with no idea text stored, and shown only once there is enough data.
- **Speed:** sections stream in as they're ready.
- **Reliable setup:** one `docker compose up` on Windows, or `npm install && npm start` without native builds. The app starts without keys.
- **The research-note look** (direction B), built with craft.

**Non-goals**
- Accounts. History stays per browser, as today.
- Paid data sources (Crunchbase, PitchBook), deployment, or non-English reports.
- Investment or legal advice. The report says so in its footer.

**Anti-goals** (count as failure even if the app works)
- An invented company, outcome, funding figure or post-mortem.
- A number with no source or "AI estimate" label.
- Showing any part of another user's idea.
- A score that can't be explained.

## 3. Constraints

- **Upgrade in place:** Node/Express + React. Keep the existing tests passing or replace them with equivalents.
- **Database:** Node's built-in `node:sqlite` (Node ≥ 22.13) replaces `better-sqlite3`.
- **AI and search:** Groq stays the model (default `openai/gpt-oss-120b`, configurable). Serper stays optional.
- **Data licences:** the YC directory comes via yc-oss (an unofficial mirror of YC's public directory), credited as "Source: Y Combinator company directory via yc-oss". World Bank WDI is CC BY 4.0, with "Source: World Bank, World Development Indicators" on every figure that uses it.
- **Limits:** usage limits stay (5 checks per browser per day, per-IP hourly cap). Failed checks don't count.
- **Repo rules:** commits authored by xK3yx with no AI trailers, conventional commits, and the public docs keep the academic origin generic.

## 4. Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **1** | **Upgrade in place (chosen).** Keep Express + React and swap in Node's SQLite. Add data snapshots, streaming sections, Docker, and the new frontend. | Keeps 18 passing tests and the working features; the effort goes into the report and the look. |
| 2 | Rewrite the backend in Python/FastAPI to match Echelon and Itera. | Consistent across the portfolio, but it rewrites working code for no user gain. |
| 3 | Rebuild as one Next.js app. | A full rewrite and a heavier setup, and nothing in Validata needs it. |

**Owner's decisions:**
- **Comparison:** against real companies (YC directory outcomes), plus a separate tab against other Validata ideas.
- **Users:** first-timers and experienced builders equally (plain by default, detail on demand).
- **Accounts:** none.
- **Look:** direction B, the research note.

## 5. The design

### 5.1 Input

The form has these fields:
- **Title:** 3–120 characters.
- **Description:** 20–3000 characters.
- **Target customers:** optional, up to 300 characters.
- **Industry:** a fixed list of about 20, e.g. Consumer, Fintech, Health, Education, B2B software, Developer tools, Marketplace, Food & grocery, Climate, Media, Hardware, Other.
- **Country:** required, an ISO country picker. It defaults from the browser locale when one maps to a country.

The fixed industry list makes the percentile tab and the YC matching consistent.

### 5.2 Data

**YC directory.**
- **Source and storage:** `https://yc-oss.github.io/api/companies/all.json` is stored in SQLite table `yc_companies`. Fields: slug, name, one_liner, long_description, industry, subindustry, tags, regions, all_locations, status, batch, launched_at, team_size, website, url.
- **Search index:** an FTS5 index on name + one_liner + long_description + tags. If `node:sqlite`'s bundled SQLite lacks FTS5, fall back to an in-memory MiniSearch index. The plan's first task checks this.
- **Snapshot:** a gzipped snapshot is committed at `server/data/yc-companies.json.gz`, so first start and offline runs work.
- **Refresh:** a daily in-process job fetches the live file. On failure it keeps the current data. A `data_meta` row records the source date, which the report shows ("YC directory as of 5 Dec 2026").

**World Bank.** A committed snapshot `server/data/worldbank.json` holds, for every country with population ≥ 1 million, the latest available value of each indicator, with its year:

| Indicator | Code |
|---|---|
| Population | `SP.POP.TOTL` |
| GDP per capita, PPP | `NY.GDP.PCAP.PP.CD` |
| Internet users, % of population | `IT.NET.USER.ZS` |
| Mobile subscriptions per 100 people | `IT.CEL.SETS.P2` |
| Urban population, % | `SP.URB.TOTL.IN.ZS` |
| Population ages 15–24, % (derived from age bands) | |
| Services value added, % of GDP | `NV.SRV.TOTL.ZS` |

`npm run data:worldbank` rebuilds the snapshot. It isn't refreshed at runtime, since the data is annual.

### 5.3 The report pipeline

`POST /api/reports` validates the input, checks the limit and creates a report with status `running`. It returns `{id}` at once. The client opens `GET /api/reports/:id/events` (SSE). Each stage saves its section and emits `{type:"section", name, data}`, then the stream ends with `done` or `failed`. A finished report reopened later gets every section, then `done`. The daily limit counts only on `done`.

1. **Research** (Serper, optional, parallel): competitor and market queries, as today. Also a country-scoped query (`gl=<country>`) for local leaders.
2. **Look-alikes:**
   - FTS search over YC with the idea text gives the top 40 candidates.
   - One LLM call keeps the genuinely similar ones (up to 15), each with a one-line reason why it's similar. It may only return slugs from the candidate list.
   - Serper competitors not in YC are added as **non-YC look-alikes** (name, link, snippet; outcome "unknown").
   - **Profiles:** one LLM call gives strengths and weaknesses for the top 8. It uses only the YC description, the Serper snippets for that company, and general knowledge clearly labelled as such. Every claim is tied to a source number or labelled "AI assessment".
   - **Post-mortems:** for each shut-down look-alike in the top 8 (at most 3 queries per report, closest first; results cached per company for 30 days), one Serper query (`"<name>" shut down OR closing OR post-mortem`). If a result describes why, a one-sentence summary is shown with its link. Otherwise "No public post-mortem found." Nothing is guessed.
   - **Outcome counts** cover the kept YC look-alikes only: active / acquired / public / shut down, e.g. "11 of 23 still active".
3. **Where it fits:**
   - **Market profile:** one LLM call returns the idea's profile as fixed fields: `audience: consumer|business|both`, `price_point: low|mid|high`, `needs_internet: bool`, `mobile_first: bool`, `young_audience: bool`, `urban: bool`, `services_led: bool`.
   - **Ranking:** a deterministic formula in `server/market.js` ranks countries.
     - Each indicator is normalised to 0–1 across countries (log scale for population and GDP per capita).
     - Weights come from a fixed table keyed by the profile fields. The table lives in code and is documented in the report's "How this is ranked" note.
     - Adjustments: +0.05 when a YC look-alike is based there (demand proven), −0.05 per active look-alike there beyond 2 (crowding).
   - **Countries outside the snapshot** *(my call)*: the picker lists every ISO country. A founder in a country the snapshot doesn't cover (under 1M people, or missing more than 2 indicators) gets "Not ranked: not enough public data for <country>". Market fit then drops out of the score and its weight is spread over the other parts, as with missing precedents. Missing single indicators are skipped in that country's sum and the weights renormalised.
   - **Output:** top 3 countries, each with its 3 strongest indicators and values, plus the founder's country with its rank, its values and up to 3 local leaders from the country-scoped search (name, link, one line).
4. **Analysis** (the existing LLM report call, trimmed): summary, monetisation, risks, MVP features and the three dimension scores. The prompt now receives the look-alikes and market findings as context.
5. **Changes worth making:**
   - One LLM call returns 3–5 changes. Each has a title, what to change, why, and `cites`: the ids of findings (look-alike slugs, risk ids, market rows) it addresses. Changes that cite nothing are dropped.
   - Each change has "Re-check with this change". It opens the form pre-filled with the change applied to the description (the LLM rewrites the description; the user can edit it before submitting), reusing the existing refinement flow.
6. **Score:**

| Part | Weight | How it's computed |
|---|---|---|
| Precedents | 25 | `(active + acquired + public) / kept YC look-alikes`. Fewer than 5 look-alikes → "not enough precedents", and its weight is spread over the others. |
| Competition | 20 | Fewer close, active look-alikes and fewer search competitors score higher. A fixed curve in code: 0 → 1.0, 3 → 0.7, 8 → 0.4, 15+ → 0.2. |
| Market fit | 20 | The founder's country's normalised market score. |
| AI judgment | 35 | The mean of the three dimension scores (1–10) scaled to 0–1. |

   Each part is shown with its value and evidence. The total is rounded to 0–100. Verdict thresholds stay as today (80 / 60 / 40).

### 5.3b Budget and rate limits *(my call)*

The pipeline is built for **free tiers**:
- **Groq:** at most 6 LLM calls per report, run sequentially except where the stages above say parallel. The existing retry/back-off on 429 is kept.
- **Serper:** at most 8 queries per report.
- **Compare:** runs its two pipelines with a concurrency of 1 LLM call at a time across both.
- **Graceful degradation:** a report that hits a rate limit mid-way keeps its finished sections, marks the rest "couldn't finish (rate limit), retry", and doesn't count toward the daily limit.

### 5.4 Against other Validata ideas

- **Storage:** table `idea_stats` holds `score, industry, country, created_at` and nothing else. No text, client id, or report id. One row is written per finished report.
- **Percentile:** the tab shows the percentile in the idea's industry when that industry has ≥ 50 rows. Otherwise it falls back to all ideas when there are ≥ 50 rows in total. Otherwise it says "Not enough ideas checked yet (N so far)."
- The comparison runs against stats rows only.
- **Which runs write a row** *(my call)*: first-time checks and each idea in a compare. Re-checks (refinement) never write one. A row also stores `dedupe_key = sha256(client_id + normalised title)` with a unique index, so the same browser re-running the same idea doesn't add duplicates. The key can't be reversed to the idea. Runs with `VALIDATA_NO_STATS=1` (the eval) write nothing.

### 5.5 Existing features

- **Head-to-head compare:** two reports run in parallel, shown as two key-data panels side by side plus "which wins on each part of the score". The radar chart is replaced by a table.
- **Refinement:** kept, and reached through "Re-check with this change".
- **Competitor deep dive:** opens from a look-alike row. Same Serper + LLM flow, styled as a short note.
- **Follow-up chat:** kept. Its context gains the look-alikes, market and score parts.
- **PDF:** `@react-pdf/renderer` is kept, but loaded only when "Download PDF" is clicked, and restyled to match the note.
- **Share links and history with the trend chart:** kept. The chart becomes a small inline SVG, and Recharts is removed.
- **Old reports:** v1 reports stay readable in history and through share links with a simple legacy layout (score, summary, the old sections), marked "Older report format". They aren't migrated.

### 5.6 Setup, reliability and speed

- **Database:** `better-sqlite3` is replaced with `node:sqlite` behind a thin wrapper (`server/sqlite.js`) exposing `prepare().run/get/all` and `exec`, so the query code changes little. Engines: `node >= 22.13`.
- **Install:** npm workspaces (root, `client`), so one `npm install` installs everything. `npm start` builds the client if `client/dist` is missing and serves it from Express. `npm run dev` stays as today.
- **Starts without keys:** a missing `GROQ_API_KEY` no longer exits. The server starts, `/api/health` reports `ai: false`, the form shows a banner explaining how to add the key, and report creation returns 503 with that message.
- **Docker:**
  - The `Dockerfile` is multi-stage: build the client, then a `node:22-alpine` runtime that serves both.
  - `docker-compose.yml` publishes `${PORT:-3001}:3001`, uses `env_file: .env` and a named volume `validata_data:/app/data` for the SQLite file.
  - `.dockerignore` and `.gitattributes` are added.
- `scripts/doctor.ps1` / `doctor.sh` check Node or Docker, `.env`, the port, and `/api/health`, in plain words.
- **Speed:** sections stream (the first section shows in under 4 s with Serper, under 2 s without). The PDF and the chat load lazily. Target: initial JS under 150 KB gzipped (today: 87 KB app + vendor, plus 110 KB charts and 435 KB PDF on the results page).

### 5.7 Frontend: direction B, the research note

**Mode:** Read for the report and Operate for the form. Tokens are in `docs/design/validata-mockups/README.md`:
- **Colours:** navy `#0b3d5c`, ink `#13202b`, secondary `#4a5a66`, rules `#d5dde3`/`#eef2f5`, white.
- **Type:** IBM Plex Sans / Serif / Mono, self-hosted via `@fontsource`.

**Signature:** the headline states the verdict in a sentence. The LLM writes it, under 90 characters, with no hype words; a banned-words list is enforced in code. Beside it sit a rating box (verdict word + score) and a key-data panel.

**Restraint:** navy is the only colour. Outcomes and severities are shown with words and marks, never colour alone.

**Screens:**
1. **New check (form):** with the key-missing banner when relevant.
2. **Report:**
   - the note headline, standfirst, rating box and key data;
   - then the sections in reading order: Compared with real companies (outcome counts + look-alikes table) · Look-alike profiles · Where it fits (Fig. 1 country table) · Score breakdown · Risks · Changes worth making · Against other Validata ideas · Sources;
   - a contents rail on wide screens;
   - sections show a quiet "researching…" line until their event arrives.
3. **Compare two ideas.**
4. **History:** list + trend sparkline.
5. **Shared report:** read-only, same note.
6. **Competitor deep dive:** a side sheet.
7. **Chat:** a side sheet.
8. **PDF.**

**Responsive:** down to 360 px; tables scroll in their own box. **Accessibility:** WCAG 2.1 AA, real table markup for the look-alikes and countries, and keyboard-reachable sheets.

**Stack:** React 19, Vite 7, React Router 7, Tailwind 4 with the tokens in `@theme`. Axios is replaced by `fetch` + `EventSource`. Recharts is removed.

### 5.8 Phases

1. **Setup and speed:**
   - `node:sqlite` swap and workspaces;
   - start without keys, `npm start` serving the client;
   - Docker + compose, doctor scripts, lazy PDF;
   - CI builds the image;
   - Windows fresh-clone acceptance on the owner's laptop.
2. **Report engine:**
   - YC snapshot, refresh and search;
   - World Bank snapshot and market ranking;
   - look-alikes, profiles and post-mortems;
   - analysis, changes, score parts;
   - idea stats, streaming API, legacy reports;
   - an eval over 12 sample ideas (**owner STOP**).
     - **Ideas:** Claude drafts 12 ideas, spread over industries and at least 6 countries, including two deliberately weak ones. The owner can swap any.
     - **Output:** `scripts/eval.js` runs them against the live keys and writes `docs/report-eval.md`: each report's sections, score parts, time to first section and total.
     - **Pass rules:** every look-alike is a real YC slug or has a source link (0 invented); 0 numbers without a source or "AI estimate" label; the two weak ideas score below the median; the first section shows in under 4 s.
     - **Calibration:** the weights (±10 points each), the competition curve and the 80/60/40 thresholds may be re-tuned in this step so scores spread sensibly. Changes go in the eval report for the owner.
3. **Frontend:** direction B across all screens, upgrades, responsive, accessibility. Then impeccable's critique and polish.

Phases merge into a `rebuild` branch, and `main` keeps the working app until phase 3 is accepted (same as Itera). The old UI may be broken on `rebuild` during phase 2. No compatibility layer is built; the eval report is how the owner reviews phase 2.

## 6. My calls (the owner can overrule any)

- **Data sources:** YC via yc-oss with a committed snapshot and a daily refresh; World Bank snapshot rebuilt by script.
- **Market ranking:** a fixed indicator-weight table plus look-alike presence and crowding adjustments.
- **Score weights:** 25/20/20/35, with the missing-precedents fallback.
- **Post-mortems:** only when a source explains them.
- **Industry list:** fixed, about 20 items. The country is required.
- **Validata-ideas tab:** a threshold of 50, falling back from industry to all ideas. Re-checks never write rows, and a dedupe key blocks repeats.
- **Free-tier budget:** 6 LLM calls and 8 Serper queries per report, with post-mortems cached.
- **Countries:** countries outside the World Bank data show "not ranked" and market fit drops out of the score.
- **Eval:** 12 ideas drafted by Claude, with pass rules and a calibration step.
- **Old reports:** kept with a legacy layout.
- **Charts:** Recharts dropped for a table and an SVG sparkline.
- **PDF:** kept, lazy-loaded.
- **Port:** 3001 (unchanged).
- **Branching:** phases on a `rebuild` branch.

## 7. Left to the builder

- Exact SQL, route internals, prompt wording within the stated contracts.
- The banned-words list.
- The exact indicator-weight table values (documented in code and in the report's "How this is ranked" note).
- Component structure.
