# Language models are not naysayers: An analysis of language models on negation benchmarks

**URL:** https://arxiv.org/abs/2306.08189
**Authors:** Thinh Hung Truong, Timothy Baldwin, Karin Verspoor, Trevor Cohn
**Source:** arXiv:2306.08189 (cs.CL)
**Submitted:** v1 Wed, 14 Jun 2023
**Category:** Context Engineering

## Summary

Negation has been shown to be a major bottleneck for masked language models, such as BERT. However, whether this finding still holds for larger-sized auto-regressive language models ("LLMs") has not been studied comprehensively. With the ever-increasing volume of research and applications of LLMs, the authors take a step back to evaluate the ability of current-generation LLMs to handle negation, a fundamental linguistic phenomenon central to language understanding.

## Key Findings & Data

- **Models evaluated:** open-source GPT-neo, GPT-3, and InstructGPT — against a wide range of negation benchmarks.
- **Systematic experimentation** with varying model sizes and prompts.
- **LLMs have several limitations:**
  - **Insensitivity to the presence of negation.**
  - **Inability to capture the lexical semantics of negation.**
  - **Failure to reason under negation.**

## Notes

- This is the paper the source article cites for the claim that LLMs struggle with negation — telling them not to do something can often have the same effect as telling them to do it.
