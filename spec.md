# PrimeContext v0.1 — Technical Specification

## 1. Objective
Build **PrimeContext v0.1**, a lightweight, zero-infrastructure Python library implementing a **Two-Loop Context OS** (bi-temporal memory + write-time curation + immutable audit ledger) designed to eliminate **Context Entropy** in multi-agent LLM systems.

The immediate goal of v0.1 is to benchmark cleanly against published 2026 baselines on **`MemoryAgentBench`** (`FactConsolidation-SH` and `FactConsolidation-MH`) and **`LongMemEval`** (`longmemeval_s`) before expanding to custom multi-agent benchmarks.

## 2. Architecture & Design Principles
1. **Zero external DB setup:** Use Python's standard library (`sqlite3`, `json`, `hashlib`, `datetime`, `pathlib`) plus `networkx` for lightweight graph lineage.
2. **Hot-path vs. Write-path separation:** All deduplication, contradiction checking, and temporal invalidation happen during `ingest()`. Runtime `retrieve()` queries must be fast, compact, and strictly capped by a token budget.
3. **Bi-temporal truth maintenance:** Never hard-delete facts on update. Store `valid_time`, `record_time`, and `invalid_at`. When a fact is superseded, stamp `invalid_at` on the old row so audit history stays intact while runtime queries see only current truth.
4. **Immutable audit trail:** Every `INSERT`, `SUPERSEDE`, and `QUARANTINE_HITL` mutation must append a structured diff record (`mutation_id`, `action`, `entity`, `source`, `timestamp`, `before`, `after`, `reason`) to `ledger.jsonl`.
5. **Deterministic pre-filter before LLM calls:** Cheap rule-based checks drop obvious noise and duplicates at 0 LLM tokens before invoking the Small Language Model (SLM) evaluator.

## 3. Repository Structure
```text
primecontext/
├── README.md
├── SPEC.md
├── requirements.txt
├── src/
│   └── primecontext/
│       ├── __init__.py
│       ├── store.py          # Bi-temporal SQLite store + NetworkX graph + ledger.jsonl
│       ├── evaluator.py      # Deterministic pre-filter + pluggable SLM evaluator (with mock mode)
│       └── engine.py         # Public API: ingest() and retrieve()
├── tests/
│   └── test_primecontext.py  # Unit tests for supersession, quarantine, token cap, and ledger
└── benchmarks/
    └── memoryagentbench_adapter.py
```

## 4. Module Specifications

### 4.1 `src/primecontext/store.py`
* **SQLite table `semantic_facts`:**
  * `id` (INTEGER PRIMARY KEY AUTOINCREMENT)
  * `entity` (TEXT, indexed)
  * `value` (TEXT)
  * `source` (TEXT)
  * `authority_score` (REAL)
  * `valid_time` (TEXT — ISO 8601)
  * `record_time` (TEXT — ISO 8601)
  * `invalid_at` (TEXT, NULL when active)
* **NetworkX directed graph:** Track `entity -> related_entity` edges and `DERIVED_FROM` dependencies so updating a base fact can optionally flag or retrieve downstream dependent facts for multi-hop reasoning (`FactConsolidation-MH`).
* **Audit Ledger (`ledger.jsonl`):** Append-only JSONL log recording `mutation_id` (12-char SHA-256 prefix), `action`, `entity`, `source`, `timestamp`, `before`, `after`, and `reason`.
* **Methods:**
  * `get_active_fact(entity: str) -> Optional[dict]`
  * `insert_fact(...)`
  * `supersede_fact(entity: str, new_fact: dict)`
  * `quarantine_fact(event: dict, reason: str)`
  * `search_active_facts(query: str, max_results: int = 10) -> list[dict]` (lexical/keyword + graph neighbor fallback so it works with zero external embedding models by default)

### 4.2 `src/primecontext/evaluator.py`
Implements the **Inner Loop** write gate:
* **Step 1 (Deterministic Pre-Filter — 0 LLM tokens):**
  * Drop if `event_type == "noise"` or `authority_score < 0.2`.
  * Drop if text is empty or an exact duplicate of the currently active fact for the same entity.
* **Step 2 (Evaluator Scoring):**
  * Support two modes controlled by `use_mock: bool = True` (default `True` so tests run for $0):
    * **Mock / Deterministic mode:** Uses `TRUSTED_SOURCES` and `min_authority` threshold (default `0.7`) to return `INSERT`, `SUPERSEDE`, `DROP`, or `QUARANTINE_HITL`. Simulates `slm_tokens_used = 120`.
    * **Live LLM mode:** Pluggable OpenAI / Gemini API call (using `OPENAI_API_KEY` or `GEMINI_API_KEY` env var) returning strict JSON: `{"action": "INSERT|SUPERSEDE|DROP|QUARANTINE_HITL", "entity": "...", "value": "...", "reason": "..."}` along with real `slm_tokens_used`.

### 4.3 `src/primecontext/engine.py`
Public class `PrimeContext`:
* `__init__(self, db_path: str = ":memory:", ledger_path: str = "ledger.jsonl", use_mock_evaluator: bool = True, token_budget: int = 400)`
* `ingest(self, text: str, timestamp: str, source: str = "unknown", entity: Optional[str] = None, event_type: str = "fact", authority_score: float = 0.8) -> dict`
  * Runs `evaluator.evaluate(...)`, applies the decision to `store`, tracks cumulative `total_curation_tokens`, and returns the decision dict.
* `retrieve(self, query: str, token_budget: Optional[int] = None) -> dict`
  * Retrieves active (`invalid_at IS NULL`) matching facts and 1-hop graph neighbors.
  * Formats compactly and strictly truncates to `token_budget` (default `400` tokens, estimated via `len(text) // 4`).
  * Returns `{"context": str, "approx_tokens": int, "latency_ms": float, "facts_returned": int}`.

## 5. Unit Tests (`tests/test_primecontext.py`)
Must pass with `pytest`:
1. **Supersession:** Ingesting a higher-authority update sets `invalid_at` on the old fact and returns only the new fact on `retrieve()`.
2. **Poisoning / Quarantine:** Ingesting a conflicting lower-authority write leaves the active fact unchanged and logs `QUARANTINE_HITL` in `ledger.jsonl`.
3. **Noise Filtering:** Noise events return `DROP` with `slm_tokens_used == 0`.
4. **Token Cap:** `retrieve()` never exceeds `token_budget` (400 tokens).
5. **Audit Trail:** `ledger.jsonl` records every mutation with valid JSON and non-empty `mutation_id`, `before`, and `after` fields.

## 6. Benchmark Adapter (`benchmarks/memoryagentbench_adapter.py`)
* Reference the evaluation protocol from `HUST-AI-HYZ/MemoryAgentBench` (HuggingFace dataset: `ai-hyz/MemoryAgentBench`).
* Target subsets: **`FactConsolidation-SH`** and **`FactConsolidation-MH`** (Selective Forgetting).
* Support a `--limit N` flag and `--mock` flag so the pipeline can be smoke-tested cheaply before running full evaluations.
* Log and output a Markdown/CSV summary containing:
  * Accuracy (per subset)
  * Total write-path (curation) tokens + read-path tokens
  * p50 and p95 `retrieve()` latency (ms)
  * Side-by-side comparison table against the published MemoryAgentBench baselines.
````[cite: 1, 2]
