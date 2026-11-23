# Rethinking Code Complexity Through the Lens of Large Language Models

**URL:** https://proceedings.mlr.press/v306/xie26j.html
**Authors:** Chen Xie, Xiaodong Gu, Yuling Shi, Beijun Shen
**Source:** Proceedings of the 43rd International Conference on Machine Learning (ICML 2026), PMLR 306:139409-139427, 2026
**Category:** Code Maintainability & LLM Performance

## Summary

Code complexity metrics such as cyclomatic complexity have long been used to assess software quality and maintainability. With the rapid advancement of large language models (LLMs) on coding tasks, an important yet underexplored question arises: do traditional complexity metrics meaningfully characterize the coding difficulty that LLMs perceive?

In this work, the authors empirically demonstrate that **classical complexity metrics exhibit no consistent correlation with LLM performance**, revealing a fundamental mismatch with model-perceived difficulty.

## Key Findings & Data

- **Classical complexity metrics (e.g., cyclomatic complexity) show no consistent correlation with LLM performance.**
- To address this gap, the authors propose **LM-CC**, a novel code complexity metric tailored for LLMs, grounded in the hypothesis that model-perceived code difficulty is fundamentally driven by **semantic nonlinearity**.
- **LM-CC quantifies complexity through an entropy-guided semantic compositional hierarchy**, capturing the cumulative uncertainty encountered by LLMs during code understanding.
- **Experimental results:** LM-CC exhibits strong and consistent partial correlations with LLM performance, while **semantics-preserving reductions in LM-CC consistently lead to improved downstream task performance**.
- **Note:** This paper proposes a new model of code complexity based on uncertainty (as noted in the source article).

## Notes

- Source code available at: https://github.com/xchen121/lm-cc
- This is the paper the source article cites for "proposes new model of code complexity based on uncertainty."
