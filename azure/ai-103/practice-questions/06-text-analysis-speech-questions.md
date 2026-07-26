# Question Bank 6: Text Analysis and Speech Solutions (Domain 4, 10–15%)

> Companion to `azure/ai-103/06-text-analysis-and-speech.md`. 16 questions.

---

**Q1.** A task requires extracting five custom, business-specific fields from support tickets that no prebuilt service was designed for. Which approach fits best?

A) A purpose-built prebuilt classifier, because it's always cheaper
B) Generative prompting with a defined output schema, because the extraction shape is custom and business-specific, not a standard, well-defined NLP task
C) This task cannot be automated
D) Azure Translator, since it handles all text-processing needs

**Answer:** B
**Why:** The core Domain 4 judgment is: standard, well-defined tasks favor purpose-built tools (cost/speed efficient); custom, ad-hoc extraction shapes favor generative prompting's flexibility — this scenario is squarely the latter.

---

**Q2.** Why is `response_format` (a structural output constraint) a stronger reliability guarantee than simply instructing "return JSON" in prompt text?

A) They provide identical guarantees with no practical difference
B) A plain text instruction can still be ignored or produce minor formatting/syntax errors; a platform-enforced structural constraint is a stronger, more reliable guarantee than instruction-following alone
C) `response_format` disables the model's reasoning capability
D) Structural constraints only work with image inputs

**Answer:** B
**Why:** This is a direct callback to reliability concerns raised across multiple domains — instruction-following alone is probabilistic, while a structural constraint is enforced by the platform itself.

---

**Q3.** A support workflow needs to detect when a customer message indicates a genuine safety complaint requiring escalation. Is this a Domain 1 (platform content-safety) concern or a Domain 4 (text-analysis) concern?

A) Domain 1 only — it's identical to output content filtering
B) Domain 4 — this is a BUSINESS-LOGIC signal being extracted from incoming text, distinct in purpose from Domain 1's platform-level filtering of generated OUTPUT for safety
C) Neither domain addresses this scenario
D) This can only be solved with a completely separate, unrelated tool

**Answer:** B
**Why:** Domain 1's content filters protect the platform/output from generating unsafe content; this Domain 4 skill is about extracting a business signal about sensitive content present in INCOMING text — same surface phrase ("detect sensitive content"), different purpose and implementation.

---

**Q4.** A translation feature needs to translate customer messages AND adapt the tone for a formal business audience AND flag culturally sensitive phrasing, all in one step. Which approach fits better: Azure Translator or LLM-powered translation?

A) Azure Translator, because it's purpose-built for translation
B) LLM-powered translation, because the task requires reasoning/adaptation beyond literal translation that a dedicated translation service cannot perform
C) Neither approach can combine translation with tone adaptation
D) This requires a completely custom-trained model from scratch

**Answer:** B
**Why:** Azure Translator excels at high-volume, literal translation but cannot perform the "adapt tone" or "flag sensitivity" reasoning steps — bundling translation with additional reasoning is exactly the signal favoring an LLM-powered flow.

---

**Q5.** A high-volume, straightforward, literal translation feature with no additional reasoning needed and a strong cost/speed requirement should use:

A) An LLM-powered translation flow, for maximum flexibility
B) Azure Translator, because it's the better fit for high-volume, literal translation where efficiency matters more than flexibility
C) Manual human translation exclusively
D) A multimodal image-generation model

**Answer:** B
**Why:** This is the direct flip side of Q4 — pure, high-volume, literal translation with no bundled reasoning favors the purpose-built, efficient dedicated service.

---

**Q6.** How does speech-to-text (STT) fit into an agent's overall architecture?

A) It requires a fundamentally separate, parallel "speech agent" architecture distinct from text-based agents
B) STT is a pre-processing/ingress adapter converting audio into text, which then flows into the SAME generative/agent pipeline used for any other text input
C) Speech input cannot be used with Foundry agents at all
D) STT replaces the need for a language model entirely

**Answer:** B
**Why:** Speech is handled as an adapter at the boundary of the existing pipeline, not a separate architecture — the same core agent/generative processing applies once audio is converted to text.

---

**Q7.** Similarly, how does text-to-speech (TTS) fit architecturally?

A) As a completely independent service unrelated to the agent's text response
B) As a post-processing/egress adapter converting the agent's generated text response back into spoken audio output
C) TTS must run before the model generates any response
D) TTS is only usable with custom speech models, never base models

**Answer:** B
**Why:** TTS is the output-side adapter, symmetric to STT's input-side role — both sit at the boundary, converting between audio and text, without altering the core pipeline.

---

**Q8.** A call-center application has poor speech-recognition accuracy specifically on internal product codenames and industry jargon. What's the most targeted fix?

A) Switch to the largest available general-purpose speech model
B) Use a custom speech model fine-tuned/adapted for the specific domain vocabulary
C) Disable speech recognition and require typed input only
D) Increase the audio file's bitrate

**Answer:** B
**Why:** Custom speech models are specifically justified by domain-vocabulary or acoustic-environment accuracy gaps — a bigger GENERAL model doesn't reliably fix accuracy on vocabulary it was never specifically adapted to recognize.

---

**Q9.** A voice agent needs to detect when a caller sounds distressed based on TONE OF VOICE, not just the literal words spoken. Which capability is required?

