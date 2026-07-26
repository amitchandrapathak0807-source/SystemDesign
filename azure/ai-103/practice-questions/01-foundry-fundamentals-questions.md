# Question Bank 1: Microsoft Foundry Fundamentals

> Companion to `azure/ai-103/01-azure-ai-foundry-fundamentals.md`. 15 questions.

---

**Q1.** What is the current, unified Azure resource type that replaces the older pattern of separately provisioning a Hub, an Azure OpenAI resource, and an Azure AI Services resource?

A) Azure AI Studio Workspace
B) Foundry resource
C) Cognitive Services multi-service resource
D) Azure Machine Learning workspace

**Answer:** B
**Why:** The Foundry resource is the single, unified Azure resource-provider namespace that now hosts projects, model deployments, and agents under one management plane. (A) is the old branding for what Foundry replaced. (C) is a legacy Cognitive Services concept that predates even the hub model. (D) is a distinct Azure ML product family, not the Foundry resource model.

---

**Q2.** In the current Foundry resource model, what is the relationship between a Foundry resource and a project?

A) A project can span multiple Foundry resources for load balancing
B) A Foundry resource is the governance boundary; a project is the delivery/working scope inside it
C) They are interchangeable terms for the same thing
D) A project is a parent container that holds multiple Foundry resources

**Answer:** B
**Why:** The Foundry resource is where subscription-level identity, RBAC, networking, and policy are configured once; projects live inside it as the scope where day-to-day work (model deployment, agent building) happens. (D) inverts the actual hierarchy.

---

**Q3.** "Azure AI Services" (the older umbrella term for Vision, Language, Speech, etc.) is now branded as:

A) Foundry Connectors
B) Cognitive Plugins
C) Foundry Tools
D) Azure AI Extensions

**Answer:** C
**Why:** This rename reflects an architectural shift, not just marketing — these capabilities are consumed as tools through the unified project endpoint and tool catalog, not provisioned as separate resources you wire together yourself.

---

**Q4.** Which SDK/client pattern reflects the CURRENT (not legacy) way to call a deployed model through Foundry?

A) Separate `azure-ai-inference`, `azure-ai-generative`, and `azure-ai-ml` packages, each against its own endpoint
B) A single `azure-ai-projects` client plus an `OpenAI()`-compatible client, both scoped to one project endpoint
C) Direct REST calls to the model provider's public API using a personal API key
D) The legacy Assistants API with Threads, Messages, and Runs

**Answer:** B
**Why:** This is the unified project client pattern (`AIProjectClient` → `get_openai_client()` → Responses API) that replaced the older multi-SDK, multi-endpoint pattern. (A) and (D) both describe the legacy shape explicitly called out as outdated in current documentation.

---

**Q5.** The old Assistants API concepts of Threads, Messages, Runs, and Assistants map to which current terms?

A) Sessions, Payloads, Jobs, Bots
B) Conversations, Items, Responses, Agent Versions
C) Contexts, Prompts, Executions, Models
D) Pipelines, Steps, Outputs, Deployments

**Answer:** B
**Why:** This is a direct, documented terminology mapping under the "Agents v2" / Responses API model. Know this mapping cold — it's exactly the kind of "old term vs. new term" fact that's easy to get backwards under exam pressure.

---

**Q6.** A team is choosing a model for a high-volume, latency-sensitive FAQ-answering feature with simple, well-defined questions. Which model category best fits, and why?

A) The largest available multimodal model, because bigger models are always more accurate
B) A small language model (SLM), because the task is simple and high-volume with a strict latency budget
C) A code-specialized model, because it has the lowest cost per token
D) A large language model (LLM), to guarantee headroom for future feature growth

**Answer:** B
**Why:** Matching model size to actual task complexity and constraints is the core tested judgment. (A) and (D) both over-provision capability the task doesn't need, at needless cost/latency. (C) picks a model category mismatched to the task type (code generation, not FAQ answering) just because of a cost claim.

---

**Q7.** What does a "connection" allow a Foundry project to do?

A) Grant a project unlimited quota across all regions
B) Reference an outside resource (e.g., your own Azure AI Search index or Cosmos DB) without hardcoding credentials into application code
C) Merge two separate Foundry resources into one
D) Automatically translate between different model providers' APIs

**Answer:** B
**Why:** Connections are the managed reference mechanism enabling "bring your own resources" (your own Search, Cosmos DB, storage) for compliance/data-residency reasons, while keeping credential management out of application code.

---

**Q8.** Why does a model DEPLOYMENT (as opposed to referencing a model directly) matter architecturally?

A) It's purely a billing construct with no architectural effect
B) It lets application code target a stable deployment name, so the underlying model version can be upgraded without changing application code
C) It's required only for multimodal models, not text models
D) It permanently locks the application to one specific model version forever

