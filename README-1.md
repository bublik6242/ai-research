# AI Research Ideas — bublik6242

Independent AI research by a self-taught developer from Tashkent, Uzbekistan.

> All ideas documented here were conceived independently.  
> Dates reflect when each idea was first developed and discussed.

---

## Ideas

| Idea | Conceived | Status |
|------|-----------|--------|
| [Timestamps](ideas/timestamps.md) | ~late 2025 | Documented |
| [Fixed Thinking](ideas/fixed-thinking.md) | ~late 2025 | Prototype in Colab |
| [Fork Thinking](ideas/fork-thinking.md) | ~Oct 2025 | Documented — parallel work found on arXiv |
| [Up-Down Inference](ideas/up-down-inference.md) | ~late 2025 | Prototype attempted |
| [Compressed Language Training](ideas/compressed-language-training.md) | ~late 2025 | Documented |
| [Contextual Token Calibration](ideas/contextual-token-calibration.md) | ~late 2025 | Documented |

---

## Experiments

All experiments run on Google Colab (T4 GPU) using Qwen3-1.7B unless noted.

- [Timestamps — prompt-level injection demo](experiments/timestamps-colab.md)
- [Fixed Thinking — two-pass generation with `<fixed>` tags](experiments/fixed-thinking-colab.md)
- [Up-Down Inference — normalized logit blending approximation](experiments/up-down-colab.md)

---

## Note on Fork Thinking

arXiv:2510.05132 ("Training LLMs to Reason in Parallel with Global Forking Tokens", Oct 2025)  
and arXiv survey on Parallel Reasoning (Oct 2025) cover related ground.  
My formulation differs: **fully isolated branches with no cross-visibility until convergence.**  
Developed independently, approximately the same timeframe.

---

*TRC application submitted for temporal embeddings experiments.*
