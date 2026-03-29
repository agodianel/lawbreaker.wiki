# LLM Connectors

LawBreaker supports 6 LLM connectors out of the box. All connectors implement the `BaseConnector` interface. Four providers support **automatic model discovery** via `discover_models()`.

## OpenAI

```python
from lawbreaker.connectors.openai_connector import OpenAIConnector

connector = OpenAIConnector(model="gpt-4o")
```

**Requirements**: Set `OPENAI_API_KEY` environment variable.

**Supported models**: Any model available via the OpenAI Chat Completions API (gpt-4o, gpt-4-turbo, gpt-3.5-turbo, etc.).

**Auto-discovery**:
```python
# Discover the 2 most recent GPT chat models (sorted by creation date)
models = OpenAIConnector.discover_models(api_key="sk-...", limit=2)
# Uses OPENAI_API_KEY env var if api_key is omitted
```

## Anthropic

```python
from lawbreaker.connectors.anthropic_connector import AnthropicConnector

connector = AnthropicConnector(model="claude-sonnet-4-20250514")
```

**Requirements**: Set `ANTHROPIC_API_KEY` environment variable.

**Supported models**: Any model available via the Anthropic Messages API (claude-sonnet-4-20250514, claude-3-haiku, etc.).

**Auto-discovery**:
```python
# Discover the 2 most recent Claude models (sorted by created_at)
models = AnthropicConnector.discover_models(api_key="sk-ant-...", limit=2)
# Uses ANTHROPIC_API_KEY env var if api_key is omitted
```

## Google Gemini

```python
from lawbreaker.connectors.gemini_connector import GeminiConnector

connector = GeminiConnector(model="gemini-2.0-flash")
```

**Requirements**: Set `GEMINI_API_KEY` environment variable.

**Supported models**: Any model available via the Google GenAI SDK (gemini-2.0-flash, gemini-2.5-pro, gemini-1.5-pro, etc.).

**Auto-discovery**:
```python
# Discover the 2 most recent Gemini major versions
models = GeminiConnector.discover_models(recent_only=True)
```

## HuggingFace

```python
from lawbreaker.connectors.huggingface_connector import HuggingFaceConnector

connector = HuggingFaceConnector(model="meta-llama/Llama-3.1-8B-Instruct")
```

**Requirements**: Set `HF_TOKEN` environment variable (free tier works).

**Supported models**: Any model available via the HuggingFace Inference API.

**Auto-discovery**:
```python
# Discover all warm HuggingFace inference models
models = HuggingFaceConnector.discover_models()
```

## Ollama (Local)

```python
from lawbreaker.connectors.ollama_connector import OllamaConnector

connector = OllamaConnector(model="llama3.2")
```

**Requirements**: [Ollama](https://ollama.ai/) installed and running locally.

**Supported models**: Any model pulled via `ollama pull <model>`.

## Adding a Custom Connector

Subclass `BaseConnector`:

```python
from lawbreaker.connectors.base import BaseConnector

class MyConnector(BaseConnector):
    def __init__(self, model: str, **kwargs):
        super().__init__(model)
        # Setup your client

    def query(self, prompt: str) -> str:
        # Send prompt to your LLM and return the response text
        return response_text
```

Then use it with the runner:

```python
from lawbreaker.runner import BenchmarkRunner

connector = MyConnector(model="my-model")
runner = BenchmarkRunner(connector=connector, n_questions=10, seed=42)
report = runner.run()
```
