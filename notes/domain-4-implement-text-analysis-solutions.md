# Domain 4: Implement text analysis solutions (13%)

Text analysis with prompted Foundry models and Foundry Tools (Azure Language, Azure AI Content Safety, Azure Translator), plus speech for agents. The deciding detail is usually one constraint: standard or custom categories, labelled data or none, whether a model is in the path, a private endpoint, an existing app versus a new build, or whether a problem sits on the recognition side or the output side of speech.

## 4.1 Apply language model text analysis

- **Entity extraction:**

| Approach                       | Categories           | Needs labels | Offsets      | Best when                                |
| ------------------------------ | -------------------- | ------------ | ------------ | ---------------------------------------- |
| Prebuilt NER (Azure Language)  | Standard types       | No           | Yes          | Standard entities, least effort          |
| Custom NER                     | Your own             | Yes          | Yes          | Exact spans for audit, retrainable model |
| Prompted model + strict schema | Anything describable | No           | Not reliable | Own categories, no labels, values only   |

- Custom text classification labels whole documents; key phrase extraction has no categories. Neither extracts entities.
- **Strict structured outputs** (Responses `text.format`, `type: json_schema`, `strict: true`): every property in `required` on every object; `additionalProperties: false` everywhere; optional = null union plus "return null when absent".

| Symptom                               | Fix                                      |
| ------------------------------------- | ---------------------------------------- |
| Labels outside a fixed list           | `enum` in a strict schema                |
| Spelling variants of known names      | `enum` of canonical names                |
| Missing value replaced with invention | Null union + null instruction            |
| Edge case handled wrongly             | Few-shot examples of the edge case       |
| JSON valid but fields wrong           | Switch JSON mode to `json_schema` strict |

- **Long documents:** map-reduce. Split on natural boundaries, summarise each chunk with its reference, combine; reduce in levels if the summaries overflow. Output token limits don't change how much input fits.
- **Sentiment:** Azure Language sentiment analysis and opinion mining are **legacy** (existing apps only). `analyze_sentiment(..., show_opinion_mining=True)` adds per-aspect targets and assessments. Tone, sarcasm and new builds → a language model with a sentiment field and tone enum.
- **Content Safety text analysis (`text:analyze`):** Hate, Sexual, Violence, SelfHarm.
  - `outputType` `FourSeverityLevels` (default: 0, 2, 4, 6) or `EightSeverityLevels` (0–7).
  - `blocklistNames` for banned terms the classifiers score as safe; `haltOnBlocklistHit` (default false) skips further analysis on a hit.
  - Works on any text. Model guardrails only see traffic to that deployment.
- **PII detection** (Azure Language, core feature): `recognize_pii_entities` returns `redacted_text` plus entities with category, offset, length and confidence. By default every category is masked; `categories_filter` narrows detection and redaction. `domain_filter` `phi` adds health entities. Filtering the returned list afterwards doesn't change `redacted_text`.
- **Translator API 2026-06-06** (GA, not backward compatible with v3), per target:

| `deploymentName`         | System                                          |
| ------------------------ | ----------------------------------------------- |
| Omitted or `general`     | Standard NMT (character-priced)                 |
| An LLM deployment        | LLM translation (needs linked Foundry resource) |
| Custom model category ID | Custom Translator (custom NMT)                  |

- `tone` and `gender` work only with LLM translation.
- `allowFallback` defaults to true; set false so unsupported pairs fail instead of silently using NMT.
- `textType: html` preserves markup.
- **LLM translation isn't available behind a private endpoint.**
- 2026-06-06 dropped Detect, BreakSentence and Dictionary; use Azure Language language detection.
- Document translation keeps layout: synchronous (one file, no Blob Storage) or asynchronous batch (Blob containers).
- **Terminology:** adaptive custom translation dataset (`adaptiveDatasetId`, indexed in minutes, LLM); reference text pairs (`referenceTextPairs`, up to five per target, LLM; **overrides** the dataset); Custom Translator model (trained NMT, the only NMT-side adaptation).
- **LLM translation flow instead of Translator** when the requirement is something Translator can't express: creative adaptation, output rules (length budgets, protected tokens), or LLM behaviour behind a private network. Use NMT when cost and volume dominate.
- **Domain customisation:** instructions + few-shot first; strict schema for guaranteed fields (e.g. a required `source_paragraph` per compliance finding; a changing taxonomy as an `enum`); supervised fine-tuning only when long per-call examples are the cost problem.
- **Traps:**
  - Temperature 0 doesn't restrict values to a list.
  - Sentiment is not safety; Prompt Shields detects attacks, not hate.
  - A GPT deployment existing does nothing unless the target names it.

