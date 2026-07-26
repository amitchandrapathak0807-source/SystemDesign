# Question Bank 3: Building Generative AI Applications (Domain 2, Part 1)

> Companion to `azure/ai-103/03-generative-ai-apps-with-foundry.md`. 18 questions.

---

**Q1.** A support-answer feature must give consistent, repeatable, factual responses. A marketing-copy feature needs varied, creative output. How should the `temperature` parameter differ between these two features?

A) Both should use the same high temperature for best quality
B) The support feature should use a LOW temperature; the marketing feature should use a HIGHER temperature
C) Temperature has no effect on output consistency
D) The support feature should use a HIGH temperature to maximize thoroughness

**Answer:** B
**Why:** Low temperature reduces randomness/creative deviation, favoring consistent factual output; higher temperature increases variation, favoring creative open-ended output. This is a directly, frequently tested parameter judgment.

---

**Q2.** A company's refund policy documents change weekly, and answers must be traceable to a specific source paragraph. Which approach is the better fit: RAG or fine-tuning?

A) Fine-tuning, because it produces more fluent answers
B) RAG, because it offers immediate update latency by re-indexing changed documents and naturally supports citability back to retrieved chunks
C) Neither approach can handle frequently-changing content
D) Fine-tuning, because it's cheaper to keep current

**Answer:** B
**Why:** RAG's core advantages over fine-tuning here are exactly update latency and citability — fine-tuning requires a full retraining cycle for every policy change and provides no natural mechanism to point to a specific source for a generated answer.

---

**Q3.** What is fine-tuning generally BETTER suited for, compared to RAG?

A) Frequently-changing factual knowledge
B) Teaching a model a persistent style, format, or specialized behavior that isn't really about fast-changing facts
C) Providing per-answer citations to source documents
D) Reducing update latency for new information

**Answer:** B
**Why:** This is the flip side of the RAG-vs-fine-tuning trade-off table — fine-tuning shines at durable behavioral/style adaptation, not at keeping pace with frequently changing facts (RAG's strength).

---

**Q4.** In a RAG pipeline, why is the explicit instruction "answer only using the provided context; if the answer isn't in the context, say you don't know" important?

A) It's optional boilerplate with no measurable effect
B) Without it, the model may blend retrieved context with its own trained-in (potentially outdated or wrong) knowledge, silently undermining the grounding the pipeline was built to provide
C) It only matters for multimodal models
D) It slows down response generation with no benefit

**Answer:** B
**Why:** This is one of the highest-leverage, most commonly tested prompt-engineering details in RAG design — omitting it allows silent knowledge-blending that defeats the entire purpose of retrieval-based grounding.

---

**Q5.** A workflow ALWAYS executes the same three steps in the same fixed order: summarize, extract three fields, validate against a fixed rule set. Is this best described as a "flow" or an "agent"?

A) An agent, because it involves a model
B) A flow — the sequence is developer-orchestrated and fixed, not self-directed by the model
C) Neither term applies to this scenario
D) An agent, because it uses tool-augmented reasoning

**Answer:** B
**Why:** The defining distinction is who decides the sequence: fixed, predetermined order (developer-designed) = flow; the system deciding its own sequence of steps/tools = agent. A fixed, always-identical sequence is the flow pattern, regardless of whether a model is involved in each step.

---

**Q6.** Which evaluation metric specifically catches a fluent, confident, but entirely fabricated RAG answer, as distinct from generic "quality" scoring?

A) Latency
B) Groundedness
C) Coherence
D) Token count

**Answer:** B
**Why:** Groundedness specifically measures whether an answer is supported by retrieved context — a fabricated answer can be perfectly coherent and fluent while still failing this specific check.

---

**Q7.** A RAG system's answers are grounded and accurate, but user feedback indicates the retrieved context is frequently off-topic relative to what was actually asked. Which pipeline stage is most likely at fault?

A) The generation/model step
B) The retrieval step (chunking, embeddings, or index quality)
C) The evaluation step itself
D) The authentication configuration

**Answer:** B
**Why:** Relevance failures diagnostically point to retrieval, not generation — the model is faithfully using what it was given; the problem is what was given to it in the first place.

---

**Q8.** Why is automated, repeated evaluation against a consistent test set preferred over ad-hoc manual testing of a handful of prompts?

A) Manual testing is always faster and equally reliable
B) Ad-hoc testing catches obvious breakage but misses subtle regressions — e.g., a change that improves 90% of cases while silently breaking an important edge case
C) Automated evaluation eliminates the need for any human review ever
D) Manual testing is more expensive in every scenario

**Answer:** B
**Why:** This mirrors the general software-engineering principle that automated regression tests catch subtle breakage a human spot-check will miss — applied here specifically to generative output quality across changes.

---

**Q9.** What does the current `azure-ai-projects` (2.x) + `OpenAI()` client pattern replace?

A) Nothing — it's an entirely new capability with no predecessor
B) The older pattern of multiple separate SDK packages (`azure-ai-inference`, `azure-ai-generative`, `azure-ai-ml`) each targeting different endpoints
C) Azure Functions
D) Azure DevOps pipelines

**Answer:** B
**Why:** This consolidation is a direct, documented platform evolution — recognize any sample code using several separate legacy SDK packages against multiple endpoints as the outdated pattern, not something to emulate in new solutions.

---

**Q10.** A "connector"/"connection" in a Foundry project primarily exists to:

