# SlopCodeBench: Benchmarking How Coding Agents Degrade Over Long-Horizon Iterative Tasks

**URL:** https://arxiv.org/html/2603.24755v1
**Authors:** Gabriel Orlanski, Devjeet Roy, Alexander Yun, Changho Shin, Alex Gu, Albert Ge, Dyah Adila, Frederic Sala, Aws Albarghouthi
**Source:** arXiv:2603.24755v1 [cs.SE], 25 Mar 2026
**Category:** Code Evolution & Long-Horizon Agentic Workflows

## Summary

Software development is iterative, yet agentic coding benchmarks overwhelmingly evaluate single-shot solutions against complete specifications. Code can pass the test suite but become progressively harder to extend. The authors introduce **SlopCodeBench**, a language-agnostic benchmark comprising **20 problems and 93 checkpoints**, in which agents repeatedly extend their own prior solutions under evolving specifications that force architectural decisions without prescribing internal structure.

Two trajectory-level quality signals are tracked: **verbosity** (fraction of redundant or duplicated code) and **structural erosion** (share of complexity mass concentrated in high-complexity functions).

## Key Findings & Data

- **No agent solves any problem end-to-end across 11 models; the highest checkpoint solve rate is 17.2%.**
- **Quality degrades steadily:** erosion rises in **80%** of trajectories and verbosity in **89.8%**.
- **Against 48 open-source Python repositories, agent code is 2.2x more verbose and markedly more eroded.**
- Tracking 20 of those repositories over time shows human code stays flat, while agent code deteriorates with each iteration.
- **Prompt-intervention study:** initial quality can be improved, but it does not halt degradation.
- **Conclusion:** pass-rate benchmarks systematically undermeasure extension robustness, and current agents lack the design discipline iterative software development demands.

## Benchmark Design

- 20 language-agnostic problems spanning 93 checkpoints. Each problem specified only through observable behavior at a CLI or API boundary; test suite hidden; black-box contract implementable in any language. Python track evaluated.
- Design principles: (1) no prescribed internal interfaces; (2) no explicit test suite; (3) black-box, language-agnostic problem design.
- Problems range from 3 to 8 checkpoints (median 5). Four problems are REST APIs; remaining sixteen are CLI tools.
- Each checkpoint runs in a fresh Docker container under non-root user. Between checkpoints, only the working directory carries over (installed packages, shell history, agent session data reset).
- Evaluation protocol: agent receives current spec and previous workspace, produces updated workspace. Agent's own code carries forward; quality measured at every step.

## Quality Metrics

- **Structural erosion:** fraction of codebase's total complexity mass in high-complexity functions. mass(f) = CC(f) × sqrt(SLOC(f)). Erosion = sum of mass of callables with CC > 10 / total mass. CC cutoff of 10 per Radon.
- **Verbosity:** (AST-Grep Flagged Lines ∪ Clone Lines) / LOC. Uses 137 targeted AST-grep rules plus structural duplication (clone lines normalized by LOC). Bounded in [0,1].

## Main Results (Table 1) — Solve Rate, Cost & Time, Quality

