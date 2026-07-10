# Compliance Copilot — Architecture & Build Progress (Claude Code working doc)

> **Purpose:** this is the machine-facing companion to `compliance-copilot-plan.md`. It defines the target architecture, the file/module layout, the API-tiering logic, and a checkbox progress tracker. Claude Code should read this first, pick the lowest unchecked task, implement it, run it, then check it off and update the "current state" line. Keep this file authoritative — update it as the source of truth after every work session.

## Current state

- **Phase:** 0 (not started)
- **Last completed task:** none
- **Next task:** P0-1 (project scaffold)
- **Live URL:** not deployed
- **Known issues:** none yet

---

## Domain (fixed)

German privacy-policy (Datenschutzerklärung) DSGVO compliance checking. Rules are enumerated in `examples/dsgvo-rules.md`. Test documents in `examples/example_0*.txt`. Do not change the domain without updating the rule set and all test fixtures.

## Target architecture

```
                    ┌─────────────┐
   user ──upload──► │  Frontend   │  (Streamlit early → optional React later)
                    └──────┬──────┘
                           │ HTTP
                    ┌──────▼──────┐
                    │  FastAPI    │  backend/api.py
                    └──────┬──────┘
          ┌────────────────┼────────────────┐
          ▼                ▼                 ▼
   ┌────────────┐   ┌────────────┐   ┌──────────────┐
   │ Retrieval  │   │ LLM client │   │ Rule engine  │
   │ (pgvector) │   │ (tiered)   │   │ (deterministic)│
   └────────────┘   └─────┬──────┘   └──────┬───────┘
                          │                  │
                LLM EXTRACTS + EXPLAINS   ENGINE DECIDES
                (never decides verdict)   (never uses LLM opinion)
```

**Hard architectural rule for Claude Code:** the LLM client returns only extracted evidence as JSON. The rule engine computes the verdict from that evidence using `check_type` logic. The verdict path must never read the LLM's own pass/fail opinion. This separation is the product; do not "simplify" it away.

## Module layout (target)

```
compliance-copilot/
├── README.md                     # public-facing, portfolio writeup
├── ARCHITECTURE.md               # this file
├── examples/
│   ├── dsgvo-rules.md
│   ├── rules.json                # machine-readable version of the rule set (P3-1)
│   └── example_0*.txt            # test fixtures incl. injection
├── backend/
│   ├── api.py                    # FastAPI app
│   ├── llm_client.py             # TIERED api routing (free / paid-by-code)
│   ├── retrieval.py              # chunk + embed + search
│   ├── rule_engine.py            # deterministic verdict logic
│   ├── guardrails.py             # injection detection, input sanitization
│   ├── evaluate.py               # accuracy harness over labelled fixtures
│   └── config.py                 # env vars, no hardcoded secrets
├── frontend/                     # streamlit_app.py early; react later
├── eval/
│   └── labels.json               # expected verdict per fixture
└── .env.example                  # documents required env vars, NO real keys
```

## Tiered API routing (feature #3 — spec)

Goal: public visitors use the free tier; a "selected audience" (recruiters you give a code to) gets higher-quality Claude API results. **The paid key is never exposed to the client.**

Logic in `llm_client.py`:

```
def get_llm_client(access_code: str | None):
    # 1. Validate access_code server-side against ACCESS_CODES env (hashed).
    # 2. If valid  -> use ANTHROPIC_API_KEY (paid, server-side only), model = claude.
    # 3. If absent/invalid -> use free tier (Gemini/Groq), apply strict rate limit.
    # 4. NEVER return the key to the frontend. Frontend only ever sends the code.
```

Rules for Claude Code:
- `ANTHROPIC_API_KEY` and `ACCESS_CODES` live only in server env / hosting secrets. Never in frontend, never in git, never in a response body.
- Access codes stored as hashes; compare hash of submitted code. A leaked plaintext code in the repo = drained key.
- Free tier always has its own rate limit independent of the code path, so a missing/blocked code degrades gracefully instead of erroring.
- Log which tier served each request (for your own cost visibility) but never log the key or the raw code.

## Progress tracker

### Phase 0 — scaffold
- [ ] P0-1 Create repo structure above; `.env.example`; README stub
- [ ] P0-2 Single working free-tier LLM call from `llm_client.py` (env key)
- [ ] P0-3 Streamlit page with a text box + button that echoes an LLM reply

### Phase 1 — naive check (no retrieval)
- [ ] P1-1 Prompt that takes document + full rule text, asks for violations
- [ ] P1-2 Wire into Streamlit; run the 3 example docs
- [ ] P1-3 Run same input 3× ; record that verdicts drift (this justifies Phase 3)

### Phase 2 — RAG retrieval
- [ ] P2-1 Chunk the rule set (one-rule-per-chunk); store in `retrieval.py`
- [ ] P2-2 Embeddings via sentence-transformers (local, free)
- [ ] P2-3 FAISS in-memory index + top-k search
- [ ] P2-4 Retrieve only relevant rules per document; compare k=3 vs k=8
- [ ] P2-5 Deliberately query off-topic doc; note irrelevant retrievals

### Phase 3 — guardrail (★ core)
- [ ] P3-1 Author `examples/rules.json` (machine-readable, with check_type per rule)
- [ ] P3-2 LLM returns JSON-only extraction `{rule_id: {found, evidence, confidence}}`
- [ ] P3-3 Handle malformed JSON gracefully (retry / repair / reject)
- [ ] P3-4 `rule_engine.py` computes verdict from evidence via check_type — NO llm opinion
- [ ] P3-5 LLM writes per-finding explanation (narration only)
- [ ] P3-6 Re-run 3×; confirm verdict now byte-stable while explanation varies (screenshot)

### Phase 4 — persistence & infra
- [ ] P4-1 Move retrieval to pgvector (Postgres); migration from FAISS
- [ ] P4-2 PDF/text upload + text extraction
- [ ] P4-3 FastAPI backend; frontend calls API instead of inline logic

### Phase 5 — safety, cost, eval (★ hireable)
- [ ] P5-1 `guardrails.py`: detect + neutralize prompt injection; pass example_04
- [ ] P5-2 Rate limiting on free tier
- [ ] P5-3 Tiered routing (feature #3) with access-code unlock, key server-side only
- [ ] P5-4 Spending cap / free-tier fallback with "add your own key" message
- [ ] P5-5 `evaluate.py` runs all fixtures against `eval/labels.json`, prints accuracy
- [ ] P5-6 Record accuracy number; note which rule types fail (for interview story)

### Phase 6 — ship
- [ ] P6-1 Deploy to Hugging Face Spaces or Render (free public URL)
- [ ] P6-2 (optional) Azure OpenAI EU-region capped variant for the resume keyword
- [ ] P6-3 README writeup: "AI narrates, rules decide" + injection defense + accuracy
- [ ] P6-4 Add architecture diagram + determinism screenshots; link on abhijeetrai.de

### Phase 7 — optional LangChain module
- [ ] P7-1 Reimplement retrieval+orchestration once via LangChain, separate module
- [ ] P7-2 Short note on where LangChain helps vs over-abstracts

## Definition of done (portfolio-ready)

A stranger opens the live URL, pastes a privacy policy, gets a stable pass/fail with per-rule explanations; the injection example is defended; the README shows a measured accuracy figure and the AI-narrates-rules-decide architecture; a recruiter with an access code sees the higher-quality Claude-powered variant.
