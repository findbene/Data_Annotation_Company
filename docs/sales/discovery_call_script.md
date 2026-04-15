# Discovery Call Script — Data Annotation Company

## Before the Call

- Research the company's AI product or research area — what are they building? What kind of model might need labeled data?
- Check their GitHub — any public NLP repos that give hints about their stack?
- Know your proven task types and kappa track record for those types

---

## Call Structure (30–45 minutes)

### Opening

> "Thanks for making time. I want to understand your annotation needs and what you're building. Then I'll explain how we work — specifically our quality methodology — and we can figure out if it's a fit. Sound good?"

### Task Discovery (15 minutes)

**What's the task?**
> "What kind of annotation are you looking for? Classification, NER, something else?"

**What's the data?**
> "What does the text look like — customer reviews, support tickets, social media, internal documents? What language?"

**What are the labels?**
> "Walk me through the label set. How many categories? How would you define each one?"

**What's the intended use?**
> "What model is this data going to train? What's the downstream task?"

**Have you tried annotation before?**
> "Have you done any annotation on this task type already? What quality did you see?"

If they mention kappa: lean in. They understand quality. If they don't: introduce it.

> "For text classification tasks, we use Cohen's kappa as our quality metric. We target ≥ 0.75 — substantial agreement — and report the actual score on every batch. Is that a metric your team cares about, or would you like me to explain why it matters for training data quality?"

**Scale and timeline?**
> "How many items are you looking to annotate? Is there a project deadline?"

**Format requirements?**
> "What format do you need for the output? JSONL? CSV? Does your training pipeline have specific schema requirements?"

### Scope Preview (10 minutes)

> "Based on what you've described — [task type, label count, volume] — here's what I'd recommend: we start with a pilot. [200–500] items, we write the annotation guidelines, get your sign-off, and annotate. You see the JSONL output plus the kappa score. If the quality meets your bar, we proceed to the full [X]-item project."

Walk through: guidelines, Claude first-pass, human QA, kappa measurement, JSONL delivery.

**Investment:**
> "For the pilot at [200–500] items: $500 flat. For the full [X]-item project at $[Y]/item: approximately $[Z]. Does that fit your budget?"

### Next Steps

> "If you want to move forward: I'll send you a one-page project agreement today. You send me a sample of 20 items — just so I can see the data format and assess the task before we finalize the pilot scope. We can start the pilot within 3–5 business days of agreement signing."

---

## Disqualification Signals

- Image, audio, or video annotation (wrong service)
- < 500 items (uneconomical — offer flat-fee mini-project only if likely to expand)
- Task is highly subjective (kappa ≥ 0.75 may not be achievable — be honest)
- Language we don't have calibrated reviewers for

---

## Post-Call Actions

1. Send project agreement within 2 hours
2. Log in pipeline: company, contact, task type, estimated items, estimated value, next action
3. Request 20-item sample for task assessment