| Model | Strict % | Iso. % | Core % | Partial % | $/CKPT | Net $ | Min/CKPT | Erosion | Verbosity |
|-------|----------|--------|--------|-----------|--------|-------|----------|---------|-----------|
| Sonnet 4.5 | 5.4 | 16.1 | 34.4 | 15.0 | 1.49±0.59 | 138.47 | 8.8±3.1 | 0.682±0.185 | 0.293±0.126 |
| Sonnet 4.6 | 8.5 | 18.3 | 45.1 | 25.0 | 1.92±1.51 | 157.38 | 20.0±20.7 | 0.703±0.251 | 0.313±0.112 |
| Opus 4.5 | 10.9 | 17.4 | 44.6 | 25.0 | 2.64±1.60 | 242.64 | 7.6±4.2 | 0.710±0.191 | 0.287±0.083 |
| Opus 4.6 | 17.2 | 21.5 | 53.8 | 35.0 | 3.47±3.40 | 322.97 | 14.4±10.9 | 0.774±0.132 | 0.346±0.102 |
| GPT 5.1 Codex Max | 10.8 | 17.2 | 38.7 | 25.0 | 2.86±2.39 | 266.39 | 14.0±9.5 | 0.642±0.158 | 0.331±0.095 |
| GPT 5.2 | 10.8 | 19.4 | 43.0 | 25.0 | 4.55±6.34 | 422.72 | 15.0±11.8 | 0.711±0.212 | 0.358±0.095 |
| GPT 5.2 Codex | 9.7 | 18.3 | 33.3 | 25.0 | 2.89±3.12 | 268.78 | 14.6±9.8 | 0.689±0.209 | 0.388±0.120 |
| GPT 5.3 Spark | 5.4 | 12.9 | 26.9 | 15.0 | 0.91±2.17 | 84.46 | 2.8±6.1 | 0.575±0.282 | 0.352±0.104 |
| GPT 5.3 Codex | 9.7 | 23.7 | 51.6 | 30.0 | 3.14±3.11 | 292.38 | 7.5±4.6 | 0.676±0.156 | 0.356±0.087 |
| GPT 5.4 | 11.8 | 20.4 | 48.4 | 30.0 | 3.27±2.93 | 304.46 | 8.6±5.3 | 0.515±0.182 | 0.286±0.064 |
| GLM 4.7 | 4.3 | 9.7 | 32.3 | 15.0 | 1.61±1.12 | 149.68 | 9.1±5.3 | 0.664±0.210 | 0.305±0.073 |

- Strict = all tests (incl. regression) pass; Iso. = excludes regression; Core = only spec-demonstrated behavior; Partial = fraction of problems with ≥1 strictly solved checkpoint.
- 25 configurations and 11 models. No run passes every test at every checkpoint end-to-end.
- Isolated solve rates span 7.5–23.7%; core rates 19.4–53.8%.

## Progress Effects

- As checkpoints advance, gap between core and isolated pass rates widens from **1.4× to 13.3×**.
- Strict solve rates, which include regression, **collapse to 0.5% by the final checkpoint**.
- Mean cost per checkpoint grows **2.9×** from first to last progress bin; additional spending does not improve correctness.
- Error-handling tests account for most of the decline; core and functionality pass rates remain comparatively stable.

## Quality Accumulation

- Erosion increases over problem progress in **80%** of trajectories; verbosity in **89.8%**.
- Mean high-CC function count rises from **4.1 to 37.0**; mean maximum CC rises from **27.1 to 68.2**.
- **Circuit_eval example:** Opus 4.6's main() grows **10×** in cyclomatic complexity over 8 checkpoints, from **29 to 285**, expanding from **84 to 1099 lines**. By C8, nine command branches repeat the same argument-parsing scaffold.
- Structural duplication accounts for most growth, increasing by **66%** across **72.1%** of trajectories. AST-grep violation density grows a more modest **15.6%**.

## Early Design Decisions Compound

- On code_search, all 7 configurations score 100% at C1 and C2, yet implementations already diverge. At C3, AST-based metavariable patterns split the field into three tiers: Opus 4.6 retains 90.9% (passing 40 of 44 tests); four configurations cluster at 81.8–88.6%; GPT 5.2 Codex and GPT 5.3 Spark collapse to 52.3% (failing all 6 core tests). By C5, that tier's failures grow from 21 to 40.
- On eve_industry, Opus 4.6 spends more than double any other configuration at C2 for exact fractional arithmetic, then posts three consecutive 100% checkpoints and leads at C6 with 85.0% versus 81.2%.
- On dag_execution, a modular package at C1 accommodates four subsequent checkpoints without rework, finishing 12 points above the runner-up.

## Calibration Against Maintained Human Repositories (Table 2)