A) Increase a model's context window size
B) Let application code reference an outside resource (e.g., a Search index) by name through the project, without hardcoding endpoint URLs and credentials in code
C) Automatically fine-tune a model on new data
D) Translate a REST API into a GraphQL API

**Answer:** B
**Why:** Connections keep credentials out of source code and make swapping the underlying resource a configuration change rather than a code change — directly reinforcing the fundamentals file's material.

---

**Q11.** Which of the following is the LEAST preferred authentication approach for a new generative AI application built on Foundry, all else being equal?

A) `DefaultAzureCredential()` using managed identity in production
B) A hardcoded API key embedded directly in application source code
C) Developer credentials for local development only
D) An Entra-backed service principal with scoped roles

**Answer:** B
**Why:** Hardcoded API keys are the weakest, non-preferred option specifically because of leak risk (source control exposure, logging) — recognize this as the wrong-answer pattern whenever offered alongside keyless/managed-identity alternatives.

---

**Q12.** A code-generation feature needs the highest possible code correctness and idiomatic style. Which model category is the best default starting point?

A) A general-purpose small language model
B) A code-specialized model
C) A pure image-generation model
D) Any model, since model choice doesn't affect code quality

**Answer:** B
**Why:** Code-specialized models are specifically trained/tuned toward code-completion and code-reasoning tasks — matching model specialization to task type is the recurring tested judgment throughout this domain.

---

**Q13.** In a tool-augmented generative flow (not yet a full agent), who determines which tools are called and in what order?

A) The model decides fully autonomously, identical to an agent
B) The application code / developer-designed orchestration determines the sequence; the model may still be invoked mid-flow to call a specific tool, but within a path the developer designed
C) Tools cannot be used at all outside of full agent architectures
D) A separate, unrelated service determines tool order

**Answer:** B
**Why:** This is the precise line between "flow" and "agent" — a flow can still involve tool calls, but the overall sequence/orchestration is developer-determined, not self-directed by the model's own reasoning.

---

**Q14.** Why is a low `temperature` setting alone NOT sufficient to guarantee reliably parseable, structured (e.g., JSON) output from a generative model?

A) Temperature and output structure are unrelated to reliability in every case — this statement is false in general
B) Even with low temperature, prompt instructions alone can still be ignored or produce minor formatting errors; a structural constraint enforced by the platform (like `response_format`) is a stronger guarantee
C) Low temperature always guarantees perfectly formatted JSON
D) Structured output is only possible with fine-tuned models

**Answer:** B
**Why:** Temperature affects randomness/creativity, not structural adherence — reliable machine-parseable output needs an explicit structural constraint, not just an instruction plus low temperature.

---

**Q15.** A scenario states: "the retrieved chunks are relevant and correct, but the model's final answer still includes a fact not present in any retrieved chunk." What's the most precise diagnosis?

A) A relevance failure in the retrieval stage
B) A groundedness/fabrication failure in the generation stage, likely due to the model blending in outside trained-in knowledge
C) A quota exhaustion error
D) A networking misconfiguration

**Answer:** B
**Why:** Relevant, correct retrieval combined with an ungrounded final answer isolates the fault to generation specifically — the model is adding content beyond what it was given, which is exactly the "explicit grounding instruction" failure mode.

---

**Q16.** Which of these is an accurate statement about multimodal model input in the Responses API pattern?

A) Multimodal input requires an entirely separate SDK and authentication mechanism from text-only calls
B) Multimodal input (e.g., image plus text) is submitted through the same Responses API call shape, using appropriate content-type entries within the input, not a fundamentally different pipeline
C) Multimodal models cannot be deployed through the Foundry Models catalog
D) Multimodal calls never support system instructions

**Answer:** B
**Why:** The architecture reuses the same call pattern with different content types included — not a fundamentally separate system, consistent with Foundry's unified API surface design.

---

**Q17.** Why would a scenario emphasizing "must work with perfectly deterministic behavior for a well-defined subset of cases" argue AGAINST routing every decision through a generative model?

A) Generative models are always slower than rules engines, which is the only relevant factor
B) A deterministic, well-defined subset of cases is better and more reliably handled by explicit business rules; the generative model/agent should be reserved for genuinely ambiguous cases needing language-heavy reasoning
C) Generative models cannot be used for deterministic tasks under any circumstances
D) This scenario has no correct architectural answer

**Answer:** B
**Why:** This is the hybrid rules-plus-LLM pattern — recognize "well-defined, deterministic subset" as a specific signal favoring rules for that subset, not blanket avoidance of generative models everywhere in the system.

---

**Q18.** A team wants to measure whether a recent prompt change improved answer quality, without relying on a developer's subjective impression from testing a few examples. What should they do?

A) Ship the change and wait for user complaints as the signal
B) Run automated evaluation (groundedness, relevance, and other relevant metrics) against a consistent test set, before and after the change, to get an evidence-based comparison
C) Ask a single reviewer to approve the change based on reading the prompt text alone
D) Skip evaluation since prompt changes are always safe

**Answer:** B
**Why:** This is the direct, evidence-based answer to "did this change actually help" — matching the file's core argument for automated evaluation over ad-hoc manual impressions or no evaluation at all.

---

## Self-check

Domain 2 (this file plus the next) is 30–35% of the whole exam — if your score here is under 80%, prioritize re-reading `03-generative-ai-apps-with-foundry.md` before moving on, since the agents file builds directly on these RAG/evaluation foundations.

## Next File

`04-agents-questions.md` — the highest-priority question file in this bank, matching the highest-weighted, most novel exam content.
