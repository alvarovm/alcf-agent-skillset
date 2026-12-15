---
title: "ALCF Inference Service"
category: ai-tools
systems:
  - all
tags:
  - alcf-inference-service
  - inference
  - llm
  - openai-api
  - globus-auth
description: >
  Use when routing an agent harness through ALCF Inference Endpoints, discovering
  compatible models and endpoints, or troubleshooting inference authentication.
last_verified: "2026-11"
---

## Purpose

The ALCF Inference Service provides API access to models running on ALCF hardware. It is reachable over the internet and supports multiple API protocols depending on the cluster and model. This skill covers discovering a compatible endpoint, authenticating, and configuring a harness such as Hermes or OpenClaw.

## Prerequisites

- A Globus identity using a [supported identity provider](https://docs.alcf.anl.gov/services/inference-endpoints/#supported-identity-providers) and authorized for inference. An ALCF account is not listed as a general inference prerequisite; [batch processing](https://docs.alcf.anl.gov/services/inference-endpoints/batch/) has additional account, allocation, and data-access requirements.
- `alcf-tokens` and `alcf-ai` installed; see the [installation guide](https://docs.alcf.anl.gov/services/inference-endpoints/alcf-ai/#installation). Authenticate with `alcf-tokens login inference`.
- Network access to `https://inference-api.alcf.anl.gov` and an installed agent harness.

## Key Facts

- **Discover endpoints and models:** Use `alcf-ai ls-endpoints` and `alcf-ai ls-models <cluster>` as shown below. `alcf-tokens` manages authentication, not discovery of inference clusters. Model availability and IDs change; use the current results rather than a copied model table.
- **Match the harness and model:** Check the selected model's advertised API protocols, streaming, tool calling, context window, and input types. Chat Completions, Responses, and Messages are distinct; a successful chat probe does not establish compatibility with every harness. See [model capabilities](https://docs.alcf.anl.gov/services/inference-endpoints/models/#model-capabilities) and [agent configuration](https://docs.alcf.anl.gov/services/inference-endpoints/agents/).
- **Choose the correct base URL:** The URL depends on the selected cluster and backend. Discover it or consult [available clusters](https://docs.alcf.anl.gov/services/inference-endpoints/#available-clusters); do not assume every cluster uses the same path or API protocol.
- **Authenticate:** `alcf-tokens get-token inference` retrieves a cached token and refreshes it when needed; `alcf-tokens test-token inference` can check it. Send it as a bearer token. A token copied into an environment variable does not update automatically when the cache refreshes.
- **Configure the harness in its native format:** Locate and inspect its existing provider configuration and documentation. Add the discovered base URL and model ID using the harness's supported URL, authentication, and API-mode keys. Prefer a supported token helper; otherwise use an environment variable and refresh it before launching the harness. Do not paste a token into configuration.

## Examples

### 1. Discover endpoints and models

```bash
alcf-tokens login inference
alcf-ai ls-endpoints
alcf-ai ls-models tara  # replace tara with the cluster you want to inspect
```

Choose a current model ID and its serving cluster, then check its published capabilities against the harness requirements. The [CLI guide](https://docs.alcf.anl.gov/services/inference-endpoints/alcf-ai/#discovering-models-and-endpoints) also describes discovery and status commands.

### 2. Chat Completions smoke test

This example uses Tara's documented Chat Completions base URL. First select a model currently served by Tara that supports Chat Completions; change the base URL if using a different cluster or backend.

```bash
TOKEN=$(alcf-tokens get-token inference)
BASE=https://inference-api.alcf.anl.gov/resource_server/tara/api/v1
MODEL=muse-spark-bf16  # replace with a compatible ID from discovery

curl --fail-with-body -sS "$BASE/chat/completions" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d "{\"model\": \"$MODEL\", \"messages\": [{\"role\": \"user\", \"content\": \"Say hello in one sentence.\"}]}"
```

See the [API examples](https://docs.alcf.anl.gov/services/inference-endpoints/api/) for other protocols and clusters.

### 3. Harness-specific example: Hermes (illustrative — adapt to your harness)

> This illustrates a Hermes `custom_providers` configuration. Verify the syntax and supported authentication keys against your installed Hermes version and existing configuration before adapting it. Replace the base URL and model with values discovered for your chosen cluster.

```yaml
# Example only — inspect your Hermes config and match its existing style
custom_providers:
  - name: alcf-tara
    base_url: https://inference-api.alcf.anl.gov/resource_server/tara/api/v1  # from discovery
    api_mode: openai
    key_env: ALCF_IS_KEY   # env var holding the alcf-tokens token
    models:
      muse-spark-bf16: {}
```

```bash
export ALCF_IS_KEY="$(alcf-tokens get-token inference)"
# Verify Hermes will see it, then chat — use a model id you discovered:
hermes chat --model muse-spark-bf16 --provider custom:alcf-tara "Hello in one sentence."
```

For another harness, consult its configuration documentation and use its own provider format. For supported harnesses, the [agent guide](https://docs.alcf.anl.gov/services/inference-endpoints/agents/) also describes `alcf-ai agent run` and `alcf-ai agent configure`.

### 4. Refreshing a token in the environment

```bash
export ALCF_IS_KEY="$(alcf-tokens get-token inference)"
```

The command refreshes an expired cached access token when possible. If it asks you to log in again, run `alcf-tokens login inference`, then repeat the export. An already-running process does not inherit a later export: restart only the intended harness process using its documented procedure, or use a supported token helper.

## Common Pitfalls

- **Wrong cluster, model, or protocol.** Re-run discovery and check the selected endpoint, model capabilities, and harness configuration. A 404 or model error can have more than one cause.
- **`curl` succeeds but the harness returns `401`.** Check that the harness uses the intended endpoint and token source, and that any environment variable was exported before the process started. Validate the token without printing it; re-authenticate if necessary.
- **Stale environment variable.** Refreshing the token cache does not update an existing environment variable or process. Re-export and restart the intended process, or use a supported token helper.
- **Wrong configuration format.** Use the actual environment-variable name referenced by your provider configuration, and verify keys and API mode against your installed harness version.

## See Also

- [ALCF Inference Endpoints](https://docs.alcf.anl.gov/services/inference-endpoints/) — access, authentication, and clusters
- [Agent configuration](https://docs.alcf.anl.gov/services/inference-endpoints/agents/) — supported agents and protocol requirements
- [alcf-ai CLI and SDK](https://docs.alcf.anl.gov/services/inference-endpoints/alcf-ai/) — installation and discovery
- [API examples](https://docs.alcf.anl.gov/services/inference-endpoints/api/) and [model capabilities](https://docs.alcf.anl.gov/services/inference-endpoints/models/) — request formats and model selection
- Your harness documentation — provider schema and authentication options
