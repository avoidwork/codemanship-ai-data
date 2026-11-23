# What 28 million workflows reveal about AI coding's biggest risk (CircleCI)

**URL:** https://www.linkedin.com/pulse/what-28-million-workflows-reveal-ai-codings-biggest-risk-circleci-j9syc/
**Source:** CircleCI (LinkedIn Pulse article); based on the 2026 State of Software Delivery report
**Category:** Large-scale Industry Studies in Software Engineering

## Summary

> **Access note:** The LinkedIn page was behind a Cloudflare bot check. The article is based on CircleCI's 2026 State of Software Delivery report, which analyzed over 28 million CI/CD workflows. The summary below is reconstructed from the report and corroborating reporting.

The report's analysis of 28 million CI workflows paints an unambiguous picture: **teams are producing more code than ever, but fewer of them are able to turn that activity into software that actually reaches customers.**

## Key Findings & Data

- **Dataset:** Based on **28,738,317 workflows** run on CircleCI during September 2025. Projects with at least 2 contributors, workflows that ran at least 5 times. Over **22,000 organizations**.
- **Average throughput is up 59% year over year**, but the overwhelming majority of that activity never reaches production.
- **Main-branch throughput for the median team actually declined 7%**, and main-branch success rates dropped to **70.8%**.
- **Feature branch activity grew almost 50%** for the top 10% group, while **main branch throughput increased only 1%**.
- **30% of main-branch merges are failing.**
- **A minority of teams** saw main-branch throughput grow 26% while feature-branch activity surged 85% — the difference was stronger automated checks, better signal-to-noise in review comments, and clearer merge policies.
- **At a 70% success rate, a team pushing five changes a day is dealing with roughly 1.5 blocking failures every day.** A team running 500 changes a day at current failure rates is absorbing the equivalent of **12 full-time engineers** just getting back to green.
- **The bottleneck has moved from writing code to deciding whether code is safe to merge.** Review, validation, integration, and recovery are where AI-generated code is piling up.

## Interpretation

- AI-generated code is fundamentally harder to validate: produced at higher volume, spans more of the codebase, and when it breaks, the failure modes are less obvious and harder to trace.
- Pipelines built for human-speed development weren't designed for AI-scale code volume.
- AI-generated code is often syntactically correct but contextually misaligned — it may pass unit tests in isolation but create subtle integration failures when it encounters the real topology of a production system (shared state, legacy APIs, implicit contracts between services).

## Notes

- This is the paper the source article cites for the executive-summary claim that AI use increases coding activity but that isn't translating into more value being created.
