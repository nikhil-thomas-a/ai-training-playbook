# AI Training Playbook

> A practitioner's guide to how AI models are trained, evaluated, and deployed — written for PMs, ops leads, and technical generalists who work *with* AI teams but didn't come up through ML research.

**By Nikhil Thomas A** — Delivery PM & Fractional Head of Data

🔗 [Portfolio](https://nikhil-thomas-a.github.io/portfolio/) · [PM AI Hub](https://nikhil-thomas-a.github.io/pm-ai-hub) · [LinkedIn](https://www.linkedin.com/in/nikhil-thomas-a-58538117a/)

---

## Who This Is For

You manage AI products, AI teams, or AI programmes. You understand what a model does, but you want a clearer picture of *how* it got there — and what the tradeoffs were.

This playbook is not a research paper. It's not a tutorial. It's a **working reference** — the mental models and vocabulary you need to have real conversations with ML engineers, evaluate vendor claims, design evaluation frameworks, and make resourcing decisions about AI projects.

---

## Playbook Structure

| Chapter | Topic | What You'll Be Able to Do |
|---|---|---|
| [01 — Training Paradigms](./01-training-paradigms.md) | SFT, RLHF, RLEF, DPO | Explain tradeoffs between training approaches; know which fits which problem |
| [02 — Evaluation Metrics](./02-evaluation-metrics.md) | Pass@K, HumanEval, MMLU, HELM, BLEU, BERTScore | Choose the right eval for the task; spot when benchmarks are being gamed |
| [03 — Data & Annotation](./03-data-and-annotation.md) | Dataset design, IAA, data flywheels | Spec a labelling project; assess annotation quality |
| [04 — Model Monitoring](./04-model-monitoring.md) | Drift detection, quality scoring, A/B evals | Know when a deployed model is degrading |
| [05 — Cost & Quality Tradeoffs](./05-cost-quality-tradeoffs.md) | Fine-tune vs. prompt vs. RAG vs. scale | Make the right architectural call for the right problem |

---

## How to Use This

Read it linearly if you're new to AI training concepts. Jump to a chapter if you're preparing for a specific conversation — a vendor evaluation, a team planning session, a board Q&A.

Each chapter follows the same structure:
1. **The one-line version** — if you only have 10 seconds
2. **The mental model** — the intuition behind the concept
3. **The details** — how it actually works
4. **The PM lens** — what this means for how you work
5. **Common misconceptions** — the things people get wrong
6. **Key questions to ask** — when working with an AI team or evaluating a vendor

---

## Why a PM Wrote This

Most AI documentation is written for ML engineers. The abstractions are backwards for everyone else — you get the maths before the intuition, the implementation before the motivation.

I wrote this after realising I was nodding along in AI planning sessions without actually understanding the tradeoffs being made. These are the notes I wish I'd had.

---

## Contributing

Found an error, an outdated reference, or a concept that could be explained better? Open an issue or a PR. This is a living document.

---

## Related Work

- [data-portfolio](https://github.com/nikhil-thomas-a/data-portfolio) — ML projects applied to delivery and ops problems
- [pm-ai-hub](https://github.com/nikhil-thomas-a/pm-ai-hub) — Practical AI workflows for Delivery PMs
