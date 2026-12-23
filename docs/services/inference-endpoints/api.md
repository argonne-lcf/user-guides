---
description: "Call ALCF inference APIs for streaming chat, Responses, Messages, embeddings, and images, and handle errors."
---

# API Usage Examples

This page covers calling the ALCF Inference Service over HTTP: base URLs, streaming, each API, and what to do when a request is rejected. For the shortest working example, see the [Quick Start](index.md#api-access).

## Base URLs

All paths are under `https://inference-api.alcf.anl.gov`.

| Path | Use |
| ---- | --- |
| `/api/federated/v1` | Inference. The service chooses a cluster that serves the model. **Use this by default.** |
| `/api/federated/v1/models` | Models you can use, in the OpenAI format. |
| `/api/deployments/sophia~openai~gpt-oss-120b/v1` | Inference on [one specific deployment](#use-a-specific-deployment), here `sophia/openai/gpt-oss-120b`. |
| `/api/catalog/v1` | The [catalog](models.md#model-serving-configuration): model status, your limits, capabilities, deployments, and clusters. |
| `/api/health` | Public service health, without a token. Returns `200` with `{"status":"ok"}`, or `503` with a `detail` message when the service is degraded. |
| `/api/whoami` | The identity the service sees for your token. |

The inference endpoints are `chat/completions`, `responses`, `messages`, and `embeddings`, plus task-model endpoints such as `promptable-segmentation`. `alcf-ai models get <model>` shows which of them a model supports.

Every request needs an access token:

```bash
access_token=$(alcf-tokens get-token inference)
```

/// note | Token validity
Access tokens are valid for 48 hours. `alcf-tokens get-token inference` returns a new one when the old one has expired, so call it when you need a token instead of saving its output. You must log in again every 30 days.
///

## How the Federated API Works

A model can run on several clusters. Each running copy is a *deployment*, such as `sophia/openai/gpt-oss-120b`. When you send a request to the Federated API, the service:

- sends it to a deployment of the model that is healthy and has capacity
- balances load between deployments
- tries another deployment if one fails before the response starts
- leaves out clusters that are down for maintenance

You name only the model. Some models have more than one name; for example, `gpt-oss-120b` also works for `openai/gpt-oss-120b`.

## Stream Responses

Set `"stream": true` on requests to the Federated API. A request without streaming sends nothing back until the whole answer is ready. A long answer, or a long reasoning phase, can then exceed a timeout in your client or in a proxy along the way, and the work is lost. A streamed response starts sooner and keeps the connection active.

/// tab | Python (OpenAI SDK)

```python linenums="1"
from openai import OpenAI
from alcf_tokens.auth import get_access_token

client = OpenAI(
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1",
    api_key=get_access_token("inference"),
)

stream = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[{"role": "user", "content": "What are the symptoms of diabetes?"}],
    stream=True,
    stream_options={"include_usage": True},  # token counts in the last chunk
)
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="", flush=True)
    if chunk.usage:
        print("\n", chunk.usage)
```

///

/// tab | Python (Anthropic SDK)

```python linenums="1"
from anthropic import Anthropic
from alcf_tokens.auth import get_access_token

# The Anthropic SDK adds /v1/messages itself, so leave out /v1 here.
client = Anthropic(
    base_url="https://inference-api.alcf.anl.gov/api/federated",
    auth_token=get_access_token("inference"),
)

with client.messages.stream(
    model="openai/gpt-oss-120b",
    max_tokens=1024,
    messages=[{"role": "user", "content": "What are the symptoms of diabetes?"}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

///

/// tab | cURL

```bash linenums="1"
access_token=$(alcf-tokens get-token inference)

curl --no-buffer https://inference-api.alcf.anl.gov/api/federated/v1/chat/completions \
    -H "Authorization: Bearer ${access_token}" \
    -H "Content-Type: application/json" \
    -d '{
        "model": "openai/gpt-oss-120b",
        "messages": [{"role": "user", "content": "What are the symptoms of diabetes?"}],
        "stream": true
    }'
```

///

/// tab | alcf-ai

```bash
alcf-ai chat -m openai/gpt-oss-120b "What are the symptoms of diabetes?"
```

///

Read the stream until its completion event rather than stopping at the first text. If you must send a request without streaming, set your client's read timeout to several minutes.

## Use a Specific Deployment

Send requests to one deployment when you need results from the same hardware each time, or want to compare clusters. There is no failover: if the deployment is down, the request fails.

List the deployments of a model with `alcf-ai models get <model>`:

![Model details showing limits, endpoints, context window, and three deployments](images/alcf-ai-models-get.png)

Then use one of them:

/// tab | alcf-ai

```bash
alcf-ai chat -d sophia/openai/gpt-oss-120b "Hello!"
alcf-ai agent run claude -d tara/nemochonk-flash
```

///

/// tab | URL

Copy the full name from `alcf-ai deployments ls` and replace each `/` with `~`. `sophia/openai/gpt-oss-120b` becomes:

```text
https://inference-api.alcf.anl.gov/api/deployments/sophia~openai~gpt-oss-120b/v1
```

The `model` in the request is still the model's name, not the deployment's. The two can differ: `alcf-ai deployments get <name>` shows the model of a deployment.

///

/// tab | Python (alcf-ai)

```python
from alcf_ai import InferenceClient

client = InferenceClient()
client.deployment("sophia/openai/gpt-oss-120b").chat_completions(
    "openai/gpt-oss-120b", [{"role": "user", "content": "Hello!"}]
)
```

///

## Reasoning and API Protocols

For models advertising all three protocols, use the appropriate native federated endpoint and request fields. `openai/gpt-oss-120b` supports all three protocols and accepts the `low` effort used below. Check each model's published [capabilities](models.md#model-capabilities) for its accepted efforts and default. Controls are model- and backend-specific, so do not copy one protocol's payload unchanged to another.

| Protocol | Federated endpoint suffix | Effort request fields | Separate reasoning and final output |
| --- | --- | --- | --- |
| Chat Completions | `/chat/completions` | `"reasoning_effort": "low"` | Reasoning appears alongside `choices[0].message.content`. Streaming uses reasoning and content deltas. |
| Responses | `/responses` | `"reasoning": {"effort": "low"}` | Reasoning items and message items appear in `output`. Final text blocks have type `output_text`. |
| Messages | `/messages` | `"thinking": {"type": "adaptive"}, "output_config": {"effort": "low"}` | `thinking` and `text` blocks in `content`. |

When `reasoning.separate_output` is true, read final content separately from reasoning. The output-token budget includes reasoning. A very small budget can end before any final text appears. Responses uses `input` and `max_output_tokens`, rather than Chat Completions' `messages` and `max_tokens`. Messages requires `max_tokens` and uses its own message and tool schemas.

For tool calling, use each API's native tool schema and return tool results using that same protocol. Model tool calling does not imply support for provider-specific built-in tools such as web search.

## Vision Language Models

Send images to a model whose features include `image` in `alcf-ai models ls`:

```python linenums="1"
import base64
from pathlib import Path

from openai import OpenAI
from alcf_tokens.auth import get_access_token

client = OpenAI(
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1",
    api_key=get_access_token("inference"),
)
image = base64.b64encode(Path("scientific_diagram.png").read_bytes()).decode()

stream = client.chat.completions.create(
    model="nemochonk-flash",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe the key components in this scientific diagram"},
                {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{image}"}},
            ],
        }
    ],
    stream=True,
    max_tokens=1024,
)
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="", flush=True)
```

A request can be at most 20 MB.

`nemochonk-flash` defaults to high reasoning effort, which can consume much of the `max_tokens` budget before final content is generated. If the final content is empty, increase the budget and inspect reasoning and final content separately. An empty final response is not necessarily an API error.

## Embeddings

List the embedding models with `alcf-ai models ls --endpoint embeddings`. Embedding requests do not stream.

```python linenums="1"
from openai import OpenAI
from alcf_tokens.auth import get_access_token

