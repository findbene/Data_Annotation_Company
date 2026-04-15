# Agency Architecture Document
# Data Annotation Company

---

## Engagement Architecture

```
ACQUIRE
  ↓
ML community outreach (Twitter/X, HuggingFace, MLOps Slack)
  ↓
QUALIFY
  ↓
[Discovery Call] → Task type? Volume? Taxonomy ready? Timeline? Budget?
Request sample (50 items) for feasibility assessment
  ↓
PILOT
  ↓
[Annotation Pilot — $500–$1,000]
DPA signed (if sensitive data) → 500–1,000 items → Claude first-pass
→ Human QA → IAA report (kappa ≥ 0.75?) → Guidelines refinement
  ↓
FULL PROJECT
  ↓
Taxonomy locked → Scale annotation → Weekly progress updates → Deliver
  ↓
CLOSE
  ↓
Client reviews JSONL → Disputes resolved → Final delivery → Data destruction
```

---

## Annotation Pipeline Architecture

```
Raw items (CSV/JSON from client)
        ↓
Preprocessing (normalize, assign IDs, batch into API-safe chunks)
        ↓
Claude annotation (API calls, structured output with label + confidence)
        ↓
Label Studio (import for human QA review)
        ↓
Human reviewer (100% pilot; 20%+ full project)
        ↓
Disagreement flagging (any Claude ≠ Human → third reviewer)
        ↓
IAA calculation (cohen_kappa_score on human-reviewed subset)
        ↓
If kappa ≥ 0.75: export JSONL
If kappa < 0.75: investigate → refine guidelines → re-annotate
        ↓
QA report generation
        ↓
Delivery to client
```

---

## Quality Architecture

Three-tier quality system:
1. **Claude first-pass:** Speed and scale (90%+ annotation at low cost)
2. **Human QA:** Accuracy verification and edge case detection
3. **Disagreement resolution:** Third reviewer eliminates ambiguous cases

IAA tracking throughout:
- Rolling kappa calculated every 100 items
- Alert if kappa drops below 0.75 on any 100-item batch
- Root cause analysis on disagreement patterns

---

## Contractor Architecture

Maintain pool of 3–5 vetted human reviewers:
- Domain specialists when possible (medical NLP → medical background reviewers)
- Per-item payment via Upwork
- Calibration onboarding: 50-item calibration set, must achieve ≥ 80% accuracy
- Never give contractor access to full raw client dataset — only the items assigned in Label Studio
