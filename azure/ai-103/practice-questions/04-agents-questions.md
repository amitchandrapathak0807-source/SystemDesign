# Question Bank 4: Building AI Agents (Domain 2, Part 2) — Highest Priority

> Companion to `azure/ai-103/04-building-ai-agents.md`. 22 questions. This is the single most exam-weight-dense question file in this bank — drill it hardest.

---

**Q1.** What three components does EVERY agent combine, without exception?

A) Database, API, and User Interface
B) Model, Instructions, and Tools
C) Frontend, Backend, and Cache
D) Prompt, Temperature, and Token Limit

**Answer:** B
**Why:** This triad (reasoning capability, defined goals/behavior, and capability to access data/take action) is the foundational, exam-anchoring definition — nearly every agent-design question can be decomposed by asking which of these three a requirement actually changes.

---

**Q2.** A system "runs on a schedule with no user present, triggered by an incoming event, and takes action on an organization's behalf." Is this a chatbot or an agent?

A) A chatbot, because it still uses a language model
B) An agent — specifically because it can act autonomously without any chat interface, triggered by system events
C) Neither — this describes a traditional cron job with no AI involvement
D) This scenario is not supported by any current AI architecture

**Answer:** B
**Why:** The exam explicitly distinguishes agents from chatbots by their ability to act autonomously, sometimes with no chat interface at all — this is precisely the tested distinction, and "no user present, triggered by an event" is the textbook signal for it.

---

**Q3.** Why does the QUALITY of a custom tool's schema/description matter to an agent's behavior?

A) It has no effect — the model always selects the correct tool regardless of description
B) The model decides WHETHER and WHEN to call a tool largely based on how well the tool's description matches the current need; a vague description causes missed or wrong tool calls
C) Tool descriptions only affect billing, not behavior
D) Tool schemas are purely cosmetic metadata for the portal UI

**Answer:** B
**Why:** This is directly analogous to writing a clear API contract for a human developer — ambiguous documentation leads to misuse, and the same is true when the "consumer" of the description is a model deciding whether to invoke the tool.

---

**Q4.** A tool schema's description explicitly states "use this ONLY for looking up an existing order's status, not for placing new orders." What technique does this represent?

A) An irrelevant comment with no functional effect
B) Negative guidance — a real, testable technique for narrowing an agent's tool-selection behavior, especially when multiple similarly-named tools exist
C) A required legal disclaimer
D) A deprecated pattern no longer supported

**Answer:** B
**Why:** Explicitly stating when NOT to use a tool is a genuine, functional prompt/schema-engineering technique for reducing tool-selection ambiguity, not boilerplate.

---

**Q5.** Which agent type requires NO runtime code and NO compute management from the developer?

A) Hosted agent
B) Prompt agent
C) Both require equal amounts of code and compute management
D) Neither — all agents require custom containers

**Answer:** B
**Why:** Prompt agents are fully managed — defined via configuration (instructions, model, tools) through the portal, SDK, or REST, with Foundry handling all runtime and compute.

---

**Q6.** A team needs custom multi-agent orchestration logic and wants to call into their existing proprietary internal library. Which agent type fits?

A) Prompt agent, because it's simpler
B) Hosted agent, because it supports custom orchestration logic and calling into your own code
C) Neither type supports custom code
D) This requires abandoning Foundry entirely

**Answer:** B
**Why:** Custom orchestration logic and calling into existing/proprietary code are explicitly named as Hosted agent strengths — a Prompt agent's declarative configuration model cannot express this.

---

**Q7.** A team wants to add Foundry model and tool access to an EXISTING application without migrating that application's code into Foundry. What's the correct, documented pattern?

A) This is not possible — all code must be rewritten as a Hosted agent first
B) Call the Responses API directly from the existing process; this is explicitly additive, and the same code can later be packaged as a Hosted agent without a rewrite if a managed endpoint becomes desirable
C) Only Prompt agents can access Foundry Tools
D) Rebuild the application entirely using LangGraph before any integration is possible

**Answer:** B
**Why:** This is explicitly documented as an additive integration pattern, not a forced migration — a key, frequently-missed nuance, since many assume Foundry agent capability requires full migration into the platform.

---

**Q8.** What is the key architectural difference between "retrieval as a fixed step in a RAG flow" and "retrieval as an agent tool"?

A) There is no meaningful difference between the two
B) In a fixed RAG flow, retrieval always executes on every query; as an agent tool, the agent DECIDES whether a given turn actually requires retrieval, based on its own judgment
C) Agent tools can never include retrieval capability
D) Fixed RAG flows are always faster in every scenario

