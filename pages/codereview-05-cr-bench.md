# CR-Bench: Evaluating the Real-World Utility of AI Code Review Agents

**URL:** https://arxiv.org/abs/2603.11078
**Authors:** Kristen Pereira, Neelabh Sinha, Rajat Ghosh, Debojyoti Dutta
**Source:** arXiv:2603.11078 (cs.SE; cs.AI; cs.CL)
**Submitted:** v1 Tue, 10 Mar 2026
**Category:** AI Code Reviews

## Summary

Recent advances in frontier large language models have enabled code review agents that operate in open-ended, reasoning-intensive settings. However, the lack of standardized benchmarks and granular evaluation protocols makes it difficult to assess behavior of code review agents beyond coarse success metrics, particularly for tasks where false positives are costly.

To address this gap, the authors introduce **CR-Bench**, a benchmarking dataset, and **CR-Evaluator**, a fine-grained evaluation pipeline for code review agents.

## Key Findings & Data

- **Preliminary study** evaluating both a single-shot agent and a Reflexion-based agent across two frontier models.
- **Code review agents can exhibit a low signal-to-noise ratio** when designed to identify all hidden issues, obscuring true progress and developer productivity when measured solely by resolution rates.
- **Analysis identifies the hidden trade-off between issue resolution and spurious findings**, revealing a frontier that constrains effective agent design.
- **Conclusion:** CR-Bench and CR-Evaluator provide a foundation for studying and developing code review agents as LLM-based systems transition from controlled benchmarks to real-world software engineering workflows.
