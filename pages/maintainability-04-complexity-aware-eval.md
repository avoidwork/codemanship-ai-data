# Complexity-Aware Evaluation of LLM Comprehension

**URL:** https://arxiv.org/abs/2609.37405
**Authors:** Ali Mohammadi Esfahani, Nafiseh Kahani, Samuel A. Ajila
**Source:** arXiv:2609.37405 (cs.SE; cs.AI)
**Submitted:** v1 Tue, 29 Sep 2026
**Category:** Code Maintainability & LLM Performance

## Summary

Large language models (LLMs) are increasingly used for software engineering tasks that require understanding existing source code, including behavior prediction, function explanation, debugging, and code review. However, aggregate benchmark accuracy can conceal how model reliability changes as source code becomes structurally more complex.

This paper presents a **complexity-aware framework** for evaluating LLM code comprehension using **cyclomatic complexity, nesting depth, branching factor, and Halstead volume**.

## Key Findings & Data

### Setup
- Models: **DeepSeek-Coder-V2** and **Llama**.
- Two complementary tasks: automatic input-output prediction over **300 Python functions** and manually assessed semantic comprehension over a balanced subset of **60 functions**.
- Functions grouped into Low-, Medium-, and High-complexity bands.

### Automatic accuracy
- **DeepSeek-Coder-V2 achieves overall automatic accuracy of 78.33%**, compared with **70.33% for Llama**.
- **Accuracy decreases substantially from Low to High complexity:**
  - DeepSeek-Coder-V2: **93.52% → 52.78%**.
  - Llama: **87.04% → 47.22%**.
- Incorrect predictions are consistently associated with higher values of all four complexity metrics.
- Correlation and logistic-regression analyses confirm broadly comparable negative associations between structural complexity and correctness.

### Manual semantic comprehension
- Same degradation pattern:
  - DeepSeek-Coder-V2: **100.00% → 75.00%**.
  - Llama: **90.00% → 60.00%**.

## Conclusion

Complexity-aware evaluation provides a more diagnostic assessment of LLM code-comprehension reliability than aggregate accuracy alone.
