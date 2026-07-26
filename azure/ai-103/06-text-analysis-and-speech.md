# AI-103 Domain 4: Implement Text Analysis Solutions (10–15%)

> Folder: `azure/ai-103/`
> Prerequisite: `01-azure-ai-foundry-fundamentals.md`, `03-generative-ai-apps-with-foundry.md`
> Official sub-domains: language-model text analysis (entities, sentiment, translation, customization) and speech solutions (speech-to-text, text-to-speech, agent speech modality).

---

## Step 1: Why this domain is framed as "language-MODEL text analysis," not "call the Language service"

Older Azure AI exam material treated entity extraction, sentiment analysis, and summarization as calls to a dedicated Azure AI Language resource with purpose-built, narrow endpoints. AI-103 reframes this domain around **generative prompting through Foundry Tools** as the primary mechanism — meaning the SAME model-deployment-plus-prompt pattern from the generative-AI file is now the default tool for most text-analysis tasks, with purpose-built services (like Translator) used where they specifically outperform or are more efficient than a general LLM call.

**Why this shift matters as an exam mindset, not just a fact:** a purpose-built, narrow model trained specifically for one task (e.g., a classic sentiment classifier) is typically cheaper and faster per call than invoking a large general-purpose LLM for the same task — but a general LLM is more flexible for tasks needing custom, ad-hoc extraction shapes (e.g., "extract these five specific business-defined fields from a support ticket") that a narrow prebuilt service wasn't designed for. **The recurring judgment being tested: is this a standard, well-defined NLP task (→ consider a purpose-built Foundry Tool) or a custom, business-specific extraction/analysis shape (→ generative prompting is the more flexible fit)?**

---

## Step 2: Applying Language Model Text Analysis

### Extracting entities, topics, summaries, and structured JSON via generative prompting

The core pattern: a prompt instructs the model to return output in a SPECIFIC, predictable structure (commonly JSON matching a schema you define), rather than free-form prose — this is what makes an LLM's output consumable by downstream application code reliably.

```python
response = client.responses.create(
    model="gpt-4o-mini-deployment",
    input=[
        {"role": "system", "content": (
            "Extract the following fields from the support ticket as JSON: "
            "customer_sentiment (positive/neutral/negative), "
            "product_area (string), "
            "urgency (low/medium/high). "
            "Return ONLY valid JSON matching this schema, no other text."
        )},
        {"role": "user", "content": ticket_text},
    ],
    response_format={"type": "json_object"},  # structural constraint, not just an instruction
)
```

**Why `response_format` (a structural output constraint) matters MORE than just instructing "return JSON" in the prompt text alone:** a plain text instruction can still be ignored or malformed by the model (extra commentary before/after the JSON, minor syntax errors) — a structural constraint enforced by the platform is a stronger, more reliable guarantee than instruction-following alone. **Recognize this as the answer to "how do you reliably get machine-parseable output from a generative model," a frequently tested reliability concern**, distinct from simply writing a clearer prompt.

### Configuring detection of sentiment, tone, safety issues, sensitive content

- **Sentiment/tone** — via generative prompting (as above) or a purpose-built classifier, depending on the volume/cost/customization trade-off discussed in Step 1.
- **Safety issues and sensitive content detection** — this OVERLAPS with, but is distinct in PURPOSE from, the content-safety/guardrail material in Domain 1: here, detection is often a BUSINESS-LOGIC concern (e.g., flag a customer message that indicates a safety complaint requiring escalation) rather than a platform-safety concern (blocking harmful model output) — recognize the difference: Domain 1's content filters protect the PLATFORM/OUTPUT from generating unsafe content; this text-analysis skill is about extracting a BUSINESS SIGNAL about sensitive content present in incoming text.

### Translation via Azure Translator (Foundry Tools) or LLM-powered translation flows

- **Azure Translator** — a purpose-built, dedicated translation service, generally the better fit for high-volume, straightforward text translation where speed/cost efficiency matters and no additional reasoning/context-adaptation is needed.
- **LLM-powered translation** — better suited when translation needs to be CONTEXT-AWARE or combined with other reasoning in the same step (e.g., "translate this AND adapt the tone for a formal business audience AND flag any culturally sensitive phrasing") — a plain translation service can't do the "adapt tone" or "flag sensitivity" parts, since those require reasoning beyond literal translation.
- **The exam's decision rule:** pure, high-volume, literal translation → Translator; translation bundled with additional reasoning/adaptation → LLM-powered flow.

### Customizing language model outputs for domain tasks

Domain-specific tasks (e.g., **compliance summarization** — summarizing a document specifically highlighting regulatory-relevant content; **domain extraction** — pulling out fields meaningful only within a specific industry vocabulary) are handled by CUSTOMIZING the generative prompt itself: providing domain context, few-shot examples of the desired output style, and explicit business-rule instructions in the system prompt — this is the text-analysis-domain instance of the general prompt-engineering discipline from the agents file, applied to a narrower, more repeatable task shape.

