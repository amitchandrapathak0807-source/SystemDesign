# AI-103 Domain 2, Part 2: Building AI Agents with Foundry Agent Service

> Folder: `azure/ai-103/`
> Prerequisite: `01-azure-ai-foundry-fundamentals.md` and `03-generative-ai-apps-with-foundry.md`
> This is the second half of Domain 2 (30–35% of the exam — the largest domain) and, combined with its weight and novelty relative to older Azure AI exams, **the single highest-priority file in this folder.** Covers "Build agents by using Foundry" and "Optimize and operationalize generative AI systems."

---

## Step 1: What actually makes something an "agent" — the precise definition, not a buzzword

From Microsoft's own documentation, stated precisely: **"An agent is an AI application that uses a model to reason about user requests and take autonomous actions to fulfill them. Unlike a simple chatbot that only generates text, an agent can call tools, access external data, and make decisions across multiple steps to complete a task."**

Every agent, without exception, combines exactly three components — memorize this triad, it's the backbone of the entire domain:

1. **Model** — provides reasoning and language capability (a Foundry Models catalog deployment).
2. **Instructions** — define goals, constraints, and behavior (prompt-based for a prompt agent, code for a hosted agent).
3. **Tools** — give the agent the ability to access data or take actions (search, code execution, API calls, custom functions).

**Why this triad matters as an exam anchor, not just trivia:** almost every agent-design question can be answered by asking "which of the three components does this scenario requirement actually change?" — a scenario needing better reasoning quality points at the Model; a scenario needing different behavior/boundaries points at Instructions; a scenario needing new capability (access data, take an action) points at Tools. This decomposition is the single most reliable way to avoid getting lost in an agent-scenario question.

**The critical distinction from a plain chatbot, restated precisely because it's tested directly:** a chatbot generates text in response to text. An agent can act — sometimes without any chat interface at all, triggered autonomously by system events, working in the background on an organization's behalf. Recognize scenario language like "runs on a schedule with no user present" or "reacts to an incoming event" as clearly agent territory, not chatbot territory.

---

## Step 2: Defining Agent Roles, Goals, Conversation-Tracking, and Tool Schemas

### Roles and goals

An agent's **instructions** should define a clear, bounded role (e.g., "you are a customer support agent for order-status questions ONLY") and an explicit goal — vague or overly broad instructions produce unpredictable behavior and a larger, harder-to-secure tool-access surface. **This directly connects to the least-privilege/tool-access-control material from Domain 1:** a narrowly-scoped role naturally justifies a narrow tool grant, which is both a design-quality practice and a security practice simultaneously.

### Conversation-tracking

Recall the terminology shift from the fundamentals file: **Conversations, Items, Responses** replaced the older Threads/Messages/Runs model. A **Conversation** is the persisted sequence of exchanges; **Items** are the individual entries within it (a user message, a tool call, a tool result, a model response); a **Response** is what the Responses API returns for a given turn. Tracking conversation state correctly is what lets an agent maintain context across multiple turns without the calling application manually re-sending the entire history on every call — the Responses API is designed to manage this state on the platform side.

### Tool schemas

A tool (especially a custom function) must be described to the model with a **schema** — its name, a description of what it does and when to use it, and its expected input/output structure (commonly JSON-schema-shaped for function-calling). **Why schema quality is a real, tested design skill, not boilerplate:** the model decides WHETHER and WHEN to call a tool based largely on how well the tool's description matches the current need — a vague or ambiguous tool description leads to the model either failing to call a tool it should have, or calling the wrong tool. This is directly analogous to writing a clear API contract for a human developer to consume correctly — the same clarity discipline, now aimed at a model as the "consumer."

```python
# Example: a well-scoped custom function tool schema for a support agent
order_status_tool = {
    "type": "function",
    "function": {
        "name": "get_order_status",
        "description": "Retrieve the current shipping status for a single order, given its order ID. Use this ONLY when the user asks about an existing order's status, not for placing new orders.",
        "parameters": {
            "type": "object",
            "properties": {
                "order_id": {"type": "string", "description": "The order ID, e.g. 'ORD-12345'."}
            },
            "required": ["order_id"],
        },
    },
}
```

Notice the description explicitly states when NOT to use the tool ("not for placing new orders") — this negative guidance is a real, testable technique for narrowing an agent's tool-selection behavior, especially once multiple similarly-named tools exist in the same agent's toolset.

---

## Step 3: Agent Types — Prompt Agents vs. Hosted Agents (full detail)

