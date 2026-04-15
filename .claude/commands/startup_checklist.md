# Startup Checklist — Data Annotation Company

## Daily Startup (5 minutes)

```
[ ] Read working_memory.md — active projects, contractor assignments, kappa status
[ ] Check email — any client messages, any contractor questions?
[ ] Check Label Studio — any batch in progress? Any annotator queue backed up?
[ ] Review deadlines — anything due in < 3 business days?
[ ] Check contractor availability — any contractor flagged unavailability?
[ ] Today's 3 priorities
```

## New Project Startup

```
[ ] Signed agreement received — project scope, timeline, price, format
[ ] Client data received — filed in /projects/{project_id}/raw/
[ ] Annotation guidelines drafted — will be sent to client for approval before annotation begins
[ ] Gold standard set created (50–100 items with known labels)
    → Use synthetic data or client-approved sample (never the main project data)
[ ] Label Studio project created — task type configured, label set configured
[ ] Pilot scope agreed — first 200–500 items, delivered before full project approval
[ ] Contractors assigned — are the right contractors available for this task type?
    → If new task type: calibrate all contractors before assigning live items
[ ] Timeline set in calendar with 3-day early-warning reminder
```

## Pre-Annotation Checklist

Before any annotation begins:

```
[ ] Annotation guidelines finalized and client-approved
[ ] Gold standard set ready
[ ] Claude first-pass prompt written and tested on 20 sample items
[ ] Claude accuracy on samples assessed — determines human QA rate
[ ] Contractors calibrated on this task type (kappa ≥ 0.75 on calibration set)
[ ] Label Studio batch configured
[ ] Kappa threshold confirmed: ≥ 0.75 required for delivery
```

## Pre-Delivery Checklist

Before delivering any batch:

```
[ ] Kappa calculated for this batch: _____ (must be ≥ 0.75)
[ ] JSONL output generated and spot-checked (5 random items read manually)
[ ] Label distribution report generated
[ ] Quality report written
[ ] All required fields present in JSONL (id, text, label, annotator, reviewed_by, review_status)
[ ] Delivered via agreed channel (not email attachment if PII is present)
[ ] Client notified: batch delivered, kappa score, label distribution, next batch ETA
```
