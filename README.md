# AI Software Development – What Does The Data Say?

Source article: https://codemanship.wordpress.com/2026/08/12/ai-software-development-what-does-the-data-say/
Author: Jason Gorman (Codemanship)
Posted: August 12, 2026
Category: a.i.

## Purpose

Tracking file for the pages linked out from the main content body of the source
article, organized by category. For each linked page, a summary of the content is
recorded, preserving information and data without compressing or rewriting facts.

## Structure

- `pages/` — one summary file per linked page, named by category and index.
- `tracking/` — tracking files:
  - `tracking-<category>.md` — per-category tracking file listing the linked
    pages and their status.
  - `tracking-index.md` — master index of all categories and pages.

## Categories

1. Harness Efficacy
2. Code Evolution & Long-Horizon Agentic Workflows
3. AI Code Reviews
4. Code Maintainability & LLM Performance
5. Benchmark vs. Real-World Performance
6. Context Engineering
7. Large-scale Industry Studies in Software Engineering
8. Psychology, Cognition & Learning
9. Limits of LLMs & Deep Learning

## Summary

This section synthesizes the key findings from the 42 linked pages, organized by the
nine categories above. Detailed per-page summaries live in `pages/`; per-category
tracking files live in `tracking/`.

### 1. Harness Efficacy

Two studies converge on a striking conclusion: **the harness matters far less than the model.**

- **"What Does a Harness Buy? Tokens, Mostly"** (arXiv:2610.04433) ran seven models through
  three production harnesses (Claude Code, mini-SWE-agent, OpenCode) on SWE-bench Verified
  and two other benchmarks, rerunning each unchanged. **No harness leads consistently across
  models.** Where the data can bound a harness difference, the bound is **2 to 5 points** —
  about as many task outcomes as a rerun. Exceptions are model-specific: OpenCode trails by
  8–9 points on one model and leads by 14 points on another. Cost differences also depend on
  the model, ranging from under 10% to 3–4×. The conclusion: "which harness is better" has no
  answer apart from the model, and a harness difference should be reported next to a rerun.

- **"How Much of a Harness Does a Strong Agent Need for Autonomous ML Engineering?"**
  (arXiv:2609.40303) found that under an equal time budget and the same frontier LLM backbone,
  open-source state-of-the-art harnesses provide **no advantage** over a single session of a
  minimal-harness coding agent (read/write/bash primitives). Large-scale ablations show the
  machinery layers become redundant in the coding-agent setting. The **backbone is the primary
  driver of performance**, and effort spent elaborating hand-crafted harnesses around strong
  models yields poor returns.

**Takeaway:** Harness engineering is not where the gains are. The model is.

### 2. Code Evolution & Long-Horizon Agentic Workflows

This is the largest and most damning category. Six studies all point the same way:
**agents that perform well on isolated, single-shot tasks collapse when work is continuous
and long-horizon.**

- **SWE-CI** (arXiv:2603.03823) is the first repository-level benchmark built on the CI loop,
  with 100 tasks drawn from real repositories averaging **233 days of history and 71 consecutive
  commits**. It shifts evaluation from static functional correctness toward dynamic,
  long-term maintainability.

- **SlopCodeBench** (arXiv:2603.24755) is the most detailed. Across 11 models and 20 iterative
  problems (93 checkpoints), **no agent solves any problem end-to-end**; the highest checkpoint
  solve rate is **17.2%**. Quality degrades steadily: structural erosion rises in **80%** of
  trajectories and verbosity in **89.8%**. Against 48 maintained human Python repositories,
  agent code is **2.2× more verbose** and markedly more eroded; human code stays flat over time
  while agent code deteriorates with each iteration. Strict solve rates (including regression)
  **collapse to 0.5% by the final checkpoint**. Prompt interventions (anti_slop, plan_first)
  reduce initial verbosity/erosion but **do not halt degradation** — they shift the intercept,
  not the slope — and cleaner code is not free (GPT-5.4 spends 47.9% more per run under anti_slop).

- **SWE-Milestone** (arXiv:2603.13428) evaluates 12 frontier models across 4 agent frameworks on
  streams of milestone-level tasks reconstructed from commit logs. Overall performance drops
  from **>80% on isolated tasks to 38.03% in continuous settings** — a profound struggle with
  long-term maintenance and error propagation. (Related work EvoClaw shows pass rates dropping
  from 80% in isolation to 38% under continuity.)

