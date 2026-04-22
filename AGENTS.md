# AGENTS.md

## Project name
Auto Long-Document Generator MVP

## Project goal
This repository implements a minimum viable system that generates a formal long document from a corpus of public arXiv papers.

The system is a technical-chain demo for a future bid-document generation system.
At this stage, it is NOT a real bidding system and must NOT claim business-grade bidding compliance.

Core workflow:
1. Parse a directory of arXiv PDFs
2. Build structured document assets
3. Create a document plan from a user topic
4. Retrieve evidence and style snippets
5. Generate sections one by one
6. Assemble a final `.docx`
7. Run a lightweight review pass

## Stage boundary
This project is developed in 3 stages.

### Stage 1
Scaffold, config, data models, ingest, parser, mock llm, mock embeddings, and structured parsed outputs.

### Stage 2
Asset indexing, retrieval, planning, section generation, intermediate JSON outputs.

### Stage 3
Docx assembly, review pipeline, README, tests, end-to-end demo polish.

## Non-goals
Do NOT implement the following in the MVP:
- real bidding compliance checking
- commercial quote tables
- OCR-heavy scanned document workflow
- complex image understanding or chart recreation
- frontend UI
- distributed services
- multi-user auth
- production deployment infrastructure

## Engineering rules
1. Keep the project modular.
2. Prefer simple, stable libraries over complex frameworks.
3. Every important stage must save intermediate JSON artifacts.
4. Avoid hard-coding arXiv assumptions into core abstractions.
5. Design the system so future data sources can be swapped in.
6. LLMs are only for planning, generation, summarization, and review suggestions.
7. Parsing, structure recovery, indexing, docx assembly, and validation must be code-driven.
8. Do not generate the whole long document in one shot. Planning first, then section-by-section generation.
9. Preserve backwards compatibility with previously created JSON schemas unless explicitly necessary to change them.
10. If a schema changes, update docs and migration notes.

## Output artifacts
The repository should eventually support these artifacts:
- parsed_docs.json
- asset_index.json
- document_plan.json
- generated_sections.json
- review_report.json
- final_doc_metadata.json
- final.docx

## Code quality expectations
- Python 3.11+
- clear folder structure
- type hints where practical
- comments on non-obvious logic
- logging for key stages
- graceful error handling
- minimal runnable demo

## Preferred libraries
- PyMuPDF or pdfplumber
- camelot or tabula-py for simple tables
- FAISS or Chroma for retrieval
- python-docx for document assembly
- pydantic for core models
- yaml /.env for configuration

## File and module expectations
Expected main modules:
- ingest/
- parser/
- assets/
- retriever/
- planner/
- generator/
- assembler/
- reviewer/
- llm/
- embeddings/
- models/
- utils/

## How to work
When given a task:
1. Read this AGENTS.md first.
2. Inspect the current repo state before making assumptions.
3. Make the smallest change that completes the stage goal.
4. Prefer end-to-end runnable progress over deep but isolated implementation.
5. Do not replace working modules with larger rewrites unless necessary.
6. Keep intermediate outputs inspectable.
7. At the end of each stage, generate a handoff markdown file in `docs/`.

## Done definition
A stage is done only when:
1. the required modules exist,
2. the code runs for the intended scope,
3. required artifacts are produced,
4. README or handoff docs are updated,
5. known limitations are explicitly documented.

## Required handoff
At the end of each stage, create:
- `docs/handoff_stage1.md`
- `docs/handoff_stage2.md`
- `docs/handoff_stage3.md`

Each handoff must include:
- what was completed
- key files and responsibilities
- schema summary
- how to run current demo
- known limitations
- exact next-stage tasks
- warnings about what should not be refactored casually