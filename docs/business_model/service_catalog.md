# Service Catalog — Data Annotation Company

## Service 1: Text Classification Annotation

**What it is:**
Annotate text samples with category labels. Includes: binary classification (positive/negative, spam/not-spam), multi-class classification (topic, department, priority), multi-label (item can have multiple labels).

**What's included:**
- Annotation guidelines creation and client approval
- 50-item pilot with kappa score and quality report
- Claude first-pass annotation + human QA
- Kappa measurement on every 500-item batch
- JSONL output (one item per line)
- Label distribution report per batch
- 30-day Q&A period

**What's not included:**
- Custom model training on the annotated data
- Annotation of images, audio, or video
- Tasks requiring annotation in languages we don't support

**Quality standard:** Cohen's kappa ≥ 0.75. Reported on every batch.

**Pricing:**
- $0.03–$0.08/item (varies by label set complexity)
- Pilot (200–500 items): $500 flat

**Timeline:** 5,000 items in approximately 10 business days.

---

## Service 2: Named Entity Recognition (NER) Annotation

**What it is:**
Tag entities in text: person names, organization names, locations, dates, product names, or custom entity types. More complex than classification — requires span-level annotation.

**What's included:**
- Entity type schema definition and client approval
- Annotation guidelines with span examples
- 100-item pilot with kappa score
- Claude first-pass NER + human QA (higher human review rate than classification)
- JSONL output with span offsets
- 30-day Q&A period

**Quality standard:** Cohen's kappa ≥ 0.75 on entity type agreement, token-level F1 ≥ 0.80 reported alongside kappa.

**Pricing:**
- $0.05–$0.15/item (higher than classification — NER is more time-intensive)
- Pilot (100 items): $500 flat

**Timeline:** 5,000 items in approximately 15 business days.

---

## Service 3: Annotation Guidelines Consulting

**What it is:**
For ML teams that want to do their own annotation but need professional-quality guidelines written. We create the guidelines, worked examples, gold standard set, and calibration protocol — they handle the annotation.

**What's included:**
- Task analysis session (1 hour)
- Full annotation guidelines document (label definitions, decision tree, worked examples)
- 50-item gold standard set with verified labels
- Calibration protocol for their annotators
- One revision round based on client feedback

**Pricing:** $500–$1,500 depending on task complexity and number of labels.

**Timeline:** 5–7 business days.

---

## Add-Ons

| Service | Price |
|---------|-------|
| Rush delivery (< 5 business days on 5K items) | +50% |
| Inter-annotator agreement report (detailed kappa breakdown by label) | $200 |
| Model performance evaluation using labeled data | Quote |
| Custom Label Studio setup and hosting | $500 flat |
