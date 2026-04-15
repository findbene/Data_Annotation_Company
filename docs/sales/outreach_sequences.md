# Outreach Sequences — Data Annotation Company

## Channel Strategy

**Primary:** Twitter/X — ML engineers are active there. Post technical content, engage in ML conversations.
**Secondary:** LinkedIn DM to ML engineers, AI leads, research scientists
**Tertiary:** HuggingFace forums, MLOps Community Slack — where ML practitioners look for vendors
**Content:** Weekly posts on annotation quality, kappa, Claude-assisted annotation

---

## Twitter/X Engagement Strategy

Follow and engage with:
- ML engineers posting about fine-tuning, training data quality, annotation challenges
- AI researchers discussing NLP task design
- Anyone complaining about Mechanical Turk quality

Engage authentically before pitching. When someone tweets about annotation quality problems, reply with a useful insight — not a pitch. The DM comes after trust is established.

**DM template (after engagement):**

> Hey [Name] — saw your tweet about [annotation pain point]. That's something we deal with constantly. We use a Claude first-pass + human QA methodology and measure Cohen's kappa on every delivery (target ≥ 0.75). Happy to share more about how we handle [their specific pain] if it's useful. No pitch — just comparing notes if you're working on this.

---

## LinkedIn Sequence — ML Engineer / AI Lead

### Connection Note

> Hi [Name] — I work on text annotation for ML teams — specifically the Claude first-pass + human QA methodology for hitting kappa ≥ 0.75. Wanted to connect with people doing serious work in the space.

### Message 2 (24–48 hours after connection)

> Hey [Name] — quick question: when you're preparing training data, how do you handle inter-annotator agreement? I'm curious whether most ML teams measure kappa or whether they treat it as a black box.
>
> We use it as our delivery standard and I've found it's a good proxy for downstream model quality — curious what your experience has been.

### Message 3 (5 days later, if no response)

> [Name] — one pattern I see: teams that use crowd-sourcing for annotation often find their model performance plateaus at a level that tracks with their kappa score. High variance labels produce high variance models.
>
> If you're working on a fine-tuning project and want to see how we approach annotation quality, happy to walk through our methodology. We do a 200-item pilot before any large project so you can see the kappa score before committing.

### Message 4 — Soft Close

> [Name] — I'll leave you alone after this. If text annotation becomes a project — classification, NER, intent detection — we do it with a published kappa standard and report the actual scores. JSONL output ready for training.
>
> [email] when the timing is right.

---

## HuggingFace Forum Approach

- Answer questions about annotation quality, inter-annotator agreement, and dataset creation
- Share methodology posts: "How we use Claude for first-pass annotation + human QA to hit kappa ≥ 0.75"
- When someone posts asking for annotation recommendations: reply with methodology overview, offer a pilot conversation

---

## LinkedIn Content (Weekly)

**Week A:** Kappa insight — "What does kappa < 0.75 actually mean for your model? Here's what we see."

**Week B:** Claude accuracy — "We measured Claude first-pass accuracy on 5 different classification tasks. Here's where it excels and where you need more human review."

**Week C:** Guidelines design — "Why your annotation guidelines need worked examples, not just label definitions."

**Week D:** Before/after — "A client's kappa went from 0.61 (their previous vendor) to 0.82 (our pilot). Here's what changed in the guidelines."
