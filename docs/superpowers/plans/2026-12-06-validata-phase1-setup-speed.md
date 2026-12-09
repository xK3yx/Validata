# Validata Phase 1: Setup and Speed Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use anthropic-skills:lean-plan-execution with superpowers:executing-plans: do the tasks yourself in this session, one at a time, no implementer subagents. Before the PR, run one realistic end-to-end check (see CLAUDE.md, Working lean). Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make Validata install and start reliably on a fresh Windows PC, with npm or Docker, with or without keys, and make the results page lighter.

**Architecture:** `better-sqlite3` is replaced by a thin wrapper over Node's built-in `node:sqlite` that keeps the `prepare/exec/pragma/transaction` calls the code already uses. npm workspaces make one `npm install` cover client and server. Express serves the built client in production. A multi-stage Dockerfile and compose file run it as one container with the database on a volume. A missing Groq key no longer exits.

**Tech Stack:** Node ≥ 22.13 (`node:sqlite`), Express 4, React 18 + Vite 5 (upgraded in phase 3), Docker, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-06-validata-rebuild-design.md` (sections 3, 5.6, 5.8 phase 1)

## Global Constraints

- Branch `rebuild` from `main`, work on `phase1/setup-speed`, PR into `rebuild`. Commits by xK3yx, no AI trailers, conventional commits.
- `engines.node` is `>=22.13`. No native npm modules in production dependencies.
- The server starts with `GROQ_API_KEY` and `SERPER_API_KEY` empty. `/api/health` reports `{ ok: true, ai: <bool>, search: <bool> }`.
- Port `PORT` defaults to `3001` everywhere (npm and Docker).
- The existing 18 tests keep passing (adjusted only where an assertion depended on `better-sqlite3` specifics).

## Review Focus

1. **Missing Groq key:** `POST /api/validate` returns 503 with `"AI is not set up: add GROQ_API_KEY to .env and restart."`; usage is not consumed.
2. **`node:sqlite` returns null-prototype row objects:** any `deepStrictEqual` against plain objects, or any JSON serialisation, still works. The wrapper copies rows into plain objects.
3. **The database file's folder doesn't exist** (fresh clone, Docker volume): it is created on start.
4. **`.env` saved with a BOM or CRLF:** keys still load (dotenv handles CRLF; strip a BOM from the first key name).
5. **Running `npm start` before any build:** it builds the client once, then serves it.

---

### Task 1: SQLite wrapper on `node:sqlite`

**Files:**
- Create: `server/sqlite.js`
- Modify: `server/db.js` (import the wrapper; default DB path `data/validata.db`, honouring `VALIDATA_DB_PATH`)
- Modify: `package.json` (remove `better-sqlite3`; engines `>=22.13`; set `NODE_OPTIONS=--disable-warning=ExperimentalWarning` in `start`/`server` scripts)
- Test: `server/test/sqlite.test.js`

**Interfaces:**
- Produces: `openDatabase(path: string) -> Db`, where `Db` has:
  - `prepare(sql)` → `{ run(...p) -> {changes:number, lastInsertRowid:number}, get(...p) -> object|undefined, all(...p) -> object[] }`. Rows are returned as plain objects (`{...row}`).
  - `exec(sql)`.
  - `pragma(str)`: runs `PRAGMA <str>`.
  - `transaction(fn) -> (...args) => result`: wraps `BEGIN IMMEDIATE`/`COMMIT`, with `ROLLBACK` on throw.
  - For a file path it creates the parent directory (`fs.mkdirSync(dirname, {recursive:true})`).

- [ ] **Step 1:** Create the `rebuild` branch from `main`, then branch `phase1/setup-speed`.
- [ ] **Step 2: Write failing tests**
  - `transaction commits`: insert 2 rows in a transaction, count = 2
  - `transaction rolls back on throw`: count unchanged
  - `rows are plain objects`: `Object.getPrototypeOf(db.prepare('SELECT 1 AS a').get()) === Object.prototype`
  - `run returns lastInsertRowid`
  - `creates missing folder`: `openDatabase(join(tmp, 'x', 'y.db'))` succeeds
  - `fts5 available`: creating a `fts5` virtual table succeeds (guards phase 2)
- [ ] **Step 3:** Run `node --test server/test/sqlite.test.js`. Expected: FAIL.
- [ ] **Step 4:** Implement. Switch `db.js` to the wrapper. Uninstall `better-sqlite3`.
- [ ] **Step 5:** Run `npm test`. Expected: all pass, including the original 18.
- [ ] **Step 6: Commit** `fix: use Node's built-in SQLite instead of better-sqlite3`

