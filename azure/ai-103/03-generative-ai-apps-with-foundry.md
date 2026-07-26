# AI-103 Domain 2, Part 1: Building Generative AI Applications with Foundry

> Folder: `azure/ai-103/`
> Prerequisite: `01-azure-ai-foundry-fundamentals.md`
> This is half of Domain 2 (Implement generative AI and agentic solutions, 30–35% total — the largest domain in the exam). This file covers "Build generative applications by using Foundry." Agents specifically are `04-building-ai-agents.md`.

---

## Step 1: What "generative application" means here, precisely

Before agents, before tools — the foundational unit is: **an application that sends a prompt to a deployed model and does something useful with the response.** Everything in this file builds on that one primitive. The exam tests whether you understand the layers that turn "call a model" into a production-grade application: grounding the model in real data (RAG), evaluating whether outputs are actually good, and wiring it all into a real app through the Foundry SDKs.

**Why this matters as a foundation for agents (next file):** an agent is this same primitive PLUS autonomy, tools, and multi-step reasoning. If RAG and evaluation aren't solid here, agent behavior will feel like unexplainable magic later, because agents lean on exactly these same mechanisms internally.

---

## Step 2: Deploying and Consuming Models — LLMs, Small Models, Code Models, Multimodal Models

Recall from the fundamentals file: models are deployed from the Foundry Models catalog into a project, addressed by deployment name via the Responses API. The exam-relevant skill here is **matching model category to task**, covered in the Domain 1 file — this section is about the mechanics of actually calling one.

```python
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential

project = AIProjectClient(
    endpoint="https://<foundry-resource>.services.ai.azure.com/api/projects/<project>",
    credential=DefaultAzureCredential(),
)
client = project.get_openai_client()

response = client.responses.create(
    model="gpt-4o-mini-deployment",   # deployment name, chosen deliberately for cost/latency fit
    input=[
        {"role": "system", "content": "You are a concise support assistant."},
        {"role": "user", "content": "How do I reset my password?"},
    ],
    temperature=0.2,   # low temperature: this is a factual-support task, not creative writing
)
print(response.output_text)
```

**Why `temperature=0.2` here specifically, and why this is an exam-relevant parameter, not just an SDK detail:** temperature controls output randomness/creativity. Factual, deterministic-leaning tasks (support answers, extraction, classification) should use LOW temperature (more consistent, less creative deviation); open-ended creative tasks (brainstorming, marketing copy) warrant HIGHER temperature. **A scenario question describing a task needing consistent, repeatable, factual answers, paired with an answer option showing a high temperature setting, is testing this exact judgment.**

**For multimodal models** (input includes images/audio alongside text), the call shape extends to accept multiple content types in a single input — covered in depth in `05-computer-vision-and-multimodal.md`, since that's where the exam weights multimodal specifically. **For code models**, the distinguishing factor is training/tuning toward code-completion and code-reasoning tasks specifically — choose them for code-generation agent scenarios over a general-purpose LLM when code quality/correctness is the primary output.

---

## Step 3: Retrieval-Augmented Generation (RAG) — the single most important pattern in this domain

### Why RAG exists — the problem it solves

A model's knowledge is frozen at training time and contains no private/proprietary organizational data. Asking it "what's our refund policy?" either produces a plausible-sounding but WRONG fabricated answer (a hallucination) or an honest "I don't know" — neither is useful for a real business application. **Fine-tuning** (retraining the model on your data) is one theoretical fix, but it's expensive, slow to update (any policy change requires retraining), and doesn't give per-answer traceability back to a source document. **RAG is the practical, dominant answer:** at query time, retrieve relevant snippets of YOUR actual data, and include them in the prompt sent to the model, instructing it to answer using ONLY that retrieved content.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Application
    participant Search as Azure AI Search (retrieval)
    participant Model as Foundry Model

    U->>App: "What's our refund policy for late orders?"
    App->>Search: query (hybrid: keyword + vector)
    Search-->>App: top-k relevant document chunks
    App->>Model: prompt = system instructions + retrieved chunks + user question
    Model-->>App: answer grounded in retrieved chunks
    App-->>U: answer (ideally with citations to source chunks)
