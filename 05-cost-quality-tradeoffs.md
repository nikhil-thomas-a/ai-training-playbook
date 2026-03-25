# Chapter 05 — Cost & Quality Tradeoffs

## The One-Line Version

Fine-tuning, prompt engineering, RAG, and scaling are not competing solutions — they solve different problems. Choosing the wrong one wastes months of engineering effort.

---

## The Decision Framework

Most AI product teams spend weeks debating "should we fine-tune?" when the more useful question is: **what problem are we actually trying to solve?**

Each approach addresses a different root cause of model underperformance:

| Root Cause | Right Approach |
|---|---|
| Model doesn't follow your format or style | Prompt engineering (fast) or SFT (durable) |
| Model lacks domain-specific knowledge | RAG (for facts) or SFT (for behaviour) |
| Model lacks recent information | RAG |
| Model makes poor quality judgments | RLHF / DPO |
| Model is too slow or too expensive | Smaller model + distillation or quantisation |
| Model can't do the task at all | Scale up (bigger model) or SFT |

---

## Approach 1 — Prompt Engineering

### What it is
Getting better outputs from an existing model by improving the instructions, context, format, and examples you give it — without changing the model weights.

Techniques: few-shot examples, chain-of-thought prompting, explicit output format instructions, persona/role setting, system prompt tuning.

### When to use it
- You need fast results (days, not weeks)
- The task is within the model's existing capability — it just needs direction
- You don't have training data yet
- You're still figuring out what "good" looks like

### When it's not enough
- The model consistently fails at the task despite extensive prompting
- The task requires knowledge the model doesn't have
- Latency or cost constraints make long system prompts untenable
- You need consistent behaviour that doesn't depend on a specific prompt

### Cost profile
Low upfront cost. Ongoing cost is the same as baseline inference (prompt tokens add some cost). Risk: context windows fill up; longer prompts = higher latency and cost at scale.

### Typical timeline
1–5 days to meaningful improvement, depending on iteration speed.

---

## Approach 2 — Retrieval-Augmented Generation (RAG)

### What it is
At inference time, retrieve relevant documents or data from an external knowledge base and include them in the model's context window. The model uses the retrieved content to answer the question.

Architecture:
```
User query → Embedding model → Vector DB search → Relevant chunks
                                                         ↓
                                          LLM generates response
                                          using retrieved chunks
```

### When to use it
- The task requires up-to-date information (current pricing, recent events, new policies)
- The task requires specific documents the model wasn't trained on (internal docs, proprietary data)
- You need to be able to attribute answers to sources
- Knowledge changes frequently — retraining would be too slow/expensive

### When it's not enough
- You need the model to *behave differently*, not just know more facts
- The task requires reasoning over very long or complex document collections
- Retrieval quality is poor (the model gets the wrong chunks)
- Low latency is critical (RAG adds a retrieval step)

### Cost profile
Medium upfront cost (embedding pipeline, vector database, chunking strategy). Per-request cost increases with context window usage (retrieved chunks use tokens). Infrastructure cost for vector DB.

### Typical timeline
1–3 weeks to a working prototype. 4–8 weeks to production-quality retrieval.

### Common failure modes
- **Retrieval failure:** wrong chunks retrieved → wrong answer with confident tone
- **Context stuffing:** too much retrieved content → model loses focus
- **Chunk boundary problems:** relevant content split across chunks → model misses it
- **Stale embeddings:** documents updated but embeddings not refreshed

---

## Approach 3 — Supervised Fine-Tuning (SFT)

### What it is
Train the model on a dataset of (instruction, ideal response) pairs to change its behaviour — not just its knowledge. See Chapter 01 for details.

### When to use it
- You need consistent behavioural changes that prompting can't reliably achieve
- You have (or can create) a high-quality dataset of 1,000+ examples
- You need the model to adopt a specific style, tone, or reasoning pattern
- You want to reduce token costs by removing lengthy system prompts
- You're adapting a general model to a specific domain (medical, legal, finance)

### When it's not enough
- You need up-to-date factual knowledge (SFT bakes in knowledge at training time; use RAG for dynamic facts)
- Your dataset is too small or too noisy
- The base model fundamentally can't do the task — no amount of SFT on a small model will make it reason like a large one
- You need preference alignment (helpfulness, harmlessness) — use RLHF/DPO on top of SFT

### Cost profile
Significant upfront investment: data collection, annotation, training compute, evaluation. Ongoing inference cost is the same as the base model (or cheaper if you use a smaller fine-tuned model vs. a larger prompted one).

### Typical timeline
4–12 weeks from data collection to validated fine-tuned model.

### The ROI question
Fine-tuning is worth it when:
- Training cost < (cost of longer prompts × inference volume) — i.e., the token savings pay back the training cost
- Behavioural consistency matters enough to justify the data investment
- You're at sufficient scale that the fixed cost of training amortises well

At low volume (< ~1M inferences/month), prompt engineering often has better ROI than fine-tuning.

---

## Approach 4 — RLHF / DPO (Preference Alignment)

### What it is
Train the model to produce outputs that humans prefer, using pairwise preference data. See Chapter 01 for details.

### When to use it
- After SFT — RLHF/DPO is a second stage, not a first
- The model produces correct outputs but they're not reliably helpful, safe, or well-formatted
- You have the ability to collect human preference data at scale
- Alignment quality is a core product requirement (safety-critical, customer-facing)

