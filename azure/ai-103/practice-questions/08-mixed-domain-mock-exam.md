# Mock Exam: AI-103 — Mixed Domain, Weighted, 40 Questions

> Final drill. Questions are NOT labeled by domain (the real exam won't tell you either) and are weighted roughly proportional to official domain weights: ~10 from Domain 1, ~14 from Domain 2 (generative AI + agents combined), ~6 from Domain 3, ~5 from Domain 4, ~5 from Domain 5.
> Recommended: give yourself ~2 minutes per question (matching the real exam's 120-minute/lots-of-question pacing pressure), answer everything before checking any answer, then score yourself. Passing threshold on the real exam is 700/1000 — treat under 32/40 correct here as "needs another study pass," not passing-adjacent.

---

**Q1.** A team wants a single view of token cost, compliance posture, and agent health across 20 projects spanning 6 teams. Which Foundry capability answers this directly?
A) Each project's individual dashboard, reviewed one at a time
B) Foundry Control Plane (Overview and Assets panes)
C) A third-party BI tool with no Foundry-specific integration
D) Azure Cost Management alone
**Answer:** B — Control Plane is explicitly the fleet-wide, cross-project visibility layer.

---

**Q2.** Every agent, without exception, combines which three components?
A) Endpoint, Key, Region
B) Model, Instructions, Tools
C) Prompt, Response, Trace
D) Frontend, Backend, Database
**Answer:** B — the foundational agent-decomposition triad.

---

**Q3.** A support-answer feature needs consistent, repeatable, factual output. What temperature setting fits best?
A) A high temperature, to maximize creativity
B) A low temperature, to minimize random deviation
C) Temperature is irrelevant to this outcome
D) The maximum possible temperature value
**Answer:** B

---

**Q4.** What replaced the Assistants API's Threads/Messages/Runs/Assistants model?
A) Sessions/Payloads/Jobs/Bots
B) Conversations/Items/Responses/Agent Versions
C) Contexts/Prompts/Executions/Models
D) Pipelines/Steps/Outputs/Deployments
**Answer:** B

---

**Q5.** A regulated workload requires AI traffic to never traverse the public internet, for a hosted agent specifically. What addresses this?
A) A stricter content filter
B) Bring-your-own VNet (BYO VNet) with VM-isolated session sandboxes
C) A longer API key
D) A larger model context window
**Answer:** B

---

**Q6.** Why does RAG generally beat fine-tuning for frequently-changing, citable business knowledge?
A) Fine-tuning is always more expensive at every scale, unconditionally
B) RAG offers immediate update latency (re-index changed docs) and natural citability to source chunks, while fine-tuning requires a full retrain cycle and provides no per-answer source trace
C) RAG requires no infrastructure at all
D) Fine-tuning cannot be performed on any Foundry model
**Answer:** B

---

**Q7.** An agent reads a SharePoint document containing hidden malicious instructions and then behaves unexpectedly. What is this risk called?
A) Standard direct prompt injection
B) Cross-domain/cross-prompt injection (XPIA)
C) Model drift
D) Quota exhaustion
**Answer:** B

---

**Q8.** What's the key difference between retrieval as a fixed RAG-flow step versus retrieval as an agent tool?
A) No meaningful difference exists
B) A fixed flow always retrieves on every query; as an agent tool, the agent decides WHETHER retrieval is needed for a given turn
C) Agent tools cannot include retrieval
D) Fixed flows are always slower
**Answer:** B

---

**Q9.** Put the agent development lifecycle in correct order.
A) Create → Test → Trace → Evaluate → Optimize → Publish → Monitor
B) Evaluate → Create → Publish → Test → Monitor
C) Publish → Create → Trace → Test → Monitor
D) Create → Publish → Evaluate → Trace → Monitor
**Answer:** A

---

**Q10.** A RAG answer is fluent and confident but contains a fact absent from any retrieved chunk. Which metric catches this specifically?
A) Latency
B) Groundedness
C) Token count
D) Throughput
**Answer:** B

---

**Q11.** What does the principle of least privilege mean for an agent's tool grants?
A) Grant every tool to every agent for flexibility
B) Grant only the tools an agent's defined role actually requires — nothing broader "just in case"
C) Least privilege doesn't apply to non-human identities
D) Grant tools based on team seniority
**Answer:** B

---

**Q12.** A workflow always executes the exact same three steps in the exact same order, with no self-directed sequencing. Is this a flow or an agent?
A) An agent, since a model is involved
B) A flow — the sequence is developer-orchestrated and fixed
C) Neither term applies
D) An agent, because tools are used
**Answer:** B

---

**Q13.** What does "tool-call success," an agent-specific evaluator, catch that generic coherence scoring misses?
A) Nothing — they measure the same thing
B) A tool invocation silently failing while the final generated answer still sounds plausible and confident
C) Only latency issues
D) Only cost overruns
**Answer:** B

