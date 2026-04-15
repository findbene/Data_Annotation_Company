# Decisions Log — Data Annotation Company

## Decision 1: Pilot-First Model

**Decided:** No project over 1,000 items proceeds without a pilot first.

**Reasoning:** Quality issues discovered at 10,000 items require re-annotating 10,000 items. Quality issues discovered at 500 items require re-annotating 500 items. The pilot protects both parties.

## Decision 2: Cohen's Kappa ≥ 0.75 Required

**Decided:** No project is delivered below 0.75 kappa. If kappa is below 0.75, we investigate and re-annotate at no charge until it meets the threshold.

**Reasoning:** This is the industry standard for production ML training data. Delivering below this threshold delivers data that may degrade model performance — not improve it.

## Decision 3: JSONL as Standard Delivery Format

**Decided:** All annotation deliverables are in JSONL format (one JSON object per line).

**Reasoning:** JSONL is the universal format for ML training data ingestion. HuggingFace datasets, PyTorch DataLoaders, and most ML frameworks support JSONL natively.

## Decision 4: Taxonomy Lock Before First Item

**Decided:** The label taxonomy is agreed and locked in writing before any annotation begins. Mid-project taxonomy changes require a formal change request and additional billing.

**Reasoning:** Taxonomy changes invalidate prior annotations. This is the most expensive form of scope creep in annotation work.

## Decision 5: Claude First-Pass + Human QA Model

**Decided:** Claude performs first-pass annotation on all items. Human reviewers perform QA on 100% of the pilot and 20%+ of the full project.

**Reasoning:** Pure human annotation is too slow and expensive to be competitive at our price point. Pure Claude annotation without human QA cannot reliably meet ≥ 0.75 kappa on complex tasks. The combined model is faster than pure human, more reliable than pure AI.
