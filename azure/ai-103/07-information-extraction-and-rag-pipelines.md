# AI-103 Domain 5: Implement Information Extraction Solutions (10–15%)

> Folder: `azure/ai-103/`
> Prerequisite: `01-azure-ai-foundry-fundamentals.md`, `03-generative-ai-apps-with-foundry.md`
> Official sub-domains: retrieval and grounding pipelines; extracting content from documents.
> This domain is the concrete "how do you actually build it" answer to the RAG pattern introduced conceptually in the generative-AI file — read that file's RAG section first if you haven't.

---

## Step 1: Why this domain exists separately from "Build generative applications" (Domain 2)

Domain 2 covered RAG as a PATTERN (retrieve, then generate, grounded in retrieved content) and WHY it beats fine-tuning for changing knowledge. Domain 5 is about the PIPELINE that makes retrieval possible in the first place — getting raw, messy source content (PDFs, scanned documents, images, audio, video) into a searchable, retrievable form in the first place. **Without a solid Domain 5 pipeline, Domain 2's RAG pattern has nothing correct to retrieve from** — this domain is the foundation the other one depends on, even though it's tested as a separate skill area.

---

## Step 2: Build Retrieval and Grounding Pipelines

### Ingesting and indexing content: documents, images, audio, video

The pipeline shape, end to end:

```mermaid
flowchart LR
    Src[Source content:<br/>documents, images, audio, video] --> Extract[Content extraction<br/>OCR, transcription, layout]
    Extract --> Chunk[Segmentation / chunking]
    Chunk --> Embed[Generate embeddings]
    Embed --> Index[(Azure AI Search index:<br/>vector + keyword fields)]
    Index --> Retrieve[Hybrid/semantic/vector search at query time]
```

**Why every modality funnels through "content extraction" before indexing, regardless of source type:** a search index fundamentally indexes TEXT (and vectors derived from text) — an image, an audio file, or a video isn't directly searchable as raw bytes. Every modality must first be converted into a text-and-metadata representation (OCR for documents/images, transcription for audio/video) before it can be chunked, embedded, and indexed. This is precisely where **Azure Content Understanding** (from the computer-vision file) does double duty: it's simultaneously a Domain 3 visual-understanding tool AND the Domain 5 content-extraction stage for non-text modalities feeding a RAG pipeline.

### Configuring semantic search, hybrid search, and vector search for grounding

Restating and extending the Domain 1 comparison with the specific mechanics:

- **Vector search** — the query is embedded into the same vector space as the indexed content; results are ranked by embedding similarity (e.g., cosine similarity) — captures semantic/paraphrase matches.
- **Keyword search** — traditional inverted-index term matching — captures exact terminology, codes, IDs.
- **Semantic search** — often refers to an additional RE-RANKING layer applied on top of initial results (vector and/or keyword), using a more sophisticated relevance model to reorder results by deeper semantic relevance than the initial retrieval pass alone provides — think of it as a precision-focused second pass over a recall-focused first pass.
- **Hybrid search** — combines vector AND keyword retrieval (often with semantic re-ranking on top), generally the RECOMMENDED default for RAG grounding, per the Domain 1 file — because it captures both semantic intent and lexical precision simultaneously, and neither vector-only nor keyword-only search alone reliably covers both.

**The layered mental model worth internalizing:** keyword and vector search are two different RETRIEVAL strategies (how you find candidates); semantic re-ranking is a REFINEMENT layer applied after retrieval (how you re-order what you found for relevance). A strong exam answer to "how do you maximize grounding quality" often names BOTH layers — hybrid retrieval AND semantic re-ranking — not just one.

### Implementing enrichment via custom or built-in skills for text, images, and layout

**Enrichment** refers to processing steps applied to content DURING ingestion that add value beyond raw extraction — e.g., generating a description of an image within a document, extracting key phrases from text, preserving table/layout structure so tabular relationships aren't lost when a document is chunked into flat text. Azure AI Search supports both **built-in skills** (prebuilt enrichment steps, e.g., OCR, key phrase extraction) and **custom skills** (your own logic, e.g., a business-specific classification step) composed into an **enrichment pipeline** (traditionally called a "skillset").

**Why layout preservation specifically is worth calling out:** a table flattened into plain text during naive extraction can lose the row/column relationships that gave the data its meaning (e.g., "which price belongs to which product" becomes ambiguous once table structure is discarded) — this is exactly why Content Understanding's content-extraction stage explicitly preserves "layout elements like paragraphs, sections, and tables" rather than emitting undifferentiated plain text, and why a RAG pipeline ingesting tabular documents needs enrichment that's layout-AWARE, not just OCR that extracts raw characters.

### Configuring RAG ingestion flow, including documents and OCR