Introduced in the fundamentals file; here's the complete comparison, exam-ready:

| | Prompt agents | Hosted agents |
|---|---|---|
| Authoring surface | Foundry portal, SDK, or REST | Agent Framework, LangGraph, OpenAI Agents SDK, Anthropic Agent SDK, GitHub Copilot SDK, or custom code |
| Foundry models + platform tools | Yes | Yes, via the Responses API called from your own code |
| Runtime code to maintain | None | Yes — your agent logic |
| Compute to manage | None — fully managed | Container compute, Foundry-managed |
| Agent identity (Entra) | Yes | Automatic, dedicated per agent |
| Autoscale | Automatic, request-volume based | Automatic, per-session AND per-request-volume |
| Cost model | Per-call inference + tool usage | Per-call inference + tool usage + container compute |
| Best for | Fast start, production agents without custom orchestration | Custom orchestration logic, multi-agent systems, calling into your own existing code |

**A third option worth naming explicitly, since it's a distinct exam-relevant pattern:** you can call the **Responses API directly from agent code you run entirely OUTSIDE Foundry** (an existing application/process elsewhere) — getting Foundry's models and platform tools WITHOUT creating a Foundry agent resource at all. This is explicitly documented as **additive, not a competing alternative**, to Hosted agents: the same Agent Framework code calling the Responses API from your own process today can be packaged as a container Hosted agent later, once you want a Foundry-managed endpoint, without a rewrite. **Recognize this as the answer to "how do I add Foundry model/tool access to an existing application without migrating it into Foundry" — a realistic, frequently-tested integration scenario.**

---

## Step 4: Integrating Retrieval, Function-Calling, and Conversation Memory

This is where the RAG pattern from the previous file and the tool-calling pattern above combine into full agent behavior:

