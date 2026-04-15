# Business Requirements Document
# Data Annotation Company

---

## Business Objective

Generate $5,000 from first two annotation projects. Build a portfolio demonstrating kappa ≥ 0.75 quality. Establish the Claude-first-pass + human QA methodology as a differentiator.

## Revenue Model

| Service | Price | Margin | Notes |
|---------|-------|--------|-------|
| Annotation Pilot | $500–$1,000 | ~60–70% | Higher human time ratio |
| Full Project | $2,000–$20,000 | ~70–80% | Scales with volume |
| Guidelines Consulting | $500–$1,500 | ~90% | Low tool cost |

## Cost Structure (Per Annotation Project)

- Claude API for first-pass: ~$5–20 per 1,000 items (varies by text length)
- Human reviewer (Upwork contractor): $0.03–$0.08/item for simple tasks
- Label Studio: free (open source)

At 10,000 items, $0.20/item price, ~$15 Claude API + ~$0.05 contractor = $0.20 cost → $0 margin
At 10,000 items, $0.25/item price → 20% margin → $500 gross

**Volume is required for this business to work.** Target projects > 5,000 items for acceptable margins.

## Client Acquisition

- ML communities: HuggingFace forums, MLOps Community
- Twitter/X: ML engineers building classifiers or fine-tuning models
- Academic research groups (lower budget but good portfolio material)
- AI product companies with custom model requirements

## Quality Commitment

Cohen's kappa ≥ 0.75 is the published quality standard. We never deliver below this threshold. This is our primary differentiation from commodity annotation services.

## Contractor Management

Build a pool of 3–5 vetted human reviewers before taking large projects. Onboard with:
- Calibration set (50 items with gold labels)
- Written annotation guidelines
- Per-item payment (not hourly) — aligns incentives with throughput and accuracy
