# litellm-router

Dual LiteLLM routing setup for OpenCode with two separate endpoints:

- `native-router` — LiteLLM's built-in complexity router
- `model-router` — a classifier-driven router implemented with a LiteLLM pre-call hook

Both routers map requests into four execution tiers:

- `opencode-fast`
- `opencode-balanced`
- `opencode-complex`
- `opencode-reasoning`

## What this repo contains

- `config.yaml` — LiteLLM proxy config exposing both routers
- `hooks/model_router.py` — classifier-based routing hook for `model-router`
- `hooks/__init__.py` — package marker for callback loading
- `opencode.sample.json` — sample OpenCode provider config
- `.env.example` — environment variable template

## Why two routers?

### `native-router`
Uses LiteLLM's built-in complexity router.

Pros:
- no extra classifier call
- low latency
- low operational overhead

Tradeoff:
- heuristic routing only

### `model-router`
Uses a classifier model through LiteLLM before routing the real request.

Pros:
- smarter and more customizable routing
- easier to tune for your workflow

Tradeoff:
- adds one extra model call

## Expected request flow

### native-router

`OpenCode -> LiteLLM native-router -> complexity scoring -> tier alias -> target model`

### model-router

`OpenCode -> LiteLLM model-router -> classifier model -> tier alias -> target model`

## Quick start

### 1. Install LiteLLM

```bash
pip install litellm
```

### 2. Create your environment file

```bash
cp .env.example .env
```

Fill in the model aliases and provider credentials you want LiteLLM to use.

### 3. Export env vars

```bash
set -a
source .env
set +a
```

### 4. Start LiteLLM from this repo

```bash
litellm --config config.yaml
```

### 5. Point OpenCode at LiteLLM

Set:

- `LITELLM_BASE_URL=http://127.0.0.1:4000/v1`
- `LITELLM_API_KEY=<your LiteLLM master key or virtual key>`

Then merge or adapt `opencode.sample.json` into your OpenCode config and restart OpenCode.

## Environment variables

Required:

- `LITELLM_MASTER_KEY`
- `OPENCODE_FAST_MODEL`
- `OPENCODE_BALANCED_MODEL`
- `OPENCODE_COMPLEX_MODEL`
- `OPENCODE_REASONING_MODEL`
- `OPENCODE_CLASSIFIER_MODEL`

Optional:

- `OPENCODE_MODEL_ROUTER_ALIAS` (default: `model-router`)
- `OPENCODE_CLASSIFIER_ALIAS` (default: `opencode-classifier`)
- `OPENCODE_DEFAULT_ROUTE` (default: `opencode-balanced`)

## Suggested model mapping

Example only:

- `OPENCODE_FAST_MODEL=openai/gpt-4.1-mini`
- `OPENCODE_BALANCED_MODEL=openai/gpt-4.1`
- `OPENCODE_COMPLEX_MODEL=anthropic/claude-sonnet-4-20250514`
- `OPENCODE_REASONING_MODEL=openai/o3`
- `OPENCODE_CLASSIFIER_MODEL=openai/gpt-4.1-mini`

## How the classifier router works

The hook:

1. intercepts requests whose model is `model-router`
2. extracts recent user text from the chat payload
3. asks the classifier model to emit one tier:
   - `FAST`
   - `BALANCED`
   - `COMPLEX`
   - `REASONING`
4. rewrites `data["model"]` to the matching tier alias
5. falls back to `opencode-balanced` on errors

The classifier is intentionally constrained to return minified JSON.

## OpenCode integration

Use the sample provider config from `opencode.sample.json` to expose:

- `litellm/native-router`
- `litellm/model-router`

You can keep `small_model` fixed and cheap while routing only your main coding model.

## Validation

Useful checks:

```bash
python3 -m py_compile hooks/model_router.py
python3 -c "import pathlib, yaml; yaml.safe_load(pathlib.Path('config.yaml').read_text())"
curl http://127.0.0.1:4000/v1/models
```

## Notes

- `model-router` is more flexible, but costs more per request.
- `native-router` is usually the better default to start with.
- If your prompts include large tool traces, classify from recent user turns rather than the full raw payload.
