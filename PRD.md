# Product Requirements Document
# Data Annotation Company

---

## Service 1: Annotation Pilot — $500–$1,000

**What It Is:** A 500–1,000 item annotation run to validate quality before committing to a full project.

**Purpose:**
- Validates that the taxonomy is well-defined (low kappa = ambiguous taxonomy)
- Validates that Claude + human reviewer approach meets the client's quality bar
- Surfaces edge cases that require guideline refinement before full run
- Gives client a sample of the deliverable format before committing

**Deliverable:**
- Annotated items (JSONL format)
- IAA report: Cohen's kappa between Claude and human reviewer
- Disagreement analysis: categories of disagreement and proposed guideline updates
- Recommended guidelines updates before full project

**Quality gate:** If kappa < 0.75, we investigate root cause, refine guidelines, and re-annotate at no charge until kappa ≥ 0.75.

**Timeline:** 5–7 business days

---

## Service 2: Full Annotation Project — $2,000–$20,000

**Scope:** 2,000–100,000+ items depending on task complexity and timeline.

**Pricing by task complexity:**
- Simple text classification (binary, short text, < 50 characters): $0.10–$0.15/item
- Moderate classification (multiclass, up to 200 words): $0.15–$0.30/item
- NER annotation (entity extraction): $0.30–$0.60/item
- Complex tasks (multi-attribute, long documents, subjective judgments): $0.60–$1.00/item

**Workflow:**
1. Taxonomy locked in writing
2. Claude first-pass annotation on all items
3. Human QA on 100% of pilot; 20%+ on full project
4. Disagreements → third reviewer resolution
5. JSONL delivery + QA report

**Delivery format (JSONL):**
```json
{"id": "item_001", "text": "...", "label": "positive", "confidence": 0.94, "reviewer": "confirmed"}
```

**Timeline:** Depends on volume. Pilot + full project timeline quoted per engagement.

---

## Service 3: Annotation Guidelines Consulting — $500–$1,500

**What It Is:** Professional annotation guidelines document for clients who want to run their own annotation workforce.

**Deliverable:**
1. Taxonomy document (all labels defined with decision criteria)
2. Annotation guidelines (when to apply each label, edge case rules)
3. Worked examples (10+ items with rationale for the label chosen)
4. Calibration set (50 items with gold-standard labels for annotator onboarding)
5. IAA tracking template (how to measure agreement between their annotators)

**For:** Teams building internal annotation capacity; researchers publishing datasets; companies managing offshore annotation contractors.

---

## Non-Negotiable Quality Standards

1. Pilot-first for every new project (no full run without a pilot)
2. Cohen's kappa ≥ 0.75 before delivery
3. Taxonomy locked in writing before first item is annotated
4. JSONL delivery format for all annotation outputs
5. DPA required for any personal or sensitive data
6. No delivering data that doesn't meet kappa threshold — investigate and fix first
