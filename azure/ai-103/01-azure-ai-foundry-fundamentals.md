# AI-103 Foundations: What Microsoft Foundry Actually Is

> Folder: `azure/ai-103/`
> Read this before every other file in this folder — every domain assumes this vocabulary.
> Sourced and verified directly against current Microsoft Learn documentation (`learn.microsoft.com/azure/foundry/*`, mid-2026).

---

## Step 1: What problem does Foundry actually solve?

Before AI apps were "agentic," a typical Azure AI solution meant provisioning several *independent* resources — an Azure OpenAI resource, a separate Azure AI Search resource, a separate Azure AI Services (Vision/Language/Speech) resource, maybe a hub-based "Azure AI Studio" project on top gluing them together — each with its own endpoint, its own keys, its own RBAC roles, its own network configuration, its own monitoring. **The actual pain this created:** securing and governing an AI solution meant repeating the same identity, networking, and policy configuration N times (once per resource), and there was no single place to see "every model and agent my organization has deployed, and what it's costing/doing."

**Microsoft Foundry's answer:** collapse agents, models, and tools into **one Azure resource type**, with **one management plane** (unified RBAC, one networking boundary, one policy surface), instead of stitching together five separate resource types after the fact. This is the single most important structural fact for this exam: **when a question asks "what resource do you provision," the modern answer is almost always "a Foundry resource," not "an Azure OpenAI resource AND a Search resource AND a ..."**

---

## Step 2: The Resource Model — Foundry Resource → Projects

```mermaid
flowchart TB
    subgraph Sub["Azure Subscription"]
        subgraph FR["Foundry Resource (single Azure resource provider namespace)"]
            P1["Project A<br/>(e.g. Customer Support Agent)"]
            P2["Project B<br/>(e.g. Internal Doc Search)"]
        end
    end
    P1 --> M1[Model deployments]
    P1 --> A1[Agents]
    P1 --> T1[Tool connections]
    P2 --> M2[Model deployments]
    P2 --> A2[Agents]
    P2 --> T2[Tool connections]
```

- **Foundry resource** — the top-level Azure resource. This is where subscription-level identity (Microsoft Entra), unified RBAC, networking (VNet/private endpoint boundary), and policy are configured ONCE, inherited by everything underneath.
- **Project** — a working scope inside a Foundry resource, typically mapped to one solution/team/use case. Models are deployed into a project, agents are built inside a project, and most day-to-day development work (playground testing, tracing, evaluation) happens *within* a project's context.

**Why this two-level structure (resource → project), instead of one flat resource?** A single organization typically runs multiple distinct AI initiatives (a customer support agent, an internal search tool, a document-processing pipeline) that need **separate cost tracking, separate access boundaries, and independent iteration** — but still benefit from shared enterprise governance (the same content-safety policy, the same network isolation rules) applied consistently. The Foundry resource is the governance boundary; the project is the delivery boundary. This mirrors a pattern you should recognize from general cloud architecture: a shared "landing zone" of enterprise controls, with individual workloads free to move independently inside it.

**Legacy note (why you may see conflicting diagrams online):** the older "hub-based project" model used a separate Hub resource, a separate Azure OpenAI resource, and a separate Azure AI Services resource, glued together by references. That model still exists (visible via the "Foundry classic" portal) for backward compatibility, but **new work targets the unified Foundry resource model** — if you see exam prep material describing "hubs, then projects, then connected AI services as three separate resource types," that's the outdated shape. Know it exists so old material doesn't confuse you, but design (and answer exam questions) around the current unified model.

---

## Step 3: Foundry Tools (formerly "Azure AI Services")

**Rename to internalize:** what used to be marketed as "Azure AI Services" (the umbrella term for Vision, Language, Speech, Document Intelligence, Content Safety, etc.) is now called **Foundry Tools**. This isn't just a label change to memorize for a multiple-choice question — it reflects the actual architectural shift: these capabilities are no longer separate resources you provision and wire together yourself; they're **tools your agents and applications call through Foundry's unified project endpoint**, cataloged alongside built-in agent tools (file search, code interpreter, web search) in one **tool catalog**.

**Practical implication:** when the exam guide bullet says "Choose the appropriate Foundry services for generative tasks, grounding, vector search, agent workflows, or multimodal processing," it's asking you to pick from this unified catalog (Foundry Models + Foundry Tools + Azure AI Search as a grounding/vector-search backend), not to reason about five independently-provisioned Cognitive Services resources.

---

## Step 4: The Model Catalog — Foundry Models

The **Foundry Models catalog** gives access to **1,900+ models** from Microsoft, OpenAI, Anthropic, Meta, and other providers, browsable and deployable from within a project. This is a major conceptual shift from the old Azure OpenAI-only world: **model choice is now a first-class design decision covered directly by the exam** ("Choose an appropriate model for each task, including large language models (LLMs), small language models, multimodal models, and Foundry Tools").

### How to reason about model choice (the actual skill being tested, not just "know the names")

