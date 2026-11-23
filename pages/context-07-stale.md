# STALE: Can LLM Agents Know When Their Memories Are No Longer Valid?

**URL:** https://arxiv.org/abs/2605.06527
**Authors:** Hanxiang Chao, Yihan Bai, Rui Sheng, Tianle Li, Yushi Sun
**Source:** arXiv:2605.06527 (cs.CL)
**Submitted:** v1 Thu, 7 May 2026
**Category:** Context Engineering

## Summary

Large Language Model (LLM) agents are increasingly expected to maintain coherent, long-term personalized memory, yet current benchmarks primarily measure static fact retrieval, overlooking the ability to revise stored beliefs when new evidence emerges.

The authors identify a critical and underexplored failure mode, **Implicit Conflict**: a later observation invalidates an earlier memory without explicit negation, requiring contextual inference and commonsense reasoning to detect.

## Key Findings & Data

- **STALE** is a benchmark of **400 expert-validated conflict scenarios** (1,200 evaluation queries across three probing dimensions) spanning over **100 everyday topics** with contexts up to **150K tokens**.
- **Three-dimensional probing framework** tests:
  1. **State Resolution** (detecting that a prior belief is outdated),
  2. **Premise Resistance** (rejecting queries that falsely presuppose a stale state),
  3. **Implicit Policy Adaptation** (proactively applying updated states in downstream behavior).
- **Systematic evaluation of frontier LLMs and specialized memory frameworks reveals a pervasive gap between retrieving updated evidence and acting on it**, with even the best evaluated model achieving only **55.2% overall accuracy**.
- **Models often accept outdated assumptions embedded in a user's query**, and they struggle to recognize when a change in one aspect of the user's state should invalidate related memories.
- **CUPMem** is a prototype presented to establish an initial baseline for state-aware memory, strengthening write-time revision through structured state consolidation and propagation-aware search.
- **Conclusion:** Explicit state adjudication is a promising direction for robust agentic memory.

## Notes

- This is the paper the source article cites for the claim that LLMs cannot distinguish between recent and out-of-date information in the context.
