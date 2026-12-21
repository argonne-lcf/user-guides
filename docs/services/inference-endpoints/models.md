---
description: Find ALCF inference models, supported APIs, context limits, input types, reasoning, and tool-calling capabilities.
---

# Available Models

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
| Segmentation | Meta | facebook/sam3 | promptable-segmentation | — | — | — | — | — |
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
The [SAM 3](https://huggingface.co/facebook/sam3) and [DINOv3](https://github.com/facebookresearch/dinov3) models are deployed on Sophia. Install the [alcf-ai](https://pypi.org/project/alcf-ai/) package for the command line and Python toolkit. See [alcf-ai CLI and SDK](alcf-ai.md) for worked examples, including batch and DINOv3 segmentation.

If this is your first time using `alcf-ai`, run `alcf-tokens login inference` first. Without a valid token, `alcf-ai` exits with an authentication error naming that command.
///

## Model Serving Configuration

When available, model serving configuration details can be viewed for each cluster.

```bash linenums="1"
#!/bin/bash

# Get your access token
access_token=$(alcf-tokens get-token inference)

# Check serving configuration for all Sophia models
curl -X GET "https://inference-api.alcf.anl.gov/resource_server/sophia/models" \
    -H "Authorization: Bearer ${access_token}"

# Check serving configuration for a specific model (e.g., openai/gpt-oss-120b)
curl -X GET "https://inference-api.alcf.anl.gov/resource_server/sophia/models?model_id=openai/gpt-oss-120b" \
    -H "Authorization: Bearer ${access_token}"

# Check serving configuration for another cluster (e.g., Tara)
curl -X GET "https://inference-api.alcf.anl.gov/resource_server/tara/models" \
    -H "Authorization: Bearer ${access_token}"

# Check serving configuration for Minerva
curl --fail-with-body "https://inference-api.alcf.anl.gov/resource_server/minerva/models" \
    -H "Authorization: Bearer ${access_token}"
```

### Model Capabilities

Each model includes a versioned `capabilities` object describing what the deployment supports. The current schema is version 1:

| Field | Description |
| ----- | ----------- |
| `schema_version` | Version of the capability object. |
| `api_protocols` | API protocols the model accepts. |
| `context_window_tokens` | Maximum context window, in tokens. |
| `input_modalities` | Accepted input types. |
| `streaming` | Whether streaming responses are supported. |
| `reasoning.supported` | Whether the model supports reasoning. |
| `reasoning.effort_levels` | Accepted reasoning effort values. |
| `reasoning.default_effort` | Effort applied when a request omits one. |
| `reasoning.separate_output` | Whether reasoning is returned separately from final content; the field or block type depends on the API protocol. |
| `tool_calling.supported` | Whether the model supports tool calling. |

Optional fields are omitted when they do not apply, so clients should fall back to conservative defaults. Models served by vLLM also report `max_model_len`, `max_num_seqs`, `tool_call_parser`, and `enable_auto_tool_choice` alongside `capabilities`.

Context limits include input and generated output; leave room for reasoning and the final answer. Accepted reasoning efforts are model-specific, not a universal set. See [API reasoning fields](api.md#reasoning-and-api-protocols) and [agent configuration](agents.md) for how clients use these capabilities.

#### Possible Values

| Field | Values |
| ----- | ------ |
| `schema_version` | `1` |
| `api_protocols` | `chat_completions`, `responses`, `messages` |
| `context_window_tokens` | Any positive integer |
| `input_modalities` | `text`, `image`, `video` |
| `streaming` | `true`, `false` |
| `reasoning.supported` | `true`, `false` |
| `reasoning.effort_levels` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` |
| `reasoning.default_effort` | One of the model's `reasoning.effort_levels` |
| `reasoning.separate_output` | `true`, `false` |
| `tool_calling.supported` | `true`, `false` |

`alcf-ai ls-models <cluster>` returns the same objects and uses them to configure agent harnesses. See [alcf-ai CLI and SDK](alcf-ai.md).

/// note | Want to add a model?
To request a new model, please contact [ALCF Support](mailto:support@alcf.anl.gov?subject=Inference%20Endpoint%20Model%20Request).
///
