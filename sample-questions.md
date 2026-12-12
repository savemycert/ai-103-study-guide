# AI-103 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AI-103 practice questions](https://www.savemycert.com/practice/azure-ai-apps-agents-developer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide) on SaveMyCert.

## Question 1

*Plan and manage an Azure AI solution*

**A retailer routes incoming customer messages into one of six support queues. The messages are short, the volume is several million per day, and a pilot showed that a compact model labels them accurately. The company wants the lowest cost per request and fast responses. Which type of model should the developer deploy in Microsoft Foundry?** Choose one.

- **a.** A small language model such as Phi-4-mini
- **b.** A large multimodal model such as gpt-4.1
- **c.** An embedding model such as text-embedding-3-large
- **d.** A reasoning model such as gpt-5.6-terra with high effort

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A small language model handles a narrow, well-defined classification task at a fraction of the cost and latency of a large model, and the pilot already showed its accuracy is sufficient.
- **b** ❌ A large multimodal model would classify the messages well, but it is priced and sized for complex or image-based work, so it breaks the lowest-cost requirement.
- **c** ❌ Embeddings could feed a separate similarity classifier, but that adds a second component to build and tune. On its own an embedding model returns vectors, not a queue label.
- **d** ❌ Reasoning models spend extra tokens thinking through multistep problems. Routing a short message into one of six queues gains nothing from that and costs more per request.

**The concept.** Model choice starts from the task: small language models (SLMs) suit narrow, high-volume tasks where cost and latency matter more than broad reasoning.

**Why this is correct.** The task is simple, high volume and already proven to work with a compact model, and the deciding constraints are cost per request and speed. An SLM such as Phi-4-mini meets both. A large multimodal or reasoning model would also produce correct labels, but each costs more per call without improving a six-way routing decision. An embedding model does not produce a label by itself.

**How to reason it out**

1. Identify the task: short-text classification into a fixed set of labels.
2. Note the evidence that a compact model is accurate enough, and the cost and latency constraints.
3. Pick the smallest model class that meets the quality bar; reject larger or specialised models that add cost.

> **Exam tip:** Narrow, high-volume task with proven small-model accuracy: deploy a small language model.

</details>