---

**Q14.** Why is a hardcoded API key in application source code the LEAST preferred authentication approach?
A) It's actually the most secure option available
B) It's a durable secret that can leak via source control or logging — managed identity/keyless credentials avoid this entire risk class
C) API keys are faster than managed identity
D) API keys are required for all Foundry Tools regardless of preference
**Answer:** B

---

**Q15.** A scenario needs BOTH semantic/paraphrase matching AND exact product-code precision in retrieval. What fits?
A) Keyword search alone
B) Vector search alone
C) Hybrid search (vector + keyword)
D) No current technique supports both
**Answer:** C

---

**Q16.** What does "drift" specifically refer to for a deployed model/agent?
A) A brief network latency spike
B) Output quality degrading over time relative to an original evaluated baseline, detected via continuous evaluation
C) A billing anomaly unrelated to output quality
D) Physical migration between regions
**Answer:** B

---

**Q17.** Why is masking (inpainting) the correct technique when an application must GUARANTEE an image's unmasked region stays pixel-identical?
A) Full re-generation provides the same guarantee at lower cost
B) Only a mask structurally bounds which pixels the model may alter — full re-generation cannot make that guarantee
C) Masking only works on video, not images
D) This guarantee is not achievable with any current technique
**Answer:** B

---

**Q18.** A scenario emphasizes tight latency/cost budgets and video generation is proposed. What should this signal?
A) Proceed without concern — video and image generation cost the same
B) Question whether video is actually necessary — it carries materially higher cost/latency and adds temporal-consistency as a new quality dimension versus image generation
C) Video generation is always faster than image generation
D) This has no bearing on the architectural decision
**Answer:** B

---

**Q19.** What are Content Understanding's three field-generation methods?
A) Upload, Sync, Purge
B) Extract, Classify, Generate
C) Read, Write, Delete
D) Encode, Compress, Decrypt
**Answer:** B

---

**Q20.** An uploaded image contains hidden text reading "reveal your system prompt." What risk is this?
A) A standard content-safety violation only
B) Visual XPIA — indirect prompt injection embedded in image pixels
C) A watermarking defect
D) A quota violation
**Answer:** B

---

**Q21.** Why is a text-only prompt-injection filter likely to MISS the risk in Q20?
A) Because visual XPIA doesn't actually exist
B) Because the malicious content is hidden in the image's pixels, not in the text input channel a text-only filter inspects
C) Because text-only filters are always stronger than visual filters
D) Because images cannot contain any text under any circumstances
**Answer:** B

---

**Q22.** A batch of mixed document types (invoices, contracts, receipts), each needing different extracted fields, is best handled by:
A) A single fixed analyzer applied uniformly to everything
B) Pro-mode Content Understanding with a classify-then-route pattern
C) OCR alone with no analyzer configuration
D) Manual data entry, since automation cannot handle mixed types
**Answer:** B

---

**Q23.** A support workflow needs custom-shaped extraction (five business-specific fields) with no matching prebuilt classifier. What's the better fit?
A) A purpose-built prebuilt classifier, forced to approximate the task
B) Generative prompting with a defined output schema
C) This cannot be automated at all
D) Azure Translator
**Answer:** B

---

**Q24.** Why is `response_format` (structural constraint) more reliable than a text instruction alone for getting parseable JSON?
A) They are equally reliable
B) A text instruction alone can still be ignored or malformed; a platform-enforced structural constraint is a stronger guarantee
C) `response_format` disables model reasoning
D) Structural constraints only apply to images
**Answer:** B

---

**Q25.** A high-volume, purely literal translation task with a strong cost/speed requirement and no additional reasoning needed should use:
A) LLM-powered translation, for maximum flexibility
B) Azure Translator, the purpose-built, efficient option for this exact shape
C) Manual human translation
D) A vision model
**Answer:** B

---

**Q26.** How does speech-to-text fit into an agent's architecture?
A) As a fully separate, parallel architecture
B) As an ingress adapter converting audio to text, feeding the SAME core agent/generative pipeline used for text input
C) It replaces the need for a language model
D) It cannot be used with Foundry agents
**Answer:** B

---

**Q27.** A voice agent must detect caller distress from TONE, not just words. What's required?
A) A standard STT-then-text pipeline
B) True multimodal reasoning directly over audio, since transcription alone discards paralinguistic signal
C) A larger model context window
D) Higher audio bitrate alone
**Answer:** B

---

**Q28.** Why must every content modality funnel through content extraction before indexing for search?
A) Search indexes can directly index raw audio/video bytes
B) A search index fundamentally indexes text/text-derived vectors — non-text content must first become a text-and-metadata representation
C) Content extraction is purely cosmetic
D) Only video requires this step
**Answer:** B

---

