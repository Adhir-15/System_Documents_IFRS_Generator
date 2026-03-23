# CMAAS Agents — System Design Document

**Version:** 4.0
**Date:** March 2026
**Project:** IFRS Analysis Agent System

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Overview](#2-system-overview)
3. [Architecture Diagram](#3-architecture-diagram)
4. [Component Deep Dives](#4-component-deep-dives)
   - 4.1 [Document Upload and Storage](#41-document-upload-and-storage)
   - 4.2 [Two-Stage Document Scanner](#42-two-stage-document-scanner)
   - 4.3 [Entity Extraction](#43-entity-extraction)
   - 4.4 [Recursive RAG Engine](#44-recursive-rag-engine)
   - 4.5 [Multi-Agent Reasoning Chain](#45-multi-agent-reasoning-chain)
   - 4.6 [Synthesis and Self-Critique](#46-synthesis-and-self-critique)
   - 4.7 [Human-in-the-Loop Gate](#47-human-in-the-loop-gate)
   - 4.8 [Export and Output](#48-export-and-output)
5. [Data Flow Diagrams](#5-data-flow-diagrams)
   - 5.1 [Upload Flow](#51-upload-flow)
   - 5.2 [WebSocket Analysis Flow](#52-websocket-analysis-flow)
   - 5.3 [Recursive RAG Loop Detail](#53-recursive-rag-loop-detail)
   - 5.4 [Agent Chain Detail](#54-agent-chain-detail)
6. [Model Tier Architecture](#6-model-tier-architecture)
7. [Knowledge Base Architecture](#7-knowledge-base-architecture)
8. [Infrastructure and Deployment](#8-infrastructure-and-deployment)
9. [Quality and Safety Mechanisms](#9-quality-and-safety-mechanisms)
10. [Key Design Decisions](#10-key-design-decisions)

---

## 1. Executive Summary

CMAAS Agents is an AI platform that produces partner-ready IFRS accounting memoranda from unstructured client documents and user-stated accounting issues. The system combines:

- A **two-stage document scanner** that identifies IFRS accounting issues with standard-specific criteria checklists.
- A **stateful recursive retrieval engine** (RLM) that gathers targeted evidence from the PwC IFRS Manual over multiple hops, guided by a deterministic IFRS knowledge graph.
- A **parallel three-agent reasoning chain** (Primary Analyst → Devil's Advocate → Quality Judge) that debates each issue in isolation and produces a single structured memorandum.
- A **self-critique loop** and **human-in-the-loop confidence gate** that ensure output quality before delivery.

The system is built on FastAPI (backend), React/Vite (frontend), OpenAI GPT-5 (analysis), Qdrant Cloud (vector storage), and is deployed on Google Cloud Run.

---

## 2. System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT BROWSER                          │
│  React 19 + Vite + Tailwind                                     │
│  • 4-step upload wizard                                         │
│  • Real-time WebSocket log stream                               │
│  • HITL intervention panel                                      │
│  • Memo viewer + DOCX export                                    │
└───────────────────────────┬─────────────────────────────────────┘
                            │  HTTPS / WebSocket
┌───────────────────────────▼─────────────────────────────────────┐
│                         FASTAPI BACKEND                         │
│  src/main.py  |  routers/  |  services/                        │
│                                                                 │
│  REST:  POST /api/upload                                        │
│         POST /api/confirm-issues                                │
│         POST /api/export/docx                                   │
│  WS:    /ws/analysis/{session_id}                               │
└──────┬───────────────────────────────────────┬──────────────────┘
       │                                       │
┌──────▼──────────┐                 ┌──────────▼──────────────────┐
│  OPENAI API     │                 │  QDRANT CLOUD               │
│  GPT-5 Nano     │                 │  Collection: ifrs_pwc        │
│  GPT-5 Mini     │                 │  (PwC IFRS Manual corpus)   │
│                 │                 │                             │
│  Reasoning:     │                 │  Ephemeral user collections │
│  minimal/low/   │                 │  (created per session,      │
│  medium/high    │                 │  cleaned up after WS close) │
└─────────────────┘                 └─────────────────────────────┘
```

---

## 3. Architecture Diagram

The following diagram shows the complete end-to-end flow from document upload to final output.

```mermaid
graph TD
    User([User: Documents + Issue Statement]) --> Upload[POST /api/upload\nFast PDF text extraction]
    Upload --> FastScan[Two-Stage Scanner\ndocument_scanner.py]
    FastScan --> S1A[Stage 1A: Domain Detection\nGPT-5 Nano]
    S1A --> S1B[Stage 1B: Criteria Checklist Scan\nGPT-5 Nano, top 2 standards]
    S1B --> Session[Session Stored in SQLite\nverified_issues + additional_issues]
    Session --> Confirm[POST /api/confirm-issues\nUser reviews and confirms issues]
    Confirm --> WS[WS /ws/analysis — start_analysis]

    WS --> QG[Quality Gate\nHeuristic section checks]
    QG --> UDI[Ephemeral User Doc Indexing\nuser_doc_indexer.py → Qdrant]
    UDI --> EE[Entity Extraction\nGPT-5 Nano]
    EE --> SubQ[Entity × Issue Sub-Queries]

    SubQ --> RAG[Parallel Recursive RAG\nasyncio.gather]

    subgraph "Recursive RAG Loop per Sub-Query — recursive_rag.py"
        RAG --> Graph{IFRS Graph Hit?\nifrs_graph.json}
        Graph -- Yes --> FL[Fast Lane\nDirect reference fetch]
        Graph -- No --> Search[Semantic Search\nifrs_pwc + user collection]
        FL --> Suff{Sufficiency Check}
        Search --> Suff
        Suff -- Insufficient --> Rewrite[Query Reformulation\n+ Scratchpad Update]
        Rewrite --> RAG
        Suff -- Exemption --> EX[Early Exit]
        Suff -- Sufficient --> IssCtx[Issue Context Ready]
    end

    IssCtx --> Chain[Parallel Agent Chain\nasyncio.gather per issue]

    subgraph "Per-Issue Agent Chain — agent_chain.py"
        Chain --> AA[Agent A: Primary Analyst\nGPT-5 Nano, low reasoning]
        AA --> AB[Agent B: Devil's Advocate\nGPT-5 Mini, medium reasoning]
    end

    AB --> Synth[Synthesis — Agent C\nGPT-5 Mini, high reasoning\nmode=synthesis]
    Synth --> SC{Self-Critique\nconfidence under 0.95\nand time under 4 min?}
    SC -- Gaps --> GapRAG[Gap-Fill RAG\n5 queries × 2 hops]
    GapRAG --> Resynth[Re-Synthesis Agent C]
    Resynth --> HITL{Confidence Gate\nscore under 0.90?}
    SC -- No Gaps --> HITL
    HITL -- Yes --> Pause[HITL Pause\nintervention_required]
    Pause --> Human[Expert Provides Input]
    Human --> Final[Re-Synthesis with Human Input]
    HITL -- No --> Output([analysis_complete\nJSON Memo])
    Final --> Output
    Output --> Export[POST /api/export/docx\nFormatted Word Document]
```

---

## 4. Component Deep Dives

### 4.1 Document Upload and Storage

**File:** `src/routers/upload_router.py`
**Endpoint:** `POST /api/upload`

When a user uploads one or more files (PDF, DOCX, TXT, MD), the upload router:

1. Performs **fast text extraction** synchronously using `document_service.py` (PyPDF2/pypdf for PDFs, python-docx for DOCX). This provides immediate text for the scanner and the WebSocket pipeline.
2. Launches a **background task** for high-fidelity extraction — a slower pass that preserves table structure and section markers.
3. Runs the **two-stage document scanner** (`document_scanner.full_scan`) against the fast-extracted text. This produces `verified_issues` and `additional_issues`.
4. Stores the session in **SQLite** via `session_store.py` with fields: `text`, `filenames`, `scan_results`, `is_high_fidelity` (flag).

**Endpoint:** `POST /api/confirm-issues`
The user reviews the scanner's suggested issues and confirms or edits them. The confirmed issue list, along with the user's perspective choice (Neutral / Conservative / Aggressive) and the full document text, are stored in the session.

The SQLite session schema:

```
sessions
├── session_id   TEXT PRIMARY KEY
├── data         TEXT  (JSON blob)
└── created_at   TIMESTAMP
```

---

### 4.2 Two-Stage Document Scanner

**File:** `src/services/core/document_scanner.py`

The scanner is designed to discover IFRS accounting issues with high recall while avoiding the attention dilution that affects single-pass broad scans.

#### Stage 1A — Domain Detection

```mermaid
graph LR
    DocText[Document Text\ntruncated to 24k chars] --> LLM_A[GPT-5 Nano\nreasoning: minimal\nmax tokens: 2048]
    Issues[User Issue Statement] --> LLM_A
    LLM_A --> Domains[detected_domains\ndetected_standards\ndocument_type\nconfidence]
```

- Maps against 16 domain keys (e.g. `consolidation_control → IFRS 10`, `leases → IFRS 16`).
- Focuses on what is **present**, not theoretical possibilities.
- Document type detection informs downstream handling (Annual Report, Financial Statements, Legal Contract, etc.).

#### Stage 1B — Focused Criteria Scan

```mermaid
graph LR
    DocText2[Document Text\ntruncated to 24k chars] --> LLM_B[GPT-5 Nano\nreasoning: minimal\nmax tokens: 4096]
    Checklist[Standard Checklist\nfrom criteria_checklists.py] --> LLM_B
    UserIssues[User Stated Issues] --> LLM_B
    LLM_B --> Found[issues_found\ncriteria_assessment\nmax_hops budget\nmissing_information]
```

- Runs concurrently for the top 2 detected standards using `asyncio.gather`.
- Loads the standard-specific checklist from `criteria_checklists.py` (covers IFRS 2, 3, 9, 10, 11, 15, 16 and IAS 12, 16, 19, 28, 36, 37, 38, 40).
- Sets a `max_hops` budget per issue: 10 for complex multi-entity scenarios, 5–7 for standard issues, 2–3 for simple lookups.

#### User Bucket Logic

User-stated issues are pre-allocated into "buckets" before scans run. The merge logic ensures a **1:1 mapping** is always maintained:

```
User states: ["IFRS 10 consolidation of Trust", "IFRS 2 share-based payment"]
                       ↓
         user_buckets = {
           "IFRS 10 consolidation of Trust": {...},
           "IFRS 2 share-based payment": {...}
         }
                       ↓
Stage 1B findings are matched against buckets (substring matching)
                       ↓
verified_issues = [one dict per user-stated issue, never split or merged]
additional_issues = [up to 5 new findings, sorted by confidence]
```

---

### 4.3 Entity Extraction

**File:** `src/services/core/entity_extractor.py`

```mermaid
graph TD
    DocText[Document Text\ntruncated to 60k tokens] --> EE[GPT-5 Nano\nEntityExtractor\nreasoning: minimal\nmax tokens: 4096]
    Issues[Confirmed Issues] --> EE
    EE --> Entities[Entity List\nname, type, ownership%, control_type\nrelationships, applicable_issues]
    Entities --> Filter[Filter Document Entities\nOther type + document keyword match]
    Filter --> SubQ[Entity × Issue Sub-Queries\nbuild_entity_issue_queries]
```

Entity types extracted:
- **Parent** — ultimate controlling entity
- **Subsidiary** — majority-controlled entity
- **Associate** — significant influence (typically 20–50%)
- **JV** (Joint Venture) — jointly controlled arrangement
- **SPV/Trust** — special purpose vehicle or trust structure
- **Other** — anything else (documents, agreements, instruments)

`Other`-type entities whose names match document-keyword patterns (`deed`, `agreement`, `contract`, `loan facility`, `NVF`, etc.) are filtered out before sub-query building. Their content is already in the full document text.

Sub-query example:
```
"IFRS 10 Consolidation of Empowerment Trust for Empowerment Trust
 (SPV/Trust, 0% direct ownership, Full control)"
```

If entity extraction fails or yields no sub-queries, the system falls back to one generic query per issue.

---

### 4.4 Recursive RAG Engine

**File:** `src/services/rag/recursive_rag.py`

The RLM engine is the core retrieval backbone. All entity × issue sub-queries run in parallel via `asyncio.gather` in `websocket_router.py`.

#### State Object

```python
RecursiveRAGState:
    hop_count: int           # Current number of hops taken
    documents: List[...]     # All retrieved Qdrant chunks (deduplicated)
    scratchpad: Dict         # Structured facts discovered so far
    early_exit: bool         # Whether an exemption was found
    is_sufficient: bool      # Whether context is ready for analysis
```

#### Loop Actions

```mermaid
graph TD
    Start([Query + State]) --> Peek[_peek_context\nBroad initial retrieval]
    Peek --> Decompose[_decompose_query\nBreak into sub-queries]
    Decompose --> Execute[_execute_retrieval\nSearch IFRS + User collections]
    Execute --> GraphExpand{ifrs_graph.json\nhit on retrieved IDs?}
    GraphExpand -- Yes --> FastFetch[Fetch cross-referenced\nparagraphs directly]
    GraphExpand -- No --> Continue[Continue with search results]
    FastFetch --> Merge[Merge + deduplicate results]
    Continue --> Merge
    Merge --> Eval[_evaluate_context\nSufficiencyAssessment]
    Eval --> |insufficient| Rewrite[_reformulate_query\nupdate scratchpad]
    Rewrite --> Execute
    Eval --> |sufficient| Done([Return documents\n+ scratchpad\n+ sub_query_results])
    Eval --> |early_exit| Done
```

#### Sufficiency Assessment

At each hop, the evaluator produces:

```json
{
  "is_sufficient": false,
  "confidence": 0.65,
  "missing_aspects": ["Low-value asset exemption criteria", "Lease term definition"],
  "follow_up_refs": ["IFRS 16.5", "IFRS 16.B3"],
  "early_exit": false,
  "early_exit_reason": null
}
```

`follow_up_refs` feed directly into the next hop's retrieval, giving the engine explicit guidance on which paragraphs to fetch next.

#### Qdrant Retrieval (`qdrant_service.py`)

Each retrieval call:
1. Embeds the current query using OpenAI embeddings (cached via `embedding_cache.py` with MD5 keys).
2. Searches the `ifrs_pwc` Qdrant collection with optional metadata filters (e.g. `{"ifrs_standards": ["IFRS 10", "IFRS 16"]}`).
3. Optionally searches the ephemeral user document collection.
4. Merges results, deduplicates by chunk ID, and optionally reranks with Cohere.

#### User Document Integration (`user_doc_indexer.py`)

When a session starts:
1. The document text is split into chunks (~500 tokens with overlap).
2. Each chunk is embedded and upserted into a temporary Qdrant collection named `user_{session_id}`.
3. The collection is searched in parallel with the IFRS collection during every retrieval hop.
4. The collection is deleted on WebSocket close via `user_doc_indexer.cleanup()`.

---

### 4.5 Multi-Agent Reasoning Chain

**File:** `src/services/core/agent_chain.py`

The three-agent chain implements a structured debate-and-judge pattern. All confirmed issues are processed **concurrently** using `asyncio.gather`, with each issue receiving its own isolated RAG context.

#### Execution in `full_ab` Mode (per-issue parallel phase)

```mermaid
sequenceDiagram
    participant WS as websocket_router
    participant A as Agent A (GPT-5 Nano)
    participant B as Agent B (GPT-5 Mini)
    participant C as Agent C (GPT-5 Mini)

    WS->>A: issue + doc_facts + qdrant_context + scratchpad + criteria_checklist
    A-->>WS: primary_analysis, preliminary_conclusion, checklist_responses

    WS->>B: issue + doc_facts + qdrant_context + scratchpad + Agent A output
    B-->>WS: challenges, alternative_treatments, weaknesses_identified

    Note over WS: full_ab mode: return A+B, defer Agent C
    WS->>WS: Hold A+B outputs for all issues
```

#### Agent A Inputs

- `ISSUE` — the specific accounting issue text
- `DOC FACTS` — full document text + entity context
- `QDRANT CONTEXT` — formatted chunks from the IFRS and user collections
- `RAG SCRATCHPAD` — structured facts discovered during RAG
- `RLM SUB-QUERY RESULTS` — summarised outputs from RAG sub-queries
- `Criteria Checklist` — injected from `criteria_checklists.py` for the relevant standard

#### Agent B Focus

Agent B is deliberately constrained to **top 3–5 critical challenges** only, to keep output quality high. It specifically looks for:
- Alternative treatments not considered by Agent A
- Missed IFRS scope exceptions
- Unsupported assumptions about control or ownership
- Missing per-entity analysis depth

#### System Prompt Architecture

All three agents share a **base system prompt** that includes:
- Mandatory knowledge-base-only rule (no hallucinated citations)
- Confidence gate rule (flag if fewer than 2 corroborating sources)
- Citation format requirements (`[PwC Manual, Ch.X, Para X.XX]`)
- Counter-factual requirement
- The full `ACCOUNTING_LENS_PROMPT` from `accounting_lens.py` (covers 16 standards and cross-cutting rules)

Plus a **perspective instruction** appended per call:
- **Neutral**: balanced technical analysis
- **Conservative**: restrictive interpretations, flag uncertainty
- **Aggressive**: entity-favourable interpretations that remain IFRS-compliant

---

### 4.6 Synthesis and Self-Critique

#### Synthesis — Agent C (`mode="synthesis"`)

Agent C runs once across all issues. It receives:
- The full document context
- All per-issue Agent A + B outputs concatenated
- All Qdrant chunks

Agent C is required to produce a **formal Big 4 accounting memorandum** with:

```
title_and_disclaimer    Draft Memo banner + AI disclaimer
background              Narrative prose (4 paragraphs) + Mermaid group structure diagram
accounting_analysis     Per-issue sections:
  └─ Issue N header
  └─ Principles and application (intro)
  └─ Overview of [IFRS X] principles (prose)
  └─ Application of principles (per entity, per criterion)
  └─ Counter-factual (why alternative was rejected)
  └─ Conclusion on Issue N
  └─ Gaps and outstanding matters
conclusion              Summary + treatment table + next steps numbered list
```

The output is enforced to comply with **PwC writing standards**: British English spelling (`-ise`, `-our`, `-re` endings), active voice, Oxford comma, no contractions, sentence-case headings, dual-source citations on every statement.

#### Self-Critique Loop

```mermaid
graph TD
    Draft[Synthesised Memo] --> CircuitBreaker{Confidence > 0.95\nor Time > 4 min?}
    CircuitBreaker -- Yes --> Skip[Skip — go to HITL check]
    CircuitBreaker -- No --> Critic[GPT-5 Mini Self-Critic\nreasoning: low]
    Critic --> HasGaps{has_gaps?}
    HasGaps -- No --> Skip
    HasGaps -- Yes --> GapQ[Up to 5 gap_queries]
    GapQ --> ParRAG[Parallel Gap-Fill RAG\n2 hops each]
    ParRAG --> NewChunks[Augmented Qdrant Results]
    NewChunks --> ReAgent[Agent C Re-Synthesis]
    ReAgent --> Skip
```

The self-critic reviews for four categories:
1. IFRS paragraphs cited without source support
2. Entities lacking sufficient per-entity analysis
3. Alternative treatments not fully explored
4. Missing exemption criteria analysis

It is explicitly prohibited from identifying new issues or decomposing the user's issue list.

---

### 4.7 Human-in-the-Loop Gate

**Trigger conditions:**
- `confidence_score < 0.90`
- `needs_human_input = true` (set by Agent C)

```mermaid
sequenceDiagram
    participant WS as websocket_router
    participant FE as Frontend
    participant Expert as Expert Reviewer

    WS->>FE: {"type": "intervention_required", "payload": {question, source_refs}}
    FE->>Expert: Show intervention panel with bulleted questions
    Expert->>FE: Type resolution / additional information
    FE->>WS: {"action": "resolve_intervention", "resolution_data": "..."}
    WS->>WS: Append human input to doc_context
    WS->>WS: Re-synthesis (Agent C, mode="synthesis")
    WS->>FE: {"type": "analysis_complete", "payload": {...}}
```

The intervention question is always a short bulleted list of specific, answerable questions (not a paragraph). For example:
- Are the Trustees independent external persons or nominees of the Operating Company?
- Has the Operating Company provided any explicit guarantees or funding commitments to the Trust?
- Are the NVF mechanics captured in the final signed legal agreements?

When re-synthesising after HITL, Agent A and Agent B are **not re-run** — their outputs are reused. Only Agent C (synthesis mode) is called again with the augmented context.

---

### 4.8 Export and Output

**File:** `src/routers/export_router.py`
**Endpoint:** `POST /api/export/docx`

Receives the `analysis_output` JSON from the frontend and generates a formatted Microsoft Word document using `python-docx`. The DOCX includes:
- Title and disclaimer
- Background section with group structure description
- Per-issue accounting analysis
- Overall conclusion and next steps

The document is returned as a binary `application/vnd.openxmlformats-officedocument.wordprocessingml.document` response for direct browser download.

---

## 5. Data Flow Diagrams

### 5.1 Upload Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as upload_router.py
    participant DS as document_scanner.py
    participant DocSvc as document_service.py
    participant DB as SQLite

    FE->>API: POST /api/upload (multipart files + issue_statement)
    API->>DocSvc: Fast PDF/DOCX/TXT extraction
    DocSvc-->>API: raw text (fast pass)
    API->>DS: full_scan(text, issue_statement)
    DS->>DS: Stage 1A: detect_domains (GPT-5 Nano)
    DS->>DS: Stage 1B: focused_scan × top 2 standards (parallel)
    DS-->>API: verified_issues + additional_issues
    API->>DB: save_session(session_id, text, scan_results)
    API-->>FE: {session_id, verified_issues, additional_issues, document_type}
    API->>API: BackgroundTask: high-fidelity extraction + numerical extraction
    API->>DB: update session: is_high_fidelity=true, enriched text

    FE->>API: POST /api/confirm-issues (session_id, confirmed_issues, perspective)
    API->>DB: update session with confirmed issues + perspective
    API-->>FE: {session_id, confirmed_issues}
```

### 5.2 WebSocket Analysis Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant WS as websocket_router.py
    participant UDI as user_doc_indexer.py
    participant EE as entity_extractor.py
    participant RAG as recursive_rag.py
    participant AC as agent_chain.py
    participant LLM as llm_service.py

    FE->>WS: WS connect + start_analysis{document_text, confirmed_issues, perspective}
    WS->>WS: Quality gate (heuristic section checks)
    WS-->>FE: logs: section check results

    WS->>UDI: index_document(session_id, document_text)
    UDI->>Qdrant: create ephemeral collection user_session_id
    UDI-->>WS: user_collection name

    WS->>EE: extract_entities(doc_text, confirmed_issues)
    EE-->>WS: entities list + group_structure_summary
    WS->>EE: build_entity_issue_queries(entities, confirmed)
    EE-->>WS: entity × issue sub-queries

    loop Per sub-query (parallel via asyncio.gather)
        WS->>RAG: run(query, filters, user_collection, max_hops)
        RAG-->>WS: {documents, sub_query_results, scratchpad}
    end

    loop Per confirmed issue (parallel via asyncio.gather)
        WS->>LLM: analyze_issue(issue, doc_context, qdrant, mode=full_ab)
        LLM->>AC: run_chain(mode=full_ab)
        AC-->>LLM: {agent_a, agent_b}
        LLM-->>WS: per-issue A+B output
    end

    WS->>LLM: analyze_issue(all issues, synthesis_context, mode=synthesis)
    LLM->>AC: run_chain(mode=synthesis)
    AC-->>LLM: {confidence_score, analysis_output, needs_human_input}
    LLM-->>WS: synthesis result

    alt confidence < 0.95 and time < 4 min
        WS->>WS: Self-critique (GPT-5 Mini)
        WS->>RAG: gap-fill queries (parallel, 2 hops each)
        WS->>LLM: re-synthesis
    end

    alt confidence < 0.90 or needs_human_input
        WS-->>FE: intervention_required
        FE-->>WS: resolve_intervention
        WS->>LLM: re-synthesis with human input
    end

    WS-->>FE: analysis_complete{analysis_output, confidence_score}
    WS->>UDI: cleanup(session_id)
```

### 5.3 Recursive RAG Loop Detail

```mermaid
graph TD
    Entry([Entry: query, filters, max_hops, user_collection]) --> Peek

    Peek[_peek_context\nInitial broad semantic search\nIFRS + user collections] --> Decompose

    Decompose[_decompose_query\nGPT-5 Mini breaks query\ninto targeted sub-queries] --> Loop

    Loop([Hop N starts]) --> Embed[Embed current query\nembedding_cache.py]
    Embed --> QSearch[Search ifrs_pwc\nwith metadata filters]
    QSearch --> UserSearch[Search user collection\nin parallel]
    UserSearch --> GraphCheck{ifrs_graph.json\nany cross-refs for\nretrieved chunk IDs?}
    GraphCheck -- Yes --> GraphFetch[Retrieve referenced paragraphs\nby ID from Qdrant]
    GraphCheck -- No --> Merge2[Merge results]
    GraphFetch --> Merge2
    Merge2 --> Rerank[Cohere Rerank\nor passthrough]
    Rerank --> Dedup[Deduplicate by chunk ID\nagainst seen_doc_ids]
    Dedup --> EvalPrompt[_evaluate_context\nGPT-5 Mini: SufficiencyAssessment]

    EvalPrompt --> SuffCheck{Sufficient?}
    SuffCheck -- early_exit=true --> Exit([Return: early exit\ndocuments + scratchpad])
    SuffCheck -- is_sufficient=true --> Return([Return: documents\n+ sub_query_results\n+ scratchpad])
    SuffCheck -- insufficient + hops left --> Rewrite[_reformulate_query\nuses scratchpad + missing_aspects\n+ follow_up_refs]
    Rewrite --> UpdateScratch[_update_scratchpad\nadd new facts]
    UpdateScratch --> Loop
    SuffCheck -- insufficient + max_hops reached --> Return
```

### 5.4 Agent Chain Detail

```mermaid
graph TD
    Input([Issue + Doc Context +\nQdrant Chunks + Scratchpad +\nCriteria Checklist]) --> ModeCheck{mode?}

    ModeCheck -- full_ab --> AgentA
    ModeCheck -- synthesis --> AgentC2

    AgentA[Agent A: Primary Analyst\nGPT-5 Nano, low reasoning\nmax 8192 tokens\ntemp=0.2]
    AgentA --> AOut[primary_analysis\npreliminary_conclusion\nkey_criteria_used\nentities_analyzed\nchecklist_responses]

    AOut --> AgentB[Agent B: Devil's Advocate\nGPT-5 Mini, medium reasoning\nmax 8192 tokens\ntemp=0.1]
    AgentB --> BOut[challenges\nalternative_treatments\nweaknesses_identified\nmissing_entity_analysis]

    BOut --> FullABReturn([Return A+B for synthesis queue])

    AgentC2[Agent C: Quality Judge\nGPT-5 Mini, high reasoning\nmax 32768 tokens\ntemp=0.1]
    AgentC2 --> COut[confidence_score\nneeds_human_input\nintervention_question\nanalysis_output\nrationale_document]

    COut --> FinalOut([Final memo JSON])
```

---

## 6. Model Tier Architecture

The system uses a tiered approach to model selection, balancing speed and quality at each stage.

```mermaid
graph LR
    subgraph "GPT-5 Nano — Speed Tier"
        N1[Stage 1A Domain Detection\nreasoning: minimal]
        N2[Stage 1B Criteria Scans\nreasoning: minimal]
        N3[Entity Extraction\nreasoning: minimal]
        N4[Agent A Primary Analyst\nreasoning: low]
    end

    subgraph "GPT-5 Mini — Quality Tier"
        M1[RAG Sufficiency Evaluation\nreasoning: low]
        M2[RAG Query Reformulation\nreasoning: low]
        M3[Agent B Devil's Advocate\nreasoning: medium]
        M4[Agent C Synthesis\nreasoning: high]
        M5[Self-Critique Reviewer\nreasoning: low]
        M6[Re-Synthesis after HITL\nreasoning: high]
    end
```

| Stage | Model | Reasoning | Max Tokens | Rationale |
|-------|-------|-----------|------------|-----------|
| Stage 1A domain detection | Nano | minimal | 2,048 | Fast classification, low stakes |
| Stage 1B criteria scan | Nano | minimal | 4,096 | Discovery pass, not final analysis |
| Entity extraction | Nano | minimal | 4,096 | Structured extraction, factual |
| RAG sufficiency evaluation | Mini | low | 1,024 | Iterative, many calls |
| RAG reformulation | Mini | low | 512 | Short query rewrite |
| Agent A | Nano | low | 8,192 | First-pass analysis per entity |
| Agent B | Mini | medium | 8,192 | Critical evaluation needs more depth |
| Agent C (synthesis) | Mini | high | 32,768 | Full memo — highest quality required |
| Self-critique | Mini | low | 2,048 | Gap identification only |

All models use `response_format: {"type": "json_object"}` to enforce structured output. JSON parsing includes a markdown code block stripper to handle models that wrap JSON in fences.

---

## 7. Knowledge Base Architecture

### IFRS Manual Vector Store (Qdrant Cloud)

```
Collection: ifrs_pwc
├── Vector size: 1,536 (text-embedding-3-small or ada-002)
├── Distance: Cosine
└── Payload schema per chunk:
    ├── text: str          — chunk content
    ├── source_file: str   — e.g. "IFRS 10 — Consolidated Financial Statements.pdf"
    ├── ifrs_standards: List[str]  — e.g. ["IFRS 10"]
    ├── reference_standard: str    — primary standard reference
    ├── faq_id: str | null         — FAQ/Q&A identifier if applicable
    └── ex_id: str | null          — example identifier if applicable
```

The corpus is the full PwC Manual of Accounting — IFRS, chunked and embedded via the scripts in `scripts/vectorization/`. The pipeline:
1. `ifrs_toc_stripper_v2.py` — strips table-of-contents noise from raw scraped PDFs.
2. `ifrs_chunker_v1.py` — splits content into semantically coherent chunks (~500 tokens).
3. `ifrs_embedder_v1.py` — embeds and upserts chunks into Qdrant.

### IFRS Knowledge Graph (`ifrs_graph.json`)

Built by `src/scripts/build_ifrs_graph.py` from Qdrant payload inspection:

```json
{
  "IFRS 10.7": ["IFRS 10.B2", "IFRS 10.B3", "IFRS 10.B4"],
  "IFRS 16.9": ["IFRS 16.B33", "IFRS 16.B34", "IFRS 16.5a"],
  ...
}
```

- Maps standard paragraph IDs to arrays of known cross-referenced paragraph IDs.
- Used by the RAG engine's "Fast Lane" to instantly resolve cross-references without an additional LLM reformulation hop.
- Rebuilt periodically as the corpus or knowledge graph requirements evolve.

### Ephemeral User Collections

```
Collection: user_{session_id}   (created at runtime, deleted after analysis)
├── Same vector size as ifrs_pwc
└── Payload per chunk:
    ├── text: str
    ├── source_file: str    — original filename
    ├── chunk_index: int
    └── session_id: str
```

Chunking parameters: ~500 tokens per chunk, 50-token overlap, minimum 100 characters.

---

## 8. Infrastructure and Deployment

### Docker Compose (Local Development)

```yaml
services:
  backend:
    build: .                     # Multi-stage Dockerfile
    ports: ["8000:8000"]
    env_file: .env
    volumes: ["./src/data:/app/src/data"]   # Persist SQLite

  frontend:
    build: ./frontend/Dockerfile
    ports: ["3000:80"]
    depends_on: [backend]
```

### Dockerfile (Multi-Stage)

```
Stage 1 (node:18):
  - npm ci in frontend/
  - npm run build → frontend/dist/

Stage 2 (python:3.11-slim):
  - pip install -r requirements.txt
  - COPY src/ frontend/dist/ into /app
  - mkdir src/data (SQLite persistence)
  - CMD: uvicorn src.main:app --host 0.0.0.0 --port $PORT
          --ws-ping-interval 20 --ws-ping-timeout 20
          --timeout-keep-alive 75
```

### Google Cloud Run

```
Region:       africa-south1
CPU:          4 vCPU
Memory:       4 GiB
Timeout:      3600s (1 hour)
Session Affinity: enabled (required for WebSocket)
Concurrency:  default (80 per instance)
```

The frontend is served as static files from the same container (`frontend/dist/`), avoiding cross-origin issues and simplifying deployment. A catch-all SPA route in `main.py` serves `index.html` for all non-API paths.

### WebSocket Keepalive

Cloud Run has a 60-second idle timeout. Three mechanisms keep WebSocket connections alive:
1. **uvicorn `--ws-ping-interval 20`** — protocol-level ping every 20 seconds.
2. **Heartbeat task in `websocket_router.py`** — sends `{"type": "heartbeat"}` every 10 seconds from the application layer.
3. **Cloud Run `--session-affinity`** — ensures repeated requests route to the same instance.

---

## 9. Quality and Safety Mechanisms

### Citation Integrity

- Every analytical statement must cite both a Viewpoint/PwC Manual source and a User Document source.
- If no user document source exists: `[User Doc: NOT FOUND — fact assumed from context]`.
- If fewer than 2 corroborating sources support a claim: flagged as low confidence.
- Fabricated paragraph numbers: explicitly prohibited in base system prompt.

### Structure Loyalty

- The scanner's bucket logic guarantees a 1:1 mapping between user-stated issues and verified issues.
- Agent C's synthesis prompt explicitly requires a 1:1 issue–section mapping in the memo output.
- The self-critique reviewer is prohibited from adding, splitting, or combining issues.

### Rate Limiting (`rate_limiter.py`)

- Async semaphores throttle concurrent OpenAI API calls.
- `throttled_chat_create` and `throttled_chat_parse` wrap all LLM calls.
- Exponential backoff via `tenacity` on entity extraction and scanner calls.

### Confidence Gating

```
Score   Outcome
≥ 0.95  Skip self-critique (high confidence, save time)
≥ 0.90  Proceed to output
< 0.90  Trigger HITL pause
```

### Document Quality Gate

A heuristic section check at the start of the WebSocket pipeline warns (non-blocking) if the document is missing:
- Accounting policies section
- Financial statement notes
- Statement of financial position / balance sheet

---

## 10. Key Design Decisions

### 1. Stateless WebSocket Analysis

The WebSocket pipeline operates in a stateless manner: the frontend sends the full `document_text` and `confirmed_issues` in the `start_analysis` message. This avoids the complexity of re-fetching from SQLite in the analysis path and makes the pipeline independently testable.

The SQLite session store is used in the upload and confirm-issues flow to hold text between HTTP requests (upload → confirm), but the WebSocket analysis does not depend on it.

### 2. Parallel-Everything Design

Wherever independent work exists, `asyncio.gather` is used:
- Stage 1B scans: top 2 standards in parallel.
- Entity × issue RAG sub-queries: all in parallel.
- Per-issue Agent A + B: all issues in parallel.
- Gap-fill RAG queries: all in parallel.

This means wall-clock time grows with the complexity of a single issue, not with the number of issues.

### 3. `full_ab` Mode and Deferred Synthesis

Running Agent C (the most expensive model call) once across all issues — rather than once per issue — substantially reduces latency and cost while preserving memo coherence. Agent C in synthesis mode has access to all per-issue A+B outputs, giving it full context to write a unified document.

### 4. Criteria Checklist Injection

Injecting a standard-specific checklist into Agent A ensures that the analysis does not miss specific required criteria. For example, the IFRS 16 checklist forces explicit assessment of: lease identification, variable payments, extension options, discount rate determination, and low-value/short-term exemptions.

### 5. Graph Routing as a Reliability Mechanism

Purely semantic retrieval can miss specific paragraph citations. The IFRS knowledge graph provides a deterministic fallback: once a core paragraph is found, all known cross-references are fetched unconditionally. This is particularly important for IFRS 10 (consolidated financial statements) and IFRS 16 (leases), which have dense internal cross-reference structures.

### 6. Ephemeral User Collections over In-Memory Indexing

Earlier versions used an in-memory cosine similarity index (`user_document_index.py`) for user document search. The current architecture uses an ephemeral Qdrant collection (`user_doc_indexer.py`) instead, providing:
- True semantic vector search (not cosine on raw embeddings).
- Metadata filtering capability.
- Consistent API with the IFRS collection.
- Automatic cleanup on session end.

---

*This document describes the CMAAS Agents system as implemented in the v4 codebase. For setup instructions, see `README_INSTRUCTIONS.md`. For a concise pipeline summary, see `RAG_ARCHITECTURE.md`.*
