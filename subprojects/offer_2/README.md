# Offer 2: NER Annotation + Guidelines Consulting

## What This Is

Two related services: (1) Named Entity Recognition annotation at kappa ≥ 0.75, and (2) Annotation guidelines consulting for ML teams that want to do their own annotation.

## NER Annotation

**Who buys it:** ML engineers building information extraction systems — pulling named entities (people, companies, locations, products, custom domain-specific entities) from unstructured text.

**What makes it harder than classification:**
- Annotators must identify entity boundaries (where does the entity start and end?)
- Nested entities (a company name within a longer phrase)
- Entity types with fuzzy definitions ("is this a product or a brand?")
- Requires span-level output (start and end character offsets), not just a label

**Quality metric:** Cohen's kappa on entity type agreement + token-level F1 (both reported).

**Pricing:**
- Simple (1–3 entity types): $0.08–$0.12/item
- Complex (5+ entity types or domain-specific): $0.12–$0.20/item
- Pilot: $500 flat

## Annotation Guidelines Consulting

**Who buys it:** ML teams that have annotation capacity but need professional guidelines to get their annotators to agree. They've tried annotating with vague label definitions and gotten low kappa. They need someone to write proper guidelines.

**What we deliver:**
- Task analysis session (1 hour)
- Full annotation guidelines document: label definitions, decision tree, worked examples for every label
- 50-item gold standard set with verified labels
- Calibration protocol for their annotators
- One revision round

**Pricing:** $500–$1,500 depending on label set complexity.

**This is the highest-margin service.** The guidelines consulting fee covers 3–5 hours of work at a high effective hourly rate. It also creates a relationship that often leads to annotation project referrals.

## Upsell Path

Guidelines consulting → annotation project: "Now that your guidelines are solid and your annotators are calibrated, would you like us to run the actual annotation at scale?"

NER project → classification: "Now that you have entity-level labels, do you also need classification labels on the same items?"