A) A standard speech-to-text pipeline feeding a text-only model
B) True multimodal reasoning directly over audio input, since a text-only pipeline captures WORDS but loses HOW they were said
C) A larger context window on the language model
D) Increasing the sampling rate of the audio recording

**Answer:** B
**Why:** Transcription-then-text-processing discards paralinguistic information (tone, emotion, emphasis) entirely — only genuine multimodal audio reasoning preserves and can act on that signal.

---

**Q10.** What does a full speech-to-speech translation pipeline typically consist of?

A) A single, monolithic, indivisible capability with no separable stages
B) A composition of STT, translation (Translator or LLM-powered, chosen per the earlier trade-off), and optionally TTS back into the target language
C) Only TTS, with no transcription or translation step
D) A completely different Azure resource unrelated to any other speech or text capability

**Answer:** B
**Why:** Speech-to-speech translation is explicitly a COMPOSITION of the individually-covered capabilities in this file, not a separate monolithic feature — recognize how to decompose it when a scenario describes this end-to-end need.

---

**Q11.** Why might a scenario emphasizing "brand-consistent voice persona" for a customer-facing voice agent point toward custom/selected neural voice configuration?

A) Brand consistency has no bearing on TTS voice configuration
B) A generic default voice may not match a specific desired persona/brand identity; neural voice selection/customization is the mechanism for aligning spoken output with a brand's intended voice character
C) This requirement can only be met by disabling TTS entirely
D) Neural voices are only available for non-commercial use cases

**Answer:** B
**Why:** Voice/persona matching is a real, named secondary design concern for TTS — a scenario emphasizing brand consistency is signaling this specific configuration need, not just "use text-to-speech."

---

**Q12.** A native-digital, already-text-based PDF document needs its text extracted. Is OCR required?

A) Yes, OCR is always required for every document type
B) Not necessarily — OCR is specifically needed for scanned/image-based documents where text isn't already machine-readable; a native-digital document with selectable text doesn't need OCR to extract its text
C) OCR is only relevant to video files
D) OCR is deprecated and no longer available in Foundry Tools

**Answer:** B
**Why:** Recognizing document TYPE (scanned/image-based vs. native-digital) determines whether OCR is a required pipeline stage or unnecessary overhead — a frequently tested distinction.

---

**Q13.** What is the primary business rationale for choosing generative prompting over a narrow, purpose-built classifier for a STANDARD, well-defined task like basic sentiment classification at very high volume?

A) Generative prompting is always cheaper at any volume
B) At very high volume with a standard, well-defined task shape, a purpose-built classifier is typically MORE cost/speed efficient per call — generative prompting's advantage is flexibility for custom, non-standard shapes, not raw efficiency on standard tasks
C) There is no cost difference between the two approaches at any scale
D) Purpose-built classifiers cannot perform sentiment analysis

**Answer:** B
**Why:** This question inverts the usual framing to test whether the trade-off is understood in both directions — generative prompting's strength is flexibility for CUSTOM shapes, not superior efficiency on standard, high-volume, well-defined tasks.

---

**Q14.** "Compliance summarization" and "domain extraction" for specialized industries are best achieved by:

A) Using only prebuilt, non-customizable services with no domain adaptation
B) Customizing the generative prompt with domain context, few-shot examples, and explicit business-rule instructions in the system prompt
C) These tasks cannot be performed by any current Azure AI capability
D) Switching to a purely rules-based system with zero AI involvement

**Answer:** B
**Why:** Domain customization for generative text-analysis tasks happens through prompt engineering (context, examples, explicit rules) — the text-analysis-domain instance of the general prompt-engineering discipline covered elsewhere.

---

**Q15.** Which statement correctly describes the relationship between STT/TTS and "multimodal reasoning from audio"?

A) They are the same capability described with different names
B) STT/TTS convert between audio and text at the pipeline boundary (words only); multimodal audio reasoning processes audio directly, preserving non-verbal signal (tone, emotion) that transcription alone discards — they're complementary, not interchangeable
C) Multimodal audio reasoning always replaces the need for STT/TTS entirely
D) STT/TTS are more advanced capabilities than multimodal audio reasoning

**Answer:** B
**Why:** These serve different purposes at different points in a pipeline — recognize when a scenario's requirement (literal transcription vs. paralinguistic understanding) calls for one, the other, or both together.

---

**Q16.** A scenario describes urgent, safety-related phrasing detected in a customer's spoken complaint, requiring immediate escalation. Which combination of capabilities from this file is most directly relevant?

A) Image generation and inpainting
B) Speech-to-text (or multimodal audio reasoning for tone) combined with business-logic sensitive-content detection in the resulting text/signal
C) Video segmentation
D) Watermarking of generated content

**Answer:** B
**Why:** This combines two Domain 4 concepts directly: converting/analyzing the spoken input (STT or multimodal audio reasoning, depending on whether tone matters) and then applying business-signal sensitive-content detection to trigger escalation — not a Domain 3 (vision) concern at all.

---

## Self-check

Watch specifically for questions that superficially resemble Domain 1 content-safety material (Q3) or Domain 2 flow-vs-agent material (Q1) — Domain 4 often reuses similar-sounding concepts in a text-analysis-specific context, and confusing which domain's PURPOSE applies is a common source of missed points.

## Next File

`07-information-extraction-questions.md` — Domain 5.
