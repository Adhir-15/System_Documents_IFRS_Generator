# CMAAS-Agents RAG Architecture (v4)

The system operates on **Architecture v4**, featuring a Tiered GPT-5 model stack, a Stateful Recursive RAG engine with deterministic graph routing, and a fully parallel multi-agent reasoning chain.

---

## High-Level Pipeline

```
Phase 1  →  Two-Stage Document Scanner
Phase 2  →  Entity Extraction
Phase 3  →  Parallel Entity × Issue Recursive RAG
Phase 4  →  Parallel Per-Issue Agent Chain (A → B)
Phase 5  →  Synthesis (Agent C)
Phase 6  →  Self-Critique + Gap-Fill (conditional)
Phase 7  →  HITL Confidence Gate (conditional)
```

---

## Phase 1: Two-Stage Document Scanner (`document_scanner.py`)

The scanner replaces a single broad LLM scan with a two-phase approach to eliminate attention dilution.

### Stage 1A — Domain Detection

- Model: **GPT-5 Nano** (`reasoning_effort: minimal`)
- Detects which of 16 IFRS domains are present in the document (e.g. `consolidation_control`, `leases`, `revenue_recognition`).
- Maps detected domains to their governing standard (e.g. `IFRS 10`, `IFRS 16`).
- Returns document type, detected standards, and confidence.
- Input is truncated to ~6,000 tokens for speed.

### Stage 1B — Focused Criteria Scan

- Model: **GPT-5 Nano** (run concurrently for up to 2 detected standards)
- For each detected standard, loads the standard-specific criteria checklist from `criteria_checklists.py`.
- Applies the checklist against the document to identify issues, evidence, and a dynamic `max_hops` RAG budget (2–3 for simple, 5–7 for standard, 10 for complex).
- Produces `verified_issues` (1:1 with user-stated issues) and `additional_issues` (new findings not stated by the user).

### User Bucket Logic

Every user-stated issue is assigned a "bucket". The scanner ensures a strict **1:1 mapping** between user-stated issues and the final verified issues list — issues are never split, combined, or dropped.

---

## Phase 2: Entity Extraction (`entity_extractor.py`)

- Model: **GPT-5 Nano** (`reasoning_effort: minimal`, max 4,096 tokens output)
- Identifies all legal entities (Parent, Subsidiary, Associate, JV, SPV/Trust) from the document text.
- For each entity: extracts ownership %, control type, relationships, and which confirmed issues apply (by index).
- Builds **entity × issue sub-queries** — rich, targeted query strings used to drive decomposed RAG retrieval.
- Filters out document/instrument entities (e.g. "Trust Deed", "Loan Agreement" typed as `Other`) to avoid RAG noise.
- Document text is truncated to 60,000 tokens for this step.

---

## Phase 3: Stateful Recursive RAG (`recursive_rag.py`)

All entity × issue sub-queries run in **parallel** via `asyncio.gather`. Each sub-query runs a full independent RLM loop.

### RLM Loop Actions

Each hop selects one of the following actions:

| Action | Description |
|--------|-------------|
| `search` | Semantic + metadata-filtered search against the IFRS Qdrant collection |
| `process` | Summarise and extract structured facts from retrieved chunks |
| `partition` | Decompose a complex query into targeted sub-queries |
| `code_execution` | Execute numerical analysis or structured reasoning (mock) |
| `summarize` | Condense accumulated context into the scratchpad |

### Deterministic Graph Routing (Fast Lane)

- A pre-built IFRS knowledge graph (`ifrs_graph.json`) maps paragraph IDs to their known cross-references.
- When a retrieved chunk references a specific paragraph (e.g. `IFRS 16.9`), the graph instantly resolves known related paragraphs (e.g. `IFRS 16.B33`) and fetches them directly, bypassing a full LLM reformulation hop.

### Stateful Scratchpad

- The engine maintains a `RecursiveRAGState` across hops, tracking: discovered documents, a structured scratchpad of facts, hop count, and flags.
- The scratchpad feeds back into the sufficiency evaluator at each hop, preventing redundant searches.

### Sufficiency Evaluation

At each hop, a `SufficiencyAssessment` is produced:
- `is_sufficient` — whether enough context has been gathered
- `confidence` — retrieval confidence (0–1)
- `missing_aspects` — list of still-unresolved criteria
- `follow_up_refs` — specific IFRS paragraphs to retrieve next
- `early_exit` — true if a hard exemption has been found (stops the loop immediately)

### Hop Budget

- Default: **5 hops**
- Overridden per issue by the Stage 1B `max_hops` value (up to 10 for complex issues)
- Gap-fill re-retrieval uses **2 hops maximum**

### User Document Integration

- User-uploaded documents are indexed into an **ephemeral Qdrant collection** at runtime by `user_doc_indexer.py`.
- RAG retrieval searches both the IFRS collection and the user collection in parallel, merging and deduplicating results.

---

## Phase 4: Parallel Per-Issue Agent Chain (`agent_chain.py`)

All confirmed issues are processed **concurrently** via `asyncio.gather`. Each issue gets its own isolated context (its own Qdrant chunks, sub-query results, and scratchpad).

### Agent A — Primary Analyst

- Model: **GPT-5 Nano** (`reasoning_effort: low`, max 8,192 tokens)
- Maps document facts to standard criteria per entity.
- Injects the standard-specific criteria checklist from `criteria_checklists.py`.
- Returns: `primary_analysis`, `preliminary_conclusion`, `key_criteria_used`, `entities_analyzed`, `checklist_responses`.

### Agent B — Devil's Advocate

