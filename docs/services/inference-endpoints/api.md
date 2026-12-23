---
description: Call ALCF inference APIs for chat, Responses, Messages, streaming, reasoning, embeddings, and images.
---

# API Usage Examples

## Federated and Deployment Endpoints

The gateway provides federated inference, deployment-pinned inference, and catalog APIs. Federated inference separates model selection from cluster selection: the gateway chooses among every deployment of the model named in the request. Use a deployment-pinned route only when the request must run on a specific deployment.

| Purpose | Base URL or prefix |
| --- | --- |
| Federated inference (recommended) | `https://inference-api.alcf.anl.gov/api/federated/v1` |
| Inference pinned to one deployment | `https://inference-api.alcf.anl.gov/api/deployments/` |
| Model and deployment catalog | `https://inference-api.alcf.anl.gov/api/catalog/v1` |
| Public service health | `https://inference-api.alcf.anl.gov/api/health` |

The catalog also provides `deployments/pilot`, `deployments/static`, `clusters`, and `access-groups`. Identity and staging use `/api/whoami` and `/api/data/v1/staging`, respectively.

Unlike the catalog and inference APIs, `/api/health` is public and requires no authentication. It returns `200` with `{"status":"ok"}`. A degraded gateway returns `503` with `{"status":"degraded","detail":"..."}` describing the problem.

