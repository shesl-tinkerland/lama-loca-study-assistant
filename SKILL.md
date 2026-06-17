---
name: lama-loca-study-assistant
description: >
  Offline AI study assistant that indexes your textbooks and lecture notes,
  then generates exam prep materials, structured summaries, academic reports,
  essays, critical analyses, and PowerPoint presentations — all from your
  own source material. Based on the Lama Loca project
  (https://github.com/emil-a-dev/lama-loca), a RAG pipeline using local
  Qwen LLM, multilingual E5 embeddings, and ChromaDB vector search.
---

# Lama Loca — Study AI Assistant

> **Provenance**
> - Skill URL: https://github.com/emil-a-dev/lama-loca
> - Source URL: https://habr.com/ru/articles/1006662/
> - License: MIT

Upload your textbooks, lecture notes, or study materials (PDF, EPUB, DOCX,
TXT, FB2, HTML, Markdown). The skill indexes content into a vector knowledge
base and generates study artifacts grounded in your own sources.

## Inputs

- **Source files** — one or more textbook/lecture files in PDF, EPUB, DOCX,
  TXT, FB2, HTML, or Markdown format.
- **Topic or question** — a specific exam topic, chapter theme, or study
  question you need material for.
- **Output type** — one of the following:
  - `exam_prep` — key definitions, self-check Q&A, cheat sheet, sample exam
    questions
  - `summary` — structured notes with main concepts, facts, connections
  - `report` — academic report with introduction, analysis, conclusions
  - `essay` — academic essay with thesis, arguments, counterarguments
  - `analysis` — critical analysis: strengths, weaknesses, synthesis
  - `presentation` — 10-15 slide PowerPoint outline
  - `qa` — direct Q&A grounded in source material

## Workflow

1. **Index sources** — parse uploaded files, chunk text (1500 chars,
   300 overlap), embed with multilingual-e5-large, store in ChromaDB.
2. **Retrieve context** — semantic search (top-15 candidates), then
   cross-encoder reranking (top-8 passages) for the user's topic.
3. **Generate output** — Qwen2.5 LLM produces the requested document type
   using structured academic prompts in Russian, grounded in retrieved
   passages.
4. **Export** — deliver as Markdown text; for reports/summaries/essays also
   export DOCX; for presentations export PPTX.

## Output Contract

Return the generated study material as structured Markdown text. Include:
- The document type header
- All sections as specified by the chosen output type
- Source attribution noting which uploaded materials were used
- For exam prep: numbered definitions, Q&A pairs, and a condensed cheat sheet

## Key Technical Details

- **LLM**: Qwen2.5 (3B to 32B, GGUF Q4_K_M quantization), 32K context
- **Embeddings**: intfloat/multilingual-e5-large (multilingual semantic search)
- **Reranker**: cross-encoder/ms-marco-MiniLM-L-12-v2
- **Vector DB**: ChromaDB with persistent storage
- **Sampling**: temperature 0.3, top_p 0.9, repeat_penalty 1.15
- **Fully offline**: no data leaves the local machine

## Language

The system prompt and all generation templates default to Russian
(academic style). The RAG pipeline supports any language through the
multilingual embedding model.
