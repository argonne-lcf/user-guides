---
description: "Find ALCF inference models and check their status, your limits, context window, input types, and features."
---

# Available Models

This page shows how to look up models on the ALCF Inference Service and lists the public ones. The catalog changes often. For the current list, including models restricted to your groups, use the `alcf-ai` command.

## Browse the Catalog

```bash
alcf-ai models ls
```

![Terminal listing of chat models with their status, context window, features, and clusters](images/alcf-ai-models-ls.png)

| Status | Meaning |
| ------ | ------- |
| `ready` | Running. Requests are answered right away. |
| `starting` | Being started. Requests get a `503`, with an estimate when one is available, until it is ready. |
| `offline` | Not running. Most of these start when you send a request. |
| `unavailable` | Not running, and cannot start now. |

To see one model in detail, including **your own limits** and each cluster that serves it:

```bash
alcf-ai models get openai/gpt-oss-120b
```

![Model details showing limits, endpoints, context window, and three deployments](images/alcf-ai-models-get.png)

"Usual startup" is how long the deployment took to start last time. Deployments marked `always on` do not need to start.

```bash
alcf-ai models ls --endpoint embeddings  # filter by endpoint
alcf-ai models warmup <model>            # start a model and wait for it
alcf-ai deployments ls --model <model>   # where a model runs
alcf-ai deployments get <name>           # one deployment and its replicas
alcf-ai clusters ls                      # health and maintenance notices
```

Add `--json` to a listing command to print the raw catalog records.

## Models by Cluster

