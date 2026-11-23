# CodeFlowBench: A Multi-turn, Iterative Benchmark for Complex Code Generation

**URL:** https://aclanthology.org/2026.acl-long.201/
**Authors:** Sizhe Wang, Zhengren Wang, Dongsheng Ma, Yongan Yu, Rui Ling, Zhiyu Li, Feiyu Xiong, Wentao Zhang
**Source:** Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 4369–4402, San Diego, California, July 2026. DOI: 10.18653/v1/2026.acl-long.201
**Category:** Code Maintainability & LLM Performance

## Summary

Modern software development demands code that is maintainable, testable, and scalable by organizing the implementation into modular components with iterative reuse of existing codes. The authors formalize this iterative, multi-turn paradigm as **codeflow** and introduce **CodeFlowBench**, the first benchmark designed to comprehensively evaluate LLMs' ability to perform codeflow — implementing new functionality by reusing existing functions over multiple turns.

## Key Findings & Data

### Components
- **CodeFlowBench-Comp:** a core collection of **5,000+ competitive programming problems** from Codeforces updated via an automated pipeline.
- **CodeFlowBench-Repo:** sourced from GitHub repositories to better reflect real-world scenarios.
- A novel evaluation framework featuring a **dual assessment protocol** and **structural metrics derived from dependency trees**.

### Findings
- **Extensive experiments reveal significant performance degradation in multi-turn codeflow scenarios.**
- **In-depth analysis illustrates that model performance inversely correlates with dependency complexity.**
- **Conclusion:** These findings highlight the critical challenges for supporting real-world workflows, and establish CodeFlowBench as an essential tool for advancing code generation research.

## Notes

- This is the paper the source article cites for "measures LLM performance against a range of factors, including dependency tree complexity."