### Cost profile
High. Requires preference data collection (expensive), reward model training (RLHF) or preference-optimisation fine-tuning (DPO), and careful evaluation. DPO is substantially cheaper than full RLHF.

### When to skip it
Most product teams don't need to run their own RLHF/DPO. If you're using a foundation model (Claude, GPT-4, Gemini), it's already been alignment-tuned. Your job is SFT for domain/task adaptation and RAG for knowledge.

---

## Approach 5 — Scaling (Bigger Model)

### What it is
Use a larger, more capable base model when the task is genuinely beyond the current model's capability ceiling.

### When to use it
- The task requires multi-step reasoning the smaller model consistently fails at
- Accuracy requirements are very high and smaller models can't meet them
- You've exhausted prompting and fine-tuning without reaching required quality

### Cost profile
Higher inference cost per token. Larger models are slower. Cost scales approximately with parameter count.

### The capability ceiling test
Before concluding a model "can't do" a task, test:
1. Does the task require reasoning capabilities genuinely absent in the model? (Multi-hop reasoning, complex maths)
2. Or does it fail due to format/style/knowledge? (Addressable with prompting/SFT/RAG)

Only move to a larger model if the answer to question 1 is yes.

---

## Approach 6 — Model Distillation and Quantisation

### What they are
**Distillation:** Train a smaller "student" model to mimic the outputs of a larger "teacher" model. The student learns to approximate the teacher's behaviour at lower cost.

**Quantisation:** Reduce the numerical precision of model weights (e.g., from 32-bit to 4-bit floats) to reduce memory and compute requirements with minimal quality loss.

### When to use them
- You need low-latency inference (edge deployment, real-time applications)
- Cost at scale is prohibitive with the full-size model
- You've validated quality with a larger model and want to reproduce it cheaply

### Tradeoffs
Distilled/quantised models are smaller and faster but accept some quality degradation. The tradeoff is task-specific — small models can match large models on narrow tasks but fall behind on complex reasoning.

---

## The Decision Matrix

Work through this in order:

```
Step 1: Is the problem lack of knowledge/facts?
  → Yes: Start with RAG
  → No: Continue

Step 2: Is the problem lack of consistent behaviour/style?
  → Yes: Start with prompt engineering
  → If prompting is insufficient: SFT
  → No: Continue

Step 3: Is the problem poor quality judgment / alignment?
  → Yes: DPO (if you have preference data)
  → No: Continue

Step 4: Is the task beyond the model's capability ceiling?
  → Yes: Scale up (bigger model)
  → No: Revisit steps 1–3

Step 5: Is cost or latency the constraint?
  → Yes: Distillation or quantisation of your best model
```

---

## The Combined Architecture (Most Production Systems)

In practice, mature AI products use all of these, layered:

```
Foundation model (large, alignment-tuned)
  + SFT (domain/task adaptation)
  + RAG (dynamic knowledge)
  + Prompt engineering (runtime task direction)
  + Monitoring (Chapter 4)
  + Data flywheel (Chapter 3)
```

The key is knowing which layer addresses which problem — and not trying to solve a behaviour problem with more data, or a knowledge problem with fine-tuning.

---

## Cost Comparison (Rough Order of Magnitude)

| Approach | Upfront Cost | Ongoing Cost | Time to Value |
|---|---|---|---|
| Prompt engineering | Low (days of eng time) | Same as baseline + prompt tokens | Days |
| RAG | Medium (2–4 weeks eng) | Baseline + retrieval + extra tokens | Weeks |
| SFT (small dataset) | Medium-High (data + training) | Same or lower (shorter prompts) | 4–8 weeks |
| SFT (large dataset) | High | Same or lower | 8–16 weeks |
| DPO | High (preference data) | Same | 6–12 weeks |
| Full RLHF | Very high | Same | 12–24 weeks |
| Bigger model | None upfront | Higher per-token | Immediate |
| Distillation | Medium-High | Lower | 4–8 weeks |

---

## Key Questions to Ask Your AI Team

1. What's the root cause of the quality gap we're trying to close? (Knowledge? Behaviour? Capability ceiling?)
2. Have we exhausted prompt engineering before investing in fine-tuning?
3. What's the volume threshold at which fine-tuning starts to pay back vs. longer prompts?
4. If we're considering RAG, what's the plan for retrieval quality — how will we measure and improve it?
5. What's the quality degradation we'd accept for a 10× cost reduction? (Distillation conversation)

---

## Putting It All Together

You've now covered the full arc of how AI models are built and maintained:

1. **Training paradigms** (Ch. 1) — How models learn from data
2. **Evaluation metrics** (Ch. 2) — How we know if they're working
3. **Data & annotation** (Ch. 3) — Where training quality is won or lost
4. **Model monitoring** (Ch. 4) — How we detect degradation in production
5. **Cost & quality tradeoffs** (Ch. 5) — How to choose the right approach

The PM who understands all five can have substantive conversations about AI strategy — not just about features and timelines, but about the fundamental tradeoffs that determine whether an AI product succeeds.

---

*Previous: [Chapter 04 — Model Monitoring](./04-model-monitoring.md)*
*Back to: [Playbook README](./README.md)*