Federated inference supports `/models`, `/chat/completions`, `/responses`, `/messages`, and `/embeddings`, plus task-model routes such as `/promptable-segmentation`. Each model supports only its published subset. See [Available Models](models.md) and [Model Capabilities](models.md#model-capabilities).

The following example discovers catalog models and submits a federated request. Because `nemochonk-nano` has Minerva and Tara deployments, the gateway selects an eligible deployment without requiring a cluster-specific URL:

```bash
access_token=$(alcf-tokens get-token inference)

# Discover models and their capabilities
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/models" \
    -H "Authorization: Bearer ${access_token}"

# Let the gateway choose a deployment
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/federated/v1/chat/completions" \
    -H "Authorization: Bearer ${access_token}" \
    -H "Content-Type: application/json" \
    -d '{
            "model": "nemochonk-nano",
            "messages": [{"role": "user", "content": "Explain quantum computing in simple terms."}]
        }'
```

To pin a request, replace each `/` in the deployment name with `~` in the URL. For example, deployment `minerva/nemochonk-nano` uses this base URL:

```text
https://inference-api.alcf.anl.gov/api/deployments/minerva~nemochonk-nano/v1
```

OpenAI-compatible SDKs use the inference base URLs exactly as shown above. The Anthropic SDK appends `/v1/messages` itself, so its federated `base_url` is `https://inference-api.alcf.anl.gov/api/federated`, without the trailing `/v1`.

## Querying Endpoint Status

/// details | Querying Endpoint Status

The authenticated catalog reports the models you can use, the state of their pilot and static deployments, and cluster health. Model details include capabilities and your usage limits.

//// tab | alcf-ai CLI

```bash
alcf-ai models ls
alcf-ai models get nemochonk-nano
alcf-ai deployments ls
alcf-ai deployments get sophia/openai/gpt-oss-120b
alcf-ai clusters ls
```

Every listing command accepts `--json` to print the raw catalog records.
////

//// tab | cURL

```bash linenums="1"
#!/bin/bash

access_token=$(alcf-tokens get-token inference)

# Models, including capabilities and your usage limits
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/models" \
    -H "Authorization: Bearer ${access_token}"

# Gateway-managed deployments and detailed replica counts for one deployment
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/deployments/pilot" \
    -H "Authorization: Bearer ${access_token}"
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/deployments/pilot/sophia/openai/gpt-oss-120b" \
    -H "Authorization: Bearer ${access_token}"

# Externally managed deployments and cluster health
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/deployments/static" \
    -H "Authorization: Bearer ${access_token}"
curl --fail-with-body "https://inference-api.alcf.anl.gov/api/catalog/v1/clusters" \
    -H "Authorization: Bearer ${access_token}"
```
////
///

## Chat Completions

/// details | Chat Completions

Chat Completions provides conversational inference through an OpenAI-compatible API. These examples use federation to select any eligible deployment of `openai/gpt-oss-120b`.

//// tab | cURL

```bash linenums="1"
#!/bin/bash
access_token=$(alcf-tokens get-token inference)

curl --fail-with-body "https://inference-api.alcf.anl.gov/api/federated/v1/chat/completions" \
    -H "Authorization: Bearer ${access_token}" \
    -H "Content-Type: application/json" \
    -d '{
            "model": "openai/gpt-oss-120b",
            "temperature": 0.2,
            "max_tokens": 150,
            "messages": [{"role": "user", "content": "What are the symptoms of diabetes?"}]
        }'
```
////

//// tab | Python (OpenAI SDK)

```python linenums="1"
from openai import OpenAI
from alcf_tokens.auth import get_access_token

access_token = get_access_token("inference")
client = OpenAI(
    api_key=access_token,
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1"
)

response = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[{"role": "user", "content": "What are the symptoms of diabetes?"}]
)
print(response.choices[0].message.content)
```
////

To require a specific cluster, use the appropriate deployment from `alcf-ai deployments ls --model openai/gpt-oss-120b` and change the base URL as described under [Federated and Deployment Endpoints](#federated-and-deployment-endpoints).
///

## Reasoning and API Protocols

For models advertising all three protocols, use the appropriate native federated endpoint and request fields. `openai/gpt-oss-120b` supports all three protocols and accepts the `low` effort used below. Check each model's published [capabilities](models.md#model-capabilities) for its accepted efforts and default. Controls are model- and backend-specific, so do not copy one protocol's payload unchanged to another.

| Protocol | Federated endpoint suffix | Effort request fields | Separate reasoning and final output |
| --- | --- | --- | --- |
| Chat Completions | `/chat/completions` | `"reasoning_effort": "low"` | Reasoning appears alongside `choices[0].message.content`. Streaming uses reasoning and content deltas. |
| Responses | `/responses` | `"reasoning": {"effort": "low"}` | Reasoning items and message items appear in `output`. Final text blocks have type `output_text`. |
| Messages | `/messages` | `"thinking": {"type": "adaptive"}, "output_config": {"effort": "low"}` | `thinking` and `text` blocks in `content`. |

When `reasoning.separate_output` is true, read final content separately from reasoning. The output-token budget includes reasoning. A very small budget can end before any final text appears. Responses uses `input` and `max_output_tokens`, rather than Chat Completions' `messages` and `max_tokens`. Messages requires `max_tokens` and uses its own message and tool schemas.

Add `"stream": true` to request server-sent events when streaming is advertised, and use `curl --no-buffer` when inspecting them. Consume the protocol's completion event rather than stopping after the first text or reasoning chunk. For tool calling, use each API's native tool schema and return tool results using that same protocol. Model tool calling does not imply support for provider-specific built-in tools such as web search.

## Vision Language Models

/// details | Vision Language Models

Use Chat Completions with a model whose catalog capabilities include image input. This example uses `mistral-large-4-nvfp4` through federation.

//// tab | Python (OpenAI SDK)

```python linenums="1"
from openai import OpenAI
import base64
from alcf_tokens.auth import get_access_token

access_token = get_access_token("inference")
client = OpenAI(
    api_key=access_token,
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1"
)

def encode_image(image_path):
    with open(image_path, "rb") as image_file:
        return base64.b64encode(image_file.read()).decode('utf-8')

image_path = "scientific_diagram.png" # Replace with your image
base64_image = encode_image(image_path)

response = client.chat.completions.create(
    model="mistral-large-4-nvfp4",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe the key components in this scientific diagram"},
                {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{base64_image}"}}
            ]
        }
    ],
    max_tokens=300
)
print(response.choices[0].message.content)
```
////
///

## Embeddings

/// details | Embeddings

This endpoint generates vector embeddings from text. Choose a model whose catalog entry lists `embeddings`.

//// tab | Python (OpenAI SDK)

```python linenums="1"
from openai import OpenAI
from alcf_tokens.auth import get_access_token

access_token = get_access_token("inference")
client = OpenAI(
    api_key=access_token,
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1"
)

response = client.embeddings.create(
  model="mistralai/Mistral-7B-Instruct-v0.3-embed",
  input="The food was delicious and the waiter...",
  encoding_format="float"
)
print(response.data[0].embedding)
```
////
///

## Rate Limits

FIRST applies per-model usage limits to each caller for token rate, request rate, and concurrent requests. The catalog returns the limits that apply to your identity:

```bash
alcf-ai models get <model>
```

Temporary token-rate, request-rate, and concurrency rejections return `429 Too Many Requests`, normally with a `Retry-After` header. By contrast, a request whose estimated tokens exceed the per-request burst allowance returns `400` with error code `request_too_large` and no `Retry-After` header. Waiting cannot make that unchanged request admissible. A separate site-wide request-rate limit applies per IP address. If a `429` reports too many requests from your address, slow down your requests.

## On-Demand Starts and 503 Responses

Models running in HPC jobs can start on demand. A cold start or fully busy model returns `503 Service Unavailable` with `Retry-After`. During a cold start, the error can include an optional startup estimate in `error.info.startup_eta_sec`. Stock OpenAI and Anthropic SDKs honor `Retry-After` automatically.

The `alcf-ai` CLI displays a countdown and retries when the response carries cold-start information. It does not wait through a fully busy response without that information. Use `alcf-ai chat --no-wait` to disable cold-start retries. A `503` without `Retry-After` or with a `startup_blocked` reason will not improve on an immediate retry. Use `alcf-ai models warmup <model>` to request a cold start and wait for it explicitly.

```bash
alcf-ai models warmup <model>
```

## Error Handling and Retries

| Status | Meaning | Action |
| --- | --- | --- |
| `400` | Invalid request, or `request_too_large` above the per-request burst allowance | Correct or reduce the request. For `request_too_large`, reduce prompt or maximum output tokens. Do not retry the unchanged request. |
| `401` / `403` | Missing or expired token, or no access to the model | Refresh your login and check `alcf-ai access-groups ls`. |
| `404` | Unknown model or deployment, or an endpoint the model does not support | Check `alcf-ai models ls` and the model's supported endpoints. |
| `410` | The model or deployment was retired | Check `error.info` for a replacement model or base URL. |
| `413` | Request body exceeds 20 MB | Use data staging instead of sending large inputs inline. |
| `429` | Metered rate or concurrency limit, including the site-wide per-IP limit | Honor `Retry-After` when present. Slow down or reduce concurrency. |
| `500` | Gateway error | Report it with `error.error_id` from the response. |
| `502` | Every attempted backend failed | Retry later. Report persistent failures. |
| `503` | Cold start, busy capacity, maintenance, blocked startup, or degraded service health | Follow the [503 guidance](#on-demand-starts-and-503-responses). `alcf-ai clusters ls` reports cluster maintenance. |
| `504` | Every attempted backend timed out | Retry later. Report persistent failures. |

For more examples and SDK error-handling details, see the [FIRST client guide](https://github.com/argonne-lcf/FIRST/blob/main/packages/client/README.md).

## Migrating from FIRST V1

FIRST V2 retains deprecated `/resource_server/...` compatibility routes so existing V1 clients can continue temporarily. New code should use the `/api` routes documented above. See the [FIRST V1 migration guide](https://github.com/argonne-lcf/FIRST/blob/main/docs/appendix-v1-migration.md) for route mappings.

The V1 general JSONL batch service is retired and is not offered as a V2 endpoint. The [SAM3 task workflow](alcf-ai.md#sam-3) includes `submit-batch` for WebDataset image shards. It is not a general-purpose replacement for JSONL batch inference.

### Upgrading from alcf-ai 0.x

Run the current client's configuration command again for each agent you configured with 0.x:

```bash
uvx alcf-ai@latest agent configure <agent>
```

For OpenCode, Pi, and Codex, this replaces per-cluster `/resource_server` providers with a federated provider and carries default model selections over. Other providers and settings are preserved. For OpenCode and Pi, a legacy provider is kept with a warning if a setting names a model that is not being configured. Old per-cluster Codex profiles are listed for you to delete rather than removed automatically.

The `--default-cluster` option was removed in alcf-ai 1.0. Use `agent run --deployment` with a full deployment name from `alcf-ai deployments ls` to pin one deployment, or omit it to let the gateway choose.