- **"Measuring AI Ability to Complete Long Tasks"** (METR, arXiv:2503.14499) proposes the
  **50%-task-completion time horizon**. Claude 3.7 Sonnet's 50% horizon is ~50 minutes; frontier
  AI time horizon has been **doubling roughly every 7 months since 2019**. Naive extrapolation
  implies AI reaches a >1-month (167 work-hour) horizon between late 2028 and early 2031.
  Notably, AI agent performance is consistent with contractor time-to-complete (5–18× longer
  than maintainers), not maintainer time.

- **"How Fast Do Agents Rot?"** (arXiv:2609.01660) characterizes degradation directly across nine
  models. Task success follows a **geometric law** governed by a single per-step reliability
  parameter that rises with scale but **saturates well below 1**, guaranteeing eventual collapse.
  On the agentic task, every model falls from near-perfect to near-zero within **sixteen steps**
  (n=10,664 trajectories). Degradation is driven by **step count, not context length** — bounding
  the context window steepens decay (logit slope -0.69 vs. -0.44, p=3×10⁻⁶). Projected reliability
  drops from **0.42 at GAIA-length horizons to 0.24 at hundred-step production horizons**.

- **"Autonomous Coding is Exponentially Costly"** (SSRN) argues the computation cost of reliable
  autonomous coding grows **exponentially with complexity**, presenting a "complexity wall."
  Corroborating Gartner data: agentic models need 5–30× more tokens per task than a standard
  chatbot, and agentic coding can consume ~1,000× more tokens than code reasoning.

**Takeaway:** Long-horizon reliability is the central failure mode. Pass-rate benchmarks
systematically undermeasure it, and agents lack the design discipline iterative development demands.

### 3. AI Code Reviews

Six studies show code review is where LLM limitations are most visible, and where
**false positives and non-determinism** dominate.

- **SWR-Bench** (arXiv:2509.01494) is a benchmark of 1,000 manually verified PRs with full project
  context, using an objective LLM-based evaluation that aligns ~90% with human judgment. Current
  ACR tools achieve **at most 19.38% F1**, limited primarily by high false-positive rates. A
  multi-review aggregation strategy improves F1 by up to **43.67%**. (codereview-03 is the same
  paper via ResearchGate.)

- **"Are LLMs reliable code reviewers?"** (Springer, ASE 2026) uncovers a **systematic
  over-correction bias**: LLMs frequently misclassify correct code as non-compliant. More detailed
  prompts (requiring explanations and repairs) make it **worse** — GPT-4o's false-negative rate
  jumps from 26.2% to 73.2% on HumanEval and 35.9% to 87.9% on MBPP. Nearly half of false-negative
  rationales cite "Logic Error" (48.2%) often without a falsifiable counterexample. A fix-guided
  verification filter cuts average FNR from 54.8% to 16.3% (HumanEval), 69.0% to 28.9% (MBPP),
  and 51.0% to 24.0% (QuixBugs).

- **"Is Agentic Code Review Helpful?"** (CodeRabbit study, alphaxiv 2607.03316) mined 31,073
  review/feedback pairs from 10,191 PRs across 239 repos. Only **36.4%** of agentic reviews were
  accepted; **56.3%** were rejected. Rejections were driven by invalid suggestions (58.0%,
  dominated by false positives at 43.3%) and misalignment with coding practices (42.0%). Functional
  concerns dominated (75.9%). Quality gates (LoRA-based) could predict rejection with up to **76% F1**.

- **CR-Bench** (arXiv:2603.11078) introduces a benchmark and fine-grained evaluator for code review
  agents, finding they can exhibit a **low signal-to-noise ratio** when designed to find all hidden
  issues, obscuring true progress when measured by resolution rates alone.

- **"Measuring Determinism in LLMs for Software Code Review"** (arXiv:2502.20747) tested four LLMs
  on 70 Java commits with temperature set to zero, context cleared, and identical prompts repeated
  five times. **Responses still varied** — LLMs have inherently limited test-retest reliability
  even at temperature 0, so caution is needed when using LLM reviews for real-world decisions.

**Takeaway:** LLM code review is noisy, over-correcting, and non-deterministic. The bottleneck is
context and intent understanding, not the ability to write comments.

### 4. Code Maintainability & LLM Performance

Seven studies examine how code quality and complexity affect LLM performance. The picture is
nuanced: **readability and naming matter, but classical complexity metrics may not describe
what LLMs actually struggle with.**

