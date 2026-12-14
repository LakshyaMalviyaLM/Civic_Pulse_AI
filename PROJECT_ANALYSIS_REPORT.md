# Civic Pulse AI — Complete Project Analysis & Technical Documentation

> **Document Scope & Verification Notice:** This report was generated strictly from static inspection of all files in `c:\Users\WELCOME\OneDrive\Desktop\Civic_Pulse_AI`. No existing source files were modified, no dependencies were installed or updated, and no runtime server or test suite was executed. Any aspect not present in the repository (such as production deployment infrastructure or external runtime credentials) is explicitly marked as **unverified** or **not implemented**.

---

## 1. Project Overview

- **Project Name:** **Civic Pulse AI** (`package.json` name: `civic-pulse-ai`, v1.0.0). Legacy/starter documentation in [PS.md](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/PS.md), [START-HERE.md](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/START-HERE.md), and [README.md](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/README.md) also references the earlier starter titles **City 311 Dashboard** and **Synapse_6**.
- **Purpose and Objectives:** Transform NYC 311 service-request extracts and live NYC Open Data 311 feeds into an explainable, evidence-backed municipal operations intelligence dashboard. It helps analysts prioritize unresolved backlogs, compare boroughs fairly, surface data-quality anomalies, simulate review-selection strategies, and generate grounded shift briefings.
- **Problem the Project Aims to Solve:** Morning-shift municipal operations analysts often receive large, uneven 311 CSV exports containing missing fields, invalid/anomalous timestamps, and skewed closure times. Raw volume counts alone can mislead analysts into prioritizing high-volume boroughs over desks with aging unresolved cases or data-quality caveats. Civic Pulse AI pairs deterministic statistical calculations with optional, strictly grounded AI explanations and live geographic context.
- **Target Users:** Municipal operations analysts, morning-shift supervisors, and civic data reviewers inspecting NYC 311 service requests.
- **Main Functionalities:**
  1. Interactive KPI overview and sortable/paginated Request Log with record-level evidence modal.
  2. Fair Borough Comparison (Volume, Unresolved Rate %, Median Close Time) and Daily Trend interactive SVG charts.
  3. Data Reliability & Scope Limits engine (partial-day detection, anomaly flagging, small-sample warnings `< 30`).
  4. Priority Unresolved Queue with deterministic age banding (`Critical`, `High`, `Medium`, `Recent`, `Unknown`).
  5. What-If Decision Simulator comparing three non-predictive review-selection strategies (`Oldest First`, `Age Threshold`, `Largest Agency Backlog`).
  6. Evidence-Linked Shift Report with deterministic synthesis, optional server-side Gemini AI explanation/recommendations, SQLite persistence, and client-side PDF export.
  7. AI Investigation Agent (multi-turn Q&A grounded strictly in deterministic active-view metrics and verified complaint IDs).
  8. NYC Live Intelligence Map (Leaflet + `leaflet.heat` + NYC Open Data Socrata 311 & Borough Boundaries).
- **Overall Project Scope:** A self-contained, zero-npm-dependency Node.js + Vanilla ES Module web application that operates in **full-stack mode** (`node server.js` with SQLite, Gemini API, and NYC Open Data proxy) and degrades gracefully to **local static mode** (deterministic CSV analytics, charts, simulator, and PDF export without backend features).

---

## 2. Technology Stack

| Layer / Category | Technology | Version / Spec | Where Used | Why Used |
|---|---|---|---|---|
| **Frontend Markup** | HTML5 | Semantic HTML + `<dialog>` | [index.html](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/index.html) | Defines the single-page dashboard shell, sidebar navigation, KPI cards, panels, forms, and modal record inspector. |
| **Frontend Styling** | CSS3 | Custom properties, Grid, Flexbox, `@media` queries | [style.css](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/style.css) | Warm-light theme (`#F5F2EA` background, `#252923` charcoal sidebar, emerald accents) and responsive layout across desktop, tablet, and mobile. |
| **Frontend Logic** | JavaScript (ES Modules) | Native browser ESM | [board.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/board.js), [counts.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/counts.js), [charts.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/charts.js), [csv.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/csv.js), [live-map.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live-map.js), [pdf.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/pdf.js) | Zero-build client-side CSV parsing, deterministic analytics, SVG rendering, Leaflet orchestration, and PDF generation. |
| **Mapping UI Libraries** | Leaflet & `leaflet.heat` | `1.9.4` / `0.2.0` (via `unpkg.com` CDN) | [index.html](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/index.html), [live-map.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live-map.js) | Renders interactive NYC borough choropleths, complaint category circle markers, and request density heatmaps. |
| **Backend Runtime** | Node.js | Built-in `node:http`, `node:fs`, `node:path`, `node:crypto`, `node:url` (`README.md` notes Node 24 / `v24.16.0`) | [server.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/server.js) | Zero-dependency HTTP server, static asset host, `.env` loader, and `/api/*` gateway. |
| **Database** | SQLite (`node:sqlite`) | `DatabaseSync` (Node built-in) | [store.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/store.js) | Local, file-backed (`WAL` mode) persistence for saved shift reports at `.data/shift_reports.db`. |
| **AI Integration** | Google Gemini API | `v1beta` REST (`generateContent`), default `gemini-3.5-flash-lite` | [gemini.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/gemini.js) | Server-side AI explanations for shift reports and multi-turn AI Investigation Agent with strict ID/number grounding. |
| **Civic Data APIs** | NYC Open Data (Socrata) | `erm2-nwe9` (311), `gthc-hcne` (Borough Boundaries) | [live311.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live311.js) | Fetches live-connected NYC 311 aggregates, recent coordinate-valid points, and official GeoJSON borough polygons. |
| **Basemap Tiles** | Esri ArcGIS World Dark Gray Base | REST tile service | [live-map.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live-map.js) | Dark geographic basemap underlaying the Leaflet overlays. |
| **Auth / Authorization** | None | — | — | Not implemented; all endpoints and views are unauthenticated. |
| **Build / Test Tools** | `npm` (`start` script only) | `package.json` (`"type": "module"`) | [package.json](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/package.json) | No bundler, transpiler, linter, or test framework is configured. |
| **Deployment** | Unverified / Not identifiable | — | — | No `Dockerfile`, CI/CD workflow, or cloud hosting config exists in the repository. |

