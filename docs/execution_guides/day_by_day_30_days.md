# Day-by-Day: First 30 Days — Data Annotation Company

## Goal

By Day 30: first paid pilot delivered. First payment received. 3+ qualified prospects in conversation.

---

## Week 1: Build the Foundation (Days 1–7)

### Day 1 — Environment Setup
- Install Python 3.11, scikit-learn, pandas, jsonlines, python-dotenv, anthropic SDK
- Set up Label Studio (self-hosted via Docker or Label Studio Cloud free tier)
- Create Claude API account, get API key, confirm access to claude-haiku-4-5 (cheapest for first-pass)
- Create `.env` with ANTHROPIC_API_KEY and LABEL_STUDIO_API_KEY

### Day 2 — Core Pipeline
- Write kappa calculation functions (using `sklearn.metrics.cohen_kappa_score`)
- Write Claude first-pass annotation function (with structured output)
- Write JSONL export function
- Write quality report generator

### Day 3 — Synthetic Test Data
- Generate 200 synthetic text classification items (binary: positive/negative sentiment)
- Manually label 50 as the gold standard
- Run Claude first-pass on all 200
- Calculate Claude accuracy on gold items
- This is your proof-of-concept and first portfolio asset

### Day 4 — Guidelines Template
- Write the annotation guidelines template for binary classification
- Adapt to the synthetic task: clear label definitions, 3 worked examples per label, decision tree
- This becomes the starting point for every new binary classification project

### Day 5 — Contractor Prep
- Post Upwork job: "Text annotation contractor for NLP project — quality focus"
  - Requirements: English proficiency, experience with text annotation, willing to take calibration test
  - Pay: $0.05/item reviewed
- Set up contractor calibration workflow: how you'll send items, receive labels, calculate kappa

### Day 6–7 — Outreach
- Join HuggingFace forums, MLOps Community Slack (if not already a member)
- Build LinkedIn target list: 30 ML engineers, AI leads, research scientists at AI companies
- Post first LinkedIn content: "Cohen's kappa 0.75 — why this number matters for your training data"
- Send 10 LinkedIn connection requests

---

## Week 2: First Conversations (Days 8–14)

### Day 8–10
- Vet first Upwork contractor applicants — send calibration set, calculate kappa
- Continue outreach: 10 LinkedIn messages/day
- Engage on Twitter/HuggingFace with annotation quality discussions

### Day 11
- Post LinkedIn content #2: "How we use Claude for annotation first-pass (and when we don't)"
- First discovery call likely this week — run per discovery_call_script.md

### Days 12–14
- Follow up on any qualified discovery calls with proposals
- Continue contractor calibration — goal: 2 vetted contractors by Day 14

---

## Week 3: First Project (Days 15–21)

### Day 15 (if pilot agreed)
- Agreement signed, $500 payment received
- 20-item sample received from client
- Confirm Claude accuracy on sample — determines QA rate
- Write guidelines for this specific task

### Day 16
- Guidelines delivered to client for approval

### Day 17 — Pilot Annotation
- Load 200–500 pilot items into Label Studio
- Run Claude first-pass
- Assign to vetted contractor for human QA
- Calculate kappa on completed pilot

### Day 18–19
- If kappa ≥ 0.75: generate JSONL, quality report, deliver pilot
- If kappa < 0.75: diagnose, update guidelines, re-annotate

### Day 20 — Pilot Delivery
- Pilot delivered with kappa score, JSONL, quality report
- Ask: "Did the quality meet your bar? Ready to proceed to the full project?"

### Day 21
- Post LinkedIn content #3
- Continue outreach
- Follow up on any outstanding proposals

---

## Week 4: Close or Expand (Days 22–30)

### Days 22–24
- If pilot approved: full project agreement signed
- Full project begins: batch 1 into Label Studio
- Revenue: pilot fee ($500) received; full project invoice sent

### Days 25–27
- Batch 1 annotation in progress
- Continue outreach for project 2

### Day 28–30
- Batch 1 delivered (if 500 items) with kappa ≥ 0.75
- Run improve_loop for the pilot project
- Set Month 2 target: 2 concurrent projects, $3,000+ revenue

---

## Day 30 Checkpoint

- Revenue received: $______
- Projects in flight (value): $______
- Vetted contractors: X (target: ≥ 2)
- Proven task types with kappa track record: X

If no project closed: is the issue outreach volume? ICP targeting? Proposal conversion? Diagnose before adjusting.
