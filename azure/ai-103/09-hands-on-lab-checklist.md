# AI-103 Hands-On Lab Checklist — The Missing Piece

> Folder: `azure/ai-103/`
> This is the gap-filler flagged earlier: reading the concept files and drilling the practice questions builds the DECISION-MAKING the exam tests, but the exam "may include interactive components," and nothing except actually doing this in the real Foundry portal builds that muscle memory. This file is the complete, verified module list behind the official AI-103T00 course, pulled live from Microsoft Learn — not a guess.

---

## How this fits into your overall prep

```
1. Read a concept file (azure/ai-103/0X-*.md)
        ↓
2. Do the matching hands-on module(s) below — actually click through the real Foundry portal
        ↓
3. Drill the matching practice-questions file (practice-questions/0X-*.md)
        ↓
4. Move to the next domain
        ↓
5. Finish with the mock exam (practice-questions/08-mixed-domain-mock-exam.md)
```

Don't do all 30 modules back-to-back before touching the concept files, and don't skip them entirely relying on reading alone. Interleaving — read, then DO, then drill — is what makes the abstract judgment calls in the concept files concrete enough to survive exam pressure (and an interactive exam component, if you draw one).

**Prerequisite for all modules below:** an Azure subscription with permission to create resources (a free trial account works for most modules; a few with higher-tier models may need a pay-as-you-go subscription — check each module's own prerequisites when you start it).

---

## Path 1: Develop Generative AI Apps on Microsoft Foundry (6 modules)

Maps to: `03-generative-ai-apps-with-foundry.md`

| ✅ | Module | What it actually has you build | URL |
|---|---|---|---|
| ☐ | Plan and prepare to develop AI solutions on Azure | Identify services, set up your dev environment before writing code | `/training/modules/prepare-azure-ai-development/` |
| ☐ | Select, deploy, and evaluate Microsoft Foundry models | Browse the model catalog, deploy a model to an endpoint, run manual and automated evaluation | `/training/modules/model-catalog-evaluate/` |
| ☐ | Develop a generative AI chat app with Microsoft Foundry | Build a real chat app using Foundry projects and the Responses API — this is the `AIProjectClient` pattern from the fundamentals file, hands-on | `/training/modules/foundry-sdk/` |
| ☐ | Develop generative AI apps that use tools | Extend a model beyond chat by wiring in tools | `/training/modules/use-generative-ai-tools/` |
| ☐ | Optimize generative AI model performance with Microsoft Foundry | Apply prompt engineering, RAG grounding, and fine-tuning — and practice choosing between them | `/training/modules/optimize-generative-ai-model-performance/` |
| ☐ | Implement a responsible generative AI solution in Microsoft Foundry | Configure content filters/guardrails hands-on | `/training/modules/responsible-ai-studio/` |

**Why this path first:** every later path (agents, language, vision) assumes you can already deploy a model and call it via a Foundry project — this is the load-bearing hands-on foundation.

---

## Path 2: Develop AI Agents on Azure (9 modules — the biggest path, matching the biggest exam domain)

Maps to: `04-building-ai-agents.md`

| ✅ | Module | What it actually has you build | URL |
|---|---|---|---|
| ☐ | Develop AI agents with Microsoft Foundry and Visual Studio Code | Build, test, and deploy an agent via both the Azure portal AND the VS Code extension | `/training/modules/develop-ai-agents-azure-vs-code/` |
| ☐ | Integrate custom tools into your agent | Write and wire a custom function tool — hands-on version of the tool-schema material | `/training/modules/build-agent-with-custom-tools/` |
| ☐ | Integrate MCP Tools with Azure AI Agents | Connect an MCP-hosted tool to an agent — hands-on version of the MCP material | `/training/modules/connect-agent-to-mcp-tools/` |
| ☐ | Build knowledge-enhanced AI agents with Foundry IQ | Connect an agent to a shared enterprise knowledge platform via RAG — **note: "Foundry IQ" is a specific named shared-knowledge capability not covered in depth in the concept files; do this module and take notes, since it's directly exam-relevant** | `/training/modules/introduction-foundry-iq/` |
| ☐ | Integrate your agent with Microsoft 365 | Publish an agent to Teams/M365 Copilot, use Work IQ | `/training/modules/integrate-foundry-agent-with-m365/` |
| ☐ | Build agent-driven workflows using Microsoft Foundry | Orchestrate multiple agents/components into a workflow | `/training/modules/build-agent-workflows-microsoft-foundry/` |
| ☐ | Develop an AI agent with Microsoft Agent Framework | Build a Hosted-agent-style agent with the Agent Framework SDK | `/training/modules/develop-ai-agent-with-semantic-kernel/` |
| ☐ | Orchestrate a multi-agent solution using the Microsoft Agent Framework | Hands-on version of the multi-agent orchestration material | `/training/modules/orchestrate-semantic-kernel-multi-agent-solution/` |
| ☐ | Discover Azure AI Agents with A2A | Implement the A2A protocol for agent-to-agent discovery/communication | `/training/modules/discover-agents-with-a2a/` |

**Action item flagged by this research:** the **"Foundry IQ"** module describes a shared-knowledge-platform capability for multi-agent RAG that wasn't in my original concept files (it's newer than my initial research pass). Do this module, then read its summary back against `04-building-ai-agents.md`'s "memory, tool, and knowledge integration" section — if it meaningfully extends that material, note it for yourself as an amendment.

---

