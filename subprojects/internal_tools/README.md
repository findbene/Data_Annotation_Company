# Internal Tools — Data Annotation Company

## Purpose

Automation for the annotation pipeline — from batch creation to kappa calculation to JSONL generation. These tools run locally and never expose client data to unauthorized services.

## Tools

### 1. Kappa Calculator (`kappa_calc.py`)

Calculate Cohen's kappa between two annotators (or Claude vs. human).

```bash
python kappa_calc.py \
  --file_1 /projects/proj_001/batches/batch_1_claude.jsonl \
  --file_2 /projects/proj_001/batches/batch_1_reviewer.jsonl \
  --id_field id \
  --label_field label
# Output: Kappa: 0.823 | Status: PASS (≥ 0.75)
```

### 2. Claude First-Pass Runner (`claude_annotate.py`)

Run Claude API annotation on a batch of items.

```bash
python claude_annotate.py \
  --input /projects/proj_001/batches/batch_2_raw.jsonl \
  --guidelines /projects/proj_001/guidelines/v1.2.md \
  --output /projects/proj_001/batches/batch_2_claude.jsonl \
  --model claude-haiku-4-5-20251001
```

### 3. JSONL Merger (`merge_batches.py`)

Merge all batch JSONL files into the final project output.

```bash
python merge_batches.py \
  --project-id proj_001 \
  --output /projects/proj_001/output/proj_001_final.jsonl
# Validates all batches present, no duplicate IDs, all required fields present
```

### 4. Quality Report Generator (`quality_report.py`)

Generate the quality report from kappa scores and label distribution data.

```bash
python quality_report.py \
  --project-id proj_001 \
  --batch batch_2 \
  --kappa 0.823 \
  --output /projects/proj_001/quality/
```

### 5. Gold Item Checker (`check_gold.py`)

Calculate annotator accuracy on gold items in a batch.

```bash
python check_gold.py \
  --batch /projects/proj_001/batches/batch_2_reviewer.jsonl \
  --gold /projects/proj_001/gold/gold_labels.jsonl
# Output: Gold accuracy: 87% (43/50 gold items correct)
```

### 6. Project Initializer (`init_project.py`)

Scaffold a new project directory.

```bash
python init_project.py --project-id proj_002 --task-type classification
# Creates: /projects/proj_002/{raw,batches,output,guidelines,quality,gold}/
```

## Security Rules

- Client data in `/projects/` only — gitignored
- API keys from `.env` only
- No stdout for data — all data I/O through file paths
- Project IDs validated: alphanumeric + underscores only

## Testing

```bash
pytest tests/ -v
# Synthetic data in tests/synthetic_data/
# Test before running on any real project data
```
