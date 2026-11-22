# CImEx Compliance: Project Context & Master Handoff

> **Handoff notes for anyone, or any AI session, picking up this project.**  
> *Last Updated:* **22 November 2026**  
> *Author & Lead Architect:* **Hemanth Dadi**  
> *Read this first. You should not need earlier chat history.*

---

## 1. What It Is

**CImEx Compliance** (Carbon Import Export) is an AI-powered verified data layer for industrial international trade compliance under the **European Union Carbon Border Adjustment Mechanism (EU CBAM)** (Regulation EU 2023/956 & Implementing Regulation EU 2023/1773). 

The initial product serves Indian metal manufacturers and exporters, starting with high-precision steel fasteners (CN 7318: screws, bolts, nuts, washers), wire rod (CN 7213/7227), and pipes (CN 7304).

### The Core Axiom
> **"AI reads. People confirm. Rules decide."**

1. **AI Reads:** Factory clerks upload paper Mill Test Certificates (EN 10204 3.1), smartphone camera photos, fuel bills, and monthly ERP logs. **Google Cloud Vertex AI (Gemini 1.5 Vision)** extracts structured entities and grounds every value with its verbatim source text line and coordinates.
2. **People Confirm:** A side-by-side Human-in-the-Loop review gate ensures a plant clerk checks and locks every extracted value. Every modification is recorded in an immutable audit log.
3. **Rules Decide:** **Zero AI in the maths.** Emissions stoichiometry, fuel density conversions, Annex V mass balancing, and carbon ledger balances are computed exclusively by deterministic, unit-tested Python functions in `calc.py` and `server.py`.
4. **Output:** Direct generation of official **DG TAXUD EU Registry XML Schema v2.1**, supplier communication CSVs, a verifier-ready signed PDF declaration, and a **1-click ISO 14065 Verifier Audit Pack (ZIP)**.
5. **The Network Effect:** When CImEx verifies one primary melting mill (e.g., Tata, JSW, RINL, Kaveri Steel), **every single downstream export manufacturer that buys steel from that heat moves off the EU penalty default instantly.**

---

## 2. Live Links & Repositories