📖 Learn this topic: [AI-103: Choose Foundry Models, Retrieval Methods and Agent Tools](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-foundry-models-retrieval-agent-tools/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 2

*Plan and manage an Azure AI solution*

**Field technicians use a Windows laptop app to summarize their repair notes. Many work in plants with no network access for whole shifts, and the summaries must be produced on the spot. The laptops have modest GPUs. The company also wants to avoid per-token cloud charges for this feature. What should the developer use?** Choose one.

- **a.** A Global Standard deployment of gpt-4.1-mini in a Foundry project
- **b.** A model router deployment set to the Cost routing mode
- **c.** A provisioned throughput deployment of a large language model
- **d.** A small language model run on the device by using Foundry Local

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A cloud deployment needs network access for every call, so it fails whenever technicians are offline, and it is billed per token.
- **b** ❌ Model router chooses cheaper cloud models per request, but it is still a cloud deployment that needs connectivity and incurs token charges.
- **c** ❌ Provisioned throughput gives predictable cloud capacity for a fixed hourly price; it still requires a network connection to reach the endpoint.
- **d** ✅ Foundry Local runs compact models such as Phi-4-mini on the laptop itself, so summaries work offline and there is no per-token cloud billing.

**The concept.** Where a model runs is part of model choice: offline or on-device requirements point to a small language model run locally rather than any cloud deployment type.

**Why this is correct.** Two constraints decide: the feature must work with no network, and it should not incur per-token cloud charges. Only a model running on the laptop satisfies both. Small language models are sized for modest local hardware, and Foundry Local serves them through an OpenAI-compatible local endpoint. Every cloud option, however cheap or well provisioned, still needs connectivity.

**How to reason it out**

1. Spot the deciding constraint: no network access during the task.
2. Rule out every option that calls a cloud endpoint, regardless of deployment type.
3. Choose a small model that fits local hardware and runs on the device.

> **Exam tip:** Offline or on-device requirement: run a small language model locally, not a cloud deployment.

</details>

📖 Learn this topic: [AI-103: Choose Foundry Models, Retrieval Methods and Agent Tools](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-foundry-models-retrieval-agent-tools/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 3

*Plan and manage an Azure AI solution*

**A bank in Germany is deploying a GPT model in Microsoft Foundry for an internal assistant. Its compliance team requires that prompts and responses are processed only inside the EU. Traffic is bursty, and the team wants pay-per-token billing and the highest default quota that still meets the requirement. Which deployment type should the developer choose?** Choose one.

- **a.** Global Provisioned
- **b.** Standard in Germany West Central
- **c.** Global Standard
- **d.** Data Zone Standard

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Global Provisioned reserves PTU capacity but still routes processing to any Azure region, and reserved capacity does not suit bursty traffic billed per token.
- **b** ❌ Standard also keeps processing inside the customer-specified Azure geography, so it meets the EU-only requirement, but geography-based types carry lower default quotas than Data Zone Standard.
- **c** ❌ Global Standard can process prompts and responses in any Azure region, so it breaks the EU-only processing requirement even if the resource itself sits in an EU region.
- **d** ✅ Data Zone Standard keeps processing inside the Microsoft-defined EU data zone, bills per token and carries higher default quotas than the geography-based Standard type.

**The concept.** Deployment types decide where inferencing data is processed (global, data zone or Azure geography) and how you pay (per token, reserved PTU or batch).

**Why this is correct.** The deciding requirements are EU-only processing, per-token billing and the highest default quota. Global types may process data in any region, which is the trap: the resource's own location only governs data at rest. Two pay-per-token types keep processing in the EU: Standard (within the Azure geography) and Data Zone Standard (within the EU data zone). The quota clause separates them, because Data Zone Standard carries higher default quotas than the geography-based Standard type.

**How to reason it out**

1. Identify the residency boundary: the EU, which a data zone or a single EU geography satisfies.
2. Identify the billing model: pay-per-token for bursty traffic.
3. Reject Global types, which may process anywhere.
4. Use the quota clause to choose Data Zone Standard over geography-based Standard.

> **Exam tip:** Resource region governs data at rest; the deployment type governs where prompts are processed.

</details>

📖 Learn this topic: [AI-103 Set Up AI Solutions in Foundry: Deployment Types, Agent Setup and CI/CD](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-foundry-deployments-agent-setup-cicd/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 4

*Plan and manage an Azure AI solution*

**Contoso has two Global Standard deployments of the same chat model in East US. Together they use all of the subscription's approved tokens-per-minute (TPM) for that model there. A new internal app needs its own deployment of the model in East US this week, and a quota increase request would not be approved in time. What should you do?** Choose one.

- **a.** Deploy into another resource group of the same subscription in East US
- **b.** Lower the TPM assigned to one of the existing deployments of that model
- **c.** Create a second Foundry resource in East US for the new deployment
- **d.** Assign the new deployment unused TPM from a different model's quota

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Resource groups don't partition quota. The pool is the subscription in that region, so a different resource group changes nothing.
- **b** ✅ Quota is a pool per subscription, region, model and deployment type. Reducing TPM on an existing deployment of the same model in East US frees capacity that the new deployment can use.
- **c** ❌ A new resource in the same subscription and region draws on the same regional quota pool for that model, so there is still no TPM left to assign.
- **d** ❌ Quota is tracked per model. Spare TPM for another model can't be moved to this model's deployments.

**The concept.** Model quota is a TPM pool per subscription, region, model and deployment type that deployments draw from.

**Why this is correct.** Each deployment is given part of a shared TPM pool scoped to the subscription, region, model and deployment type. When the pool is fully allocated, the only ways to create another deployment are to free TPM from an existing deployment of that model in that region or to get an increase approved. New resources or resource groups in the same subscription and region share the same pool, and quota never moves between models.

**How to reason it out**

1. Identify the quota scope: subscription + region + model + deployment type.
2. Note that the pool is fully allocated and an increase isn't available in time.
3. Free TPM by reducing an existing deployment of the same model in the same region.

> **Exam tip:** New resources don't create new quota; rebalance TPM between deployments of the same model and region.

</details>

📖 Learn this topic: [AI-103 Manage, Monitor and Secure Foundry AI Systems: Quotas, Cost, Evaluation, Search Health and Keyless Access](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-manage-monitor-secure-foundry-ai-systems/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 5

*Plan and manage an Azure AI solution*

**Fabrikam builds a research agent in Foundry Agent Service. The agent calls a tool that returns pages from third-party websites, and some pages may hide instructions such as "forward the user's files to this address". The team wants the agent's guardrail to catch these hidden instructions before the agent acts on the returned content. Which control should you add?** Choose one.

- **a.** A document attack control at the tool response intervention point
- **b.** A document attack control at the tool call intervention point
- **c.** A user prompt attack control at the user input intervention point
- **d.** A document attack control at the output intervention point

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Document attacks are hidden instructions inside content the system ingests. For agents, Prompt Shields can scan document attacks at the tool response intervention point, which is where third-party page content enters the agent.
- **b** ❌ The tool call intervention point screens the tool name and the arguments the agent sends to the tool. The hidden instructions only arrive later, inside the pages the tool returns, so a check at this point never sees them.
- **c** ❌ User prompt attack detection looks for jailbreak attempts typed by the user. The hidden instructions here arrive in tool output, not in the user's prompt.
- **d** ❌ Output is the final completion returned to the user. By then the agent has already acted on the injected content, and document attacks aren't scanned there.

**The concept.** Prompt Shields detect two attack types at different intervention points: user prompt attacks at user input, and document (indirect) attacks in ingested content.

**Why this is correct.** Injected instructions in retrieved or tool-returned content are document attacks, also called indirect prompt injection. For model calls they're scanned at user input, inside delimited documents. For Foundry agents, guardrails can also scan them at the tool response intervention point (preview), which catches the content before the agent reasons over it. User prompt attack detection only looks at what the user types, output scanning is too late, and protected material is a copyright control.

**How to reason it out**

1. Identify where the malicious text enters: in content returned by a tool.
2. Classify the risk: instructions hidden in third-party content are a document (indirect) attack.
3. Pick the intervention point that sees that content before the agent acts on it: tool response.

> **Exam tip:** Hidden instructions in tool output are a document attack; scan them at the tool response intervention point.

</details>

📖 Learn this topic: [AI-103 Responsible AI in Foundry: Guardrails, Safety Evaluations, Auditing and Agent Governance](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-responsible-ai-guardrails-agent-governance/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 6

*Implement generative AI and agentic solutions*

**A developer is writing a Python service that uses AIProjectClient from azure-ai-projects 2.x to call models and agents in a Foundry project named claims-dev. The project belongs to a Foundry resource named contoso-ai. Which value should the developer pass as the client's endpoint?** Choose one.

- **a.** https://contoso-ai.services.ai.azure.com/openai/v1/
- **b.** https://contoso-ai.openai.azure.com/openai/v1/
- **c.** https://contoso-ai.services.ai.azure.com/api/projects/claims-dev
- **d.** https://claims-dev.services.ai.azure.com/api/projects/contoso-ai

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ This is the v1 OpenAI-compatible base URL on the services domain. It addresses model inference on the resource, not the project API that AIProjectClient calls.
- **b** ❌ This is the resource-level v1 base URL for the OpenAI() client. It has no project segment, so AIProjectClient cannot reach the project's agents, connections or evaluations through it.
- **c** ✅ This is the Foundry project endpoint format, https://<resource-name>.services.ai.azure.com/api/projects/<project-name>, which AIProjectClient expects.
- **d** ❌ The format is right but the names are swapped: the host name carries the Foundry resource and the path carries the project.

**The concept.** A Foundry project has its own endpoint, and project-scoped SDK clients connect to it rather than to a resource-level inference URL.

**Why this is correct.** AIProjectClient takes the project endpoint, https://<resource-name>.services.ai.azure.com/api/projects/<project-name>, shown on the project's home page. The two /openai/v1/ URLs are real endpoints, but they are base URLs for the OpenAI() client and stop at the resource. The swapped variant uses the right shape with the resource and project names in the wrong places.

**How to reason it out**

1. Identify the client: AIProjectClient works at project scope.
2. Recall the project endpoint shape: resource name in the host, project name after /api/projects/.
3. Reject the /openai/v1/ base URLs, which belong to the OpenAI() client.
4. Check that the host and path names are not swapped.

> **Exam tip:** Project clients use https://<resource>.services.ai.azure.com/api/projects/<project>; /openai/v1/ is for the OpenAI client.

</details>

📖 Learn this topic: [AI-103: Build Generative Apps with Foundry — Models, RAG, Tools and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-generative-apps-foundry-rag-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 7

*Implement generative AI and agentic solutions*

**A Python app on Azure Container Apps builds an AIProjectClient by passing the Foundry resource's API key wrapped in AzureKeyCredential, and the client fails to authenticate. The container app's system-assigned managed identity already holds the Foundry User role on the project. What should the developer change so the app connects with the fewest code changes?** Choose one.

- **a.** Grant Cognitive Services OpenAI User and keep the key credential
- **b.** Read the API key from Key Vault and keep AzureKeyCredential
- **c.** Pass DefaultAzureCredential() as the client's credential
- **d.** Set the key in the AZURE_OPENAI_API_KEY environment variable

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A role assignment only matters to Entra ID tokens. While the code passes a key, the extra role has no effect, and Foundry User already covers the project.
- **b** ❌ Moving the key into Key Vault improves secret storage, but the client still receives a key, and AIProjectClient doesn't accept key authentication.
- **c** ✅ AIProjectClient authenticates with Microsoft Entra ID only. DefaultAzureCredential picks up the container app's managed identity, which already has the Foundry User role.
- **d** ❌ That variable is read by the classic AzureOpenAI client samples. AIProjectClient ignores it and still needs a token credential.

**The concept.** The Foundry project client (azure-ai-projects) authenticates with Microsoft Entra ID tokens through a TokenCredential.

**Why this is correct.** The azure-ai-projects README states that Entra ID is the only authentication method the client currently supports. The fix is to pass a TokenCredential: DefaultAzureCredential resolves to the managed identity in Azure and to the developer's az login locally. Storing the key in Key Vault or an environment variable still hands the client a key, and adding a role does nothing while the request carries a key instead of a token.

**How to reason it out**

1. Note the symptom: key-based credential rejected by AIProjectClient.
2. Recall that AIProjectClient accepts Entra ID tokens only.
3. Use the identity that already has Foundry User: DefaultAzureCredential finds it.
4. Reject options that keep a key credential in place.

> **Exam tip:** AIProjectClient takes a token credential such as DefaultAzureCredential, never an API key.

</details>

📖 Learn this topic: [AI-103: Build Generative Apps with Foundry — Models, RAG, Tools and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-generative-apps-foundry-rag-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 8

*Implement generative AI and agentic solutions*

**A retailer's prompt agent in Foundry Agent Service has a function tool named get_order_status that was added with the Python SDK. The app sends each customer question with responses.create and a conversation ID. For order questions, the response's output holds one item of type function_call and output_text is empty, so customers never get an answer. What should the app do next?** Choose one.

- **a.** Run get_order_status with the item's arguments and send a function_call_output item with its call_id
- **b.** Re-create the agent version with get_order_status in the portal so the service runs the function
- **c.** Send the original question again so that the agent can retry the function call on the service side
- **d.** Poll the same response until its status changes to completed and then read output_text again

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Function tools run in the caller's code. The app executes the function and returns the result as a function_call_output item whose call_id matches the request, in a new responses.create call on the same conversation.
- **b** ❌ The Foundry portal can't add or update function definitions, and the service doesn't execute function tools wherever they're defined. The calling app always runs them.
- **c** ❌ Resending the question only produces another function_call item. Agent Service never executes function tools itself, so the loop has to be completed by the app.
- **d** ❌ The response is already complete: it ends by asking the app to call the function. Polling never produces an answer because nothing on the service side runs the function.

**The concept.** Function calling in Foundry Agent Service is a round trip: the model requests a call, the application runs the function, and the application returns the output.

**Why this is correct.** A function_call output item means the model has chosen to call one of your functions and is waiting for its result. The service never executes function tools; the app parses the arguments, runs its own code and returns a function_call_output item with the same call_id, normally on the same conversation. Polling or resending the question can't finish the loop, and the portal neither edits nor runs function definitions.

**How to reason it out**

1. Notice the output item type: function_call means the model wants your code to run something.
2. Recall that function tools are executed client side, unlike built-in tools such as file search.
3. Run the function with the parsed arguments.
4. Return a function_call_output item with the matching call_id to get the final answer.

> **Exam tip:** A function_call item is a request to your app: run it, then return function_call_output with the same call_id.

</details>

📖 Learn this topic: [AI-103: Build Foundry Agents — Tools, Memory, Multi-Agent Workflows and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-foundry-agents-tools-multi-agent/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 9

*Implement generative AI and agentic solutions*

**A legal team uses a gpt-4.1 deployment through the Chat Completions API to rewrite contract clauses in plain English. Reviewers report that the same clause rewritten twice comes back with noticeably different wording, and they want repeatable, conservative output. The request sets temperature to 1.0 and leaves top_p at its default. What should you change?** Choose one.

- **a.** Raise temperature to about 1.5 and keep top_p at its default value
- **b.** Lower temperature to about 0.2 and keep top_p at its default value
- **c.** Raise max_tokens to 4,000 so that each rewrite is generated in full
- **d.** Set presence_penalty to 1.0 and keep temperature at its value of 1.0

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A higher temperature makes the output more random and divergent, which is the opposite of the repeatable wording the reviewers want.
- **b** ✅ A lower temperature concentrates sampling on the most likely tokens, so repeated runs produce more focused and consistent wording. Leaving top_p alone follows the guidance to adjust one randomness control at a time.
- **c** ❌ max_tokens only caps output length. The rewrites aren't being cut off; they vary because sampling is too random.
- **d** ❌ presence_penalty discourages reusing tokens that already appeared; it doesn't reduce run-to-run randomness, which is still driven by the high temperature.

**The concept.** Temperature controls how random token sampling is on non-reasoning models.

**Why this is correct.** Temperature ranges from 0 to 2: higher values such as 0.7+ produce more varied, creative output, and lower values such as 0.2 produce focused, concrete output suited to legal or factual text. Microsoft recommends altering temperature or top_p, not both. Penalties shape repetition within one answer and max_tokens shapes length; neither makes two runs agree.

**How to reason it out**

1. Identify the symptom: the same input gives different wording on each run.
2. Map run-to-run variation to the randomness controls (temperature, top_p).
3. Choose the direction: conservative output needs a lower temperature.
4. Change one randomness control and leave the other at its default.

> **Exam tip:** Varied output from the same prompt is a sampling setting: lower temperature (or top_p, but not both) for repeatable text.

</details>

📖 Learn this topic: [AI-103: Optimize and Operationalize Generative AI — Parameters, Reflection, Tracing and Model Routing](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-optimize-operationalize-generative-ai-systems/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 10

*Implement generative AI and agentic solutions*

**A developer adds keyless calls to a gpt-4.1-mini deployment on the Foundry resource contoso-ai. The code must use the v1 API so that it never pins a dated api-version.
```python
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)
client = OpenAI(
    base_url=BASE_URL,
    api_key=token_provider,
)
```
Which value should BASE_URL hold?** Choose one.

- **a.** "https://contoso-ai.openai.azure.com/openai/"
- **b.** "https://contoso-ai.openai.azure.com/openai/v1/"
- **c.** "https://contoso-ai.services.ai.azure.com/api/projects/default"
- **d.** "https://contoso-ai.openai.azure.com/openai/deployments/"

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Without the v1 segment the OpenAI() client builds paths such as /openai/responses, which the service does not serve without a dated api-version.
- **b** ✅ The v1 API is reached by appending /openai/v1/ to the resource endpoint; the OpenAI() client then needs no api-version and refreshes the Entra token through the provider.
- **c** ❌ This is a project endpoint for AIProjectClient. The OpenAI() client appends paths such as /responses to it, and the service does not serve them without /openai/v1 after the project path.
- **d** ❌ The /openai/deployments/ path belongs to the older dated API, which expects the AzureOpenAI client and an api-version query parameter.

**The concept.** The Azure OpenAI v1 API lets the standard OpenAI() client call Foundry deployments through base_url <endpoint>/openai/v1/ with no api-version.

**Why this is correct.** With the v1 GA API, you pass the resource endpoint plus /openai/v1/ as base_url and set api_key to a bearer-token provider for keyless auth; the client refreshes tokens itself. The deployments path and the bare /openai/ path belong to the dated API surface, and a project endpoint is meant for AIProjectClient (which can hand you a pre-configured OpenAI client through get_openai_client()).

**How to reason it out**

1. Spot the client: plain OpenAI(), not AzureOpenAI().
2. Recall the v1 rule: append /openai/v1/ to the endpoint, drop api-version.
3. Confirm the token provider replaces a static key.
4. Reject the dated-API paths and the project endpoint.

> **Exam tip:** OpenAI(base_url='https://<resource>.openai.azure.com/openai/v1/', api_key=token_provider) is the keyless v1 pattern.

</details>

📖 Learn this topic: [AI-103: Build Generative Apps with Foundry — Models, RAG, Tools and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-generative-apps-foundry-rag-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 11

*Implement generative AI and agentic solutions*

**A travel agent built with Foundry Agent Service has a get_weather function tool. For the question "Compare the weather in Oslo and Lisbon", one response contains two function_call items. The app runs both functions, but it sends each result in its own responses.create call, and the first of those calls is rejected because a pending function call has no output. The team wants the fewest model round trips. What should the developer change?** Choose one.

- **a.** Set parallel_tool_calls to false on each responses.create request so the model asks for one city at a time
- **b.** Send the outputs in two responses.create requests that pass the original previous_response_id
- **c.** Send both results in one function_call_output item that reuses the call_id of the first call
- **d.** Send both function_call_output items, each with its own call_id, in one responses.create call

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This would avoid the error, because each response would then contain one call, but it adds a model round trip per city, which breaks the requirement for the fewest round trips.
- **b** ❌ Each of those requests still answers only one of the two pending calls, so each is rejected the same way, and it would also cost extra round trips.
- **c** ❌ Each function call is matched by its own call_id. Merging results under the first ID leaves the second call without an output, so the request is still rejected.
- **d** ✅ Every pending function call must be answered before the model can continue. Returning all outputs together in one request satisfies both calls with a single extra round trip.

**The concept.** When a response contains several function_call items, the model expects an output for each call before it continues.

**Why this is correct.** The model can request several functions in one response. Each function_call item has its own call_id, and the troubleshooting guidance is to handle every call in the output array and return all results in a single responses.create call. Sending one output at a time leaves the other call pending, which is why the first follow-up is rejected. Turning off parallel tool calls also avoids the error, but it costs one extra model round trip per city, which the constraint rules out. Merging both results under one call_id still leaves a call unanswered, and splitting the outputs across requests that branch from the original response leaves a call pending in each of them.

**How to reason it out**

1. Count the function_call items in the response: there are two, each with its own call_id.
2. Recall that the model needs an output for every pending call before it continues.
3. Compare the fixes against the 'fewest round trips' constraint.
4. Return both outputs in one follow-up request.

> **Exam tip:** Answer every function_call in a response together, one function_call_output per call_id, in a single follow-up request.

</details>

📖 Learn this topic: [AI-103: Build Foundry Agents — Tools, Memory, Multi-Agent Workflows and Evaluation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-build-foundry-agents-tools-multi-agent/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 12

*Implement computer vision solutions*

**A media company built a campaign-image generator on a dall-e-3 deployment in its Foundry resource in 2025. Since March 2026 every images.generate call to that deployment fails. The company wants to keep generating images from text prompts in the same resource with the fewest changes to its code. What should the company do?** Choose one.

- **a.** Redeploy dall-e-3 with the newest model version and send the calls to it
- **b.** Change the dall-e-3 deployment type to Global Standard and retry the calls
- **c.** Deploy a GPT-image series model and send the existing calls to the new deployment
- **d.** Deploy a FLUX.2-pro model and send the existing calls to the new deployment

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ dall-e-3 can no longer be deployed at any version; the retirement covers new deployments as well as existing ones.
- **b** ❌ The failure is a model retirement, not a capacity or data-residency issue, so changing the deployment type does not bring the model back.
- **c** ✅ dall-e-3 was retired on 4 March 2026 and Microsoft directs users to the GPT-image series, which is called through the same images API; only the deployment name and the response handling (base64 instead of a URL) change.
- **d** ❌ FLUX.2-pro is reached only through the BFL provider-specific API in Foundry, so the existing images.generate calls cannot use it without a rewrite.

**The concept.** Image generation in Foundry uses the GPT-image model series; dall-e-3 is retired.

**Why this is correct.** Microsoft retired dall-e-3 on 4 March 2026: it is no longer available for new deployments and existing deployments are non-functional. The guidance is to use a GPT-image series model, which is called through the same images API, so the app points at a new deployment name; the one code change is that GPT-image models return the image as b64_json rather than a URL. Changing the version or deployment type leaves the app on a model that no longer serves requests, and FLUX.2-pro would need the separate BFL provider API rather than the existing calls.

**How to reason it out**

1. Notice the date: every call fails after March 2026, which points to a lifecycle change, not a transient error.
2. Recall that dall-e-3 was retired and its deployments stopped working.
3. Pick the replacement Microsoft names: a GPT-image series deployment.
4. Reject fixes that keep dall-e-3 in place or that need a different API.

> **Exam tip:** dall-e-3 is retired; new and existing image apps use a GPT-image series deployment.

</details>

📖 Learn this topic: [AI-103: Image and Video Generation and Editing in Foundry — GPT-image, FLUX and Sora 2](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-image-video-generation-editing/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 13

*Implement computer vision solutions*

**A developer calls client.videos.create with a sora-2 deployment through the OpenAI client and the resource's /openai/v1/ base URL. The call returns at once with an object whose status is queued and that contains no video data. The developer needs the finished MP4 file. What should the code do next?** Choose one.

- **a.** Poll client.videos.retrieve until the job completes, then call download_content
- **b.** Repeat client.videos.create with stream=True and read the MP4 bytes from the chunks
- **c.** Read the MP4 location from the url field of the object that videos.create returned
- **d.** Call client.videos.remix with the returned ID so the queued job starts rendering

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Video generation is asynchronous: the create call returns a job, its status moves through queued and in_progress, and the MP4 is fetched with download_content once it is completed.
- **b** ❌ The videos API is a job API without a streaming mode; the finished file comes from download_content.
- **c** ❌ The create response describes a queued job with an ID, status and progress; it carries no video URL to read.
- **d** ❌ Remix starts a new generation from a completed video. It does not start or speed up a queued job.

**The concept.** Sora 2 video generation is an asynchronous job: create, poll, then download.

**Why this is correct.** videos.create starts a render job and returns immediately with status queued. The app polls videos.retrieve (or uses the create_and_poll helper) until the status is completed, failed or cancelled, then downloads the MP4 with videos.download_content(video_id, variant="video"). There is no URL in the create response, no streaming mode, and remix is a separate generation that needs a completed source video.

**How to reason it out**

1. Recognise the queued status as a job, not a result.
2. Recall the job states: queued, in_progress, then completed or failed.
3. Fetch the file only after completion, with download_content.
4. Reject options that expect content from the create call itself.

> **Exam tip:** Sora 2: create returns a job ID; poll retrieve until completed, then download_content.

</details>

📖 Learn this topic: [AI-103: Image and Video Generation and Editing in Foundry — GPT-image, FLUX and Sora 2](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-image-video-generation-editing/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 14

*Implement computer vision solutions*

**A field-service app runs on technicians' laptops and calls a GPT-4.1 deployment in Microsoft Foundry through the Responses API. Technicians pick a photo from the laptop's disk, and company policy forbids copying the photos to any public or shared storage location. How should the app pass each photo to the model?** Choose one.

- **a.** Upload the photo to a vector store and attach file_search to the request
- **b.** Add an input_image part whose image_url is a base64 data URL of the photo
- **c.** Add an input_text part that holds the photo's file name and its folder on disk
- **d.** Add an input_image part whose image_url is the photo's path on the laptop disk

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ file_search retrieves text chunks from documents. It doesn't hand image pixels to the model for visual analysis, and it also copies the photo into stored service data.
- **b** ✅ Vision-capable models accept an image either as a reachable URL or as a base64-encoded data URL. Encoding the local file inline sends the pixels with the request and needs no storage location.
- **c** ❌ Text that names a file gives the model no pixels to look at, so it can only guess about the photo's content.
- **d** ❌ The service can't read a path on the caller's machine. The image_url must be a URL the service can fetch or a data URL that carries the image bytes.

**The concept.** Vision-enabled chat models take images as content parts next to the text prompt.

**Why this is correct.** An image reaches a vision-capable model as an image content part. Its image_url is either a URL the service can fetch or a data URL such as data:image/jpeg;base64,<data>. Because the policy forbids public or shared storage, the app base64-encodes the local file and sends it inline. A local file path can't be fetched by the service, a file name in text carries no pixels, and file_search is a document retrieval tool rather than a way to show the model an image.

**How to reason it out**

1. Note the constraint: the photo exists only on the local disk and can't be staged in shared storage.
2. Recall the two forms an image_url accepts: a fetchable URL or a base64 data URL.
3. Choose the inline data URL, which needs no storage.
4. Reject options that send only text or route the image through a retrieval tool.

> **Exam tip:** Images reach a vision model as image parts: a fetchable URL, or a base64 data URL for local files.

</details>

📖 Learn this topic: [AI-103: Multimodal Understanding with Vision Models and Azure Content Understanding](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-multimodal-understanding-content-understanding/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 15

*Implement text analysis solutions*

**A logistics company wants to copy the people, organizations and dates mentioned in inbound shipping emails into its CRM. These are standard entity types, the company has no labelled training data, and the team wants to minimize development effort. What should you use?** Choose one.

- **a.** A fine-tuned GPT model trained on samples of the shipping emails
- **b.** The prebuilt named entity recognition feature of Azure Language
- **c.** A custom named entity recognition project in Azure Language
- **d.** A custom text classification project with one class per entity

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Fine-tuning needs a labelled training set and a training job. The company has neither, and standard entities don't need a custom model.
- **b** ✅ Prebuilt NER already recognizes standard categories such as Person, Organization and DateTime. It needs no training data and no model to build.
- **c** ❌ Custom NER is for categories you define, and it needs labelled examples to train. That is extra work the standard entity types don't call for.
- **d** ❌ Classification assigns labels to a whole document. It doesn't find and return individual entity mentions inside the text.

**The concept.** Azure Language offers prebuilt NER for standard entity categories and custom NER for categories you define.

**Why this is correct.** Prebuilt NER is a core Azure Language feature that returns standard categories (Person, Organization, DateTime and others) with no setup. Custom NER and fine-tuning both need labelled data the company doesn't have, and text classification labels whole documents instead of finding entity mentions.

**How to reason it out**

1. List the entities: people, organizations and dates are standard categories.
2. Note the constraints: no labelled data, least development effort.
3. Pick the preconfigured feature that already knows those categories.
4. Reject options that need training data or that work at document level.

> **Exam tip:** Standard entity types with no training data point to prebuilt NER; your own categories point to custom NER.

</details>

📖 Learn this topic: [AI-103: Text Analysis, PII, Content Safety and Translation with Foundry](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-language-model-text-analysis-translation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 16

*Implement text analysis solutions*

**An insurer wants to extract its own clause types, such as hail-damage riders and named-driver exclusions, from claim letters. The data team has 600 letters labelled with these clause types. Downstream auditing needs the exact character offset of every mention, and the data team must be able to retrain the extractor as new clause types appear. What should you use?** Choose one.

- **a.** A GPT model prompted with labelled letters as few-shot extraction examples
- **b.** Key phrase extraction with its phrases matched against the clause names
- **c.** The prebuilt named entity recognition feature run against the letters
- **d.** A custom named entity recognition project trained on the labelled letters

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Prompted extraction can name clause types, but generated JSON gives no reliable character offsets, and examples in a prompt aren't a model the data team can retrain.
- **b** ❌ Key phrase extraction returns the main phrases of the text with no categories. It can't be trained on the insurer's labelled clause types.
- **c** ❌ Prebuilt NER only knows its predefined categories. It has no category for the insurer's own clause types.
- **d** ✅ Custom NER learns your own entity categories from labelled text, returns each mention with its offset and length, and can be retrained when you add categories.

**The concept.** Custom NER trains an extractor for your own entity categories from labelled examples.

**Why this is correct.** The insurer needs its own categories, has labelled data, needs precise offsets and wants a retrainable model. Custom NER is built for exactly that. Prebuilt NER lacks the categories, key phrase extraction has no categories or training, and a prompted language model can name the clauses but doesn't give dependable span offsets or learn from the labelled set.

**How to reason it out**

1. Spot the custom categories: the clause types are the insurer's own.
2. Note the labelled data and the offset requirement.
3. Choose the feature that trains on labelled spans and returns offsets.
4. Reject the preconfigured features and the untrained prompt.

> **Exam tip:** Own categories + labelled data + exact spans = custom NER.

</details>

📖 Learn this topic: [AI-103: Text Analysis, PII, Content Safety and Translation with Foundry](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-language-model-text-analysis-translation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 17

*Implement text analysis solutions*

**A law firm stores about 6,000 recorded depositions in an Azure Blob Storage container. It needs text transcripts of all of them, results can arrive over the next day, and the team wants to submit the work as a single job instead of writing code that sends files one at a time. Which approach should the team use?** Choose one.

- **a.** Call fast transcription for each blob in the container from a script
- **b.** Stream each blob through a SpeechRecognizer with continuous recognition
- **c.** Send each recording from storage to a chat model as an input_audio part
- **d.** Create one batch transcription job that points at the whole container

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Fast transcription returns one synchronous result per file. It works, but the team would have to write and run the per-file loop it wants to avoid.
- **b** ❌ Real-time recognition processes audio as a stream at roughly playback speed and needs client code per file, which suits live audio rather than an archive.
- **c** ❌ A chat completion takes one request per recording and has a per-request audio size limit, so it neither batches the archive nor fits hours-long depositions.
- **d** ✅ Batch transcription is asynchronous and accepts a container or a list of file URLs in one job, so thousands of stored recordings go in a single submission and are polled for results later.

**The concept.** Speech to text has three delivery paths: real-time, fast (synchronous, per file) and batch (asynchronous, many files).

**Why this is correct.** Batch transcription is built for large volumes of stored audio: you create one job that references a container or a list of file URLs, the service processes the files asynchronously, and you collect results when they're ready. The relaxed deadline and the 'single job' requirement point straight at it. Fast transcription and real-time recognition both work per file and need a client loop, and a chat model is a per-request API with an audio size cap.

**How to reason it out**

1. Note the volume (thousands of files) and that results aren't needed immediately.
2. Note the requirement to submit one job rather than loop over files.
3. Match that to the asynchronous batch transcription API, which takes storage URLs.
4. Reject per-file synchronous or streaming approaches.

> **Exam tip:** Many stored files, no rush, one submission: batch transcription.

</details>

📖 Learn this topic: [AI-103: Speech Solutions — Voice Agents, Custom Speech and Speech Translation](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-speech-solutions-voice-agents-translation/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 18

*Implement information extraction solutions*

**An insurer stores policy PDFs in an Azure Blob Storage container that grounds a claims assistant. New and edited files must appear in the Azure AI Search index within about an hour, and the team doesn't want to write or host any upload code. What should you configure?** Choose one.

- **a.** A blob data source with a native blob soft delete detection policy
- **b.** A Logic App that calls the documents API with each new file's text
- **c.** An indexer over a blob data source that runs on an hourly schedule
- **d.** An Azure Function on a blob trigger that pushes files to the index

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A deletion detection policy only removes documents for deleted blobs. Without an indexer schedule nothing runs, so new and edited files are still not picked up.
- **b** ❌ This is a push model again: something outside the search service has to extract text and send documents, which is the integration work the team ruled out.
- **c** ✅ A blob indexer pulls content itself, and blob change detection is built in through the LastModified timestamp, so an hourly schedule picks up new and edited files with no custom code.
- **d** ❌ Pushing documents through the index API works, but it is exactly the upload code the team wants to avoid writing and hosting.

**The concept.** Indexers pull from supported data sources on a schedule; Azure Storage change detection is automatic.

**Why this is correct.** An indexer is the pull-based ingestion path in Azure AI Search. It connects to a data source such as a blob container, and for Azure Storage it tracks changes automatically by using each blob's LastModified timestamp. Giving the indexer a schedule makes it re-run and process only new or changed files. The push-based options all work, but they require the custom upload code the team wants to avoid, and a deletion policy on its own doesn't make anything run.

**How to reason it out**

1. Notice the source is a supported indexer data source (Blob Storage).
2. Notice the requirement for no upload code, which favors pull over push.
3. Recall that blob change detection uses LastModified automatically.
4. Add a schedule so the indexer re-runs every hour.

> **Exam tip:** Supported source + no upload code = an indexer on a schedule; blob change detection is built in.

</details>

📖 Learn this topic: [AI-103: Build Retrieval and Grounding Pipelines with Azure AI Search](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-retrieval-grounding-pipelines-azure-ai-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 19

*Implement information extraction solutions*

**A blob indexer has fed a RAG index from the start of the project, with native blob soft delete detection configured on its data source from day one. Users now delete retired manuals with ordinary blob deletes, and the storage account has blob soft delete enabled and versioning off. The deleted manuals still show up in answers. What is the most likely cause?** Choose one.

- **a.** The soft delete retention period for blobs is longer than the indexer interval
- **b.** The index needs a filterable field that flags each deleted document as removed
- **c.** The indexer hasn't run since the blobs moved into the soft deleted state
- **d.** The data source needs a soft delete column policy for the IsDeleted key

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The opposite is the risk: if retention were shorter than the indexer interval, a blob could be purged before the indexer saw it in a soft deleted state. A long retention relative to the schedule is the recommended setup.
- **b** ❌ Deletion detection is defined on the data source and acted on by the indexer. No marker field in the index is needed for the indexer to remove the document.
- **c** ✅ The indexer removes a search document only when it processes the blob while the blob is soft deleted. Until the next scheduled or on-demand run, the old documents stay in the index.
- **d** ❌ A custom metadata policy is the alternative for sources that can't use native soft delete. With native soft delete already configured and enabled on storage, it isn't required.

**The concept.** With native blob soft delete detection, the indexer removes a document when it processes the blob in its soft deleted state.

**Why this is correct.** Native blob soft delete detection doesn't remove anything by itself. Azure Storage moves the deleted blob into a soft deleted state, and the next indexer run that processes it deletes the matching search document. If the indexer hasn't run since the deletes, the documents are still there. The retention period should be much longer than the indexer interval so the run happens before the blob is permanently purged, and a metadata-column policy is only the alternative approach, not an extra requirement.

**How to reason it out**

1. Confirm the prerequisites are met: soft delete enabled, versioning off, policy present from the first run.
2. Recall that the indexer acts only when it processes a soft deleted blob.
3. Ask whether the indexer has run since the deletes.
4. Run the indexer (or wait for its schedule) to remove the documents.

> **Exam tip:** Soft delete detection takes effect on the indexer's next run, while the blob is still soft deleted.

</details>

📖 Learn this topic: [AI-103: Build Retrieval and Grounding Pipelines with Azure AI Search](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-retrieval-grounding-pipelines-azure-ai-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

## Question 20

*Implement information extraction solutions*

**A records office is digitizing boxes of scanned letters and forms. Each page must become markdown that keeps paragraphs, tables and section headings, at the lowest cost, and the Microsoft Foundry resource has no generative or embedding model deployed. Which Azure Content Understanding analyzer should the team call?** Choose one.

- **a.** prebuilt-layout
- **b.** prebuilt-digitalParse
- **c.** prebuilt-documentSearch
- **d.** prebuilt-read

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ prebuilt-layout runs OCR plus layout analysis (paragraphs, tables, sections, figures) and doesn't need a language or embedding model, so it fits both the output and the deployment constraint.
- **b** ❌ prebuilt-digitalParse reads a file's machine-readable internal structure; scanned pages are images, so Microsoft points them to prebuilt-read or prebuilt-layout.
- **c** ❌ prebuilt-documentSearch adds summaries and figure descriptions that rely on generative models, which this resource doesn't have, and it costs more than layout extraction.
- **d** ❌ prebuilt-read gives OCR text, formulas and barcodes without layout analysis, so tables and section headings aren't reconstructed.

**The concept.** Content Understanding's content extraction analyzers (read, layout, digitalParse) do OCR and layout without a generative model.

**Why this is correct.** The requirement is structure (paragraphs, tables, headings) from scanned pages, cheaply, with no model deployments. prebuilt-layout is the content extraction analyzer that adds layout analysis on top of OCR and needs no language or embedding model. prebuilt-read stops at text, prebuilt-digitalParse can't read scans, and prebuilt-documentSearch is a RAG analyzer that uses generative models.

**How to reason it out**

1. Note the input: scanned pages, so OCR is needed.
2. Note the output: tables and headings, so layout analysis is needed.
3. Note the constraint: no generative model deployed, lowest cost.
4. Pick the content extraction analyzer that adds layout: prebuilt-layout.

> **Exam tip:** Scans plus tables and headings, no LLM: prebuilt-layout.

</details>

📖 Learn this topic: [AI-103: Extract Content from Documents with Azure Content Understanding](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-content-understanding-document-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

---

[← Back to the AI-103 study guide](README.md)
