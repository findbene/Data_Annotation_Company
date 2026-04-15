# Contractor Rules — Data Annotation Company

## Contractor Pool

Maintain 3–5 vetted human reviewers at all times before taking large projects. Do not accept a 10,000-item project with only 1 reviewer — a single reviewer leaving mid-project kills delivery.

**Sources:** Upwork (annotation, data labeling), Scale AI Tasker network (if applicable), Mechanical Turk (for volume, not quality — use carefully with heavy QA).

## Vetting Process

Every new contractor goes through calibration before live annotation:

**Step 1: Guidelines review**
- Send annotation guidelines + worked examples
- Give 24 hours to read and ask questions

**Step 2: Calibration set**
- Send 50 items from the gold standard set (without revealing they are gold)
- Contractor annotates all 50

**Step 3: Kappa check**
- Calculate kappa between contractor's labels and gold labels
- Threshold for hire: kappa ≥ 0.75 on calibration set
- Below 0.75: review disagreements with the contractor
  - If systematic misunderstanding: update guidelines and re-calibrate once
  - If random disagreement or low engagement: do not hire

**Step 4: Onboarding**
- Written annotation guidelines delivered
- Per-item rate agreed
- Payment method confirmed
- Communication channel confirmed (email or Slack)

## Payment

- Pay per item, not per hour. Per-item payment aligns incentives: accuracy + throughput.
- Never pay for items that fail QA (kappa < 0.75 on that contractor's batch)
- Pay within 7 days of batch completion and QA acceptance
- Track outstanding payments in the contractor payment log

## Ongoing Quality Monitoring

During live annotation:
- Insert gold items into every 500-item batch (5–10 gold items per batch, randomly placed)
- Monitor contractor accuracy on gold items
- If gold accuracy drops below 80% on 2 consecutive batches: pause, review, recalibrate
- If gold accuracy is fine but kappa with other reviewers drops: the task may have a guidelines gap

## Communication Rules

- Assign annotation work clearly: which items, which label set, which deadline
- Respond to contractor questions within 4 hours (ambiguity in guidelines kills quality)
- Never share client name or confidential project context with contractors beyond what's needed to do the annotation task
- Contractors annotate items — they do not know who the client is or what the model is for

## Contractor Records

Maintain for each contractor:
- Calibration kappa score
- Live project kappa scores (per project)
- Payment history
- Specialties (what task types they perform well on)
- Availability (full-time, part-time, timezone)
