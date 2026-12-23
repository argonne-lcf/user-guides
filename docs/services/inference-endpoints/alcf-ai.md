---
description: Use the ALCF AI CLI and Python SDK for model discovery, inference, deployment selection, and segmentation data staging.
---

# alcf-ai CLI and SDK

[`alcf-ai`](https://pypi.org/project/alcf-ai/) is the ALCF AI Inference Service CLI and SDK. Its command line interface supports authentication, chat, model and deployment discovery, data staging, and image segmentation. It also configures and launches coding agents. The Python client (`alcf_ai.InferenceClient`) uses the same cached credentials.

The client defaults to `https://inference-api.alcf.anl.gov/api`. Its federated inference interface lets the gateway choose a deployment of the requested model. Its deployment interface pins a request to one deployment.

## Installation

`alcf-ai` requires Python 3.11+ and is published on [PyPI](https://pypi.org/project/alcf-ai/). Install both CLIs with any Python package manager:

```bash
uv tool install alcf-ai          # uv: one package per command, linked into ~/.local/bin
uv tool install alcf-tokens
pipx install alcf-ai alcf-tokens # pipx: both at once
pip install alcf-ai alcf-tokens  # pip: in your activated environment
```

To run the CLI without installing it, prefix the commands on this page with `uvx` or `pipx run` instead:

```bash
uvx alcf-ai version          # uv: run the latest release
pipx run alcf-ai version     # pipx
uvx alcf-ai@latest version   # bypass the uv cache to force the latest version
```

/// note | Client Help
`alcf-ai --help` lists the available commands. For a command group's subcommands and options, use its own help, such as `alcf-ai models --help`. Use `alcf-ai --version` or `alcf-ai version` to print the installed version.
///

See [Python Environments](../../dev-environment/python-environments.md) for the full comparison of package managers, and for using the [Python SDK](#python-sdk) in your own project.

### Upgrading from 0.x

Version 1.0 uses the [Federated API](api.md#how-the-federated-api-works), so you no longer choose a cluster:

| 0.x | 1.0 |
| --- | --- |
| `alcf-ai ls-models <system>`, `alcf-ai ls-endpoints` | `alcf-ai models ls` |
| `alcf-ai ls-jobs <system>` | `alcf-ai deployments ls` |
| `alcf-ai chat --cluster <system>` | `alcf-ai chat`, or add `--deployment` to choose one deployment |
| `alcf-ai agent run --default-cluster <system>` | `alcf-ai agent run`, or add `--deployment` to choose one deployment |
| `client.clusters("<system>").openai` | `client.openai` |

Also run `alcf-ai agent configure` again for each coding agent you set up with 0.x. See [Upgrading from alcf-ai 0.x](agents.md#upgrading-from-alcf-ai-0x).

## Authentication

`alcf-ai` reads the tokens cached by the shared [`alcf-tokens`](https://pypi.org/project/alcf-tokens/) CLI. Log in with Globus, then verify that the gateway accepts your inference token:

```bash
alcf-tokens login inference

# Verify that the inference token is accepted:
alcf-tokens test-token inference

# Print an access token for use with curl or another client:
token=$(alcf-tokens get-token inference)

# Show the identity the gateway sees:
alcf-ai whoami
```

`alcf-tokens login inference` requests the inference scopes only, so it does not ask you to authorize IRI, Globus Compute, or Globus Flows. Access tokens are refreshed automatically when they expire. The same token commands and cache are available through `alcf-ai auth`.

Running `alcf-tokens login` without a service name authorizes all supported ALCF services instead. `alcf-tokens list-services` lists them (`globus-transfer`, `globus-compute`, `globus-flows`, and `iri`), and `alcf-tokens clear-tokens` removes the cached tokens.

### Authorizing ALCF Data Transfer

SAM 3 and DINOv3 read inputs from and write results to your private staging area on the inference data-staging Globus collection. The `staging`, `sam3 submit-batch`, and `dinov3 submit` commands use HTTPS by default or Globus Transfer when you name a collection. `sam3 submit-image` uploads a local file over HTTPS or accepts the absolute cluster path or `file://` URI of an image already in your staging area. Use `staging` commands to bring collection-hosted input into that area first.

Always authorize the staging collection for HTTPS. If you use Globus Transfer, keep `inference` as the service name and authorize every source and destination collection in the **same** login:

```bash
STAGING=96c7390b-a3e8-4dd4-a327-1af7d143283e
MY_COLLECTION=eagle

# HTTPS uploads and downloads from this machine:
alcf-tokens login inference --authorize-transfer "$STAGING:https"

# Also transfer data from an ALCF or other Globus collection:
alcf-tokens login inference \
    --authorize-transfer "$STAGING:https" \
    --authorize-transfer "$MY_COLLECTION"
```

This example uses the ALCF `eagle` collection alias. Set `MY_COLLECTION` to a different alias or to your collection UUID as needed. Append `:data_access` to collections that require that scope for Transfer, which includes most institutional collections. The ALCF aliases `home`, `eagle`, and `flare` already include it. Repeat `--authorize-transfer` for every collection you use.

/// warning | Collection access requires an ALCF account
Globus maps these transfers to your ALCF account, so an active ALCF account must be linked to your Globus identity. Globus prompts you to link it, or to re-authenticate if you have not recently, when you consent to the transfer scopes.
///

/// note | Re-running login
Re-running `alcf-tokens login` with a different set of `--authorize-transfer` collections re-consents with the wider set, so pass every collection you want authorized in the same command.
///

## Discovering Models and Deployments

The catalog shows only resources available to you. [Available Models](models.md#browse-the-catalog) shows sample output and explains each status.

| Command | Description |
| ------- | ----------- |
| `alcf-ai models ls` | List models with live status and catalog details, ready models first. Use `--endpoint <endpoint>` to filter by endpoint. |
| `alcf-ai models get <model>` | Show a model's endpoints, limits, capabilities, and deployments. |
| `alcf-ai deployments ls` | List pilot and static deployments with live state. Use `--model <model>` to filter by model. |
| `alcf-ai deployments get <deployment>` | Show deployment details, including replica counts for pilot deployments. Pass a full deployment name from `alcf-ai deployments ls`. |
| `alcf-ai clusters ls` | List clusters with health and maintenance notices. |
| `alcf-ai access-groups ls` | List the access groups you qualify for. |

Model and deployment names include the full name shown by these commands. A deployment name identifies its cluster and model.

Use `--json` to print catalog records instead of a table. The catalog commands use the catalog API. See the [REST API](api.md) and [available models](models.md) for more detail.

## Chat from the Command Line

```bash
alcf-ai chat "How do I know Pi is irrational? Be concise."
```

| Option | Description |
| ------ | ----------- |
| `-m`, `--model` | Model name or alias. Takes precedence over `$ALCF_AI_MODEL`. Without either, the client selects `nemochonk-flash`, or the first chat-capable catalog model if that default is unavailable. |
| `-d`, `--deployment` | Pin the request to one deployment, such as `sophia/openai/gpt-oss-120b`. If `--model` is omitted, its model is inferred from the deployment. |
| `--api` | Select `chat`, `responses`, or `messages`. The default is `auto`. The client chooses the first dialect supported by the model in Chat Completions, Responses, Messages order. |
| `-s`, `--system` | System prompt or instruction to apply to the input. |
| `--stream` / `--no-stream` | Stream the response as it is generated. Default: `--stream`. Non-streaming responses render as Markdown. |
| `-t`, `--temp` | Sampling temperature. |
| `-n`, `--max-tokens` | Maximum number of tokens to generate. |
| `-i`, `--input-file` | Read additional user input from this file. |
| `--show-reasoning` | Print reasoning or thinking output when the model provides it separately. |
| `--json` | Print the raw response and disable streaming. |

The user message is built by joining, in order: piped stdin (if any), the contents of `--input-file` (if any), and the positional prompt:

```bash
cat report.md | alcf-ai chat \
    --model openai/gpt-oss-120b \
    --api responses \
    "Summarize this report in three bullets."

# Omit --model when the deployment identifies the model:
alcf-ai chat --deployment sophia/openai/gpt-oss-120b "Hello there!"
```

### Embeddings from the Command Line

`alcf-ai embed` accepts one or more texts and prints the OpenAI-format embeddings response as JSON. Use `--deployment`/`-d` to pin a specific deployment. When `--model` is omitted, the deployment identifies the embedding model:

```bash
alcf-ai embed --model mistralai/Mistral-7B-Instruct-v0.3-embed \
    "first text" "second text"

alcf-ai embed --deployment sophia/mistralai/Mistral-7B-Instruct-v0.3-embed \
    "text for this deployment"
```

### Cold Starts

Models that run in HPC jobs can start on demand. Chat waits through a cold start by default and displays an estimated startup time when one is available. Use `--no-wait` to fail fast, `--timeout` to change the maximum wait, or `alcf-ai models warmup <model>` to start a model explicitly.

For what each error means and what to do about it, see [Limits and Errors](api.md#limits-and-errors).

## Data Staging

Task models read only from your staging area. The `sam3` and `dinov3` commands stage inputs and retrieve results automatically. Use the standalone staging commands to inspect the staging area or to prepare inputs for the Python SDK:

```bash
alcf-ai staging info
alcf-ai staging upload hello.txt
alcf-ai staging upload -r images inputs/images
alcf-ai staging ls inputs
alcf-ai staging download hello.txt hello-copy.txt
```

Paths within the staging area are relative to it. Directories require `--recursive` or `-r`. The local examples use HTTPS and need no Globus software on your machine. For large or many-file datasets, use Globus Transfer instead:

```bash
alcf-ai staging upload -r /data/images inputs/images \
    --from-collection-id "$MY_COLLECTION"
alcf-ai staging download -r inputs/images /data/images-copy \
    --to-collection-id "$MY_COLLECTION"
```

With a collection, paths are interpreted as that collection sees them. `--to-collection-id` defaults to the input collection on the task-model commands, and otherwise results download over HTTPS beside the input.

## Image Segmentation

`alcf-ai` supports the SAM 3 and DINOv3 task models through their catalog names and native endpoints.

### SAM 3

Download an image, then segment the local file with a text prompt. The CLI uploads the file over HTTPS and returns the segmentation result directly:

```bash
curl --fail-with-body \
    https://raw.githubusercontent.com/masalim2/sam3-service/refs/heads/main/examples/images/groceries.jpg \
    --output groceries.jpg
alcf-ai sam3 submit-image groceries.jpg "Baguette" \
    --output result.json \
    --save-labelmap labels.npy
```

To segment an image that is already in your staging area, run:

```bash
alcf-ai staging info
alcf-ai sam3 submit-image <path> "Baguette" \
    --output result.json
```

Replace `<path>` with the image's absolute cluster path or equivalent `file://` URI, not a staging-relative path. `alcf-ai staging info` prints the cluster path for your staging area. Append the image's staging-relative name to that path to construct its full path.

For high-throughput workloads, bundle images and prompts into [WebDataset](https://github.com/webdataset/webdataset) tar archives. The FIRST repository provides [`sam3_create_webdataset.py`](https://github.com/argonne-lcf/FIRST/blob/main/scripts/sam3_create_webdataset.py) and [`sam3_preview.py`](https://github.com/argonne-lcf/FIRST/blob/main/scripts/sam3_preview.py) helper scripts. From a FIRST source checkout, install `numpy`, `pillow`, and `tifffile` with your package manager in a Python 3.12+ environment. Use a fresh, empty `test-wds` directory. The helper does not remove old input shards or results on reruns. Then run:

```bash
# Bundle .tiff images with three prompts, 100 images per tar:
python scripts/sam3_create_webdataset.py \
    /path/to/tiff-stack \
    .tiff \
    "Phloem Fibers" "Hydrated Xylem vessels" "Air-based Pith cells" \
    --output-dir test-wds --shard-size 100 --num-workers 4

# These SYNAPS-I images use the SYNAPS-I fine-tuned model.
# Submit every input shard synchronously:
(
    set -e
    for shard in test-wds/shard-[0-9][0-9][0-9][0-9][0-9].tar; do
        alcf-ai sam3 submit-batch "$shard" \
            --model sam3-synaps-i
    done
)
```

For local HTTPS inputs, each invocation accepts one tar, waits for inference, and downloads the result beside that input (for example, `shard-00000.tar` produces `shard-00000.results.tar`). Running the loop in a separate shell provides fail-fast behavior without changing your interactive shell settings, and the five-digit pattern excludes `.results.tar` files. Shard numbering starts at `00000`. For 101 images, the helper produces `shard-00000.tar` with 100 images and `shard-00001.tar` with 1 image.

`sam3 submit-batch` and `dinov3 submit` accept `--from-collection-id` and `--to-collection-id` for Globus Transfer. Stage collection-hosted images separately before `sam3 submit-image`, which has no collection options. Use `alcf-ai models ls --endpoint promptable-segmentation` to list available SAM 3 models and fine-tunes.

### DINOv3

DINOv3 segments a whole folder at once. The GPU dataloader batches over every image in the folder, and the results folder contains semantic masks and, with `--save-overlay`, color overlays:

```bash
alcf-ai dinov3 submit /path/to/image-folder \
    --output-dir ./results \
    --save-overlay

# Move a large folder with Globus Transfer instead:
alcf-ai dinov3 submit /path/to/image-folder \
    --from-collection-id "$MY_COLLECTION" \
    --save-overlay
```

One folder is one inference request. Shard a large dataset into subfolders and submit them concurrently for higher throughput. Both task-model commands accept `--model` to choose another catalog entry. DINOv3 also accepts `--checkpoint` to select one of the checkpoints its server launched with, by name rather than path.

## Python SDK

`InferenceClient` reuses the tokens cached by `alcf-tokens`. Use `client.catalog` for discovery and `client.inference` for federated inference. `client.deployment(name)` returns the same inference interface pinned to one deployment:

```python linenums="1"
from alcf_ai import InferenceClient

client = InferenceClient()

# Discover models and deployments available to you:
for model in client.catalog.models():
    print(model.name, model.supported_endpoints, model.max_model_len)

pilot_deployments = client.catalog.pilot_deployments()
static_deployments = client.catalog.static_deployments()
clusters = client.catalog.clusters()

# Let the gateway choose a deployment of the requested model:
for event in client.inference.chat_completions(
    "openai/gpt-oss-120b",
    [{"role": "user", "content": "Hello there!"}],
    stream=True,
):
    print(event.json())

# Pin inference to one deployment. The request still names its model:
pinned = client.deployment("sophia/openai/gpt-oss-120b")
body = pinned.messages(
    "openai/gpt-oss-120b",
    [{"role": "user", "content": "Hello there!"}],
    max_tokens=64,
)
print(body)
```

The federated client also provides `responses()` and `messages()`, which accept `stream=True` too, and `embeddings()`, which does not stream. [Streaming](api.md#stream-responses) avoids timeouts on long responses. `client.inference.post(endpoint, payload)` sends a non-LLM request or backend-specific fields directly. The convenience methods `client.catalog.get_model(name)`, `client.catalog.get_pilot_deployment(name)`, and `client.inference.warmup(model)` provide detailed lookups and cold-start handling.

### Official OpenAI and Anthropic Clients

`client.openai` targets the federated `/api/federated/v1` endpoint and refreshes its access token on every request. `client.anthropic` provides an equivalent federated Anthropic client and requires the `anthropic` package. It captures the current token when the property is accessed, so access `client.anthropic` again after the token expires to create a client with a fresh token:

```python linenums="1"
from alcf_ai import InferenceClient

client = InferenceClient()
oai = client.openai
stream = oai.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[{"role": "user", "content": "Hello there!"}],
    stream=True,
)
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="", flush=True)
```

### Staging and Task Models

Use `client.staging.stage_in()` and `client.staging.stage_out()` to move data. `client.staging.remote_path()` converts a staging result to the cluster path expected by a task model. Without a collection ID, these methods use HTTPS. Pass `from_collection_id=` or `to_collection_id=` for Globus Transfer and `recursive=True` for directories:

```python linenums="1"
from pathlib import Path

from alcf_ai import InferenceClient

client = InferenceClient()
staging = client.staging

# Upload a local WebDataset shard into your private staging area:
stagein = staging.stage_in(Path("shard.tar"), Path("shard.tar"))

# SAM 3 batch inference is synchronous, so there is no task ID to poll:
result = client.sam3.submit_batch(staging.remote_path(stagein))
print(result.result_path)

# Download the results tar beside the local input:
staging.stage_out(
    Path(Path(result.result_path).name),
    Path("shard.results.tar"),
)
```

For a single SAM 3 image, set `stagein` to that image's staging result, then call `client.sam3.submit_image(staging.remote_path(stagein), "Baguette")`. The returned result can save its label map with `save_labelmap()`. For DINOv3, stage a folder recursively, pass its remote path to `client.dinov3.submit(..., save_overlay=True)`, and stage out the results directory recursively. Staged data lives in a private subdirectory of the service's staging collection, with access restricted to your Globus identity.

### Timeouts

The CLI's `--timeout` limits only how long it waits through a cold start. It does not change HTTP request timeouts. `InferenceClient` uses `httpx` timeouts instead. By default, connect, write, and pool operations time out after 10 seconds, while each response read allows 900 seconds of inactivity. The read timeout is not a limit on the whole request, so a stream that continues producing data can run longer.

To change these HTTP timeouts, pass an `httpx.Timeout`. For example, allow up to 1,800 seconds of inactivity per response read:

```python
import httpx
from alcf_ai import InferenceClient

client = InferenceClient(timeout=httpx.Timeout(10.0, read=1800.0))
```

## Alternate Service URLs

The CLI and SDK default to the production base URL, `https://inference-api.alcf.anl.gov/api`. To target a different deployment of the service, export the `inference_base_url` environment variable, pass `--base-url` before the CLI command, or pass `base_url=` to `InferenceClient`. Include the `/api` prefix in the override:

```bash
alcf-ai --base-url http://localhost:8000/api models ls
```

```python
from alcf_ai import InferenceClient

client = InferenceClient(base_url="http://localhost:8000/api")
```
