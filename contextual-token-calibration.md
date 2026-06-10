# Contextual Token Calibration

**Conceived:** ~late 2025  
**Author:** bublik6242

---

## Core Idea

Token probabilities from a language model are not uniformly calibrated across contexts. A token that gets 90% probability in a factual context may be genuinely confident; the same probability in an ambiguous context may be overconfident.

Contextual Token Calibration proposes learning a **per-context calibration function** that adjusts raw token logits based on contextual signals before sampling:

```
calibrated_logit(token, context) = raw_logit(token) * f(context_embedding)
```

Where `f` is a lightweight learned function that maps context embeddings to calibration scalars.

## Motivation

Standard temperature scaling applies a single scalar to all logits globally. It doesn't distinguish between "confident because the answer is obvious" vs "confident because the model is overfit to surface patterns."

Per-context calibration allows the model to be more uncertain in genuinely ambiguous situations and more decisive when context strongly supports a token.

## Mechanism

1. Extract a context embedding (e.g., mean of last-layer hidden states over the prompt)
2. Pass through a small calibration network (MLP or linear)
3. Output per-token or global calibration scalar
4. Apply to logits before sampling

## Applications

- Reduced hallucination in low-certainty contexts
- Better-calibrated confidence signals for downstream use
- Potential improvement in reasoning tasks where overconfidence on intermediate steps causes errors

## Status

Documented. No implementation yet.