📖 Full lesson: [AI-103: Text Analysis, PII, Content Safety and Translation with Foundry](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-language-model-text-analysis-translation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 4.2 Implement speech solutions

- **Speech-to-text paths (Azure Speech in Foundry Tools):**

| Path                       | Fits                                  | Watch for                                                        |
| -------------------------- | ------------------------------------- | ---------------------------------------------------------------- |
| Real-time (Speech SDK)     | Live audio, captions, agents          | Custom model needs a custom endpoint + `endpoint_id`             |
| Fast transcription (REST)  | One file, synchronous answer          | Display form only; base models only (phrase list allowed)        |
| Batch transcription (REST) | Many stored files, overnight          | Async; lexical form; custom model referenced without an endpoint |
| LLM Speech (enhanced mode) | Transcribe or translate with a prompt | No custom speech model                                           |

- `recognize_once_async` stops at the first pause; continuous recognition keeps going. Display form = punctuated, formatted; lexical form = raw words.
- **Text to speech:** `speech_synthesis_voice_name` picks a voice (`speech_synthesis_language` only picks a locale default). SSML (`prosody` rate, `break` time, `mstts:express-as` style) needs **`speak_ssml_async`**; `speak_text_async` would read the tags aloud.
- **Output formats:** `Riff*` have a WAV header; `Raw*` don't (often needed for telephony). 8 kHz **mu-law** = North America and Japan; **A-law** = Europe and most other regions.
- **Pronunciation is fixed on the output side:** `<sub alias>` (one place), `<say-as>`, `<phoneme>`, or a **custom lexicon** (PLS file, phoneme or alias, case-sensitive, one locale, hosted at a URL). Voice Live uses `custom_lexicon_url`. Phrase lists never fix a voice that mispronounces.
- **Voice Live API:** managed speech-to-speech over one WebSocket: noise suppression, echo cancellation, interruption and end-of-turn detection, avatars. Configure with `session.update`. **Agent mode** connects a Foundry Agent Service agent (`agent_name`, `project_name`) and **requires Entra ID**.
- **Phrase list vs custom speech:**
  - Phrase list: runtime, no training, modest lists (move to custom speech at a couple of thousand). Works in real-time, fast transcription, LLM Speech and Voice Live with `azure-speech`. **Not** in batch, or with whisper / gpt-4o-transcribe in Voice Live.
  - Custom speech: trained; handles vocabulary, acoustics and formatting.
- **Training data by error:** domain words → text sentences; noise or accents → audio + human-labelled transcripts; odd pronunciations → pronunciation data; wrong display text → display formatting rules. **WER testing needs audio + human-labelled transcripts.**
- **Using the model:** real-time and speech translation need `endpoint_id`; batch references the model; fast transcription can't use it; per-language custom models go in `SourceLanguageConfig` inside `AutoDetectSourceLanguageConfig`; Voice Live `custom_speech` maps locale to model ID (azure-speech only, same Foundry resource).
- **Voices:** professional custom voice = one brand voice from studio recordings (limited access; Voice Live `azure-custom` + `endpoint_id`). Personal voice = a user's own voice from a short sample plus consent (`azure-personal`). Prebuilt standard/HD/multilingual voices are shared.
- **Audio reasoning:** `input_audio` parts (base64 `data`, `format`) to audio-capable models such as gpt-4o-audio-preview keep tone and non-speech sounds. `modalities=["text","audio"]` for a spoken reply.
- **GPT Realtime API transports:** WebRTC (browser/mobile), WebSockets (server to server), SIP (telephony). The backend mints an ephemeral token from `/openai/v1/realtime/client_secrets`; the browser never holds a long-lived credential.
- **Speech translation:** `SpeechTranslationConfig` with a locale source (`ja-JP`) and language-code targets (`add_target_language("en")`); one pass fills `result.translations`. Built-in synthesis covers a single target only. **Live Interpreter** adds open-range language detection and personal-voice output.
- **LLM translation of speech:** LLM Speech (`task: translate`, `targetLanguage`) for direct audio to text; whisper translates **only into English**; transcribe-then-translate when an approved transcript or glossary re-runs matter.
- **Traps:**
  - Names in an agent's system prompt don't help recognition.
  - Lowering sample rate changes quality, not speed.
  - A custom speech model is not a voice.

📖 Full lesson: [AI-103: Speech Solutions — Voice Agents, Custom Speech and Speech Translation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-speech-solutions-voice-agents-translation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

[← Back to the study guide](../README.md)
