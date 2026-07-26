# AI-103 Domain 1: Plan and Manage an Azure AI Solution (25–30%)

> Folder: `azure/ai-103/`
> Prerequisite: `01-azure-ai-foundry-fundamentals.md`
> Official sub-domains covered here (verbatim from the Microsoft study guide): choosing Foundry services, setting up AI solutions in Foundry, managing/monitoring/securing AI systems, implementing responsible AI.

---

## Why this domain is studied with concrete platform knowledge already in hand

This domain is almost entirely about **judgment calls** (which service, which deployment option, which security control) rather than raw facts — and judgment calls are impossible to reason about correctly without already knowing what a project, a model deployment, and an agent actually are (from the fundamentals file). Every sub-skill below is a decision framework, not a vocabulary list.

---

## 1. Choosing the Appropriate Foundry Services

### Choosing a model for a task

Covered in depth in the fundamentals file's model catalog section — the core discipline is: **name the task's actual requirements (latency budget, reasoning complexity, modality, cost sensitivity) BEFORE naming a model.** A scenario question that describes a simple, high-volume, latency-sensitive task and offers "the largest available LLM" as an option is testing whether you'll over-provision capability you don't need.

### Choosing services for generative tasks, grounding, vector search, agent workflows, multimodal processing

| Need | Foundry component |
|---|---|
| Raw text/code generation, reasoning | A Foundry Model deployment (LLM/SLM), called via the Responses API |
| Grounding a model's answers in your own data | Retrieval pipeline (Azure AI Search or another connected vector store) + RAG pattern — full detail in `07-information-extraction-and-rag-pipelines.md` |
| Similarity/semantic search over embeddings | Vector search capability of Azure AI Search (or another vector database connection) |
| Multi-step autonomous behavior, tool use | Foundry Agent Service (prompt agent or hosted agent) |
| Image/video/audio understanding or generation | Multimodal model deployment + Azure Content Understanding — full detail in `05-computer-vision-and-multimodal.md` |

**The exam's real test here:** can you decompose a described business scenario into which of these five needs it actually has (often more than one simultaneously — e.g., "a support agent that answers questions from our product manuals" needs BOTH a generative model AND grounding/retrieval AND likely agent workflow for tool use).

### Choosing retrieval and indexing methods

