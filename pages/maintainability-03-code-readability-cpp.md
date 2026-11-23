# Does code readability affect LLM's ability to understand C++ code?

**URL:** https://purl.utwente.nl/essays/111590
**Source:** University of Twente, Master Computer Science (M-CS) essay
**Category:** Code Maintainability & LLM Performance

## Summary

Large language models (LLMs) are increasingly used for software development tasks that rely heavily on code comprehension, such as predicting program behaviour, generating tests, and explaining code. While the impact of code readability on human comprehension is well established, it remains unclear whether the same confusing code patterns affect LLMs in comparable ways.

This study investigates whether **atoms of confusion** — minimal code constructs empirically shown to hinder human understanding — also degrade LLM performance. The study focuses on **C++**, where the authors systematically introduce and remove atoms of confusion from functionally equivalent code samples and evaluate their impact across multiple comprehension-dependent tasks.

## Key Findings & Data

- **The impact is highly task-dependent:** atoms of confusion measurably degraded **output-prediction accuracy**, while **code-explanation accuracy remained almost unaffected**.
- **LLMs can reliably remove atoms of confusion** from C++ code but are **considerably less reliable at injecting them**, particularly for semantically complex atoms such as **SFINAE vs. Concepts**.
- The authors also examine whether LLMs can reliably perform these transformations themselves and whether mitigation strategies such as **few-shot prompting** reduce performance degradation.
- **Conclusion:** These results aim to clarify the relationship between code readability and LLM comprehension, informing both practical LLM usage in software maintenance and the design of more robust code-oriented models.
