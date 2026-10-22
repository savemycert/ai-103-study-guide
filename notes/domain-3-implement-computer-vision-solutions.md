# Domain 3: Implement computer vision solutions (13%)

Generating and editing images and video, understanding images and video with vision models and Azure Content Understanding, and keeping visual content safe. Distractors are usually real settings that do a different job (`returnDetails`, temperature, `max_output_tokens`) or retired and deprecated options such as dall-e-3, Content Understanding pro mode and Azure AI Vision.

## 3.1 Design and implement image- and video-generation solutions

- **Image models in Foundry:**

| Model                                        | Availability           | Sizes                                                         |
| -------------------------------------------- | ---------------------- | ------------------------------------------------------------- |
| GPT-image-2                                  | GA                     | Custom `WxH`, edges multiples of 16, long edge up to 3,840 px |
| GPT-image-1.5, GPT-image-1, GPT-image-1-mini | Limited access (apply) | 1024x1024, 1024x1536, 1536x1024                               |
| FLUX models                                  | Global standard        | Model-dependent (1–4 MP)                                      |

- **dall-e-3 was retired on 4 March 2026.** Migrate to a GPT-image deployment on the same images API. Expect one code change: GPT-image models return `b64_json`, not a URL.
- **`images.generate`:** `model` is your deployment name. `result.data[0].b64_json` must be decoded and written. `response_format` isn't supported for GPT-image. `n` is 1–10.
- **Controls:**

| Parameter                              | Changes                                |
| -------------------------------------- | -------------------------------------- |
| `quality` (low/medium/high)            | Detail vs generation speed             |
| `output_format` (png/jpeg)             | Encoding; no WebP                      |
| `output_compression` (0–100)           | JPEG file size only                    |
| `background` (transparent/opaque/auto) | Transparent needs PNG                  |
| `stream` + `partial_images` (1–3)      | Previews sooner; doesn't finish sooner |

- Slow drafts → lower `quality`. Blank page while waiting → stream with partial images.
- **Edits (`images.edit`, `/images/edits`):** multipart/form-data, up to 16 PNG/JPG images under 50 MB each. No mask = scene-wide change (restyle, day to dusk).
- **Mask rules (inpainting):** PNG with alpha; exactly the input's dimensions; the area to edit is **fully transparent**. Colour marks nothing; a fully opaque mask allows no change.
- **`input_fidelity=high`** preserves faces and features; not supported on gpt-image-1-mini. It doesn't confine an edit; only a mask does.
- **FLUX:**
  - FLUX.1-Kontext-pro (in-context editing, consistent characters) and FLUX-1.1-pro (fast text-to-image) work through the OpenAI-compatible Image API.
  - FLUX.2-pro and FLUX.2-flex (multi-reference editing) are **BFL provider API only**.
  - The BFL route is the only one with `seed`, `guidance`, `steps`, `aspect_ratio`, `safety_tolerance` (availability varies by model). Its URL uses the **model path** (`flux-kontext-pro`, `flux-pro-1.1`, `flux-2-pro`, `flux-2-flex`), not the model ID.
  - FLUX has no built-in content filtering at deployment; configure safety at inference.
- **Sora 2 lifecycle:** `videos.create` returns a job with status `queued` and no video. Poll `videos.retrieve` until `completed`/`failed`/`cancelled` (or `create_and_poll`), then `download_content(video_id, variant="video")`.
  - **Jobs expire 24 hours after creation**; store the MP4 at once.
  - In a web app, return the job ID and let a background worker poll and store; don't block a request handler.
