# Domain 5: Implement information extraction solutions (13%)

The ingestion side of RAG and document extraction. Questions describe a pipeline that misbehaves (an empty content field, orphaned documents, a 403, a timeout) or a new requirement (cite page ranges, search by photo, read chart values) and ask for the setting or component that fixes it. Constraints such as no upload code, no keys, least privilege or no index rebuild usually decide the answer.

## 5.1 Build retrieval and grounding pipelines

- **Indexer (pull) vs push:** an indexer connects to a supported source (Blob, ADLS Gen2, Azure SQL, Cosmos DB…), cracks files, runs a skillset and writes the index. Push = your own upload code. "No upload code" → indexer on a schedule.
- **Change detection:** blobs use `LastModified` automatically; databases need a policy such as a high-water-mark column.
- **Deletion detection:**
  - Native blob soft delete: removes the search document on the next run; retention must exceed the indexer interval; **not supported with blob versioning**.
  - Soft delete column (e.g. `IsDeleted`): flag files before deleting.
  - The policy must exist **from the first run**. A reset doesn't clean orphans; Microsoft's guidance is a new index and indexer.
- **Mappings:** `fieldMappings` run before skills, from source fields. `outputFieldMappings` run after skills, from enriched nodes. A skill output in `fieldMappings` stays empty. Map `metadata_storage_path` to the key with **`base64Encode`** (keys allow only letters, digits, `_`, `-`, `=`).
- **Scans and OCR:**
  1. `imageAction`: `generateNormalizedImages` (embedded images) or `generateNormalizedImagePerPage` (each PDF page); default `none`.
  2. OCR skill over `/document/normalized_images/*` → `text`, `layoutText`.
  3. **Text Merge skill** inserts image text at each `contentOffset`; chunk and embed its output.
  - Image Analysis describes pictures; it doesn't read text.
- **Layout skills:**

|                | Content Understanding skill      | Document Layout skill | Document Extraction + Text Split |
| -------------- | -------------------------------- | --------------------- | -------------------------------- |
| Tables         | Markdown, cross-page tables kept | Plain text            | None                             |
| Chunking       | Built in, can span pages         | Within a page         | Needs Text Split                 |
| Page per chunk | `locationMetadata` (page range)  | `locationMetadata`    | No                               |
| Status         | Recommended for new skillsets    | Existing pipelines    | Basic                            |

- Both layout skills read `/document/file_data`, which needs **`allowSkillsetToReadFileData: true`**. Content Understanding skill doesn't accept audio or video.
- **Index projections:** one search document per chunk. Never map the parent key yourself. Key = `Edm.String` with the keyword analyzer; parent field = filterable `Edm.String`, not the key. `skipIndexingParentDocuments` avoids empty parent documents.
- **Azure OpenAI Embedding skill:**
  - `dimensions` must equal the vector field's (text-embedding-3-large 1–3,072; -3-small 1–1,536; ada-002 fixed 1,536). Field dimensions can't change; use a new field.
  - About 8,000 tokens input per item; chunk first and embed in the chunk context.
  - Auth: `apiKey`, or both empty = search service system-assigned identity, or `authIdentity` = a user-assigned identity. The identity needs **Cognitive Services OpenAI User**.
- **Built-in skills:** PII Detection (`maskedText`), Entity Recognition, Language Detection, Key Phrase Extraction, Text Translation (`defaultToLanguageCode` required; leave source unset for automatic detection).
- **Billing:** skills calling Foundry Tools are free for **20 documents per indexer per day**. Attach a Foundry resource: `AIServicesByIdentity` (keyless, search identity needs Cognitive Services User, no region rule) or key-based.
- **Custom Web API skill:** request `{"values": [...]}` with `recordId` and `data`; response must echo every `recordId`. Defaults: `batchSize` 1,000, `timeout` PT30S (max PT230S), `degreeOfParallelism` 5 (max 10). Size batches so per-record time × batch fits the timeout. `authResourceId` for Entra-protected endpoints.
- **Images, audio and video:**
  - Image **verbalization** (GenAI Prompt skill + multimodal chat model): diagrams the model must explain and cite. Chat completions only; fixed 30-second timeout, so avoid reasoning models.
  - **Multimodal embeddings** (Azure Vision multimodal skill): search by photo. Any text-only stage rules out image queries.
  - Media: Content Understanding `prebuilt-videoSearch` (described, timed segments) and `prebuilt-audioSearch` (transcript + summary), then chunk, embed and push.
- **Vector fields:** `Collection(Edm.Single)`, searchable, dimensions + profile (HNSW approximate; exhaustive KNN exact). Vector fields **can't be filterable**; filter on a nonvector field. `stored: false` is set at creation only and is irreversible; partial updates then must resend the vector.
- **`vectorFilterMode`:** `preFilter` (default, returns k when they exist), `postFilter` (selective filters can leave few results), `strictPostFilter` (preview, loses most).
- **Hybrid** = search text + `vectorQueries`, merged by RRF. **Semantic** needs a semantic configuration and `queryType: semantic`; works with or without vectors.
- **Connecting to agents:**
  - Azure AI Search tool: one index per tool; `query_type` default `vector_semantic_hybrid`; text-only index → `semantic`. Private search = standard setup + VNet injection + Entra connection; identity needs Search Index Data Contributor + Search Service Contributor.
  - Foundry IQ knowledge base over MCP: endpoint `…/knowledgebases/<name>/mcp`, tool `knowledge_base_retrieve`, several sources. Agent MCP tool uses a **RemoteTool** connection with `ProjectManagedIdentity`; that identity needs **Search Index Data Reader**. Per-user trimming: `x-ms-query-source-authorization` header bound to the user's token in `structured_inputs`.
