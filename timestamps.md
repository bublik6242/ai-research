# Timestamps

**Conceived:** ~late 2025  
**Author:** bublik6242

---

## Core Idea

Inject temporal metadata — absolute or relative timestamps — between tokens or messages during training and inference. The model learns to reason about *when* information was generated, not just *what* was generated.

This allows the model to:
- Distinguish stale context from recent context within a conversation
- Weight recent information appropriately without explicit instructions
- Understand the temporal distance between messages

## Mechanism

Two levels:

**Message-level:** Timestamps attached to each turn in the conversation history.  
Format: `[T+0s] User: ...` / `[T+43s] Assistant: ...`

**Token-level (research direction):** Temporal embeddings added to token representations, similar to positional embeddings but encoding wall-clock time rather than sequence position.

## Key Difference from Existing Work

Existing temporal embedding research (LLM4TS, TPP-LLM, etc.) applies timestamps to **time-series forecasting** — the temporal axis is the data being modeled.

This idea applies timestamps to **conversation metadata** — the temporal axis describes when each piece of context was produced, making the model temporally self-aware.

## Prototype

Implemented as prompt-level injection in Google Colab (Qwen3-1.7B, T4).  
Result: model correctly reasoned about temporal gaps when timestamps were injected.

See: [experiments/timestamps-colab.md](../experiments/timestamps-colab.md)

## TRC Application

Google TRC grant submitted for proper temporal embeddings training experiment.  
Planned model: DeepSeek V4 Pro or GLM-5.1 (MIT, `zai-org/GLM-5.1`).  
Dataset: ~37,000 word synthetic timestamped conversation dataset generated.