### Task 2: Start without keys

**Files:**
- Modify: `server/index.js`, `server/app.js` (health), `server/routes/validate.js`, `compare.js`, `chat.js`, `competitor.js`
- Create: `server/config.js`
- Test: `server/test/nokeys.test.js` (a separate process-level setup: delete `GROQ_API_KEY` before requiring the app)

**Interfaces:**
- `server/config.js` exports:
  - `aiEnabled() -> boolean`
  - `searchEnabled() -> boolean`
  - `requireAI` middleware: when AI is off, responds 503 `{error: "AI is not set up: add GROQ_API_KEY to .env and restart."}` before any usage is reserved
- It strips a leading BOM from env key names after `dotenv` loads (re-assign `process.env[k.replace(/^﻿/,'')]`).
- `index.js` logs a warning when AI is off; it doesn't exit.

- [ ] **Step 1: Write failing tests**
  - `/api/health` → `{ok:true, ai:false, search:false}`
  - `POST /api/validate` → 503 with the message
  - `GET /api/validate/usage` → `used` unchanged after the 503
  - `POST /api/chat` → 503
- [ ] **Step 2:** Run, expect FAIL. **Step 3:** Implement. **Step 4:** Run `npm test`, expect PASS.
- [ ] **Step 5: Commit** `fix: start without API keys and explain what's missing`

### Task 3: One install, one start command

**Files:**
- Modify: `package.json` (`"workspaces": ["client"]`; scripts)
- Modify: `server/app.js` (serve `client/dist` with `express.static` and an SPA fallback for non-`/api` GETs when `NODE_ENV=production` or the dist folder exists)
- Create: `scripts/start.js`
- Delete: `client/package-lock.json` (the root lock covers the workspace)
- Test: `server/test/static.test.js`

**Interfaces:**
- Scripts:
  - `install:all` (alias of `npm install`, kept so old README instructions still work)
  - `build` = `npm run build -w client`
  - `start` = `node scripts/start.js`: if `client/dist/index.html` is missing, run the build; then `node server/index.js` with `NODE_ENV=production`
  - `dev` unchanged
- Static serving: `index.html` gets `Cache-Control: no-cache`; `/assets/*` gets `max-age=31536000, immutable`. Helmet's CSP must allow same-origin scripts and styles.

- [ ] **Step 1: Write failing tests** (create a temp `client/dist` fixture via `VALIDATA_CLIENT_DIST` env override)
  - `GET /` → 200 HTML
  - `GET /history` → 200 HTML (SPA fallback)
  - `GET /api/nope` → 404 JSON
  - `/assets/x.js` has the immutable cache header
- [ ] **Step 2–4:** FAIL → implement → PASS. Then, from a clean clone, `npm install && npm start` serves the app on 3001.
- [ ] **Step 5: Commit** `feat: single install and production start serving the client`

### Task 4: Lazy-load the PDF library

**Files:**
- Modify: `client/src/pages/Results.jsx` (replace the static `PDFDownloadButton` import)
- Create: `client/src/components/LazyPdfButton.jsx`

**Interfaces:**
- `LazyPdfButton({ report, idea })` renders a plain button. On click it does `await import('./PDFReport')`, generates the blob with `pdf(<Doc/>).toBlob()` and triggers the download. It shows "Preparing PDF…" while loading.

