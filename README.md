# Customer Support Ticket Triage

A web app where a support agent pastes a ticket (or uploads a CSV of tickets). The app returns:

- **category**: billing, bug report, account, delivery, product quality, or other
- **priority**: P1 (act now) to P4 (low)
- **sentiment**: positive, neutral, negative, or frustrated
- **team**: the team the ticket should go to
- **a drafted first reply** for the agent to check and send

Results are saved to SQLite and shown in a filterable table and a dashboard (volume by category and urgency).

For what each concept means and why it matters, read [docs/CONCEPTS.md](docs/CONCEPTS.md).

---

## Quick start

Requires Python 3.10+.

```bash
cd ticket-triage
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Option A: offline mode, no API key needed (keyword rules)
LLM_BACKEND=rules uvicorn app.main:app --reload

# Option B: real AI classification with Claude
export ANTHROPIC_API_KEY=sk-ant-...                 # your key
uvicorn app.main:app --reload

# Option C: real AI classification with Google Gemini
export GOOGLE_API_KEY=your-key                      # from aistudio.google.com/apikey
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000. The header shows which backend is running.

The app does not read `.env` automatically. Either `export` the variables, or run `set -a; source .env; set +a` first.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `LLM_BACKEND` | `auto` | `anthropic`, `gemini`, `rules`, or `auto` (anthropic if its key is set, else gemini if a Google key is set, else rules) |
| `ANTHROPIC_API_KEY` | none | Needed for the `anthropic` backend |
| `ANTHROPIC_MODEL` | `claude-haiku-5-5` | Claude model used for classification |
| `GOOGLE_API_KEY` | none | Google Gemini key from https://aistudio.google.com/apikey. `GEMINI_API_KEY` also works. |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Gemini model used for classification |
| `DB_PATH` | `data/triage.db` | SQLite file |
| `MAX_BATCH_ROWS` | `500` | Maximum tickets per CSV upload |

## Using the app

1. **Triage one ticket.** Paste the text and click *Triage ticket*. The result card shows the labels, the team to route to, and the draft reply, with a copy button.
2. **Triage a CSV.** Upload a file with a `text` column (or put tickets in the first column). Failed rows are listed in the status line and do not stop the rest of the batch.
3. **Run the samples.** *Run 40 sample tickets* processes `data/sample_tickets.csv`.
4. **Filter.** Use the dropdowns for category, priority, sentiment, and team, plus free-text search over the ticket text.
5. **Dashboard.** Shows total tickets, P1 count, frustrated count, busiest team, a stacked bar chart of category by priority, and a priority doughnut.

## How it works

```
ticket text
   │
   ▼
[prompt.py]   system prompt: the allowed values, priority rules, and "return only JSON"
   │
   ▼
[llm.py]      Claude API call (temperature 0), or the offline rules classifier
   │
   ▼
[triage.py]   1. json.loads           → must be valid JSON
              2. must be an object    → not a list, not a string
              3. Pydantic validation  → exact keys, allowed enum values, reply length
              ✗ any failure → send the error back to the model and retry (max 3 tries)
              ✓ success → TriageResult
   │
   ▼
[db.py]       save to SQLite → shown in the table and dashboard
```

If all attempts fail, the API returns HTTP 502 and nothing is saved. The app never stores a guessed label.

### Schema (`app/schemas.py`)

| Field | Allowed values |
|---|---|
| `category` | `billing`, `bug_report`, `account`, `delivery`, `product_quality`, `other` |
| `priority` | `P1`, `P2`, `P3`, `P4` |
| `sentiment` | `positive`, `neutral`, `negative`, `frustrated` |
| `team` | `payments`, `engineering`, `accounts`, `logistics`, `quality`, `support` |
| `reply` | string, 10 to 1000 characters |

The model output must have exactly these five keys. Extra keys are rejected.

### API

| Method | Path | Description |
|---|---|---|
| GET | `/` | Frontend |
| GET | `/api/health` | Status and active backend |
| POST | `/api/triage` | Body `{"text": "..."}`. Returns the saved result. |
| POST | `/api/triage/batch` | Multipart CSV upload. Returns counts, failures, and results. |
| POST | `/api/triage/samples` | Runs the sample file |
| GET | `/api/samples` | Sample ticket texts |
| GET | `/api/tickets?category=&priority=&sentiment=&team=&limit=` | Saved tickets, newest first |
| GET | `/api/stats` | Counts by field, and category × priority |

Interactive docs are at `/docs` (FastAPI generates them).

Example:

```bash
curl -X POST localhost:8000/api/triage -H 'content-type: application/json' \
  -d '{"text":"I was charged twice for my March subscription. Please refund one today."}'