- Model: **GPT-5 Mini** (`reasoning_effort: medium`, max 8,192 tokens)
- Receives Agent A's output and challenges it.
- Focused on top 3–5 critical risks: alternative treatments, missed scope exceptions, unsupported assumptions, missing per-entity analysis.
- Returns: `challenges`, `alternative_treatments`, `weaknesses_identified`, `missing_entity_analysis`.

In `full_ab` mode (used for per-issue parallel analysis), Agent C is **skipped** at this stage. The A and B outputs are passed directly to Phase 5 synthesis.

---

## Phase 5: Synthesis — Agent C (`agent_chain.py`, `mode="synthesis"`)

- Model: **GPT-5 Mini** (`reasoning_effort: high`, max 32,768 tokens)
- Receives all per-issue Agent A + Agent B outputs combined.
- Resolves disputes, enforces citation requirements (dual-source: PwC Manual + User Document), and writes the final partner-ready accounting memorandum.
- Enforces PwC writing style: British English spelling, active voice, Oxford comma, no bullet-heavy sections.
- Produces structured JSON output:
  - `title_and_disclaimer`
  - `background` (narrative prose + Mermaid group structure diagram)
  - `accounting_analysis` (per issue: principles, application, counter-factual, conclusion, gaps)
  - `conclusion` (overall summary + treatment table + next steps)
- Also sets `confidence_score` and `needs_human_input`.

---

## Phase 6: Self-Critique and Gap-Filling

- Model: **GPT-5 Mini** (`reasoning_effort: low`)
- Skipped if synthesis `confidence_score > 0.95` or total elapsed time > 4 minutes.
- Reviews the draft memo for: unsupported citations, insufficient per-entity analysis, unexplored alternative treatments, missing exemption analysis.
- If gaps are found: runs up to 5 targeted gap-fill RAG queries (2-hop max each) in parallel, then re-synthesises.
- Maximum 1 revision pass.

---

## Phase 7: Human-in-the-Loop (HITL) Confidence Gate

- Triggered if `confidence_score < 0.90` or `needs_human_input = true`.
- The WebSocket pipeline pauses and sends an `intervention_required` message to the frontend.
- The intervention question is a concise bulleted list of specific, answerable questions.
- On receipt of a `resolve_intervention` message, the pipeline resumes with the human input injected into the document context and re-synthesises (synthesis mode only — A/B work is not repeated).

---

## Model Tier Summary

| Tier | Model | Used For |
|------|-------|----------|
| Nano | GPT-5 Nano | Stage 1A domain detection, Stage 1B criteria scans, Entity extraction, Agent A |
| Mini | GPT-5 Mini | Recursive RAG evaluation/reformulation, Agent B, Agent C (synthesis), Self-critique |

---

## Summary Diagram

```mermaid
graph TD
    Upload[Document Upload + Issue Statement] --> Scanner[Phase 1: Two-Stage Scanner]

    subgraph "Phase 1: Document Scanner"
        Scanner --> S1A[Stage 1A: Domain Detection\nGPT-5 Nano]
        S1A --> S1B[Stage 1B: Criteria Checklist Scan\nGPT-5 Nano × top 2 standards]
        S1B --> Issues[verified_issues + additional_issues\nwith max_hops budget per issue]
    end

    Issues --> WS[WebSocket Analysis Start]
    WS --> QualityGate[Quality Gate: Heuristic Section Check]
    QualityGate --> UserIndex[Ephemeral User Doc Indexing\nuser_doc_indexer → Qdrant]
    UserIndex --> Entities[Phase 2: Entity Extraction\nGPT-5 Nano]
    Entities --> SubQueries[Entity × Issue Sub-Queries]

    SubQueries --> RAGParallel[Phase 3: Parallel Recursive RAG\nasyncio.gather per sub-query]

    subgraph "Recursive RAG Loop per Sub-Query"
        RAGParallel --> GraphCheck{Graph Hit?}
        GraphCheck -- Yes --> FastLane[Fast Lane: Fetch Cross-Refs\nifrs_graph.json]
        GraphCheck -- No --> Search[Semantic Search\nIFRS Qdrant + User Collection]
        FastLane --> Eval{Sufficiency Check}
        Search --> Eval
        Eval -- Insufficient --> Reform[Reformulate + Update Scratchpad]
        Reform --> RAGParallel
        Eval -- Early Exit --> EarlyExit[Stop: Exemption Found]
        Eval -- Sufficient --> IssueCtx[Per-Issue Context Ready]
    end

    IssueCtx --> AgentParallel[Phase 4: Parallel Per-Issue Agent Chain\nasyncio.gather per confirmed issue]

    subgraph "Per-Issue Agent Chain"
        AgentParallel --> AgentA[Agent A: Primary Analyst\nGPT-5 Nano]
        AgentA --> AgentB[Agent B: Devil's Advocate\nGPT-5 Mini]
    end

    AgentB --> Synthesis[Phase 5: Synthesis\nAgent C — GPT-5 Mini\nhigh reasoning effort]
    Synthesis --> Critique{Self-Critique\nconfidence < 0.95\nand time < 4 min?}
    Critique -- Gaps Found --> GapRAG[Phase 6: Gap-Fill RAG\n2 hops × 5 queries]
    GapRAG --> ReSynth[Re-Synthesis\nAgent C]
    Critique -- No Gaps --> HITLCheck{Phase 7: Confidence < 0.90?}
    ReSynth --> HITLCheck
    HITLCheck -- Yes --> HITL[HITL Pause\nIntervention Question to Expert]
    HITL --> Resume[Human Resolves → Resume\nRe-Synthesis with Input]
    HITLCheck -- No --> Output([Final Output\nJSON Analysis + DOCX Export])
    Resume --> Output
```