- **Naming matters.** "How Does Naming Affect Language Models on Code Analysis Tasks?"
  (arXiv:2307.12488) shows naming has a significant impact on CodeBERT's code-analysis performance;
  degraded names (from decompilation or non-standard conventions) yield lower accuracy. "Variable
  Naming Impact on AI Code Completion" (Research Square) found descriptive names achieve the best
  semantic similarity (0.874) vs. obfuscated (0.802) across 8 models — descriptive names cost 41%
  more tokens but deliver 8.9% better semantic performance.

- **Readability effects are task-dependent.** "Does code readability affect LLM's ability to
  understand C++ code?" (Univ. of Twente) found atoms of confusion measurably degrade
  **output-prediction accuracy** but leave **code-explanation accuracy almost unaffected**. LLMs
  can reliably remove atoms of confusion but are less reliable at injecting them.

- **Complexity degrades comprehension.** "Complexity-Aware Evaluation of LLM Comprehension"
  (arXiv:2609.37405) shows accuracy drops substantially from low to high complexity:
  DeepSeek-Coder-V2 from 93.52% to 52.78% and Llama from 87.04% to 47.22% on automatic prediction;
  manual semantic comprehension drops from 100% to 75% and 90% to 60% respectively.

- **But classical metrics may not capture what LLMs perceive.** "Rethinking Code Complexity Through
  the Lens of LLMs" (ICML 2026) finds **classical complexity metrics show no consistent correlation
  with LLM performance**. It proposes **LM-CC**, an entropy-guided metric based on semantic
  nonlinearity, which shows strong partial correlations with LLM performance.

- **AI-friendly code is human-friendly code.** "Code for Machines, Not Just Humans" (FORGE 2026)
  found a meaningful association between **CodeHealth** (calibrated for human comprehension) and
  semantic preservation after AI refactoring on 5,000 Python files. At a CodeHealth of 9 (the bar
  good enough for humans), an AI's defect risk has already increased by almost **60%** — AI needs
  a higher bar (≥9.5, ideally 10).

- **Multi-turn reuse degrades.** "CodeFlowBench" (ACL 2026) evaluates LLMs on implementing new
  functionality by reusing existing functions over multiple turns, finding significant performance
  degradation in multi-turn codeflow and performance inversely correlated with dependency complexity.

**Takeaway:** Readability and naming help both humans and LLMs. But the complexity that matters to
LLMs is semantic, not structural, and the quality bar for AI-safe code is higher than for humans.

### 5. Benchmark vs. Real-World Performance

Three studies question whether benchmark scores translate to real-world performance.

- **"Measuring what Matters: Construct Validity in LLM Benchmarks"** (arXiv:2511.04703) — a team
  of 29 experts reviewed **445 LLM benchmarks** and found patterns in measured phenomena, tasks,
  and scoring metrics that **undermine the validity of the resulting claims**. It offers eight
  recommendations for developing valid benchmarks.

