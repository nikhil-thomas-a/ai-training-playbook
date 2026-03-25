# Chapter 03 — Data & Annotation

## The One-Line Version

The model is a reflection of its training data. Data quality decisions made in week one will still be affecting model behaviour in production two years later.

---

## Why Data Is the Hardest Part

In most AI projects, the model architecture is the least interesting variable. The same model, trained on different data, produces wildly different results. Yet data and annotation get a fraction of the planning attention that model selection does.

This chapter is about the ops side of AI training — the part that's unglamorous, expensive, and decisive.

---

## Dataset Design

### The questions to answer before collecting any data

**1. What task are we training for?**
Be specific. "Customer service" is not a task. "Responding to refund requests in under 100 words in a friendly but firm tone" is a task. The specificity of your task definition determines the coherence of your training data.

**2. What does a good output look like?**
Write 10–20 gold-standard examples before you start labelling at scale. These become your annotation guidelines. If you can't write 10 good examples, you don't know your task well enough to label it consistently.

**3. What does a bad output look like?**
Define failure modes explicitly. Annotators need to know what to penalise. "Not helpful" is not a failure mode. "Fails to address the specific question asked", "includes information not present in the source", "uses a dismissive tone" — these are failure modes.

**4. What's the input distribution?**
Your training data should reflect the real distribution of inputs your model will see in production. If 60% of real user queries are short (under 20 words), your training data should roughly reflect that. Misaligned distributions produce models that perform well in testing and poorly in production.

### Data sourcing options

| Source | Quality | Cost | Scalability |
|---|---|---|---|
| Human-written examples | High | High | Low |
| AI-generated + human-filtered | Medium-High | Medium | High |
| Web scraping + filtering | Variable | Low | Very high |
| Synthetic generation (programmatic) | Variable | Low | Very high |
| Existing domain datasets | Variable | Low-Medium | Medium |

Most production training pipelines use a mix. High-quality human-written data anchors the SFT phase; AI-generated data, carefully filtered, scales it.

---

## Annotation Guidelines

Good annotation guidelines are the single highest-ROI investment in a labelling project.

### What a good annotation guideline contains

1. **Task definition** — 1 paragraph, plain English, what the annotator is being asked to do
2. **Positive examples** — 5–10 labelled examples of correct annotations with explanations
3. **Negative examples** — 5–10 labelled examples of incorrect annotations with explanations of why they're wrong
4. **Edge case library** — the ambiguous cases you've identified, with documented decisions for each
5. **Decision tree** — for complex tasks, a flowchart that walks annotators through the decision logic
6. **Calibration exercises** — a set of 20–30 examples with known correct answers, used to train annotators before they start

Bad annotation guidelines (and their consequences):
- "Label this as positive if the response is helpful" → 40% inter-annotator disagreement
- No examples → annotators develop their own mental models, which diverge
- No edge case guidance → inconsistent handling of the 20% of cases that drive most of the variance

---

## Inter-Annotator Agreement (IAA)

### What it is
A statistical measure of how consistently multiple annotators label the same examples.

High IAA → annotators are interpreting the task the same way → your labels are reliable.
Low IAA → annotators are interpreting the task differently → your labels are noisy → your model will be confused.

### Measuring IAA

**Cohen's Kappa (κ)**
The standard metric for pairwise annotator agreement. Adjusts for chance agreement.

| κ value | Interpretation |
|---|---|
| < 0.20 | Slight agreement — guidelines need significant revision |
| 0.21–0.40 | Fair agreement — guidelines need improvement |
| 0.41–0.60 | Moderate agreement — acceptable for some tasks |
| 0.61–0.80 | Substantial agreement — good |
| > 0.80 | Almost perfect agreement — excellent |

**Fleiss' Kappa**
Extension of Cohen's Kappa for more than 2 annotators. Use this when you have multiple annotators per item.

### The PM lens
Run an IAA check **before labelling at scale**. Give 50–100 items to 3 annotators working independently. Calculate Kappa. If κ < 0.6, stop. Revise the guidelines. Run another IAA check.

Scaling a low-IAA labelling project doesn't produce more data — it produces more noise, faster.

