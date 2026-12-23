---
description: Configure OpenCode, Pi, Codex, Claude Code, and Aider with ALCF inference models and published model capabilities.
tags:
  - AI Agents
---

# Agents

If your agent harness supports *external endpoint providers*, you can configure your agent to utilize the ALCF Inference Service endpoints as a backend.

## Installation

Most agents have an installation script that you can run with one command to install in `~/.local/bin`.

| Agent | Install Command |
| --- | --- |
| **[OpenCode](https://opencode.ai/)**[^custom-provider] | `curl -fsSL https://opencode.ai/install | bash` |
| **[Pi](https://pi.dev/)**[^custom-provider] | `curl -fsSL https://pi.dev/install.sh | sh` |
| **[OpenAI Codex](https://learn.chatgpt.com/docs/codex/cli)** | `curl -fsSL https://chatgpt.com/codex/install.sh | sh` |
| **[Claude Code](https://code.claude.com/docs/en/quickstart)** | `curl -fsSL https://claude.ai/install.sh | bash` |
| **[Aider](https://aider.chat/docs/install.html)** | `curl -LsSf https://aider.chat/install.sh | sh` |

[^custom-provider]: OpenCode and Pi explicitly support third-party/custom provider endpoints.

Most scripts will require you to reload your environment with `source ~/.bashrc` before the agent will be in your `PATH`.

Alternatively, you can also install via your system package manager (i.e. `brew`, `apt`, etc.).

/// warning | Codex Version Requirements
Codex 0.95 and later require a model and endpoint with Responses API support. For Chat Completions-only endpoints, use [`0.94`](https://github.com/openai/codex/releases/tag/rust-v0.94.0) or lower. If you use Nix, you can use this command to pull that version into an ephemeral shell: `nix-shell -p codex -I nixpkgs=https://github.com/NixOS/nixpkgs/archive/cc4bd5f859cdf01153d999995c20c9a457045bd6.tar.gz`.

Helper-based token refresh requires Codex 0.118.0 or newer. Reusable external profiles require Codex 0.134.0 or newer. With older versions, use `alcf-ai agent run codex` for a one-off launch or `alcf-ai agent configure codex --no-profile` to update the base configuration.
///

## Automatic Configuration w/ alcf-ai

You can quick-configure most agents to use the ALCF Inference Service endpoints with `alcf-ai`. See [alcf-ai CLI and SDK](alcf-ai.md#installation) for installation and interface details. Automatic configuration handles authentication and retrieves an access token using your cached ALCF credentials.

### Run Without Changing Configuration

`alcf-ai agent run` launches an agent with temporary environment and command-line overrides using your cached ALCF credentials. It does not create or modify the agent's configuration files:

```bash
alcf-ai agent run <agent>
```

Supported `agent`s include:

- `claude`
- `opencode`
- `codex`
- `aider`

Specify the model with `-m`. The gateway selects an eligible deployment for that model through federation. Arguments after `--` are forwarded to the agent:

```bash
alcf-ai agent run claude \
    -m mistral-large-4 \
    -- --print "Hello"
```

For launches without `--profile`, model selection uses `-m`, then `$ALCF_AI_MODEL`, then `mistral-large-4`. OpenCode receives an inline provider configuration with an explicit model selection, Codex receives one-off provider overrides, and Aider receives its model and credentials through environment variables.

### Persistent Configuration

To write a reusable configuration instead, run:

```bash
alcf-ai agent configure <agent>
```

Supported `agent`s include:

- `opencode`
- `pi`
- `codex`
- `claude`

Codex and Claude Code create a reusable profile named `alcf` by default, without changing their normal base settings:

```bash
alcf-ai agent configure codex
alcf-ai agent run codex --profile alcf

alcf-ai agent configure claude
alcf-ai agent run claude --profile alcf
```

After creating a profile, you can also launch it directly without `alcf-ai`:

```bash
codex --profile alcf
claude --settings ~/.claude/profiles/alcf.json
```

Codex profiles are stored at `$CODEX_HOME/alcf.config.toml` (usually `~/.codex/alcf.config.toml`) and require Codex 0.134.0 or newer. Claude Code profiles are stored at `~/.claude/profiles/alcf.json` and loaded with Claude's `--settings` option. Unspecified settings continue to inherit from the normal configuration.

Use `--profile <name>` with both `configure` and `run` to create and load another profile. Select the model with `-m` when running `agent configure`. `agent run --profile` cannot be combined with `--default-model` or `--deployment`. Use `agent configure --no-profile` to update `$CODEX_HOME/config.toml` or `~/.claude/settings.json` directly instead. OpenCode and Pi always update their normal configuration files and do not support profiles.

| Option | Description |
| ------ | ----------- |
| `agent configure -m`, `--model` | Repeat to limit the generated entries. The first selected model becomes the default. Without `-m`, every compatible model is included, prioritizing `$ALCF_AI_MODEL` or `nemochonk-flash` when available. |
| `agent run -m`, `--default-model` | Selects one model for a launch without `--profile`, defaulting to `$ALCF_AI_MODEL` or `nemochonk-flash`. |
| `agent run -d`, `--deployment` | Pins the launch to one full deployment name from `alcf-ai deployments ls`, inferring the model when `-m` is omitted. Cannot be combined with `--profile`. |
| `--profile <name>` | Settings profile for `codex` and `claude`. Default: `alcf`. |
| `--no-profile` | Update the base configuration instead of creating a Codex or Claude Code profile. |
| `-y`, `--yes` | Approve all configuration file overwrites without prompting. |

/// note | Session affinity
Supported versions of Claude Code, Codex, OpenCode, and Pi can send their native session-affinity headers automatically.

Direct API clients can send `X-ALCF-Session-ID` themselves. The gateway selects the first non-empty value from the following headers and forwards it upstream as `X-ALCF-Session-ID`, in this order:

1. `X-ALCF-Session-ID`
2. `X-Claude-Code-Session-Id`
3. `session-id`
4. `thread-id`
5. `X-Session-Id`
6. `x-session-affinity`
7. `x-opencode-session`
8. `X-OpenWebUI-Chat-Id`

For models with session affinity enabled, requests sharing an ID prefer the backend that served that session last, allowing prompt-cache reuse. If that backend is unavailable or full, the gateway selects another backend and re-pins the session. Affinity is best effort, not a guarantee.
///

/// note | Configuration Backups
Before replacing an existing configuration file with different contents, `agent configure` asks for confirmation and creates a timestamped backup after approval. Creating a new file or writing identical content does not prompt. Use `-y` or `--yes` to approve all overwrites non-interactively.
///

/// tip | Refreshing API Keys
`alcf-ai agent configure <agent>` is *idempotent*, so you can re-run it to reconfigure an agent at any time. When a token helper (`alcf-tokens` or `alcf-ai`) is on your `PATH`, the generated configuration refreshes access tokens automatically. Otherwise, `alcf-ai` embeds the current access token and warns you to re-run the command when it expires.
///

Without `--model`, configuration discovers every compatible model in the federated catalog and uses the [published model capabilities](models.md#model-capabilities), including context limits and supported input types. Re-run configuration to update the generated entries when model availability or permissions change. OpenCode and Pi expose configured models in their model pickers.

| Agent | API selection | Reasoning controls |
| --- | --- | --- |
| OpenCode | Chat Completions | Variants from the model's published effort levels. |
| Pi | Responses when advertised with Pi 0.80.7 or newer. Older versions use Chat Completions when available because their Responses requests lack a session ID the gateway can use. | Thinking levels mapped to the model's published effort levels. |
| Codex | Responses with current Codex versions | Generated catalogs retain conservative reasoning and tool settings appropriate to the model and backend. |
| Claude Code | Messages | Client-dependent effort controls. Requests must use the model's accepted values. |

`nemochonk-flash` is the default across agent configurations and one-off launches, selected through federation rather than a cluster-specific provider. Automatic configuration uses each model's published capabilities and keeps model identity separate from provider routing. Override the default by choosing a model in the harness configuration or by setting `$ALCF_AI_MODEL`. Protocol, reasoning, and tool controls remain model-specific. See [API reasoning fields](api.md#reasoning-and-api-protocols) and [Available Models](models.md) for details.

## Manual Configuration

### OpenCode

After installing `opencode`, place the following in your `~/.config/opencode/opencode.jsonc`.

```json
{
    ...
    "model": "alcf-inference-service-federated/mistral-large-4",
    "provider": {
        "alcf-inference-service-federated": {
            "name": "ALCF Inference Service",
            "npm": "@ai-sdk/openai-compatible",
            "options": {
                "baseURL": "https://inference-api.alcf.anl.gov/api/federated/v1",
                "apiKey": "{env:ALCF_AI_TOKEN}"
            },
            "models": {
                "mistral-large-4": {
                    "name": "mistral-large-4",
                    "timeout": false,
                    "limit": {
                        "context": 1048576,
                        "output": 0
                    }
                }
            }
        }
    }
    ...
}
```

Before running `opencode`, a valid token needs to be stored in the `ALCF_AI_TOKEN` environment variable. You can either set a key manually (see [API Access](index.md#api-access)) or utilize `alcf-tokens`.

```bash
alcf-tokens login inference # follow interactive instructions to login
export ALCF_AI_TOKEN="$(alcf-tokens get-token inference)" # pull a token and store

opencode
```

### Pi

Add the following provider to your `~/.pi/agent/models.json`.

```json
{
    ...
    "providers": {
        "alcf-inference-service": {
            "baseUrl": "https://inference-api.alcf.anl.gov/api/federated/v1",
                "api": "openai-completions",
                "apiKey": "!alcf-tokens get-token inference",
                "compat": {
                    "supportsDeveloperRole": false,
                    "supportsReasoningEffort": false
                },
                "models": [
                    { "id": "inkling-bf16" },
                    {
                        "id": "mistral-large-4",
                        "api": "openai-responses",
                        "contextWindow": 1048576,
                        "input": ["text", "image"],
                        "reasoning": true,
                        "thinkingLevelMap": {
                            "minimal": null,
                            "low": "low",
                            "medium": "medium",
                            "high": "high",
                            "xhigh": null,
                            "max": null
                        },
                        "compat": { "supportsReasoningEffort": true }
                    }
                ]
        }
    }
    ...
}
```

Set the default provider and model in `~/.pi/agent/settings.json`:

```json
{
    "defaultProvider": "alcf-inference-service",
    "defaultModel": "mistral-large-4"
}
```

### Codex

Choose a model from [Available Models](models.md) that publishes Responses and tool-calling support. Do not assume that OpenAI-specific built-in tools or reasoning-summary controls are supported by every model. Then set these variables in your terminal:

```bash
export model="mistral-large-4"
export ALCF_AI_TOKEN="$(alcf-tokens get-token inference)"
```

This example uses `mistral-large-4` through federation. Merge the following template into your `~/.codex/config.toml`. If you select another model, update the model and profile name below together. The model ID is sent in requests, not appended to the federated URL.

```toml
model = "mistral-large-4"
model_provider = "alcf-inference-service"

[model_providers.alcf-inference-service]
name = "ALCF Inference Service"
base_url = "https://inference-api.alcf.anl.gov/api/federated/v1"
env_key = "ALCF_AI_TOKEN"
wire_api = "responses"
```

In addition, you need to add a `model_catalog_json` for Codex to understand the model's capabilities. This script uses the exported `model` variable and reads the context limit and input types from the selected model's published capabilities in the catalog. Catalog filenames have `/` in model IDs replaced by `-`.

The script requires Bash, `curl`, `jq`, and access to GitHub to fetch the catalog matching your Codex version. It creates files only under `~/.codex/catalogs`.

/// details | Model Config Generation Script
```bash linenums="1"
#!/usr/bin/env bash
set -euo pipefail

: "${model:?Set model to the served model ID}"
: "${ALCF_AI_TOKEN:?Set ALCF_AI_TOKEN to a valid inference access token}"

CODEX_VERSION="$(
  codex --version |
    awk '{print $NF}' |
    sed 's/^v//'
)"

CATALOG_DIR="$HOME/.codex/catalogs"
UPSTREAM_CATALOG="$CATALOG_DIR/models-${CODEX_VERSION}.upstream.json"
UPSTREAM_PROMPT="$CATALOG_DIR/prompt-${CODEX_VERSION}.md"
MODEL_CATALOG="$CATALOG_DIR/${model//\//-}.json"

capabilities="$(
  curl -fsS \
    -H "Authorization: Bearer $ALCF_AI_TOKEN" \
    "https://inference-api.alcf.anl.gov/api/catalog/v1/models" |
    jq -e --arg model "$model" '
      .[]
      | select(.name == $model or (.aliases | index($model)))
      | select(.supported_endpoints | index("responses"))
      | {
          context_window_tokens: .max_model_len,
          input_modalities: .capabilities.input_modalities
        }
    '
)"
CONTEXT_WINDOW="$(jq -er '.context_window_tokens' <<< "$capabilities")"
INPUT_MODALITIES="$(jq -ce '
  [.input_modalities[] | select(. == "text" or . == "image" or . == "audio")]
  | select(length > 0)
' <<< "$capabilities")"

mkdir -p "$CATALOG_DIR"

curl -fsSL \
  "https://raw.githubusercontent.com/openai/codex/rust-v${CODEX_VERSION}/codex-rs/models-manager/models.json" \
  -o "$UPSTREAM_CATALOG"

curl -fsSL \
  "https://raw.githubusercontent.com/openai/codex/rust-v${CODEX_VERSION}/codex-rs/models-manager/prompt.md" \
  -o "$UPSTREAM_PROMPT"

jq \
  --arg model "$model" \
  --arg version "$CODEX_VERSION" \
  --argjson context_window "$CONTEXT_WINDOW" \
  --argjson input_modalities "$INPUT_MODALITIES" \
  --rawfile prompt "$UPSTREAM_PROMPT" '
    ([.models[] | select(.slug == "gpt-5.4")][0] // .models[0])
    | .slug = $model
    | .display_name = $model
    | .description = ($model + " served through ALCF Inference Service")
    | .visibility = "list"
    | .supported_in_api = true
    | .priority = 0
    | .minimal_client_version = $version
    | .availability_nux = null
    | .upgrade = null
    | .context_window = $context_window
    | .max_context_window = $context_window
    | .auto_compact_token_limit = null
    | .effective_context_window_percent = 90
    | .comp_hash = null
    | .model_messages.instructions_template = $prompt
    | .model_messages.instructions_variables = null
    | .base_instructions = $prompt
    | .default_reasoning_level = null
    | .supported_reasoning_levels = []
    | .supports_reasoning_summary_parameter = false
    | .supports_reasoning_summaries = false
    | .default_reasoning_summary = "none"
    | .reasoning_summary_format = "none"
    | .support_verbosity = false
    | .default_verbosity = null
    | .shell_type = "shell_command"
    | .apply_patch_tool_type = null
    | .supports_search_tool = false
    | .web_search_tool_type = "text"
    | .experimental_supported_tools = []
    | .input_modalities = $input_modalities
    | .supports_image_detail_original = false
    | .prefer_websockets = false
    | .use_responses_lite = false
    | .tool_mode = null
    | .multi_agent_version = null
    | .auto_review_model_override = null
    | .model_specialty = null
    | .service_tiers = []
    | .additional_speed_tiers = []
    | .default_service_tier = null
    | .include_skills_usage_instructions = true
    | .include_plugin_usage_instructions = false
    | .include_apps_usage_instructions = false
    | (if has("supports_parallel_tool_calls") then .supports_parallel_tool_calls = false else . end)
    | (if has("node_repl_disabled") then .node_repl_disabled = true else . end)
    | (if has("node_repl_auto_review_required") then .node_repl_auto_review_required = false else . end)
    | {models: [.]}
  ' "$UPSTREAM_CATALOG" > "$MODEL_CATALOG"

jq -e --arg model "$model" '
  .models
  | length == 1
    and .[0].slug == $model
' "$MODEL_CATALOG" >/dev/null

printf 'Created %s for Codex %s\n' \
  "$MODEL_CATALOG" \
  "$CODEX_VERSION"
```

//// warning | Version Compatibility
The catalog fields depend on your Codex version. If you upgrade Codex, re-run this script to regenerate the catalog with the correct schema for that version.
////
///

Finally, add a profile named `alcf-mistral-large-4.config.toml` beside `config.toml` for the default example. Replace `<path>` below with the catalog's absolute path printed by the script. If you select another model, update the model and profile filename together, replacing `/` in the model ID with `-` in the filename so it matches the launch command below.

```toml
model_provider = "alcf-inference-service"
model = "mistral-large-4"
model_catalog_json = "<path>"
```

To run Codex, use the same `model` variable to select the profile. The manual configuration reads `ALCF_AI_TOKEN`. Refresh that variable with `alcf-tokens get-token inference` when it expires. The automatic configuration above retains its token-helper refresh mechanism.

```bash
codex --profile "alcf-${model//\//-}" -c 'web_search="disabled"'
```

### Claude Code

Add the following to `~/.claude/settings.json`.

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://inference-api.alcf.anl.gov/api/federated",
    "ANTHROPIC_AUTH_TOKEN": "<your-api-key-here>",
    "ANTHROPIC_MODEL": "mistral-large-4",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "mistral-large-4",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "mistral-large-4",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "mistral-large-4"
  }
}
```

/// note | Base URL
`ANTHROPIC_BASE_URL` intentionally omits the trailing `/v1` used by the OpenAI-compatible endpoints. Claude Code automatically appends `/v1/messages` to the base URL.
///

/// note | Context Window with alcf-ai
Both `alcf-ai agent run claude` and `alcf-ai agent configure claude` set `CLAUDE_CODE_MAX_CONTEXT_TOKENS` from the selected model's catalog metadata. Use Claude Code 2.1.193 or newer for this override.
///

/// note | Anthropic Messages Support
Claude Code requires a model that supports the Anthropic Messages API. Check that `messages` appears in the model's supported endpoints with `alcf-ai models ls --endpoint messages` before selecting it.
///

### Other 3rd-Party Agents

Other OpenAI-compatible agents can use `https://inference-api.alcf.anl.gov/api/federated/v1` as their provider base URL, with varying degrees of support. Choose a model by its fully qualified name and check its supported protocols in [Available Models](models.md#available-models). See [Available Clusters](index.md#available-clusters) for model and deployment discovery commands.

#### Shims/Proxies

Some AI agents need to have their inference requests translated and sanitized prior to calling the ALCF Inference Service endpoints for correct behavior. Several community-developed shims and resources are available to aid the integration of these agents with the service:

1. [alcf-proxy](https://alcf-proxy.readthedocs.io/en/latest) - [Hongwei Jin](https://www.anl.gov/profile/hongwei-jin)
2. [DIY w/ llm-rosetta](https://samf.sh/posts/2026/06/27) - [Sam Foreman](https://www.alcf.anl.gov/about/people/sam-foreman)

/// warning | Metis Tool Calling
There is a known issue related to SambaNova's sanitization of tool calls, leading to strange error responses like this when processing requests. In this sample, `<path>` is the source file path named in the failed tool call.
```json
{
  "error": "Model started a function call but did not complete it.",
  "error_code": null,
  "error_model_output": "<|channel|>analysis<|message|>We needto adjust imports and usage in main.rs.\n\nSearch for clear_lines usage. Already seen at line 327. Need to modify that block.\n\nOpen around lines 320-340.<|end|><|start|>assistant<|channel|>commentary to=functions.read<|message|>{\"filePath\":\"<path>\",\"offset\":320,\"limit\":80}",
  "error_param": null,
  "error_type": "Invalid function calling output."
}
```
///
