# Domain 2: Implement generative AI and agentic solutions (33%)

The largest AI-103 domain, and the most code-level. Items show short Python using `AIProjectClient`, the OpenAI client, the Responses API or Azure AI Search and ask which value completes it, or describe a symptom (a 404, a function call that never finishes, memories leaking between users, an empty reasoning response) and ask for the fix. Read SDK field names precisely: many distractors are real names that belong to a different API.

## 2.1 Build generative applications by using Foundry

- **Two ways to connect:**

|             | `AIProjectClient` (azure-ai-projects 2.x)                         | `OpenAI()` on the v1 API                                   |
| ----------- | ----------------------------------------------------------------- | ---------------------------------------------------------- |
| Endpoint    | `https://<resource>.services.ai.azure.com/api/projects/<project>` | `https://<resource>.openai.azure.com/openai/v1/`           |
| Reaches     | Agents, connections, deployments, datasets, evaluations           | Model deployments: responses, chat completions, embeddings |
| Auth        | **Entra ID only** (token credential); an API key fails            | API key, or a bearer token provider for keyless            |
| api-version | Handled by the SDK                                                | None needed                                                |

- `project.get_openai_client()` returns an OpenAI-compatible client with the same sign-in. Async frameworks need `azure.ai.projects.aio` **and** `azure.identity.aio`.
- Keyless v1: `api_key=get_bearer_token_provider(DefaultAzureCredential(), "https://ai.azure.com/.default")`. `base_url` must end in `/openai/v1/`.
- **Errors:** 404 on every call → wrong path or a `model` value that isn't a deployment. 401 → credential or token scope.
- **Connections at run time:** `connections.get_default(ConnectionType.AZURE_AI_SEARCH)` for "whichever search service this project uses"; `connections.get(name)` returns the endpoint without secrets; add `include_credentials=True` only when the target needs a stored key.
- **`model=` is always the deployment name.** A catalog name with no matching deployment returns 404 `DeploymentNotFound`. Discover names per environment with `project.deployments.list()` (filter by `model_name` or `model_publisher`).
- **Check the model card for the API surface:** gpt-5-codex and gpt-5.1-codex are Responses API only; partner models such as DeepSeek work through v1 chat completions; Llama-3.3-70B-Instruct lists no tool calling, so a tools array yields prose. Request settings never add a capability the card doesn't list.
- **Images and PDFs (Responses API):** `input_image` (public URL, base64 data URI, or `file_id`) and `input_file` (`file_url` or `file_id`) in the same message as `input_text`. Formats: PNG, JPEG, WebP, non-animated GIF. A local path is unreachable. `detail` low = fewest tokens; high for small text.
- **State:** responses are stored 30 days by default; chain with `previous_response_id`; `responses.delete` removes one. With `store=False`, resend output items yourself, adding `"reasoning.encrypted_content"` to `include` for reasoning models.
- **Streaming vs background:** `stream=True` fixes perceived latency (handle `response.output_text.delta`). `background=True` (requires `store=True`) returns at once with status `queued`; poll `responses.retrieve`, stop with `responses.cancel`.
- **RAG = retrieve, augment, generate**, in that order for every question.
  - **Azure OpenAI On Your Data (`data_sources`) is retired.** Current paths: a Foundry IQ knowledge base, Foundry Agent Service with Foundry IQ, or classic app-side RAG (query the index yourself, add results to the messages).
  - Grounded prompt: label chunks with source IDs and require an ID per claim; restrict to the sources with an explicit "not found" path; let the **app** map cited IDs to URLs so links are never invented.
- **Retrieval call:** `VectorizableTextQuery` (service embeds; needs a vectorizer on the field) vs `VectorizedQuery` (app supplies the vector from the **same** embedding model). A vector query always returns k neighbours, even off-topic.
- **Follow-up questions:** rewrite history plus the latest turn into a standalone query before searching. Comparison questions: one query per item, then merge.
- **Function calling loop:** model returns `function_call` (name, arguments, `call_id`) → your app runs it → send `function_call_output` with the matching `call_id`, all outputs in one follow-up request.