- **Keyword search** — exact/fuzzy term matching, cheap, fails on paraphrased/semantic queries ("cancel my plan" won't match a document that says "terminate subscription" without keyword overlap).
- **Vector (semantic) search** — matches by embedding similarity, captures meaning/paraphrase, but can miss exact-term precision (e.g., a specific product SKU or error code) since it optimizes for semantic closeness, not lexical exactness.
- **Hybrid search** (keyword + vector, often with a re-ranking step) — combines both, generally the recommended default for RAG grounding because it captures both semantic intent and exact-term precision. **Exam pattern to recognize:** a scenario needing both "find conceptually related content" AND "must match exact product codes/IDs" is a hybrid-search scenario, not pure vector.

### Choosing memory, tool, and knowledge integration for agents

- **Memory** — lets an agent recall context across turns/sessions (short-term: current conversation; long-term: persisted facts about a user/task across sessions). A built-in Foundry Agent Service tool (in preview as of current docs) — choose it when an agent needs continuity beyond a single conversation, not for single-turn Q&A agents.
- **Tools** — function calling (custom functions), file search, code interpreter, web search, MCP (Model Context Protocol) servers for connecting external systems (e.g., Azure DevOps). Full detail in `04-building-ai-agents.md`.
- **Knowledge integration** — connecting a retrieval pipeline (Azure AI Search index, SharePoint, Fabric) so an agent can ground its answers, versus relying purely on the model's trained-in knowledge (which is fixed at training time and can't reflect your organization's private/current data).

---

## 2. Setting Up AI Solutions in Foundry

### Designing Azure infrastructure for AI apps and agents

Key infrastructure decisions the exam expects you to reason through:
- **Region selection** — not every model is available in every region; latency to end users and data-residency requirements both constrain region choice, and these two constraints can conflict (nearest region to users vs. required data-residency region) — a scenario testing this will describe a compliance requirement pinning data to a specific geography and ask you to reconcile it with a latency goal.
- **Networking topology** — public endpoint (simplest, least isolated) vs. private endpoint/VNet integration (isolates traffic within your network, required for many compliance postures) — detailed further under Security below.
- **Capacity planning** — provisioned throughput (reserved, predictable capacity, better for steady high-volume production workloads) vs. consumption-based/pay-as-you-go (better for variable or low-volume workloads) — this is a direct cost-vs-predictability trade-off, analogous to reserved vs. on-demand compute pricing elsewhere in Azure.

### Choosing deployment options

For **models**: standard (shared/regional capacity, pay-as-you-go) vs. provisioned throughput (dedicated, reserved capacity for predictable high-volume workloads with guaranteed latency).

For **agents**: **Prompt agent** (fully managed, zero infrastructure) vs. **Hosted agent** (your code, Foundry-managed container, needed for custom orchestration) — the decision rule from the fundamentals file applies directly here.

### Configuring model and agent deployments

Practical mechanics to know: a **deployment** binds a specific model version + a deployment name + a capacity allocation; application code targets the **deployment name**, not the model directly — this indirection is what lets you upgrade a model version, or swap models entirely, without changing application code (only the deployment's underlying model changes). Recognize this pattern whenever a question asks "how do you upgrade a model with minimal application impact."

### Integrating Foundry projects with CI/CD

Because prompt agents can be defined **code-first via SDK/REST** (not just interactively in the portal), agent definitions can live in source control and move through a normal CI/CD pipeline — define in code → code review → automated deployment to a project → automated evaluation gate before promotion. **Why this matters as a tested concept:** it's the direct answer to "how do you avoid untested/unreviewed agent behavior reaching production" — treating agent configuration as versioned code (not portal-only clicks) is what makes review and rollback possible, mirroring standard software CI/CD discipline applied to AI configuration specifically.

---

## 3. Managing, Monitoring, and Securing AI Systems

### Quotas, scaling, rate limits, cost footprints

- **Quota** — the maximum throughput (often measured in tokens-per-minute or requests-per-minute) allocated to a model deployment; the Foundry Control Plane's **Quota pane** shows consumption per deployment and lets you request increases or find available capacity ("Show all" toggle) before creating a new deployment in a region.
- **Rate limiting** — protects both your budget and the shared underlying service from being overwhelmed by a single workload; exceeding it returns throttling errors your application must handle (retry with backoff — same pattern as the general Concepts reference's resilience-patterns material).
- **Cost footprint tracking** — the Control Plane's **Overview** and **Assets** panes surface cost trends and per-asset token usage/cost across an entire fleet, not just one project — this is the tested answer whenever a scenario asks about organization-wide cost visibility rather than single-project cost.

### Monitoring model performance, drift, safety events, grounding quality

- **Performance monitoring** — latency, error rate, throughput per deployment (standard operational metrics, same discipline as the general Observability reference file).
- **Drift** — a model or agent's real-world output quality degrading over time relative to its original evaluated baseline (e.g., because the domain/data it's answering questions about has changed, or because a model version was silently updated upstream). Detected via **continuous evaluation** — repeatedly re-running evaluation metrics against production traffic/samples, not just once at initial deployment.
- **Safety events** — instances of unsafe/policy-violating output being generated or blocked; tracked via integrated content-safety signals surfaced in the Assets pane.
- **Grounding quality** — specifically for RAG/retrieval-backed agents, whether generated answers are actually supported by retrieved source content (a **groundedness** evaluator metric — full detail in the RAG file) — this is DIFFERENT from generic "quality," because an answer can be fluent and confident while being entirely unsupported by any retrieved document (a fabrication/hallucination), which groundedness scoring specifically catches.

### Monitoring data ingestion quality, search index health, relevance performance

Relevant when a solution depends on a retrieval pipeline (see `07-information-extraction-and-rag-pipelines.md` for the pipeline itself): you need to know whether documents are actually being ingested/indexed correctly (ingestion failures, stale content), whether the index itself is healthy (size, latency), and whether retrieved results are actually relevant to queries (relevance metrics, click-through-style signals where available) — a retrieval pipeline that "works" technically (returns results, no errors) can still be silently failing its actual job if relevance is poor, which is why relevance is monitored as a distinct concern from uptime/error rate.

### Configuring security

This is one of the most concretely testable areas — know these specific mechanisms by name:

- **Managed identity** — an Azure-managed Microsoft Entra identity automatically assigned to a resource (a Foundry project, or per-agent as noted in the fundamentals file), used to authenticate to OTHER Azure resources (Search, Storage, Key Vault) **without any credential ever being stored in code or config.** This is the preferred authentication mechanism throughout Foundry precisely because it eliminates an entire class of credential-leak risk.
- **Private networking** — deploying a Foundry project/resource so its endpoint is only reachable from within a specific Azure Virtual Network (via a private endpoint), not the public internet — required for many regulated/compliance scenarios (data must never transit a public endpoint). Recall from the fundamentals file: private networking is available for prompt agents; hosted agents support **bring-your-own VNet (BYO VNet)**, where each session runs in a VM-isolated sandbox connected to your VNet.
- **Keyless credentials** — the umbrella principle behind managed identity: prefer Entra-based identity over static API keys wherever possible, specifically because keys are a durable secret that can be copied, logged, or committed to source control by mistake, while an Entra token is short-lived and tied to a verifiable identity with an audit trail.
- **Role-based access control (RBAC)** — fine-grained permission assignment (who can create/invoke/manage agents, who can deploy models, who can view logs) enforced via Microsoft Entra and Azure RBAC roles, scoped at the Foundry resource, project, or even individual-agent level — the exam expects you to apply **least privilege** (from the general Security reference file) specifically to AI workloads: a workload's identity should only have the roles it strictly needs (e.g., a hosted agent that only reads from Search shouldn't have write access to it).

---

## 4. Implementing Responsible AI Across Generative AI and Agentic Systems

### Safety filters, guardrails, risk detection, content moderation

- **Content filters** — configurable, integrated filtering on both INPUT (prompts) and OUTPUT (generations) across categories like hate, violence, sexual content, self-harm — applied automatically to model deployments and agent responses.
- **Guardrail policies** — defined and enforced fleet-wide via the Control Plane's **Compliance** pane; these are POLICIES (versioned, assigned, auditable) rather than one-off configuration, meaning an organization can enforce a consistent safety bar across every project/agent rather than relying on each team configuring safety individually.
- **Risk detection specific to agentic/generative systems** (beyond generic content filtering) — **prompt injection** (a user's input tricks a model into ignoring its original instructions) and specifically **cross-domain/cross-prompt injection attacks (XPIA)** — where malicious instructions are hidden inside RETRIEVED or otherwise externally-sourced content (a document, a webpage, an image's embedded text) that an agent processes, not just in the direct user prompt. **This is a genuinely new risk category relative to older exams**, because agents that autonomously read external content (via RAG, web search, file tools) have a much larger injection attack surface than a simple chatbot that only ever sees direct user input — recognize XPIA specifically as "injection via a tool's retrieved content," distinct from ordinary prompt injection via direct user input.

### Responsible AI instrumentation: evaluators, safety evaluations, explanation tooling

- **Evaluators** — automated scoring mechanisms run against model/agent outputs, covering both quality dimensions (relevance, coherence, groundedness — detailed in the RAG file) and safety/risk dimensions (task adherence, intent resolution, tool-call success, sensitive-data leakage, jailbreak susceptibility).
- **AI Red Teaming Agent** — an automated tool that PROBES a deployed model/agent for vulnerabilities (adversarial prompts, jailbreak attempts) rather than waiting for a human red-team exercise or, worse, a real production incident — schedule it for ongoing automated vulnerability scanning, not just a one-time pre-launch check.
- **Explanation tooling** — mechanisms to understand WHY a model/agent produced a given output (relevant for both debugging and for regulated scenarios requiring explainability of automated decisions).

### Auditing: trace logging, provenance metadata, approval workflows

- **Trace logging** — end-to-end tracing of every model call, tool invocation, and decision an agent makes during a single run (built into Agent Service observability, viewable per-agent) — this is what makes root-cause debugging of a bad agent output possible ("which tool call, with what input, produced the ungrounded answer").
- **Provenance metadata** — tracking WHERE a piece of content/data used in generation or grounding originated from, important for both debugging and compliance (e.g., proving an answer was grounded in an approved internal document, not fabricated).
- **Approval workflows** — human-in-the-loop gates before an agent takes a consequential action (e.g., before sending an email, executing a financial transaction, or publishing content) — a governance control specifically for **agentic** systems, since agents (unlike a plain chatbot) can take real actions, not just generate text; this is the direct answer to "how do you prevent an autonomous agent from taking an unreviewed harmful action."

### Governing agent behavior: oversight modes, constraints, tool-access controls

- **Oversight modes** — ranging from fully autonomous (agent acts without per-action human confirmation) to semi-autonomous (agent proposes actions, a human approves before execution) to fully manual review — choosing the right mode is a risk-vs-efficiency trade-off tied directly to the consequence-severity of the agent's possible actions (a low-stakes FAQ agent can run fully autonomously; an agent that can issue refunds should not, without approval gating).
- **Constraints** — explicit limits on what an agent is allowed to do (e.g., a spending cap, a restricted set of callable functions, a maximum number of tool calls per run) — a direct mitigation against runaway or compromised agent behavior.
- **Tool-access controls** — restricting WHICH tools/connections/MCP servers a given agent can use, following least-privilege applied specifically to agent tool grants — an agent that only needs to search product documentation should not also have a connection granting it write access to a customer database, even if that connection exists elsewhere in the project.

---

## Summary

- This domain is a judgment-call domain — know the decision framework (task requirements → service/model choice), not just service names.
- Retrieval choice (keyword/vector/hybrid) should be driven by whether the scenario needs semantic matching, exact-term precision, or both.
- Deployment configuration (model deployment name as an indirection layer, standard vs. provisioned throughput, prompt vs. hosted agents) is what enables low-impact upgrades and cost/predictability trade-offs.
- The Control Plane (Quota, Assets, Compliance, Overview, Admin panes) is the tested answer for anything fleet-wide/cross-project — don't reach for single-project answers when a scenario is explicitly organization-wide.
- Security's core named mechanisms: managed identity, keyless credentials, private networking/VNet isolation, RBAC with least privilege — know all four by name and when each applies.
- Responsible AI for agentic systems introduces genuinely new risk categories vs. older exams: cross-domain prompt injection (XPIA) via retrieved/tool content, approval workflows for consequential actions, and oversight-mode selection tied to action severity — these are the material most likely to trip up someone studying from older, non-agentic AI exam content.

## Interview/Exam-style Questions

**Basic:** What's the difference between quota and rate limiting?
**Intermediate:** Why is managed identity preferred over API keys for a Foundry project's connections?
**Scenario:** A RAG-backed agent gives a confident, fluent, but completely fabricated answer. Which evaluator/monitoring concept specifically catches this, and why wouldn't a generic "quality" score catch it?
**Scenario:** An agent that reads content from a connected SharePoint site starts taking unexpected actions after processing a particular document. What risk category does this describe, and how does it differ from ordinary prompt injection?
**Applied:** Design the oversight mode and constraints for an agent that can issue customer refunds up to $50 automatically but must escalate anything higher — name the specific governance mechanisms involved.

## Next File

`03-generative-ai-apps-with-foundry.md` — Domain 2, part 1: building generative applications (models, RAG, evaluation, connecting to a project) before moving to agents specifically.
