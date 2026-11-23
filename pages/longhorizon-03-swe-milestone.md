# SWE-Milestone: Evaluating AI Agents on Continuous Software Evolution

**URL:** https://arxiv.org/abs/2603.13428
**Authors:** Gangda Deng, Zhaoling Chen, Zhongming Yu, Haoyang Fan, Yuhong Liu, Yuxin Yang, Dhruv Parikh, Rajgopal Kannan, Le Cong, Mengdi Wang, Qian Zhang, Viktor Prasanna, Xiangru Tang, Xingyao Wang
**Source:** arXiv:2603.13428 (cs.SE); ICML 2026
**Submitted:** v1 Fri, 13 Mar 2026; v4 Tue, 21 Jul 2026
**Category:** Code Evolution & Long-Horizon Agentic Workflows

## Summary

Real-world software must continuously evolve to meet ever-changing and open-ended requirements. AI agents, increasingly deployed as long-running systems, are now entrusted to drive this evolution. Yet, existing benchmarks evaluate agents on isolated, one-off coding tasks, neglecting the temporal dependencies and technical debt inherent in real-world software evolution.

To bridge this gap, the authors introduce **DeepCommit**, an agentic pipeline that reconstructs verifiable **Milestone DAGs** from noisy commit logs, where milestones are defined as functionally cohesive development goals. These executable sequences enable **SWE-Milestone**, a benchmark that evaluates agents on streams of milestone-level tasks, requiring them to sustain system integrity and limit error accumulation — dimensions of long-term software evolution largely missing from current benchmarks.

## Key Findings & Data

- **Evaluation:** 12 frontier models across 4 agent frameworks.
- **Critical vulnerability:** overall performance scores drop significantly from **>80% on isolated tasks to 38.03% in continuous settings**, exposing agents' profound struggle with long-term maintenance and error propagation.
