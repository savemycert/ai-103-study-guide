# AI-103 Study Guide: Microsoft Certified: Azure AI Apps and Agents Developer Associate

A free, open study guide for the **Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Plan and manage an Azure AI solution](#domain-1-plan-and-manage-an-azure-ai-solution)
  - [Domain 2: Implement generative AI and agentic solutions](#domain-2-implement-generative-ai-and-agentic-solutions)
  - [Domain 3: Implement computer vision solutions](#domain-3-implement-computer-vision-solutions)
  - [Domain 4: Implement text analysis solutions](#domain-4-implement-text-analysis-solutions)
  - [Domain 5: Implement information extraction solutions](#domain-5-implement-information-extraction-solutions)
- [How to study for AI-103](#how-to-study-for-ai-103)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AI-103 |
| Level | Associate |
| Questions | 40–60 |
| Time limit | 120 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Microsoft AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Plan and manage an Azure AI solution](#domain-1-plan-and-manage-an-azure-ai-solution) | 28% | 4 |
| 2 | [Implement generative AI and agentic solutions](#domain-2-implement-generative-ai-and-agentic-solutions) | 33% | 3 |
| 3 | [Implement computer vision solutions](#domain-3-implement-computer-vision-solutions) | 13% | 3 |
| 4 | [Implement text analysis solutions](#domain-4-implement-text-analysis-solutions) | 13% | 2 |
| 5 | [Implement information extraction solutions](#domain-5-implement-information-extraction-solutions) | 13% | 2 |

That is 5 domains and 14 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-plan-and-manage-an-azure-ai-solution.md) | Plan and manage an Azure AI solution: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-implement-generative-ai-and-agentic-solutions.md) | Implement generative AI and agentic solutions: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-implement-computer-vision-solutions.md) | Implement computer vision solutions: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-implement-text-analysis-solutions.md) | Implement text analysis solutions: condensed revision notes per topic |
| [Domain 5 notes](notes/domain-5-implement-information-extraction-solutions.md) | Implement information extraction solutions: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Plan and manage an Azure AI solution

**Weight: 28%.** Choosing Foundry models and services, setting up Foundry projects and deployments with CI/CD, managing quotas, monitoring and security, and implementing responsible AI controls across generative and agentic systems.

📝 Revision notes: [Domain 1: Plan and manage an Azure AI solution](notes/domain-1-plan-and-manage-an-azure-ai-solution.md)

- [ ] **Choose the appropriate Foundry services for generative AI and agents**
  <br>Choose an appropriate model for each task, including large language models (LLMs), small language models, multimodal models, and Foundry Tools; Choose the appropriate Foundry services for generative tasks, grounding, vector search, agent workflows, or multimodal processing; Choose an appropriate method for retrieval and indexing; Choose appropriate memory, tool, and knowledge integration services for agent solutions.
  - 📖 Lesson: [AI-103: Choose Foundry Models, Retrieval Methods and Agent Tools](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-foundry-models-retrieval-agent-tools/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Image in, text out needs a multimodal chat model; text in, image out needs an image generation model; vectors for search come only from an embedding model.
  - Must know: A reasoning model fixes wrong multistep conclusions when the right facts are already in context; it does not fix missing knowledge and is slower per request.
- [ ] **Set up AI solutions in Foundry**
  <br>Design Azure infrastructure for AI apps and agent-based solutions; Choose appropriate deployment options; Configure model and agent deployments; Integrate Foundry projects with continuous integration and continuous deployment (CI/CD) pipelines.
  - 📖 Lesson: [AI-103 Set Up AI Solutions in Foundry: Deployment Types, Agent Setup and CI/CD](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-foundry-deployments-agent-setup-cicd/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: A Foundry resource holds model deployments, networking and resource-level RBAC; Foundry projects hold agents and files. Separate resources isolate environments; projects under one resource share deployments.
  - Must know: Upgrading an Azure OpenAI resource to a Foundry resource keeps its endpoint and keys; hub-based projects are Foundry (classic).
- [ ] **Manage, monitor, and secure AI systems**
  <br>Manage quotas, scaling, rate limits, and cost footprints for model and agent workloads; Monitor model performance, drift, safety events, and grounding quality; Monitor data ingestion quality, search index health, and relevance performance; Configure security, including managed identity, private networking, keyless credentials, and role policies.
  - 📖 Lesson: [AI-103 Manage, Monitor and Secure Foundry AI Systems: Quotas, Cost, Evaluation, Search Health and Keyless Access](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-manage-monitor-secure-foundry-ai-systems/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Quota is a TPM pool per subscription, region, model and deployment type; free capacity by lowering another deployment of the same model, because new resources don't add quota.
  - Must know: The rate limiter counts actual input and generated tokens (max_tokens reserves nothing) and enforces RPM over 1–10 second windows; fix 429s with paced sends and backoff with jitter.
- [ ] **Implement responsible AI across generative AI and agentic systems**
  <br>Configure safety filters, guardrails, risk detection, and content moderation; Apply responsible AI instrumentation, including evaluators, safety evaluations, and explanation tooling; Implement auditing through trace logging, provenance metadata, and approval workflows; Govern agent behavior with oversight modes, constraints, and tool-access controls.
  - 📖 Lesson: [AI-103 Responsible AI in Foundry: Guardrails, Safety Evaluations, Auditing and Agent Governance](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-responsible-ai-guardrails-agent-governance/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: A guardrail is a set of controls, each a risk plus intervention points plus an action; Microsoft.DefaultV2 can't be edited, and core harm controls can be overridden but not deleted.
  - Must know: Pick the intervention point where the risky content exists: tool call for data an agent sends out, tool response for content a tool returns, output for the reply. Tool controls work only on moderation-supported tools such as OpenAPI, not MCP.

### Domain 2: Implement generative AI and agentic solutions

**Weight: 33%.** Building generative applications and agents with Microsoft Foundry: model deployment, RAG, tool-augmented and multi-agent workflows, evaluation, prompt and parameter tuning, and observability.

📝 Revision notes: [Domain 2: Implement generative AI and agentic solutions](notes/domain-2-implement-generative-ai-and-agentic-solutions.md)

- [ ] **Build generative applications by using Foundry**
  <br>Deploy and consume LLMs, small models, code models, and multimodal models; Implement retrieval-augmented generation (RAG) in an application; Design workflows, tool-augmented flows, and multistep reasoning pipelines; Evaluate models and apps, including detecting fabrications, relevance, quality, and safety; Integrate generative workflows into applications by using Foundry SDKs and connectors; Configure an application to connect to a Foundry project.
  - 📖 Lesson: [AI-103: Build Generative Apps with Foundry — Models, RAG, Tools and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-generative-apps-foundry-rag-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: AIProjectClient takes the project endpoint https://.services.ai.azure.com/api/projects/ and an Entra ID token credential only; get_openai_client() gives an OpenAI client with the same sign-in. Read project connections with connections.get_default or connections.get (include_credentials=True only when you need a stored key).
  - Must know: On the v1 API, use OpenAI() with a base_url ending in /openai/v1/, no api-version, and a bearer token provider for keyless calls; 404 points at the path, 401 at the credential.
- [ ] **Build agents by using Foundry**
  <br>Define agent roles, goals, conversation-tracking approach, and tool schemas; Build agents that integrate retrieval, function-calling, and conversation memory; Integrate agent tools, including APIs, knowledge stores, search, content understanding, and custom functions; Implement orchestrated multi-agent solutions; Build autonomous or semiautonomous workflows with safeguards and approval flow controls; Integrate monitoring into deployed agents, evaluate agent behavior, and perform error analysis.
  - 📖 Lesson: [AI-103: Build Foundry Agents — Tools, Memory, Multi-Agent Workflows and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-foundry-agents-tools-multi-agent/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Instructions carry the agent's role, scope, tool decision rules and what to do on empty results; tool_choice=required (set by the app) is the deterministic way to force a tool call.
  - Must know: Strict function schemas list every property in required and set additionalProperties to false; optional fields allow null. enum restricts values, required makes a field mandatory.
- [ ] **Optimize and operationalize generative AI systems**
  <br>Tune generation behavior, such as prompt engineering and adjusting model parameters; Implement model reflection, chain-of-thought evaluations, and self-critique loops; Set up observability by implementing tracing, token analytics, safety signals, and latency breakdowns; Orchestrate multiple models, flows, or hybrid LLM and rules engines.
  - 📖 Lesson: [AI-103: Optimize and Operationalize Generative AI — Parameters, Reflection, Tracing and Model Routing](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-optimize-operationalize-generative-ai-systems/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Lower temperature for repeatable output, raise it for variety; top_p is the alternative control — change one of the two, not both.
  - Must know: Reasoning models reject temperature, top_p, penalties and max_tokens; use max_completion_tokens on Chat Completions and max_output_tokens on the Responses API.

### Domain 3: Implement computer vision solutions

**Weight: 13%.** Image and video generation and editing, multimodal understanding with Azure Content Understanding, and responsible AI for visual content.

📝 Revision notes: [Domain 3: Implement computer vision solutions](notes/domain-3-implement-computer-vision-solutions.md)

- [ ] **Design and implement image- and video-generation solutions**
  <br>Implement a solution that generates images from text prompts and reference media; Implement a solution that generates videos from text prompts and reference media; Configure image-editing workflows, including inpainting, mask-based edits, and prompt-driven modifications; Implement workflows to edit generated videos; Select and apply appropriate generation and editing controls provided by the platform.
  - 📖 Lesson: [AI-103: Image and Video Generation and Editing in Foundry — GPT-image, FLUX and Sora 2](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-image-video-generation-editing/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: dall-e-3 was retired on 4 March 2026; move to a GPT-image deployment, which uses the same images API but returns b64_json instead of a URL.
  - Must know: GPT-image-2 is generally available and takes custom sizes (edges in multiples of 16); GPT-image-1, 1.5 and 1-mini need limited-access approval and offer three fixed sizes.
- [ ] **Design and implement multimodal understanding workflows**
  <br>Build a solution that analyzes visual context by using multimodal models; Configure apps to produce concise or detailed captions for single or multiple images; Implement a solution that enables question-answering grounded in visual evidence; Configure generation of alt-text and extended image descriptions aligned to accessibility guidelines; Implement visual understanding by configuring Azure Content Understanding in Foundry Tools to extract visual characteristics; Implement video analysis workflows to process and interpret video segments; Configure single-task and pro-mode Content Understanding pipelines; Implement solutions that identify objects, components, or regions within images or video.
  - 📖 Lesson: [AI-103: Multimodal Understanding with Vision Models and Azure Content Understanding](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-multimodal-understanding-content-understanding/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Images reach a vision model as input_image parts with a fetchable URL or a base64 data URL; a local file path or a file name in text gives the model no pixels.
  - Must know: detail low means one 512 x 512 view; high adds detailed tiles for small text and fine features. It changes input resolution, never answer length.
- [ ] **Implement responsible AI for multimodal content**
  <br>Implement filters to classify unsafe or disallowed visual content; Detect and mitigate indirect prompt injection by using embedded text in images; Enforce visual policy rules, such as applying watermarks, flagging prohibited symbols, upholding brand usage requirements, and detecting potentially inappropriate content.
  - 📖 Lesson: [AI-103: Responsible AI for Images — Content Safety, Prompt Shields and Visual Policy](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-responsible-ai-multimodal-content-safety/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Analyze Image scores Hate, Sexual, Violence and Self-harm; the app compares each severity with its own threshold — the API never blocks.
  - Must know: Image severities use only 0, 2, 4 and 6 (safe, low, medium, high); write image thresholds against those values.

### Domain 4: Implement text analysis solutions

**Weight: 13%.** Language-model text analysis (entities, summaries, structured JSON, sentiment, translation) and speech-to-text, text-to-speech and speech translation for agents.

📝 Revision notes: [Domain 4: Implement text analysis solutions](notes/domain-4-implement-text-analysis-solutions.md)

- [ ] **Apply language model text analysis**
  <br>Implement solutions to extract entities, topics, summaries, and structured JSON outputs by using generative prompting and Foundry Tools; Configure detection of sentiment, tone, safety issues, and sensitive content; Build solutions that translate text by using Azure Translator in Foundry Tools or LLM-powered translation flows; Customize language model outputs for domain tasks, such as compliance summarization and domain extraction.
  - 📖 Lesson: [AI-103: Text Analysis, PII, Content Safety and Translation with Foundry](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-language-model-text-analysis-translation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Standard entities: prebuilt NER. Own categories with labels, offsets and retraining: custom NER. Own categories, no labels, values only: a prompted model with a strict schema.
  - Must know: Strict structured outputs need every property in required and additionalProperties false on every object; express optional values as a null union.
- [ ] **Implement speech solutions**
  <br>Implement workflows to convert speech to text and text to speech for agentic interactions; Integrate speech as an agent modality, including custom speech models; Enable multimodal reasoning from audio inputs; Translate speech into other languages by using language models and Foundry Tools.
  - 📖 Lesson: [AI-103: Speech Solutions — Voice Agents, Custom Speech and Speech Translation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-speech-solutions-voice-agents-translation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Live audio → real-time Speech SDK; one file, synchronous → fast transcription (display form only); many stored files → batch transcription (lexical form available, custom model without an endpoint).
  - Must know: Select a voice with speech_synthesis_voice_name; SSML (prosody rate, break time, styles) needs speak_ssml_async; Raw formats have no header, and 8 kHz mu-law is North American/Japanese telephony while A-law is European.

### Domain 5: Implement information extraction solutions

**Weight: 13%.** Retrieval and grounding pipelines (ingestion, semantic/hybrid/vector search, enrichment, OCR) and document extraction with Content Understanding.

📝 Revision notes: [Domain 5: Implement information extraction solutions](notes/domain-5-implement-information-extraction-solutions.md)

- [ ] **Build retrieval and grounding pipelines**
  <br>Ingest and index content, such as documents, images, audio, and video; Configure semantic search, hybrid search, and vector search for grounding; Implement enrichment by using custom or built-in skills for text, images, and layout; Configure RAG ingestion flow, including documents and using optical character recognition (OCR); Connect retrieval pipelines directly to workflows and agent tools.
  - 📖 Lesson: [AI-103: Build Retrieval and Grounding Pipelines with Azure AI Search](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-retrieval-grounding-pipelines-azure-ai-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Supported source and no upload code means an indexer on a schedule; blob change detection uses LastModified automatically.
  - Must know: Native blob soft delete detection needs versioning off and must exist from the first run; deletions take effect on the next indexer run.
- [ ] **Extract content from documents**
  <br>Extract information by using multimodal pipelines that combine OCR, layout analysis, and field extraction; Produce clean, grounded representations to use with agents and RAG by using Content Understanding; Implement analyzers for generating structured or markdown outputs for downstream reasoning by using Content Understanding.
  - 📖 Lesson: [AI-103: Extract Content from Documents with Azure Content Understanding](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-content-understanding-document-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
  - Must know: Content extraction analyzers need no generative model: prebuilt-read for text and barcodes, prebuilt-layout for structure, prebuilt-digitalParse for born-digital files and, in the GA API, embedded metadata.
  - Must know: prebuilt-documentSearch is the RAG ingestion analyzer: markdown plus figure descriptions, Chart.js and Mermaid analysis, annotations and a summary, with no schema to write.

## How to study for AI-103

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [AI-103 revision notes](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide), free with an account.
2. **Practice straight after reading.** Answer [AI-103 practice questions](https://www.savemycert.com/practice/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AI-103 mock exam](https://www.savemycert.com/mocks/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AI-103 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AI-103 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103): the official source (Microsoft Learn)
- [AI-103 certification overview](https://www.savemycert.com/certifications/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)
- [AI-103 revision notes](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide): every lesson, free with an account
- [AI-103 practice questions](https://www.savemycert.com/practice/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide): with an explanation on every option
- [AI-103 mock exams](https://www.savemycert.com/mocks/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [AI-103 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Azure AI Apps and Agents Developer Associate and AI-103 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
