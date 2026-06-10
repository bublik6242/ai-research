# Fork Thinking

**Conceived:** ~October 2025  
**Author:** bublik6242

---

## Core Idea

Before generating a final response, the model spawns multiple **fully isolated reasoning branches**. Each branch reasons independently — no branch can see the others' intermediate steps. After all branches complete, a convergence step aggregates or selects the best result.

Key distinction from existing parallel sampling:
- Branches are **architecturally isolated**, not just independently sampled
- No shared hidden state during reasoning
- Convergence is a deliberate separate pass, not voting or majority

## Motivation

Standard chain-of-thought is brittle — one wrong step early cascades through the entire reasoning chain. Parallel sampling (e.g. self-consistency) helps but branches can be correlated because they share the same sampling context.

Full isolation forces genuine diversity in reasoning paths.

## Difference from arXiv:2510.05132

"Training LLMs to Reason in Parallel with Global Forking Tokens" (Oct 2025) uses special tokens to trigger forking and focuses on **diversity of sampling** within a shared tree structure.

My formulation:
- Isolation is complete — no shared context during branch reasoning
- Convergence is a first-class operation, not post-hoc aggregation
- Designed as an inference-time architecture, not a training objective

## Potential Issues

- Memory cost scales linearly with branch count
- Convergence step needs its own design (which branch wins, or how to merge?)
- MoE architectures may conflict due to uncontrolled routing across branches

## Status

Documented. No implementation yet — requires controlled inference environment.
