# Data Annotation Company

**Tier: B — Launch After First Revenue**
**Revenue Target: $5K from first two annotation projects**

---

## What This Business Does

We annotate text, image, and structured data for AI/ML teams who need labeled training data. The model: Claude performs first-pass annotation at scale, human reviewers (us + contractors) perform quality assurance, and deliverables meet Cohen's kappa ≥ 0.75 inter-annotator agreement.

This is not a commodity annotation farm. We focus on small-to-medium annotation projects ($2,000–$20,000) where quality matters — classification, NER, sentiment analysis, question answering, and instruction following datasets.

---

## Target Clients

- ML engineers at startups training or fine-tuning a model
- AI product teams building domain-specific classifiers
- Research teams at universities or companies running annotation studies
- NLP teams building evaluation datasets

**Minimum viable client:** Has a specific annotation task, labeled examples of what they want, budget ($0.10–$1.00/item), and quality requirements they can describe (accuracy, agreement rate, taxonomy size).

---

## Main Offers

| Offer | Price | Deliverable |
|-------|-------|-------------|
| Annotation Pilot | $500–$1,000 | 500–1,000 labeled items, QA report, IAA report |
| Full Annotation Project | $2,000–$20,000 | Full dataset labeled, QA report, JSONL delivery |
| Annotation Guidelines Consulting | $500–$1,500 | Annotation guidelines + label taxonomy documentation |

---

## Non-Negotiables

1. **Pilot-first model** — no project over 1,000 items without a pilot first
2. **Cohen's kappa ≥ 0.75** — all projects must meet this IAA threshold before full delivery
3. **JSONL delivery format** — standard for ML training data ingestion
4. **No sensitive data without DPA** — same requirement as Data Enrichment agency
5. **Taxonomy defined before annotation begins** — label schema agreed and locked before first item is annotated
6. **Disagree → human review** — any item where Claude and human reviewer disagree goes to a third human reviewer

---

## Repo Map

```
Data_Annotation_Company/
├── README.md                    ← You are here
├── CLAUDE.md                    ← Operating instructions
├── PRD.md, BRD.md, TRD.md, DRD.md, ARD.md
├── MEMORY.md, DECISIONS.md, PROGRESS.md, SESSION_HANDOFF.md
├── .claude/                     ← Control plane
└── docs/
    ├── business_model/          ← ICP, pricing, taxonomy
    ├── operations/              ← Playbooks, SOPs
    ├── sales/                   ← Outreach, proposals
    ├── delivery/                ← Annotation workflow, QA, IAA
    ├── finance/                 ← Pricing model
    ├── self_improving_loop/     ← Quality improvement
    ├── templates/               ← Annotation guidelines, reports
    └── execution_guides/        ← Step-by-step founder guides
```
