# Question Bank 2: Plan and Manage an Azure AI Solution (Domain 1, 25–30%)

> Companion to `azure/ai-103/02-plan-and-manage-ai-solutions.md`. 20 questions.

---

**Q1.** A RAG-backed support scenario needs to match both conceptually related content ("cancel my plan" ↔ "terminate subscription") AND exact product SKU codes. Which retrieval approach fits?

A) Keyword search alone
B) Vector search alone
C) Hybrid search (keyword + vector)
D) A regular-expression search over raw text

**Answer:** C
**Why:** Vector search alone captures semantic paraphrase but can miss exact-code precision; keyword search alone captures exact terms but misses paraphrase. Hybrid search is the recommended default specifically because it needs both simultaneously.

---

**Q2.** A compliance requirement pins customer data to a specific geographic region, but the nearest region to most end users is a different one. What kind of trade-off is this, and what should drive the decision?

A) This is not a real trade-off — always pick the nearest region
B) A latency-vs-data-residency trade-off; the compliance/data-residency requirement is typically non-negotiable and constrains region choice, even at a latency cost
C) Always pick whichever region is cheapest
D) Region choice never affects model availability

**Answer:** B
**Why:** Data-residency/compliance requirements are usually hard constraints, not preferences — they override a pure latency-optimization instinct. Scenario questions describing a named regulatory constraint are testing whether you'll wrongly prioritize latency over compliance.

---

**Q3.** A production workload has steady, predictable, high-volume traffic and needs guaranteed low latency. Which model deployment/capacity option fits best?

A) Standard/consumption-based pay-as-you-go
B) Provisioned throughput (dedicated, reserved capacity)
C) No deployment needed — call the base model directly
D) A free-tier trial deployment

**Answer:** B
**Why:** Provisioned throughput trades cost predictability/commitment for guaranteed capacity and latency — the right fit for steady, high-volume, latency-sensitive production workloads, analogous to reserved vs. on-demand compute elsewhere in Azure.

---

**Q4.** Why does defining an agent code-first (via SDK/REST, stored in source control) rather than only interactively in the portal matter for production readiness?

A) Code-first definitions run faster at inference time
B) It enables code review, version control, and automated CI/CD promotion with evaluation gates before production — the same discipline as standard software delivery
C) Portal-defined agents cannot use any tools
D) It is required for every single agent regardless of complexity

**Answer:** B
**Why:** Treating agent configuration as versioned, reviewable code is what makes review, rollback, and automated testing gates possible before a change reaches production — directly answering "how do you avoid unreviewed agent behavior reaching production."

---

**Q5.** What specifically does "drift" refer to in the context of a deployed model or agent?

A) A model's output quality degrading over time relative to its original evaluated baseline, due to data/domain changes or silent upstream model updates
B) A network latency spike lasting a few seconds
C) A billing anomaly unrelated to model quality
D) The agent physically moving between Azure regions

**Answer:** A
**Why:** Drift is specifically about quality degradation relative to an established baseline, detected through continuous (repeated) evaluation against production traffic — not a one-time initial check.

---

**Q6.** A RAG-backed agent gives a fluent, confident, but entirely fabricated answer not supported by any retrieved document. Which monitored dimension specifically catches this, distinct from generic "quality"?

A) Latency
B) Groundedness
C) Token usage
D) Throughput

**Answer:** B
**Why:** Groundedness specifically measures whether an answer is supported by retrieved context. A fabricated-but-fluent answer can score well on generic coherence/quality while failing groundedness — this is exactly why groundedness is tracked as its own distinct metric.

---

**Q7.** A retrieval pipeline shows no errors and normal uptime, but users report search results are frequently unrelated to their query. What should be monitored to catch this specifically?

A) Only ingestion success/failure rate
B) Relevance performance, as a distinct concern from ingestion success and index uptime
C) CPU utilization of the app servers
D) The number of documents in the index, regardless of content quality

**Answer:** B
**Why:** A pipeline can be technically healthy (ingesting fine, index up) while still returning poor-relevance results — relevance is a distinct, separately-monitored dimension from operational health metrics.

---

