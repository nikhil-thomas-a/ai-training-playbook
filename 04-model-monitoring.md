# Chapter 04 — Model Monitoring

## The One-Line Version

A model that performed well at launch will not necessarily perform well in six months. Monitoring is how you find out before your users do.

---

## Why Models Degrade

Models don't break the way software breaks. There's no stack trace, no error log, no obvious failure point. They drift — gradually producing outputs that are less useful, less accurate, or less aligned with user expectations.

Three root causes:

**Data drift.** The distribution of real-world inputs shifts away from the training distribution. Users start asking questions the model wasn't trained to handle well. Seasonal patterns, product changes, new user segments — all cause drift.

**Concept drift.** The correct answer to a question changes. A model trained on 2023 pricing data gives wrong answers in 2025. A model trained on pre-policy-change guidelines gives non-compliant answers after the policy changes.

**Model decay.** Even without input drift, user expectations and quality standards evolve. A response that felt helpful in 2023 may feel generic or inadequate in 2025 as users become more sophisticated.

---

## What to Monitor

### 1. Output quality score
A proxy metric for output quality, measured on a sample of live inferences. Can be:
- LLM-as-judge score (automatic, scalable)
- Human spot-check rating (slower, more reliable)
- Combination: LLM judge + human validation of a subset

**Alert threshold:** Quality score drops >5% from baseline over a rolling 7-day window.

### 2. Input distribution metrics
Statistical measures of how the distribution of inputs is changing over time.

| Metric | What It Detects |
|---|---|
| Average input length | Shift in query complexity |
| Vocabulary novelty rate | New topics entering the distribution |
| Topic distribution (via clustering or embeddings) | Semantic shifts in user intent |
| OOD (out-of-distribution) detection score | Queries far from training distribution |

### 3. Downstream business metrics
The metrics your product actually cares about — the proxy for whether the model is doing its job.

| Product Type | Downstream Metric |
|---|---|
| Coding assistant | Task completion rate, retry rate |
| Customer service bot | Resolution rate, escalation rate |
| Content generation | User edit rate, rejection rate |
| Search / retrieval | Click-through rate, zero-result rate |

These are the most important metrics, but the hardest to attribute — many things affect them beyond model quality.

### 4. Latency and cost
Not quality metrics, but critical for production health.

- P50/P95/P99 inference latency
- Token count per request (drives cost)
- Error rate (rate limit errors, timeouts, malformed outputs)

---

## Types of Drift

### Input drift (covariate shift)
The distribution of inputs P(X) changes. The model was trained on X_train but now sees X_production.

**How to detect:**
- Track statistical distance between recent inputs and training distribution (KL divergence, Population Stability Index)
- Monitor embedding distribution drift — embed inputs and track the centroid over time
- Alert on sustained shift in input feature statistics (length, topic, vocabulary)

**Example:** A customer service model trained on English-only queries starts receiving a significant volume of Spanish queries as the product expands to Latin America.

### Label drift (concept drift)
The relationship P(Y|X) changes — the right answer to the same question changes.

**How to detect:**
- Harder than input drift — you need a quality signal for live outputs
- LLM-as-judge scoring on a consistent set of probe questions over time
- Human evaluation on held-out "sentinel" examples at regular intervals

**Example:** A legal document assistant trained on UK law gives incorrect answers after a regulatory change.

### Feedback drift
User behaviour changes in ways that suggest the model is no longer meeting expectations — even if quality scores haven't dropped yet.