client = OpenAI(
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1",
    api_key=get_access_token("inference"),
)

response = client.embeddings.create(
    model="google/embeddinggemma-300m",
    input=["The food was delicious.", "The waiter was friendly."],
)
print(len(response.data), "vectors of length", len(response.data[0].embedding))
```

## Prompt Caching

When requests share a long beginning, such as the turns of one conversation, a model server can reuse its work on that part. To help the service send related requests to the same server, give them the same `X-ALCF-Session-ID` header, and use a different value for each conversation:

```python
client.chat.completions.create(..., extra_headers={"X-ALCF-Session-ID": "<value>"})
```

Models with session affinity enabled then prefer the server that handled that session last. If it is unavailable or full, the service chooses another one. This is best effort, not a guarantee.

[Coding agents](agents.md) and Open WebUI send their own session headers, which also work. The service uses the first of these that has a value: `X-ALCF-Session-ID`, `X-Claude-Code-Session-Id`, `session-id`, `thread-id`, `X-Session-Id`, `x-session-affinity`, `x-opencode-session`, `X-OpenWebUI-Chat-Id`.

## Limits and Errors

### 429: You Reached a Limit {#rate-limits}

Limits apply to each user and model. See yours under "Your limits" in `alcf-ai models get <model>`. A model can limit your concurrent requests, requests per minute, and tokens per minute.

| Message | What to do |
| ------- | ---------- |
| `Concurrent requests above ...` | Wait for earlier requests to finish. Send fewer at once. |
| `Requests per minute above ...` | Wait for the number of seconds in `Retry-After`. |
| `Tokens per minute above ...` | Wait for the number of seconds in `Retry-After`. Shorten prompts, or lower the output token limit. |
| `Too many requests from your IP address` | Slow down. This limit counts all requests from one network address, for all models. |

A single request that is larger than your token limit allows returns `400` with the code `request_too_large` instead. Retrying it does not help. Shorten the prompt or lower the output token limit.

### 503: No Capacity Right Now {#on-demand-starts-and-503-responses}

Some models run all the time. Others start when there is demand and stop when idle, and busy models may add copies. A `503` tells you which situation applies:

| Situation | `Retry-After` | What to do |
| --------- | ------------- | ---------- |
| **Starting.** The message says the model is starting, or that a replica will be started. | Yes | Retry until it is ready. `error.info.startup_eta_sec` estimates the remaining seconds. Startup can take from a few minutes to half an hour, or longer if the cluster is full. |
| **Busy.** `Backend saturated` | Yes | Retry after the delay, or use another model. |
| **Recovering.** `Backend in cooldown phase` | Yes | Retry after the delay. The service paused a deployment that was returning errors. |
| **Maintenance.** The message contains a maintenance notice. | Yes | Check `alcf-ai clusters ls`, and use another model until the work is finished. |
| **Cannot start.** `Model ... cannot start` (code `startup_blocked`) | No | Use another model. This one is turned off, does not start on demand, or does not fit on the cluster now. |

To start a model ahead of time and wait until it is ready:

```bash
alcf-ai models warmup <model>
```

### Retry Automatically

The OpenAI and Anthropic SDKs retry on their own, and follow `Retry-After` when the delay is short. By default they give up after two retries. For busy models, set a higher number:

```python
client = OpenAI(
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1",
    api_key=get_access_token("inference"),
    max_retries=6,
)
```

Do not rely on these retries for a model that is starting, because startup takes much longer. Run `alcf-ai models warmup <model>` first. `alcf-ai chat` waits for a starting model and shows a countdown, but does not retry when a model is busy. Pass `--no-wait` to stop right away instead.

### Other Status Codes

| Status | Meaning | What to do |
| ------ | ------- | ---------- |
| `400` | The request is invalid or too large. | Correct or shorten it. Do not retry it unchanged. |
| `401` / `403` | Your token is missing or expired, or you do not have access. | Run `alcf-tokens login inference`, and check `alcf-ai access-groups ls`. |
| `404` | No such model or deployment, or the model does not support this endpoint. | Check `alcf-ai models ls` and `alcf-ai models get <model>`. |
| `410` | The model or deployment was retired. | Check `error.info` for a replacement model or URL. |
| `413` | The request is over 20 MB. | Send less data in one request. For segmentation models, use [data staging](https://github.com/argonne-lcf/FIRST/blob/main/packages/client/README.md#data-staging). |
| `502` / `504` | The model failed or timed out on every attempt. | Retry later, and [stream the response](#stream-responses). |
| `500` | An error in the service. | Contact [ALCF Support](mailto:support@alcf.anl.gov?subject=Inference%20Endpoint) with the `error.error_id` from the response. |

Other `4xx` errors come from the model server, for example when a prompt is longer than the context window.

## Migrating from FIRST V1

The old URLs contain `/resource_server/` and name a cluster. They still work for now, without failover, but are deprecated and will be removed. For most code, the base URL is the only change:

| Old | New |
| --- | --- |
| `/resource_server/<system>/vllm/v1/...` or `/resource_server/<system>/api/v1/...` | `/api/federated/v1/...` |
| `/resource_server/<system>/models` | `/api/catalog/v1/models` |
| `/resource_server/<system>/jobs` | `/api/catalog/v1/deployments/pilot` |
| `/resource_server/list-endpoints` | `/api/catalog/v1/models` |

The [FIRST V1 migration guide](https://github.com/argonne-lcf/FIRST/blob/main/docs/appendix-v1-migration.md) maps every route. For the command line tool and Python SDK, see [Upgrading from alcf-ai 0.x](https://github.com/argonne-lcf/FIRST/blob/main/packages/client/README.md#upgrading-from-alcf-ai-0x) in the `alcf-ai` README. For coding agents, see [Agents](agents.md#upgrading-from-alcf-ai-0x).

The JSONL batch service (`/batches`) is retired. Send concurrent requests to the Federated API instead, up to your limit for the model. `alcf-ai sam3 submit-batch` is a separate workflow for [SAM 3 image shards](https://github.com/argonne-lcf/FIRST/blob/main/packages/client/README.md#segment-images-with-sam3).
