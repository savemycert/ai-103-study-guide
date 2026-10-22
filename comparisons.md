# AI-103 Commonly Confused Services and Concepts

Side-by-side comparisons of the AI-103 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Plan and manage an Azure AI solution](#domain-1-plan-and-manage-an-azure-ai-solution)
- [Domain 2: Implement generative AI and agentic solutions](#domain-2-implement-generative-ai-and-agentic-solutions)
- [Domain 3: Implement computer vision solutions](#domain-3-implement-computer-vision-solutions)
- [Domain 4: Implement text analysis solutions](#domain-4-implement-text-analysis-solutions)
- [Domain 5: Implement information extraction solutions](#domain-5-implement-information-extraction-solutions)

## Domain 1: Plan and manage an Azure AI solution

### RAG vs Fine-tuning vs Structured outputs

|               | RAG                                               | Fine-tuning                                         | Structured outputs                     |
| ------------- | ------------------------------------------------- | --------------------------------------------------- | -------------------------------------- |
| Fixes         | Missing, private or changing knowledge            | Wrong style, tone or house format                   | Output that must match a JSON schema   |
| How           | Retrieves chunks at query time and passes them in | Retrains the model on approved examples             | Constrains generation to a schema      |
| Citations     | Yes, each chunk carries its source                | No                                                  | No                                     |
| Stays current | Yes, as soon as content is indexed                | No, goes stale when content changes                 | Not about content                      |
| Exam cue      | "Documents change weekly", "cite sources"         | "Retrieval is fine but drafts ignore the structure" | "Downstream system needs fixed fields" |

**Remember:** diagnose the gap first. Knowledge points to RAG, style points to fine-tuning, shape points to structured outputs.

### Hybrid search vs Semantic ranker

|                    | Hybrid search                                          | Semantic ranker                                               |
| ------------------ | ------------------------------------------------------ | ------------------------------------------------------------- |
| What it is         | Keyword + vector queries in one request, merged by RRF | Second-stage reranking of top results by meaning              |
| Finds new results? | Yes                                                    | No, only reorders what the first stage returned               |
| Setup              | Send `search_text` and `vector_queries`                | Semantic configuration on the index + `query_type="semantic"` |
| Exam cue           | "Exact part numbers and paraphrased questions"         | "Right passage found but ranked too low"                      |

**Remember:** hybrid changes what is found; the semantic ranker changes the order.

### Foundry IQ knowledge base vs Azure AI Search tool vs File search vs Memory

|           | Foundry IQ knowledge base                     | Azure AI Search tool           | File search tool           | Memory                             |
| --------- | --------------------------------------------- | ------------------------------ | -------------------------- | ---------------------------------- |
| Source    | Curated content across several sources        | One existing index, as-is      | Files uploaded in the chat | Facts learned about a user         |
| Retrieval | Agentic: several planned subqueries           | Exactly one index per tool     | Vector store search        | Memory search tool                 |
| Extras    | Permission-aware, cited, shared by agents     | No new knowledge resource      | For documents in that chat | Scoped per user with `{{$userId}}` |
| Exam cue  | "Many sources, user permissions, many agents" | "Index another team maintains" | "User attaches a PDF"      | "Remember preferences next week"   |

**Remember:** match the service to where the information comes from.

### OpenAPI tool vs Function calling vs MCP tool

|                         | OpenAPI tool                             | Function calling                            | MCP tool                              |
| ----------------------- | ---------------------------------------- | ------------------------------------------- | ------------------------------------- |
| Who runs it             | The service calls your REST API          | Your application runs the function          | The service calls a remote MCP server |
| Needs                   | OpenAPI 3.0/3.1 spec, reachable endpoint | App code to execute and return output       | Server label and URL                  |
| Guardrail tool controls | Supported                                | Not on the moderation-supported list        | Not supported                         |
| Exam cue                | "API already reachable over HTTP"        | "Logic must not be exposed on any endpoint" | "Vendor exposes tools via MCP"        |

**Remember:** if policy forbids exposing the logic, only function calling works.

### Prompt agent vs Hosted agent vs Responses API

|                    | Prompt agent               | Hosted agent                                | Responses API (ephemeral agent)      |
| ------------------ | -------------------------- | ------------------------------------------- | ------------------------------------ |
| You provide        | Model, instructions, tools | Your framework code as a container          | Agent definition inside your app     |
| Who runs it        | Foundry, fully managed     | Foundry (endpoint, scaling, Entra identity) | Your own app, calling Foundry        |
| Persisted resource | Yes                        | Yes, immutable versions                     | No                                   |
| Exam cue           | "No code to maintain"      | "LangGraph code, don't want to run AKS"     | "Agent code already runs in our app" |

**Remember:** moving code into Foundry is a hosted agent; keeping it in your app is the Responses API.

### Global vs Data Zone vs Standard (geography) deployments

|                             | Global                             | Data Zone                     | Standard / Regional Provisioned  |
| --------------------------- | ---------------------------------- | ----------------------------- | -------------------------------- |
| Where prompts are processed | Any Azure region                   | A multi-country zone (EU, US) | The deployment's Azure geography |
| Default quota               | Highest                            | Between the two               | Lowest                           |
| Exam cue                    | "Most capacity, no residency rule" | "EU-only, most quota"         | "Must stay in Switzerland"       |

**Remember:** the deployment type, not the resource region, decides where prompts are processed.

### Standard vs Provisioned vs Batch vs Developer

|          | Standard         | Provisioned (PTU)                   | Batch                                   | Developer                          |
| -------- | ---------------- | ----------------------------------- | --------------------------------------- | ---------------------------------- |
| Billing  | Per token        | Per hour, used or not               | About 50% below Global Standard         | Low cost                           |
| Latency  | Best effort      | Predictable                         | 24-hour target, asynchronous            | No SLA                             |
| Quota    | Shared TPM pool  | Reserved PTUs                       | Separate enqueued-token quota           | —                                  |
| Exam cue | "Bursty traffic" | "Steady volume, consistent latency" | "Overnight job, keep online quota free" | "Quick test of a fine-tuned model" |

**Remember:** Developer deployments delete themselves after 24 hours, so never point an app at one.

### Basic vs Standard agent setup

|                | Basic setup                 | Standard setup                                                 |
| -------------- | --------------------------- | -------------------------------------------------------------- |
| Agent state    | Microsoft-managed resources | Your Cosmos DB (threads), Storage (files), AI Search (vectors) |
| Data ownership | Microsoft-managed           | Your tenant                                                    |
| Private search | Can't reach it              | With VNet injection                                            |
| Switch later   | Not on an existing project  | Create a new project with the right capability settings        |

**Remember:** a customer-managed key encrypts data but doesn't move it into your resources.

### Groundedness vs Relevance vs Response Completeness

|               | Groundedness                  | Relevance         | Response Completeness       |
| ------------- | ----------------------------- | ----------------- | --------------------------- |
| Compares      | Response vs retrieved context | Response vs query | Response vs expected answer |
| Ground truth? | No                            | No                | Yes                         |
| Catches       | Fabricated claims             | Off-topic answers | Missing key points          |

**Remember:** an answer can be relevant and still invent facts; only Groundedness checks it against the context.

### Guardrail blocking levels: Low vs Medium vs High

|              | Low                | Medium          | High                 |
| ------------ | ------------------ | --------------- | -------------------- |
| Blocks       | High severity only | Medium and high | Low, medium and high |
| Lets through | Low and medium     | Low             | Safe only            |

**Remember:** the level names how strict the filter is, so High is the strictest.

### User prompt attack vs Document attack

|            | User prompt attack  | Document (indirect) attack                                  |
| ---------- | ------------------- | ----------------------------------------------------------- |
| Source     | Text the user types | Instructions hidden in documents or tool results            |
| Default    | On                  | Off                                                         |
| Scanned at | User input          | Delimited documents at user input; tool response for agents |

**Remember:** undelimited documents look like user input, so document attack detection never sees them.

## Domain 2: Implement generative AI and agentic solutions

### AIProjectClient vs OpenAI() on the v1 API

|          | AIProjectClient                                 | OpenAI() v1 client                 |
| -------- | ----------------------------------------------- | ---------------------------------- |
| Endpoint | `…services.ai.azure.com/api/projects/<project>` | `…openai.azure.com/openai/v1/`     |
| Reaches  | Agents, connections, deployments, evaluations   | Model deployments only             |
| Auth     | Entra ID only                                   | API key or bearer token provider   |
| Exam cue | "Read the project's default search connection"  | "Plain OpenAI SDK, no api-version" |

**Remember:** `get_openai_client()` gives you the second from the first with the same sign-in.

### VectorizableTextQuery vs VectorizedQuery

|          | VectorizableTextQuery                    | VectorizedQuery                               |
| -------- | ---------------------------------------- | --------------------------------------------- |
| You pass | The question text                        | A vector your app computed                    |
| Requires | A vectorizer on the index's vector field | The same embedding model that built the index |

**Remember:** matching dimensions are not enough; the embedding model must match.

### JSON mode vs Structured outputs (strict)

|              | JSON mode (`json_object`) | Structured outputs (`json_schema`, strict)                                       |
| ------------ | ------------------------- | -------------------------------------------------------------------------------- |
| Guarantees   | Valid JSON syntax         | The exact schema: fields, types, enums                                           |
| Schema rules | None                      | All properties required, `additionalProperties: false`, null unions for optional |

**Remember:** JSON mode can still drop or rename fields.

### Streaming vs Background mode

|            | Streaming (`stream=True`)           | Background mode (`background=True`)         |
| ---------- | ----------------------------------- | ------------------------------------------- |
| Solves     | Perceived latency                   | Tasks that outlive an HTTP connection       |
| Connection | Held open                           | Released at once; poll `responses.retrieve` |
| Needs      | Handle `response.output_text.delta` | `store=True`                                |

**Remember:** neither extends the 10-minute agent run expiry.

### Conversation vs previous_response_id vs store=false

|              | Conversation object           | `previous_response_id`   | `store=false` + app history |
| ------------ | ----------------------------- | ------------------------ | --------------------------- |
| History held | Service, every item           | Chained stored responses | Your app only               |
| Fits         | Return to a thread days later | Simple chaining          | Nothing may be persisted    |

**Remember:** only `store=false` satisfies a "persist nothing" rule.

### tool_choice="required" vs parallel_tool_calls=False vs strict

|          | `tool_choice="required"`    | `parallel_tool_calls=False`          | `strict=True`                   |
| -------- | --------------------------- | ------------------------------------ | ------------------------------- |
| Controls | Whether a tool is called    | How many calls per turn              | Argument shape                  |
| Use for  | A lookup must always happen | Second call needs the first's result | Arguments must match the schema |

**Remember:** none of these three picks between two similar tools; clear descriptions and a precedence rule in the instructions do (or name one function in `tool_choice` to force it).

### A2A tool vs Handoff orchestration

|                       | A2A tool                                                  | Handoff (Agent Framework)                          |
| --------------------- | --------------------------------------------------------- | -------------------------------------------------- |
| Who talks to the user | The calling agent                                         | The specialist agent, directly, over several turns |
| Setup                 | Incoming A2A on target; Foundry Agent Consumer for caller | Orchestration in code                              |

**Remember:** handoff transfers the user; A2A delegates a task and returns.

### Sequential vs Concurrent vs Group chat vs Magentic

|         | Sequential                      | Concurrent                  | Group chat                                 | Magentic                                |
| ------- | ------------------------------- | --------------------------- | ------------------------------------------ | --------------------------------------- |
| Pattern | Fixed order, chained output     | Parallel on the same input  | Shared conversation, manager picks speaker | Manager plans, tracks a ledger, replans |
| Fits    | Extract → translate → summarise | Independent analyses merged | Drafting and review                        | Open-ended problems                     |

**Remember:** Magentic is for when the steps aren't known in advance.

### allowed_tools vs require_approval vs Task Adherence

|          | `allowed_tools`              | `require_approval`                  | Task Adherence                           |
| -------- | ---------------------------- | ----------------------------------- | ---------------------------------------- |
| Does     | Removes tools from the agent | Pauses allowed calls for a decision | Flags calls that don't match the request |
| Enforced | By the service               | By the service                      | Signal for blocking or escalation        |

**Remember:** `{"never": [...]}` keeps future tools gated; `{"always": [...]}` lets them through.

### approval_mode="always_require" vs request_info vs Checkpoints

|         | `@tool(approval_mode="always_require")` | `ctx.request_info(...)`      | Checkpoints                        |
| ------- | --------------------------------------- | ---------------------------- | ---------------------------------- |
| Purpose | Approve a specific function call        | Ask a person for information | Survive restarts during long waits |

**Remember:** approvals decide whether a step runs; checkpoints make the wait durable.

### Tool Input Accuracy vs Tool Output Utilization vs Task Adherence (evaluators)

|                    | Tool Input Accuracy                    | Tool Output Utilization                  | Task Adherence                           |
| ------------------ | -------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Failure it catches | Wrong type, format or extra parameters | Answer ignores or misquotes tool results | Answer breaks a rule in the instructions |

**Remember:** read the failing step, then pick the evaluator for that step.

### Temperature vs top_p vs Reasoning effort vs Verbosity

|           | `temperature`       | `top_p`                       | Reasoning effort                        | Verbosity                      |
| --------- | ------------------- | ----------------------------- | --------------------------------------- | ------------------------------ |
| Parameter | `temperature` (0–2) | `top_p` (0–1)                 | `reasoning.effort` / `reasoning_effort` | `text.verbosity` / `verbosity` |
| Controls  | Randomness          | Candidate pool by probability | Thinking depth                          | Visible answer length          |

**Remember:** change temperature or top_p, not both; reasoning models reject both.

### Model router vs Classifier routing vs Cascade

|                             | Model router             | Classifier routing                       | Cascade                                     |
| --------------------------- | ------------------------ | ---------------------------------------- | ------------------------------------------- |
| Who picks                   | The platform, per prompt | Your classifier or rules                 | Cheap model first, check escalates failures |
| Reaches custom deployments? | No                       | Yes                                      | Yes                                         |
| Exam cue                    | "No routing code"        | "Auditable categories, fine-tuned model" | "Most requests easy, failures detectable"   |

**Remember:** when routing must be auditable or reach your own deployment, own the routing.

## Domain 3: Implement computer vision solutions

### images.generate vs images.edit vs Mask-based inpainting

|          | `images.generate`      | `images.edit` (no mask)     | `images.edit` with mask                       |
| -------- | ---------------------- | --------------------------- | --------------------------------------------- |
| Input    | Text prompt            | Up to 16 images + prompt    | Image + PNG mask + prompt                     |
| Changes  | Creates a new image    | Whatever the prompt affects | Only the fully transparent region             |
| Format   | JSON                   | multipart/form-data         | multipart/form-data                           |
| Exam cue | "From a written brief" | "Restyle the whole photo"   | "Replace only the sofa, keep everything else" |

**Remember:** only a mask confines an edit; colour in a mask marks nothing.

### quality vs Streaming partial images vs output_compression

|                  | Lower `quality`  | `stream` + `partial_images` | `output_compression` |
| ---------------- | ---------------- | --------------------------- | -------------------- |
| Effect           | Generates faster | Shows previews sooner       | Smaller JPEG file    |
| Finishes sooner? | Yes              | No                          | No                   |

**Remember:** slow generation is a quality problem; a blank page is a streaming problem.

### Image API vs BFL provider API (FLUX)

|            | Image API (`/openai/v1/images/...`) | BFL provider API                                              |
| ---------- | ----------------------------------- | ------------------------------------------------------------- |
| Models     | FLUX.1-Kontext-pro, FLUX-1.1-pro    | All FLUX models, including FLUX.2-pro and FLUX.2-flex         |
| Parameters | OpenAI-style                        | `seed`, `guidance`, `steps`, `aspect_ratio` (model-dependent) |
| Address    | Model value                         | Model path (`flux-2-pro`), not model ID                       |

**Remember:** a fixed seed means the BFL route.

### videos.create vs videos.remix vs input_reference

|             | `videos.create` | `videos.remix`                     | `videos.create` + `input_reference` |
| ----------- | --------------- | ---------------------------------- | ----------------------------------- |
| Starts from | A prompt        | A completed video                  | A still image as the first frame    |
| Keeps       | Nothing         | Structure, motion, framing, timing | Only the first frame                |

**Remember:** one clear adjustment per remix.

### Multimodal chat model vs Azure Content Understanding

|        | Multimodal chat model                | Content Understanding analyzer            |
| ------ | ------------------------------------ | ----------------------------------------- |
| Output | Free text controlled by instructions | The same schema of fields every time      |
| Fits   | Captions, open questions, alt text   | Repeatable structured extraction at scale |
| Video  | A handful of images per request      | Whole videos, timed segments              |

**Remember:** conversation about an image is a chat model; the same fields from every file is Content Understanding.

### detail low vs high

|            | `low`                         | `high`                                 |
| ---------- | ----------------------------- | -------------------------------------- |
| Model sees | One 512 x 512 view            | Overview plus detailed 512 x 512 tiles |
| Fits       | Dominant subject, rough class | Small print, handwriting, part numbers |
| Cost       | Fewest tokens                 | More tokens and latency                |

**Remember:** detail changes input resolution, never answer length.

### enableSegment false vs true (video)

|        | `enableSegment: false`            | `enableSegment: true` + `contentCategories`       |
| ------ | --------------------------------- | ------------------------------------------------- |
| Result | One value per field for the video | Fields per segment, each with start and end times |
| Fits   | One verdict per clip              | One record per product demo or agenda item        |

**Remember:** video analyzers accept only one content category.

### Standard analyzer vs Agentic mode

|            | Standard analyzer               | Agentic mode (pro mode's successor)         |
| ---------- | ------------------------------- | ------------------------------------------- |
| Modalities | Documents, images, audio, video | Document analyzers only                     |
| Fits       | Values stated or visible        | Values derived across a document            |
| API        | GA and preview                  | `2026-06-01-preview`, `workflow: "agentic"` |

**Remember:** a photo workload always stays on a standard analyzer.

### Analyze Image vs Image-with-text (enableOcr) vs Analyze Text

|        | Analyze Image       | Image-with-text API                         | Analyze Text                 |
| ------ | ------------------- | ------------------------------------------- | ---------------------------- |
| Judges | Visual content only | Visuals plus up to 1,000 characters of text | Text up to 10,000 characters |
| Fits   | Plain photos        | Memes, captioned images                     | Long extracted text          |

**Remember:** a harmless photo with a hateful caption passes Analyze Image.

### Content Safety harm APIs vs Prompt Shields

|         | Harm APIs                         | Prompt Shields                       |
| ------- | --------------------------------- | ------------------------------------ |
| Detects | Hate, sexual, violence, self-harm | Instructions trying to steer a model |
| Returns | Severities                        | `attackDetected` Booleans            |

**Remember:** a quiet "approve this claim" instruction has no harm severity at all.

### Visible watermark vs Content Credentials

|          | Visible watermark | Content Credentials                |
| -------- | ----------------- | ---------------------------------- |
| Added by | Your application  | The service, automatically         |
| Lives    | In the pixels     | A signed C2PA manifest on the file |
| Seen     | By anyone         | With a verification tool           |

**Remember:** a label people must see has to be in the pixels.

### Custom categories (rapid) vs Custom categories (standard) vs Blocklists

|          | Rapid image incident                   | Standard custom categories          | Blocklists       |
| -------- | -------------------------------------- | ----------------------------------- | ---------------- |
| Images?  | Yes                                    | No, text only                       | No, text only    |
| Training | None; up to 1,000 samples, then deploy | Trained model (retired 1 Sept 2026) | Exact term match |

**Remember:** a new symbol needs a deployed rapid image incident.

## Domain 4: Implement text analysis solutions

### Prebuilt NER vs Custom NER vs Prompted model with a strict schema

|               | Prebuilt NER                   | Custom NER                                            | Prompted model + strict schema              |
| ------------- | ------------------------------ | ----------------------------------------------------- | ------------------------------------------- |
| Categories    | Standard types                 | Your own                                              | Anything you can describe                   |
| Labelled data | None                           | Required                                              | None                                        |
| Offsets       | Yes                            | Yes                                                   | Not reliable                                |
| Exam cue      | "People, organizations, dates" | "Audit needs exact spans, retrain as categories grow" | "Own categories, no labels, tight deadline" |

**Remember:** the three deciding facts are category type, labels and the need for offsets.

### Azure Language sentiment vs Language model

|         | Azure Language sentiment / opinion mining  | Language model with a schema |
| ------- | ------------------------------------------ | ---------------------------- |
| Status  | Legacy, for existing apps                  | Recommended for new builds   |
| Labels  | Fixed (positive, negative, neutral, mixed) | Any, including tone          |
| Sarcasm | Scores literal wording                     | Reads context                |

**Remember:** `show_opinion_mining=True` is the smallest change for an existing app needing per-aspect sentiment.

### Content Safety text analysis vs Model guardrails vs PII detection

|         | Content Safety text analysis     | Deployment guardrails               | Azure Language PII detection          |
| ------- | -------------------------------- | ----------------------------------- | ------------------------------------- |
| Detects | Harm categories, blocklist terms | Harm, attacks, PII on model traffic | Personal data                         |
| Sees    | Any text you send                | Only that deployment's traffic      | Any text you send                     |
| Returns | Severities                       | Blocks or annotations               | Redacted text + category + confidence |

**Remember:** if no model is in the path, a guardrail never sees the text.

### General NMT vs LLM translation vs Custom Translator

|                  | General NMT             | LLM translation   | Custom Translator           |
| ---------------- | ----------------------- | ----------------- | --------------------------- |
| `deploymentName` | Omitted or `general`    | An LLM deployment | The model's category ID     |
| Tone and gender  | No                      | Yes               | No                          |
| Exam cue         | "Lowest cost at volume" | "Formal register" | "Our terminology, NMT only" |

**Remember:** having a GPT deployment changes nothing unless the target names it, and LLM translation isn't available behind a private endpoint.

### Adaptive dataset vs Reference text pairs

|            | Adaptive custom translation dataset | Reference text pairs        |
| ---------- | ----------------------------------- | --------------------------- |
| Size       | Large glossary, indexed in minutes  | Up to five pairs per target |
| Precedence | Ignored when pairs are supplied     | Overrides the dataset       |

**Remember:** to add a term and keep the dataset, add it to the dataset.

### Instructions + examples vs Strict schema vs Fine-tuning

|         | Instructions and few-shot   | Strict schema                | Supervised fine-tuning                    |
| ------- | --------------------------- | ---------------------------- | ----------------------------------------- |
| Changes | Rules, register, edge cases | Guaranteed fields and values | Built-in style and format                 |
| Doesn't | Guarantee structure         | Change style                 | Add fresh facts or quick taxonomy updates |

**Remember:** fine-tune only when long per-call examples are the cost problem.

### Real-time vs Fast vs Batch transcription

|              | Real-time (Speech SDK) | Fast transcription | Batch transcription |
| ------------ | ---------------------- | ------------------ | ------------------- |
| Audio        | Live                   | One file           | Many stored files   |
| Answer       | Streaming              | Synchronous        | Asynchronous, poll  |
| Custom model | Via custom endpoint    | No                 | Referenced directly |
| Lexical form | Yes (detailed output)  | No (display only)  | Yes                 |

**Remember:** fast transcription has no custom-model option.

### Phrase list vs Custom speech model

|                 | Phrase list                                      | Custom speech model                    |
| --------------- | ------------------------------------------------ | -------------------------------------- |
| Setup           | Runtime, no training                             | Data, training, testing, deployment    |
| Fixes           | Vocabulary                                       | Vocabulary, accents, noise, formatting |
| Doesn't work in | Batch; whisper / gpt-4o-transcribe in Voice Live | Fast transcription, LLM Speech         |

**Remember:** at a couple of thousand phrases, move to custom speech.

### SSML elements vs Custom lexicon

|       | `<sub>`, `<say-as>`, `<phoneme>` | Custom lexicon (PLS)                        |
| ----- | -------------------------------- | ------------------------------------------- |
| Scope | One place in one document        | Every reply that uses it                    |
| Notes | Inline markup                    | Case-sensitive, one locale, hosted at a URL |

**Remember:** recognition-side fixes never change how a voice pronounces a word.

### Professional custom voice vs Personal voice

|                 | Professional custom voice       | Personal voice                     |
| --------------- | ------------------------------- | ---------------------------------- |
| Purpose         | One unique brand voice          | A specific user's own voice        |
| Data            | Studio recordings from a talent | Short sample plus recorded consent |
| Voice Live type | `azure-custom` + `endpoint_id`  | `azure-personal`                   |

**Remember:** a custom speech model improves recognition; it is not a voice.

### Voice Live vs GPT Realtime API vs Speech SDK chain

|           | Voice Live API                                       | GPT Realtime API                       | Speech SDK chain        |
| --------- | ---------------------------------------------------- | -------------------------------------- | ----------------------- |
| You build | One managed session with noise, echo, turn detection | Session with a gpt-realtime deployment | All the wiring yourself |
| Fits      | Least effort voice agent, including a Foundry agent  | Speech-native model directly           | Full control            |

**Remember:** Voice Live agent mode requires Entra ID.

### Speech SDK translation vs LLM Speech vs Whisper translation

|         | Speech SDK translation recognizer | LLM Speech (`task: translate`) | Whisper audio translation |
| ------- | --------------------------------- | ------------------------------ | ------------------------- |
| Targets | Several language codes per pass   | A chosen target language       | English only              |
| Mode    | Real-time                         | One synchronous call per file  | Per file                  |

**Remember:** transcribe-then-translate keeps an approved transcript between the steps.

## Domain 5: Implement information extraction solutions

### Indexer (pull) vs Push model

|           | Indexer                                             | Push model                        |
| --------- | --------------------------------------------------- | --------------------------------- |
| How       | Service pulls from a supported source on a schedule | Your code calls the documents API |
| Skillsets | Yes                                                 | No, you enrich before pushing     |
| Exam cue  | "No upload code"                                    | "Unsupported source"              |

**Remember:** change detection on blobs is automatic; deletion detection is not.

### fieldMappings vs outputFieldMappings

|        | `fieldMappings`                | `outputFieldMappings`   |
| ------ | ------------------------------ | ----------------------- |
| Runs   | During cracking, before skills | After the skillset      |
| Source | Data source fields             | Enriched document nodes |

**Remember:** a skill output in `fieldMappings` silently stays empty.

### Native blob soft delete vs Soft delete column

|        | Native blob soft delete                                      | Soft delete column                      |
| ------ | ------------------------------------------------------------ | --------------------------------------- |
| How    | Indexer sees soft-deleted blobs                              | Files flagged with a marker value first |
| Limits | Not with blob versioning; retention must exceed the interval | Relies on everyone flagging             |

**Remember:** either policy must exist from the first run.

### Content Understanding skill vs Document Layout skill

|        | Content Understanding skill      | Document Layout skill |
| ------ | -------------------------------- | --------------------- |
| Tables | Markdown; cross-page tables kept | Plain text            |
| Chunks | Built in, can span pages         | Within a page         |
| Status | Recommended for new skillsets    | Existing pipelines    |

**Remember:** both need `allowSkillsetToReadFileData: true` for `file_data`.

### OCR skill vs Image Analysis skill vs Text Merge skill

|      | OCR skill                          | Image Analysis skill           | Text Merge skill                    |
| ---- | ---------------------------------- | ------------------------------ | ----------------------------------- |
| Does | Reads printed and handwritten text | Describes what a picture shows | Inserts image text into the content |

**Remember:** scans need `imageAction`, OCR and Text Merge before chunking.

### Image verbalization vs Multimodal embeddings

|                | Image verbalization (GenAI Prompt skill) | Multimodal embeddings |
| -------------- | ---------------------------------------- | --------------------- |
| Good for       | Diagrams the model must explain and cite | Visual similarity     |
| Image as query | No                                       | Yes                   |
| Indexing cost  | An LLM call per image                    | No LLM at indexing    |

**Remember:** any text-only stage rules out searching by photo.

### preFilter vs postFilter

|      | `preFilter` (default)         | `postFilter`                           |
| ---- | ----------------------------- | -------------------------------------- |
| When | During graph traversal        | After each shard's unfiltered top k    |
| Risk | More CPU on selective filters | Few or no results on selective filters |

**Remember:** vector fields can't be filterable; filter on a nonvector field.

### Azure AI Search tool vs Knowledge base MCP endpoint

|               | Azure AI Search tool                                       | Foundry IQ knowledge base over MCP     |
| ------------- | ---------------------------------------------------------- | -------------------------------------- |
| Sources       | One index per tool                                         | Several knowledge sources              |
| Connection    | Search connection, Entra or key                            | RemoteTool with ProjectManagedIdentity |
| Identity role | Search Index Data Contributor + Search Service Contributor | Search Index Data Reader               |

**Remember:** per-user trimming needs the user's own token at query time.

### Content Understanding vs Document Intelligence

|         | Content Understanding                                | Document Intelligence                     |
| ------- | ---------------------------------------------------- | ----------------------------------------- |
| Fits    | Unstructured documents, zero-shot fields, RAG output | Standard forms; labelled structured forms |
| Offline | No                                                   | Containers for on-premises                |

**Remember:** an air-gapped site points to Document Intelligence containers.

### prebuilt-read vs prebuilt-layout vs prebuilt-digitalParse vs prebuilt-documentSearch

|                  | read           | layout                         | digitalParse                   | documentSearch                             |
| ---------------- | -------------- | ------------------------------ | ------------------------------ | ------------------------------------------ |
| Output           | Text, barcodes | Plus tables, headings, figures | Born-digital parsing, metadata | Markdown + figures + annotations + summary |
| Scans            | Yes            | Yes                            | No                             | Yes                                        |
| Generative model | No             | No                             | No                             | Yes                                        |

**Remember:** pick the cheapest analyzer that meets the requirement.

### extract vs classify vs generate

|         | `extract`        | `classify`               | `generate`                        |
| ------- | ---------------- | ------------------------ | --------------------------------- |
| Returns | Value as printed | One value from an `enum` | A value the model infers          |
| Example | Policy number    | Document type            | Due date from invoice date + term |

**Remember:** a field a downstream system groups by belongs in classify.

### source vs spans

|          | `source`                       | `spans`                           |
| -------- | ------------------------------ | --------------------------------- |
| Contains | Page number + bounding polygon | Offset + length in the markdown   |
| Use      | Draw a box on the page         | Highlight or cite in the markdown |

**Remember:** same value, visual vs logical location.

### Figure description vs Figure analysis

|         | `enableFigureDescription`          | `enableFigureAnalysis`                    |
| ------- | ---------------------------------- | ----------------------------------------- |
| Output  | Short natural-language description | Chart data (Chart.js), diagrams (Mermaid) |
| Default | Off                                | Off                                       |

**Remember:** descriptions summarise; analysis keeps the values and branches.

### tableFormat html vs markdown

|              | `html` (default)          | `markdown` |
| ------------ | ------------------------- | ---------- |
| Merged cells | Kept with rowspan/colspan | Flattened  |

**Remember:** two-level headers need html tables.

[← Back to the study guide](README.md)
