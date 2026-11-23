# Measuring AI Ability to Complete Long Tasks

**URL:** https://arxiv.org/html/2503.14499v1
**Authors:** Thomas Kwa, Ben West, Joel Becker, Amy Deng, Katharyn Garcia, Max Hasin, Sami Jawhar, Megan Kinniment, Nate Rush, Sydney Von Arx, Ryan Bloom, Thomas Broadley, Haoxing Du, Brian Goodrich, Nikola Jurkovic, Luke Harold Miles, Seraphina Nix, Tao Lin, Neev Parikh, David Rein, Lucas Jun Koba Sato, Hjalmar Wijk, Daniel M. Ziegler, Elizabeth Barnes, Lawrence Chan
**Source:** arXiv:2503.14499v1 [cs.AI], 18 Mar 2025; Model Evaluation & Threat Research (METR)
**Category:** Code Evolution & Long-Horizon Agentic Workflows

## Summary

Despite rapid progress on AI benchmarks, the real-world meaning of benchmark performance remains unclear. To quantify the capabilities of AI systems in terms of human capabilities, the authors propose a new metric: **50%-task-completion time horizon** — the time humans typically take to complete tasks that AI models can complete with 50% success rate.

Humans with relevant domain expertise were timed on a combination of RE-Bench, HCAST, and 66 novel shorter tasks. On these tasks, current frontier AI models such as Claude 3.7 Sonnet have a 50% time horizon of around **50 minutes**. Frontier AI time horizon has been **doubling approximately every seven months since 2019**, though the trend may have accelerated in 2024.

The increase in AI models' time horizons seems primarily driven by greater reliability and ability to adapt to mistakes, combined with better logical reasoning and tool use capabilities.

## Key Findings & Data

- **50% time horizon of Claude 3.7 Sonnet ≈ 50 minutes.**
- **Doubling time ≈ 7 months (212 days)** since 2019; 95% bootstrap CI 171–249 days (±19%).
- **80% time horizon** doubling time similar (213 days), but horizons are roughly **5× shorter** — Claude 3.7 Sonnet's 80%-horizon is around **15 minutes** vs. its 50%-horizon of 59 minutes.
- **Extrapolation:** if the trend generalizes to real-world software tasks, within **5 years** AI systems will be capable of automating many software tasks that currently take humans a month. Naive extrapolation implies AI reaches a >1 month (167 work hours) horizon between **late 2028 and early 2031** (80% CI central estimate late 2029).
- **Task suite:** 170 tasks total — 97 HCAST tasks (1 min to ~30 hrs), 7 RE-Bench tasks (8 hours each), 66 SWAA tasks (1 sec to 30 sec).
- **Baselining:** over 800 baselines totaling 2,529 hours; 558 baselines (286 successful) from HCAST and RE-Bench, 249 (236 successful) from SWAA. Baseliners are skilled professionals (avg ~5 years experience).
- **Model success vs. log human time correlation = 0.91**, higher than average correlation between models (0.73). Exponential fit R² ≈ 0.83.
- **13 frontier models from 2019 to 2025** evaluated; 8 runs per agent/task pair.
- **Failure analysis (Table 3):** GPT-4 1106 (31 failures) vs o1 (32 failures): poor planning/tool choice 4 vs 6; incorrect mental math/reasoning 6 vs 7; premature task abandonment 8 vs 16; repeating failed actions 12 vs 2; other 1 vs 1. Over a third of GPT-4 failures resulted from repeating failed actions vs. 2 of 32 for o1.
- **Messiness:** mean messiness score among HCAST and RE-Bench tasks is 3.2/16; none above 8/16. A task like "write a good research paper" would score 9–15/16. On HCAST tasks, an increase in task messiness by 1 point reduces mean success rates by roughly 8.1% (b=-0.081, R²=0.251). However, trends in AI performance over time are similar for lower and higher messiness subsets.
- **SWE-bench Verified:** doubling time predicted ~70 days vs. 104 days from HCAST+SWAA+RE-Bench using 2024 models. Annotator time estimates differentially underestimate how long contract baseliners take on easiest tasks.
- **Internal PR experiments:** contract baseliners take **5×–18× longer** to resolve issues than repository maintainers. AI agent performance is consistent with contractor time-to-complete, not maintainer time.
- **Cost:** assuming human expert compensated at $143.61/hour, more than 80% of successful runs cost less than 10% of what it would cost for a human to perform the same task.

## Limitations

- Tasks systematically differ from real-world tasks: automatic scoring, no interaction with other agents, lax resource constraints, unpunishing, static environments.
- Models perform much lower on less structured, "messier" tasks.
- Time horizon measured relative to a task distribution and baseliners' levels of context and skill.
- Human baseline time horizon measured at ~1.5 hours (artificially low due to incentive scheme).
- Baseliners spend 25–75% of time on short (5–15 min) tasks reading instructions; over 25% of time reminding themselves of relevant information.

## Notes

- Code and data at https://github.com/METR/eval-analysis-public
- This is the METR paper referenced in the source article's executive summary regarding long-horizon task completion.
