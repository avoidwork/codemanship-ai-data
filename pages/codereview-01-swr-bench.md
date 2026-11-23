# SWR-Bench: Assessing LLM Performance in Real-World Code Review Comment Generation

**URL:** https://arxiv.org/abs/2509.01494
**Authors:** Zhengran Zeng, Ruikai Shi, Keke Han, Yixin Li, Kaicheng Sun, Yidong Wang, Zhuohao Yu, Rui Xie, Wei Ye, Shikun Zhang
**Source:** arXiv:2509.01494 (cs.SE)
**Submitted:** v1 Mon, 1 Sep 2025; v2 Fri, 5 Jun 2026
**Category:** AI Code Reviews

## Summary

Automated Code Review (ACR) is crucial for software quality, yet existing benchmarks often fail to reflect real-world complexities, hindering the evaluation of modern Large Language Models (LLMs). Current benchmarks frequently focus on fine-grained code units, lack complete project context, and use inadequate evaluation metrics.

To address these limitations, the authors introduce **SWRBench**, a new benchmark comprising **1000 manually verified Pull Requests (PRs)** from GitHub, offering PR-centric review with full project context.

## Key Findings & Data

- **SWRBench** uses an objective LLM-based evaluation method that aligns strongly with human judgment (**~90% agreement**) by verifying if issues from a structured ground truth are covered in generated reviews.
- **Systematic evaluation** of mainstream ACR tools and LLMs on SWRBench reveals that **current systems underperform**, and ACR tools are more adept at detecting functional errors.
- **Multi-review aggregation strategy** significantly boosts ACR performance, increasing **F1 scores by up to 43.67%**.
- **Contributions:** the SWRBench benchmark, its objective evaluation method, a comprehensive study of current ACR capabilities, and an effective enhancement approach.