| Group | n | Violation % | Clone Ratio | Verbosity | Erosion |
|-------|---|-------------|-------------|-----------|---------|
| Niche (<1k★) | 8 | 0.17±0.13 | 0.05±0.02 | 0.18±0.11 | 0.39±0.30 |
| Established (1k–10k★) | 12 | 0.10±0.07 | 0.06±0.03 | 0.13±0.06 | 0.26±0.13 |
| Major (>10k★) | 28 | 0.10±0.04 | 0.07±0.04 | 0.14±0.03 | 0.31±0.12 |
| Human panel (all) | 48 | 0.11±0.07 | 0.06±0.03 | 0.15±0.06 | 0.31±0.17 |
| Agent checkpoints | 990 | 0.32±0.11 | 0.08±0.07 | 0.33±0.10 | 0.68±0.20 |

- Agents concentrate **0.68±0.20** of complexity mass in high-CC functions versus **0.31±0.12** for the highest-starred tier.
- scikit-learn (0.411) and scipy (0.457) sit at the human upper end yet both remain well below agents.
- Violation percentage: **0.11±0.07** human versus **0.32±0.11** agent. Even lowest-starred tier at 0.18±0.11 stays 1.8× below agents; only 1 of 48 repositories exceed the agent mean.
- Over time: only 67% of human repos end with higher verbosity than they started; median first-to-last growth is **25%** versus **43%** for agents. Erosion: 55% of human repos show rising erosion versus **79%** of agent trajectories.

## Prompt Strategy as Quality Lever

- **anti_slop** and **plan_first** prompts reduce initial erosion and verbosity, but trajectories remain largely parallel across progress (slopes do not differ significantly).
- anti_slop cuts initial verbosity by **34.5%** on GPT 5.4 and **33.2%** on GPT 5.3 Codex.
- **Correctness barely moves:** paired Wilcoxon signed-rank tests find no difference in any pass-rate subtype on either model (isolated p=0.931 and 0.102; functionality p=0.795 and 0.088; error p=0.144 and 0.050; regression p=0.609 and 0.309). Halving erosion and cutting verbosity by a third leaves every pass-rate subtype unchanged.
- **Cleaner code is not free:** GPT 5.4 spends **47.9%** more per run under anti_slop ($450 vs. $304) and **29.2%** more under plan_first ($393). On dynamic_buffer, anti_slop spends $99 vs. $35 while pass rates drop from 37.2% to 27.1%. GPT 5.3 Codex sees no cost increase but loses correctness on hard problems: 3.4pp isolated pass rate under anti_slop and 2.2pp under plan_first.

## Related Work Notes

- EvoClaw (Deng et al. 2026) preserves agent code across 98 milestones spanning seven repositories; pass rates drop from **80% in isolation to 38% under continuity**.
- SLUMP (Yan et al. 2026) is the closest analogue: ~60 progressively disclosed coding requests against a single-shot control, measuring faithfulness loss.
- SlopCodeBench is the only benchmark that chains agent output across checkpoints, uses synthetic specifications to eliminate contamination risk, and measures quality trajectories at every step.

## Conclusion

Across 11 models and 20 iterative problems, no agent solves a problem end-to-end. Verbosity rises in 90% of trajectories, erosion in 80%, and both diverge sharply from maintained human repositories over time. Prompt-side interventions shift the intercept but not the slope. Pass-rate benchmarks miss this failure mode entirely because test suites cannot see structural decay.

## Notes

- Supported in part by DARPA, the NSF, and Snorkel AI.
- Harness versions: Claude Code (Sonnet 4.5 v2.0.65, Sonnet 4.6 v2.1.44, Opus 4.5 v2.0.51, Opus 4.6 v2.1.32, GLM 4.7 v2.0.76) and Codex CLI (GPT 5.1 Max v0.65.0, GPT 5.2 v0.71.0, GPT 5.2 Codex v0.80.0, GPT 5.3 Spark v0.100.0, GPT 5.3 Codex v0.98.0, GPT 5.4 v0.110.0). All reasoning effort "high".
- Two-hour wall-clock limit per checkpoint; no max turn or cost cap; minimal prompt.