---

## Step 3: Implementing Speech Solutions

### Speech-to-text and text-to-speech for agentic interactions

- **Speech-to-text (STT)** — converts spoken audio input into text, which can then be fed into the same generative/agent pipeline as any other text input — this is the mechanism that lets an agent accept VOICE as an input modality without needing a fundamentally different processing pipeline; STT is simply a pre-processing step ahead of the normal text-handling flow.
- **Text-to-speech (TTS)** — converts a model/agent's generated text response back into spoken audio output — the corresponding post-processing step for voice OUTPUT.

**Why this matters architecturally, and is worth stating explicitly:** speech isn't a separate, parallel "speech agent" architecture — it's the SAME agent/generative pipeline from earlier files, with STT/TTS as ingress/egress adapters converting between audio and text at the edges. This is a direct instance of a principle you've seen throughout this course: handle a new input/output MODALITY by adapting at the boundary, not by rebuilding the core pipeline.

### Speech as an agent modality, including custom speech models

- **Custom speech models** — a base speech-recognition model fine-tuned/adapted for a SPECIFIC domain's vocabulary (e.g., medical terminology, a company's product names, industry jargon) or acoustic environment (e.g., noisy call-center audio) — appropriate when the standard/base speech model's accuracy is insufficient for the specific vocabulary or audio conditions a scenario describes. **Recognize a scenario naming domain-specific jargon with poor recognition accuracy as a signal for custom speech, not just "use a bigger/better base model."**
- **Voice/speaker considerations for TTS** (neural voices, matching a voice persona to a brand) are a secondary but real design concern — a scenario emphasizing brand consistency or a specific persona for a voice agent points toward custom/selected neural voice configuration, not a generic default voice.

### Multimodal reasoning from audio inputs

Distinct from a simple STT-then-text-pipeline flow: a genuinely MULTIMODAL model can reason over audio DIRECTLY (e.g., detecting tone of voice, emotional cues, or non-speech audio events like a distressed sound) — capabilities a plain "transcribe then process as text" pipeline would lose entirely, since transcription only captures WORDS, not how they were said. **Recognize a scenario needing to detect emotional tone, urgency conveyed through voice, or non-verbal audio cues as requiring true multimodal audio reasoning, not just STT-to-text.**

### Translating speech into other languages using language models and Foundry Tools

Combines STT + translation (either Translator or LLM-powered, per the trade-off above) + optionally TTS back into the target language — a full speech-to-speech translation pipeline is a composition of the individual capabilities covered in this file, not a separate, monolithic capability.

---

## Summary

- Default to generative prompting (with structural output constraints like `response_format`) for custom, business-specific text-analysis shapes; consider purpose-built Foundry Tools (like Translator) for high-volume, standard, literal tasks where cost/speed efficiency matters more than flexibility.
- A structural output constraint is a stronger reliability guarantee for machine-parseable output than prompt instructions alone — know this distinction for reliability-focused scenario questions.
- Business-signal sensitive-content detection (a text-analysis concern) is distinct in purpose from platform content-safety filtering (a Domain 1 concern), even though both involve "detecting sensitive content."
- Speech is handled as an ingress/egress adapter (STT/TTS) around the same core agent/generative pipeline, not a separate architecture — except when true multimodal audio reasoning (tone, emotion, non-speech cues) is required, which a text-only pipeline fundamentally cannot provide.
- Custom speech models are justified specifically by domain vocabulary or acoustic-environment accuracy gaps, not as a default upgrade.

## Interview/Exam-style Questions

**Basic:** Why is a structural output constraint (like `response_format`) more reliable than simply instructing a model to "return JSON" in the prompt text?
**Intermediate:** A support workflow needs to detect when a customer message indicates a safety complaint requiring escalation. Is this a Domain 1 content-safety concern or a Domain 4 text-analysis concern, and why does the distinction matter for how you'd implement it?
**Scenario:** A translation feature needs to translate AND adapt tone for a formal audience AND flag culturally sensitive phrasing, all in one step. Argue for LLM-powered translation over Azure Translator using the specific trade-off from this file.
**Scenario:** A voice agent needs to detect when a caller sounds distressed, not just transcribe their words. Which capability specifically enables this, and why would a standard STT-then-text pipeline miss it?
**Applied:** A call-center speech application has poor recognition accuracy on internal product codenames. Diagnose the likely fix and explain why simply switching to a larger general-purpose speech model might not resolve it as reliably.

## Next File

`07-information-extraction-and-rag-pipelines.md` — Domain 5: retrieval/grounding pipelines (ingestion, indexing, hybrid/vector search), and document extraction via Content Understanding — the domain that underpins RAG grounding referenced throughout Domains 1, 2, and 3.
