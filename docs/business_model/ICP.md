# Ideal Client Profile — Data Annotation Company

## Primary ICP: ML Engineers at AI Product Companies

**Who they are:**
ML engineers or AI/ML leads at AI-first product companies (10–100 employees) building custom classifiers, intent detection systems, or NLP models. They need high-quality training data — not generic crowd-sourced labels, but carefully annotated data that actually trains a better model.

**Why they hire us:**
- They have raw text data but no annotation workflow
- They tried crowd-sourcing (Mechanical Turk) and got low-quality labels that hurt model performance
- They're using a general-purpose model and want to fine-tune on domain-specific labeled data
- Their team doesn't want to annotate data — that's not what they hired engineers to do

**What they need:**
Binary or multi-class text classification, sentiment analysis, intent detection, or entity extraction. 2,000–50,000 items. JSONL output. They want kappa scores — they know what Cohen's kappa is.

**Budget:** $2,000–$20,000 per project. Repeat buyers — as they iterate on their model, they need more data.

**Decision maker:** ML Engineer, AI Lead, or CTO at small companies. Head of ML or VP Engineering at larger ones. Rarely involves procurement for project sizes in our range.

**ICP signal words:** "fine-tuning," "training data," "labeled data," "annotation," "kappa," "ground truth," "NLP pipeline"

---

## Secondary ICP: Academic Research Groups

**Who they are:**
PhD students, postdocs, or professors running NLP research projects that require labeled datasets. Often affiliated with universities — smaller budgets but well-defined annotation tasks.

**Why they hire us:**
- Need annotation for a research paper with a reproducible quality standard
- Don't have the bandwidth to annotate themselves
- Need kappa scores for the methodology section of their paper

**Budget:** $500–$3,000. Lower budget, but the projects are well-defined and manageable. Good portfolio material.

**Decision maker:** PI (professor) or lead researcher.

---

## Tertiary ICP: Enterprise NLP Teams

**Who they are:**
Enterprise companies (200+ employees) with in-house ML teams that need overflow annotation capacity — either for a one-time large project or a periodic need.

**Why they hire us:**
Their internal annotation capacity is maxed out. They need a trusted external vendor with a published quality standard and a clear audit trail.

**Budget:** $10,000–$100,000. Slower sales cycle, procurement involved. Worth pursuing at Month 6+ when the firm has 5+ projects as proof of quality.

---

## Who We Do Not Serve

- Image/video annotation (out of scope — text only)
- Audio transcription and annotation (different skill set and tooling)
- Projects < 500 items (uneconomical)
- Projects requiring annotation in languages we don't have calibrated reviewers for
- Projects where kappa ≥ 0.75 is not achievable on the task type (some subjective tasks genuinely can't hit 0.75)
