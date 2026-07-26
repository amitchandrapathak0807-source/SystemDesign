# Question Bank 7: Information Extraction Solutions (Domain 5, 10–15%)

> Companion to `azure/ai-103/07-information-extraction-and-rag-pipelines.md`. 16 questions.

---

**Q1.** Why must every content modality (image, audio, video) go through a content-extraction step before it can be indexed for search?

A) Search indexes can directly index raw image/audio/video bytes without any conversion
B) A search index fundamentally indexes text (and text-derived vectors) — non-text modalities must first be converted into a text-and-metadata representation (OCR, transcription) before they're chunkable, embeddable, and indexable
C) Content extraction is an optional step that only improves aesthetics, not searchability
D) Only documents require content extraction; images and video can be indexed directly

**Answer:** B
**Why:** This is the foundational reason the ingestion pipeline has a universal content-extraction stage regardless of source modality — raw non-text bytes aren't directly searchable.

---

**Q2.** What is the key functional difference between vector search and keyword search?

A) They are functionally identical, just implemented differently
B) Vector search matches by embedding similarity, capturing semantic/paraphrase matches; keyword search matches by exact/fuzzy term matching, capturing exact terminology and codes
C) Keyword search is always more accurate than vector search
D) Vector search only works on images, never on text

**Answer:** B
**Why:** This is the core retrieval-strategy distinction underpinning why hybrid search (combining both) is generally recommended for RAG grounding.

---

**Q3.** What does "semantic re-ranking," layered on top of initial retrieval results, specifically provide?

A) It replaces the need for any initial retrieval step entirely
B) An additional refinement pass using a more sophisticated relevance model to reorder initially-retrieved results by deeper semantic relevance — a precision-focused second pass over a recall-focused first pass
C) It only applies to image content, never text
D) It guarantees zero latency cost

**Answer:** B
**Why:** Semantic re-ranking is a distinct REFINEMENT layer, not a retrieval strategy itself — recognize the two-layer mental model: retrieval strategies (vector/keyword/hybrid) find candidates, re-ranking refines their order.

---

**Q4.** A strong exam answer to "how do you maximize grounding quality" for a RAG pipeline typically names:

A) Vector search alone, since it's the most modern technique
B) BOTH hybrid retrieval (vector + keyword) AND semantic re-ranking as complementary layers, not just one
C) Keyword search alone, since it's the simplest and most reliable
D) Increasing the model's temperature setting

**Answer:** B
**Why:** Naming both layers (retrieval AND re-ranking) demonstrates the fuller mental model — a common exam pattern rewards recognizing that maximizing a quality goal often requires combining complementary mechanisms, not picking just one.

---

**Q5.** A RAG pipeline ingests pricing tables from PDFs, but retrieved answers keep confusing which price belongs to which product. What's the most likely root cause?

A) The generation model is fundamentally incapable of understanding numbers
B) Naive flat-text extraction likely destroyed table structure (row/column relationships) during ingestion — the pipeline needs LAYOUT-AWARE enrichment that preserves tabular relationships, not just raw OCR text
C) The issue is unrelated to the ingestion pipeline and is purely a generation-prompt problem
D) This can only be fixed by switching to a larger language model

**Answer:** B
**Why:** This is the specific, named failure mode of table-structure loss during naive extraction — the fix is layout-preserving enrichment at the INGESTION stage, not a generation-side fix, since the information relationship was already lost before retrieval even happens.

---

**Q6.** What are the three field-generation methods Content Understanding analyzers use (relevant to document extraction specifically)?

A) Upload, Validate, Store
B) Extract, Classify, Generate
C) Parse, Compress, Encrypt
D) Index, Cache, Purge

**Answer:** B
**Why:** Same three methods as in the computer-vision domain (Content Understanding is shared infrastructure across both domains) — Extract pulls literal values, Classify assigns categories, Generate freely produces new derived values like summaries.

---

**Q7.** One downstream system needs extracted invoice data to auto-populate an ERP system; another needs the same invoices searchable by an agent for Q&A. Should both use the same Content Understanding output format?

A) Yes, always use markdown for every downstream consumer
B) No — the ERP automation consumer needs structured JSON matching a defined schema; the RAG/agent search consumer is better served by clean markdown representations for reasoning — choose format based on the actual downstream system
C) Yes, always use structured JSON regardless of consumer
D) Format choice has no effect on either downstream system's ability to consume the data

**Answer:** B
**Why:** This directly tests the markdown-vs-structured-JSON distinction — automation/analytics consumers need schema-aligned fields; RAG/reasoning consumers are better served by clean, readable markdown. Matching format to actual consumer is the tested judgment.

---

**Q8.** Why does OCR matter specifically for "scanned paper forms" or "photographed receipts" but potentially not for "native digital documents with selectable text"?

A) OCR is always required regardless of document type
B) OCR is the mechanism for extracting text from IMAGE-based content where text isn't already machine-readable; natively digital documents already have machine-readable text and may not need OCR as part of the ingestion flow
C) OCR only works on video files, never on documents
D) Native digital documents cannot be processed by Content Understanding at all

**Answer:** B
**Why:** Recognizing document type (scanned/image-based vs. native-digital) determines whether OCR is a necessary pipeline stage — a recurring, specifically-tested distinction.

---

**Q9.** How does a retrieval pipeline (an Azure AI Search index built via this domain's ingestion flow) get CONSUMED by an agent, per the material connecting Domain 5 to Domain 2?

A) It can only ever be used as a fixed, always-executed step in a flow — never as an agent tool
B) The SAME index can serve BOTH a fixed always-retrieve RAG flow AND a conditional agent tool, where the agent decides when to invoke retrieval — two different consumption patterns over one underlying index
C) Agents cannot use Azure AI Search under any circumstances
D) A separate, duplicate index must always be built specifically for agent consumption

