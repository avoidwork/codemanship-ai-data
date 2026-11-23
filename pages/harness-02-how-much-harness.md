# How Much of a Harness Does a Strong Agent Need for Autonomous ML Engineering?

**URL:** https://arxiv.org/abs/2609.40303
**Authors:** Kirill Brilliantov, Alejandro Hernández-Cano, Emmanuel Abbé
**Source:** arXiv:2609.40303 (cs.AI)
**Submitted:** v1 Wed, 30 Sep 2026
**Category:** Harness Efficacy

## Summary

Recent autonomous machine learning engineering (MLE) agents have made significant progress on public leaderboards. Often motivated by progress stagnation over long-horizon cycles and limited Large Language Model (LLM) primitives, modern MLE agents are deployed on top of increasingly elaborate machinery: multi-agent orchestrators, dedicated retrieval subagents, and more.

While such harnesses expand, the use of more primitive but improved coding agents — where LLMs have direct access to the execution environment through read, write, and bash primitives — has received little attention in the field.

## Key Findings & Data

- **Under an equal time budget and the same frontier LLM backbone**, open-source state-of-the-art harnesses provide **no advantages** over a single session of a minimal-harness coding agent baseline.
- This points to the **backbone as the primary driver for performance**.
- Via a series of large-scale systematic ablation studies, the authors argue that the **machinery layers become redundant** in the coding agent setting.
- **Conclusion:** The effort spent elaborating hand-crafted harnesses around strong models yields **poor returns** for current MLE benchmarks.