The concrete, document-specific version of the pipeline diagram above: **OCR** (optical character recognition) is the specific content-extraction mechanism for TEXT embedded in scanned/image-based documents (as opposed to natively digital, already-text-based documents like a Word doc or a text-based PDF, which don't need OCR to extract their text). **Recognize the distinction in scenario questions:** "scanned paper forms" or "photographed receipts" signals OCR is REQUIRED as part of the ingestion flow; "native digital documents with selectable text" signals OCR may be unnecessary overhead, since the text is already machine-readable.

### Connecting retrieval pipelines directly to workflows and agent tools

This closes the loop back to Domain 2's agent material: a retrieval pipeline built here (an Azure AI Search index, populated via this ingestion flow) becomes CONSUMABLE by an agent as a TOOL (recall "retrieval as a tool" from the agents file) — the agent decides when to invoke it, rather than the pipeline being a fixed, always-executed step. **This is the concrete technical link between "how do you build a search index" (this domain) and "how does an agent use search" (Domain 2)** — the same underlying index serves both a simple always-retrieve RAG flow and a more autonomous agent's conditional retrieval tool call.

---

## Step 3: Extract Content from Documents

### Multimodal pipelines combining OCR, layout analysis, and field extraction

Restates Content Understanding's document capabilities (introduced in the computer-vision file) specifically FOR the information-extraction domain: OCR gets you raw text, layout analysis preserves structural relationships (tables, sections, headers), and field extraction (via the Extract/Classify/Generate methods from the computer-vision file) pulls out the SPECIFIC structured values a downstream process needs (e.g., an invoice's total amount, due date, vendor name) — the combination of all three is what turns an unstructured scanned document into structured, actionable data, rather than any single stage alone being sufficient.

### Producing clean, grounded representations for agents and RAG via Content Understanding

Directly from Content Understanding's own documented use case for "agentic applications": it turns "messy, multimodal file inputs into predictable, standardized inputs," delivering "clean markdown representations for reasoning and knowledge workflows" when unstructured output is wanted, or "schema-aligned key-value fields with confidence scores and grounding" when structured output is wanted. **Why BOTH output shapes matter, and are not redundant:** markdown output suits RAG/search ingestion and general reasoning (a human- and model-readable clean document); structured JSON output suits AUTOMATION and analytics workflows (a downstream system consuming specific fields programmatically) — a scenario emphasizing "feed this into a search index for an agent to reason over" points to markdown output; a scenario emphasizing "automatically populate our ERP system's invoice fields" points to structured JSON output.

### Implementing analyzers for structured or markdown output for downstream reasoning

Ties directly back to the analyzer concept from the computer-vision file: configure an analyzer's output format (structured JSON matching a defined schema, vs. markdown) based on which downstream consumer (an automation system vs. a RAG/reasoning pipeline) the extracted content is actually feeding — this is the same "match the tool/format to the actual downstream requirement" discipline that recurs throughout every domain in this exam.

---

## Summary

- Domain 5 is the pipeline foundation Domain 2's RAG pattern depends on — every modality (document, image, audio, video) must go through content extraction before it's chunkable, embeddable, and indexable.
- Hybrid search (vector + keyword) plus semantic re-ranking is the layered, recommended default for grounding quality — retrieval strategy and re-ranking are two distinct layers, not one decision.
- Layout-aware enrichment (preserving tables/structure) matters specifically because naive flat-text extraction can destroy the relationships (e.g., row/column associations) that gave structured content its meaning.
- OCR is required for scanned/image-based documents but often unnecessary overhead for natively digital, already-text-based documents — a scenario's document TYPE tells you which applies.
- A retrieval pipeline (Azure AI Search index) is dual-purpose: it can back a fixed always-retrieve RAG flow (Domain 2) or serve as a conditional agent tool (also Domain 2) — same index, two different consumption patterns.
- Content Understanding's markdown output serves RAG/reasoning consumers; its structured JSON output serves automation/analytics consumers — choose based on the actual downstream system, not by default.

## Interview/Exam-style Questions

**Basic:** Why must every content modality (image, audio, video) go through a content-extraction step before it can be indexed for search?
**Intermediate:** What's the difference between vector search, keyword search, and semantic re-ranking, and why does a strong grounding-quality answer usually combine more than one of these?
**Scenario:** A RAG pipeline ingests pricing tables from PDFs, but retrieved answers keep confusing which price belongs to which product. Diagnose the likely pipeline stage at fault and the fix.
**Scenario:** One system needs extracted invoice data to auto-populate an ERP system; another needs the same invoices searchable by an agent for Q&A. Do these two consumers need the same Content Understanding output format? Justify your answer.
**Applied:** Design the ingestion flow for a mixed batch of native-digital contracts and scanned, handwritten intake forms — identify where the flow must branch and why a single uniform pipeline would underserve one of the two document types.

## Folder Complete — What You've Covered

This completes all five AI-103 domains:
1. `02-plan-and-manage-ai-solutions.md` — infrastructure, deployment, security, responsible AI governance
2. `03-generative-ai-apps-with-foundry.md` + `04-building-ai-agents.md` — the largest domain: generative apps, RAG-as-pattern, and full agent-building
3. `05-computer-vision-and-multimodal.md` — generation/editing and multimodal understanding
4. `06-text-analysis-and-speech.md` — generative text analysis and speech modalities
5. `07-information-extraction-and-rag-pipelines.md` (this file) — the retrieval/extraction pipeline underpinning RAG

**Recommended next step:** revisit `00-exam-overview-and-study-plan.md`'s domain weightings and do a self-check pass — for each domain, try explaining its core decision framework out loud without notes before treating it as exam-ready.