| Setting                                      | Effect                                         |
| -------------------------------------------- | ---------------------------------------------- |
| `tool_choice="auto"` (default)               | Model decides                                  |
| `tool_choice="required"`                     | Some tool must be called                       |
| `tool_choice="none"`                         | No tool calls; definitions stay (cache prefix) |
| `tool_choice={"type":"function","name":...}` | Forces that function                           |
| `parallel_tool_calls=False`                  | One call per turn, for dependent calls         |
| `strict` on a function                       | Arguments match the schema exactly             |

- **Pipelines:** prompt chaining makes each step testable. JSON mode guarantees valid JSON only; **structured outputs** with `strict: true` guarantee the schema.
  - Responses: `text={"format": {"type": "json_schema", "name", "schema", "strict"}}`; `responses.parse(text_format=Model)` → `output_parsed`.
  - Chat Completions: `response_format={"type": "json_schema", "json_schema": {...}}`; `chat.completions.parse` → `message.parsed`.
  - Strict rules: every property in `required`, `additionalProperties: false` on every object, optional = null union; `minLength`/`maxLength` unsupported.
- **Microsoft Agent Framework workflows** for fixed, auditable order: executors joined by edges (direct, conditional, switch-case, fan-out, fan-in), human-in-the-loop requests, and checkpoints at superstep boundaries.
- **Evaluators:**
  - AI-assisted quality (Groundedness, Relevance, Coherence, Fluency, Retrieval, Response Completeness) need a **judge deployment**.
  - Computed (F1, BLEU, ROUGE, Document Retrieval) and risk and safety evaluators need none. Groundedness Pro (preview) runs on Content Safety.
  - Groundedness catches **added** claims; Response Completeness catches **missed** points.
- **Cloud evaluation:** `evals.create` (data shape + testing criteria) then `evals.runs.create`. Rows with responses → jsonl dataset mapped with `{{item.<field>}}`. Queries only → `azure_ai_target_completions` with an `azure_ai_model` or `azure_ai_agent` target, generated text via `{{sample.output_text}}`.
- **Traps:**
  - Fine-tuning is not grounding.
  - Chat history can't fix what search already returned; rewrite the query.
  - Prompt Shields blocks at runtime; measuring injection needs the Indirect Attack evaluator.

