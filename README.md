# Kharcha Kavach v1  · Prototype

Reads a real Indian hospital bill, checks every line against official rules in force on the
date of treatment, proves every rupee it shows, and drafts the complaint for the right office,
in English, Hindi, Kannada or Gujarati.

**Principle:** the language model reads and explains; rules decide; data proves.

- Every number on screen is a *Figure* with a role (billed, ceiling, excess…), an origin
  (bill, rule data, computed, user-confirmed) and evidence (bill crop, gazette row, formula).
- A language model can never put a digit on screen: it writes role-typed slots like
  `[excess:F31]`, which a verifier checks and code fills.
- Only binding rules produce a red "not allowed" finding. Benchmarks and voluntary standards
  are amber questions. Missing facts give grey "cannot verify", never a guess.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # Tesseract (apt install tesseract-ocr) is optional, used as a second OCR reader
python -m pytest -q                      # 32 tests
python -m kk kb check                    # validate the knowledge base
python -m kk serve                       # open http://127.0.0.1:8000 on a phone or laptop
```

Command line:

```bash
python -m kk audit bill_page1.jpg bill_page2.jpg --payer cash --state karnataka --lang kn --out report.html
python -m kk audit bill.pdf --payer pmjay --hospital-empanelled yes --patient-paid yes --lang hi
```

Optional plain-language explanations use a local model through Ollama
(`ollama pull qwen2.5:7b-instruct`; set `KK_OLLAMA_MODEL` to change). Without it, the
fixed templates are used. Correctness never depends on the model.

## What data is included, and what you must load

Only values verified against official notifications ship in `data/reference/`:

| Table | Content | Source |
| --- | --- | --- |
| `stent_ceilings.csv` | BMS ₹10,762.15, DES ₹39,186.03 (ex-GST), 1 Apr 2026 – 31 Mar 2027 | NPPA notification 25 Mar 2026 |
| `knee_implant_ceilings.csv` | 15 component ceilings, 16 Sep 2024 – 15 Jan 2027 | S.O. 3869(E), extended by S.O. 4171(E), 5190(E), 6222(E) |
| `gst_rates.csv` | Medical devices and medicines 5% from 22 Sep 2025 | 56th GST Council decisions |

Load the rest from official PDFs before a real deployment (the importers stage rows; a named
person approves them after checking each row against the PDF):

```bash
python -m kk kb import-nppa ceiling_notification.pdf --source-id nppa_scheduled_ceilings --valid-from 2026-04-01 --valid-to 2027-03-31
python -m kk kb import-hbp hbp2022_state_copy.pdf --source-id hbp_2022 --valid-from 2022-04-01
python -m kk kb import-empanelment karnataka_hospitals.csv --source-id pmjay_empanelment --status-from 2026-11-01
python -m kk kb approve data/staged/<file>.csv --table <table> --reviewer "Your Name" --yes
```

The loader refuses any row without a registered source, a page/row reference and a valid date
range. Every rule has validity dates, so an old bill is judged by the rule in force then; a date
with no loaded rule gives "cannot verify". Run `python scripts/refresh.py` daily to watch the
official pages and flag rules close to expiry.

Before launch, replace the secondary links in `data/sources.yaml` (news reports, hospital
price lists) with the official PDFs, and have native speakers review the Hindi, Kannada and
Gujarati text in `kk/compose/messages_*.py` and `kk/web/app.js`.

## Rules

| Family | Rules | Verdict |
| --- | --- | --- |
| Price | Stent, knee implant, scheduled medicine (after unit confirmation), MRP | Red |
| Entitlement | Covered item billed to a scheme beneficiary; card holder treated as cash | Red (scheme channel) |
| Arithmetic | Quantity × rate ≠ amount | Red (hospital desk) |
| Arithmetic | Printed total ≠ sum of lines | Amber |
| Convention | Duplicates, room days > nights + 1, item dated outside the stay | Amber |
| Format / rights | Missing quantity, rate, batch, expiry (IS 19493, voluntary); bill not itemised (Patients' Rights Charter) | Amber |
| State | Karnataka disclosure circular (on hold in the High Court) | Info |

Rules live in `data/rules.yaml`; the checks are in `kk/rules/`. One line's recoverable amount
is its largest red claim, never the sum of overlapping claims. Unclear stent types or implant
materials use the highest candidate ceiling, so a finding can only understate.

## Evaluation on real cases only

See `eval/README.md`. Cases are consented real bills (de-identified) or overcharging cases
already decided by a consumer commission or regulator. No generated or simulated cases.
The unit tests in `tests/` use small hand-built inputs to check logic; they are not accuracy data.

```bash
python -m kk eval eval/cases
```

## Layout

```
kk/
  extraction/   preprocess (deskew, perspective), OCR ensemble (RapidOCR + Tesseract, PDF text layer),
                table reconstruction, parsing with word-level provenance, arithmetic validation
  kb/           knowledge base loader (strict) and importers (NPPA, HBP 2022, empanelment)
  context.py    hospital, empanelment on the date, payer, scheme booking, date, package
  rules/        price, entitlement, arithmetic, convention, format, state; engine with aggregation
  figures.py    the figure store
  compose/      templates in 4 languages, renderer, slot verifier, optional LLM explainer, slot-safe translation
  grievance.py  channel routing and letters        report.py  self-contained HTML report
  guard.py      Aadhaar (Verhoeff) / phone / ID masking, injected-text removal, refusals, language detection
  matching.py   treatment words -> HBP 2022 procedures (BM25 on character 3-grams)
  service.py    audit sessions (memory only, 24-hour expiry)   api.py  FastAPI + mobile web app (kk/web)
data/           sources.yaml, rules.yaml, channels.yaml, watch.yaml, reference/*.csv
scripts/        refresh.py (daily watcher)
eval/           evaluation instructions; cases/ is git-ignored
tests/          pytest
```

## Limits (stated to users)

Room, doctor and procedure fees for cash patients are mostly not price-regulated nationally,
so they are only compared with CGHS/HBP rates (amber). Non-scheduled medicines are checked
against MRP only. Scheme card status comes from the user. Handwritten or damaged bills give
grey lines. Nothing here is legal or medical advice; the hospital or an authority decides.