**Answer:** B
**Why:** The deployment name is an indirection layer — application code calls the deployment, not the raw model — which is exactly what enables low-impact model upgrades. (D) is the opposite of the actual benefit.

---

**Q9.** A prompt agent and a hosted agent both need to be considered for a new project. Which factor MOST determines the right choice?

A) Whether the organization has ever used Python before
B) Whether the agent's behavior can be fully expressed as instructions + tool selection, or needs custom orchestration/control-flow code
C) Whether the agent will be used internally or externally
D) The number of users expected to interact with the agent

**Answer:** B
**Why:** This is the explicit decision rule: if declarative configuration (instructions + tools) is sufficient, a prompt agent is simpler and requires zero infrastructure management. Custom orchestration logic that can't be expressed declaratively is what specifically justifies a hosted agent.

---

**Q10.** Which authentication pattern does Foundry prefer by default for a project accessing other Azure resources?

A) A shared static API key stored in an environment variable
B) Basic authentication with a username and password
C) `DefaultAzureCredential()` / managed identity (a keyless, Entra-based credential)
D) A hardcoded connection string embedded in application code

**Answer:** C
**Why:** Managed identity/keyless credentials are the preferred pattern because they eliminate an entire class of credential-leak risk (keys committed to source control, logged accidentally) and provide auditable, short-lived, identity-tied access instead of a durable static secret.

---

**Q11.** What is the primary purpose of the Foundry Control Plane's "Quota" pane?

A) To display the source code of every deployed agent
B) To show quota consumption per model deployment and help find available capacity, via a "Show all" toggle, before creating a new deployment
C) To manage user passwords across the organization
D) To generate marketing reports for stakeholders

**Answer:** B
**Why:** The Quota pane's specific documented function is deployment-level quota visibility and discovery of undeployed-model/region capacity ahead of creating a new deployment.

---

**Q12.** An organization runs 15 agent projects across 5 teams and wants ONE view of total cost, compliance posture, and agent health across all of them. What Foundry capability directly answers this?

A) Each project's individual Overview tab, checked one at a time
B) Foundry Control Plane (specifically its Overview and Assets panes)
C) A third-party cost-management tool, since Foundry has no cross-project view
D) Azure Cost Management alone, with no AI-specific context

**Answer:** B
**Why:** Control Plane is explicitly built for cross-project, fleet-wide visibility — this is the direct, named answer whenever a scenario is organization-wide rather than single-project. (A) describes exactly the fragmented, non-scalable approach Control Plane was built to replace.

---

**Q13.** Which statement correctly distinguishes Foundry Tools from Foundry Models?

A) They are the same catalog under two different names
B) Foundry Models is the catalog of 1,900+ LLMs/SLMs/multimodal models; Foundry Tools is the cataloged set of capabilities (search, code interpreter, former "AI Services" like Vision/Language/Speech) agents and apps call through the project
C) Foundry Tools only contains third-party, non-Microsoft models
D) Foundry Models is deprecated in favor of Foundry Tools

**Answer:** B
**Why:** These are two distinct catalogs serving different purposes — one is "which model reasons," the other is "what capabilities/actions are available to call" — and conflating them is a common early-learner mistake.

---

**Q14.** What does the "Admin" pane in Foundry Control Plane provide that a single project's settings cannot?

A) The ability to write agent code directly in the browser
B) An enterprise-level view across ALL projects in a subscription/tenant — owners, regions, connected resources, and permission inheritance from parent scope
C) A way to bypass RBAC entirely for emergency access
D) Real-time chat with Microsoft support engineers

**Answer:** B
**Why:** The Admin pane is explicitly the cross-project, enterprise oversight layer — a single project's own settings view is inherently scoped to just that one project and can't show organization-wide ownership/permission structure.

---

**Q15.** Why might an organization choose to call the Responses API directly from agent code running ENTIRELY outside Foundry, rather than deploying that code as a Foundry hosted agent?

A) It's the only way to ever access Foundry models at all
B) To get Foundry models and platform tools into an existing application without migrating that code into Foundry, while keeping the option to later package it as a hosted agent without a rewrite
C) Because hosted agents cannot access any tools
D) Because prompt agents and hosted agents are being deprecated

**Answer:** B
**Why:** This is explicitly documented as an ADDITIVE pattern (not a competing alternative) — a low-friction way to integrate Foundry capability into existing code, with a clear, non-disruptive upgrade path to a full hosted agent later if a managed endpoint becomes desirable.

---

## Self-check

If you missed more than 3 of these 15, re-read `01-azure-ai-foundry-fundamentals.md` in full before proceeding — every later question file assumes this vocabulary is second nature, not something to look up mid-question.

## Next File

`02-plan-and-manage-questions.md` — Domain 1 (25–30% of the exam).
