# Production Evaluation Strategy Review: Enterprise Operations Assistant (Financial Services)

Module 9 assessment, AI Agentic Engineering & FDE course. **Author: Umashanker.**

📄 **Design review: [design-review.md](design-review.md)** (about 2 pages, for engineering + compliance)

It's tailored to the brief's scenario: an AI operations assistant at a **financial services** company. The assistant accesses enterprise knowledge, uses tools, automates workflows (payments, account servicing), and operates under regulatory oversight.

All 9 required sections are covered, in order:
1. Objectives
2. Evaluation levels
3. Dataset design (with financial-services example cases)
4. Tool evaluation (verify-before-action, entitlement and parameter checks)
5. LLM-as-judge (checklist rubric, pointwise and pairwise, calibration, scale drift and position bias)
6. Regression strategy
7. CI/CD gates (thresholds table)
8. Monitoring and model-upgrade validation
9. Risk assessment (tied to model-risk-management expectations)

The **architecture diagram** at the top of the document shows how the dataset, deterministic checks, judge, regression suite, CI gate and monitoring fit together.

A working implementation of the same approach, on a smaller agent, is the Module 9 lab repo, *Agent Evaluation Pipeline*.