| Model category | What it's for | Why NOT default to the biggest model |
|---|---|---|
| **Large language model (LLM)** (e.g., GPT-class, large Llama variants) | Complex reasoning, multi-step tool use, nuanced generation | Highest cost per token, highest latency — wasteful for simple, high-volume tasks |
| **Small language model (SLM)** | High-volume, latency-sensitive, simpler tasks (classification, short extraction, on-device/edge scenarios) | Lower capability ceiling — wrong choice for tasks needing deep multi-step reasoning |
| **Multimodal model** | Tasks requiring image/audio/video input alongside text (visual Q&A, captioning, video understanding) | Unnecessary cost/complexity for pure-text tasks |
| **Code-specialized model** | Code generation/completion agent scenarios | Not tuned for general conversational quality |

**The exam's actual expectation here:** given a scenario (e.g., "a high-volume customer-facing chat feature with simple FAQ-style questions and a strict latency budget"), pick the SMALLEST/cheapest model category that meets the requirement — this is the same "match the tool to the actual requirement, don't default to the most powerful option" discipline that runs through every well-designed system, generative AI included. Reaching for the largest LLM for every task is a common wrong-answer pattern on scenario questions.

**Model deployment** is how you make a cataloged model callable — you choose a model, a deployment name, a capacity/quota allocation, and (for some models) a region, and Foundry exposes it behind your project's unified endpoint. Swapping the underlying model later (e.g., upgrading a model version) can be done **without changing your application code**, because your code calls a stable deployment name/endpoint, not the model directly — an important abstraction to recognize on questions about minimizing application changes during model upgrades.

---

## Step 5: The API Surface — Responses API (Agents v2)

This is a critical, exam-relevant terminology shift, and one of the most concrete "old vs. new" facts to have memorized cold:

| Previously (Agents v0.5/v1) | Now (Agents v2) |
|---|---|
| Assistants API | **Responses API** |
| Threads, Messages, Runs, Assistants | **Conversations, Items, Responses, Agent Versions** |
| Multiple SDK packages (`azure-ai-inference`, `azure-ai-generative`, `azure-ai-ml`, separate `AzureOpenAI()` client) against 5+ different endpoints | **Unified project client (`azure-ai-projects` 2.x)** + standard `OpenAI()` client, both pointed at **one project endpoint** |
| Monthly `api-version` query-string parameters | **v1 stable routes** (`/openai/v1/...`) |

**Why this consolidation matters architecturally, not just as trivia:** the old model required your application to know which of several endpoints/SDKs to call for which capability (inference here, agent orchestration there, tool config somewhere else). The **Responses API is now the single entry point for every agent type** — prompt agents, hosted agents, and even agent code you run entirely outside Foundry can all call the same Responses API to get model inference and platform tools. This is precisely the kind of "depend on one stable interface, not many scattered ones" principle you've seen elsewhere (e.g., the LLD chapters' repository-interface pattern) — Microsoft applied the same idea at the platform level.

### Minimal code shape (Python) — enough to recognize the pattern, not to memorize verbatim

```python
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential

# One client, one project endpoint - this replaces the old multi-SDK, multi-endpoint pattern
project = AIProjectClient(
    endpoint="https://<your-foundry-resource>.services.ai.azure.com/api/projects/<project-name>",
    credential=DefaultAzureCredential(),  # keyless auth - see Domain 1 file for why this is preferred
)

# Get an OpenAI-compatible client scoped to this project, talking to the Responses API
client = project.get_openai_client()

response = client.responses.create(
    model="gpt-4o-deployment",       # your deployment name, not a raw model name
    input="Summarize this quarter's support ticket trends.",
)
```

**Exam-relevant detail to notice in this snippet:** `DefaultAzureCredential()` — not an API key. This is deliberate and reflects a repeatedly-tested theme in Domain 1 (keyless credentials, managed identity) — Microsoft Entra ID–based authentication is the modern, preferred pattern over static API keys, because keys can leak (committed to source control, logged accidentally) and don't carry fine-grained, auditable identity the way an Entra-backed managed identity does.

---

## Step 6: Connections — how a project reaches OUTSIDE resources

A project frequently needs to reach resources that live outside Foundry's own management — an Azure AI Search index for grounding, a Cosmos DB instance for conversation state, a storage account for file uploads, an external API. A **connection** is the managed reference that lets a project use such a resource without hardcoding credentials into application code — the connection stores (or references, if using managed identity) how to authenticate, and application code refers to the connection by name.

**Why this matters for the "bring your own resources" pattern named directly in the Agent Service documentation:** Foundry explicitly supports bringing your own Azure AI Search, Cosmos DB, or storage account (for compliance/data-residency reasons — e.g., keeping conversation history in a specific region or under specific encryption requirements) rather than forcing you to use only Foundry-managed storage. Connections are the mechanism that makes this swap possible without changing application code.

---

## Step 7: Deployment Options — Prompt Agents vs. Hosted Agents (preview of Domain 2/4)

Introduced here because it affects almost every later architectural decision, detailed fully in `04-building-ai-agents.md`:

| | Prompt agents | Hosted agents |
|---|---|---|
| Defined by | Configuration (instructions, model, tools) — portal, SDK, or REST | Your own code (Agent Framework, LangGraph, OpenAI Agents SDK, etc.), packaged as a container |
| Runtime code you maintain | None | Yes |
| Compute you manage | None — fully managed | Foundry-managed container compute |
| Best for | Fast start, no custom orchestration needed | Custom orchestration logic, multi-agent systems, calling your own existing code |

**The decision rule tested here:** if the agent's behavior can be fully expressed as instructions + tool selection (no custom control-flow code needed), a prompt agent is simpler, cheaper to operate, and requires no infrastructure management — choose it by default. Reach for a hosted agent specifically when you need custom orchestration logic that can't be expressed declaratively (e.g., a bespoke multi-agent handoff protocol, integrating a proprietary internal library).

---

## Step 8: Observability, Governance, and the Control Plane — the enterprise layer above individual projects

Once an organization has multiple projects, each with multiple agents, a single project's view isn't enough to answer "what's my organization's total AI footprint, cost, and risk posture?" **Foundry Control Plane** is the cross-project management surface (accessed via **Operate** in the Foundry portal) with five panes:

- **Overview** — fleet health, cost trends, run completion rate, compliance snapshot, at a glance.
- **Assets** — a searchable inventory of every agent/model/tool across all projects in a subscription, with health score, cost, alerts, and token usage per asset.
- **Compliance** — define and enforce guardrail policies (safety, compliance, quality) across the fleet, integrated with Azure Policy, Microsoft Defender, and Microsoft Purview.
- **Quota** — view and manage quota consumption per model deployment; a **"Show all"** toggle reveals undeployed models/regions to help you find available capacity before creating a new deployment.
- **Admin** — enterprise-level view of all projects, owners, regions, connected resources, and permission inheritance from subscription/resource-group scope.

**Why this two-tier structure (project-level work vs. Control-Plane-level governance) is itself an exam-relevant idea:** it directly answers Domain 1 bullets about managing quotas/cost/scaling ACROSS workloads and monitoring drift/safety/grounding quality — these are explicitly fleet-wide concerns, not single-project concerns, and the Control Plane is Microsoft's named answer to "how do you get one view across many AI projects," which is exactly the kind of scenario question this exam asks.

---

## Summary

- Foundry unifies agents, models, and tools under ONE Azure resource type with one management plane — replacing the older pattern of separately provisioning and wiring together Azure OpenAI, AI Services, and a Hub.
- The hierarchy is **Foundry resource → Projects**; the resource is the governance boundary, the project is the delivery/working boundary.
- "Azure AI Services" is now branded **Foundry Tools** — a cataloged set of capabilities agents call through the unified project endpoint, not separately provisioned resources.
- **Foundry Models** is the catalog (1,900+ models); picking the smallest/cheapest model category that meets a scenario's actual requirement is a recurring correct-answer pattern.
- The **Responses API** (`azure-ai-projects` 2.x + `OpenAI()` client, one project endpoint) is the single, current entry point for every agent type — know this by name, and know the old Assistants API vocabulary (Threads/Messages/Runs/Assistants) it replaced (now Conversations/Items/Responses/Agent Versions).
- **Connections** let a project reach outside resources (your own Search index, Cosmos DB, storage) without hardcoding credentials.
- **Prompt agents** (fully managed, no code) vs. **Hosted agents** (your code, in a Foundry-managed container) is the first architectural fork for any agent-building scenario.
- **Foundry Control Plane** (Overview/Assets/Compliance/Quota/Admin) is the cross-project governance layer — the exam's answer to "how do you manage many AI workloads as a fleet," not just one.

## Key Terms Checklist (should be instantly recognizable before moving on)

Foundry resource · Project · Foundry Tools · Foundry Models catalog · Responses API · `azure-ai-projects` · Connection · Prompt agent · Hosted agent · Control Plane · Managed identity / keyless credential

## Interview/Exam-style Questions

**Basic:** What replaced the old Assistants API, and what replaced its Threads/Messages/Runs/Assistants vocabulary?
**Intermediate:** Why does Foundry use a single resource type instead of separate Azure OpenAI, AI Services, and Hub resources?
**Scenario:** A team needs a high-volume, latency-sensitive FAQ chat feature with simple queries. Which model category should they pick, and why is picking the largest available LLM the wrong answer?
**Scenario:** An organization runs 12 different agent projects across 4 teams and wants one view of total token cost and compliance posture. Which Foundry capability answers this, and why isn't per-project monitoring sufficient?
**Applied:** When would you choose a Hosted agent over a Prompt agent, given that Hosted agents require you to manage runtime code and Prompt agents don't?

## Next File

`02-plan-and-manage-ai-solutions.md` — Domain 1 in full: infrastructure design, deployment options, quotas/scaling/cost, monitoring, security, and responsible AI governance, now that you have the resource model this domain constantly assumes.
