# Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?

**URL:** https://arxiv.org/abs/2602.11988
**Authors:** Thibaud Gloaguen, Niels Mündler-Sasahara, Mark Niklas Müller, Veselin Raychev, Martin Vechev
**Source:** arXiv:2602.11988 (cs.SE; cs.AI)
**Submitted:** v1 Thu, 12 Feb 2026; v3 Tue, 29 Sep 2026
**Category:** Context Engineering

## Summary

A widespread practice in software development is to tailor coding agents to repositories using context files, such as AGENTS.md. Although this practice is strongly encouraged by agent developers, there is currently no rigorous investigation into whether such context files are actually effective for real-world tasks.

This work studies this question and evaluates coding agents' task completion performance in two complementary settings: established SWE-bench tasks from popular repositories with LLM-generated context files, and a novel collection of issues from repositories containing developer-committed context files.

## Key Findings & Data

- **Providing context files does not generally improve task success rates, while increasing inference cost by over 20% on average.**
- This observation holds across **different LLMs, coding agents, and for both LLM-generated and developer-committed context files**.
- **Instructions in the context files are well followed by coding agents**, but **repository overviews, although popular and recommended by model providers, are not helpful**.
- **Conclusion:** While context files are useful for specifying non-standard coding practices, any attempts to improve performance should be rigorously evaluated before deployment.

## Notes

- This is the paper the source article cites for the claim that repo-level .md files tend to make model performance worse, probably because they add noise instead of signal in many specific tasks.
