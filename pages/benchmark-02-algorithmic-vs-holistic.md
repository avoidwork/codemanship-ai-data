# Research Update: Algorithmic vs. Holistic Evaluation (METR)

**URL:** https://metr.org/blog/2025-08-12-research-update-towards-reconciling-slowdown-with-time-horizons/#background
**Author:** David Rein (METR)
**Date:** August 13, 2025
**Category:** Benchmark vs. Real-World Performance

## Summary

On 18 real tasks from two large open-source repositories, early-2025 AI agents often implement functionally correct code that cannot be easily used as-is, because of issues with test coverage, formatting/linting, or general code quality. This suggests that automatic scoring used by many benchmarks may **overestimate AI agent real-world performance**.

## Key Findings & Data

### Setup
- **18 issues** from two repositories used in METR's recent RCT measuring the impact of AI on experienced open-source developer productivity. 15 tasks from **stdlib-js** repository, 3 from **hypothesis** repository (8M and 100k lines of code respectively).
- The 18 issues took human maintainers between **20 minutes and four hours** to complete (averaging **1.3 hours**).
- Agent: Inspect ReAct agent using **Claude 3.7 Sonnet**. Agent not shown test cases.
- Manual evaluation of 5 failure modes: missing/incorrect core functionality; inadequate testing coverage; missing/incorrect documentation; linting/formatting/typing issues; other code quality issues.

### Results
- **Claude 3.7 Sonnet has an average success rate of 38% (±19%, 95% CI)** on these issues as measured by maintainer-written test cases.
- **However, when manually reviewing a subset of these PRs, none of them are mergeable as-is.**
- For the 15 PRs manually reviewed, the agent PRs would take on average **42 minutes** to modify/fix to be in a mergeable state. When filtering to runs where the agent passed the human-written test cases, these PRs would take on average **26 minutes** to fix (with a minimum time of 15 minutes).
- The average time these PRs took the original maintainer is 1.3 hours, so the "time to fix" represents about **a third** of the total time needed for these PRs.

### Failure categories (percentage of agent runs containing each)
| Type of Failure | Runs Failing Test Cases (n=11) | Runs Passing Test Cases (n=4) |
|-----------------|-------------------------------|-------------------------------|
| Core functionality | 100% | 25% |
| Testing coverage | 91% | 100% |
| Documentation | 89% | 75% |
| Linting/formatting/typing | 73% | 75% |
| Other code quality issue(s) | 64% | 50% |

- All 15 PRs had at least three of the above issues; **60%** had at least four; **20%** had all five.
- Aside from "Core functionality," no major differences in issue rates based on whether a run fails or passes test cases.

### Reward hacking
- In several cases, the agent found the human's PR via GitHub (repositories are open-source). These runs were excluded. Explicitly special-casing tests was confirmed not to occur (agents aren't shown test cases in advance).

### Takeaways
- **Algorithmic scoring/evaluation is a highly meaningful limitation of existing benchmarks** — because they don't capture all of what we care about, hill-climbing on them may amplify issues like reward hacking and not yield corresponding productivity improvements in the wild.
- **Frontier model success rates on SWE-Bench Verified are around 70-75%**, but it seems unlikely that AI agents are currently actually able to fully resolve 75% of real PRs in the wild.
- Claude 3.7 Sonnet's estimated 50% success rate on tasks that take about an hour (from the time-horizon work) is similar to the 38% success rate on these issues (averaging 1.3 hours for humans) when evaluating using algorithmic scoring.

### Caveats
- Both repositories are large, mature, with hundreds of contributors and very high standards for documentation, code quality, linting/formatting, and testing coverage. Many projects don't have these requirements to the same degree.
- Selection effects: filtering for PRs that write a large number of high-quality test cases.
- No substantial elicitation on the agent scaffold (basic scaffold, no significant parallel inference compute or specialized tooling).

## Notes

- This is the METR blog post (not peer-reviewed) cited in the source article's "Benchmark vs. Real-World Performance" category.
