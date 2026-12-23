---
description: Use ALCF Inference Endpoints through the web UI or API, authenticate, and choose models or specific deployments.
---

# ALCF Inference Endpoints

Unlock Powerful AI Inference at Argonne Leadership Computing Facility (ALCF). This service provides API access to a variety of state-of-the-art open-source models running on dedicated ALCF hardware. Join our [mailing list](https://mailman.cels.anl.gov/mailman3/lists/inference-service-notify.lists.alcf.anl.gov/) to receive updates and maintenance notifications.

## Supported Identity Providers

To access the ALCF Inference Endpoints via the Web UI or API, you can log in using credentials from any of these institutional identity providers:

/// html | div
    attrs: {class: no-sort}

| alcf.anl.gov | ameslab.gov | anl.gov | bnl.gov | fnal.gov | hpc-dtn-auth.lanl.gov | inl.gov |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **jlab.org** | **lbl.gov** | **llnl.gov** | **nersc.gov** | **netl.doe.gov** | **nrel.gov** | **nlr.gov** |
| **ornl.gov** | **pppl.gov** | **pnnl.gov** | **sandia.gov** | **slac.stanford.edu** |   |   |

///

## Quick Start

This guide will walk you through the fastest ways to start using the ALCF Inference Endpoints. The service can be access from anywhere with an internet connection, including your local machine and ALCF systems.

### Web UI

Visit the web interface at [https://inference.alcf.anl.gov/](https://inference.alcf.anl.gov/) and login in with an approved identity provider. Once authenticated, select a model from the dropdown menu and start a conversation.

![Inference Endpoints Web UI](../files/openwebui.png)

In the model selection dropdown, you can see the status of each model:

- **Live**: "hot" and ready for immediate use.
- **Starting**: node(s) acquired, but model not loaded ready yet.
- **Queued**: node(s) requested, but in the queue waiting for available resources.
- **Offline**: will be queued if a user sends a request.
- **All**: lists all available models regardless of their status.

/// note | For Advanced UI Features
For details on advanced features like RAG (Retrieval-Augmented Generation) and function calling, please refer to the [Open WebUI documentation](https://docs.openwebui.com/).
///

### API Access

For programmatic access, you can use the API endpoints directly (see [API Usage Examples](api.md) for more details). While we recommend to use the [alcf-ai](alcf-ai.md) package, which provides a CLI and a Python client for the Inference Service, other clients can be used.

#### 1. Setup Your Environment

Create a virtual environment and install the necessary packages (see [Python Environments](../../dev-environment/python-environments.md) for options including `uv`):

/// tab | alcf-tokens

```bash
pip install alcf-ai alcf-tokens
```

///

/// tab | OpenAI SDK

```bash
pip install openai alcf-tokens
```

///

/// tab | Auth script (Deprecated)

```bash
# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate

# Install necessary packages
pip install globus-sdk packaging

# Download the deprecated authentication helper script
wget https://raw.githubusercontent.com/argonne-lcf/inference-endpoints/refs/heads/main/inference_auth_token.py
# If `wget` is unavailable on your system, try `curl -O` instead.
```
///

#### 2. Authenticate

Authenticate with an authorized identity provider to generate an access token:

/// tab | alcf-tokens

```bash
# Authenticate with your Globus account
alcf-tokens login inference

# Print your token
alcf-tokens get-token inference
```

///

/// tab | Auth script (Deprecated)

```bash
# Authenticate with your Globus account
python inference_auth_token.py authenticate

# Print your token
python inference_auth_token.py get_access_token
```
///

/// note | Token Validity
- Access tokens are valid for 48 hours. Both `alcf-tokens get-token inference` and `python inference_auth_token.py get_access_token` will automatically refresh your token if it has expired.
- An internal policy requires re-authentication every 30 days. If you encounter permission errors, logout from Globus at [app.globus.org/logout](https://app.globus.org/logout) and re-run `alcf-tokens login inference`.
///

#### 3. Make a Test Call

Once authenticated, you can make a test call using `alcf-ai`, cURL, or Python:

/// tab | alcf-ai

```bash
#!/bin/bash
alcf-ai chat --model nemochonk-flash "Explain quantum computing in simple terms."
```

///

/// tab | cURL

```bash
#!/bin/bash

# Get your access token
access_token=$(alcf-tokens get-token inference)

curl -X POST "https://inference-api.alcf.anl.gov/api/federated/v1/chat/completions" \
     -H "Authorization: Bearer ${access_token}" \
     -H "Content-Type: application/json" \
     -d '{
            "model": "nemochonk-flash",
            "messages":[{"role": "user", "content": "Explain quantum computing in simple terms."}]
         }'
```
///

/// tab | OpenAI SDK

```python
from openai import OpenAI
from alcf_tokens.auth import get_access_token

# Get your access token
access_token = get_access_token("inference")

client = OpenAI(
    api_key=access_token,
    base_url="https://inference-api.alcf.anl.gov/api/federated/v1"
)

response = client.chat.completions.create(
    model="nemochonk-flash",
    messages=[{"role": "user", "content": "Explain quantum computing in simple terms."}]
)

print(response.choices[0].message.content)
```
///

/// tab | Python

```python
import requests
from alcf_tokens.auth import get_access_token

# Get your access token
access_token = get_access_token("inference")

headers = {
    'Authorization': f'Bearer {access_token}',
    'Content-Type': 'application/json'
}

response = requests.post(
    "https://inference-api.alcf.anl.gov/api/federated/v1/chat/completions",
    headers=headers,
    json={
        "model": "nemochonk-flash",
        "messages":[{"role": "user", "content": "Explain quantum computing in simple terms."}]
    }
)

print(response.json())
```
///

## System Details

### Available Clusters

For ordinary requests, use the [federated and deployment endpoints](api.md#federated-and-deployment-endpoints). The federated base URL is `https://inference-api.alcf.anl.gov/api/federated/v1`. The gateway selects an eligible deployment for the requested model. You do not need to choose a cluster.

| Cluster | Status |
| ------- | ------ |
| **[NVIDIA A100 (Sophia)](../../sophia/getting-started.md)** | Active |
| **[SambaNova SN40L (Metis)](../../ai-testbed/sn40l_inference/index.md)** | Active |
| **[NVIDIA B200 (Minerva)](https://www.alcf.anl.gov/minerva)** | Active |
| **[NVIDIA GH200 (Tara)](https://www.alcf.anl.gov/tara)** | Active |

Discover the models you can access, their deployments, and cluster health with the catalog:

```bash
alcf-ai models ls
alcf-ai models get <model>
alcf-ai deployments ls
alcf-ai clusters ls
```

To pin a request to one deployment, use its full deployment name for the URL slug and its logical `model_name` for the JSON `model` field. Copy the full name from `alcf-ai deployments ls`, then replace each `/` with `~` to form the deployment slug. For example, choose a deployment that supports Chat Completions and paste its full name when prompted. The `get` command reports its logical model name:

```bash
read -r -p "Deployment name: " deployment
alcf-ai deployments get "${deployment}"
base_url="https://inference-api.alcf.anl.gov/api/deployments/${deployment//\//\~}/v1"

curl --fail-with-body "${base_url}/chat/completions" \
    -H "Authorization: Bearer $(alcf-tokens get-token inference)" \
    -H "Content-Type: application/json" \
    -d '{
            "model": "<model>",
            "messages": [{"role": "user", "content": "Hello!"}]
        }'
```

Replace `<model>` with the model name shown by `alcf-ai deployments get`. The deployment suffix and model name can be different, so do not copy the suffix into `<model>`. For example, `tara/mistral-5-nano-preview` is the deployment name, and `nemochonk-nano` is the model name.


## Important Notes

- If you’re interested in extended model runtimes, reservations, or private model deployments, please contact [ALCF Support](mailto:support@alcf.anl.gov?subject=Inference%20Endpoint).

## Troubleshooting

- **Model Unavailable or Connection Timeout:** The model may be starting or all its deployments may be busy. Check its deployment states with `alcf-ai models get <model>` or `alcf-ai deployments ls`. The catalog exposes pilot deployment states at `/api/catalog/v1/deployments/pilot` and static deployment health at `/api/catalog/v1/deployments/static`. `alcf-ai` waits through cold starts and retries automatically by default.
- **Permission Denied:** Your token may have expired. Logout from Globus at [app.globus.org/logout](https://app.globus.org/logout) and re-authenticate. With `alcf-tokens`/`alcf-ai`, re-run `alcf-tokens login inference` (or `alcf-tokens login` to authorize all services). With the `inference_auth_token.py` helper, re-run `python inference_auth_token.py authenticate --force`.
- **IdentityMismatchError: Detected a change in identity:** This happens when trying to get an access token using a Globus identity that is not linked to the one you previously used to generate your access tokens. Delete the cached tokens file and restart the authentication process. The file depends on which client you use: the `inference_auth_token.py` helper stores tokens at `~/.globus/app/58fdd3bc-e1c3-4ce5-80ea-8d6b87cfb944/inference_app/tokens.json`, while `alcf-tokens` and `alcf-ai` store them at `~/.globus/app/7f3e61f5-e0de-4e8f-9150-0a62c65dda63/alcf_tokens/tokens.json` (or run `alcf-tokens clear-tokens`).
- **Too Many Requests (429):** You have exceeded the per-second request limit or a tokens-per-minute limit. Wait for the window to reset, then retry with smaller requests. See [Rate Limits](api.md#rate-limits).

## Notifications

To receive notifications about new models, scheduled maintenance, and policy updates, please join our [mailing list](https://mailman.cels.anl.gov/mailman3/lists/inference-service-notify.lists.alcf.anl.gov/).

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
