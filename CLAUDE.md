# CLAUDE.md — Data Annotation Company

## Mission

Produce high-quality labeled training data for AI/ML teams using a Claude-first-pass + human QA methodology. Every project meets Cohen's kappa ≥ 0.75 inter-annotator agreement and is delivered in JSONL format with a QA report.

## Tier Classification

**Tier B — Launch After First Revenue.** Annotation projects require QA infrastructure and contractor relationships before scaling. Build these while running Tier A work.

## Service Scope

- Text classification (binary, multiclass, multilabel)
- Named Entity Recognition (NER)
- Sentiment analysis
- Instruction following / RLHF preference annotation
- Question-answer pair validation
- Taxonomy development and annotation guideline writing
- Quality assurance for client's own annotation workforce

## Annotation Workflow

1. **Taxonomy lock:** Client and annotator agree on label schema before any annotation begins
2. **Pilot (500–1,000 items):** Annotate small batch; calculate IAA; confirm ≥ 0.75 kappa
3. **Guidelines refinement:** Update annotation guidelines based on pilot edge cases
4. **Full annotation:** Claude first-pass → human reviewer → disagreement → third reviewer
5. **QA report:** Accuracy, IAA, edge case analysis, confidence distribution
6. **JSONL delivery:** One record per line, standard ML format

## What Claude Can Do Without Asking

- Annotate text items according to a provided taxonomy and guidelines
- Write annotation guidelines from a taxonomy and examples
- Calculate and explain Cohen's kappa from provided annotation data
- Draft QA reports from provided annotation statistics
- Write JSONL conversion scripts
- Review annotation guidelines for ambiguity or underspecified cases
- Update MEMORY.md, DECISIONS.md, PROGRESS.md, SESSION_HANDOFF.md

## What Requires Human Approval

- Accepting any annotation project (quality standards must be confirmed achievable)
- Declaring pilot kappa ≥ 0.75 and proceeding to full project
- Delivering any annotation dataset to client
- Changing the taxonomy after annotation has begun

## Quality Standards

- **IAA target:** Cohen's kappa ≥ 0.75 on all projects
- **Review protocol:** All items where Claude and human annotator disagree go to a third reviewer
- **Confidence threshold:** Items below confidence threshold flagged for human review
- **Error rate target:** < 5% error rate on spot-check of delivered items

## JSONL Delivery Format

Each annotation record in JSONL output:
```json
{"id": "item_001", "text": "...", "label": "positive", "confidence": 0.94, "annotator": "claude-3-5", "reviewed_by": "human_qa_1", "review_status": "confirmed"}
```
