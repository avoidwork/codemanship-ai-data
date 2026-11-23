# Task Matters: Knowledge Requirements Shape LLM Responses to Context–Memory Conflict

**URL:** https://aclanthology.org/2026.findings-acl.202
**Authors:** Kaiser Sun, Fan Bai, Mark Dredze
**Source:** Findings of the Association for Computational Linguistics: ACL 2026, pages 4154–4176, San Diego, California, July 2026. DOI: 10.18653/v1/2026.findings-acl.202
**Category:** Context Engineering

## Summary

Large language models (LLMs) rely on both contextual knowledge and parametric memory, yet these sources can conflict. Prior analysis largely focused on contextual question answering, suggesting that models tend to favor parametric knowledge under conflict, but this setting assumes that tasks should always rely on the provided passage. It therefore remains unclear how LLMs behave when tasks demand different kinds and degrees of knowledge utilization.

This paper addresses this gap with a **model-agnostic diagnostic framework** that holds underlying knowledge constant while injecting controlled conflicts across tasks with varying knowledge requirements.

## Key Findings & Data

- Evaluating representative open-source LLMs, the authors find:
  1. **Performance degradation under conflict correlates with a task's knowledge reliance rather than conflict plausibility alone.**
  2. **Strategies such as explanatory rationales or reiteration increase context reliance**, helping context-only tasks but **harming those that require parametric knowledge**.
  3. **These behaviors bias model-based evaluation**, raising concerns about the reliability of LLMs as judges.
- **Conclusion:** Context–memory conflict is fundamentally task-dependent and motivates task-aware approaches to balancing context and memory in LLM deployment and evaluation.

## Notes

- This is the paper the source article cites for the "dominant priors" concept — when information in the model overrides that provided in the context.
