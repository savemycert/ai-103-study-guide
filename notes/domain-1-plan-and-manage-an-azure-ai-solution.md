# Domain 1: Plan and manage an Azure AI solution (28%)

The second-largest AI-103 domain. Questions are architecture and operations decisions in Microsoft Foundry: which model, tool or retrieval method fits a requirement; which deployment type keeps prompts where a rule says they must be processed; how to fix throttling, cost and monitoring gaps; how to make access keyless and private; and which guardrail, evaluator or approval control enforces responsible AI. Most items hinge on one constraint, such as least privilege, no stored keys, no code changes or lowest cost.

## 1.1 Choose the appropriate Foundry services for generative AI and agents

- **Pick the model by input → output first, then by reasoning difficulty:**

| Model type                 | In → out                         | Choose it when                                                        |
| -------------------------- | -------------------------------- | --------------------------------------------------------------------- |
| LLM chat model             | Text → text                      | Open-ended generation, broad knowledge, complex instructions          |
| Small language model (SLM) | Text → text                      | Narrow task at high volume, low latency or cost, or on-device         |
| Reasoning model            | Text → text after internal steps | Multistep logic or many interacting rules, where accuracy beats speed |
| Multimodal (vision) chat   | Text + image → text              | Free-form questions about a photo, screenshot or chart                |
| Image generation model     | Text (± image) → image           | Creating new pictures from a written brief                            |
| Embedding model            | Text → vector                    | Vector search, similarity, clustering; it never chats                 |

- **Reasoning model** fixes wrong conclusions when the right facts are already in context. It does not fix missing or stale facts (that is grounding), and it is slower and dearer per request.
- **Cost and location:** choose the cheapest model that meets the measured accuracy bar. A fine-tuned small model can beat a large prompted model on running cost at high volume. **Foundry Local** runs SLMs (typically Phi) on a Windows, macOS or Linux device for offline use, on-device data or no per-token charges. Every cloud deployment type and model router needs the network.
- **Model router:** one deployment that picks an underlying chat model per prompt. Routing modes are Balanced (default), Cost and Quality. A **model subset** limits the pool and is also the failover set. Its effective context window is the **smallest** model's, so intermittent context-length errors on long prompts are fixed with a subset of long-context models.
- **Prefer a prebuilt Foundry Tool when it does the whole job:**

| Requirement                                             | Foundry Tool                                           |
| ------------------------------------------------------- | ------------------------------------------------------ |
| Same fields from many layouts with per-field confidence | Azure Content Understanding (analyzer + field schema)  |
| Live speech-to-text with domain vocabulary              | Azure Speech with a custom speech model or phrase list |
| Translate Word/PDF files keeping layout                 | Azure Translator document translation                  |
| Find and mask PII                                       | Azure Language PII detection                           |
| Detect harmful content or prompt attacks                | Azure AI Content Safety (guardrails in Foundry)        |

- Content Understanding = repeatable schema extraction (documents, images, audio and video files in batch). A multimodal chat model = open-ended conversation about an image. Live streaming speech is Azure Speech.
- **Grounding choice by gap:** missing or changing knowledge with citations → **RAG**; facts right but style or format wrong → **fine-tuning**; fixed JSON shape → **structured outputs**; recent public information → a **web search** grounding tool.
- **Retrieval in Azure AI Search:**
  - Keyword (BM25) is strong on exact identifiers, weak on paraphrase. Vector is the reverse.
  - **Hybrid** = `search_text` plus `vector_queries` in one request, merged with Reciprocal Rank Fusion (RRF). Default for RAG.
  - **Semantic ranker** reorders the top results by meaning. It needs a semantic configuration on the index plus `query_type="semantic"`. Adding it is an index update, no rebuild or re-embedding. It cannot find what the first stage missed.