**Answer:** B
**Why:** This is the precise, testable distinction between the previous file's RAG pattern (always retrieves) and this file's agent pattern (conditionally retrieves) — a common point of confusion worth memorizing exactly.

---

**Q9.** What is MCP (Model Context Protocol) primarily used for in the Foundry agent ecosystem?

A) Encrypting data at rest
B) A standardized protocol for exposing a set of tools/capabilities behind one consistent interface, consumable by any MCP-compatible agent runtime regardless of framework
C) Monitoring token usage exclusively
D) Replacing the Responses API entirely

**Answer:** B
**Why:** MCP's purpose is standardized, framework-agnostic tool exposure — the same "depend on a shared, stable interface" principle applied specifically to how agents discover and call tools.

---

**Q10.** An organization wants to define a curated set of tools ONCE and expose them consistently to MANY different agents built on different frameworks, with explicit version control over when tool changes take effect. Which Foundry capability directly fits?

A) Foundry Control Plane's Quota pane
B) Toolbox — a centrally-managed, versioned, MCP-compatible tool set consumable by any MCP-compatible runtime
C) A separate Azure Function per agent, duplicated for each
D) Manually copy-pasting tool configuration into each agent

**Answer:** B
**Why:** Toolbox is explicitly designed for centralized, versioned tool management shared across many agents — directly avoiding the duplicated-configuration problem in options (C) and (D).

---

**Q11.** A complex workflow has three genuinely distinct expertise domains (intake classification, billing, technical support), each needing independent iteration and different tool-access grants. What design is justified here?

A) One large agent with an enormous instruction set and every tool granted, for simplicity
B) Multiple narrowly-scoped agents (e.g., an orchestrator plus specialized sub-agents), each an expert in one sub-task with its own tool grants
C) This scenario cannot be handled by any agent architecture
D) A single agent with temperature set to zero

**Answer:** B
**Why:** Genuine sub-task specialization, independent iteration needs, and differentiated access control are exactly the justification for multi-agent decomposition — mirroring the "separate by responsibility" discipline from general system design, applied to agents.

---

**Q12.** Why is multi-agent decomposition NOT automatically the right choice for every scenario?

A) It is always the right choice, with no exceptions
B) Splitting a simple scenario that a single well-scoped agent could handle into multiple agents adds unjustified complexity without a corresponding benefit — the same "don't add complexity the problem doesn't yet justify" discipline applies
C) Multi-agent systems are deprecated in current Foundry versions
D) Only Hosted agents can participate in multi-agent systems

**Answer:** B
**Why:** The tested judgment is recognizing WHEN complexity is justified (genuine specialization needs) versus when it's over-engineering a simple problem — not treating multi-agent as a default best practice regardless of scenario.

---

**Q13.** An agent can autonomously answer product questions but must never autonomously issue a refund over $100. Which mechanisms, taken together, correctly implement this?

A) A content filter tuned for violent content
B) A semi-autonomous oversight mode with an explicit constraint (refund cap) and an approval workflow for anything exceeding it, combined with tool-access controls limiting which refund-issuing function the agent can call unsupervised
C) Increasing the model size to improve judgment
D) Disabling all tools for the agent entirely

**Answer:** B
**Why:** This combines the specific named governance mechanisms (oversight mode, constraints, approval workflow, tool-access control) precisely — a content filter or larger model doesn't enforce a business-logic dollar threshold at all.

---

**Q14.** Why are safeguards like constraints and tool-access controls treated as a BUILD-time skill in Domain 2, even though monitoring for their absence is a Domain 1 skill?

A) They are actually unrelated concerns tested independently with no connection
B) The exam expects safeguards to be DESIGNED INTO an agent's instructions/tool grants/constraints from the start, not merely detected as missing after deployment via monitoring — build-time design and monitor-time verification are two angles on the same underlying concern
C) Domain 1 and Domain 2 never overlap in tested content
D) Only Hosted agents need build-time safeguards; Prompt agents are automatically safe

**Answer:** B
**Why:** A strong exam answer to a governance scenario typically references BOTH angles — proactive design (Domain 2) and after-the-fact monitoring/verification (Domain 1) — recognizing they reinforce, not duplicate, each other.

---

**Q15.** Put the agent development lifecycle stages in the correct documented order: Evaluate, Create, Publish, Test, Trace, Monitor, Optimize.

A) Create → Test → Trace → Evaluate → Optimize → Publish → Monitor
B) Publish → Create → Test → Monitor → Trace → Evaluate → Optimize
C) Create → Publish → Test → Trace → Monitor → Evaluate → Optimize
D) Evaluate → Create → Optimize → Test → Trace → Publish → Monitor

