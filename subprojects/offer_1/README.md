# Offer 1: Text Classification Annotation

## What This Is

Annotate text samples with category labels for ML training data. Uses Claude first-pass + human QA with Cohen's kappa ≥ 0.75 quality standard.

## Who Buys This

ML engineers or AI leads at companies building:
- Sentiment classifiers (customer support triage, social listening)
- Intent detection systems (chatbots, voice assistants)
- Topic classifiers (content moderation, document routing)
- Any custom text classification model needing training data

## Process

1. Guidelines written and client-approved before annotation begins
2. Pilot (200–500 items) with kappa score — client approves before full project
3. Full project in 500-item batches, each with kappa ≥ 0.75
4. JSONL output ready for model training

## Pricing

| Complexity | Price |
|-----------|-------|
| Simple binary | $0.03–$0.04/item |
| Multi-class (3–7 labels) | $0.05–$0.07/item |
| Complex multi-class | $0.07–$0.10/item |
| Pilot (any complexity) | $500 flat |

## Quality Standard

Cohen's kappa ≥ 0.75 on every batch. Reported in the quality report with every delivery. Clients see the actual score — no black box.

## Upsell

After a classification project: if client is also building an NER system or needs annotation guidelines consulting for their internal team, that's Offer 2 or Offer 3.
