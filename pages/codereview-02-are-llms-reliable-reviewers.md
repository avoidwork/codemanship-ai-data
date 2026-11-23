# Are LLMs reliable code reviewers? systematic overcorrection in requirement conformance judgement

**URL:** https://link.springer.com/article/10.1007/s10515-026-00638-5
**Authors:** Haolin Jin, Huaming Chen
**Source:** Automated Software Engineering, Volume 33, article 90 (2026); published 26 June 2026; open access
**Category:** AI Code Reviews

## Summary

Large language models (LLMs) have become essential tools in software development, widely used for requirements engineering, code generation and review tasks. Software engineers often rely on LLMs to verify if code implementations satisfy task requirements. However, it remains unclear whether LLMs can reliably determine code against given task descriptions, usually in the form of natural language specifications.

The authors uncover a **systematic failure of LLMs in matching code to natural language requirements**. Specifically, with widely adopted benchmarks and unified prompts, LLMs frequently misclassify correct code implementations as non-compliant or defective. Surprisingly, **more detailed prompt design, particularly those requiring explanations and proposed corrections, leads to higher misjudgment rates**.

## Key Findings & Data

### Setup
- **5 LLMs:** GPT-4o, Claude-4.5-sonnet, Gemini-2.0-flash (closed-source); Llama-3.1-8B-instruct, Mistral-Small-3.1-24B-instruct (open-source).
- **3 benchmarks:** HumanEval, MBPP, QuixBugs (over 700 tasks; paired canonical + buggy implementations → over 1400 instances).
- **3 prompting modes:** DIRECT (judgement only), DIRECT+EXPLAIN (judgement with rationale), FULL (three-step: judgement, explanation, suggested repair).

### Over-correction bias (Table 2 — FPR/FNR %)

**GPT-4o:** Under DIRECT, FNR is relatively low in HumanEval (26.2%) and MBPP (35.9%), but once explanations and repairs are required, FNR increases sharply to **73.2% in HumanEval and 87.9% in MBPP**. FPR drops to nearly zero in several settings (e.g., 0.00% on HumanEval and MBPP under DIRECT+EXPLAIN).

**Gemini-2.0-flash:** FNR remains moderate (roughly 22.5%–39.6% across benchmarks and prompts), but FPR is consistently higher than GPT-4o and Claude, especially on QuixBugs (22.5% under DIRECT and DIRECT+EXPLAIN).

**Claude-4.5:** Generally achieves low FPR (often ≤6–7%) while keeping FNR at moderate-to-high level. On HumanEval, FNR is 26.2% under DIRECT but increases to 36.0% under DIRECT+EXPLAIN/FULL. On MBPP, FNR is 58.5% under DIRECT, increasing to 62.3% under FULL.

**Llama-3.1-8B:** Extremely high FNR across all benchmarks. On MBPP, FNR exceeds 74.7% even under DIRECT and rises above 88% under rationale-enabled prompts. QuixBugs FNR 52.5%–87.5%.

**Mistral-Small-3.1-24B:** FNR moderately high; FPR particularly large on QuixBugs (40.0% under DIRECT and DIRECT+EXPLAIN).

### Error tradeoff
- Increasing prompt complexity redistributes errors between FPR and FNR, forming a clear tradeoff.
- **GPT-4o absolute counts (MBPP):** FP drops from 19 under DIRECT to 0 under DIRECT+EXPLAIN (staying near-zero under FULL), but FN increases from **184 to 451**. On HumanEval, FN goes 43 to 120 while FP goes 4 to 0.
- **Llama-3.1-8B (MBPP):** FN dominates across all modes (398 to 490), while FP is smaller and unstable (19 to 2).

### Perceived fault types in FN rationales (Fig. 4)
- Nearly half of FN rationales attributed to **Logic Error (48.2%, n=2018 out of 4190)** — model broadly claims the algorithm is wrong or "missing steps," often without a falsifiable counterexample.
- Next three: **Added Requirement (14.1%, n=589), Boundary Error (13.2%, n=553), Misread Spec (11.7%, n=492)**. Together these four account for **87.2%** of all FN explanations.
- Logic Error is the top perceived error for every model (GPT-4o: 470; Claude: 396; Gemini: 220; Llama: 527; Mistral: 405).

### Explanation reliability (A1 self-consistency)
- Inconsistency is not rare. GPT-4o shows consistent increases in inconsistency from DIRECT+EXPLAIN to FULL (HumanEval: 11→17, MBPP: 10→17, QuixBugs: 3→5). Claude-4.5-sonnet has a substantially larger jump on MBPP (60→89).
- **Directional asymmetry:** GPT-4o's contradictions are mostly Contradiction_NO (93%, n=61) — rejects code even though explanation reads as if code should be accepted. Gemini-2.0-flash shows opposite: 88% Contradiction_YES (n=147). Llama-3.1: 73% Contradiction_YES (n=98); Mistral-Small-3.1: 72% Contradiction_YES (n=158).

### Fault-awareness (A2)
- **Symptom awareness near-ceiling, bug-type awareness much lower.** GPT-4o SymptomMatch: 98.2% (HumanEval), 94.7% (MBPP), 100.0% (QuixBugs); but BugMatch only 59.1%, 70.8%, 58.3%. Llama-3.1 SymptomMatch ≥96% across benchmarks, yet BugMatch only 44.2% (HumanEval), 52.2% (MBPP), 41.7% (QuixBugs).
- Missing Logic is easiest category: 81% match with only 17% mismatch. Excess Logic has 55% mismatch; Operator Misuse nearly split (46% mismatch).

### Fix-guided Verification Filter (mitigation)
- Treats the model's proposed fix as executable counterfactual evidence; validates original vs. fixed implementations using benchmark tests and spec-constrained augmented tests.
- **Averaged across models, FNR drops from 54.8% to 16.3% on HumanEval, 69.0% to 28.9% on MBPP, and 51.0% to 24.0% on QuixBugs.**
- Strongest gains for models with extreme baseline conservatism: Llama-3.1-8B on MBPP (90.81%→23.56%) and GPT-4o on MBPP (88.74%→39.96%).
- FPR can increase slightly after filtering (e.g., GPT-4o on HumanEval: 0.00%→1.83%; several models on QuixBugs: +2.5 points).

## Conclusion

Models frequently reject correct implementations, and this over-correction tendency can become substantially worse as prompts are enriched with explanation and repair requirements. Prompt "enhancements" often act as a decision-boundary control rather than a guaranteed accuracy booster. Rationales are not consistently trustworthy: models can produce internally inconsistent explanations and exhibit high symptom-level but weaker cause-level fault awareness.

## Notes

- Data and code at https://github.com/HollinJ3177/Are-LLMs-Reliable-Code-Reviewers-Systematic-Overcorrection-in-Requirement-Conformance-Judgement
- Received 28 Feb 2026; accepted 14 June 2026.