**Q8.** Which of the following is the preferred authentication mechanism for a Foundry project accessing Azure AI Search, and why?

A) A shared API key stored in a `.env` file checked into a private repo, because private repos are safe
B) Managed identity, because it eliminates static, leakable credentials and provides an auditable, Entra-tied identity
C) Basic auth over HTTPS, because HTTPS already encrypts the credentials
D) No authentication, relying on network isolation alone

**Answer:** B
**Why:** Even a "private" repo is a leak vector (history persists, access can be misconfigured) — managed identity avoids the entire class of risk by removing static secrets from the equation altogether, which is the actual reasoning tested here, not just "which option sounds more secure."

---

**Q9.** A regulated workload requires that AI traffic never transit the public internet. Which combination of controls addresses this for a hosted agent specifically?

A) Content filters alone
B) Bring-your-own VNet (BYO VNet), where each session runs in a VM-isolated sandbox connected to the customer's virtual network
C) A stronger password policy
D) Increasing the model's context window

**Answer:** B
**Why:** Network isolation (not identity or content safety) is what specifically addresses "traffic must never transit a public endpoint" — BYO VNet is the hosted-agent-specific mechanism for this, as distinct from prompt agents' private networking support.

---

**Q10.** What does the principle of least privilege mean when applied to an agent's tool grants specifically?

A) Every agent should have access to every tool in the tenant, for maximum flexibility
B) An agent should only be granted the specific tools/connections it needs for its defined role — e.g., a documentation-search agent should not also hold write access to a customer database
C) Least privilege only applies to human users, not agents
D) Tool access should be granted based on which team built the agent, not what the agent actually does

**Answer:** B
**Why:** Least privilege bounds the blast radius of a compromised or malfunctioning agent — an agent that only needs read access to documentation should never be granted broader access "just in case," regardless of which team owns it.

---

**Q11.** An agent that processes content retrieved from an external SharePoint site begins taking unexpected actions after reading a specific document. What risk category best describes this?

A) A standard prompt injection via direct user input
B) Cross-domain/cross-prompt injection (XPIA) — malicious instructions embedded in externally-sourced, retrieved content
C) A quota exhaustion event
D) A model drift event

**Answer:** B
**Why:** XPIA specifically describes injection via RETRIEVED/tool-sourced content (a document, a webpage), not the user's direct prompt — this is a materially larger and different attack surface for agents that autonomously read external content, distinct from ordinary direct-input injection.

---

**Q12.** What is the specific purpose of the AI Red Teaming Agent?

A) To manually review every single agent response before it's sent to a user
B) To automatically and repeatedly PROBE a deployed model/agent for vulnerabilities (adversarial prompts, jailbreak attempts) as an ongoing scan, not just a one-time pre-launch check
C) To translate agent responses into multiple languages
D) To generate marketing content about the agent's capabilities

**Answer:** B
**Why:** Its documented purpose is automated, ongoing adversarial probing — a proactive, continuous security practice, not a one-time gate or an unrelated content function.

---

**Q13.** An agent is being designed that can autonomously answer product FAQs but must never independently issue a refund over $100. Which governance concept directly enforces the refund limit?

A) A content filter tuned for hate speech
B) An explicit constraint (e.g., a hard cap on the value/type of action the agent can take unilaterally), combined with an approval workflow for anything exceeding it
C) Increasing the model's temperature
D) Adding more documents to the retrieval index

**Answer:** B
**Why:** Constraints and approval workflows are the specific governance mechanisms for bounding consequential agent actions — content filters address unsafe TEXT output, not transactional/action limits, and temperature/retrieval changes don't enforce hard business limits at all.

---

**Q14.** What is the role of "provenance metadata" in an AI solution's auditing setup?

A) It tracks where a piece of content/data used in generation or grounding originated from, supporting both debugging and compliance proof
B) It is another name for a model's temperature setting
C) It only applies to image-generation scenarios
D) It replaces the need for trace logging entirely

**Answer:** A
**Why:** Provenance metadata answers "where did this come from," complementing (not replacing) trace logging, which answers "what happened during this run" — both are named, distinct auditing mechanisms.

