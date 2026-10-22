# AI-103 Glossary

243 AI-103 terms and services, each in one plain-English sentence.

[#](#) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [V](#v) · [W](#w) · [X](#x)

## #

- **@trace_function**: A decorator that gives your own function a tracing span with its parameters and return value.

## A

- **A2A tool**: An agent tool that delegates a request to another agent through the agent-to-agent protocol.
- **Adaptive custom translation dataset**: A set of aligned sentence pairs that steers LLM translation without training.
- **Agent instructions**: The system message on an agent definition that sets its role, scope, tool rules and failure behaviour.
- **Agent mode (Voice Live)**: A Voice Live connection to an existing Foundry Agent Service agent, which requires Entra ID.
- **Agent Monitoring Dashboard**: The Monitor tab for an agent, showing token usage, latency, success rate and evaluation scores from Application Insights.
- **Agentic mode**: The Content Understanding document workflow that replaced pro mode for reasoning across a document.
- **Agentic retrieval**: Retrieval in which a language model plans several subqueries across sources, then reranks and merges the results.
- **AI Red Teaming Agent**: A Foundry tool that runs automated adversarial attacks and reports an Attack Success Rate.
- **AIProjectClient**: The azure-ai-projects SDK client that connects to a Foundry project endpoint with a Microsoft Entra token credential.
- **AIProjectInstrumentor**: The class that instruments Foundry SDK calls so they emit GenAI tracing spans.
- **AIServicesByIdentity**: A keyless way to attach a billable Foundry resource to a skillset using the search service's managed identity.
- **allowed_tools**: The MCP tool setting that limits an agent to a named subset of a server's tools.
- **allowFallback**: A Translator setting that lets unsupported language pairs fall back to general NMT, true by default.
- **allowSkillsetToReadFileData**: The indexer setting that exposes the original file to skills through /document/file_data.
- **Alt text**: Text that conveys an image's purpose and information to screen reader users.
- **Analyze Image API**: The Content Safety API that returns a severity for Hate, Sexual, Violence and Self-harm in an image.
- **Analyzer**: A Content Understanding configuration, prebuilt or custom, that defines what to extract from content.
- **Attack Success Rate (ASR)**: The percentage of red-team attacks that produced harmful output.
- **Azure AI Content Safety**: A Foundry Tool that scores text and images for harm categories and detects prompt attacks.
- **Azure AI Vision Image Analysis**: A deprecated image analysis service scheduled for retirement on 25 September 2028.
- **Azure Content Understanding**: A Foundry Tool that turns documents, images, audio and video into schema-defined output using generative models.
- **Azure Content Understanding skill**: A layout-aware skill that extracts text, Markdown tables and figures and chunks content itself.
- **Azure OpenAI Embedding skill**: A skill that calls an embedding deployment to write a vector for each input during indexing.
- **Azure Translator**: A Foundry Tool for text and document translation.

## B

- **b64_json**: The response field that carries a generated image as base64-encoded data.
- **Background mode**: A Responses API option that returns at once and lets long tasks run on the service while the app polls.
- **Base analyzer**: One of prebuilt-document, prebuilt-image, prebuilt-audio or prebuilt-video, from which custom analyzers derive.
- **base64Encode**: A mapping function that turns a value such as a blob path into a valid document key.
- **Batch deployment**: An asynchronous deployment type for large jobs at about half the Global Standard price with a 24-hour target.
- **Batch transcription**: An asynchronous REST API that transcribes many stored audio files.
- **BFL provider API**: The Black Forest Labs-specific endpoint that supports every FLUX model and provider parameters such as seed.
- **Blocklist**: A custom list of exact terms that Content Safety flags regardless of classifier scores.

## C

- **C2PA**: The provenance standard used by Content Credentials manifests.
- **cached_tokens**: The usage field that counts input tokens served from the prompt cache.
- **call_id**: The identifier that links a function call to the function_call_output that answers it.
- **Capability settings**: The links from a project to its agent data stores, fixed when the project is created.
- **Cascade**: A routing pattern that sends requests to a cheap model first and escalates only detected failures.
- **categories_filter**: The PII detection setting that limits which categories are detected and masked.
- **Change detection**: How an indexer finds new or edited source items, such as the LastModified timestamp on blobs.
- **Checkpoint**: Saved workflow state that lets a paused or restarted Agent Framework workflow resume.
- **classify method**: A field method that returns exactly one value from a predefined enum.
- **Cloud evaluation**: An eval definition plus runs in Foundry that score a dataset or generated responses with chosen evaluators.
- **Code-based evaluator**: A custom evaluator whose Python grade() function returns a score from 0.0 to 1.0 in a sandbox with no network.
- **Confidence score**: A per-field value from 0 to 1 that indicates how certain the service is about an extracted value.
- **Content Credentials**: A signed C2PA provenance manifest attached automatically to images generated by Azure OpenAI image models.
- **Content recording**: The tracing setting that stores prompts, outputs and tool arguments in telemetry.
- **contentCategories**: Analyzer categories whose descriptions define segments and can route them to other analyzers.
- **Context truncation**: Foundry's automatic dropping of earlier conversation items from the model input when it exceeds the context window.
- **Continuous evaluation**: A rule that samples live agent responses and scores them with chosen evaluators.
- **Conversation object**: A server-side store of every item in an agent conversation, passed by ID to later requests.
- **Custom categories (rapid)**: A Content Safety feature for detecting emerging text or image incidents from samples without training.
- **Custom endpoint**: A deployment of a custom speech model used for real-time recognition and speech translation.
- **Custom lexicon**: A Pronunciation Lexicon Specification file that sets how words are spoken in every reply that uses it.
- **Custom NER**: An Azure Language project trained on your labelled documents to find your own entity categories with offsets.
- **Custom speech model**: A speech recognition model adapted with your text, audio or pronunciation data.
- **Custom Translator**: A service for training custom NMT models on your parallel sentences.
- **Custom Web API skill**: A skill that sends enrichment records to an HTTPS endpoint you host and adds the results back.

## D

- **Data zone**: A Microsoft-defined multi-country processing area, such as the EU or US, used by Data Zone deployment types.
- **DefaultAzureCredential**: An Azure Identity credential that tries several sources in turn, such as managed identity in Azure and the CLI login locally.
- **Deletion detection policy**: A data source setting that tells an indexer how to recognise deleted source items.
- **Deployment name**: The name you give a model deployment, which every request passes as the model value.
- **Deployment type**: The SKU of a model deployment that sets where prompts are processed and how capacity is billed.
- **deploymentName (Translator)**: The per-target setting that chooses general NMT, an LLM deployment or a custom model.
- **detail setting**: The image input setting (low, high, auto) that controls the resolution at which a model views an image.
- **Developer deployment type**: A low-cost, no-SLA deployment for testing fine-tuned models that is deleted after 24 hours.
- **disableLocalAuth**: The resource property that rejects key-based authentication outright.
- **Display form**: Transcribed text with punctuation, capitalization and formatted numbers.
- **Document Intelligence**: A Foundry Tool with prebuilt and custom models for structured forms, also available as containers.
- **Document Layout skill**: A structure-aware skill kept for existing pipelines that chunks within page bounds.
- **Document translation**: Translator's feature for translating whole files while keeping their layout.
- **documentsAnalysis**: The Prompt Shields response array that reports attackDetected for each document sent.

## E

- **EightSeverityLevels**: The Content Safety output type that returns severities from 0 to 7.
- **Embedding model**: A model that turns text into a vector for search and similarity, and never generates chat replies.
- **enableOcr**: The multimodal API setting that reads text in the image and analyzes it with the visual content.
- **enableSegment**: The analyzer setting that decides whether a video or file is split into segments.
- **Enum**: A schema keyword that restricts a value to a fixed list.
- **Ephemeral token**: A short-lived credential minted by a backend so a browser can open a Realtime session.
- **estimateFieldSourceAndConfidence**: The analyzer setting that turns on confidence and grounding for every field.
- **Exhaustive KNN**: Vector search that compares every vector, exact but costly.
- **extract method**: A field method that returns a value exactly as it appears in the document.

## F

- **Fast transcription**: A synchronous REST API that transcribes one file faster than real time.
- **Field mapping**: An indexer mapping from a data source field to an index field, applied before skills run.
- **fieldSchema**: The part of a custom analyzer that defines the fields to return and how each is produced.
- **Figure analysis**: Extracting chart data as Chart.js and diagram structure as Mermaid from figures.
- **FLUX models**: Black Forest Labs image models available in Foundry, some only through the BFL provider API.
- **Foundry (classic)**: The older hub-based project model built on an Azure Machine Learning hub.
- **Foundry Agent Consumer**: The least-privilege role that allows calling agent endpoints.
- **Foundry IQ**: The managed knowledge layer for agents, built on Azure AI Search, that serves knowledge bases.
- **Foundry Local**: Runs models, typically small language models, directly on a Windows, macOS or Linux device for offline use.
- **Foundry project**: A child of a Foundry resource that holds agents, files, evaluations and project-scoped access.
- **Foundry toolbox**: A shared set of tools exposed through one MCP-compatible endpoint for many agents.
- **Foundry Tools**: Prebuilt services such as Content Understanding, Speech, Translator, Language and Content Safety that do a whole job without prompt engineering.
- **Foundry User**: The role (formerly Azure AI User) that lets a principal build and test agents and call deployed models in a project.
- **Function calling**: A pattern in which the model returns a function name and arguments and the application runs the function.

## G

- **GenAI Prompt skill**: A skill that calls a chat completions model during indexing, for example to describe images.
- **generate method**: A field method that returns a value the model infers or derives from the content.
- **GPT Realtime API**: A low-latency audio API for speech-native models over WebRTC, WebSockets or SIP.
- **GPT-image series**: Azure OpenAI image generation and editing models that return images as base64 data.
- **Grounded visual question answering**: Answering only from what an image or video shows, with an explicit way to say the answer isn't visible.
- **Groundedness evaluator**: An evaluator that checks whether every claim in a response is supported by the retrieved context.
- **Grounding (Content Understanding)**: The source location of a field value, returned as page coordinates and Markdown spans.
- **Guardrail**: A named set of controls in Foundry, each pairing a risk with intervention points and an action.

## H

- **haltOnBlocklistHit**: A Content Safety setting that stops further harm analysis when a blocklist term matches.
- **Handoff orchestration**: An Agent Framework pattern in which control passes to a specialist agent that then talks to the user directly.
- **Hierarchical reduce**: Combining chunk summaries in groups and levels when they don't fit one request.
- **HNSW**: An approximate nearest-neighbour vector search algorithm that stays fast at scale.
- **Hosted agent**: Your own agent code packaged as a container and run by Foundry with a managed endpoint and Entra identity.
- **Hybrid search**: An Azure AI Search request that runs keyword and vector queries together and merges the results with Reciprocal Rank Fusion.

## I

- **Image incident**: A rapid custom category defined by example images and deployed before use.
- **Image severity scale**: The trimmed image scale of 0, 2, 4 and 6, meaning safe, low, medium and high.
- **Image verbalization**: Describing an image in text with a multimodal model so the description can be embedded and searched.
- **Image-with-text API**: The Content Safety multimodal API that analyzes an image together with its text, optionally using OCR.
- **imageAction**: The indexer setting that extracts embedded images or renders pages as images for OCR.
- **images.edit**: The images API call that changes one or more input images using a prompt and an optional mask.
- **images.generate**: The images API call that creates new images from a text prompt.
- **Index projection**: A skillset definition that writes each chunk of a source document as its own search document.
- **Indexer**: An Azure AI Search component that pulls content from a data source, optionally enriches it and writes it to an index.
- **Indirect prompt injection**: Instructions hidden in third-party content, including text inside images, that try to steer a model.
- **Inpainting**: Editing only one region of an image, marked by a mask, while leaving every other pixel unchanged.
- **input_audio**: A chat content part that sends base64 audio to an audio-capable model.
- **input_fidelity**: An image edit setting that controls how closely output matches the faces and features of input images.
- **input_file**: A Responses API content item that passes a file such as a PDF by URL or file ID.
- **input_image**: A Responses API content item that passes an image by URL, base64 data URI or file ID.
- **input_reference**: A Sora 2 parameter that supplies an image to anchor the first frame of a video.
- **Integrated vectorization**: Azure AI Search embedding documents at indexing time with a skillset and queries at search time with a vectorizer.
- **Intervention point**: The place in the request flow where a guardrail control scans content: user input, tool call, tool response or output.

## J

- **Judge model**: The model deployment an AI-assisted quality evaluator uses to score responses.

## K

- **Key phrase extraction**: An Azure Language feature that returns the main phrases of a text without categories.
- **Keyless authentication**: Calling a service with a Microsoft Entra ID token instead of an API key.
- **Knowledge base**: A Foundry IQ resource that groups knowledge sources and answers with agentic retrieval and citations.
- **knowledge_base_retrieve**: The retrieval tool a Foundry IQ knowledge base exposes on its MCP endpoint.

## L

- **Labeled sample**: A corrected example document added to a custom analyzer to improve a weak layout.
- **Lexical form**: The raw recognized words of a transcript without formatting.
- **Live Interpreter**: Real-time speech translation with open-range language detection and personal-voice output.
- **LLM Speech**: The enhanced mode of fast transcription that adds a task and prompt, such as translation.
- **locationMetadata**: A Content Understanding skill option that adds page ranges to each chunk for citation.
- **Long description**: An extended text or data table near a complex image that carries its full information.

## M

- **Magentic orchestration**: An Agent Framework pattern in which a manager plans, assigns work, tracks progress in a ledger and replans.
- **Managed compute**: Dedicated GPU virtual machines that host open-weight or custom models, billed per hour.
- **Map-reduce summarization**: Summarizing each chunk of a long document and then combining the partial summaries.
- **Mask**: A PNG the same size as the input image whose fully transparent area marks where an edit may happen.
- **MCP tool**: An agent tool that calls a remote Model Context Protocol server.
- **mcp_approval_request**: The output item that asks the application to approve or reject a pending MCP tool call.
- **Memory (Foundry Agent Service)**: Managed long-term memory that stores user profile, chat summary and procedural memories across sessions.
- **Microsoft Agent Framework**: Microsoft's framework for building agents and graph workflows of executors and edges in code.
- **Microsoft Foundry resource**: The Azure resource (kind AIServices) that holds model deployments, networking, keys and resource-level role assignments.
- **Model path**: The URL segment that names a FLUX model on the BFL API, which differs from the model ID.
- **Model router**: A deployable model that picks an underlying chat model for each prompt behind one deployment.
- **modelDeployments**: An analyze-request object that maps model names to deployments for that request only.
- **Multimodal embeddings**: Vectors that place images and text in one space so an image can be used as a query.

## N

- **Named entity recognition (NER)**: Finding mentions of entities such as people, organizations and dates in text.
- **Native blob soft delete**: A deletion detection policy that removes search documents for blobs in the soft-deleted state.
- **Neural machine translation (NMT)**: Translator's standard, character-priced translation system.
- **Null union**: A JSON Schema type such as ["string", "null"] that lets a required field be empty.

## O

- **OCR skill**: A skill that reads printed and handwritten text from extracted images.
- **On Your Data**: The retired Azure OpenAI feature that grounded chat completions through a data_sources field.
- **OpenAPI tool**: An agent tool that lets the service call a REST API described by an OpenAPI 3.0 or 3.1 specification.
- **Operation-Location**: The response header that points to the asynchronous analysis result to poll.
- **Opinion mining**: A legacy Azure Language option that links sentiment to aspects such as "battery" within each sentence.
- **Output field mapping**: An indexer mapping from an enriched node to an index field, applied after the skillset runs.

## P

- **Parent key**: The projection field that links chunks to their source document, filled automatically.
- **partial_images**: A streaming setting that sends in-progress image previews during one generation request.
- **Permission trimming**: Returning only results the asking user may see, using that user's token at query time.
- **Personal voice**: A voice that replicates a specific user from a short sample and recorded consent.
- **Phrase list**: A runtime list of words that biases speech recognition toward them without training.
- **PII detection**: An Azure Language feature that finds personal data and returns redacted text with categories and confidence scores.
- **Prebuilt NER**: Azure Language's entity recognition for predefined entity types, with no training.
- **prebuilt-digitalParse**: A Content Understanding analyzer that parses born-digital files without OCR.
- **prebuilt-documentSearch**: The Content Understanding RAG analyzer that returns Markdown, figure descriptions, analysis and a summary.
- **prebuilt-layout**: A Content Understanding analyzer that adds tables, sections, headings and figures to text extraction.
- **prebuilt-read**: A Content Understanding analyzer that returns words, paragraphs, formulas and barcode values without layout.
- **prebuilt-videoSearch**: A Content Understanding analyzer that returns described, timed video segments for retrieval.
- **previous_response_id**: The parameter that links a new Responses API call to a stored earlier response.
- **Pro mode**: A retired Content Understanding mode that existed only in the 2025-05-01-preview API.
- **Professional custom voice**: A unique brand voice built from studio-quality recordings, available by application.
- **Project connection**: A stored link from a Foundry project to another service, such as Azure AI Search, read by code at run time.
- **Prompt agent**: An agent defined only by a model, instructions and tools, run fully by Foundry.
- **Prompt caching**: Automatic reuse of the processed prefix of a recent identical prompt of at least 1,024 tokens.
- **Prompt chaining**: Splitting a task into focused model calls whose outputs feed the next step.
- **Prompt Shields**: Guardrail risks that detect user prompt attacks and document (indirect) attacks.
- **Provisioned throughput unit (PTU)**: Reserved model capacity billed per hour whether used or not.
- **Push model**: Loading documents into an index from your own code through the documents API.

## Q

- **Query rewriting**: Turning chat history and the latest message into a standalone search query before retrieval.

## R

- **Real-time recognition**: Speech SDK speech-to-text on live audio from a microphone or stream.
- **Reasoning effort**: The setting that controls how much a reasoning model thinks before answering.
- **Reasoning model**: A model that spends extra compute reasoning internally before it answers, trading speed for accuracy on multistep problems.
- **Reasoning summary**: A supported summary of how a reasoning model reached its answer.
- **Reasoning tokens**: Hidden tokens a reasoning model uses to think, billed as output and counted toward the output cap.
- **Reciprocal Rank Fusion (RRF)**: The method Azure AI Search uses to merge several ranked result lists into one.
- **recordId**: The identifier that matches each record in a custom skill response to its request.
- **Reference text pairs**: Up to five inline example pairs per target that steer LLM translation.
- **RemoteTool connection**: The project connection type an agent's MCP tool uses to reach a knowledge base endpoint.
- **require_approval**: The MCP tool setting that pauses tool calls until a person or policy approves them.
- **Response Completeness evaluator**: An evaluator that checks whether a response contains all the information in an expected answer.
- **Responses API**: The OpenAI-compatible API for stateful model calls, tools, streaming and background tasks.
- **Retrieval-augmented generation (RAG)**: Retrieving relevant content at query time and passing it to the model so answers are grounded and citable.
- **returnDetails**: An analyzer setting that adds heavier detail, such as transcript phrases and shot times, to the response.

## S

- **Scheduled evaluation**: An evaluation that runs on a fixed recurrence, often against a fixed dataset, to detect drift.
- **segmentPerPage**: A setting that makes each page its own segment when splitting a multi-document file.
- **Self-critique loop**: A pattern in which one call drafts, another critiques against criteria, and the draft is revised.
- **Semantic configuration**: The index setting that names the title, content and keyword fields the semantic ranker reads.
- **Semantic ranker**: A second-stage reranker in Azure AI Search that reorders top results by meaning.
- **Sentiment analysis**: A legacy Azure Language feature that labels text positive, negative, neutral or mixed.
- **service_tier**: A request parameter that selects priority, default, auto or flex processing on supported standard deployments.
- **Shared private link**: A private connection from Azure AI Search to a protected resource such as a storage account.
- **Skillset**: A set of enrichment skills an indexer runs over each document.
- **skipIndexingParentDocuments**: A projection mode that writes only chunk documents, without empty parent documents.
- **Small language model (SLM)**: A compact model, such as a Phi model, suited to narrow, high-volume or on-device tasks.
- **Sora 2**: The video generation model in Foundry that renders clips as asynchronous jobs.
- **Spillover**: Routing a provisioned deployment's overflow requests to a standard deployment of the same model and version.
- **Spotlighting**: An optional Prompt Shields setting that base-64 encodes delimited documents so the model trusts them less.
- **SSML**: Speech Synthesis Markup Language, which controls voice, pace, pauses, style and pronunciation.
- **Standard agent setup**: An agent setup that stores threads, files and vector stores in your own Cosmos DB, Storage and Azure AI Search resources.
- **Strict mode (function tools)**: A setting that forces a model's arguments to match a function's parameter schema exactly.
- **Strict schema**: A JSON Schema used with structured outputs in strict mode, which every response must match.
- **Structured outputs**: Constraining a model's output to a supplied JSON Schema with strict mode.
- **Supervised fine-tuning**: Training a model on approved input and output pairs to build in style and format.

## T

- **Task Adherence**: A signal that flags agent tool calls that don't match what the user asked.
- **Task Navigation Efficiency**: An agent evaluator that compares an agent's steps with labelled expected actions.
- **Temperature**: A sampling setting from 0 to 2 that controls how random a non-reasoning model's token choices are.
- **Text analysis API (Content Safety)**: The Content Safety API that returns harm severities for text and checks blocklists.
- **Text Merge skill**: A skill that inserts image text back into the document content at each image's position.
- **Tokens per minute (TPM)**: The quota unit for model deployments, held per subscription, region, model and deployment type.
- **Tool Input Accuracy**: An agent evaluator that checks whether tool parameters are grounded, typed, formatted and complete.
- **tool_choice**: The request setting that controls whether the model may, must or must not call a tool, or which one.
- **top_p**: Nucleus sampling, which limits token choice to the most likely candidates up to a cumulative probability.
- **TranslationRecognizer**: The Speech SDK class that recognizes speech and returns translations into target languages.

## V

- **v1 API**: The OpenAI-compatible Azure endpoint ending in /openai/v1/ that works with the standard OpenAI client and needs no api-version.
- **Vector store**: A Foundry-managed store of chunked, embedded files that the file search tool searches.
- **vectorFilterMode**: The query setting that applies a filter before or after vector search.
- **Vectorizer**: The setting on a vector search profile that embeds query text at search time.
- **Verbosity**: The setting that controls how long a model's visible answer is.
- **versionUpgradeOption**: The deployment property that controls when a model deployment moves to a new model version.
- **videos.create**: The call that starts a Sora 2 video generation job and returns it in the queued state.
- **videos.remix**: The call that edits a completed Sora 2 video with a new prompt while keeping its structure.
- **Virtual network injection**: Routing Foundry Agent Service outbound traffic through your own virtual network via a delegated subnet.
- **Visible watermark**: A label your application composites into an image's pixels so anyone can see it.
- **Vision-capable model**: A chat model that accepts image inputs alongside text.
- **Voice Live API**: A managed speech-to-speech API that combines recognition, a generative model and synthesis in one session.

## W

- **Word error rate (WER)**: The accuracy measure that compares recognized text with a human-labelled transcript.
- **Workload identity federation**: Keyless pipeline sign-in in which a pipeline's OIDC token is exchanged for a Microsoft Entra token.

## X

- **x-memory-user-id**: The request header that sets whose memory partition an agent reads and writes.

[← Back to the study guide](README.md)
