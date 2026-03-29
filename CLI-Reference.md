# CLI Reference

LawBreaker provides a Click-based command-line interface.

## Installation

```bash
pip install -e ".[dev]"  # from cloned repo
```

## Commands

### `lawbreaker run`

Run the benchmark against an LLM.

```bash
lawbreaker run --model <MODEL> --connector <CONNECTOR> [OPTIONS]
```

| Option | Description | Default |
|--------|-------------|---------|
| `--model` | Model name/ID | *required* |
| `--connector` | Connector type: `openai`, `anthropic`, `huggingface`, `ollama`, `gemini` | *required* |
| `--questions` | Number of questions to generate | `10` |
| `--seed` | Random seed for reproducibility | `None` |
| `--difficulty` | Difficulty level: `easy`, `medium`, `hard` | `medium` |
| `--output` | Output file path for JSON results | `None` |
| `--delay` | Seconds between API calls (rate-limit avoidance) | `0.0` |
| `--push` | Push results to [HF Dataset](https://huggingface.co/datasets/diago01/llm-physics-law-breaker) | `False` |

**Examples**:
```bash
# Basic run
lawbreaker run --model gpt-4o --connector openai --questions 20

# Reproducible run with output
lawbreaker run --model gpt-4o --connector openai --questions 50 --seed 42 --output results/openai/gpt-4o.json

# Push to leaderboard
export HF_TOKEN="hf_..."
lawbreaker run --model gpt-4o --connector openai --questions 100 --push
```

### `lawbreaker leaderboard`

Display the current leaderboard.

```bash
lawbreaker leaderboard
```

### `lawbreaker laws`

List all available physics laws.

```bash
lawbreaker laws
```

### `lawbreaker example`

Generate an example trap question.

```bash
lawbreaker example [OPTIONS]
```

| Option | Description | Default |
|--------|-------------|---------|
| `--law` | Specific law to generate example for | random |
| `--trap` | Specific trap type | random |
| `--difficulty` | Difficulty level | `medium` |

**Examples**:
```bash
# Random example
lawbreaker example

# Specific law and trap
lawbreaker example --law ohm --trap anchoring_bias

# Hard difficulty
lawbreaker example --law ideal_gas --difficulty hard

# Multi-step chain example
lawbreaker example --law chain_ohm_power
```

### `lawbreaker models`

Discover available HuggingFace inference models for benchmarking.

```bash
lawbreaker models
```

Queries the HuggingFace Hub for warm text-generation models from canonical organizations (Meta, Qwen, Mistral, DeepSeek, Google, etc.), filtering for instruct/chat models.

### `lawbreaker run-all`

Run the benchmark against ALL discovered HuggingFace inference models.

```bash
lawbreaker run-all [OPTIONS]
```

| Option | Description | Default |
|--------|-------------|---------|
| `--questions` | Number of questions per law | `5` |
| `--output-dir` | Base directory for result files | `results` |
| `--seed` | Random seed for reproducibility | `42` |
| `--laws` | Comma-separated law names | all |
| `--delay` | Seconds between API calls | `5.0` |
| `--connector` | Connector type for output directory | `huggingface` |
| `--push` | Push results to [HF Dataset](https://huggingface.co/datasets/diago01/llm-physics-law-breaker) | `False` |

**Examples**:
```bash
# Run all models with default settings
lawbreaker run-all

# Custom output and delay
lawbreaker run-all --questions 10 --delay 3 --output-dir my_results
```

Results are saved to `results/<connector>/` with per-model JSON files and a combined `_leaderboard.json`.

## Environment Variables

| Variable | Used By | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | OpenAI connector | OpenAI API key |
| `ANTHROPIC_API_KEY` | Anthropic connector | Anthropic API key |
| `GEMINI_API_KEY` | Gemini connector | Google Gemini API key |
| `HF_TOKEN` | HuggingFace connector + [leaderboard](https://huggingface.co/datasets/diago01/llm-physics-law-breaker) push | HuggingFace token |

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (missing API key, connection failure, etc.) |
