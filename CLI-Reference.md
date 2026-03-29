# CLI Reference

LawBreaker provides a Click-based command-line interface.

## Installation

```bash
pip install lawbreaker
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
| `--connector` | Connector type: `openai`, `anthropic`, `huggingface`, `ollama` | *required* |
| `--questions` | Number of questions to generate | `10` |
| `--seed` | Random seed for reproducibility | `None` |
| `--difficulty` | Difficulty level: `easy`, `medium`, `hard` | `medium` |
| `--output` | Output file path for JSON results | `None` |
| `--push` | Push results to HuggingFace leaderboard | `False` |

**Examples**:
```bash
# Basic run
lawbreaker run --model gpt-4o --connector openai --questions 20

# Reproducible run with output
lawbreaker run --model gpt-4o --connector openai --questions 50 --seed 42 --output results.json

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
```

## Environment Variables

| Variable | Used By | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | OpenAI connector | OpenAI API key |
| `ANTHROPIC_API_KEY` | Anthropic connector | Anthropic API key |
| `HF_TOKEN` | HuggingFace connector + leaderboard push | HuggingFace token |

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (missing API key, connection failure, etc.) |