```

**Why RAG beats fine-tuning for most business knowledge scenarios, stated as a direct trade-off (a common exam comparison):**

| | RAG | Fine-tuning |
|---|---|---|
| Update latency for new/changed info | Immediate — just update the index | Requires a full retraining cycle |
| Cost to keep current | Low (re-index changed documents) | High (retraining is expensive and slow) |
| Traceability/citability of answers | Natural — you know which chunks were retrieved | Poor — can't point to a specific source for a learned fact |
| Best suited for | Frequently-changing factual/proprietary knowledge | Teaching a model a persistent STYLE, format, or specialized skill/behavior that isn't really "facts" |

**The exam's recurring trap:** a scenario describing "our product catalog changes weekly and answers must cite source documents" with fine-tuning offered as an answer option — fine-tuning is wrong here specifically because of update latency and lack of citability, not because it's a bad technique in general.

### Implementing RAG in an application — the concrete mechanics

1. **Ingest and chunk** source documents (covered fully in `07-information-extraction-and-rag-pipelines.md`) — split large documents into retrievable-sized pieces, since retrieving one giant document defeats the purpose of precise grounding.
2. **Index** chunks into Azure AI Search (or another connected vector store) with both vector embeddings AND keyword-searchable text, enabling hybrid search (from the Domain 1 file).
3. **At query time:** embed the user's query, retrieve top-K most relevant chunks (hybrid search), and construct a prompt that includes those chunks plus explicit grounding instructions (e.g., "answer only using the provided context; if the answer isn't in the context, say you don't know").
4. **Generate** the response via the model deployment, ideally returning citations back to the specific retrieved chunks used.

**Why the explicit "answer only using the provided context" instruction matters, concretely:** without it, a model may blend retrieved context with its own trained-in (potentially outdated or simply wrong-for-your-business) knowledge, silently undermining the entire point of grounding — this single instruction is one of the highest-leverage, most commonly-tested prompt-engineering details in RAG design.

---

## Step 4: Workflows, Tool-Augmented Flows, and Multistep Reasoning Pipelines

Beyond a single retrieve-then-generate call, real applications often need **multiple steps** — e.g., "extract structured data from a document, THEN validate it against business rules, THEN generate a summary." Two patterns:

- **Sequential/chained calls** — the output of one model/tool call becomes the input to the next, orchestrated by application code (or, once you cross into full autonomy, by an agent — next file).
- **Tool-augmented flow** — a model call that can invoke a function/tool mid-generation (e.g., "look up this order's current status via an API call") and incorporate the tool's result into its final answer — this is the same function-calling mechanism agents use, but here used within a single, developer-orchestrated flow rather than full agent autonomy.

**The distinction that matters for the exam between "a tool-augmented generative flow" and "an agent" (previewed here, detailed next file):** a flow is orchestrated by YOUR application code, following a path YOU designed; an agent decides its OWN sequence of tool calls and reasoning steps to accomplish a goal, with more autonomy and less predetermined structure. Recognize scenario language: "the application always calls these three steps in this exact order" → flow/orchestration; "the system should figure out which tools it needs and in what order" → agent.

---

## Step 5: Evaluating Models and Apps

This is where "does my RAG app actually work" gets a real, measurable answer instead of a developer's gut feeling from manually testing a few prompts.

### Key evaluation dimensions (the actual named evaluators the exam expects you to recognize)

- **Groundedness** — is the generated answer actually supported by the retrieved context, or does it contain claims not present in any retrieved chunk (i.e., a fabrication)? This is THE core RAG-quality metric — a fluent, confident, wrong answer scores well on generic "quality" but poorly on groundedness specifically.
- **Relevance** — does the retrieved context (and the final answer) actually relate to what the user asked? Poor relevance usually points to a retrieval problem (bad chunking, poor embeddings, wrong index), not a generation problem — an important diagnostic distinction: groundedness failures point at the GENERATION step trusting ungrounded content; relevance failures point at the RETRIEVAL step surfacing the wrong content in the first place.
- **Fabrication/hallucination detection** — closely related to groundedness but specifically flags invented facts, entities, or citations that don't exist in any source.
- **Coherence and fluency** — is the output well-formed, readable language (a baseline quality check, less business-critical than groundedness/relevance but still measured).
- **Safety evaluations** — does output avoid unsafe/policy-violating content (ties directly to the content-filter and guardrail material in the Domain 1 file — evaluation and enforcement are complementary: evaluation MEASURES safety quality over time/regression testing, filters ENFORCE a safety bar on every live response).

**Why automated evaluation (run repeatedly, ideally in CI, against a test set) matters over ad-hoc manual testing:** manually trying a handful of prompts catches obvious breakage but not subtle regressions (e.g., a prompt change that improves 90% of cases but silently breaks a specific important edge case) — automated evaluation against a consistent test set, re-run on every change, is what makes "did this change actually improve things" an answerable, evidence-based question instead of a guess. This is the generative-AI-specific instance of the same "tests catch regressions a human reviewer will miss" principle from general software engineering.

---

## Step 6: Integrating Generative Workflows via Foundry SDKs and Connectors; Connecting an App to a Project

**The practical, testable mechanics:**
- **`azure-ai-projects` (Python SDK, 2.x)** is the unified client — one import, one authenticated client (`AIProjectClient`), scoped to one project endpoint, from which you obtain an OpenAI-compatible client for the Responses API. Recall from the fundamentals file: this REPLACES the older pattern of multiple separate SDK packages against multiple endpoints — if you see exam material or sample code importing `azure-ai-inference` AND `azure-ai-generative` AND a separate `AzureOpenAI()` client all at once for a new solution, treat that as the outdated pattern to recognize, not to emulate.
- **Connectors** — the mechanism (introduced in the fundamentals file as "connections") that lets application code reference an outside resource (a Search index, a database) by name through the project, rather than hardcoding endpoint URLs and credentials directly in application code — this is what keeps credentials out of source code AND makes swapping the underlying resource (e.g., moving to a different Search instance) a configuration change, not a code change.
- **Authentication** — `DefaultAzureCredential()` (managed identity in production, developer credentials locally) is the default, preferred pattern, consistent with the keyless-credential principle from Domain 1 — recognize any exam answer defaulting to a hardcoded API key in application code as the weaker, non-preferred option unless the scenario specifically constrains you to key-based auth (e.g., a client environment that can't use Entra).

---

## Summary

- A generative application is: model deployment + (usually) retrieval/grounding + evaluation — agents (next file) add autonomy and tool orchestration on top of this same foundation.
- Match model parameters (especially temperature) to task type: low for factual/consistent tasks, higher for creative/open-ended ones — this is a frequently tested, concrete judgment call.
- RAG beats fine-tuning for frequently-changing, citable, proprietary knowledge; fine-tuning is better suited to teaching persistent style/behavior, not fast-changing facts — know this trade-off table cold.
- The explicit "answer only from provided context" grounding instruction is a small prompt detail with outsized correctness impact — don't skip it when reasoning through RAG design questions.
- Distinguish a tool-augmented FLOW (developer-orchestrated, fixed sequence) from an AGENT (self-directed sequencing) — scenario language about "always these steps in this order" vs. "the system figures out what's needed" is the tell.
- Groundedness and relevance are different, diagnostically distinct evaluation metrics — a groundedness failure points at generation trusting bad content; a relevance failure points at retrieval surfacing the wrong content.
- `azure-ai-projects` + `DefaultAzureCredential()` + one project endpoint is the current, correct SDK/auth pattern — recognize and avoid the older multi-SDK, key-based pattern in scenario answers.

## Interview/Exam-style Questions

**Basic:** Why would a support-answer feature use a lower temperature setting than a marketing-copy generation feature?
**Intermediate:** A RAG system's retrieved chunks are clearly irrelevant to the user's question. Which evaluation metric points to this, and which pipeline stage (retrieval vs. generation) is actually at fault?
**Scenario:** Business policy documents change weekly and answers must be traceable to a specific source paragraph. Argue for RAG over fine-tuning using the specific trade-offs from this file, not just "RAG is more common."
**Applied:** Design the prompt-construction step of a RAG pipeline so that the model is structurally discouraged from blending in outside knowledge — name the specific instruction and explain the failure mode it prevents.
**Scenario:** A workflow "always summarizes, then extracts three fields, then validates against a fixed rule set, in that exact order every time." Is this a flow or an agent, and why?

## Next File

`04-building-ai-agents.md` — Domain 2, part 2: agent roles/goals/tool schemas, integrating retrieval and function-calling and memory, multi-agent orchestration, autonomy with safeguards, and agent-specific monitoring. The single highest-value file in this folder for exam weight.