- **Retrieval as a tool** — an agent can be given search/knowledge-retrieval as one of its available tools (rather than retrieval being a fixed, always-executed step as in a simple RAG flow) — meaning the agent DECIDES whether a given user turn actually requires looking something up, versus answering directly from conversation context or general reasoning. This is the concrete difference between "RAG in an application" (previous file, always retrieves) and "retrieval as an agent tool" (here, conditionally retrieves based on the agent's own judgment).
- **Function-calling** — the general mechanism (shown above) for giving an agent the ability to invoke custom code/APIs, not just retrieve documents — e.g., checking real-time inventory, submitting a support ticket, calling an internal business API.
- **Conversation memory** — short-term (current conversation context, handled by the Conversations/Items model) vs. long-term/persistent memory (recalling facts about a user or task ACROSS separate sessions, a distinct built-in tool per the fundamentals file) — choose long-term memory specifically when a scenario requires an agent to "remember" something from a prior, separate interaction, not just within one ongoing conversation.

**Built-in platform tools available to draw on, beyond custom functions** (from the Agent Service tool catalog): file search, code interpreter, web search, memory, and MCP (Model Context Protocol) servers — including Foundry-exclusive connectors like SharePoint, WorkIQ, and Fabric IQ, and both public (e.g., Azure DevOps MCP Server) and custom MCP servers you host yourself (e.g., on Azure Functions via a webhook endpoint). **MCP is worth understanding conceptually, not just as a name to recognize:** it's a standardized protocol for exposing a set of tools/capabilities behind one consistent interface, so ANY MCP-compatible agent runtime — regardless of which framework built it — can consume the same toolset. This is the same "depend on a stable, shared interface instead of bespoke integrations per consumer" principle seen throughout this whole course, applied here to tool exposure specifically.

**Toolbox** — a related concept: define a curated set of tools ONCE, manage it centrally, and expose it through a single MCP-compatible endpoint that multiple agents/frameworks can consume — with explicit versioning (test a new version, then promote it to default) so tool changes don't silently break every consuming agent simultaneously. Recognize this as the answer to "how do you manage a shared toolset across MANY agents without duplicating configuration in each one."

---

## Step 5: Multi-Agent Orchestration

**Why a single agent isn't always the right shape:** complex workflows sometimes decompose more cleanly into several NARROWLY-scoped agents, each an expert in one sub-task, coordinated by an orchestrating layer — rather than one agent with an enormous, unwieldy instruction set and tool list trying to do everything. This mirrors the same "separate by responsibility" discipline from the System Design concepts reference (one microservice, one responsibility) applied to agents.

**Concrete patterns to recognize:**
- **Sequential handoff** — Agent A completes its sub-task and hands the conversation/context to Agent B (e.g., an intake agent classifies a request, then hands off to a specialized billing agent or a technical-support agent).
- **Orchestrator/sub-agent** — a top-level orchestrating agent decides which specialized sub-agent(s) to invoke for a given request, potentially calling several and combining results.
- **Agent-to-agent (A2A) communication** — explicitly named in current Foundry documentation as a supported protocol (in preview) specifically for direct agent-to-agent interaction, distinct from an application merely orchestrating multiple agent calls itself.

**The exam judgment being tested:** recognize when a scenario's complexity (distinct expertise domains, want-independent-iteration-per-domain, want-separate-access-controls-per-domain) justifies splitting into multiple narrow agents versus over-engineering a simple scenario that a single well-scoped agent could handle — the same "don't add complexity the problem doesn't yet justify" discipline from the System Design LLD chapters applies directly here.

---

## Step 6: Autonomous/Semi-Autonomous Workflows with Safeguards and Approval Controls

Directly connects to the Domain 1 responsible-AI material (oversight modes, constraints, approval workflows) — restated here specifically as an agent-BUILDING skill, not just a governance-monitoring skill:

- **Fully autonomous** — the agent acts without per-action human confirmation. Appropriate for low-consequence, easily-reversible actions (answering an FAQ, looking up information).
- **Semi-autonomous / human-in-the-loop** — the agent proposes an action, a human approves before it executes. Appropriate for higher-consequence or hard-to-reverse actions (issuing a refund above a threshold, sending an external communication, modifying a production system).
- **Safeguards, built into the agent DESIGN itself** (not just monitored after the fact): explicit constraints (e.g., a hard cap on refund amount the agent can approve unilaterally), restricted tool grants (least privilege applied to tool access, from Domain 1), and bounded iteration (a maximum number of tool calls or reasoning steps per run, preventing a runaway loop where an agent repeatedly, unproductively calls tools without converging on an answer).

**Why this is tested as a BUILD-time skill and not only a monitor-time skill:** the exam expects you to design these safeguards INTO an agent's instructions/tool grants/constraints from the start (Domain 2), not just detect their absence after deployment via Control Plane monitoring (Domain 1) — the two domains test the same underlying concern from two different angles (build it right vs. watch it in production), and a strong exam answer usually references both.

---

## Step 7: Monitoring Deployed Agents, Evaluating Behavior, and Error Analysis

The full **agent development lifecycle**, as documented, is worth memorizing in order because it maps directly to how a scenario question sequences its narrative:

1. **Create** — define a prompt agent (portal/SDK) or write a hosted agent calling the Responses API.
2. **Test** — exercise it in the agents playground or locally, including validating tool/MCP connectivity and permissions before publishing.
3. **Trace** — inspect every model call, tool invocation, and decision (agent tracing) — this is what makes root-cause debugging of a specific bad output possible.
4. **Evaluate** — run evaluations (the same groundedness/relevance/safety metrics from the previous file, PLUS agent-specific ones: task adherence, intent resolution, tool-call success) to measure quality and catch regressions.
5. **Optimize** — use the agent optimizer to automatically improve a hosted agent's instructions based on observed performance.
6. **Publish** — promote to a managed resource with a stable, versioned endpoint (agents are automatically snapshotted as you iterate, supporting rollback and version comparison).
7. **Monitor** — track ongoing performance/reliability via dashboards, feeding back into the Control Plane's fleet-wide view from Domain 1.

**Agent-specific evaluation dimensions worth naming distinctly from the generic model-evaluation metrics in the previous file:**
- **Task adherence** — did the agent actually stay focused on and accomplish its defined goal, rather than drifting off-task?
- **Intent resolution** — did the agent correctly understand what the user actually wanted, especially across multi-turn, potentially ambiguous conversations?
- **Tool-call success** — did tool invocations actually succeed and return usable results, as distinct from whether the final generated answer merely SOUNDS correct — a tool call can fail silently while the model still produces a plausible-sounding (but wrong) answer, which is exactly the kind of failure this metric is designed to surface.

**Error analysis via cluster analysis** — an automated capability (surfaced in the Control Plane's Assets pane, from Domain 1) that groups similar failures together across many runs, letting you find a systemic root cause (e.g., "80% of failures involve the same misconfigured tool") instead of manually reviewing failed runs one at a time.

---

## Step 8: Optimizing and Operationalizing — Prompt Engineering, Reflection, Observability, Orchestration

### Tuning generation behavior

Prompt engineering (clear role/goal instructions, few-shot examples, explicit output-format instructions) and model parameter tuning (temperature, from the previous file, plus others like max output length, top-p sampling) are the first, cheapest lever to pull when an agent's output quality needs improvement — before reaching for a different/larger model or a structural redesign.

### Model reflection, chain-of-thought evaluations, self-critique loops

- **Chain-of-thought** — prompting/architecting a model to reason step-by-step before producing a final answer, generally improving accuracy on complex multi-step problems at the cost of more tokens/latency per response.
- **Self-critique loops** — having a model (or a second model call) review and critique its OWN draft output before finalizing it, catching errors the first pass missed — a real, usable pattern for raising output quality on high-stakes generations, at a real cost in extra latency and token spend, so it's a deliberate trade-off for scenarios where correctness matters enough to justify the overhead, not a default for every call.

### Observability: tracing, token analytics, safety signals, latency breakdowns

Restates and extends the Domain 1 monitoring material specifically for optimization purposes: **token analytics** (where is spend actually going — which tool calls, which conversation patterns) and **latency breakdowns** (which specific step in a multi-step agent run is the bottleneck) are what let you optimize cost and speed with EVIDENCE rather than guessing which part of an agent's pipeline to improve first.

### Orchestrating multiple models, flows, or hybrid LLM-and-rules-engine systems

Not every decision needs to go through an LLM — some business logic is better expressed as deterministic rules (cheaper, faster, perfectly predictable) with the LLM reserved for genuinely ambiguous, language-heavy reasoning. **A hybrid system** (rules engine handles clear-cut cases, escalates only ambiguous cases to an LLM/agent) is a legitimate, often-correct architectural answer — recognize this as the right response to a scenario emphasizing cost sensitivity or requiring perfectly deterministic behavior for a well-defined subset of cases, rather than defaulting to "route everything through the agent."

---

## Summary

- Every agent = Model + Instructions + Tools — use this triad to decompose any agent-design scenario question.
- Prompt agents (fully managed, no code) vs. Hosted agents (your orchestration code, Foundry-managed hosting) vs. calling the Responses API directly from external code (additive, not competing) — know when each fits.
- Tool schema quality (clear description, explicit "when NOT to use" guidance) directly determines whether an agent selects tools correctly.
- Retrieval-as-a-tool (agent decides whether to retrieve) is architecturally different from RAG-as-fixed-flow (previous file, always retrieves) — know the distinction.
- MCP and Toolbox exist to expose a shared, versioned toolset consistently across many agents/frameworks, avoiding per-agent duplicated tool integration.
- Multi-agent orchestration (sequential handoff, orchestrator/sub-agent, A2A) is justified by genuine sub-task specialization needs — don't over-split a simple scenario.
- Oversight modes, constraints, and tool-access controls are BUILD-time design decisions (Domain 2) that Domain 1's monitoring later verifies are actually holding — the exam tests both angles.
- The 7-step agent lifecycle (Create → Test → Trace → Evaluate → Optimize → Publish → Monitor) is worth memorizing in order; agent-specific evaluators (task adherence, intent resolution, tool-call success) are distinct from generic model-quality evaluators.
- Prompt/parameter tuning is the cheapest optimization lever; chain-of-thought and self-critique trade latency/cost for accuracy; hybrid rules+LLM systems are a legitimate answer when determinism or cost sensitivity matters for a well-defined subset of cases.

## Interview/Exam-style Questions

**Basic:** What three components does every agent combine, and how do you use that triad to diagnose which part of an agent needs to change for a given requirement?
**Intermediate:** An agent has two tools with overlapping purposes and keeps calling the wrong one. What's the most likely root cause and fix?
**Scenario:** A workflow needs an intake classifier, then routes to either a billing specialist or technical specialist, each needing independent iteration and different tool access. Design this as single-agent vs. multi-agent, and justify your choice.
**Scenario:** A tool call inside an agent run fails, but the final answer still sounds plausible and confident. Which evaluation metric specifically catches this, and why wouldn't overall "quality" scoring catch it?
**Applied:** Design the oversight mode, constraints, and tool-access grants for an agent that can autonomously answer product questions but must never autonomously issue a refund over $100 — name every specific mechanism involved and which domain (build-time vs. monitor-time) each belongs to.

## Next File

`05-computer-vision-and-multimodal.md` — Domain 3: image/video generation and editing, multimodal understanding, Azure Content Understanding, and responsible AI for visual content.
