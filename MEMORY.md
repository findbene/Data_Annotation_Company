# Memory — Data Annotation Company

## Key Principles

- Pilot-first model prevents expensive full-project quality failures
- Taxonomy must be locked before annotation begins — never mid-project
- Cohen's kappa ≥ 0.75 is the quality floor, not the target
- JSONL is the universal ML training data format — always deliver in JSONL

## Technical Notes

- Label Studio is the right open-source tool for managing annotation projects at this scale
- Claude's annotation consistency is highest on clear binary tasks; drops on complex NER or subjective labeling
- rapidfuzz-style matching should not be used for annotation disagreement — use exact match or Cohen's kappa
- Calibration sets (50 items with gold standard labels) are essential for contractor onboarding

## Business Model Notes

- Per-item pricing scales better than hourly for both parties
- Pilot → Full project conversion rate should be > 80% if quality meets bar
- Contractor costs: $0.03–$0.08/item for simple tasks on Upwork; factor into per-item pricing

## Open Questions

- Should we build a proprietary annotation tool or stick with Label Studio?
- Can we specialize in a domain (medical NLP, legal NLP) for premium pricing?
- Is RLHF preference annotation (human preference labeling for LLM fine-tuning) a viable specialization?
