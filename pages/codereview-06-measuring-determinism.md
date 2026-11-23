# Measuring Determinism in Large Language Models for Software Code Review

**URL:** https://arxivlens.com/paperview/details/measuring-determinism-in-large-language-models-for-software-code-review-2519-b79e1fad
**Authors:** Eugene Klishevich, Igor Ciobanu, Michal Kosinski, Simon Obstbaum, Yegor Denisov-Blanch
**Source:** arXiv:2502.20747 (cs.SE); published Feb 28, 2025
**Category:** AI Code Reviews

## Summary

Large Language Models (LLMs) promise to streamline software code reviews, but their ability to produce consistent assessments remains an open question. This study tested four leading LLMs — **GPT-4o mini, GPT-4o, Claude 3.5 Sonnet, and LLaMA 3.2 90B Vision** — on **70 Java commits** from both private and public repositories.

By setting each model's temperature to zero, clearing context, and repeating the exact same prompts five times, the authors measured how consistently each model generated code-review assessments.

## Key Findings & Data

- **Even with temperature minimized, LLM responses varied to different degrees.**
- Findings highlight the inherently limited consistency (test-retest reliability) of LLMs — **even when the temperature is set to zero**.
- **Caution is needed** when using LLM-generated code reviews to make real-world decisions.

## Limitations

- Study focused on Java commits from private and public repositories, limiting generalizability to other programming languages or domains.
- Findings based on a single set of prompts, which may not capture the full range of code review scenarios.

## Notes

- This is the paper the source article cites for the claim that the exact same model given the exact same diffs and prompts produces significantly different results, even at temperature = 0.
