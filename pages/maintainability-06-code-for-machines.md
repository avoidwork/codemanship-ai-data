# Code for Machines, Not Just Humans: Quantifying AI-Friendliness with Code Health Metrics

**URL:** https://dl.acm.org/doi/10.1145/3793655.3793722
**Authors:** Markus Borg, Nadim Hagatulah, Adam Tornhill, Emma Söderberg
**Source:** 3rd ACM International Conference on AI Foundation Models and Software Engineering (FORGE 2026); also arXiv:2601.02200 (cs.SE)
**Category:** Code Maintainability & LLM Performance

## Summary

> **Access note:** The ACM page was behind a Cloudflare bot check. The paper corresponds to arXiv:2601.02200, which is the same work (accepted for FORGE 2026). Summary below is from the arXiv abstract.

We are entering a hybrid era in which human developers and AI coding agents work in the same codebases. While industry practice has long optimized code for human comprehension, it is increasingly important to ensure that LLMs with different capabilities can edit code reliably.

This study investigates the concept of "AI-friendly code" via LLM-based refactoring on a dataset of **5,000 Python files** from competitive programming.

## Key Findings & Data

- **Meaningful association between CodeHealth** (a quality metric calibrated for human comprehension) **and semantic preservation after AI refactoring**.
- **Human-friendly code is also more compatible with AI tooling.**
- **Conclusion:** Organizations can use CodeHealth to guide where AI interventions are lower risk and where additional human oversight is warranted. Investing in maintainability not only helps humans; it also prepares for large-scale AI adoption.

## Additional Context (from related CodeScene research / GOTO talk)

- **CodeHealth** is a scalar in [1,10] per file, computed as: rawScore = 10 − Σ(wi·ci), CH = min(max(rawScore,1),10), where ci is the count and wi the severity weight of each code smell i. Healthy files have CH≥9; unhealthy files have CH<9.
- CodeHealth is the strongest predictor of semantic preservation among features tested (CodeHealth, Perplexity, SLoC).
- Perplexity is a weak predictor for AI-friendly code at the file level; structural metrics calibrated for maintainability and readability dominate.
- **Break rate finding:** At a CodeHealth of 9 (the bar good enough for humans), an AI's defect risk has already increased by almost **60%**. For AI, the quality bar needs to be pushed further — aim for CodeHealth of at least **9.5**, maybe even a perfect 10, to keep defect risk in check. The author notes AI seems to be even more sensitive and picky about code quality than humans.
- Healthy code makes humans **10x faster**, reduces defect risk by **15x**, and makes code reviews twice as quick (CodeScene prior research).

## Notes

- This is the paper the source article cites for "Code for Machines, Not Just Humans: Quantifying AI-Friendliness with Code Health Metrics."
