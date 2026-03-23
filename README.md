# CMAAS Agents: IFRS Analysis System

This repository contains the codebase for the **IFRS Analysis Agent System**, an AI-driven platform for technical accounting research and analysis. It leverages advanced RAG techniques and a multi-agent orchestration layer to produce partner-ready IFRS accounting memoranda.

## Core Features

- **Two-Stage Document Scanner**: A phased approach to issue discovery that first detects IFRS domains (Stage 1A), then runs standard-specific criteria checklist scans (Stage 1B) to prevent attention dilution and ensure complete issue coverage.
- **Stateful Recursive RAG**: An iterative retrieval engine built on a Recursive Language Model (RLM) architecture. Features query decomposition, deterministic graph routing via a pre-built IFRS knowledge graph, multi-hop retrieval, and a stateful scratchpad that tracks discovered facts across hops.
- **Multi-Agent Reasoning Chain**: A peer-reviewed analysis process involving three specialised agents run concurrently per issue:
  - **Agent A (Primary Analyst)**: First-pass deep analysis mapping facts to standard criteria, per entity.
  - **Agent B (Devil's Advocate)**: Challenges assumptions, identifies alternative treatments, and flags missing coverage.
  - **Agent C (Quality Judge)**: Resolves disputes, enforces citation requirements, and produces the final partner-ready memo.
- **Self-Critique and Gap-Filling**: After synthesis, the system reviews the draft memo for gaps and, if found, performs targeted re-retrieval and re-synthesis (one pass maximum).
- **Human-in-the-Loop (HITL)**: A real-time confidence gate that pauses the pipeline if confidence drops below 0.90, surfacing specific intervention questions to an expert reviewer.
- **PwC IFRS Manual Integration**: Powered by a Qdrant Cloud vector database containing the full corpus of the PwC Manual of Accounting — IFRS, with metadata-filtered retrieval per standard.
- **Ephemeral User Document Indexing**: User-uploaded documents are chunked, embedded, and indexed into a temporary Qdrant collection at runtime, enabling semantic search directly against the user's document alongside the IFRS manual.
- **DOCX Export**: Produces a formatted Word document from the final analysis output.

## Getting Started

For full setup instructions, environment variables, and deployment guidance, see [README_INSTRUCTIONS.md](./README_INSTRUCTIONS.md).

For a detailed explanation of the system architecture and design decisions, see [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md).

## Tech Stack

- **Backend**: FastAPI, Python 3.11, OpenAI (GPT-5 Mini / GPT-5 Nano), Qdrant Cloud, Cohere Rerank, WebSockets, aiosqlite.
- **Frontend**: React 19, Vite, TypeScript, Tailwind CSS, Lucide Icons.
- **Quality**: Ruff, Mypy, ESLint, Prettier, pre-commit hooks.
- **Deployment**: Docker, Google Cloud Run.
