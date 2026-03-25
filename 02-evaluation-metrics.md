# Chapter 02 — Evaluation Metrics

## The One-Line Version

Benchmarks measure what they measure — not more. Understanding what each metric captures (and what it misses) is the difference between informed AI decisions and benchmark-chasing.

---

## Why Evaluation Is Hard

Evaluating a language model is fundamentally different from evaluating a classifier that predicts "cat vs. dog."

There's rarely one correct answer. Quality is often subjective. The same output can be excellent in one context and useless in another. And models can — and do — overfit to benchmarks without improving at the underlying task.

A good PM knows which metrics to demand, which to treat with scepticism, and which questions no current benchmark can answer.

---

## Pass@K — Code and Reasoning Tasks

### The mental model
Instead of asking "did the model solve this problem?", Pass@K asks "if the model makes K attempts, does at least one succeed?"

This matters for code generation, where you might run a model multiple times and take the best result.

### The formula
For a given problem:
- Sample K outputs from the model
- If at least 1 passes the test suite → the problem is "solved"
- Pass@K = fraction of problems solved across the benchmark

### Why K matters
| K | What you're measuring |
|---|---|
| Pass@1 | First-attempt success — what you get in a single-shot deployment |
| Pass@10 | Best-of-10 quality — relevant when you can sample and filter |
| Pass@100 | Upper bound on model capability — ignores practical deployment cost |

Pass@1 is the most operationally relevant for production systems. Pass@100 tells you about potential capability ceiling.

### The PM lens
When a vendor quotes a coding benchmark score, always ask: "What value of K is that?" A Pass@100 score of 95% sounds great but is largely irrelevant if your product runs a single inference call. Always ask for Pass@1.

Also ask: what test suite? Pass@K is only as good as the tests used to verify correctness. Weak test suites inflate scores.

### Common misconceptions
- "Pass@1 of 70% means the model fails 30% of the time" — Correct, but "fail" can mean many things: wrong logic, syntax error, timeout, or a test suite gap that let a wrong answer through.
- "Higher K is better" — Higher K tells you about ceiling, not practical performance. Don't optimise your product for Pass@100 if your users get one shot.

---

## HumanEval — Code Generation Benchmark

### What it is
A benchmark of 164 hand-crafted Python programming problems. Each problem has a function signature, docstring, and a set of unit tests. The model must complete the function body.

Originally released by OpenAI in 2021. Now one of the most widely reported coding benchmarks.

### What it measures
Basic Python coding ability — function completion, algorithm implementation, string manipulation. Problems are roughly "junior developer" difficulty.

### What it doesn't measure
- Multi-file projects
- Code that depends on external libraries
- Debugging existing code
- Instruction-following in a coding context (e.g., "refactor this to use X pattern")
- Real-world code complexity (production codebases look nothing like isolated function completion)

### The PM lens
HumanEval is a useful signal for **baseline coding capability**, but don't make product decisions based on it alone. If your AI coding product needs to work with real codebases, you need evals on real codebases — not 164 function completions.

Red flag: a vendor who only quotes HumanEval for a code-generation use case. Ask about LiveCodeBench, SWE-bench, or their own internal evals on tasks similar to your actual use case.

---

## MMLU — Massive Multitask Language Understanding

### What it is
57 subjects across STEM, humanities, social sciences, and professional fields. Multiple-choice questions. ~14,000 questions total.

Covers everything from high school mathematics to medical ethics to law to computer science.

### What it measures
Broad factual knowledge and reasoning across diverse domains. Strong MMLU scores suggest the model has retained broad world knowledge from pre-training and can apply it in a multiple-choice setting.

### What it doesn't measure
- Open-ended generation quality
- Instruction-following
- Reasoning chains (MCQ format hides the thinking process)
- Performance on tasks that require synthesis across domains
- Up-to-date knowledge (MMLU has a knowledge cutoff)

### The PM lens
MMLU is useful for **general knowledge tasks** — a customer service bot that needs broad factual knowledge, an assistant for a generalist role. It's less useful for evaluating a specialised coding or reasoning model.

Watch for **contamination concerns**: models trained on internet data may have seen MMLU questions in pre-training. High MMLU scores don't always reflect genuine reasoning capability.

---

## HELM — Holistic Evaluation of Language Models

### What it is
A framework from Stanford that evaluates models across multiple dimensions simultaneously: accuracy, calibration, robustness, fairness, bias, toxicity, and efficiency.

