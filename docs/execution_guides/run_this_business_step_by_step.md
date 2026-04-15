# Run This Business Step by Step
# Data Annotation Company

---

## Why This Is a Tier B Business

Data annotation requires three things before it's viable: a reliable quality assurance process, contractor relationships (you cannot review 10,000 items alone), and ML customer relationships (annotation clients tend to come from ML communities, not cold email lists). Build these while running your Tier A agency.

The good news: this business pairs naturally with AI product development. If you're building MVPs with AI features, you're already inside the ML community. Annotation clients come from the same network.

---

## Step 1: Understand Inter-Annotator Agreement

Before selling annotation services, understand the quality metric that defines the industry:

**Cohen's Kappa** measures how well two annotators agree beyond chance. Values:
- < 0.20: Slight agreement — essentially random
- 0.21–0.40: Fair agreement
- 0.41–0.60: Moderate agreement
- 0.61–0.80: Substantial agreement
- 0.81–1.00: Almost perfect agreement

**Target:** ≥ 0.75 for production datasets. This is industry standard for ML training data quality.

**Python implementation:**
```python
from sklearn.metrics import cohen_kappa_score
kappa = cohen_kappa_score(annotator_1_labels, annotator_2_labels)
```

Practice calculating kappa on synthetic datasets before your first client project.

---

## Step 2: Build a Pilot Annotation Project for Portfolio

Create a 200-item annotation project to demonstrate your quality workflow:

1. Find a public dataset (IMDB reviews, Amazon reviews, Yelp reviews)
2. Define a simple taxonomy (positive / negative / neutral sentiment)
3. Write annotation guidelines (3–4 pages of rules, examples of edge cases)
4. Annotate 200 items using Claude as first-pass annotator
5. Annotate the same 200 items yourself as human reviewer
6. Calculate kappa between Claude and human
7. Identify disagreements — write a brief analysis of why they occurred
8. Document: annotation prompt used, guidelines, kappa achieved, disagreement analysis

This is your portfolio. Publish it publicly as a demonstration of your methodology.

---

## Step 3: Build Your Annotation Infrastructure

**Tools:**

- **Label Studio** (open source) — annotation UI for managing annotation projects
  - Self-hosted: free
  - Can import/export JSONL, CSV, JSON
  - Supports text classification, NER, and many other task types
  - Allows multiple annotators on the same project (IAA calculation built in)

- **Python scripts:**
  - Claude API wrapper for first-pass annotation
  - JSONL export formatter
  - Cohen's kappa calculator
  - QA report generator (statistics → Markdown report)

- **Contractor management:**
  - Upwork for finding part-time human reviewers
  - Set up clear per-item payment (not hourly) — this aligns incentives with throughput
  - Onboard contractors with annotation guidelines + a calibration set (50 items where you provide the correct labels)

---

## Step 4: Define Your Service Tiers

**Annotation Pilot ($500–$1,000):**
- 500–1,000 items
- Includes: annotation + human QA + IAA report + guidelines refinement
- Goal: demonstrate quality before client commits to full project
- Turnaround: 5–7 business days
- If kappa < 0.75: investigate disagreements, refine guidelines, re-annotate sample. Do not charge for re-work.

**Full Annotation Project ($2,000–$20,000):**
- Based on pilot results and full item count
- Per-item pricing: $0.10–$1.00/item (depends on task complexity)
- Tiered complexity:
  - Simple (binary classification, short text): $0.10–$0.25/item
  - Moderate (multiclass, longer text): $0.25–$0.50/item
  - Complex (NER, multi-attribute, long documents): $0.50–$1.00/item
- JSONL delivery + full QA report

**Annotation Guidelines Consulting ($500–$1,500):**
- For clients who want to run their own annotation but need professional guidelines
- Deliverable: taxonomy + annotation guidelines + calibration set + IAA tracking template
- Standalone service or prerequisite to annotation project

---

## Step 5: Find Your First Clients

**Where to find ML teams:**

- **Twitter/X + LinkedIn:** Search "training data," "dataset annotation," "fine-tuning," "RLHF"
- **Hugging Face community:** Datasets forum — teams asking about annotation
- **Papers With Code:** ML teams actively publishing are often the ones with annotation needs
- **AI/ML Slack communities:** MLOps Community, Weights & Biases Discord
- **Indie Hackers:** AI product builders who mention building classifiers or fine-tuning

**Cold outreach angle:**

> "Hey [Name] — saw you're building [product] with a custom model. Getting clean labeled data is usually the bottleneck. I run a small annotation operation that uses Claude for first-pass labeling + human QA, targeting ≥ 0.75 kappa. Happy to do a 500-item pilot so you can see the quality before committing to a full run. Interested?"

---

## Step 6: Run the Discovery Call

**Questions to ask:**
1. "What's the annotation task? Classification, NER, something else?"
2. "How many items do you need annotated?"
3. "Do you have a taxonomy already, or do you need help defining the labels?"
4. "Do you have annotation guidelines, or do you need those written?"
5. "What quality threshold do you need — do you have a minimum accuracy or IAA requirement?"
6. "How will you be using this data? Training a model, evaluation, both?"
7. "What's your timeline?"
8. "What format does your ML pipeline expect for delivery?"
9. "Does this data contain any PII or sensitive information?" (Determines DPA requirement)

**Before pricing:** Request a sample of 20–50 items from their dataset. You cannot confirm pricing without understanding the annotation complexity.

---

## Step 7: Run the Pilot

Every new client gets a pilot:

1. Client sends 500–1,000 items (or a representative sample)
2. DPA signed if data contains PII
3. Taxonomy and guidelines confirmed in writing by client
4. Run Claude annotation on all items
5. Human reviewer (you or contractor) reviews 100% of Claude annotations for pilot
6. Calculate kappa between Claude and human
7. Identify disagreement categories — update guidelines
8. If kappa ≥ 0.75: proceed to full project
9. If kappa < 0.75: investigate root cause, refine guidelines, re-annotate
10. Deliver: annotated items + IAA report + proposed full project scope

---

## Step 8: Full Project Delivery

1. Scale annotation using Label Studio
2. Claude first-pass on all items
3. Human QA on 20% random sample (minimum) — more for first project
4. Disagreements → third reviewer
5. Weekly progress updates to client (% complete, kappa tracking)
6. Final JSONL delivery + QA report
7. Client review period: 5 business days
8. Any items they dispute: investigate and resolve
9. Final delivery confirmed

---

## Mistakes to Avoid

**Annotating without a locked taxonomy.** If the label schema changes mid-project, all prior annotations must be reviewed. Lock taxonomy before starting.

**Skipping the pilot.** Every project that skips the pilot hits quality issues in the full run. The pilot saves expensive re-work.

**Underestimating task complexity.** NER on 10,000 medical records is not the same as sentiment on 10,000 product reviews. Price accordingly.

**No DPA for sensitive data.** Medical text, financial text, or any personally identifiable content requires a DPA and often additional security measures.

**Accepting ambiguous taxonomy.** If you cannot clearly assign a label to every item before you start, the taxonomy needs refinement. Annotation on an ambiguous taxonomy produces low-quality data that clients will reject.