- **Integrated vectorization** needs both halves: an indexer skillset (Text Split + embedding skill) for documents, and a **vectorizer** on the vector profile for queries.
- **Chunking:** Text Split for plain text (add overlap when an idea is cut between chunks). Document Layout skill for structure-aware chunking of manuals and reports. OCR extracts text from images; it doesn't choose chunk boundaries.
- **Changing embedding models means re-embedding every document**, even when dimension counts match. Vectors from different models are not comparable.
- **Classic RAG vs agentic retrieval:** classic = one query per question from your code, lowest latency. Agentic retrieval (**Foundry IQ** knowledge base) = an LLM plans several subqueries across multiple knowledge sources, with permission-aware results (synchronised ACLs, Purview labels, the caller's Entra identity) and citations, shareable by many agents.
- **Agent knowledge and memory:**
  - Curated content across sources, shared by agents → Foundry IQ knowledge base.
  - An existing index another team owns → Azure AI Search tool, used as-is.
  - A file uploaded during the chat → file search tool.
  - Preferences learned across sessions → **Memory** (preview): user profile, chat summary and procedural memory. Scope `{{$userId}}` keeps users separate.
- **Agent tools by who runs the call:** code interpreter, web search and file search run in the service. **OpenAPI tool** = the service calls your REST API (OpenAPI 3.0 spec). **Function calling** = your app runs the function, so it is the only option when logic must not be exposed on any endpoint. MCP tool = the service calls a remote MCP server.
- **MCP controls:** `allowed_tools` (enforced by the service; instructions are not) and `require_approval` (`always` pauses each call for approval, `never` runs automatically).
- **Agent hosting:** prompt agent = configuration only, fully managed. Voice-based prompt agent (preview) = real-time speech via Voice Live. Hosted agent = your framework code in a container, Foundry runs it. Responses API (ephemeral agent) = definition lives in your own app, no persisted agent resource.
- **Traps:**
  - A reasoning model is not the fix for missing knowledge.
  - The semantic ranker is not a first-stage retriever.
  - Routing modes trade cost against quality; they don't fix context-length errors.

📖 Full lesson: [AI-103: Choose Foundry Models, Retrieval Methods and Agent Tools](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-foundry-models-retrieval-agent-tools/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 1.2 Set up AI solutions in Foundry

- **Foundry resource** (Azure kind `AIServices`) holds model deployments, networking, resource-level RBAC, policy and keys. **Foundry project** (child) holds agents, files, evaluations and project-scoped access. No hub or Azure Machine Learning workspace is needed. Hub-based projects are **Foundry (classic)**.
- **Upgrading an Azure OpenAI resource** to a Foundry resource keeps the endpoint, keys and deployments. A brand-new resource means a new endpoint and keys for every caller.
- **Isolation boundary:**
  - Several projects under one resource share deployments, quota, network rules and resource-level roles. Good for teams that should reuse the same deployments.
  - Separate resources isolate everything. Use them for dev/test/prod, so a load test can't drain prod capacity.
  - Separate deployments in one resource give separate TPM limits but still share networking and roles.
- **The deployment type, not the resource region, decides where prompts are processed.** The region governs data at rest.

| Scope               | Pay per token    | Reserved (PTU)                | Batch         |
| ------------------- | ---------------- | ----------------------------- | ------------- |
| Global (any region) | GlobalStandard   | GlobalProvisionedManaged      | GlobalBatch   |
| Data zone (EU, US…) | DataZoneStandard | DataZoneProvisionedManaged    | DataZoneBatch |
| Azure geography     | Standard         | ProvisionedManaged (Regional) | —             |

- Wider scope → higher default quota. A data zone spans several countries, so a single-country rule (Switzerland, Australia) needs **Standard** or **Regional Provisioned**. **DeveloperTier** has no residency guarantee.
- **Workload shape picks billing:**
  - Standard: bursty traffic, pay per token, latency can vary.
  - Provisioned: steady high volume, predictable latency, idle hours still billed.
  - Batch: about 50% below Global Standard, 24-hour target (not a guarantee), separate enqueued-token quota.
  - Developer: testing fine-tuned models only; no SLA; deleted automatically after 24 hours.
- **`service_tier` on Standard deployments:** `priority` (lower, steadier latency per token, higher price), `default` (overrides a priority deployment), `auto` (uses the deployment's setting), `flex` (preview, about half price, preemptible, can 429 with no automatic fallback). Priority is offered on Global Standard and US Data Zone Standard; flex only on Global Standard.
- **Serverless API vs managed compute:** Serverless API = models sold by Azure and selected partners, per-token, all deployment types, built-in content filtering. Managed compute (preview) = open-weight and custom models on dedicated VMs billed per hour, global only, **no built-in filtering in the preview**.
- **`versionUpgradeOption`:** `OnceNewDefaultVersionAvailable` (move early), `OnceCurrentVersionExpired` (stay until retirement, then auto-upgrade), `NoAutoUpgrade` (stops working at retirement). Regulated pattern: NoAutoUpgrade plus a separately deployed and evaluated new version, switched before retirement. `api-version` is the API contract, not the model version.
- **Deployments as code:** child resource `Microsoft.CognitiveServices/accounts/deployments`. `sku.name` (CLI `--sku-name`) is the deployment type; `sku.capacity` is quota or PTUs; `raiPolicyName` is the guardrail. Don't confuse it with the account's `--kind`.
- **Governance:** Azure Policy on the deployment's `sku.name` can deny Global SKUs and DeveloperTier to keep inferencing in the EU. A location policy can't, and RBAC would block compliant types too.
- **Agent setup:**

| Standard setup resource   | Holds                                         |
| ------------------------- | --------------------------------------------- |
| Azure Cosmos DB for NoSQL | Threads, conversation history, agent metadata |
| Azure Storage             | Files uploaded to agents                      |
| Azure AI Search           | Vector stores                                 |
| Azure Key Vault           | Secrets and connection strings                |

- Basic setup keeps this in Microsoft-managed resources.
- Capability settings **cannot be changed on an existing project**: create a new project and recreate the agents.
- Each project gets its own Cosmos DB containers, so account throughput must grow with projects.
- **Hosted agents:** your code as a container image in Azure Container Registry. Versions are immutable (image, CPU/memory, env vars, protocols). One version serves all traffic; no percentage split. Scaling is per session in VM-isolated sandboxes. Each agent has its own **Entra agent identity**; grant data roles to it, not to the shared project managed identity.
- **Protocols:** Responses (default, conversational), Invocations (arbitrary JSON, webhooks), Activity (Teams/Microsoft 365), A2A (agent to agent), Invocations over WebSocket (real-time voice).
- **CI/CD:**
  - Agents as code with `project.agents.create_version(...)` (azure-ai-projects 2.x).
  - GitHub Actions uses OIDC: `permissions: id-token: write`, a federated credential matching repo and branch/environment, `azure/login` with no secret. Azure DevOps uses a workload identity federation service connection.
  - Evaluation gates: `microsoft/ai-agent-evals` (GitHub) or `AIAgentEvaluation@2` (Azure DevOps). Agents are listed as `name:version`; the baseline is `baseline-agent-id` or the first agent listed.
  - Pipeline identity roles: a control-plane role for deployments, **Foundry User** on the project for agents.
- **Traps:**
  - "EU region" does not mean EU processing.
  - Another Standard deployment adds quota, not latency consistency.
  - Never point production at a Developer deployment.

📖 Full lesson: [AI-103 Set Up AI Solutions in Foundry: Deployment Types, Agent Setup and CI/CD](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-foundry-deployments-agent-setup-cicd/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 1.3 Manage, monitor, and secure AI systems

- **Quota** is a tokens-per-minute (TPM) pool per subscription, region, model and deployment type. A deployment's TPM also sets a proportional RPM. A new resource or resource group in the same region adds no quota.
  - Rebalance by lowering TPM on another deployment of the **same model**, region and type (no approval; allow up to 15 minutes). Otherwise request an increase.
  - **Cognitive Services Usages Reader** at **subscription** scope shows quota without broad read access.
- **Why 429s happen:**

| Symptom                                          | Cause                                       | First fix                               |
| ------------------------------------------------ | ------------------------------------------- | --------------------------------------- |
| 429s while processed tokens are well below TPM   | Limiter counts prompt tokens + `max_tokens` | Size `max_tokens` to real output        |
| 429s at batch start, per-minute total under RPM  | RPM enforced over ~1–10 second windows      | Pace sends; retry with backoff + jitter |
| `x-ratelimit-limit-tokens` lower than configured | Platform-side reduction on shared capacity  | Retry with backoff                      |

- Honour `retry-after-ms` / `retry-after`. SDK `max_retries=0` turns every throttle into a failure.
- **Spillover:** a provisioned deployment sends overflow (429s, some 400/500/503) to a **standard deployment in the same resource, same model and version**. Set `spilloverDeploymentName` on the deployment (no client change) or send `x-ms-spillover-deployment` per request; the property wins if both are set. Measure with the Requests metric split by `IsSpillover` on the standard deployment.
- **Cost:** Cost Management groups by resource and meter (model, input vs output tokens). Per-project chargeback on a shared resource = filter by Foundry's automatic **project tag** (preview, models sold by Azure). **Budgets alert; they never cap.** The built-in throughput ceiling is lowering TPM quota.
- **Monitoring:**
  - Connect **Application Insights** to the project; without it the Agent Monitoring Dashboard has no data.
  - **Continuous evaluation** samples live responses; it runs as the project managed identity, which needs **Foundry User**. `max_hourly_runs` defaults to 100.
  - **Scheduled evaluation** on a fixed dataset catches slow drift, because inputs don't change.
  - **Tracing** explains a single slow or failing run; the dashboard shows trends.
  - Pair the version upgrade policy with a golden-dataset evaluation so a model upgrade is caught by a score.
- **Safety signals in code:** HTTP 400 `content_filter` = prompt filtered. `finish_reason: content_filter` = completion filtered. An error inside `content_filter_results` = the filter didn't run. `finish_reason: length` and 429 are not safety actions. For content-level production safety, add a safety evaluator (e.g. `builtin.violence`) to a continuous evaluation rule with an alert.
- **RAG evaluators:**

| Evaluator             | Compares                           | Ground truth? |
| --------------------- | ---------------------------------- | ------------- |
| Groundedness          | Response vs retrieved context      | No            |
| Retrieval             | Context vs query (LLM judge)       | No            |
| Relevance             | Response vs query                  | No            |
| Response Completeness | Response vs expected answer        | Yes           |
| Similarity            | Response vs expected answer        | Yes           |
| Document Retrieval    | Ranked results vs relevance labels | Yes           |

- **Search ingestion health:**
  - Per-document failures live in the indexer's **execution history** (up to 50 runs). A "Success" run can still have failed documents within the allowed limit.
  - `maxFailedItems`: default 0 (first bad file fails the run), `-1` = no limit. A reset clears change tracking; it doesn't change tolerance.
  - Resource logs need a **diagnostic setting** before KQL works; platform metrics are automatic.
  - Query latency and throttling → add **replicas**. Storage near limit → add **partitions**. Vector index quota is per partition; replicas don't add it. Scalar quantization (int8) shrinks float32 vectors about fourfold.
- **Relevance scores:** `@search.score` in hybrid is the RRF score and its range shifts with the number of fused queries. `@search.rerankerScore` is on a fixed 0–4 scale, so threshold on it. The `debug` parameter exposes hybrid subscores.
- **Keyless:** managed identity + a Foundry data-plane role + `disableLocalAuth: true`. Token scope `https://ai.azure.com/.default` (Search is `https://search.azure.com/.default`, ARM is `https://management.azure.com/.default`). `DefaultAzureCredential` uses managed identity in Azure and the CLI login locally. With both identity types present it uses system-assigned unless `AZURE_CLIENT_ID` holds the user-assigned **client ID**.
- **Least-privilege roles:**

| Role                                   | Grants                                              |
| -------------------------------------- | --------------------------------------------------- |
| Foundry User (formerly Azure AI User)  | Build/test agents, call deployed models             |
| Foundry Agent Consumer                 | Call agent endpoints only                           |
| Foundry Project Manager                | Foundry User + assign Foundry User + publish agents |
| Foundry Owner                          | Create resources/projects, deploy models            |
| Search Index Data Reader / Contributor | Query / load documents                              |
| Search Service Contributor             | Manage service, indexes, indexers; no data query    |

- **Private networking:**
  - Inbound: disable public access, private endpoint, private DNS zones (`privatelink.cognitiveservices.azure.com`, `privatelink.openai.azure.com`, `privatelink.services.ai.azure.com`). On-premises DNS needs a conditional forwarder to an Azure DNS Private Resolver inbound endpoint. Resolving to a public IP is a DNS problem.
  - Outbound for agents: **virtual network injection** with a subnet delegated to `Microsoft.App/environments`, /27 minimum (/24 recommended), chosen at resource creation.
  - Indexer to locked-down storage: **shared private link** + `executionEnvironment: private`; or the trusted-services exception with the search service's **system-assigned** identity (same region).
- **Traps:**
  - Budgets don't stop spend.
  - A second Standard deployment shares the same TPM pool; Batch quota is separate.
  - More permissions never fix a missing network path.

📖 Full lesson: [AI-103 Manage, Monitor and Secure Foundry AI Systems: Quotas, Cost, Evaluation, Search Health and Keyless Access](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-manage-monitor-secure-foundry-ai-systems/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 1.4 Implement responsible AI across generative AI and agentic systems

- **Guardrail** = a named set of controls (an RAI policy in ARM). Each control = a **risk** + **intervention points** + an **action** (Annotate, or Annotate and block).
  - Default `Microsoft.DefaultV2` can't be edited; create a custom guardrail. Core harm controls (hate, sexual, self-harm, violence) can be overridden but not deleted.
  - Risks: harm categories, Prompt Shields (user prompt attacks; document/indirect attacks), protected material (text; code with citation and licence), PII (preview), groundedness (preview), task adherence (preview), custom blocklists (exact terms only).
- **Intervention points:**

| Point                   | Sees                                    | Applies to        |
| ----------------------- | --------------------------------------- | ----------------- |
| User input              | Prompt, including embedded documents    | Models and agents |
| Tool call (preview)     | Arguments the agent will send to a tool | Agents only       |
| Tool response (preview) | Content a tool returns                  | Agents only       |
| Output                  | Final reply                             | Models and agents |

- Pick the point where the risky content exists. Data an agent sends out exists only in the tool call; hidden instructions in a fetched page exist in the tool response.
- Tool controls work only for **moderation-supported tools** (Azure AI Search, Azure Functions, OpenAPI, SharePoint Grounding, Fabric Data Agent, Bing Grounding, Bing Custom Search, Browser Automation). **Not MCP.**
- **Blocking levels name sensitivity, not target severity:** Low blocks high only; Medium blocks medium and high; High blocks low, medium and high. Setting outputs to annotate-only or Off needs **Limited Access approval for modified guardrails**.
- **PII control** (output, preview) is set per entity category, so you can block card numbers and only flag emails.
- **Prompt Shields:** user prompt attacks are on by default; **document attacks are off by default**. For Chat Completions, documents must be wrapped in the documents delimiter or they look like user input. **Spotlighting** (preview) base-64 encodes delimited documents; off by default, Chat Completions only, not agents, adds tokens.
- **Assignment precedence:**
  - Deployment: `raiPolicyName` applies to every caller.
  - Per request: `x-policy-id` header overrides for that call only (not merged; not for image input; a bad name returns `InvalidContentFilterPolicy`).
  - Agent: no guardrail → inherits the deployment's. Its own guardrail **fully replaces** the deployment's.
- **Hosted agents:** `rai_config.rai_policy_name` takes the full ARM resource ID. `rai_config` without a name → DefaultV2. No `rai_config` → no screening. The invocations protocol also needs `invocations_moderation` (input/output paths, stream selectors, `response_mode`); an undeclared reply shape returns HTTP 502. `invocations_ws` has no moderation.
- **Egress controls** (preview, hosted agents only): ordered rules, first match wins. Allow, Deny, Transform (edit headers), Rewrite (redirect, e.g. via API Management). Default Deny + Allow rules = allow list. Roll out in **Audit** mode, then **Enforce** (denied calls get 403).
- **Groundedness detection:** Domain (Medical/Generic), Task (Summarization/QnA), Mode (Non-Reasoning fast yes/no; Reasoning returns explanations), Correction (preview, rewrites unsupported details).
- **Task Adherence** (preview): flags tool calls that don't match the user's request. Returns `taskRiskDetected` and `details`. Escalate only flagged calls to a human.
- **Safety evaluators** run on Microsoft-hosted models (no `deployment_name`), referenced as `builtin.<risk>`. Harm evaluators score 0–7; default threshold 3 (0–3 pass). Runs report a **defect rate**. `ungrounded_attributes` needs context; `prohibited_actions` and `sensitive_data_leakage` need agent runs.
- **AI Red Teaming Agent:** PyRIT strategies (Base64, Flip, Leetspeak, Crescendo, Jailbreak) scored by safety evaluators; reports **Attack Success Rate (ASR)**. Local scan (`RedTeam` class) = standard harm categories. Cloud red teaming adds agentic risks, redacts harmful inputs and runs only in some regions.
- **Audit trail:** tracing (OpenTelemetry spans in Application Insights). **Content recording** is a separate switch: on in development, off in production for sensitive content. Readers get Log Analytics Reader, plus Privileged Monitoring Data Reader for protected tables.
- **Content Credentials:** images from DALL-E and GPT-image-1 series carry a signed C2PA manifest automatically. Verify with the Content Credentials Verify site or the CAI open-source tools. EXIF is not the manifest.
- **Agent governance:** `allowed_tools` removes tools; `require_approval` gates calls (default `"always"`). `{"never": [...]}` keeps unlisted and future tools gated; `{"always": [...]}` lets future tools through. Answer an `mcp_approval_request` with `mcp_approval_response` (`approve`, `approval_request_id`) and `previous_response_id`. Store MCP keys in a project connection (`project_connection_id`).
- **Traps:**
  - Blocking level "High" is the strictest, not "high severity only".
  - Instructions don't enforce anything; allow lists and approvals do.
  - Monitoring and evaluators measure; guardrails block.

📖 Full lesson: [AI-103 Responsible AI in Foundry: Guardrails, Safety Evaluations, Auditing and Agent Governance](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-responsible-ai-guardrails-agent-governance/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

[← Back to the study guide](../README.md)