**How to detect:**
- Rising retry rate (user requests the same thing again, implying dissatisfaction)
- Rising edit rate (user edits the model's output more than before)
- Falling engagement with model-generated content

---

## Building a Monitoring Pipeline

### Minimal viable monitoring stack

```
Inference logs → Quality scoring → Dashboard + alerts
```

1. **Log every inference**: prompt, response, timestamp, user segment (anonymised)
2. **Sample and score**: score a random sample (1–5%) using LLM-as-judge or human raters
3. **Track rolling metrics**: 7-day rolling average of quality score, input distribution statistics
4. **Set alerts**: Slack/PagerDuty alert when metric crosses threshold
5. **Weekly review**: PM + ML lead review the dashboard together

### The sentinel question set
A fixed set of 50–100 questions run against the model every week. These don't change. They give you a stable, comparable quality signal over time — isolated from input distribution changes.

Choose sentinels that cover:
- Core use cases (the 20% of question types that represent 80% of volume)
- Edge cases (historically problematic inputs)
- Adversarial examples (inputs designed to elicit bad behaviour)
- Capability probes (questions that test specific model abilities)

Run the sentinel set weekly. Score using LLM-as-judge and/or human raters. Plot the trend. Any sustained drop over 3+ weeks warrants investigation.

---

## A/B Evaluation — When You Make a Change

Any time you update a model (retrain, fine-tune, change a system prompt, update RAG retrieval), run an A/B evaluation before fully deploying.

### The basic structure
- **Control:** existing model
- **Treatment:** new model
- **Traffic split:** typically 5–20% of traffic to treatment initially
- **Duration:** long enough to see statistically significant results (minimum 1 week, ideally 2–4)
- **Primary metric:** the quality or business metric you're optimising for
- **Guardrail metrics:** metrics that must not get worse (e.g., safety, latency, cost)

### Common failure modes in A/B evaluation
- **Novelty effect:** users engage more with the new model initially just because it's different; effect wears off
- **Simpson's paradox:** the new model performs better overall but worse for important subgroups
- **Underpowered test:** too little traffic or too short a window to detect real differences
- **Metric gaming:** the new model scores better on the evaluation metric but performs worse on downstream business outcomes

### Statistical significance in A/B evals
Use a power analysis to determine sample size before starting the test. A common mistake is running a test for a week, seeing a positive trend, and shipping — only to find the effect disappears as more data comes in.

Minimum detectable effect size of 2–3% with 80% statistical power typically requires tens of thousands of inferences per variant for most quality metrics.

---

## Regression Testing

Every model update needs a regression test: a check that the new model hasn't degraded on tasks the old model handled well.

### Regression test structure
1. **Baseline benchmark:** run new model on the same eval set used for the previous model
2. **Comparison:** flag any task category where new model scores >2% below old model
3. **Manual review:** review flagged cases to understand the cause
4. **Rollback criteria:** define in advance what would trigger a rollback (e.g., any regression > 5% on a tier-1 use case)

---

## The PM Role in Monitoring

Monitoring is often treated as a purely technical concern. It isn't. The PM owns:

- **Defining what "good" looks like** — the quality rubric that LLM-as-judge or human raters use
- **Setting alert thresholds** — what level of drift warrants action
- **Establishing the review cadence** — weekly/monthly dashboard reviews
- **Defining rollback criteria** — at what point do we revert to the previous model
- **Connecting model quality to business outcomes** — building the measurement infrastructure to see whether model changes move product metrics

---

## Monitoring Maturity Levels

| Level | What Exists | Who Has It |
|---|---|---|
| 0 — None | No monitoring. Quality degrades silently. | Many teams shipping their first model |
| 1 — Basic | Output logging + manual spot checks | Early-stage AI products |
| 2 — Automated scoring | LLM-as-judge on sampled outputs, basic dashboard | Mid-stage teams |
| 3 — Full pipeline | Input drift detection, sentinel set, A/B framework, regression tests | Mature AI products |
| 4 — Self-improving | Monitoring feeds training data flywheel (Chapter 3) | Best-in-class |

---

## Key Questions to Ask Your AI Team

1. What percentage of live inferences are we sampling and scoring for quality?
2. Do we have a sentinel question set? When was it last run?
3. What's our alert threshold for quality score degradation, and how quickly would we know?
4. What's the process for an A/B evaluation when we update the model?
5. How does a monitoring signal today translate into a training improvement? (Links back to the flywheel from Chapter 3)

---

*Previous: [Chapter 03 — Data & Annotation](./03-data-and-annotation.md)*
*Next: [Chapter 05 — Cost & Quality Tradeoffs](./05-cost-quality-tradeoffs.md)*
