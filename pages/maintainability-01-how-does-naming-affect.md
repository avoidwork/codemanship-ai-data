# How Does Naming Affect Language Models on Code Analysis Tasks?

**URL:** https://www.scirp.org/journal/paperinformation?paperid=137296
**Authors:** Zhilong Wang, Lan Zhang, Chen Cao, Nanqing Luo, Xinzhi Luo, Peng Liu
**Source:** Journal of Software Engineering and Applications, Vol.17 No.11, November 2024 (DOI: 10.4236/jsea.2024.1711044); also arXiv:2307.12488 (cs.CR)
**Category:** Code Maintainability & LLM Performance

## Summary

> **Access note:** The SCIRP page was persistently unreachable (HTTP2 protocol errors / timeouts). The paper corresponds to arXiv:2307.12488 ("How Does Naming Affect LLMs on Code Analysis Tasks?"), published in the Journal of Software Engineering and Applications. The summary below is from the arXiv version, which is the same work.

Large Language Models (LLMs), such as GPT and BERT, were proposed for natural language processing (NLP) and have shown promising results as general-purpose language models. An increasing number of industry professionals and researchers are adopting LLMs for program analysis tasks. However, one significant difference between programming languages and natural languages is that a programmer has the flexibility to assign any names to variables, methods, and functions in the program, whereas a natural language writer does not.

Intuitively, the quality of naming in a program affects the performance of LLMs in program analysis tasks.

## Key Findings & Data

- The authors create a set of datasets with code containing **nonsense or misleading names** for variables, methods, and functions, respectively.
- They use well-trained models (**CodeBERT**) to perform code analysis tasks on these datasets.
- **Experimental results show that naming has a significant impact on the performance of code analysis tasks based on LLMs**, indicating that code representation learning based on LLMs heavily relies on well-defined names in code.
- A case study on some special code analysis tasks using GPT provides further insights.
- **Conclusion:** Users should expect degraded model performance when applying LLMs to analyze source code lacking sufficient information in variable, function, or class names. For instance, code generated from decompilation or code that does not adhere to standard naming conventions may yield lower accuracy.

## Notes

- 3 tables, 8 figures.
- This is the paper the source article cites for the claim that naming/readability factors impact LLM accuracy similarly to human programmers.
