# AI-103: Developing AI Apps and Agents on Azure — Exam Overview & Study Plan

> Folder: `azure/ai-103/`
> Source: official Microsoft study guide (verified live, April 2026 skills version) at `learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103`.
> This file orients you before the deep-dive files. Read this first.

---

## What this exam actually is

- **Exam code:** AI-103
- **Title:** Developing AI Apps and Agents on Azure
- **Certification earned:** *Microsoft Certified: Azure AI Apps and Agents Developer Associate*
- **Associated course:** AI-103T00-A — "Develop AI apps and agents on Azure" (4-day ILT / ~96 hours self-paced)
- **Duration:** 120 minutes
- **Passing score:** 700 (out of 1000)
- **Format:** proctored, may include interactive/lab-style components, not just multiple choice
- **Center of gravity:** **Microsoft Foundry** (the platform formerly known as Azure AI Studio / Azure AI Foundry) — almost every domain routes through it. If you only learn one platform deeply for this exam, it's Foundry.

### Why this exam is NOT the old AI-102

If you've seen older Azure AI certification content (AI-102, "Designing and Implementing a Microsoft Azure AI Solution"), be aware AI-103 is a distinct, newer exam with a different center of gravity:

- AI-102 was built around individual Cognitive Services (Vision, Language, Speech, Search, Form Recognizer) called mostly directly via SDK/REST, with generative AI as a bolt-on late addition.
- AI-103 is built around **Microsoft Foundry as the unifying platform**, with **agents and generative AI as the largest single domain (30–35%)** — not an add-on, the *center* of the exam. Computer vision, text analysis, and information extraction are all still present, but explicitly reframed around multimodal generation, RAG, and grounding for agents, not as standalone services in isolation.

**Practical implication for study order:** learn the Foundry platform model (hubs, projects, model catalog, deployments) BEFORE diving into any individual capability — every domain assumes you already know how a Foundry project is structured.

---

## Audience Profile (from the official guide)

> "You're an Azure AI engineer who builds, manages, and deploys agents and AI solutions that take advantage of Microsoft Foundry. You should have experience developing apps by using Python, and you need to be familiar with the capabilities of general AI, generative AI, and Azure services."

**What this means concretely for your prep:**
- **Python fluency is assumed**, not taught. All code examples in this series use Python and the Foundry/Azure AI SDKs.
- You're expected to know general AI/ML vocabulary already (what an LLM is, what a token is, what an embedding is) — the deep-dive files here define these on first use anyway, since "zero to pro" is the goal, but don't expect the real exam to define them for you.
- You collaborate with (and the exam expects you to reason like) someone talking to solution architects, data scientists, DevOps engineers, and security engineers — meaning some questions test judgment/trade-offs (which service, which deployment option), not just factual recall.

---

## The Five Domains (Skills Measured, April 2026 version) — Your Study Roadmap

| # | Domain | Weight | File in this folder |
|---|---|---|---|
| 1 | Plan and manage an Azure AI solution | 25–30% | `02-plan-and-manage-ai-solutions.md` |
| 2 | Implement generative AI and agentic solutions | **30–35%** (largest) | `03-generative-ai-apps-with-foundry.md` + `04-building-ai-agents.md` |
| 3 | Implement computer vision solutions | 10–15% | `05-computer-vision-and-multimodal.md` |
| 4 | Implement text analysis solutions | 10–15% | `06-text-analysis-and-speech.md` |
| 5 | Implement information extraction solutions | 10–15% | `07-information-extraction-and-rag-pipelines.md` |

**Foundational prerequisite file (read before all of the above):** `01-azure-ai-foundry-fundamentals.md` — covers the Foundry platform model (hubs/projects, model catalog, connections, deployments, SDKs) that every single domain above assumes you already understand.

### Why domain 2 gets two files instead of one