Rather than a single score, HELM produces a multi-dimensional profile.

### What it measures
The *full picture* of model behaviour across a wide range of tasks and evaluation criteria — not just accuracy.

### The PM lens
HELM is the evaluation framework to reference when you need to make a **responsible AI argument** to stakeholders. It's the most comprehensive public framework for understanding model behaviour beyond just "how often is it right."

If your product has fairness, bias, or safety requirements — or if you're evaluating models for enterprise or regulated industry deployment — ask vendors for HELM-style breakdowns, not just accuracy numbers.

---

## BLEU and ROUGE — Text Generation

### What they are
Older metrics for measuring how similar a generated text is to a reference (human-written) text.

BLEU (Bilingual Evaluation Understudy): measures n-gram overlap between generated and reference text. Originally designed for machine translation.

ROUGE: similar, focused on recall of n-grams from the reference. Common in summarisation evaluation.

### Why they're limited
Both metrics measure **surface similarity**, not semantic quality. A response can score poorly on BLEU/ROUGE while being more accurate, helpful, and readable than the reference. A response can score highly while being garbled or misleading.

### The PM lens
Treat BLEU and ROUGE as **sanity checks**, not quality scores. They're easy to compute and useful for catching obvious regressions, but don't make product decisions based on them.

For summarisation or translation quality that actually matters to users, use LLM-as-judge evaluation (a strong model evaluates the outputs of a weaker one) or human rater studies.

---

## BERTScore — Semantic Similarity

### What it is
A newer metric that uses a pre-trained language model (BERT or similar) to compare the *semantic meaning* of generated and reference texts, rather than just n-gram overlap.

BERTScore captures "says the same thing differently" better than BLEU/ROUGE.

### The PM lens
Better than BLEU for open-ended generation tasks where paraphrase is acceptable. Still imperfect — semantic similarity to a reference is not the same as quality.

Use when: you want a fast automated check on generation quality that's more sophisticated than n-gram overlap, but you don't have the budget for human raters on every eval run.

---

## LLM-as-Judge Evaluation

### What it is
Using a strong model (typically GPT-4 or Claude) to evaluate the outputs of a weaker model. The judge model is given a prompt, a candidate response, and an evaluation rubric, and asked to score or rank the output.

### Why it matters
Human evaluation is the gold standard but doesn't scale. LLM-as-judge bridges the gap — it's fast, cheap, and correlates well with human judgment on many tasks.

### Limitations
- The judge model's biases become your evaluation biases
- The judge model can be gamed (models learn to produce outputs that score well with LLM judges)
- Not reliable for tasks where the judge model itself is unreliable (e.g., very specialised domains)

### The PM lens
LLM-as-judge is increasingly standard for **production eval pipelines**. If your team runs ongoing model evaluation (which they should), this is likely how it works. Ask:
- What model is used as the judge, and how is its reliability validated?
- What rubric does the judge use? Is it documented?
- How often are LLM-judge scores validated against human rater agreement?

---

## Benchmark Comparison Cheat Sheet

| Benchmark | Domain | Format | What It's Good For | Watch Out For |
|---|---|---|---|---|
| Pass@K | Code / reasoning | Functional correctness | Coding model evaluation | K value, test suite quality |
| HumanEval | Python code | Function completion | Baseline coding ability | Limited scope, contamination |
| MMLU | General knowledge | Multiple choice | Broad factual knowledge | Contamination, MCQ limitations |
| HELM | Multi-domain | Multi-metric | Comprehensive responsible AI eval | Complexity, less used in practice |
| BLEU/ROUGE | Translation / summarisation | N-gram overlap | Regression testing | Surface similarity only |
| BERTScore | Open-ended generation | Semantic similarity | Better text quality proxy | Still not human judgment |
| LLM-as-judge | Any | LLM scoring | Scalable quality evaluation | Judge bias, gaming risk |

---

## Key Questions to Ask Your AI Team

1. Which benchmarks are you using, and why are they the right fit for our use case?
2. What's the K value in any Pass@K scores you're quoting?
3. Are you aware of any contamination risks with the benchmarks you're using?
4. How are you evaluating quality on the specific tasks our product does — not just on public benchmarks?
5. Is there an LLM-as-judge pipeline running in production? What's the judge model, and how is it validated?

---

*Previous: [Chapter 01 — Training Paradigms](./01-training-paradigms.md)*
*Next: [Chapter 03 — Data & Annotation](./03-data-and-annotation.md)*