---

## 3. Complete Project Architecture

### Architectural Overview

Civic Pulse AI follows a **hybrid client-heavy + thin Node.js gateway** architecture:

1. **Client-Side Analytical Core:** All CSV parsing (`csv.js`), metric aggregation, anomaly detection, priority banding, decision simulation, and deterministic shift-report synthesis (`counts.js`) execute in the browser. SVG charts (`charts.js`) and PDF 1.4 binary generation (`pdf.js`) also run locally without server round-trips.
2. **Backend API Gateway (`server.js`):** Serves static files with security filtering and exposes `/api/*` endpoints that:
   - Keep secrets (`GEMINI_API_KEY`, `SOCRATA_APP_TOKEN`) strictly on the server.
   - Enforce deterministic grounding on Gemini outputs (`gemini.js`).
   - Cache and aggregate NYC Open Data Socrata queries (`live311.js`).
   - Persist and retrieve shift reports in SQLite (`store.js`).
3. **Dual-Mode Resilience:** On startup, `board.js` probes `GET /api/health`. If the Node backend is absent (e.g., opened via `python -m http.server`), core CSV analytics, charts, simulator, and PDF export continue working locally while AI and SQLite features display clear status notices.

```mermaid
flowchart LR
    subgraph Browser["Browser (Client-Side ES Modules)"]
        UI["index.html + style.css"]
        Board["board.js\n(Controller & State)"]
        CSV["csv.js\n(CSV Parser)"]
        Counts["counts.js\n(Deterministic Engine)"]
        Charts["charts.js\n(SVG Charts)"]
        PDF["pdf.js\n(PDF 1.4 Generator)"]
        LiveMap["live-map.js\n(Leaflet Controller)"]
    end

    subgraph Server["Node.js Server (server.js)"]
        Static["Static File Server\n(Blocked root & DB files)"]
        API["/api/* Router"]
        GeminiMod["gemini.js\n(Prompt & Grounding Verifier)"]
        Live311["live311.js\n(Socrata Client + TTL Cache)"]
        Store["store.js\n(SQLite Report Store)"]
    end

    subgraph External["External Services & Storage"]
        DB[("SQLite\n.data/shift_reports.db")]
        GeminiAPI["Google Gemini API\n(v1beta generateContent)"]
        Socrata["NYC Open Data Socrata\n(erm2-nwe9 & gthc-hcne)"]
        Esri["Esri Tile Server\n(Dark Gray Basemap)"]
        SampleCSV["data/requests.csv\n(8,000 sample rows)"]
    end

    UI <--> Board
    UI <--> LiveMap
    Board --> CSV
    Board --> Counts
    Board --> Charts
    Board --> PDF
    Board -- "GET data/requests.csv" --> Static
    Static --> SampleCSV

    Board -- "/api/health\n/api/shift-report/ai\n/api/investigate\n/api/shift-reports" --> API
    LiveMap -- "/api/nyc311\n/api/nyc311/boundaries" --> API
    LiveMap -- "Map Tiles" --> Esri

    API --> GeminiMod --> GeminiAPI
    API --> Live311 --> Socrata
    API --> Store --> DB
```

### Data Flow & Separation of Datasets

- **Historical / Uploaded CSV Path:** `data/requests.csv` (or user-selected local `.csv`) $\rightarrow$ `csv.js` (`readRequests`) $\rightarrow$ `counts.js` (`prepare`) $\rightarrow$ `board.js` state (`requests`) $\rightarrow$ `render()` updates KPIs, charts, simulator, queue, reliability panel, shift report, and request log.
- **Live NYC 311 Map Path:** `live-map.js` $\rightarrow$ `GET /api/nyc311` & `GET /api/nyc311/boundaries` $\rightarrow$ `live311.js` (parallel Socrata SoQL queries + GeoJSON fetch, cached in-memory) $\rightarrow$ Leaflet layers + Borough Intelligence sidebar. The live dataset is **completely separate** from the bundled/uploaded CSV dataset.

---

## 4. Project Folder and File Structure

```text
Civic_Pulse_AI/
├── .gitignore                # Ignores __pycache__, .DS_Store, node_modules, .env*, .data/, *.db*, *.sqlite*
├── package.json              # Node ESM manifest ("type": "module", "start": "node server.js", 0 dependencies)
├── package-lock.json         # Lockfile v3 with zero external packages
├── index.html                # Single-page dashboard HTML shell, navigation, panels, <dialog>, Leaflet CDN links
├── style.css                 # Complete responsive warm-light stylesheet (2,249 lines)
├── board.js                  # Main frontend controller, state, DOM rendering, event handlers, API calls (2,232 lines)
├── counts.js                 # Deterministic analytics, reliability checks, priority queue, shift report, simulator (1,290 lines)
├── charts.js                 # Accessible interactive SVG bar charts for boroughs and daily trends (226 lines)
├── csv.js                    # RFC-style streaming state-machine CSV parser with column alias validation (95 lines)
├── live-map.js               # Leaflet map initialization, 4 map modes, borough detail panel, Esri tiles (63 lines)
├── pdf.js                    # Pure-JS WinAnsi PDF 1.4 binary generator for shift reports (341 lines)
├── server.js                 # Node.js HTTP server, .env loader, static file security, /api/* endpoints (359 lines)
├── gemini.js                 # Gemini API client, prompt builders, and strict ID/number/causal grounding checks (668 lines)
├── live311.js                # NYC Open Data Socrata client (erm2-nwe9, gthc-hcne) with in-memory TTL cache (124 lines)
├── store.js                  # SQLite persistence layer (node:sqlite) for shift_reports (316 lines)
├── data/
│   └── requests.csv          # Bundled NYC 311 sample extract (8,000 data rows + header, 7 columns)
├── README.md                 # Comprehensive project overview, setup instructions, and limitations
├── START-HERE.md             # Original starter instructions (Python static server quickstart)
├── DATA_SOURCE.md            # NYC Open Data attribution and extract methodology (4 days in Aug 2026)
├── PS.md                     # Original hackathon problem statement ("City 311 Dashboard")
├── DEVLOG.md                 # Historical developer notes ("Aditya's notes", Oct–Nov)
└── IDEAS.md                  # Historical backlog of feature ideas from starter phase
```