* **Official GitHub Repository:** [https://github.com/HemanthDadi1/CImEx-Compliance](https://github.com/HemanthDadi1/CImEx-Compliance) (`main` branch)
* **Production Deployment (GCP Cloud Run):** [https://cimex-compliance-1023003229611.asia-south1.run.app](https://cimex-compliance-1023003229611.asia-south1.run.app)
  * Region: **`asia-south1` (Mumbai, India)** — ensures Indian industrial trade data never leaves sovereign borders.
  * Active Service Revision: `cimex-compliance-00003-x5r`
  * Active Extraction Mode: **`mode: "vertex"`** (Vertex AI Gemini 1.5 Multimodal API)
* **Interactive Web Dashboard:** [https://cimex-compliance-1023003229611.asia-south1.run.app/app.html](https://cimex-compliance-1023003229611.asia-south1.run.app/app.html)
* **Vercel Mirror:** [https://cimex-compliance.vercel.app](https://cimex-compliance.vercel.app) (GitHub Pages mirror: [https://hemanthdadi1.github.io/CImEx-Compliance/](https://hemanthdadi1.github.io/CImEx-Compliance/))
* **Master Demo Video:** `CImEx_Demo_Walkthrough.mp4` (Full HD 1080p, 2m 51s, Google Journey male neural narration)

---

## 3. Key Pitch & Technical Deliverables

All master documentation, pitch scripts, and defense dossiers are maintained in the repository:
1. **Master Technical Documentation:** [`END_TO_END_DOCUMENTATION.md`](file:///Users/hemanthdadi/Downloads/CBAM/mvp/END_TO_END_DOCUMENTATION.md)  
   Comprehensive technical manual detailing regulatory math, calculation engine formulas, mass balance physics, FIFO carbon depletion ledger, GCP production setup, and video engineering.
2. **3–5 Minute Presentation Pitch Script:** [`PITCH_SCRIPT_3_TO_5_MINUTES.md`](file:///Users/hemanthdadi/Downloads/CBAM/mvp/PITCH_SCRIPT_3_TO_5_MINUTES.md)  
   Timed spoken script (~560 words, ~3.5 to 4.2 minutes) aligned with the Buildathon 14-slide submission deck.
3. **Follow-Up Q&A Defense Dossier:** [`FOLLOWUP_QA_DEFENSE_DOSSIER.md`](file:///Users/hemanthdadi/Downloads/CBAM/mvp/FOLLOWUP_QA_DEFENSE_DOSSIER.md)  
   Exhaustive defense playbook across 7 categories (Regulatory/Audits, Zero-Hallucination AI, Mass Balance, FIFO Ledger, Moats, Business Model, Data Sovereignty).

---

## 4. Folder & Workspace Layout

```
CBAM/
  CONTEXT.md                            Master context & handoff notes
  END_TO_END_DOCUMENTATION.md           Master end-to-end technical documentation
  PITCH_SCRIPT_3_TO_5_MINUTES.md        3-5 minute presentation pitch script
  FOLLOWUP_QA_DEFENSE_DOSSIER.md        Follow-up Q&A defense dossier
  CImEx-Buildathon-Idea-Submission.pdf  14-slide Buildathon presentation deck
  CImEx_Demo_Walkthrough.mp4            1080p Full HD video demo walkthrough
  render_demo_video_1080p.py            Playwright + FFmpeg automated recording pipeline
  submission-build/                     Script and assets rebuilding submission PDF
  outreach/target-list.md               25 Indian fastener exporters (private, do not publish)
  real_certs/                           Third-party test certificates (private, do not publish)
  mvp/                                  Core software application repository
    calc.py                             Deterministic calculation engine (Annex IV & V math)
    extract.py                          Multimodal extraction (Vertex AI Gemini 1.5 Vision / rules fallback)
    server.py                           REST API router, FIFO carbon ledger, dossier exporter
    make_pages.py                       Syncs Python engine files into docs/py/ for Pyodide
    test_*.py                           Automated unit test suites (all 12 passing)
    samples/                            Real industrial PDF and JPEG certificates (fasteners_mtc.pdf, mtc_real.pdf, sample_mtc_photo.jpg)
    demo/                               Standard text sample plant documents (11 files)
    docs/                               Static frontend (index.html, app.html, app.js, app.css, docs.html)
      py/                               Synced Python files running locally via Pyodide
```

---

## 5. Software Architecture & Implementation Details

### 5.1 Deterministic Calculation Engine (`calc.py`)
* **Core Rule:** No AI in calculations. Numbers come strictly from physics and regulatory formulas.
* **Annex V Metallurgical Mass Balance:**
  $$\text{Yield Ratio} = \frac{\text{Finished Goods (t)}}{\text{Precursor Steel Consumed (t)}} = \frac{1,000}{1,040} = 96.15\%$$
  $$\text{Scrap Rate} = \frac{\text{Physical Scrap (t)}}{\text{Precursor Steel Consumed (t)}} = \frac{40}{1,040} = 3.85\%$$
  * Validated against sector benchmarks: Bolts (CN 7318 15) @ 88%, Nuts (CN 7318 16) @ 82%, Washers (CN 7318 22) @ 90%.
  * Physical Impossibility Breach: Flags `under_input` if yield $> 1.05$ (impossible to produce 1,000 t from 900 t of steel without unlogged stock). Flags `high_scrap` if yield $< 0.70$.
* **Sub-Installation Route Allocation:**
  * `cold_formed`: Cold-heading and thread-rolling lines use only electricity; direct fuel emissions are allocated strictly at **$0.0\text{ tCO}_2\text{/t}$**.
  * `heat_treated`: Continuous tempering/hardening furnaces are allocated strictly to high-tensile fasteners (Grades 8.8, 10.9, 12.9).
* **Stoichiometric Fuel Conversions:**
  * LPG: $2.985\text{ tCO}_2/\text{t}$ (density: $0.54\text{ kg/L}$).
  * Diesel (HSD): $3.186\text{ tCO}_2/\text{t}$ (density: $0.84\text{ kg/L}$).
  * Natural Gas (PNG): $0.00195\text{ tCO}_2/\text{m}^3$.
* **Wire Rod Precursor Disambiguation:**
  * Non-Alloy Wire Rod (CN 7213): Default = $4.27\text{ tCO}_2\text{e/t}$.
  * Alloy Wire Rod (CN 7227): Default = $7.30\text{ tCO}_2\text{e/t}$.

### 5.2 Active FIFO Carbon Depletion Ledger (`server.py`)
* **The Double-Claiming Problem:** Exporters historically reuse a single verified clean steel certificate (e.g. 200 MT) across multiple quarterly export consignments (e.g. 500 MT total).
* **FIFO Balance Sheet Model:**
  * Verified MTCs deposit clean tonnage into the ledger under specific heat numbers (e.g. `KIS-H88213`: 200 MT @ 2.10 tCO₂/t).
  * Shipments deduct steel consumed: $\text{Remaining Balance} = \text{Purchased} - \text{Cumulative Allocated}$.
  * **Overdraft Fallback:** If an exporter attempts to allocate 250 MT from a 200 MT certificate, the first 200 MT is verified at 2.10 tCO₂/t, while the excess 50 MT triggers status `overdraft` and automatically reverts to the EU default penalty rate ($5.72\text{ tCO}_2\text{e/t} + 20\%\text{ markup}$).
* **Trader / Stockist Disqualification Trap (`TRADER_KEYWORDS`):** Scans supplier names for distributor keywords (`trader`, `stockist`, `distributor`, `impex`, `enterprises`) to enforce EU CBAM Article 3(15) requirements for the primary melting installation name (Tata, JSW, SAIL, RINL).

### 5.3 Multimodal Sample Ingestion & Download Options
* **Two Ingestion Modes on Dashboard (`app.html`):**
  1. `Load text samples`: Loads 11 standard operational text files for fast rule-based verification.
  2. `⚡ Load real certs & photos (PDF/Image)`: Ingests `fasteners_mtc.pdf`, `mtc_real.pdf`, `sample_mtc_photo.jpg` (smartphone camera), and fuel records, processed live via Google Cloud Vertex AI Gemini 1.5 in Mumbai.
* **Three Download Modes (`/api/sample_download`):**
  1. 📄 `Original Input Data`: Streams `cimex_original_input_samples.zip` containing the raw PDF certificates and smartphone JPEG photos.
  2. 📝 `Extracted Text / OCR Data`: Streams `cimex_extracted_text_samples.zip` containing clean text inputs, OCR JSON schemas, and per-document summaries.
  3. 📦 `Complete Bundle`: Streams `cimex_all_samples_bundle.zip` containing both folders and a provenance `README.txt`.

---

## 6. Verified Numbers & Regulatory Constants

* **Sample Plant Baseline:** $4.38\text{ tCO}_2\text{/t}$ (own fuel: 0.20, verified steel: 0.80, default steel: 3.38).
* **With Verified Mill Heat Data (Kaveri Steel Heat #8841):** Drops to **$2.254\text{ tCO}_2\text{/t}$** (a **59% reduction** vs the $5.72$ EU default).
* **Tariff Financial Savings:** **€849,075 avoided** in CBAM certificate liabilities per 1,000 tonnes of exported fasteners over the 2026–2034 phase-in schedule.
* **EU Default Values (Implementing Regulation EU 2025/2621):**
  * Fasteners / Bolts (CN 7318 15): $5.72\text{ tCO}_2\text{e/t}$.
  * Nuts (7318 16) and Washers (7318 22): $5.14\text{ tCO}_2\text{e/t}$.
* **Default Penalty Markup Schedule:** $+10\%$ (2026), $+20\%$ (2027), $+30\%$ (2028 onwards).
* **Payable Share Ramp-Up:** 2.5% (2026), 5% (2027), 10% (2028), 22.5% (2029), 48.5% (2030), 61% (2031), 73.5% (2032), 86% (2033), 100% (2034).
* **Trade Context:** India exported €3.21B of iron & steel products (and €5.3B total CBAM goods) to the EU in 2025.

---

## 7. Automated Test Suites & Health Status

All 12 test suites are passing 100% in local and CI environments:
```bash
cd mvp
python3 test_calc.py        # Validates Annex IV & Annex V stoichiometric formulas (ok)
python3 test_app.py         # Validates routing, ledger, sample downloads & readiness (ok)
python3 test_real_certs.py  # Validates multimodal PDF/JPEG parsing & numbering formats (ok)
python3 test_pages.py       # Validates file parity between engine and Pyodide docs/py/ (ok)
```

Run all test suites at once:
```bash
for t in test_*.py; do python3 $t || break; done
```

---

## 8. Deployment & Execution Commands

### Local Development
```bash
cd mvp
python3 server.py
# Open http://localhost:8080/index.html
```

### Video Demonstration Re-Rendering
```bash
# Re-renders the 1080p Full HD video with Google Journey audio narration
python render_demo_video_1080p.py
```

### Cloud Run Deployment (Mumbai)
```bash
cd mvp
gcloud run deploy cimex-compliance \
  --source . \
  --region asia-south1 \
  --allow-unauthenticated
```

---

## 9. Rules for This Project

1. **Commit Authorship:** All git commits must be authored strictly by:  
   `Hemanth Dadi <153468618+HemanthDadi1@users.noreply.github.com>`  
   *(Zero AI or third-party tool mentions in commit logs or public documents).*
2. **Deterministic Calculations:** Never allow large language models to compute emissions arithmetic. LLMs read and ground evidence; Python executes the math.
3. **Data Privacy & Sovereignty:** Never publish private strategy documents, client outreach lists (`outreach/target-list.md`), or third-party mill test certificates. All cloud infrastructure runs in Mumbai (`asia-south1`) to keep Indian compliance data inside sovereign borders.
4. **Single-Source Sync:** Whenever `calc.py`, `extract.py`, or `server.py` is updated, always run `python3 make_pages.py` to keep `docs/py/` in exact parity for the browser demo.

---

*CImEx Compliance — Proof, Not Paperwork.*  
*Architected and Maintained by Hemanth Dadi.*