## Path 3: Develop Natural Language Solutions in Azure (7 modules)

Maps to: `06-text-analysis-and-speech.md`

| ✅ | Module | What it actually has you build | URL |
|---|---|---|---|
| ☐ | Analyze text with Azure Language in Foundry Tools | Extract semantic information from text using the Language service directly | `/training/modules/analyze-text-ai-language/` |
| ☐ | Develop a text analysis agent with the Azure Language MCP server | Build an agent that uses an MCP server for language detection, entity recognition, PII redaction | `/training/modules/develop-text-analysis-agent-language-mcp/` |
| ☐ | Develop a speech-capable generative AI application | Transcribe and synthesize speech in a generative app | `/training/modules/develop-generative-ai-audio-apps/` |
| ☐ | Create speech-enabled apps with Azure Speech in Microsoft Foundry Tools | Hands-on STT/TTS API usage | `/training/modules/create-speech-enabled-apps/` |
| ☐ | Develop a speech agent with the Azure Speech MCP server | Build an agent using an MCP server for speech tasks | `/training/modules/develop-speech-agent-speech-mcp/` |
| ☐ | Develop an Azure Speech Voice Live Agent in Microsoft Foundry | Build a real-time conversational voice agent — **"Voice Live API" is a specific named capability worth knowing by name; not covered explicitly in the concept files** | `/training/modules/develop-voice-live-agent/` |
| ☐ | Translate text and speech with Microsoft Foundry Tools | Hands-on Translator + Speech translation | `/training/modules/translate-text-speech/` |

**Action item flagged by this research:** the **"Voice Live" API/platform** for real-time conversational voice agents is a specific named capability surfaced by this module that goes a level deeper than the general STT/TTS-as-adapters framing in `06-text-analysis-and-speech.md`. Worth a dedicated look given the exam's "speech as an agent modality" bullet.

---

## Path 4: Extract Insights from Visual Data on Azure (8 modules)

Maps to: `05-computer-vision-and-multimodal.md` and `07-information-extraction-and-rag-pipelines.md`

| ✅ | Module | What it actually has you build | URL |
|---|---|---|---|
| ☐ | Develop a vision-enabled generative AI application | Build a chat app that interprets images via a multimodal model | `/training/modules/develop-generative-ai-vision-apps/` |
| ☐ | Generate images with AI | Use image-generation models from natural language prompts | `/training/modules/generate-images-azure-openai/` |
| ☐ | Generate videos with Microsoft Foundry | Generate video from text prompts using **Sora 2** — good to know this exact model name | `/training/modules/generate-video-with-foundry/` |
| ☐ | Analyze images with Content Understanding | Hands-on visual-characteristic extraction via analyzers | `/training/modules/analyze-images-with-content-understanding/` |
| ☐ | Create a multimodal analysis solution with Azure Content Understanding | Build a full multimodal analysis solution (documents/images/video/audio together) | `/training/modules/analyze-content-ai/` |
| ☐ | Create an Azure Content Understanding client application | Use the Content Understanding REST API directly from client code | `/training/modules/analyze-content-ai-api/` |
| ☐ | Extract data with Azure Document Intelligence | Prebuilt and custom models for OCR + structured document extraction — **note: Document Intelligence still exists as its own named service/module alongside Content Understanding; know both names** | `/training/modules/extract-data-with-document-intelligence/` |
| ☐ | Create a knowledge mining solution with Azure AI Search | Build a full ingestion → enrichment → indexing → search pipeline — this is the hands-on version of the entire `07-information-extraction-and-rag-pipelines.md` file | `/training/modules/ai-knowldge-mining/` |

**Action item flagged by this research:** **Azure Document Intelligence is still a distinct, separately-named module/service**, not fully subsumed by Content Understanding in current training material — the concept files treat Content Understanding as the unifying document-extraction story, which is directionally correct, but know "Document Intelligence" by name too since Microsoft's own current course still teaches it as its own module with its own prebuilt/custom model concepts (invoices, receipts, ID documents, layout).

---

## Full Tally

| Path | Modules | Cumulative |
|---|---|---|
| Generative AI Apps | 6 | 6 |
| AI Agents | 9 | 15 |
| Natural Language Solutions | 7 | 22 |
| Visual Data Insights | 8 | 30 |

**30 modules total**, matching the course's official 96-hour estimate (self-paced) — realistically 2–4 hours per module including the exercise, spread over 2–4 weeks alongside the concept files and question banks is a sane pace, not a weekend cram.

---

## Three things this research surfaced that the concept files should be read alongside, not instead of

1. **Foundry IQ** — a shared, multi-agent-consumable knowledge platform for RAG, newer/more specific than the general "retrieval as an agent tool" framing already in `04-building-ai-agents.md`. Do the module, then mentally file it as a concrete implementation of that section's "knowledge integration" bullet.
2. **Voice Live API** — a specific real-time conversational voice agent platform, a level more concrete than the general STT/TTS-adapter framing in `06-text-analysis-and-speech.md`.
3. **Azure Document Intelligence** persists as its own named module/service in current training material alongside Content Understanding — know both names; don't assume Content Understanding has fully replaced it in Microsoft's own current curriculum.

## What to do with this file

Check boxes off as you go. When all 30 are done and you're consistently scoring 36+/40 on the mock exam, you've covered both the conceptual and hands-on halves of legitimate preparation for this exam — that's the actual ceiling of what preparation material (mine or anyone else's) can responsibly promise for a brand-new exam with no official practice assessment yet.
