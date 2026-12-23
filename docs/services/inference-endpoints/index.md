---
description: "Get started with the ALCF Inference Service: log in, find a model, chat, start a coding agent, and call the API."
---

# ALCF Inference Endpoints

The ALCF Inference Service gives you access to open models running on ALCF systems. It works from anywhere with an internet connection, including your own machine, through a command line tool, OpenAI- and Anthropic-compatible APIs, and a [web interface](#web-ui). Log in with an ALCF account or another [supported identity provider](#supported-identity-providers).

## Quick Start

The commands below use [`uv`](https://docs.astral.sh/uv/getting-started/installation/), which runs the tools without a separate install step. To install them instead, run `pip install alcf-ai alcf-tokens` and leave out `uvx`.

### 1. Log In

```bash
uvx alcf-tokens login inference
```

### 2. Find a Model

```bash
uvx alcf-ai models ls
```

![Terminal listing of chat models with their status, context window, features, and clusters](images/alcf-ai-models-ls.png)

Models marked `ready` answer right away. Most `offline` models start when you send them a request. See [Available Models](models.md).

### 3. Chat

```bash
uvx alcf-ai chat "Explain quantum computing in simple terms."
```

This uses the default model, `nemochonk-flash`. Add `-m <model>` to choose another. The [`alcf-ai` README](https://github.com/argonne-lcf/FIRST/blob/main/packages/client/README.md) documents every command and the Python SDK.

### 4. Start a Coding Agent

Run Claude Code, OpenCode, Codex, or Aider on an ALCF model. The agent must already be [installed](agents.md#installation). Its own settings files are not changed.

```bash
uvx alcf-ai agent run claude
```

![Claude Code session running on the nemochonk-flash model](images/alcf-ai-agent.png)

See [Agents](agents.md) to choose a model, set an agent up permanently, or use Pi.

## API Access

Any OpenAI- or Anthropic-compatible client works with the service. Set its base URL to the **Federated API** and use an access token as the API key:

```text
https://inference-api.alcf.anl.gov/api/federated/v1
```

/// tab | OpenAI SDK

```python
# pip install openai alcf-tokens
from openai import OpenAI
from alcf_tokens.auth import get_access_token

client = OpenAI(
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1",
    api_key=get_access_token("inference"),
)

stream = client.chat.completions.create(
    model="nemochonk-flash",
    messages=[{"role": "user", "content": "Explain quantum computing in simple terms."}],
    stream=True,
)
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="", flush=True)
```

///

/// tab | cURL

```bash
access_token=$(uvx alcf-tokens get-token inference)

curl --no-buffer https://inference-api.alcf.anl.gov/api/federated/v1/chat/completions \
    -H "Authorization: Bearer ${access_token}" \
    -H "Content-Type: application/json" \
    -d '{
        "model": "nemochonk-flash",
        "messages": [{"role": "user", "content": "Explain quantum computing in simple terms."}],
        "stream": true
    }'
```

///

- **Name a model, not a cluster.** The Federated API sends each request to a cluster that serves the model, balances load between clusters, and fails over when one is unavailable. You can still [use one specific deployment](api.md#use-a-specific-deployment).
- **Stream responses.** Set `stream` to `true`. Tokens arrive as they are generated, so a long answer does not end in a timeout with nothing to show for it.
- **Existing code with `/resource_server/` URLs** still works, but those URLs are deprecated. See [Migrating from FIRST V1](api.md#migrating-from-first-v1).

See [API Usage](api.md) for the Responses, Messages, and Embeddings APIs, image input, and reasoning.

/// details | Deprecated: `inference_auth_token.py`

Use `alcf-tokens` instead of this script. If existing code still depends on it, install `globus-sdk` and `packaging`, then run:

```bash
wget https://raw.githubusercontent.com/argonne-lcf/inference-endpoints/refs/heads/main/inference_auth_token.py
python inference_auth_token.py authenticate
python inference_auth_token.py get_access_token
```

If authentication fails, run `python inference_auth_token.py authenticate --force`. The script saves its tokens in `~/.globus/app/58fdd3bc-e1c3-4ce5-80ea-8d6b87cfb944/inference_app/tokens.json`.
///

## When a Request Is Rejected

| Status | Meaning | What to do |
| ------ | ------- | ---------- |
| `429` | You reached one of your own limits for this model. | Wait for the time in the `Retry-After` header, or send fewer requests at once. `alcf-ai models get <model>` shows your limits. |
| `503` with `Retry-After` | The model is starting, or every copy of it is busy. | Retry after that time. `alcf-ai chat` waits for a starting model for you. |
| `503` without `Retry-After` | The model cannot start now. | Use another model from `alcf-ai models ls`. |

See [Limits and Errors](api.md#limits-and-errors) for each case in detail.

## Web UI

Visit [https://inference.alcf.anl.gov/](https://inference.alcf.anl.gov/) and log in with a supported identity provider. Select a model from the dropdown menu and start a conversation.

![Inference Endpoints Web UI](../files/openwebui.png)

The model menu shows the status of each model:

- **Live**: ready for immediate use.
- **Starting**: nodes acquired, but the model is still loading.
- **Queued**: nodes requested, and waiting in the queue for available resources.
- **Offline**: queued when a user sends a request.
- **All**: lists all models regardless of their status.

For features such as RAG (Retrieval-Augmented Generation) and function calling, see the [Open WebUI documentation](https://docs.openwebui.com/).

## Supported Identity Providers

You can log in to the Web UI and the API with credentials from any of these institutions:

/// html | div
    attrs: {class: no-sort}

| alcf.anl.gov | ameslab.gov | anl.gov | bnl.gov | fnal.gov | hpc-dtn-auth.lanl.gov | inl.gov |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **jlab.org** | **lbl.gov** | **llnl.gov** | **nersc.gov** | **netl.doe.gov** | **nrel.gov** | **nlr.gov** |
| **ornl.gov** | **pppl.gov** | **pnnl.gov** | **sandia.gov** | **slac.stanford.edu** |   |   |

///

## System Details

### Available Clusters

The Federated API uses all of these clusters. `alcf-ai clusters ls` shows their current health and any maintenance notices.

| Cluster | Hardware |
| ------- | -------- |
| [Sophia](../../sophia/getting-started.md) | NVIDIA A100 |
| [Metis](../../ai-testbed/sn40l_inference/index.md) | SambaNova SN40L |
| [Minerva](https://www.alcf.anl.gov/minerva) | NVIDIA B200 |
| [Tara](https://www.alcf.anl.gov/tara) | NVIDIA GH200 |

For extended model runtimes, reservations, or private model deployments, contact [ALCF Support](mailto:support@alcf.anl.gov?subject=Inference%20Endpoint).

## Troubleshooting

- **Permission denied, or an authentication error:** Your login may have expired. ALCF policy requires you to log in again every 30 days. Log out of Globus at [app.globus.org/logout](https://app.globus.org/logout), then run `alcf-tokens login inference`.
- **`IdentityMismatchError: Detected a change in identity`:** You logged in with a Globus identity that is not linked to the one you used before. Run `alcf-tokens clear-tokens`, then log in again.
- **`404` for a model:** Check the name with `alcf-ai models ls`. If the model is restricted to a group, `alcf-ai access-groups ls` lists the groups you belong to.
- **A request times out:** [Stream the response](api.md#stream-responses).

## Notifications

To receive notifications about new models, scheduled maintenance, and policy updates, join the [mailing list](https://mailman.cels.anl.gov/mailman3/lists/inference-service-notify.lists.alcf.anl.gov/).

## Acknowledgements

This work was supported by the U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research, under Contract No. DE-AC02-06CH11357. This research used resources of the Argonne Leadership Computing Facility, which is a DOE Office of Science User Facility.

### Citations

If you use the Inference Service for your publications, please add the Non-INCITE, Non-ALCC ALCF Acknowledgement from the [ALCF Policies](../../policies/alcf-acknowledgement-policy.md).

Additionally, please cite our paper:

```tex
@inproceedings{10.1145/3731599.3767346,
  author = {Tanikanti, Aditya and C\^{o}t\'{e}, Benoit and Guo, Yanfei and Chen, Le and Saint, Nickolaus and Chard, Ryan and Raffenetti, Ken and Thakur, Rajeev and Uram, Thomas and Foster, Ian and Papka, Michael E. and Vishwanath, Venkatram},
  title = {FIRST: Federated Inference Resource Scheduling Toolkit for Scientific AI Model Access},
  year = {2025},
  isbn = {9798400718717},
  publisher = {Association for Computing Machinery},
  address = {New York, NY, USA},
  url = {https://doi.org/10.1145/3731599.3767346},
  doi = {10.1145/3731599.3767346},
  abstract = {We present the Federated Inference Resource Scheduling Toolkit (FIRST), a framework enabling Inference-as-a-Service across distributed High-Performance Computing (HPC) clusters. FIRST provides cloud-like access to diverse AI models, like Large Language Models (LLMs), on existing HPC infrastructure. Leveraging Globus Auth and Globus Compute, the system allows researchers to run parallel inference workloads via an OpenAI-compliant API on private, secure environments. This cluster-agnostic API allows requests to be distributed across federated clusters, targeting numerous hosted models. FIRST supports multiple inference backends (e.g., vLLM), auto-scales resources, maintains "hot" nodes for low-latency execution, and offers both high-throughput batch and interactive modes. The framework addresses the growing demand for private, secure, and scalable AI inference in scientific workflows, allowing researchers to generate billions of tokens daily on-premises without relying on commercial cloud infrastructure.},
  booktitle = {Proceedings of the SC '25 Workshops of the International Conference for High Performance Computing, Networking, Storage and Analysis},
  pages = {52–60},
  numpages = {9},
  keywords = {Inference as a Service, High Performance Computing, Job Schedulers, Large Language Models, Globus, Scientific Computing},
  series = {SC Workshops '25}
}
```

## Contact Us

For questions or support, please contact [ALCF Support](mailto:support@alcf.anl.gov?subject=Inference%20Endpoint).