📖 Full lesson: [AI-103: Build Generative Apps with Foundry — Models, RAG, Tools and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-generative-apps-foundry-rag-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 2.2 Build agents by using Foundry

- **A prompt agent = model deployment + instructions + tools.** Instructions carry role and scope, tool decision rules (which source first for which question) and failure guidance (admit gaps, ask for detail). Schemas live on tools, secrets in connections, and `tool_choice` is set by the app.
- **Forcing a tool call:** `tool_choice="required"` guarantees a call, not which tool. Temperature and strict mode don't force anything.
- **Too many unrelated tools on one agent** → split into specialised agents with an orchestrator.
- **Function schemas:** descriptions do most of the work (when the tool applies; each parameter's format with an example). `required` makes a field mandatory; `enum` restricts values; `additionalProperties: false` blocks extra names; `default` is only a hint. Strict mode: every property in `required`, `additionalProperties: false`, optional = `["string", "null"]`.
- **Function loop specifics:**
  - Echo `call_id`, not `id`.
  - Return every parallel output in **one** `responses.create`; one per request leaves a call pending and is rejected.
  - The portal runs agents but never executes your functions; test from code.
  - **Runs expire after 10 minutes.** Slow backends return a job ID, with a second status-check function.
- **Conversation tracking:**

| Approach                    | History lives            | Fits                                           |
| --------------------------- | ------------------------ | ---------------------------------------------- |
| Conversation object         | Service, every item      | Users returning to the same thread days later  |
| `previous_response_id`      | Chained stored responses | Simple turn chaining                           |
| `store=false` + app history | Your app only            | Policy forbids the service persisting anything |

- Past the context window, Foundry **truncates** the input silently; items stay stored. Durable facts belong in memory.
- **Memory:** memory store + memory search tool. Scope `{{$userId}}` uses the `x-memory-user-id` header if sent, else the caller's Entra tenant and object ID. A backend calling for many users with one identity **must send the header**. Settings: `user_profile_details`, `update_delay`, `default_ttl_seconds` (0 = never). TTL only works on stores created after TTL support; expiry counts from last update.
- **Azure AI Search tool:** one index per tool; `query_type` (default `vector_semantic_hybrid`), `top_k`, OData `filter` applied to every query. Citations appear only if instructions ask for them. Keyless access runs as the Foundry account's system-assigned identity, which needs **Search Index Data Contributor + Search Service Contributor** (else 403). A private search service needs standard setup with VNet injection **and** an Entra-based connection.
- **File search tool:** ingestion is asynchronous (use `upload_and_poll`). One vector store per agent and one per conversation. Conversation stores expire 7 days after last use. Supported types include PDF, DOCX, PPTX, MD, TXT, HTML, JSON and code files; not Excel.
- **OpenAPI tool:** OpenAPI 3.0 or 3.1 (convert Swagger 2.0); `operationId` of letters, `-` and `_` only; JSON request bodies. Auth: anonymous, API key (project connection + `securitySchemes`), or managed identity (assign the API's role to the project identity).
- **MCP tool:** `server_label`, `server_url`, `project_connection_id`, `require_approval`. "Invalid tool schema" usually means `anyOf`/`allOf` or multi-typed parameters on the server. Non-streaming MCP calls time out after 100 seconds.
- **Foundry toolbox:** tools defined once behind one MCP-compatible endpoint, with central credentials. Can't hold function tools; SharePoint, Bing grounding, image generation and computer use are agent-only. Developer endpoint `/toolboxes/{name}/versions/{version}/mcp`; consumer endpoint `/toolboxes/{name}/mcp` serves `default_version`. Tool search hides large tool sets behind `tool_search`/`call_tool`.
- **Multi-agent:**
  - **A2A tool:** the calling agent keeps the conversation. Enable incoming A2A on the target; grant the caller **Foundry Agent Consumer** on the target project (audience `https://ai.azure.com`). Connected Agents isn't in the new Agent Service.
  - **Agent Framework orchestrations:** Sequential, Concurrent, Handoff (specialist talks to the user directly), Group chat (manager picks the speaker), Magentic (manager plans, keeps a ledger, replans; `enable_plan_review=True`).
  - **Foundry portal workflows retire on 1 December 2026.** Move to Agent Framework workflows in code, deployed as a hosted agent; Logic Apps for a low-code designer.
- **Safeguards enforced by the platform:** MCP `require_approval`; `@tool(approval_mode="always_require")` for a specific function; `ctx.request_info(...)` + `@response_handler` for human input; checkpoints so long waits survive restarts. Slow MCP tools → background mode plus MCP tasks.
- **Agent evaluators:**

| Evaluator                  | Checks                                                 |
| -------------------------- | ------------------------------------------------------ |
| Intent Resolution          | Understood the request                                 |
| Task Adherence             | Followed rules and constraints in its instructions     |
| Task Completion            | Finished the job                                       |
| Task Navigation Efficiency | Steps vs labelled `expected_actions` (`matching_mode`) |
| Tool Call Accuracy         | Right tools, called appropriately                      |
| Tool Input Accuracy        | Parameters grounded, typed, formatted, complete        |
| Tool Call Success          | No technical errors                                    |
| Tool Output Utilization    | Used what tools returned                               |

- **Error analysis:** set `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` for tool arguments in spans; `@trace_function` records parameters regardless; pass `agent_reference` with name and id to link traces to the agent.
- **Traps:**
  - Handoff transfers the user; A2A doesn't.
  - Reusing an agent name doesn't give it memory of anyone.
  - `allowed_tools` removes tools; `require_approval` gates them.

📖 Full lesson: [AI-103: Build Foundry Agents — Tools, Memory, Multi-Agent Workflows and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-foundry-agents-tools-multi-agent/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 2.3 Optimize and operationalize generative AI systems

- **Non-reasoning sampling:** `temperature` 0–2 (around 0.2 for factual/extraction, 0.7+ for creative). `top_p` is the alternative; **change one, not both**. Penalties reduce repetition within one answer. `max_tokens` is a ceiling that truncates.
- **Reasoning models** (o-series, GPT-5 family) reject temperature, top_p, penalties, logprobs, logit_bias and `max_tokens` with HTTP 400. Output cap: `max_completion_tokens` (Chat Completions) or `max_output_tokens` (Responses). Send system **or** developer message, not both.
- **gpt-5.6 + function tools on Chat Completions** fails while reasoning is active (default medium). Fix: move to the Responses API (recommended) or set `reasoning_effort` to `none`.
- **Reasoning tokens** are hidden, billed as output and count toward the cap. A small cap can return `status: incomplete` (Responses) or empty content with `finish_reason: length`. Reserve about 25,000 tokens while learning a workload.
- **Effort vs verbosity:**
  - `reasoning.effort` / `reasoning_effort` = thinking depth (none … max, model-dependent).
  - `text.verbosity` / `verbosity` = visible answer length.
  - `none` exists from gpt-5.1; `minimal` only on original GPT-5. **gpt-5.1 defaults to none**, so upgraded code stops reasoning unless effort is set.
- **Prompt engineering:** system message; few-shot user/assistant pairs; delimiters; repeat key instructions at the end (recency bias); prime the output; break tasks down; give the model an out ("not found").
- **Chain-of-thought prompting** is for non-reasoning models (pair with a fixed final-answer line). Reasoning models get goals and constraints; to show reasoning, request `reasoning.summary` (auto, concise, detailed). Other extraction is unsupported.
- **Self-critique loops:** give the critic the same sources and explicit criteria; bound the rounds; revise only outputs that fail a fast check; critique before delivery.
- **Judge output:** `score`, `reason`, `threshold` (default 3), `label`/`passed`.
- **Custom evaluators:** code-based (`grade()` returning 0.0–1.0, sandbox, **no network**), prompt-based (rubric, not deterministic), endpoint-based (your HTTP service, for external lookups).
- **Tracing setup order:**
  1. Set `AZURE_EXPERIMENTAL_ENABLE_GENAI_TRACING=true`.
  2. `configure_azure_monitor(connection_string=project.telemetry.get_application_insights_connection_string())`.
  3. `AIProjectInstrumentor().instrument()`.
  4. Get OpenAI clients **after** instrumenting (only those get trace context injection).
  - Server-side traces for prompt agents, hosted agents and workflows are automatic once Application Insights is connected. Viewing needs **Log Analytics Reader**.
  - A span processor's `on_start` tags every span (tenant, feature).
- **Token analytics:**

| Measure            | Responses API                                  | Chat Completions                                   |
| ------------------ | ---------------------------------------------- | -------------------------------------------------- |
| Input              | `usage.input_tokens`                           | `usage.prompt_tokens`                              |
| Cached (subset)    | `usage.input_tokens_details.cached_tokens`     | `usage.prompt_tokens_details.cached_tokens`        |
| Output             | `usage.output_tokens`                          | `usage.completion_tokens`                          |
| Reasoning (subset) | `usage.output_tokens_details.reasoning_tokens` | `usage.completion_tokens_details.reasoning_tokens` |

- **Prompt caching** is automatic on supported models (Standard and Provisioned) when the request is ≥1,024 tokens and the first 1,024 match a recent request. Static content first, dynamic content last. `prompt_cache_retention` 24h on gpt-4.1; GPT-5.6+ uses `prompt_cache_options.ttl` (30m) and `prompt_cache_key` per distinct prefix.
- **Latency breakdown** from nested spans (`invoke_agent`, `chat`, `execute_tool`): fix the slowest tool first; streaming for long output; lower effort for long pre-first-token waits; parallel tool calls for independent calls; a smaller model if quality holds. More TPM quota doesn't make one request faster.
- **Safety signals:** log 400 `content_filter`, `finish_reason: content_filter`, and alert on `content_filter_error` (filter didn't run). Protect the `AppGenAIContent` table; grant **Privileged Monitoring Data Reader** to those who must read content.
- **Orchestration:**
  - **Model router:** Balanced / Quality / Cost; subsets; response `model` field shows which model answered; can't include your own fine-tuned deployments.
  - **Classifier routing:** your categories, auditable, can reach specific deployments.
  - **Cascade:** cheap model first, escalate failures detected by a check.
  - **Hybrid LLM + rules:** the model turns unstructured input into structured data; deterministic code applies thresholds and mandatory outcomes.
- **Traps:**
  - `max_output_tokens` is a spend bound, not a length control.
  - Turning effort up or tracing on doesn't reveal reasoning.
  - A rule in the system prompt is still probabilistic.

📖 Full lesson: [AI-103: Optimize and Operationalize Generative AI — Parameters, Reflection, Tracing and Model Routing](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-optimize-operationalize-generative-ai-systems/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

[← Back to the study guide](../README.md)
