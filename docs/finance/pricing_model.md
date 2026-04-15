# Pricing Model — Data Annotation Company

## Core Pricing

### Text Classification Annotation

| Complexity | Price per Item | Description |
|-----------|---------------|-------------|
| Simple binary (2 labels, clear criteria) | $0.03–$0.04 | Spam/not-spam, positive/negative with clear definition |
| Multi-class (3–7 labels, moderate complexity) | $0.05–$0.07 | Intent detection, topic classification |
| Complex multi-class (7+ labels or high ambiguity) | $0.07–$0.10 | Industry-specific classification, nuanced sentiment |

### NER Annotation

| Complexity | Price per Item | Description |
|-----------|---------------|-------------|
| Simple (1–3 entity types, clear boundaries) | $0.08–$0.12 | Person + Organization + Location |
| Complex (5+ entity types, nested, or domain-specific) | $0.12–$0.20 | Custom entity schemas, legal or medical domains |

### Pilot Rate

$500 flat for any pilot (200–500 items), regardless of task type. 

If client proceeds to full project: pilot cost credited toward the full project price (for projects > $3,000).

### Annotation Guidelines Consulting

$500–$1,500 depending on task complexity and number of labels.

---

## Cost Structure

**Claude API cost:**
- ~1,000 input tokens + ~50 output tokens per classification item
- At Claude Haiku pricing: ~$0.0002–$0.0003/item
- At Sonnet pricing: ~$0.001/item

**Human QA cost (Upwork contractor):**
- $0.03–$0.08/item reviewed
- At 30% review rate: ~$0.01–$0.024/item

**Gross margin by complexity:**
- Simple binary at $0.04/item: ~$0.04 - $0.015 (API + QA) = ~$0.025 gross → 62% margin
- Complex at $0.10/item: ~$0.10 - $0.04 (higher QA rate) = ~$0.06 gross → 60% margin

Volume is required for this business. At 10,000 items per project:
- Simple: $400 gross → $250–$300 after founder time
- Complex: $1,000 gross → $600–$700 after founder time

Two concurrent projects of 10,000 items each = $500–$600/week → sustainable solo operation.

---

## Volume Pricing

| Monthly Volume Commitment | Discount |
|--------------------------|---------|
| 10,000 items/month | 5% |
| 25,000 items/month | 10% |
| 50,000 items/month | Custom — negotiate |

---

## Revenue Targets

| Milestone | Target |
|-----------|--------|
| First project (pilot) | $500 |
| First full project | $2,000–$5,000 |
| Month 3 revenue | $3,000–$5,000 |
| Month 6 revenue | $5,000–$10,000 |

At scale (Month 12): 3–5 concurrent projects at 5,000–20,000 items each = $15,000–$40,000/month gross before costs.

---

## Pricing Rules

**Never discount below $0.03/item.** Below that, margins collapse and quality suffers because you can't pay contractors adequately.

**Raise prices as kappa track record builds.** The kappa score is what justifies premium pricing. Every project with ≥ 0.80 kappa is proof that the higher price is worth paying.

**Pilot pricing is non-negotiable.** The $500 pilot flat fee exists because it covers setup time (guidelines writing, Label Studio configuration, calibration). Do not waive it.