- **"Algorithmic vs. Holistic Evaluation"** (METR blog) — on 18 real tasks from stdlib-js and
  hypothesis, Claude 3.7 Sonnet achieved a **38% success rate** on maintainer-written test cases,
  but **none of the manually reviewed PRs were mergeable as-is**; they'd take an average of 42
  minutes to fix (about a third of the original maintainer's 1.3 hours). All 15 PRs had at least
  three quality issues (testing coverage, documentation, linting, etc.). The author concludes
  **algorithmic scoring overestimates real-world performance** — frontier models score 70–75% on
  SWE-bench Verified but are unlikely to fully resolve 75% of real PRs.

- **"Evaluation data contamination in LLMs"** (arXiv:2411.03923) proposes **ConTAM**, surveying
  n-gram contamination metrics across 13 benchmarks and 7 models. Contamination **may have a much
  larger effect than reported** in recent LLM releases and benefits models differently at different
  scales. Considering only the longest contaminated substring gives a better signal than a union
  of all substrings.

**Takeaway:** Benchmark scores are systematically inflated relative to real-world usefulness,
both by construct-validity problems and by data contamination.

### 6. Context Engineering

Eight studies examine how context is (mis)used. The recurring theme: **context windows are far
less capable than advertised, and more context is not always better.**

- **"Context Is What You Need"** (arXiv:2509.21361) defines the **maximum effective context window
  (MECW)** and finds it drastically different from the reported maximum. A few top models failed
  with as little as **100 tokens** in context; most had severe degradation by **1,000 tokens**.
  All models fell far short of their advertised maximum by as much as **99%**, and MECW shifts
  based on problem type.

- **"The Hidden Science Behind LLM Token Limits"** (blog) explains token limits are "physics, not
  business": attention is O(n²), a 128K×128K attention matrix needs ~32GB in FP16, and the
  "lost in the middle" U-shaped performance curve persists. The iron law: **"long context, high
  quality, or low cost — pick two."** Technical documentation and code suffer more degradation
  than narrative text.

- **"Beyond RAG vs. Long-Context"** (arXiv:2509.21865) notes long-context is token-inefficient,
  exacerbates lost-in-the-middle, and amplifies distraction. It proposes **LDAR**, a distraction-aware
  retriever that achieves higher performance with reduced token usage.

- **"Evaluating AGENTS.md"** (arXiv:2602.11988) finds **providing repo-level context files does not
  generally improve task success rates, while increasing inference cost by over 20% on average**.
  Instructions are well followed, but repository overviews are not helpful. Context files are useful
  only for specifying non-standard coding practices.

- **"Language models are not naysayers"** (arXiv:2306.08189) shows LLMs are insensitive to negation,
  cannot capture its lexical semantics, and fail to reason under negation — telling them not to do
  something can have the same effect as telling them to do it.

- **"Rethinking the Role of Demonstrations"** (EMNLP 2022) shows ground-truth labels in
  demonstrations are not required; what matters is that examples convey the label space, input
  distribution, and format. LLMs are pattern-matchers — examples beat descriptions.

- **STALE** (arXiv:2605.06527) identifies **Implicit Conflict** — a later observation invalidating an
  earlier memory without explicit negation. Across 400 conflict scenarios, even the best model
  achieved only **55.2% overall accuracy**. Models accept outdated assumptions embedded in queries
  and struggle to recognize when a change should invalidate related memories.

- **"Task Matters"** (ACL Findings 2026) shows context–memory conflict is **task-dependent**:
  degradation correlates with a task's knowledge reliance, not conflict plausibility alone.
  Explanatory rationales or reiteration increase context reliance, helping context-only tasks but
  harming those requiring parametric knowledge — which also biases LLM-as-judge evaluations.

**Takeaway:** Effective context is far smaller than advertised, more context often adds noise
rather than signal, and models struggle with negation, staleness, and knowing when to trust
context versus their own priors.

### 7. Large-scale Industry Studies in Software Engineering

Four large-scale industry studies concur on a central finding: **AI dramatically increases coding
activity, but that activity is not translating into shipped, working software.**

- **"Writing code versus shipping code"** (NBER WP 35275) — over 500,000 GitHub developers.
  Autocomplete, interactive agents, and autonomous agents increase commits by **30%, 180%, and
  240%** respectively. But the 240% effect falls to **80% for projects and 30% for actual releases**.
  The weak-link hypothesis: human bottlenecks attenuate gains, with an estimated elasticity of
  substitution of **0.23** (strong complementarities). Across four marketplaces, a sharp increase
  in new apps but **no increase in total usage**.

- **CircleCI "What 28 million workflows reveal"** — based on 28,738,317 workflows from 22,000+
  organizations. Average throughput is up **59% YoY**, but the majority never reaches production.
  Main-branch throughput for the median team **declined 7%**, success rates dropped to **70.8%**,
  and **30% of main-branch merges fail**. The bottleneck has moved from writing code to deciding
  whether code is safe to merge.

- **Faros "The Acceleration Whiplash"** (Q2 2026) — two years of telemetry from 22K developers
  across 4K teams. Throughput is up, but bugs, incidents, and rework rise faster: **+51% PR size,
  +28% bugs per PR, 5× median review time, 3× incidents per PR, 10× code churn**. It directly
  contradicts DORA's 2025 finding that high performers are insulated.

- **DORA "State of AI-assisted Software Development 2025"** — nearly 5,000 professionals. AI adoption
  surged to **90%** (median two hours daily). AI adoption is now linked to higher delivery throughput
  but continues to correlate with **higher instability** (more change failures, rework, longer cycle
  times). AI is an **amplifier**: it magnifies existing strengths and weaknesses. Without robust
  control systems, increased change volume leads to instability.

**Takeaway:** Across independent industry datasets, the pattern is consistent: more code is written,
but less of it ships. The bottleneck has shifted up the production chain to review, validation, and
integration.

### 8. Psychology, Cognition & Learning

Four studies examine the human side of AI-assisted development — how people trust, think, learn,
and feel when using AI.

- **"Super-intelligence or Superstition?"** (arXiv:2408.06602) — 238 participants. Belief in AI
  predictions correlates with belief in astrology and personality predictions (R²=0.76). People
  found **fictitious AI predictions convincing** (baseline 5.10/7). Cognitive style does not predict
  belief; analytic thinkers don't inherently dismiss AI. Trust is driven by mental models and
  description, not accuracy — the "placebo effect of AI."

- **"The Impact of Generative AI on Critical Thinking"** (CHI 2025) — 319 knowledge workers, 936
  examples. **Higher confidence in GenAI is associated with less critical thinking** (e.g.,
  Evaluation β=-0.23, p<0.001); higher self-confidence is associated with more. GenAI shifts effort
  from information gathering to verification, from problem-solving to response integration, and from
  task execution to task stewardship. Over-reliance is a real risk.

- **"LLMs versus web search on depth of learning"** (PNAS Nexus) — seven experiments, n=10,462.
  **LLM use suppresses depth of learning**: users learned fewer new things and felt less ownership.
  Advice from LLM learners was shorter, less original, and less likely to be adopted. The effect
  persists even with real-time web links. LLM summaries remove the effort of discovering and
  synthesizing sources — steps essential for deep learning.

- **"At What Cost? Software Developers' Well-Being in the Age of GenAI"** (FSE 2026 position paper)
  argues the research agenda is over-focused on productivity, overlooking developer well-being.
  GenAI amplifies cognitive load, introduces invisible "oversight labor" (the role shifts from
  creator to reviewer), intensifies work, demands continuous upskilling, and erodes collaboration
  and peer learning — particularly harmful for junior developers. It proposes a framework combining
  ambidexterity theory, ISO/IEC 25019, and the Job Demand-Resource model.

**Takeaway:** Trust in AI is not earned by accuracy; over-reliance reduces critical thinking and
depth of learning; and the human cost of AI-assisted development — oversight fatigue, burnout,
and eroded collaboration — is largely unmeasured.

### 9. Limits of LLMs & Deep Learning

Two papers address the fundamental limits of the technology.

- **"The wall confronting large language models"** (arXiv:2507.19703) — Coveney & Succi show the
  scaling laws that determine LLM performance severely limit their ability to improve prediction
  uncertainty. LLM scaling exponents (α≈0.1) are far below conventional scientific computing:
  reducing error by 10× requires **10 billion** more compute (vs. 100× for Monte Carlo). The
  mechanism — generating non-Gaussian output from Gaussian input — fuels learning but exposes
  models to fat-tailed distributions and a "Resilience of Uncertainty" that leads to error pileup
  and information catastrophe. The loss function is a "pseudo-metric," and LLMs exhibit "Potemkin"
  (holographic) accuracy. Agentic AI and reasoning models inherit the same limitations. The authors
  argue the more productive path is to let LLMs hallucinate for exploratory value (as AlphaEvolve
  does) and use the scientific method to sieve true correlations from spurious ones.

- **"Learning long-term dependencies with gradient descent is difficult"** (Bengio et al., 1994) —
  the foundational analysis of the vanishing/exploding gradient problem in RNNs. It is structural,
  not an artifact of implementation: there is **no stable regime** where long-range gradients neither
  vanish nor explode for a standard RNN. It is not solvable by tuning or clipping. This is the direct
  theoretical motivation for LSTM and GRU, and the solution is **architectural, not parametric**.

**Takeaway:** The reliability of LLMs is fundamentally limited by scaling laws, and the ability to
maintain state over long horizons has deep architectural roots. These are not problems that more
compute or better tuning will solve.

### Cross-Cutting Themes

Across all nine categories, several consistent themes emerge:

1. **The model is the driver; the harness is not.** Harness efficacy studies show the backbone
   dominates performance, and elaborate harness machinery yields poor returns.

2. **Long-horizon reliability is the central failure mode.** Agents that excel on isolated tasks
   collapse under continuity, error accumulation, and step count — not context length.

3. **Benchmarks systematically overstate real-world performance.** Construct validity, data
   contamination, and algorithmic scoring all inflate scores relative to real-world usefulness.

4. **More context is not better.** Effective context is far smaller than advertised, and context
   files, long contexts, and demonstrations each have limits.

5. **Activity is not value.** Industry studies agree AI increases coding activity dramatically,
   but that activity is not translating into shipped, working software.

6. **Readability and naming help both humans and LLMs**, but the complexity that matters to LLMs
   is semantic, not structural, and the quality bar for AI-safe code is higher than for humans.

7. **Trust and over-reliance are human problems.** People trust AI based on description, not
   accuracy; over-reliance reduces critical thinking and depth of learning; and the human cost is
   largely unmeasured.