**Answer:** A
**Why:** This is the documented, exact lifecycle order — note specifically that Evaluate comes BEFORE Publish (quality must be measured before promotion to production), and Trace comes before Evaluate (you inspect individual run behavior before scoring it in aggregate).

---

**Q16.** A tool call inside an agent's run silently fails, but the final generated answer still sounds plausible and confident to the end user. Which agent-specific evaluation metric is designed to catch this?

A) Coherence
B) Tool-call success — distinct from whether the final answer merely SOUNDS correct
C) Latency
D) Token analytics

**Answer:** B
**Why:** Tool-call success specifically measures whether invocations actually succeeded and returned usable results — a model can still produce fluent, plausible text even when the underlying tool call it relied on failed, which generic coherence scoring won't catch.

---

**Q17.** What does "task adherence" measure, as an agent-specific evaluation dimension?

A) How quickly the agent responds
B) Whether the agent actually stayed focused on and accomplished its DEFINED goal, rather than drifting off-task
C) The total dollar cost of a given agent run
D) Whether the agent's output is grammatically correct

**Answer:** B
**Why:** Task adherence is specifically about goal-focus and completion, distinct from response speed (latency), cost (token analytics), or surface-level language quality (coherence).

---

**Q18.** What is "cluster analysis," as surfaced in the Foundry Control Plane's Assets pane, used for?

A) Grouping Azure regions by network latency
B) Automatically grouping SIMILAR failures together across many agent runs, to find a systemic root cause instead of manually reviewing failed runs one at a time
C) Clustering users by subscription tier for billing purposes
D) Organizing model deployments alphabetically

**Answer:** B
**Why:** Cluster analysis's documented purpose is systemic root-cause discovery across many failures — directly answering "how do I find a pattern across hundreds of failed runs without reviewing each individually."

---

**Q19.** Why might a self-critique loop (a model reviewing and critiquing its own draft output before finalizing) NOT be the default choice for every generative call?

A) Self-critique loops are purely theoretical and not actually implementable
B) They add real extra latency and token cost per response, making them a deliberate trade-off reserved for high-stakes generations where correctness justifies the overhead, not a blanket default
C) They are only compatible with image-generation models
D) They eliminate the need for any other evaluation entirely

**Answer:** B
**Why:** The cost/benefit trade-off (extra latency and spend, in exchange for higher accuracy on complex outputs) is exactly why this is a deliberate, scenario-dependent choice, not a universal default.

---

**Q20.** What specifically do "token analytics" and "latency breakdowns" enable, as observability capabilities?

A) They are purely cosmetic dashboard features with no operational use
B) They let engineers optimize cost and speed with EVIDENCE — identifying which specific tool calls or conversation patterns drive spend, and which specific step in a multi-step run is the actual bottleneck — rather than guessing
C) They are required only for compliance audits, never for performance work
D) They replace the need for tracing entirely

**Answer:** B
**Why:** These are evidence-generating tools for optimization specifically — the point is replacing guesswork about where cost/latency comes from with concrete, per-step data.

---

**Q21.** A workflow needs to handle 95% of cases with fast, perfectly predictable, cheap deterministic logic, escalating only genuinely ambiguous cases to an LLM-backed agent. What architecture does this describe?

A) A pure agent-only architecture, since agents can theoretically handle everything
B) A hybrid rules-engine-plus-LLM/agent orchestration, reserving the model for cases that genuinely need language-heavy ambiguous reasoning
C) This is not achievable with current Foundry capabilities
D) A pure rules-engine architecture with no AI component at all, since 95% doesn't need AI

**Answer:** B
**Why:** This is a legitimate, often-correct architectural pattern explicitly named in the material — recognize cost-sensitivity and determinism requirements for a well-defined subset as the signal favoring this hybrid design over routing everything through the model.

---

**Q22.** What protocol does current Foundry documentation name specifically for direct AGENT-TO-AGENT communication, as distinct from an application merely orchestrating multiple separate agent calls itself?

A) HTTP/2
B) The A2A protocol (in preview)
C) OAuth 2.0
D) SMTP

**Answer:** B
**Why:** A2A is explicitly named as a distinct, dedicated protocol for direct agent-to-agent interaction — recognize it as a specific term worth knowing by name, separate from generic application-level orchestration of multiple agent calls.

---

## Self-check

This file matches the single highest-weighted, most exam-novel content in AI-103. If your score here is under 85%, this is where additional study time delivers the most exam-point return — re-read `04-building-ai-agents.md` in full, focusing especially on the agent-triad decomposition technique (Q1) as your anchor for reasoning through any agent scenario you haven't seen before.

## Next File

`05-computer-vision-questions.md` — Domain 3.