- **Sora 2 parameters:** `size` `"720x1280"` (default) or `"1280x720"`; `seconds` 4, 8 or 12 (default 4); `input_reference` (JPEG/PNG/WebP) anchors the first frame and must match `size` exactly.
- The older `/video/generations/jobs` API (`width`, `height`, `n_seconds`, status `succeeded`) is not Sora 2.
- **`videos.remix(video_id, prompt=...)`** keeps structure, motion and framing and creates a new job. One clear adjustment per remix; chain remixes for several changes.
- **Sora 2 content restrictions:** under-18-suitable content only; no copyrighted characters or music; no real people; no input images with human faces. A content-policy failure needs a changed input, not a retry.
- **Traps:**
  - Reading `data[0].url` from a GPT-image response gets `None`.
  - Transparent + JPEG can't work.
  - Editing exported frames one by one is not video editing.

📖 Full lesson: [AI-103: Image and Video Generation and Editing in Foundry — GPT-image, FLUX and Sora 2](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-image-video-generation-editing/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 3.2 Design and implement multimodal understanding workflows

- **Send pixels, not names:** an `input_image` part with a fetchable URL or a base64 data URL (`data:image/jpeg;base64,...`). A local path, or a file name in text, gives the model nothing. File search retrieves text chunks, not images.
- **`detail`:** `low` = one 512 x 512 view; `high` = overview plus 512 x 512 tiles for small print and fine features; `auto` = service decides. It changes **input resolution, never answer length**. Misread fine print → raise detail, not temperature.
- **Captions:** length and focus come from **instructions**, from one deployment. Up to **10 images per chat request**; several images in one request give one combined caption. A caption per image = one request each (or a numbered list).
- **Grounded visual QA:** "answer only from what is visible; say you can't tell" plus high detail. For a video library, analyze once with **`prebuilt-videoSearch`**, index the timed segments in Azure AI Search, retrieve and cite start times. Transcript-only indexes (`prebuilt-audioSearch`) miss on-screen actions.
- **Alt text (W3C WAI, WCAG 1.1.1):**
  - Decorative → `alt=""`.
  - Informative → purpose in context, including needed text in the image.
  - Complex (charts, diagrams) → short alt with the key message plus a long description or data table nearby.
  - Don't start with "Image of"; don't list colours and positions; leave out file metadata.
- **Content Understanding analyzers:**
  - Custom analyzers derive from `prebuilt-document`, `prebuilt-image`, `prebuilt-audio` or `prebuilt-video` (`baseAnalyzerId`). Prebuilts such as `prebuilt-imageSearch`/`videoSearch` are finished and can't be edited.
  - Field methods: `extract` (as printed, documents only), `generate` (model-produced), `classify` (one value from an `enum`). Image analyzers support generate and classify only.
  - Text-heavy photos (receipts, forms, IDs) belong in a **document** analyzer, which gives OCR, extract fields and per-field source and confidence.
- **Model deployments:** Content Understanding uses your Foundry deployments. Set resource defaults with `PATCH /contentunderstanding/defaults`; override one request with `modelDeployments`. A custom analyzer's `models` property names catalog models, not deployments.
- **Video analysis:**
  - `enableSegment: false` = one value per field for the whole video.
  - `enableSegment: true` + `contentCategories` = segments defined by the category description, each with start/end times; `analyzerId` routes segments to a sub-analyzer. **Video allows only one category.**
  - `returnDetails: true` adds `transcriptPhrases` and `cameraShotTimesMs`.
  - Sampling is about 1 frame per second at 512 x 512, so brief or tiny events can be missed; extract frames yourself and send them at high detail.
  - Limits: `analyzeBinary` 200 MB / 30 minutes; analyze by URL 4 GB / 2 hours.
- **Pro mode → agentic mode:** pro mode existed only in the retired `2025-05-01-preview` API. Agentic mode (`config.workflow: "agentic"`, `2026-06-01-preview`) is **document analyzers only**, one input file per request initially, no extract fields. Photos always stay on standard analyzers.
- **Objects and components:** an array-of-objects field (name + state enum) gives one record per item; for video, a segment per appearance.
- **Azure AI Vision Image Analysis (v3.2, v4.0) and Custom Vision are deprecated** (retirement 25 September 2028). Treat them as legacy.
- **Traps:**
  - Fine-tuning two deployments for two caption lengths is wasted effort.
  - A low `max_output_tokens` truncates; it doesn't summarise.
  - There is no `"pro"` workflow value.

📖 Full lesson: [AI-103: Multimodal Understanding with Vision Models and Azure Content Understanding](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-multimodal-understanding-content-understanding/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

## 3.3 Implement responsible AI for multimodal content

- **Rule of thumb:** services produce signals (severities, attack flags, field values); the app or a guardrail makes the decision.
- **Analyze Image API** scores Hate, Sexual, Violence and Self-harm. It **never blocks**; the app compares each severity with its own threshold. Use it when no model is in the flow (user uploads).
- **Image severities are only 0, 2, 4, 6** (safe, low, medium, high). "Reject at 3+" behaves like "reject at 4+". Write thresholds against 2, 4 and 6.
- **SDK:** `AnalyzeImageOptions(image=ImageData(content=raw_bytes))` or `blob_url`. Pass raw bytes; the SDK base64-encodes them.
- **Input limits:** up to 4 MB; 50 x 50 to 7,200 x 7,200 px; JPEG, PNG, GIF, BMP, TIFF, WEBP. Oversized images must be downscaled.
- **Animated images:** only the **first frame** is analyzed. Split frames in the app and take the highest severity.
- **Keyless blob read:** the **Content Safety resource's** system-assigned identity needs **Storage Blob Data Contributor or Owner** (the only documented roles; Reader isn't listed).
- **Image with text:** the multimodal API with `enableOcr` judges visuals plus recognised text together (catches hateful captions on harmless photos), but only up to **1,000 characters**. Score longer text with **Analyze Text** (10,000 characters per request).
- **Foundry guardrails on images:** content-harm controls at user input (images attached to prompts; blocked calls return 400 `content_filter`) and output (generated images). Low blocks high only; Medium blocks medium and high; High blocks everything above safe. Turning a control off on outputs needs modified-guardrail approval; on inputs it doesn't.
- **Injection hidden in image text:** extract the text (OCR or Content Understanding), then send it to **Prompt Shields** in the `documents` array. Read `documentsAnalysis[i].attackDetected` (same order as sent). Booleans, not severities. Limits: user prompt 10,000 characters; up to **five documents, 10,000 characters combined** per request.
- **Why delimiting matters:** document attack detection and Spotlighting act on delimited document text. A photo sent only as an `image_url` part gets neither; extract its text and send it as a delimited document.
- **Mitigations:** a tool-less extraction step into fixed schema fields; human approval for consequential tools; Prompt Shields before the agent runs; least-privilege tools. Withhold only the flagged document and still answer the user.
- **Watermarks vs provenance:** a visible label must be composited into the pixels by your app. **Content Credentials** (signed C2PA manifest: "AI Generated Image", softwareAgent, timestamp) are attached automatically to DALL-E and GPT-image-1 series images; seen only with verification tools.
- **Prohibited symbols:** well-known hate symbols fall under the Hate category. New or organisation-specific symbols need a **custom categories (rapid) image incident**: create, `:addIncidentSamples` (up to 1,000), `:deploy`, then `image:detectIncidents`. Standard custom categories and blocklists are text-only.
- **Brand rules:** a Content Understanding analyzer on `prebuilt-image` with **classify** fields (Approved/Outdated/Missing), then a deterministic decision in code.
- **Traps:**
  - Prompt Shields reads text, not pixels.
  - Raising the vision `detail` can make printed injection easier to read.
  - Storage metadata is not a visible label.

📖 Full lesson: [AI-103: Responsible AI for Images — Content Safety, Prompt Shields and Visual Policy](https://www.savemycert.com/revision/azure-ai-apps-agents-developer-associate/ai-103-responsible-ai-multimodal-content-safety/?utm_source=github&utm_medium=readme&utm_campaign=ai-103-study-guide)

[← Back to the study guide](../README.md)