- [ ] **Step 1:** Implement. Run `npm run build -w client` and record the chunk list. Expected: the results route no longer preloads the `pdf` chunk (check `dist/index.html` modulepreload links and the Results chunk imports).
- [ ] **Step 2:** Manually: open a report, click Download PDF, and confirm a PDF downloads.
- [ ] **Step 3: Commit** `perf: load the PDF library only when exporting`

### Task 5: Docker

**Files:**
- Create: `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `.gitattributes`
- Modify: `.env.example` (note that Docker reads the same file; `PORT`)

**Interfaces:**
- **Dockerfile:**
  - stage `build`: `node:22-alpine`; `npm ci`; `npm run build`
  - stage `run`: `node:22-alpine`; `NODE_ENV=production`; `npm ci --omit=dev`; copy `server/` and `client/dist`; `VALIDATA_DB_PATH=/app/data/validata.db`; `EXPOSE 3001`; non-root `node` user owns `/app/data`
  - `HEALTHCHECK` with `wget -qO- localhost:3001/api/health`
  - `CMD ["node","server/index.js"]`
- **Compose:** service `validata`, `build: .`, `env_file: .env`, `ports: ["${PORT:-3001}:3001"]`, named volume `validata_data:/app/data`, `restart: unless-stopped`.
- **`.dockerignore`:** `node_modules`, `**/node_modules`, `client/dist`, `.env`, `*.db*`, `.git`.
- **`.gitattributes`:** `* text=auto`, `*.sh eol=lf`, `*.ps1 eol=crlf`.

- [ ] **Step 1:** `docker compose build && docker compose up -d`, then `curl -f localhost:3001/api/health` and `curl -f localhost:3001/`. Expected: both 200. Then `docker compose down && docker compose up -d`. Expected: history persists (the volume works). Image size < 250 MB. If the cloud proxy blocks the build, verify in Task 7.
- [ ] **Step 2: Commit** `feat: Docker image and compose setup`

### Task 6: Doctor scripts, README, CI

**Files:**
- Create: `scripts/doctor.ps1`, `scripts/doctor.sh`
- Modify: `README.md` (Getting Started), `.github/workflows/ci.yml`

**Interfaces:**
- Doctor checks, printing `OK` / `FIX <plain fix>` / `NOTE`:
  1. Node ≥ 22.13 or Docker present
  2. `.env` exists
  3. port 3001 (or `PORT`) free, or used by Validata
  4. `/api/health` reachable
  5. `ai`/`search` flags (a `NOTE` when false)
- README Getting Started:
  - **Option A, Docker:** copy `.env.example` to `.env`, then `docker compose up --build`, then open `http://localhost:3001`.
  - **Option B, Node 22.13+:** `npm install`, then `npm start`.
  - Keys are optional to start; add `GROQ_API_KEY` to run checks.
  - "If something fails: `scripts\doctor.ps1`."
- CI:
  - test job on Node 22: `npm ci`, `npm test`, `npm run build`
  - `docker` job: build, run, health check

- [ ] **Step 1:** Write the scripts and README; update CI. Push and confirm CI is green.
- [ ] **Step 2: Commit** `docs: simpler setup, doctor scripts and Docker CI`

### Task 7: Windows acceptance and PR

- [ ] **Step 1:** On the owner's Windows laptop, in a fresh folder:
  - Clone the branch. Without `.env`: `npm install && npm start`. Expected: the app opens and shows the "add GROQ_API_KEY" message on check; no native build happens.
  - Add the owner's keys, run a check, export a PDF.
  - Then `docker compose up --build`, and the same check through Docker.
  - Run `scripts\doctor.ps1`. Expected: all OK.
- [ ] **Step 2:** Open a PR `phase1/setup-speed` → `rebuild` titled `fix: reliable setup without native modules, Docker`. Include the bundle sizes before and after. **Owner signs off** on the Windows run before merge.