**Answer:** B
**Why:** This is the explicit technical link between Domain 5 (building the index) and Domain 2 (agents using retrieval as a tool) — one index, two possible consumption patterns, not a forced duplication.

---

**Q10.** What is "segmentation" (or its document equivalent, "chunking") primarily solving in an ingestion pipeline?

A) Reducing storage costs by deleting content
B) Breaking large source content into retrievable-sized pieces, since retrieving one giant document defeats the purpose of precise grounding
C) Encrypting content for security purposes
D) Automatically translating content into multiple languages

**Answer:** B
**Why:** Chunking/segmentation exists specifically so retrieval can return PRECISE, relevant pieces rather than entire oversized documents, which would dilute grounding precision.

---

**Q11.** What do "built-in skills" and "custom skills," composed into an enrichment pipeline, provide during ingestion?

A) They only affect billing calculations, not content processing
B) Processing steps applied DURING ingestion that add value beyond raw extraction — e.g., generating image descriptions within a document, extracting key phrases, or applying business-specific classification logic
C) They are legacy, deprecated concepts no longer used in current pipelines
D) They exclusively handle authentication for the search index

**Answer:** B
**Why:** Enrichment (via built-in or custom skills) is explicitly about ADDING VALUE during ingestion beyond raw text extraction — distinguishing "extraction" (getting raw content out) from "enrichment" (deriving additional useful signal from it).

---

**Q12.** A mixed batch contains native-digital contracts and scanned, handwritten intake forms. Should a single, uniform ingestion pipeline configuration be used for both?

A) Yes, always — uniformity simplifies operations with no downside
B) No — the flow should branch: native-digital contracts likely skip OCR (text is already machine-readable), while scanned handwritten forms require OCR (and likely handle lower-confidence extraction due to handwriting) — a single uniform pipeline would underserve one of the two document types
C) Handwritten forms cannot be processed by any current Azure AI capability
D) Native-digital documents should always be converted to scanned images first for consistency

**Answer:** B
**Why:** This tests applying the OCR-necessity distinction (Q8) to a mixed-batch scenario — recognizing where a pipeline must branch by document type rather than forcing one configuration to handle fundamentally different content.

---

**Q13.** Why is Azure Content Understanding described as serving "double duty" across Domain 3 and Domain 5?

A) It is actually two unrelated services that happen to share a name
B) It's simultaneously a Domain 3 visual-understanding tool (extracting visual characteristics) AND the Domain 5 content-extraction stage for non-text modalities feeding a RAG pipeline — the same underlying capability serves both tested skill areas
C) Domain 3 and Domain 5 are actually the same domain under different names
D) Content Understanding is exclusively a Domain 5 capability with no Domain 3 relevance

**Answer:** B
**Why:** Recognizing that ONE platform capability can satisfy sub-skills listed under TWO different exam domains is itself a useful exam-reading skill — questions may reference Content Understanding under either domain's framing.

---

**Q14.** What specific risk does grounding (source-region metadata) mitigate in an information-extraction pipeline, distinct from confidence scores alone?

A) Grounding and confidence scores are functionally identical
B) Confidence scores tell you HOW LIKELY a value is correct; grounding tells you WHERE in the source content it came from, enabling a reviewer to quickly verify correctness by tracing back to the origin — they answer different questions
C) Grounding only applies to audio content
D) Grounding eliminates the need for any confidence scoring

**Answer:** B
**Why:** These are complementary, not redundant — confidence answers "how much to trust this," grounding answers "how do I verify this," and both together enable efficient straight-through processing with a fast manual-review fallback.

---

**Q15.** A RAG pipeline's index is fully populated and queries return zero errors, but users report answers are frequently about the wrong topic entirely. Which specific dimension should be investigated first?

A) Ingestion success/failure rate, since errors would already be visible
B) Relevance performance — a technically healthy pipeline (no errors, good uptime) can still have poor relevance due to chunking, embedding, or index-quality issues
C) The authentication configuration for the search connection
D) The model's temperature setting, since temperature is unrelated to retrieval

**Answer:** B
**Why:** This restates the Domain 1 monitoring distinction applied concretely here — operational health (errors, uptime) and relevance quality are separate, independently-monitored dimensions; one being fine doesn't imply the other is.

---

**Q16.** Why is Domain 5 described as "the pipeline foundation Domain 2's RAG pattern depends on," even though they're tested as separate skill areas?

A) They are not actually related in any way
B) Domain 2 covers RAG as a conceptual PATTERN (retrieve-then-generate, and why it beats fine-tuning); Domain 5 covers the actual PIPELINE (ingestion, extraction, indexing) that makes correct retrieval possible in the first place — without a solid Domain 5 pipeline, Domain 2's pattern has nothing correct to retrieve from
C) Domain 5 is only relevant to computer vision, not to RAG at all
D) Domain 2 fully replaces the need to study Domain 5 separately

**Answer:** B
**Why:** Recognizing this dependency relationship (pattern vs. pipeline) helps on scenario questions that blend both domains' concerns in one question — a common real-exam pattern where a single scenario touches multiple skill areas simultaneously.

---

## Self-check

Domain 5 questions frequently connect back to Domain 2 (RAG) and Domain 3 (Content Understanding) — if you found yourself uncertain which domain a question "belonged to," that's expected and fine; the real exam doesn't label questions by domain either. Focus on whether your REASONING was correct, not which file the question came from.

## Next File

`08-mixed-domain-mock-exam.md` — the final, weighted, mixed-order mock exam pulling from all seven prior files plus new questions, simulating real exam conditions.
