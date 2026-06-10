# Fixed Thinking

**Conceived:** ~late 2025  
**Author:** bublik6242

---

## Core Idea

Before generating the final response, the model commits to a set of **locked intermediate conclusions** using a two-pass approach:

1. **First pass:** Model generates reasoning tagged with `<fixed>...</fixed>`. These tokens are locked — they cannot be revised.
2. **Second pass:** Model generates the final response conditioned on the fixed conclusions.

The locked tokens act as a pre-committed reasoning scaffold that the final generation must be consistent with.

## Motivation

Standard autoregressive generation can "change its mind" implicitly — later tokens can contradict earlier reasoning, or the model may hedge in ways that undermine its own conclusions. Fixed Thinking prevents this by forcing early reasoning to be committed before the answer is generated.

Think of it as: **decide first, then answer** — with the decision being immutable.

## Difference from Chain-of-Thought

CoT generates reasoning and answer in one pass. The model can effectively ignore its own reasoning steps when they're inconvenient.

Fixed Thinking creates a hard dependency: the answer pass has no choice but to be consistent with locked conclusions.

## Potential Issues

- Conflicts with MoE architectures (routing is non-deterministic, fixed tokens may route differently across passes)
- Wrong fixed conclusions propagate without correction
- Requires two inference passes — higher latency

## Prototype

Two-pass generation implemented in Google Colab (Qwen3-1.7B, T4) using `<fixed>` tags.  
Demonstrated consistent second-pass behavior conditioned on first-pass conclusions.

See: [experiments/fixed-thinking-colab.md](../experiments/fixed-thinking-colab.md)
