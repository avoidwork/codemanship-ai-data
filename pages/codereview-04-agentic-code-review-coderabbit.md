# Is Agentic Code Review Helpful? Mining Developers' Feedback to CodeRabbit Reviews in the Wild

**URL:** https://www.alphaxiv.org/abs/2607.03316
**Authors:** Hong Yi Lin, Mingzhao Liang, Patanamon Thongtanunam, Kla Tantithamthavorn
**Source:** alphaxiv (The University of Melbourne, Monash University); submitted 23 Jul 2026
**Category:** AI Code Reviews

## Summary

Agentic code review, where autonomous agents provide code review comments on pull requests, is increasingly integrated into development workflows, yet there is limited empirical evidence on how developers respond to such comments in practice. This paper presents an empirical study of agentic code reviews using **CodeRabbit** as a case study.

## Key Findings & Data

### Dataset
- **31,073 pairs** of code reviews and developer feedback from **10,191 pull requests** across **239 GitHub repositories**.
- Data spans from CodeRabbit's initial release in September 2023 through September 2025.
- Started with over 119,000 PRs mentioning the CodeRabbit agent; filtered to top 10 programming languages, permissive licenses (MIT, Apache 2.0), and projects with at least 20 CodeRabbit-related PRs.
- Manual annotation of stratified sample of 297 reviews (Cohen's κ=0.74 for feedback types, κ=0.85 for concern types); LLM-assisted annotation for remaining 30,000+ reviews.

### Developer reception (RQ1)
- **36.4%** of agentic reviews were accepted (leading to tangible code changes or new tasks).
- **7.3%** triggered discussions among human developers.
- **56.3%** were rejected.
- **Acceptance rate increasing ~0.5% per month** (Mann-Kendall trend test); over the 25-month period, roughly **12.5% improvement** in perceived helpfulness.

### Reasons for rejection
- **Invalid Suggestions (58.0%):** False Positive Issue (**43.3%**), Out of Scope (**10.0%**), Redundant Suggestion (**4.7%**).
- **Misalignment with Coding Practices (42.0%):** Intended Design Trade-off (**23.7%**), Developer Preference (**18.3%**).
- Temporal: invalid suggestions decreased over time, but rejections due to "misalignment" increased by **0.3%/month** (totaling 7.5% over the study period).

### Functional vs. Evolvability concerns (RQ2)
- Functional concerns dominated: **75.9%** of all comments; "Functional Defect" most common category (**43.3%**). Evolvability concerns: **24.1%**.
- Functional reviews: rejections more likely due to invalid suggestions (**35.1% vs. 25.1%** for evolvability). Functional defect reviews had a **56.5% rejection rate**, with **35.8%** of those being invalid.
- Evolvability reviews: rejections driven more by misalignment (**31.6% vs. 21.1%** for functional). For "Solution Approach" or "Organisation of Code," rejections due to misalignment ranged from **25.8% to 34.7%**.
- Long-tail successes: suggestions on naming conventions, visual representations, and testing had high acceptance rates ranging from **60.0% to 87.5%**.

### Predicting rejection with quality gates (RQ3)
- **Direct prompting:** performed poorly; GPT-5.1 achieving F1 scores as low as **6% to 24%**. CodeLlama 70b with CoT reached **64% F1**.
- **Fine-tuning (ModernBERT):** F1 scores between **66% to 68%**.
- **Low-rank Adaptation (LoRA):** outperformed all other methods, F1 scores **67% to 76%**.
- **Top-performing:** Qwen3-4B using LoRA with both review text and code diff achieved **68% precision, 87% recall, 76% F1**.

## Conclusion

Agentic reviews receive mixed reception. The primary limitation is a lack of deep context — rejections due to "False Positives" and "Intended Design Trade-offs" highlight a gap in the agent's understanding of broader system architecture and developer intent. The study validates the potential for "quality gates" to filter noisy reviews. As agentic tools become more sophisticated, their utility will likely depend less on their ability to write code and more on their ability to understand the human and systemic context in which that code exists.