Domain 2 is nearly a third of the entire exam and covers two genuinely distinct skill clusters: (a) building generative *applications* (RAG, prompting, evaluation, connecting to a Foundry project) and (b) building *agents* specifically (tool use, multi-agent orchestration, autonomy with guardrails). Cramming both into one file would bury the agent-specific content — which is the single most novel, most heavily-weighted material in this exam relative to any prior Azure AI certification — under generic generative-AI material you may already half-know. Splitting them mirrors how the official skill bullets themselves are grouped ("Build generative applications" vs. "Build agents" vs. "Optimize and operationalize").

---

## Recommended Study Order (and why this order, not just domain-weight order)

1. **`01-azure-ai-foundry-fundamentals.md`** — mandatory first. Every later file uses this vocabulary (project, connection, deployment, model catalog) without re-explaining it.
2. **`03-generative-ai-apps-with-foundry.md`** — the core mental model (models, RAG, evaluation) that agents (next) build on top of. Don't jump to agents before this is solid — an agent is, at its core, an LLM call with tools and memory wrapped around it; if the underlying LLM/RAG concepts are shaky, agent concepts will feel like magic instead of mechanism.
3. **`04-building-ai-agents.md`** — the single highest-value file for exam weight. Spend disproportionate time here.
4. **`07-information-extraction-and-rag-pipelines.md`** — grounding/retrieval is referenced constantly by domains 1 and 2; solidifying it here pays back immediately when you re-read those domains.
5. **`05-computer-vision-and-multimodal.md`** and **`06-text-analysis-and-speech.md`** — narrower, more self-contained domains; efficient to learn last since they depend less on everything else.
6. **`02-plan-and-manage-ai-solutions.md`** — deliberately studied *near* last, not first, despite being domain 1 and high-weight: its content (security, monitoring, deployment, responsible AI governance) is abstract and hard to anchor without first knowing what a model deployment, an agent, and a RAG pipeline actually ARE. Studying governance-of-X before you know what X is leads to memorized-but-not-understood answers — exactly what "become pro from 0" is trying to avoid. Circle back to it once the rest is concrete.

**A practical pacing note:** because domain 2 is over three times the weight of any of domains 3–5 individually, your study TIME should be similarly lopsided — don't allocate equal days per domain just because there are five roughly-equal-looking files.

---

## Key Terminology Map (Old Name → Current Name) — avoid confusing yourself against outdated material

A lot of freely available study material online still uses pre-rename terminology. Know this mapping so you're not thrown by older blog posts, videos, or your own past notes:

| You may see this (older material) | Current AI-103 term |
|---|---|
| Azure AI Studio | **Microsoft Foundry** |
| Azure AI Studio Hub | **Foundry Hub** |
| LUIS (Language Understanding) | Retired — replaced by **Conversational Language Understanding (CLU)** inside Azure AI Language |
| QnA Maker | Retired — replaced by **Custom Question Answering** inside Azure AI Language |
| Form Recognizer | **Azure AI Document Intelligence** |
| Azure Cognitive Search | **Azure AI Search** |
| Cognitive Services (as an umbrella term) | **Azure AI services** (Cognitive Services is the legacy resource-provider name, still visible in some SDK namespaces/portal blades) |
| Prompt flow (as a standalone concept) | Still exists conceptually, now expressed through **Foundry workflows / agent orchestration** |

---

## How to Use the Rest of This Folder

Each file follows the same structure as the System Design series elsewhere in this workspace: **problem → why it's hard → concept → concrete example (Python/SDK) → exam-specific gotchas → summary → practice questions.** The goal isn't just passing — it's that by the end, you could explain *why* Microsoft Foundry is structured the way it is to another engineer, not just recite which button provisions what.

**A note on currency:** this is a genuinely new, evolving exam (skills version dated April 2026, updated as recently as July 2026 per the source page) covering a fast-moving platform. Treat the concepts and reasoning in these files as durable; treat exact portal navigation steps, specific model names, and SDK method signatures as things to verify against current Microsoft Learn docs close to your exam date, since these details shift between platform updates faster than the underlying architecture does.

## Next File

`01-azure-ai-foundry-fundamentals.md` — what Microsoft Foundry actually is, the hub/project resource model, the model catalog, connections, and deployment options. Read this before anything else in this folder.
