# Evaluation data contamination in LLMs: how do we measure it and (when) does it matter?

**URL:** https://arxiv.org/abs/2411.03923
**Authors:** Aaditya K. Singh, Muhammed Yusuf Kocyigit, Andrew Poulton, David Esiobu, Maria Lomeli, Gergely Szilvasy, Dieuwke Hupkes
**Source:** arXiv:2411.03923 (cs.CL)
**Submitted:** v1 Wed, 6 Nov 2024
**Category:** Benchmark vs. Real-World Performance

## Summary

Hampering the interpretation of benchmark scores, evaluation data contamination has become a growing concern in the evaluation of LLMs, and an active area of research studies its effects. While evaluation data contamination is easily understood intuitively, it is surprisingly difficult to define precisely which samples should be considered contaminated and, consequently, how it impacts benchmark scores.

The authors propose that these questions should be addressed together and that contamination metrics can be assessed based on whether models benefit from the examples they mark contaminated.

## Key Findings & Data

- **ConTAM** is a novel analysis method proposed by the authors.
- **Large-scale survey** of existing and novel n-gram based contamination metrics across **13 benchmarks and 7 models from 2 different families**.
- **Contamination may have a much larger effect than reported in recent LLM releases** and benefits models differently at different scales.
- **Considering only the longest contaminated substring provides a better signal** than considering a union of all contaminated substrings.
- **Doing model and benchmark specific threshold analysis greatly increases the specificity of the results.**
- **Hyperparameter choices matter:** both using larger values of n and disregarding matches that are infrequent in the pre-training data lead to many false negatives.
- **Conclusion:** ConTAM provides a method to empirically ground evaluation data contamination metrics in downstream effects, shedding light on how evaluation data contamination can impact LLMs.