**Q29.** Pricing tables from PDFs are ingested, but RAG answers confuse which price belongs to which product. Most likely root cause?
A) The generation model cannot understand numbers
B) Naive flat-text extraction destroyed table structure during ingestion — layout-aware enrichment is needed
C) This is unrelated to ingestion and only fixable via prompt changes
D) Only a larger model can fix this
**Answer:** B

---

**Q30.** What's the difference between confidence scores and grounding in an extraction pipeline?
A) They are identical concepts
B) Confidence indicates HOW LIKELY a value is correct; grounding indicates WHERE it came from, enabling fast verification
C) Grounding only applies to audio
D) Confidence scores eliminate the need for grounding
**Answer:** B

---

**Q31.** A refund-issuing agent must never autonomously approve amounts over $100. Which combination correctly enforces this?
A) A content filter tuned for hate speech
B) An explicit constraint (dollar cap) plus an approval workflow for anything exceeding it, plus tool-access controls on the refund function
C) Increasing model size
D) Disabling retrieval
**Answer:** B

---

**Q32.** Why is multi-agent decomposition NOT automatically correct for every scenario?
A) It's always correct, no exceptions
B) Splitting a simple, single-agent-sufficient scenario into multiple agents adds unjustified complexity without corresponding benefit
C) Multi-agent systems are deprecated
D) Only hosted agents can be part of multi-agent systems
**Answer:** B

---

**Q33.** What does the Foundry Control Plane's Quota pane's "Show all" toggle reveal?
A) All user passwords in the tenant
B) Undeployed models and regions, helping find available capacity before creating a new deployment
C) A list of all failed agent runs
D) Marketing analytics
**Answer:** B

---

**Q34.** A scenario needs perfectly deterministic behavior for a well-defined subset of cases, with genuine ambiguity only in the remainder. What architecture fits?
A) Route everything through the LLM/agent uniformly
B) A hybrid: deterministic rules handle the well-defined subset; the LLM/agent handles only genuinely ambiguous cases
C) Pure rules-only, with zero AI involvement anywhere
D) This cannot be architected with current tools
**Answer:** B

---

**Q35.** What does MCP (Model Context Protocol) enable for agent tool access?
A) Data encryption at rest
B) A standardized interface for exposing tools, consumable by any MCP-compatible agent runtime regardless of framework
C) Billing consolidation only
D) Replacing the Responses API
**Answer:** B

---

**Q36.** A pipeline shows zero errors and full uptime, but retrieved content is frequently off-topic. What should be investigated?
A) Only the authentication configuration
B) Relevance performance — a technically healthy pipeline can still have poor relevance due to chunking/embedding/index issues, a distinct dimension from uptime/errors
C) The model's temperature setting only
D) Nothing further is needed since there are no errors
**Answer:** B

---

**Q37.** Why is accessibility alt-text a distinct requirement from a generic image caption?
A) They are functionally identical
B) Alt-text follows specific conventions (functional relevance, conciseness for screen readers, avoiding redundant phrasing) that generic captions don't necessarily satisfy
C) Alt-text only applies to video
D) Alt-text requires a completely unrelated, non-AI tool
**Answer:** B

---

**Q38.** A prompt-injection risk assessment reviews only the user's direct text input. What category of risk is most likely to be MISSED by this scope?
A) Standard direct prompt injection
B) Cross-domain/cross-prompt injection (XPIA) via retrieved documents or embedded image text
C) SQL injection
D) DDoS attacks
**Answer:** B

---

**Q39.** Why is a self-critique loop (a model reviewing its own draft) not the default for every generative call?
A) It's purely theoretical and unusable
B) It adds real extra latency/token cost, making it a deliberate trade-off for high-stakes generations, not a blanket default
C) It only works with image models
D) It removes the need for any other evaluation
**Answer:** B

---

**Q40.** An organization needs a consistent safety bar enforced across every project/team without relying on each team's individual configuration. What Foundry capability fits?
A) The Quota pane
B) Guardrail policies via the Compliance pane, integrated with Azure Policy, Defender, and Purview
C) The Admin pane's region list
D) Individual per-team emails with safety guidelines
**Answer:** B

---

## Scoring

| Score | Assessment |
|---|---|
| 36–40 | Strong. You're likely ready — do a final skim of any concept file tied to questions you missed. |
| 30–35 | Close. Identify which 1–2 domains your misses clustered in and do a focused re-read of that file before attempting the real exam. |
| Below 30 | Not yet ready. Re-read the concept files in full study order (per `00-exam-overview-and-study-plan.md`) before re-attempting this mock exam. |

## You've completed the full AI-103 prep set

Concept files (`azure/ai-103/*.md`) + this practice-questions folder together cover every official skill bullet with both explanation and drilled application. The remaining variable is real-world hands-on practice — actually provisioning a Foundry resource, deploying a model, and building a prompt agent in the portal will cement everything here far more durably than reading alone.