**Target by task type:**
- Binary classification (harmful/not harmful): κ ≥ 0.75
- Preference ranking (response A vs. B): κ ≥ 0.65
- Multi-class labelling: κ ≥ 0.60
- Open-ended quality scoring (1–5): κ ≥ 0.55

---

## Annotation Quality Controls

### Double annotation + adjudication
Have 2 annotators label each item independently. Flag disagreements for adjudication (a senior annotator or domain expert resolves the conflict). Expensive but highest quality.

### Spot checking
Random sampling of completed annotations for quality review. Catch systematic errors early. Minimum 5% spot-check rate; higher for new annotators.

### Canary items
Include known-correct items (from your gold standard set) in each annotator's queue. Track canary accuracy per annotator over time. Drop below 85% canary accuracy → flag for re-training.

### Annotator calibration sessions
Weekly 30-minute sessions where the annotation team reviews edge cases and contested items together. Keeps guidelines current and keeps annotators aligned.

---

## The Data Flywheel

The most valuable AI teams build systems that get better with use.

### How it works

```
Users interact with the model
  → Outputs are logged
  → Low-quality outputs are flagged (user feedback, automated scoring, or expert review)
  → Flagged outputs become training candidates
  → Model is retrained on improved examples
  → Better model → better outputs → less flagging
```

### What makes a flywheel work

**Reliable output logging.** You can't improve what you can't measure. Every inference should be logged (with appropriate privacy controls).

**A quality signal.** Some proxy for "this output was bad": user thumbs-down, retry rate, escalation, low LLM-judge score. The quality signal doesn't need to be perfect — it needs to be consistent.

**A curation pipeline.** Not all flagged outputs become training data. A human review step (or a high-confidence automated filter) ensures you're training on genuinely improved examples, not just human annotations of bad model outputs.

**Training cadence.** Define how often the model retrains on new data. Daily is rare and expensive. Weekly or monthly is common. Quarterly is a minimum for anything with significant user volume.

### The PM lens
The data flywheel is a product and ops problem as much as a technical one. You need: logging infrastructure, a quality signal that stakeholders trust, a review workflow, and a training cadence with defined criteria for "ready to retrain."

Ask your team: "What's the path from a bad user interaction today to an improved model next month?" If they can't describe it clearly, you don't have a flywheel — you have a one-shot trained model that will degrade over time.

---

## Data Governance

### What needs to be documented

| Item | Why It Matters |
|---|---|
| Dataset provenance | Legal compliance, reproducibility |
| Annotation guidelines version | Reproducibility, debugging |
| Annotator demographics | Bias auditing |
| IAA scores by task type | Quality assurance |
| Data splits (train/val/test) | Evaluation integrity |
| Known biases or gaps | Responsible AI disclosure |

### The test set problem
Your test set must **never be used for training or hyperparameter tuning**. Once a test set is used for decisions, it becomes a validation set and can no longer give you an unbiased measure of performance. Maintain a held-out test set that only gets evaluated against when you're ready to report final numbers.

---

## Common Data Mistakes (And How to Avoid Them)

| Mistake | Consequence | Fix |
|---|---|---|
| Labelling before writing guidelines | High IAA variance, unusable data | Write and validate guidelines first |
| Scaling before IAA check | Large noisy dataset that hurts model performance | Always IAA-check before scaling |
| Training and test set contamination | Inflated eval scores, surprises in production | Strict data separation from the start |
| Ignoring annotator fatigue | Declining quality over time | Rotate tasks, set session limits, run regular canary checks |
| Static dataset, no flywheel | Model degrades as distribution shifts | Design the feedback loop from day one |

---

## Key Questions to Ask Your AI Team

1. What are the annotation guidelines, and when were they last updated?
2. What's the IAA score on the current training dataset?
3. What quality controls are in place for ongoing annotation?
4. Describe the data flywheel: how does a bad user interaction today become a training improvement next month?
5. What's in the test set, and how is contamination prevented?

---

*Previous: [Chapter 02 — Evaluation Metrics](./02-evaluation-metrics.md)*
*Next: [Chapter 04 — Model Monitoring](./04-model-monitoring.md)*