```

## Accuracy

Accuracy is measured against 20 tickets labelled by hand in `data/eval_labeled.csv`. Run:

```bash
python eval/evaluate.py --backend rules       # offline classifier
python eval/evaluate.py --backend anthropic   # Claude (needs ANTHROPIC_API_KEY)
```

The script prints per-field accuracy, exact-match accuracy (all four fields correct on the same ticket), and each miss. It also writes `eval/results.json`.

**Results on the offline rules classifier** (`eval/results_rules.json`):

| Field | Correct |
|---|---|
| Category | 19 / 20 (95%) |
| Priority | 20 / 20 (100%) |
| Sentiment | 13 / 20 (65%) |
| Team | 19 / 20 (95%) |
| All four fields | 12 / 20 (60%) |

**Claude and Gemini results: not yet measured.** The sandbox where this was built had no API key. Run the command above with your key and record the numbers here.

Notes on these numbers:

- **Twenty tickets is a small sample.** With 19 of 20 correct, the 95% confidence range is roughly 76% to 99%. For the exact-match score of 12 of 20, the range is roughly 39% to 78%. Label 100 or more real tickets before trusting any single number.
- **The labels are the author's.** The test set and sample tickets were written with AI assistance, not taken from real customer data. Review the labels, and replace them with real, anonymised tickets when available.
- **Sentiment is the hardest field to label.** Even people disagree about whether a ticket is "negative" or "frustrated".
- The rules were written before the evaluation ran and were not tuned on these tickets. One real bug was found in a smoke test ("freeze my card" was labelled as a bug report) and fixed, and a regression test was added.

## Tests

```bash
pip install -r requirements-dev.txt
LLM_BACKEND=rules pytest -q
```

72 tests cover the schema, the retry loop (malformed JSON, wrong enums, extra keys, API errors), the rules classifier on all samples, the Anthropic and Gemini clients' request and response handling (HTTP mocked), and every API endpoint.

## Deploy

The app is one container with no external database.

**Docker**

```bash
docker build -t ticket-triage .
docker run -p 8000:8000 -e ANTHROPIC_API_KEY=sk-ant-... ticket-triage
# or, with Google:  docker run -p 8000:8000 -e GOOGLE_API_KEY=... ticket-triage
```

**Hosting platforms** (Render, Railway, Fly.io, Cloud Run, or similar). Create a web service from this folder, or from the Dockerfile:
- Set `ANTHROPIC_API_KEY` as a secret environment variable. Never put it in the code or the repo.
- Use a persistent disk and set `DB_PATH` to a path on it. Without one, the database is lost on every redeploy.
- Add authentication before exposing the app to the internet. The current version has none, and anyone who can reach it can read all tickets.

I could not deploy this from the sandbox, so no live URL exists yet.

## Project layout

```
app/
  main.py        FastAPI routes and static file serving
  schemas.py     Pydantic models: the allowed values
  prompt.py      The LLM prompt
  triage.py      Parse, validate, retry
  llm.py         Anthropic client and backend selection
  rules.py       Offline keyword classifier
  db.py          SQLite storage and queries
  ingest.py      CSV parsing
  static/        index.html, style.css, app.js (no build step)
data/
  sample_tickets.csv   40 sample tickets
  eval_labeled.csv     20 hand-labelled tickets for accuracy
eval/
  evaluate.py    Accuracy measurement
  results_rules.json
tests/
  test_triage.py
docs/
  CONCEPTS.md    Explanation of the concepts and real-world value
```

## Limitations and next steps

- **No authentication or per-agent accounts.** Add login before real use.
- **No human feedback loop.** Let agents mark a label as wrong, store the correction, and use those corrections to improve the prompt or measure accuracy over time.
- **Replies are drafts.** Nothing is sent automatically. Keep it that way until accuracy is proven on real data.
- **Keyword rules are weak on ties and context.** For example, "frozen during payment" is classified as billing because "payment" also matches. The LLM does not have this limitation.
- **Few-shot examples are not used yet.** Adding 5 to 10 real, verified examples to the prompt is a cheap way to improve accuracy.
- **No queue or background worker.** Large batches run in the request. Move them to a job queue above a few hundred tickets.