You do not need to choose a cluster: name a model, and the [Federated API](api.md#how-the-federated-api-works) uses any cluster that serves it.

Models are organized by cluster and marked with the following capabilities:

- **T** - Tool Calling Enabled
- **R** - Reasoning Enabled
- **H** - Always Hot Model

Each table lists one system's models with their type, organization, API protocols, context window (in tokens), supported input modalities, streaming support, reasoning, and tool calling. A `—` indicates the value is not published for that endpoint.

/// tip | Choosing a Model
Use the tables below to check each model's supported APIs, context window, input types, reasoning, and tool calling. The [ALCF Science Leaderboard](https://www.alcf.anl.gov/science-leaderboard) compares model accuracy and observed response times on scientific benchmarks, including scientific coding. Confirm that your chosen model supports your client's required API and features.
///

/// details | Minerva (5 models)
    open: True

| Type | Organization | Model | API Protocols | Context Window | Input Modalities | Streaming | Reasoning | Tool Calling |
|------|--------------|-------|---------------|----------------|------------------|-----------|-----------|--------------|
| Chat | Amazon | ergo^RTH^ | chat_completions, responses, messages | 1048576 | text | ✓ | ✓, separate | ✓ |
| Chat | Mistral AI | mistral-large-4-nvfp4^RTH^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`low`, `medium`, `high`; default `high`) | ✓ |
| Chat | Mistral AI | nemochonk-flash^RTH^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`low`, `high`, `max`; default `high`) | ✓ |
| Chat | Mistral AI | nemochonk-nano^RTH^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`low`, `high`, `max`; default `high`) | ✓ |
| Chat | Thinking Machines | inkling-2-small^RTH^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`; default `high`) | ✓ |

///

/// details | Tara (13 models)
    open: True

| Type | Organization | Model | API Protocols | Context Window | Input Modalities | Streaming | Reasoning | Tool Calling |
|------|--------------|-------|---------------|----------------|------------------|-----------|-----------|--------------|
| Chat | Amazon | ergo^RTH^ | chat_completions, responses, messages | 1048576 | text | ✓ | ✓, separate | ✓ |
| Chat | Google | google/gemma-4-31B-it-262k^RTH^ | chat_completions, responses, messages | 262144 | text, image, video | ✓ | ✓, separate | ✓ |
| Chat | Meta | muse-spark-bf16^RTH^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`low`, `medium`, `high`, `xhigh`; default `xhigh`) | ✓ |
| Chat | Mistral AI | mistral-large-4^RTH^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`low`, `medium`, `high`; default `high`) | ✓ |
| Chat | Mistral AI | nemochonk-flash^RT^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`low`, `high`, `max`; default `high`) | ✓ |
| Chat | Mistral AI | nemochonk-nano^RT^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`low`, `high`, `max`; default `high`) | ✓ |
| Chat | NVIDIA | nemotron-3-ultra^RTH^ | chat_completions, responses, messages | 1048576 | text | ✓ | ✓, separate | ✓ |
| Chat | NVIDIA | nemotron-35-super-vl^RTH^ | chat_completions, responses, messages | 1048576 | text, image, video | ✓ | ✓, separate | ✓ |
| Chat | OpenAI | openai/gpt-oss-120b^RTH^ | chat_completions, messages, responses | 131072 | text | ✓ | ✓, separate (`low`, `medium`, `high`; default `medium`) | ✓ |
| Chat | OpenAI | openai/gpt-oss-20b^RTH^ | chat_completions, messages, responses | 65536 | text | ✓ | ✓, separate (`low`, `medium`, `high`; default `medium`) | ✓ |
| Chat | Reflection AI | beam-1.0-fp8^RTH^ | chat_completions, responses, messages | 1048576 | text | ✓ | ✓, separate | ✓ |
| Chat | Thinking Machines | inkling-2-small^RTH^ | chat_completions, responses, messages | 1048576 | text, image | ✓ | ✓, separate (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`; default `high`) | ✓ |
| Chat | Thinking Machines | inkling-bf16^RTH^ | chat_completions, responses, messages | 1048576 | text, image, audio | ✓ | ✓, separate (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`; default `high`) | ✓ |

///

/// details | Metis (3 models)

| Type | Organization | Model | API Protocols | Context Window | Input Modalities | Streaming | Reasoning | Tool Calling |
|------|--------------|-------|---------------|----------------|------------------|-----------|-----------|--------------|
| Chat | Google | google/gemma-4-31B-it^RTH^ | chat_completions, messages, responses | 128000 | text, image, video | ✓ | ✓, separate | ✓ |
| Chat | Mistral AI | mistralai/Mistral-Large-3-675B-Instruct-2512^TH^ | chat_completions, messages, responses | 32768 | text | ✓ | — | ✓ |
| Chat | OpenAI | openai/gpt-oss-120b^RTH^ | chat_completions, messages, responses | 131072 | text | ✓ | ✓, separate (`low`, `medium`, `high`; default `medium`) | ✓ |

///

/// details | Sophia (36 models)

| Type | Organization | Model | API Protocols | Context Window | Input Modalities | Streaming | Reasoning | Tool Calling |
|------|--------------|-------|---------------|----------------|------------------|-----------|-----------|--------------|
| Chat | Arcee AI | arcee-ai/Trinity-Large-Thinking-W4A16^RT^ | chat_completions, messages, responses | 131072 | text | ✓ | ✓, separate | ✓ |
| Chat | Argonne | argonne/AuroraGPT-DPO-UFB-0225 | chat_completions, messages, responses | 4096 | text | ✓ | — | — |
| Chat | Argonne | argonne/AuroraGPT-IT-v4-0125 | chat_completions, messages, responses | 4096 | text | ✓ | — | — |
| Chat | Argonne | argonne/AuroraGPT-KTO-UFB-0325 | chat_completions, messages, responses | 4096 | text | ✓ | — | — |
| Chat | Argonne | argonne/AuroraGPT-Tulu3-SFT-0125 | chat_completions, messages, responses | 4096 | text | ✓ | — | — |
| Chat | AstroMLab | AstroMLab/AstroSage-70B-20251009^T^ | chat_completions, messages, responses | 16384 | text | ✓ | — | ✓ |
| Chat | Google | google/gemma-3-27b-it^T^ | chat_completions, messages, responses | 32768 | text, image | ✓ | — | ✓ |
| Chat | Google | google/gemma-4-26B-A4B-it^RT^ | chat_completions, messages, responses | 262144 | text, image, video | ✓ | ✓, separate | ✓ |
| Chat | Google | google/gemma-4-31B-it^RTH^ | chat_completions, messages, responses | 128000 | text, image, video | ✓ | ✓, separate | ✓ |
| Chat | Google | google/gemma-4-E4B-it^RTH^ | chat_completions, messages, responses | 128000 | text, image, video | ✓ | ✓, separate | ✓ |
| Chat | Meta | meta-llama/Llama-3.3-70B-Instruct^T^ | chat_completions, messages, responses | 32768 | text | ✓ | — | ✓ |
| Chat | Meta | meta-llama/Llama-4-Scout-17B-16E-Instruct^T^ | chat_completions, messages, responses | 32768 | text, image | ✓ | — | ✓ |
| Chat | Meta | meta-llama/Meta-Llama-3.1-70B-Instruct^TH^ | chat_completions, messages, responses | 16384 | text | ✓ | — | ✓ |
| Chat | Meta | meta-llama/Meta-Llama-3.1-8B-Instruct^TH^ | chat_completions, messages, responses | 32768 | text | ✓ | — | ✓ |
| Chat | Mistral AI | mistralai/Devstral-2-123B-Instruct-2512^T^ | chat_completions, messages, responses | 16384 | text | ✓ | — | ✓ |
| Chat | Mistral AI | mistralai/Mistral-Large-Instruct-2407 | chat_completions, messages, responses | 16384 | text | ✓ | — | — |
| Chat | Mistral AI | mistralai/Mixtral-8x22B-Instruct-v0.1 | chat_completions, messages, responses | 16384 | text | ✓ | — | — |
| Chat | NVIDIA | nvidia/nemotron-3-super-120b^RT^ | chat_completions, messages, responses | 262144 | text | ✓ | ✓, separate | ✓ |
| Chat | OpenAI | openai/gpt-oss-120b^RTH^ | chat_completions, messages, responses | 131072 | text | ✓ | ✓, separate (`low`, `medium`, `high`; default `medium`) | ✓ |
| Chat | OpenAI | openai/gpt-oss-20b^RTH^ | chat_completions, messages, responses | 65536 | text | ✓ | ✓, separate (`low`, `medium`, `high`; default `medium`) | ✓ |
| Embedding | Google | google/embeddinggemma-300m | embeddings | — | — | — | — | — |
| Embedding | Mistral AI | mistralai/Mistral-7B-Instruct-v0.3-embed | embeddings | — | — | — | — | — |
| Embedding | Salesforce | Salesforce/SFR-Embedding-Mistral | embeddings | — | — | — | — | — |
| Genomics | genslm | genslm-test/genslm-esmc-300M-contrastive-2026-10-step-200000 | embeddings | — | — | — | — | — |
| Genomics | genslm | genslm-test/genslm-esmc-600M-contrastive-2026-10-step-200000 | embeddings | — | — | — | — | — |
| Genomics | genslm | genslm-test/genslm-esmc-6B-contrastive-2026-10-step-200000 | embeddings | — | — | — | — | — |
| Segmentation | Meta | dinov3 | segmentation | — | — | — | — | — |
| Segmentation | Meta | sam3 | promptable-segmentation | — | — | — | — | — |
| Segmentation | Meta | sam3-synaps-i | promptable-segmentation | — | — | — | — | — |
| Triton | — | amsc-d3/DoubleMetricLearning | KServe gRPC | — | — | — | — | — |
| Triton | — | amsc-d3/higgsInteractionNet | KServe gRPC | — | — | — | — | — |
| Triton | — | amsc-d3/nugraph2 | KServe gRPC | — | — | — | — | — |
| Triton | — | amsc-d3/particlenet_AK4_PT | KServe gRPC | — | — | — | — | — |
| Triton | — | amsc-d3/snbamsc_2dcnn_u | KServe gRPC | — | — | — | — | — |
| Triton | — | amsc-d3/snbamsc_2dcnn_v | KServe gRPC | — | — | — | — | — |
| Triton | — | amsc-d3/snbamsc_2dcnn_z | KServe gRPC | — | — | — | — | — |

///

For Metis, endpoint and model status is on the [Metis status page](https://metis.alcf.anl.gov/status). See SambaNova's [OpenAI compatible API](https://docs.sambanova.ai/sambastudio/latest/open-ai-api.html) documentation for API details.

/// warning | Metis Tool Calling
Tool calling is advertised by the API, but SambaNova's sanitization of tool calls has a known issue. See the Metis Tool Calling warning under [Shims/Proxies](agents.md#shimsproxies).
///

/// info | Promptable Image Segmentation Models
The [SAM 3](https://huggingface.co/facebook/sam3) and [DINOv3](https://github.com/facebookresearch/dinov3) models are deployed on Sophia. Use them with the [`alcf-ai`](https://pypi.org/project/alcf-ai/) command line tool and Python SDK. Its README has worked examples for [SAM 3](https://github.com/argonne-lcf/FIRST/blob/main/packages/client/README.md#segment-images-with-sam3) and [DINOv3](https://github.com/argonne-lcf/FIRST/blob/main/packages/client/README.md#segment-images-with-dinov3), including batches of images.

If this is your first time using `alcf-ai`, run `alcf-tokens login inference` first. Without a valid token, `alcf-ai` exits with an authentication error naming that command.
///

## Model Serving Configuration

The authenticated catalog lists logical models, their deployments, and cluster health. Model records include capabilities and the usage limits that apply to your identity. Pilot and static deployment records report serving state.

```bash linenums="1"
#!/bin/bash

access_token=$(alcf-tokens get-token inference)

# Models, capabilities, and caller-specific usage limits
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/models" \
    -H "Authorization: Bearer ${access_token}"

# Gateway-managed and externally managed deployments
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/deployments/pilot" \
    -H "Authorization: Bearer ${access_token}"
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/deployments/static" \
    -H "Authorization: Bearer ${access_token}"

# Cluster health and maintenance notices
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/clusters" \
    -H "Authorization: Bearer ${access_token}"
```

### Model Capabilities

Each V2 `/api/catalog/v1/models` record exposes endpoints and context limits at the top level, with optional descriptive metadata in a nested `capabilities` object:

| Field | Description |
| ----- | ----------- |
| `name`, `aliases` | Names you can use as `model` in a request. |
| `supported_endpoints` | Gateway route suffixes the model accepts. |
| `max_model_len` | Maximum context window for an LLM, in tokens. `null` means no limit is published. |
| `limits` | Your limits: `max_user_concurrency` (concurrent requests), `rpm` (requests per minute), and `tpm` (tokens per minute). For `rpm` and `tpm`, `0` means no limit. |
| `pilot_deployments`, `static_deployments` | Where the model runs, and the state of each deployment. |
| `capabilities.attribution` | Model attribution text, when provided. |
| `capabilities.input_modalities` | Accepted input types: `text`, `image`, `video`, or `audio`. |
| `capabilities.streaming` | Whether streaming responses are supported. |
| `capabilities.reasoning.supported` | Whether the model supports reasoning. |
| `capabilities.reasoning.effort_levels` | Accepted reasoning effort values. |
| `capabilities.reasoning.default_effort` | Effort applied when a request omits one. |
| `capabilities.reasoning.separate_output` | Whether reasoning is returned separately from final content. The field or block type depends on the API protocol. |
| `capabilities.tool_calling.supported` | Whether the model supports tool calling. |

Context limits include input and generated output. Leave room for reasoning and the final answer. Accepted reasoning efforts are model-specific, not a universal set. Treat omitted optional capabilities as unknown rather than assuming support. See [API reasoning fields](api.md#reasoning-and-api-protocols) and [agent configuration](agents.md) for how clients use these capabilities.

#### Endpoint Values

Use route-form names exactly as they appear in `supported_endpoints` when filtering by endpoint:

| Model type | Current endpoint values |
| ---------- | ----------------------- |
| Chat and reasoning models | `chat/completions`, `responses`, `messages` |
| Embedding and genomics embedding models | `embeddings` |
| SAM 3 segmentation | `promptable-segmentation` |
| DINOv3 segmentation | `segmentation` |
| Triton models | `triton-rpc` |

The same catalog fields supply context limits and capabilities when `alcf-ai agent configure` configures an agent harness. See [Agents](agents.md#persistent-configuration).

/// note | Want to add a model?
To request a new model, please contact [ALCF Support](mailto:support@alcf.anl.gov?subject=Inference%20Endpoint%20Model%20Request).
///
