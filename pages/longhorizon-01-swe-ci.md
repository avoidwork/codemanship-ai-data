# SWE-CI: Evaluating Agent Capabilities in Maintaining Codebases via Continuous Integration

**URL:** https://arxiv.org/abs/2603.03823
**Authors:** Jialong Chen, Xander Xu, Hu Wei, Chuan Chen, Bing Zhao
**Source:** arXiv:2603.03823 (cs.SE)
**Submitted:** v1 Wed, 4 Mar 2026; v4 Wed, 1 Apr 2026
**Category:** Code Evolution & Long-Horizon Agentic Workflows

## Summary

Large language model (LLM)-powered agents have demonstrated strong capabilities in automating software engineering tasks such as static bug fixing. However, in the real world, the development of mature software is typically predicated on complex requirement changes and long-term feature iterations — a process that static, one-shot repair paradigms fail to capture.

To bridge this gap, the authors propose **SWE-CI**, the first repository-level benchmark built upon the Continuous Integration loop, aiming to shift the evaluation paradigm for code generation from static, short-term functional correctness toward dynamic, long-term maintainability.

## Key Findings & Data

- **Key insight:** Maintainability can be revealed by tracking how functional correctness changes over time.
- **Benchmark composition:** 100 tasks, each deriving from a real-world code repository with a development history spanning an average of **233 days** and **71 consecutive commits**.
- SWE-CI requires agents to systematically resolve these tasks through **dozens of rounds** of analysis and coding iterations.
- SWE-CI provides insights into how well agents can sustain code quality throughout long-term evolution.