### Key File Dependencies
- `index.html` loads `style.css`, Leaflet/Heat from `unpkg.com`, and two entry ES modules: `board.js` and `live-map.js`.
- `board.js` imports from `csv.js`, `counts.js`, `charts.js`, and `pdf.js`, and calls backend endpoints exposed by `server.js`.
- `live-map.js` operates independently of `board.js`, using global `L` (Leaflet) and calling `/api/nyc311` and `/api/nyc311/boundaries`.
- `server.js` imports `gemini.js`, `store.js`, and `live311.js`.

---

## 5. Frontend Analysis

### Pages, Routes, and Navigation
Civic Pulse AI is a **single-page application** (`index.html`) with no client-side router. Navigation uses anchor links (`#overview`, `#shift-report`, `#investigation`, `#simulator`, `#priority`, `#borough-pulse`, `#analytics`, `#reliability`, `#records`) inside `.side-nav`, paired with an inline `<script type="module">` in `index.html` using `IntersectionObserver` to highlight the active section during scrolling.

### Components and Responsibilities
- **`board.js` (Dashboard Controller):**
  - Manages all application state (`requests`, `currentPage`, `sortField`, `sortDirection`, `boroughMetricMode`, `selectedDay`, `selectedAnomaly`, `showAllQueue`, `highlightedRecord`, `currentReportData`, `currentReportPayload`, `currentAiState`, `backendStatus`, `currentReopenedReport`, `investigationTurns`, `latestRenderSnapshot`, `latestSimulation`).
  - Orchestrates `render()`, which recomputes `visibleRows()`, updates 4 KPI cards, renders the Simulator, Shift Report, Investigation Panel, Borough Comparison chart, Daily Trend chart, Priority Queue, Data Reliability panel, and Request Log table.
- **`csv.js` (`readRequests`):**
  - Parses CSV text handling BOM (`\uFEFF`), quoted fields, escaped quotes (`""`), and CRLF/LF newlines.
  - Validates required columns via case-insensitive aliases (`Unique Key`/`unique_key`, `Created Date`/`created_date`, `Closed Date`/`closed_date`, `Agency`, `Problem`/`Complaint Type`/`complaint_type`, `Borough`, `Status`). Throws descriptive errors on missing/duplicate columns or mismatched field counts.
