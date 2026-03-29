# How It Works

## Architecture

LawBreaker is a physics adversarial benchmark that **generates** trap questions and **grades** answers using symbolic math — no LLM-as-judge required.

```
┌──────────────┐     ┌───────────────┐     ┌──────────────┐
│  34 Physics  │────▶│   Benchmark   │────▶│   LLM API    │
│    Laws      │     │    Runner     │     │  Connector   │
└──────────────┘     └───────┬───────┘     └──────┬───────┘
                             │                     │
                     ┌───────▼───────┐     ┌──────▼───────┐
                     │   Symbolic    │◀────│   Model      │
                     │   Verifier    │     │   Response   │
                     └───────┬───────┘     └──────────────┘
                             │
                     ┌───────▼───────┐
                     │   Report &    │
                     │  Leaderboard  │
                     └───────────────┘
```

## Key Components

### Laws (`lawbreaker/laws/`)
Each law is a Python class that:
- Inherits from `BaseLaw`
- Defines parameter ranges for 3 difficulty levels (easy/medium/hard)
- Implements `generate()` to produce a `Question` with embedded traps
- Implements `verify()` to check answers using sympy/pint
- **Combined chains** inherit the same interface — they just compute intermediate values before the final answer

### Connectors (`lawbreaker/connectors/`)
Thin wrappers around LLM APIs that:
- Accept a physics question as text
- Return the model's answer as a string
- Support OpenAI, Anthropic, Google Gemini, HuggingFace, and Ollama
- Provide `discover_models()` to auto-discover the latest available models from each provider's API (OpenAI, Anthropic, Gemini, HuggingFace)

### Verifier (`lawbreaker/core/verifier.py`)
The grading engine that:
- Extracts numeric answers using a **two-phase strategy**:
  1. If the first line starts with a number, extracts from that line only (handles direct answers followed by second-guessing)
  2. Otherwise, extracts the **last** number from the full response (LLMs show working before giving the final answer)
- Compares against the correct answer with configurable tolerance (default 1% relative error)
- Handles scientific notation (`3.2e3`, `1.23×10^4`), comma-separated numbers (`345,085.3`), and approximate markers (`≈`, `~`)
- Guards against overflow from extreme exponents
- Uses pint for dimensional analysis and unit conversions

### Runner (`lawbreaker/runner.py`)
The orchestrator that:
- Generates N questions across all laws
- Sends each question to the LLM connector
- Grades responses via the verifier
- Produces a structured report with per-law and per-trap breakdowns

## Design Principles

1. **Procedural generation** — No static question bank. Every run creates fresh questions.
2. **Seed-based reproducibility** — Same seed = same questions for fair comparisons.
3. **Symbolic grading** — No subjective evaluation. Math is the judge.
4. **Adversarial by design** — Every question has a trap that exploits known LLM weaknesses.
5. **Zero GPU** — Runs on any machine, grades without GPU.
6. **Auto-discovery** — Automatically finds the latest models from each provider’s API.