- **Traps:**
  - Output field mappings can't fix a merge problem; they run after every skill.
  - Raising `maxFailedItems` doesn't lift the 20-document free limit; documents just stay unenriched.
  - Raising k doesn't fix a selective post-filter.

📖 Full lesson: [AI-103: Build Retrieval and Grounding Pipelines with Azure AI Search](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-retrieval-grounding-pipelines-azure-ai-search/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 5.2 Extract content from documents

- **Pick the service:** Content Understanding for most scenarios; Document Intelligence prebuilt models for standard forms (invoices, receipts, IDs), custom models for labelled structured forms, and **containers for on-premises or air-gapped** processing. A prompted model's self-reported "confidence: 0.9" is not calibrated and gives no verified location.
- **Content extraction analyzers (no generative model needed):**

| Analyzer                | Returns                                                       | Reads scans? |
| ----------------------- | ------------------------------------------------------------- | ------------ |
| `prebuilt-read`         | Words, paragraphs, formulas, barcodes; no layout              | Yes          |
| `prebuilt-layout`       | Plus tables, sections, headings, figures, reading order       | Yes          |
| `prebuilt-digitalParse` | Born-digital parsing, no OCR; embedded metadata in the GA API | No           |

- **Cost follows work:** born-digital at the minimal rate; OCR-only on the basic meter; layout on the standard meter; RAG and custom fields add generative charges. Pick the cheapest analyzer that meets the need.
- **Content options:**

| Option                    | Default | Purpose                                    |
| ------------------------- | ------- | ------------------------------------------ |
| `enableOcr`               | true    | Text from scanned pages                    |
| `enableLayout`            | true    | Tables, headings, figure locations         |
| `enableFormula`           | true    | Equations as LaTeX                         |
| `enableBarcode`           | true    | Barcode and QR values                      |
| `enableFigureDescription` | false   | Natural-language figure descriptions       |
| `enableFigureAnalysis`    | false   | Chart data (Chart.js), diagrams (Mermaid)  |
| `tableFormat`             | html    | Keeps merged cells and multi-level headers |

- Figure options are documented for PDF and image files only. `returnDetails` controls response detail, not extraction.
- **Markdown encoding:** headings for sections; HTML tables; checkboxes as ☒ / ☐; page numbers, headers, footers and breaks as HTML comments (`<!-- PageBreak -->`); formulas as LaTeX.
- **`prebuilt-documentSearch`** = the RAG analyzer: markdown, figure descriptions, Chart.js/Mermaid analysis, annotations, a summary, no schema. Needs model deployments.
- **Custom analyzers derive only from the four bases.** `prebuilt-documentSearch` or `prebuilt-layout` as `baseAnalyzerId` fails. For documentSearch-style output plus fields, base on `prebuilt-document` and turn on both figure options.
- **Field methods:** `extract` (printed values; needs source and confidence estimation on), `classify` (one `enum` value), `generate` (inferred, e.g. a due date from invoice date + term).
- **Descriptions that extract well:** detailed with a location hint; list every alias; affirmative wording; the document's language (Italian fields for Italian invoices); arrays of objects for line items; shallow nesting.
- **Confidence and grounding:** `estimateFieldSourceAndConfidence` (analyzer) or `estimateSourceAndConfidence` (field; enable selectively to save tokens). `source` = page + bounding polygon (draw a box); `spans` = offset + length in the markdown (highlight text).
- **Labeled samples** come after refined descriptions: one per underperforming layout, measured on a fixed test set. They can't fix `generate` fields, OCR misreads or non-document analyzers.
- **Mixed files:** `contentCategories` + `enableSegment: true` splits, classifies and routes by `analyzerId`. Add an "other" category; `segmentPerPage` for one form per page; `omitContent` for routed results only. Categories by document type, not supplier template.
- **Calling:** GA API `2025-11-01`. `POST .../analyzers/{id}:analyze` → **202** + `Operation-Location`; poll until `Succeeded`; read `result.contents[0].markdown` and `.fields`. Python: `ContentUnderstandingClient.begin_analyze(...)` then `poller.result()`.
- **Production stability:** prebuilt definitions can change between API versions; GET the prebuilt and PUT it under your own analyzer ID.
- **Traps:**
  - `tableFormat: markdown` flattens merged cells.
  - `GET /analyzers/{id}` returns the definition, not a result.
  - `locales` is an audio/video setting, not a document one.

📖 Full lesson: [AI-103: Extract Content from Documents with Azure Content Understanding](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-content-understanding-document-extraction/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

[← Back to the study guide](../README.md)