- **`counts.js` (Deterministic Analytics Engine):**
  - `prepare(rows)`: Parses US `MM/DD/YYYY [H:MM[:SS] AM/PM]` and ISO-8601 timestamps into UTC milliseconds (`createdStamp`, `closedStamp`), computes `elapsed` hours for valid `Closed` rows, flags anomalies (`hasInvalidCreated`, `hasInvalidClosed`, `hasClosedWhileOpen`, `hasClosedBeforeCreated`), and computes `ageHours` relative to the dataset `snapshotTimestamp(rows)` (the max valid created/closed timestamp).
  - `sampleWindow(rows)` & `buildComparisonLimits(...)`: Computes daily coverage spans, marks partial days (`spanHours < 20`), detects uneven coverage (`maxSpanHours - minSpanHours >= 2`), and warns on small borough samples (`< 30`).
  - `priorityQueue(rows, options)`: Groups unresolved requests by agency and assigns deterministic age bands (`Critical`: 30+ d, `High`: 7–<30 d, `Medium`: 1–<7 d, `Recent`: <1 d, `Unknown`: missing/invalid date).
  - `buildShiftReport(...)`: Synthesizes 5 deterministic findings (`scope`, `backlog`, `turnaround`, `boroughs`, `caveats`) with interactive evidence actions.
  - `buildInvestigationContext(...)`: Packages deterministic stats, top unresolved problems, longest median problems, and up to 24 `supportingRecords` (prioritizing entities mentioned in the user's question) as `allowedIds` for Gemini grounding.
  - `simulateDecisionStrategies(rows, options)`: Evaluates 3 hypothetical review slices (`oldestFirst`, `ageThreshold`, `largestAgency`), computes pairwise overlaps, unique counts, and agency/borough/category distributions.
- **`charts.js` (`boroughChart`, `dayChart`):**
  - Generates accessible `<svg>` horizontal bar charts (boroughs) and vertical bar charts (latest 20 days) with keyboard-accessible (`tabindex="0"`, `role="button"`, `Enter`/`Space`) bar hit-targets that toggle filters.
- **`live-map.js`:**
  - Initializes a Leaflet map centered on NYC (`[40.71, -73.91]`, zoom `10`) with Esri Dark Gray Base tiles.
  - Supports 4 modes: `density` (heatmap via `L.heatLayer`, falling back to circle markers if `L.heatLayer` is absent), `borough` (choropleth by total volume), `unresolved` (choropleth by non-Closed %), and `category` (color-coded circle markers with complaint-type filter).
  - Clicking a borough polygon populates `#live-detail` with live aggregates, median closure time, leading agency, and top 3 complaint categories.
- **`pdf.js` (`generateShiftReportPdf`):**
  - Constructs a valid multi-page `%PDF-1.4` binary (`Uint8Array`) using Type1 `Helvetica` and `Helvetica-Bold` fonts with WinAnsi sanitization, word wrapping, automatic pagination, and running footers.

### Forms, Interactions, and Responsive Design
- **Forms:** `#filters` (Borough, Problem, Clear), `#upload` (CSV file picker), `#investigation-form` (question input max 500 chars), `#sim-form` (`Oldest First N` 1–500, `Age Threshold days` 0–3650, `Largest Agency Limit N` 1–500, `Include simulation` checkbox), `#queue-agency` & `#queue-band` dropdowns, and `#live-range` (`7d`/`30d`) & `#live-category`.
- **Modal:** `<dialog id="record-dialog">` displays full record fields and data-quality flags when clicking any request ID or "Inspect" button.
- **Responsive Breakpoints (`style.css`):** Adapts at `1120px` (2-col KPIs, 1-col reliability), `1080px` (1-col simulator cards), `960px` (collapses 244px sticky sidebar into a sticky top horizontal scrolling nav bar), `820px` (stacks charts and map/detail panel), `780px` (1-col simulator controls), `660px`, `520px`, `440px` (1-col KPIs), plus `@media (prefers-reduced-motion: reduce)`.

---

## 6. Backend Analysis

### Server Architecture (`server.js`)
- Built on `node:http` (`createAppServer(options)`), allowing dependency injection (`store`, `geminiRequestFn`, `geminiInvestigateFn`) for testability.
- Loads `.env` via `loadLocalEnv(rootDir)` supporting UTF-8/UTF-16LE, BOM stripping, `export ` prefix, and quoted values without overwriting existing `process.env` values.
- Binds to `HOST` (default `127.0.0.1`) and `PORT` (default `3000`); when using default host, also attempts to bind IPv6 `::1` on the same port.
- Implements graceful `SIGINT`/`SIGTERM` shutdown closing `reportStore` and HTTP servers.
- Enforces `1 MB` (`MAX_BODY_BYTES`) limit on JSON request bodies (`413` on overflow, `400` on empty/malformed JSON).
- Static file serving (`serveStatic`) rejects `..`, dotfiles/dot-segments, `node_modules`, `.db`/`.sqlite*` files, `protectedDbFiles`, and `BLOCKED_ROOT_FILES` (`package.json`, `package-lock.json`, `server.js`, `gemini.js`, `store.js`).

### Verified API Endpoints

| API Endpoint | HTTP Method | Purpose | Request Parameters | Response |
|---|---|---|---|---|
| `/api/health` | `GET` | Reports backend availability, Gemini key/model configuration, and SQLite connection status. | None | `200`: `{ ok: true, backend: "node", gemini: { configured, model }, database: { ok, configured, connected, engine, error? } }` |
| `/api/nyc311` | `GET` | Fetches and aggregates live NYC 311 data from Socrata (`erm2-nwe9`) with TTL caching. | Query: `range` (`7d` \| `30d`), `category` (string, max 120 chars), `from` (date), `to` (date), `refresh` (`1` to bypass cache) | `200`: `{ ok: true, source, range, refreshedAt, sourceUpdatedAt, stats[], points[], pointLimit: 2500, pointCountReturned, locatedRecordCount, missingCoordinateCount, pointsTruncated, cached }` \| `400`/`502`/`503`/`504`: `{ ok: false, error }` |
| `/api/nyc311/boundaries` | `GET` | Fetches official NYC borough boundary GeoJSON (`gthc-hcne`) with TTL caching. | Query: `refresh` (`1` to bypass cache) | `200`: `{ ok: true, source, geojson, refreshedAt, cached }` \| `502`/`504`: `{ ok: false, error }` |
| `/api/shift-report/ai` | `POST` | Generates grounded Gemini executive overview, finding explanations, and recommendations for a deterministic shift report. | JSON body: `{ datasetIdentity, snapshotLabel, scopeLabel, filterScope, items[], evidenceRecords[], limits[] }` | `200`: `{ ok: true, configured, grounded: true, model, statusCode: 200, analysis }` \| `400`/`422`/`502`/`503`: `{ ok: false, configured, grounded: false, model, statusCode, error }` |
| `/api/investigate` | `POST` | Runs the AI Investigation Agent against active deterministic context and conversation history. | JSON body: `{ question (1–1000 chars), context: { scope, stats, ... }, history[] (last 6 turns used) }` | `200`: `{ ok: true, configured, grounded: true, emptyView?, model, statusCode: 200, investigation }` \| `400`/`422`/`502`/`503`: `{ ok: false, error, ... }` |
| `/api/shift-reports` | `GET` | Lists saved shift reports from SQLite ordered newest-first. | Query: `limit` (clamped 1–50, default 20) | `200`: `{ ok: true, configured, connected, engine: "sqlite", statusCode: 200, reports[] }` \| `503`: `{ ok: false, error, ... }` |
| `/api/shift-reports` | `POST` | Validates (`findings.length > 0`) and persists a shift report document to SQLite. | JSON body: shift report document (`datasetIdentity`, `scopeLabel`, `snapshotLabel`, `findings[]`, `evidence[]`, `recommendations[]`, `aiStatus`, `limits[]`, `footnote`, `textSummary`, optional `simulation`) | `201`: `{ ok: true, configured, persisted: true, engine: "sqlite", statusCode: 201, report }` \| `400`/`503`: `{ ok: false, persisted: false, error }` |
| `/api/shift-reports/:id` | `GET` | Retrieves a single saved shift report by `reportId`. | Path param: `:id` (e.g., `RPT-YYYYMMDDHHMMSS-XXXX`) | `200`: `{ ok: true, configured, connected, engine: "sqlite", statusCode: 200, report }` \| `400`/`404`/`503`: `{ ok: false, error }` |

### AI Grounding & Validation (`gemini.js`)
- Forces `responseMimeType: "application/json"` and `temperature: 0.2`.
- **`verifyGroundedAiOutput`:** Verifies JSON structure, rejects any `#<id>` reference or `citedIds` entry not present in `allowedIds`, and rejects unknown `findingId` values (`422` on hallucination).
- **`verifyGroundedInvestigationOutput`:** In addition to ID verification, runs `assertGroundedTextNumbers` (extracts all numbers from `answer`, `findings`, and `limitations`—excluding dates, times, `#IDs`, and `"311"`—and verifies every number exists in `collectAllowedNumbers(context)`) and `assertNoUnsupportedCausalAssertions` (blocks unnegated claims of `"caused by"`, `"staffing shortage"`, `"sla breach"`, `"sla violation"`, `"same physical address"`, etc.).

---

## 7. Database Analysis

- **Database Technology:** SQLite via Node.js built-in `node:sqlite` (`DatabaseSync`).
- **Location & Pragmas:** Defaults to `.data/shift_reports.db` (configurable via `SQLITE_DB_PATH`, including `:memory:`). Configured with `PRAGMA journal_mode = WAL`, `PRAGMA synchronous = NORMAL`, and `PRAGMA busy_timeout = 5000`.
- **Schema & Operations (`store.js`):** Uses a document-oriented single-table design where indexed metadata columns sit alongside the full serialized JSON report in `payload_json`.

```mermaid
erDiagram
    SHIFT_REPORTS {
        TEXT report_id PK "Generated: RPT-YYYYMMDDHHMMSS-HEX4"
        TEXT created_at "ISO-8601 UTC timestamp"
        TEXT dataset_identity "Source CSV name or label"
        TEXT scope_label "Filtered or full extract summary"
        TEXT snapshot_label "Deterministic max timestamp"
        TEXT payload_json "Full normalized report JSON"
    }
```

- **Index:** `idx_shift_reports_created_at ON shift_reports (created_at DESC)`.
- **Validation:** `normalizeReportDocument(payload)` requires `findings` to be a non-empty array; other fields are coerced with safe defaults. All SQL queries use prepared statements (`insert`, `list`, `getById`).

---

## 8. Authentication and Security

- **Registration / Login / Logout / Session Management / RBAC:** **Not implemented.** There are no user accounts, passwords, sessions, JWTs, or role-based access controls.
- **Implemented Security Practices:**
  - **Secret Isolation:** `GEMINI_API_KEY` and `SOCRATA_APP_TOKEN` are read strictly on the server via `process.env` / `.env` and never sent to the browser.
  - **Static File Hardening (`server.js`):** Blocks path traversal (`..`), dotfiles (`.env`, `.git`, `.data`), `node_modules`, `.db`/`.sqlite*` files, and core server files (`server.js`, `gemini.js`, `store.js`, `package.json`, `package-lock.json`).
  - **Security Headers:** Sets `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer` on static and JSON responses, plus `Cache-Control: no-store` on API responses.
  - **XSS Mitigation:** Frontend DOM rendering predominantly uses `textContent` and `createElement`; the single HTML tooltip string in `live-map.js` escapes `<`, `>`, `&`, `"`, `'` via `escapeHtml()`.
  - **SQL Injection Prevention:** All SQLite queries use parameterized prepared statements.
- **Potential Security Weaknesses:**
  1. **Unauthenticated Endpoints:** Anyone who can reach the server can invoke `/api/shift-report/ai` and `/api/investigate` (consuming Gemini API quota) or write arbitrary reports to `/api/shift-reports`.
  2. **No Rate Limiting:** No per-IP or global rate limiting exists on AI, Socrata, or database write endpoints.
  3. **Incomplete Static Blocklist:** `BLOCKED_ROOT_FILES` in `server.js` omits `live311.js` (so `/live311.js` is served as static JS, though it contains no secrets).
  4. **Missing CSP Header:** No `Content-Security-Policy` header is set.
  5. **Missing SRI on `leaflet.heat`:** In `index.html`, `leaflet.css` and `leaflet.js` include `integrity` hashes, but `leaflet.heat@0.2.0` from `unpkg.com` does not.

---

## 9. Complete Feature Documentation

| Feature | Purpose | How It Works | Frontend Files | Backend / DB / API | Status |
|---|---|---|---|---|---|
| **CSV Loader & Sample Dataset** | Load 8,000-row sample or user CSV | Fetches `data/requests.csv` on load or reads `<input type="file">`; validates 7 columns and parses timestamps | `board.js`, `csv.js`, `counts.js` | Static `data/requests.csv` | **Fully Implemented** |
| **KPI Overview Cards** | Summarize active view metrics | Computes Matching requests, Unresolved count & %, Mean & Median valid Closed hours | `board.js`, `counts.js`, `index.html` | None | **Fully Implemented** |
| **Fair Borough Comparison & Daily Trend** | Compare boroughs & daily volume | Renders interactive SVG bar charts; clicking bars toggles Borough or Day filters | `board.js`, `counts.js`, `charts.js` | None | **Fully Implemented** |
| **Data Reliability & Scope Limits** | Surface coverage gaps & anomalies | Detects partial days (`<20h`), uneven spans, small samples (`<30`), and 6 anomaly filters | `board.js`, `counts.js`, `index.html` | None | **Fully Implemented** |
| **Priority Unresolved Queue** | Triage open cases by age & agency | Assigns 5 age bands relative to snapshot timestamp; filters by Agency/Band; locates in log | `board.js`, `counts.js`, `index.html` | None | **Fully Implemented** |
| **Request Log & Record Inspector** | Inspect & sort individual rows | Paginated (12/page), sortable (`Created`, `Status`, `Close time`), `<dialog>` modal | `board.js`, `index.html` | None | **Fully Implemented** |
| **What-If Decision Simulator** | Compare 3 review-selection rules | Evaluates `Oldest First`, `Age Threshold`, `Largest Agency Backlog` & overlaps | `board.js`, `counts.js`, `index.html` | Optional inclusion in `/api/shift-reports` & PDF | **Fully Implemented** |
| **Evidence-Linked Shift Report** | Deterministic operational brief | Generates 5 findings with clickable evidence buttons; supports clipboard copy & PDF export | `board.js`, `counts.js`, `pdf.js` | Optional Gemini & SQLite | **Fully Implemented** |
| **Gemini Shift Explanation** | AI narrative & recommendations | Sends deterministic findings/records to Gemini; validates cited IDs | `board.js` | `server.js`, `gemini.js` (`POST /api/shift-report/ai`) | **Fully Implemented** (requires `GEMINI_API_KEY`) |
| **AI Investigation Agent** | Multi-turn grounded Q&A | Sends question, deterministic context (24 records max), and last 6 turns; verifies IDs, numbers, causal claims | `board.js`, `counts.js` | `server.js`, `gemini.js` (`POST /api/investigate`) | **Fully Implemented** (requires `GEMINI_API_KEY`) |
| **Shift Report Persistence** | Save & reopen historical reports | Saves JSON report to SQLite; lists last 15; reopens findings, AI recs, and PDF export | `board.js`, `pdf.js` | `server.js`, `store.js` (`/api/shift-reports*`), SQLite | **Fully Implemented** |
| **NYC Live Intelligence Map** | Live geographic 311 visualization | Leaflet map with 4 modes (`density`, `borough`, `unresolved`, `category`) & borough detail panel | `live-map.js`, `index.html` | `server.js`, `live311.js` (`/api/nyc311*`), Socrata, Esri | **Fully Implemented** |
| **Starter Backlog Ideas (`IDEAS.md`)** | Weekly change callout, address clustering | Listed in `IDEAS.md` (notes from starter phase); address clustering is explicitly out-of-scope in bundled CSV (no street addresses) | — | — | **Unimplemented** |

---

## 10. Third-Party Integrations

1. **Google Gemini API (`generativelanguage.googleapis.com/v1beta`)**
   - **Purpose:** Generates structured JSON explanations/recommendations for shift reports and answers analyst investigation questions.
   - **Where Used:** Server-side only in [gemini.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/gemini.js) via `POST /api/shift-report/ai` and `POST /api/investigate`.
   - **Communication:** Native `fetch()` `POST` with `x-goog-api-key` header, `20s` `AbortController` timeout, `temperature: 0.2`, `responseMimeType: "application/json"`.
   - **Configuration:** `GEMINI_API_KEY` (required for AI features), `GEMINI_MODEL` (optional, defaults to `gemini-3.5-flash-lite`).

2. **NYC Open Data — Socrata API (`data.cityofnewyork.us`)**
   - **Purpose:** Live 311 service requests (`erm2-nwe9`) and official NYC borough boundary GeoJSON (`gthc-hcne`).
   - **Where Used:** Server-side only in [live311.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live311.js) via `GET /api/nyc311` and `GET /api/nyc311/boundaries`.
   - **Communication:** Native `fetch()` `GET` with SoQL `$select`/`$where`/`$group`/`$order`/`$limit` parameters (8 parallel requests + metadata request for `/api/nyc311`, `15s` timeout), cached in-memory with configurable TTL (`NYC311_CACHE_SECONDS`, min 30s, default 300s).
   - **Configuration:** Optional `SOCRATA_APP_TOKEN` (`X-App-Token` header) to avoid public rate limits.

3. **Esri ArcGIS World Dark Gray Base Tiles (`server.arcgisonline.com`)**
   - **Purpose:** Basemap tiles for the Leaflet map.
   - **Where Used:** Client-side in [live-map.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live-map.js).
   - **Configuration:** None required.

4. **Leaflet (`1.9.4`) & `leaflet.heat` (`0.2.0`) via `unpkg.com` CDN**
   - **Purpose:** Interactive map rendering and heatmap layer.
   - **Where Used:** Loaded via `<link>` / `<script defer>` in [index.html](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/index.html) and consumed in [live-map.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live-map.js).

---

## 11. Application Workflow

### User Journey & Core Workflows

1. **Application Entry:** User opens `http://localhost:3000/`. `board.js` fetches `data/requests.csv`, parses it via `csv.js`, prepares deterministic fields via `counts.js`, and renders all dashboard sections. Concurrently, `board.js` checks `GET /api/health` and loads SQLite report history (`GET /api/shift-reports?limit=15`), while `live-map.js` fetches `/api/nyc311` and `/api/nyc311/boundaries`.
2. **Filtering & Exploration:** Selecting a Borough, Problem, chart bar (Day/Borough), or Reliability Anomaly updates `visibleRows()` and re-renders KPIs, charts, Simulator, Shift Report, Priority Queue, and Request Log.
3. **AI Investigation & Shift Report Flow:**

```mermaid
sequenceDiagram
    actor Analyst
    participant UI as board.js (Client)
    participant API as server.js (Node)
    participant Gemini as gemini.js -> Gemini API
    participant SQLite as store.js -> SQLite

    Analyst->>UI: Click "Explain with Gemini" or submit Investigation question
    UI->>UI: Build deterministic context/payload (counts.js)
    UI->>API: POST /api/shift-report/ai or /api/investigate
    API->>Gemini: Forward context + strict JSON schema prompt
    Gemini-->>API: Candidate JSON response
    API->>Gemini: Verify allowedIds, numbers, and causal claims
    alt Grounding passes
        API-->>UI: 200 OK (grounded: true, verified JSON)
        UI-->>Analyst: Render explanation + clickable #ID evidence chips
    else Grounding fails
        API-->>UI: 422 Unprocessable Entity (error message)
        UI-->>Analyst: Show error; preserve deterministic report
    end

    Analyst->>UI: Click "Save report" or "Export PDF"
    alt Save report
        UI->>API: POST /api/shift-reports
        API->>SQLite: INSERT INTO shift_reports
        SQLite-->>UI: 201 Created (RPT-...)
    else Export PDF
        UI->>UI: generateShiftReportPdf() -> Download .pdf
    end
```

---

## 12. Environment and Project Setup

### Prerequisites & Software
- **Node.js 24+** (required for built-in `node:sqlite` `DatabaseSync`; `README.md` notes verification on `v24.16.0`).
- **npm** (for `npm start`; zero external packages to install).
- **Internet access** (required only for live NYC Open Data, Gemini API, Esri tiles, and `unpkg.com` Leaflet CDN).
- **Python 3.10+** (optional; documented in `START-HERE.md` for static-only mode without backend APIs).

### Environment Variables (`.env` in project root)
| Variable | Required | Default | Purpose |
|---|---|---|---|
| `GEMINI_API_KEY` | Optional (required for AI) | None | Google Gemini API key used server-side by `gemini.js`. |
| `GEMINI_MODEL` | Optional | `gemini-3.5-flash-lite` | Gemini model ID for `generateContent`. |
| `SOCRATA_APP_TOKEN` | Optional | None | NYC Open Data Socrata `X-App-Token` for higher rate limits. |
| `NYC311_CACHE_SECONDS` | Optional | `300` (min `30`) | In-memory TTL cache duration in seconds for `/api/nyc311*`. |
| `PORT` | Optional | `3000` | HTTP server listening port (also supports `--port <n>` CLI flag). |
| `HOST` | Optional | `127.0.0.1` | HTTP server bind host. |
| `SQLITE_DB_PATH` | Optional | `.data/shift_reports.db` | Custom file path or `:memory:` for SQLite report persistence. |

### Commands
- **Install dependencies:** `npm install` (optional; no third-party dependencies exist in `package.json`).
- **Start full-stack server:** `npm start` or `node server.js` (serves at `http://localhost:3000/`).
- **Static-only fallback (no AI/SQLite/live proxy):** `python -m http.server 8000 --bind 127.0.0.1` (per `START-HERE.md`).
- **Build / Test commands:** None configured in `package.json` (no build step; no automated test suite present in repository).
- **Database setup:** Automatic on first `store.js` access (`CREATE TABLE IF NOT EXISTS shift_reports ...`).

---

## 13. Existing Issues and Technical Debt

| # | Issue / Debt | Location | Potential Impact | Suggested Improvement |
|---|---|---|---|---|
| 1 | **`live311.js` not in `BLOCKED_ROOT_FILES`** | [server.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/server.js#L26-L32) | Server-side module `live311.js` can be fetched via HTTP `GET /live311.js` (no secrets inside, but exposes server logic). | Add `"live311.js"` to `BLOCKED_ROOT_FILES`. |
| 2 | **Unbounded in-memory `CACHE` Map** | [live311.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live311.js#L5-L13) | Expired entries are only deleted when the same `cacheKey` is read again; varying `from`/`to`/`category` queries can grow memory indefinitely. | Add periodic pruning or a max-entry LRU/size cap. |
| 3 | **Large monolithic controller (`board.js`)** | [board.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/board.js) (2,232 lines) | Mixes global state, DOM builders, API clients, simulator UI, report UI, and investigation chat in one file, making maintenance harder. | Split into focused ES modules (e.g., `state.js`, `report-ui.js`, `investigation-ui.js`, `simulator-ui.js`, `table-ui.js`). |
| 4 | **No automated test suite** | [package.json](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/package.json) | Regressions in `counts.js`, `gemini.js` grounding regexes, `csv.js`, `store.js`, or `server.js` cannot be caught automatically. | Add tests using Node's built-in `node:test` and `node:assert` (`npm test`). |
| 5 | **No authentication or rate limiting on `/api/*`** | [server.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/server.js#L168-L312) | If exposed beyond `127.0.0.1`, any client can exhaust Gemini quota or spam SQLite inserts. | Add rate limiting and auth middleware before any non-local deployment. |
| 6 | **Missing SRI `integrity` on `leaflet.heat`** | [index.html](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/index.html#L11) | Supply-chain risk if `unpkg.com` serves a compromised `leaflet-heat.js`. | Add `integrity="sha..."` SRI hash or vendor Leaflet assets locally. |
| 7 | **Stale documentation/UI text** | [index.html](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/index.html#L68), [README.md](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/README.md#L93) | Sidebar footer says `"Local browser analysis · No external API"` despite live NYC 311 & Gemini integration; `README.md` uses `Synapse_6/` instead of `Civic_Pulse_AI/`. | Update sidebar footer and `README.md` paths. |
| 8 | **Category dropdown in Live Map limited to top 3 per borough** | [live-map.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live-map.js#L51) | `#live-category` only lists `topCategories` (top 3 per borough), omitting other complaint types present in the 30-day window. | Return a broader distinct category list from `live311.js` or allow free-text/full-list selection. |
| 9 | **PDF character replacement & fixed width heuristic** | [pdf.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/pdf.js#L9-L42) | Non-WinAnsi Unicode characters outside the small map become `" "`; `avgCharWidth = fontSize * 0.51` can cause minor line-wrapping inaccuracies. | Expand character mapping or use a dedicated PDF library if richer typography is needed. |
| 10 | **Minimal schema validation on `POST /api/shift-reports`** | [store.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/store.js#L16-L47) | `normalizeReportDocument` only checks `findings.length > 0`; malformed nested items are stored as-is in `payload_json`. | Validate item schemas and add report deletion/retention management if needed. |

---

## 14. Current Project Status

- **Completed:** Full client-side analytics dashboard (`counts.js`, `charts.js`, `csv.js`, `board.js`), Data Reliability engine, Priority Queue, What-If Decision Simulator, PDF 1.4 export (`pdf.js`), Node.js API server (`server.js`), SQLite report persistence (`store.js`), Gemini AI shift explanation & Investigation Agent with strict deterministic grounding (`gemini.js`), and NYC Live Intelligence Map (`live-map.js`, `live311.js`).
- **Partially Completed:** Documentation consistency (`README.md` vs legacy `START-HERE.md`/`PS.md`/`DEVLOG.md`/`IDEAS.md`).
- **Missing:** Automated tests, authentication/authorization, rate limiting, `DELETE` endpoint for saved reports, and deployment/CI configuration.
- **Stable Modules:** `csv.js`, `counts.js`, `charts.js`, `pdf.js`, `store.js`, `gemini.js` (all well-structured with clear boundaries and defensive checks).
- **Modules Requiring Care:** `board.js` (large monolith) and `live311.js` (unbounded cache map, external Socrata dependency).
- **Blockers to Future Development:** None in the codebase; requires Node.js 24+ (for `node:sqlite`) and a `GEMINI_API_KEY` to test AI endpoints locally.

---

## 15. Recommendations for Future Development

### High Priority
1. **Add Automated Test Suite (`node:test`):** Cover `counts.js` calculations, `csv.js` edge cases, `gemini.js` grounding assertions, `store.js` SQLite CRUD (`:memory:`), and `server.js` routing/static security.
2. **Harden `server.js` & `live311.js`:** Add `live311.js` to `BLOCKED_ROOT_FILES`, add cache eviction to `live311.js`, and add basic rate limiting + `Content-Security-Policy` headers before any shared/public hosting.
3. **Refactor `board.js`:** Split the 2,232-line controller into smaller ES modules by feature area to reduce merge conflicts and cognitive load.

### Medium Priority
4. **Report Management Enhancements:** Add `DELETE /api/shift-reports/:id` and pagination/search to SQLite report history.
5. **Improve Live Map Category Filtering:** Expose full distinct complaint types from Socrata in `live311.js` rather than only top 3 per borough.
6. **Add SRI or Local Vendoring for `leaflet.heat`:** Ensure all third-party CDN scripts have integrity hashes or are served locally.

### Low Priority
7. **Clean Up Legacy Starter Docs & Copy:** Align `index.html` footer and `README.md` folder references, and archive or clearly label `START-HERE.md`, `PS.md`, `DEVLOG.md`, and `IDEAS.md` as historical starter artifacts.
8. **Optional Auth / Multi-User Support:** If deployed for a team beyond `localhost`, add authentication and per-user/team audit trails.

---

## 16. Developer Handover Summary

- **What the Project Does:** Civic Pulse AI is a municipal 311 operations dashboard that analyzes bundled/uploaded 311 CSV extracts deterministically in the browser, overlays live NYC 311 data on an interactive Leaflet map, simulates review-selection strategies, and uses server-side Gemini AI (strictly verified against deterministic numbers and IDs) plus SQLite to produce and archive evidence-linked shift reports and PDFs.
- **How the Codebase Is Organized:** Flat root directory of ES Modules (`*.js`), `index.html`, `style.css`, and `data/requests.csv`. Zero third-party npm packages are used.
- **Most Important Files:**
  - [counts.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/counts.js): Core deterministic math, anomalies, priority queue, shift report builder, investigation context, and simulator.
  - [board.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/board.js): Main frontend controller connecting DOM, state, `counts.js`, `charts.js`, `pdf.js`, and backend `/api/*`.
  - [server.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/server.js): HTTP server, static security, and API router.
  - [gemini.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/gemini.js): Prompt construction and strict anti-hallucination verification.
  - [store.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/store.js) & [live311.js](file:///c:/Users/WELCOME/OneDrive/Desktop/Civic_Pulse_AI/live311.js): SQLite persistence and Socrata live data client.
- **What to Understand & Precautions Before Modifying:**
  - **Deterministic Grounding Contract:** `gemini.js` rejects any AI response citing an ID not in `allowedIds` or (for Investigation) any number not in `collectAllowedNumbers(context)` or any unnegated causal phrase. Changing `counts.js` output shapes or `board.js` payload builders directly affects `gemini.js` validation.
  - **Dual-Mode Compatibility:** Keep client-side CSV analytics, charts, simulator, and `pdf.js` working without requiring the Node backend.
  - **Node Version Requirement:** `store.js` imports `node:sqlite`, which requires a modern Node.js runtime (e.g., Node 24+).
  - **Separate Datasets:** Never merge `data/requests.csv` metrics with `live311.js` metrics; they represent different time windows and schemas.

---

## 17. Final Technical Assessment

| Dimension | Rating | Justification |
|---|---|---|
| **Architecture Quality** | **Strong** | Clean separation between deterministic client-side analytics (`counts.js`), thin server-side secret/cache/persistence gateway (`server.js`), and graceful static-mode fallback. |
| **Code Quality** | **Good** | Backend modules (`server.js`, `gemini.js`, `store.js`, `live311.js`) and `counts.js`/`pdf.js`/`charts.js` are clean, defensive, and well-structured; dragged down mainly by `board.js` growing into a 2,232-line monolith. |
| **Maintainability** | **Moderate** | Zero external npm dependencies reduce supply-chain/upgrade churn, but lack of automated tests and the size of `board.js` increase regression risk during refactors. |
| **Scalability** | **Moderate (Local / Small-Team)** | Client-side in-memory CSV processing and single-file SQLite (`WAL` mode) work well for extracts of thousands of rows and local/single-instance usage, but are not designed for multi-million-row datasets or horizontally scaled multi-node deployments. |
| **Security** | **Good for Localhost / Needs Hardening for Public Hosting** | Server-side secret isolation, static file blocklists, parameterized SQLite, and XSS-safe DOM APIs are well implemented; lacks auth, rate limiting, and CSP for public internet exposure. |
| **Performance** | **Good** | In-memory TTL caching on Socrata calls, parallel SoQL queries, and fast client-side DOM/SVG rendering; `live311.js` point payloads are capped at 2,500 records. |
| **Development Readiness** | **High (for Local Extension)** | Runs immediately with `node server.js` on Node 24+ with zero `npm install` overhead; adding a `node:test` suite is the primary prerequisite before major feature work. |
