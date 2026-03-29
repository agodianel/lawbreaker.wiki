# ⚖️ LawBreaker Wiki

Welcome to the **LawBreaker** wiki — the Physics Adversarial Benchmark for LLMs.

## What is LawBreaker?

LawBreaker generates adversarial physics questions that exploit known LLM weaknesses, then grades answers using **symbolic math** (sympy + pint) — no LLM-as-judge, no human review, zero GPU required. It auto-discovers the latest models from OpenAI, Anthropic, Gemini, and HuggingFace APIs.

### Latest Results (16 models, March 2026)

| Model | Provider | Score |
|-------|----------|-------|
| gemini-3.1-flash-image-preview | Google | **83.5%** |
| gemini-3.1-flash-lite-preview | Google | **72.9%** |
| claude-sonnet-4-6 | Anthropic | **67.1%** |
| claude-opus-4-6 | Anthropic | **62.9%** |
| gpt-5.4-mini | OpenAI | **60.6%** |
| gemini-2.5-flash-image | Google | **58.2%** |

See the [README](https://github.com/agodianel/lawbreaker#-leaderboard) for the full 16-model leaderboard.

## 📖 Pages

| Page | Description |
|------|-------------|
| [How It Works](How-It-Works) | Architecture, design principles, and component overview |
| [All 34 Physics Laws](Physics-Laws) | Complete reference of every physics law, traps, and multi-step chains |
| [Adding New Laws](Adding-Laws) | Step-by-step guide for contributing new physics laws |
| [LLM Connectors](Connectors) | Reference for OpenAI, Anthropic, Google Gemini, HuggingFace, and Ollama |
| [Trap Design Guide](Trap-Design) | How to design effective adversarial traps |
| [CLI Reference](CLI-Reference) | Full command-line interface documentation |

## Quick Links

- [Repository](https://github.com/agodianel/lawbreaker)
- [Contributing](https://github.com/agodianel/lawbreaker/blob/main/CONTRIBUTING.md)
- [Changelog](https://github.com/agodianel/lawbreaker/blob/main/CHANGELOG.md)
- [Security Policy](https://github.com/agodianel/lawbreaker/security/policy)