---

**Q15.** A scenario describes an agent that can act completely autonomously for low-stakes FAQ answers but must pause for human approval before sending any external customer communication. What is this pattern called?

A) Fully autonomous oversight mode applied uniformly
B) A semi-autonomous / human-in-the-loop oversight mode, applied selectively based on action consequence-severity
C) A fully manual review mode for all actions
D) This scenario is not supported by Foundry Agent Service

**Answer:** B
**Why:** Oversight mode selection should be tied to the severity/reversibility of the specific action, not applied uniformly across all agent behavior — this scenario describes exactly that selective, severity-based application.

---

**Q16.** Why is "safety events" tracked as a DISTINCT monitored dimension from "performance" for a deployed model?

A) They are actually the same metric under two names
B) Performance covers latency/throughput/error-rate; safety events specifically track instances of unsafe or policy-violating output being generated or blocked — a healthy-performing system can still generate unsafe content
C) Safety events only matter during initial testing, not in production
D) Safety events are only relevant for image-generation models

**Answer:** B
**Why:** A model can have excellent latency and uptime while still occasionally producing unsafe output — these are orthogonal concerns, which is exactly why they're monitored and reported as separate dimensions.

---

**Q17.** An organization wants a consistent safety bar enforced across every project and team, rather than relying on each team to configure content safety individually. Which Control Plane capability directly supports this?

A) The Quota pane
B) Guardrail policies defined and enforced fleet-wide via the Compliance pane, integrated with Azure Policy, Defender, and Purview
C) The Admin pane's region-listing feature
D) Manually emailing each team a safety checklist

**Answer:** B
**Why:** Guardrail policies are explicitly versioned, assigned, and auditable fleet-wide controls — the direct, scalable answer to "consistent policy across many teams," unlike per-team manual configuration.

---

**Q18.** What does "explanation tooling," as part of responsible AI instrumentation, provide?

A) A translated version of the model's output into other languages
B) Mechanisms to understand WHY a model/agent produced a given output — relevant for both debugging and regulated scenarios requiring explainability
C) A cost breakdown of a model deployment
D) A way to bypass content filters for administrators

**Answer:** B
**Why:** Explanation tooling addresses the "why did it produce this" question specifically, distinct from evaluation (which scores quality) and tracing (which logs the sequence of steps) — all three are complementary, not redundant.

---

**Q19.** A team asks: "should we route EVERY decision through our LLM agent, or should some cases be handled by deterministic business rules?" What's the correct guidance from a planning/management perspective?

A) Always route everything through the LLM agent for consistency
B) A hybrid approach is often correct: deterministic rules handle clear-cut, well-defined cases (cheaper, faster, fully predictable); the LLM/agent is reserved for genuinely ambiguous, language-heavy reasoning
C) Rules engines and LLMs can never be combined in one solution
D) Only use rules engines; LLMs are never appropriate for business logic

**Answer:** B
**Why:** This is a legitimate, often cost- and determinism-motivated architectural answer, not an either/or choice — recognize scenarios emphasizing cost sensitivity or a well-defined deterministic subset as pointing toward a hybrid design, not "route everything through the agent" by default.

---

**Q20.** Which of these correctly pairs a security mechanism with what it specifically protects against?

A) Rate limiting protects against SQL injection
B) Managed identity protects against a struggling downstream dependency causing cascading failures
C) Private networking/VNet isolation protects against traffic being exposed on the public internet
D) Content filters protect against quota exhaustion

**Answer:** C
**Why:** Each mechanism has a specific, named threat it addresses — private networking specifically addresses public-internet exposure. (A), (B), and (D) all mismatch mechanism to threat (rate limiting addresses abuse/overload, not injection; managed identity addresses credential risk, not cascading failures; content filters address unsafe content, not quota).

---

## Self-check

This domain is judgment-heavy — if you got several wrong, the fix isn't memorizing these 20 answers, it's re-reading the decision-framework reasoning in `02-plan-and-manage-ai-solutions.md`, since the real exam will phrase the same judgment calls differently.

## Next File

`03-generative-ai-apps-questions.md` — Domain 2, part 1.
