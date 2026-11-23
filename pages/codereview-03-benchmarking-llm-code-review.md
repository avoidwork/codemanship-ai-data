# Benchmarking and Studying the LLM-based Code Review

**URL:** https://www.researchgate.net/publication/395213467_Benchmarking_and_Studying_the_LLM-based_Code_Review
**Authors:** Zhengran Zeng, Ruikai Shi, Keke Han, Yixin Li, Kaicheng Sun, Yidong Wang, Zhuohao Yu, Rui Xie, Wei Ye, Shikun Zhang
**Source:** ResearchGate publication 395213467 (also on alphaxiv / arXiv)
**Category:** AI Code Reviews

## Summary

> **Note:** This is the **same paper as SWR-Bench** (arXiv:2509.01494), which is summarized in `codereview-01-swr-bench.md`. The ResearchGate page is the published/mirrored version of that paper. The abstract text matches SWR-Bench exactly. See that file for the full summary.

## Key Findings (from the SWR-Bench paper, for reference)

- **SWR-Bench** is a benchmark of **1000 manually verified Pull Requests** from GitHub, offering PR-centric review with full project context.
- Uses an objective LLM-based evaluation method aligning strongly with human judgment (**~90% agreement**).
- **Current ACR tools achieve at most 19.38% F1**, limited primarily by high false-positive rates.
- ACR tools are more adept at detecting functional errors than evolutionary/stylistic issues.
- **Multi-review aggregation strategy** improves F1 by up to **43.67%**.
- Reasoning-enhanced LLMs perform better at code review than standard LLMs.
- **Limitations noted:** contamination risk from SWE-Bench-aligned projects (12 projects, all Python); Python-only scope not acknowledged as a limitation.

## Notes

- Because the ResearchGate page blocked automated access, this summary is derived from the matching SWR-Bench paper and secondary sources confirming the equivalence.
