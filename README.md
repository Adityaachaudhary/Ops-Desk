# OpsDesk - Operations Intelligence for Warehousing & Logistics

An agentic operations desk for e-commerce fulfilment: one small web app, three independent automations that take over repetitive back-office checks and **flag what they are unsure about instead of guessing**. Each module has its **own README** with approach, assumptions, test data, limitations and improvements:

| Module | Package | README |
|---|---|---|
| Parcel Intelligence - parcel scanner images -> shipment data (OCR + computer vision) | `app/parcel/` | [`app/parcel/README.md`](app/parcel/README.md) |
| Compliance Check - wagesheet vs PF/ESIC ECR reconciliation | `app/compliance/` | [`app/compliance/README.md`](app/compliance/README.md) |
| FC P&L Monitor - daily fulfilment-centre P&L monitoring & alert digests | `app/pnl/` | [`app/pnl/README.md`](app/pnl/README.md) |

For the full application design, request lifecycle, persistence model, integrations, and per-module processing flows, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

**Tech stack:** Python, FastAPI, Jinja2, SQLite (WAL) job queue with background workers, RapidOCR / Tesseract, OpenCV, pdfplumber, openpyxl, rapidfuzz, SMTP / Slack webhooks, optional Gemini for insight phrasing, pytest.

## Run it (about 10 minutes, free, no API keys)
```bash
git clone https://github.com/Adityaachaudhary/Ops-Desk.git && cd Ops-Desk
python3 -m venv .venv && . .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements.txt                             # everything incl. parcel-module libs (RapidOCR + OpenCV; Tesseract optional fallback)
#   Compliance + P&L only?  pip install -r requirements-core.txt (no OpenCV; Tesseract is optional for scanned ECRs)
# OCR engines: the parcel module uses RapidOCR (bundled models via requirements) for scanner-overlay text and can fall back to Tesseract when available; physical-label OCR fallback and scanned/image-only ECR PDF pages need the Tesseract OS binary:
#   Ubuntu/Debian: sudo apt install tesseract-ocr    macOS: brew install tesseract    Windows: `winget install UB-Mannheim.TesseractOCR` (or the UB-Mannheim installer), then add `C:\Program Files\Tesseract-OCR` to PATH and restart the terminal
uvicorn app.main:app --port 8000                            # or ./run.sh  /  run.bat
```
Open **http://localhost:8000**. Every module has a **"Run sample"** button, so you can see results in one click, and each module accepts your own files.
Tests: `python -m pytest` (suite covering parcel field parsing/scene checks/OCR fallbacks, compliance matching and scanned-PDF OCR, P&L rules and inbox watching, a 1,500-employee multi-page ECR scale test, and API end-to-end with bad inputs).

## Design goals and how they are met
| Goal | Where / how |
|---|---|
| Web app a non-technical user can operate | HTML/CSS pages (Jinja2, no build step): drag-and-drop upload, progress, results tables with filters, download buttons. |
| Large batch must not freeze the screen; leave and come back | Upload only saves files + creates a **job row** and returns at once. A SQLite-backed worker (`app/core/jobs.py`) processes it; the page polls progress. Jobs and results persist, are listed under *All jobs*, and **survive page reloads and server restarts** (interrupted jobs are re-queued on start). Failed jobs have a Retry button. |
| Bad input -> clear message, no crash | Validation at upload (empty, wrong type, corrupt, wrong slot) and inside jobs (`UserInputError` -> readable text). Unhandled errors render an error page, are logged, and never kill the worker thread. Each module has a "Bad input" section in its README, and `tests/test_api.py` checks it. |
| One app, independent modules | **Combined** into one app, with hard module boundaries (below). |
| No secrets in repo; optional integrations | Credentials are read from process environment variables; `.env.example` documents example values but is not loaded automatically. Sample workflows run without external API keys. |

## Isolation between the modules
* Each module lives in its own package and provides a router, a `CASE_TYPE`, and a `handle(job, ctx)` worker function. `app/main.py` imports them one by one inside `try/except`; a module that fails to import shows as **disabled** in the sidebar and the other successfully imported modules keep working.
* **OCR remains lazy.** The parcel module reads scanner overlays primarily with RapidOCR (bundled models) and can fall back to the Tesseract OS binary when needed/available (physical-label OCR fallback currently uses Tesseract when present). It can run without the Tesseract OS binary when RapidOCR is available, but the compliance module uses Tesseract for image-only PDF pages. The P&L module does not use OCR. Text-based ECR PDFs and the other modules keep working without the Tesseract OS binary.
* The shared core (`app/core/`) provides configuration, SQLite persistence, the job queue and upload validation; module-specific processing stays in each package. The common core is covered by API tests.

## Layout
```
app/
  main.py            app wiring, module registration, error pages, /api/jobs
  core/              config, db (SQLite), jobs, web rendering, tabular readers, OCR compatibility import
  parcel/            Parcel Intelligence: overlay parsing, OCR, scene checks, batch consistency, service and routes
  compliance/        Compliance Check: wagesheet/ECR parsing, matching, verification, reports and routes
  pnl/               FC P&L Monitor: loading, P&L rules, anomalies, insights, digest delivery, inbox watcher and routes
  web/               Jinja2 templates + static CSS/JavaScript
data/sample/         sample inputs per module (parcel/, compliance/, pnl/)
outputs/sample_outputs/  what the system produced from those samples (CSV / XLSX / digests)
tests/               pytest suite + synthetic scale-test generator
docs/                architecture notes
```
Database: `data/opsdesk.db` (created on first run). Tables: `jobs`, `job_events`, `parcel_results`, `compliance_results`, `fc_daily_records`, `fc_anomalies`, `fc_alerts`, `pnl_inbox_seen`, `overrides`, `audit_logs`. The application architecture and table responsibilities are described in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Principles
1. Never fabricate extracted data; a wrong value is worse than an honest flag.
2. Never silently mark an ambiguous employee as compliant.
3. No LLM-generated numbers. Business logic is deterministic Python; an LLM is optional and only rephrases text (P&L insights).
4. Every record keeps traceability (file name / source row / reason text) so a reviewer can see *why* it was flagged.

## Honest overall limitations
See each module's README. In short: the parcel module is a heuristic OCR (RapidOCR/Tesseract) + OpenCV scene-analysis system with measured (not perfect) accuracy and human review for uncertain cases; the compliance module parses text-layer PDFs and uses local Tesseract OCR for image-only pages; the P&L module supports an opt-in local inbox watcher and digest delivery over configured SMTP and/or Slack channels. Configure and verify your own delivery credentials before relying on notifications. The app has no built-in authentication, so run it only in a trusted environment. The web UI was tested through the API test client and rendered-HTML checks, not manually in every browser.


## Windows notes
* Use Python 3.10-3.12 (tested on 3.12). Very new Python versions may lack prebuilt wheels for some libraries.
* Parcel overlay OCR can work via RapidOCR (installed by `requirements.txt`) when its runtime/models are available; install Tesseract separately if you need physical-label OCR fallback or scanned/image-only ECR PDF OCR. Tesseract is a normal Windows program, not a pip package: install it once, then restart VS Code / the terminal so PATH refreshes (or set `TESSERACT_CMD`).
