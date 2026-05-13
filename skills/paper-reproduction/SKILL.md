---
name: paper-reproduction
description: >
  This skill should be used when the user asks to "reproduce a paper", "replicate this paper",
  "implement this paper", "run experiments from this paper", "verify paper results",
  "reproduce paper code", "implement paper method", or provides an arXiv URL, paper PDF path,
  or Papers with Code link and wants to reproduce the results. Covers the full lifecycle:
  paper analysis, code discovery, environment setup, implementation, experiment execution,
  debugging, and result validation.
version: 1.0.0
---

# Paper Reproduction Agent

Automated end-to-end reproduction of academic papers: from PDF to verified results.

## Workflow Overview

```
Paper Input → Analysis → Code Discovery → Environment → Implementation → Experiments → Validation → Report
```

Each phase has specific tools, deliverables, and failure modes. Follow phases sequentially; skip only when a phase's output already exists.

---

## Phase 1: Paper Acquisition & Analysis

### 1.1 Acquire the Paper

Handle all input formats:

| Input | Action |
|-------|--------|
| arXiv URL (e.g. `arxiv.org/abs/2301.xxxxx`) | Use WebFetch to get abstract + metadata. Download PDF via `arxiv.org/pdf/2301.xxxxx` |
| PDF file path | Use Read tool to read the PDF directly |
| Papers with Code URL | Use WebFetch to get paper + linked code repos |
| Paper title | Use WebSearch to find the arXiv/PWC page first |
| DOI | Resolve via `doi.org` redirect, then fetch |

### 1.2 Extract Key Information

From the paper, extract and document:

**Methodology:**
- Problem formulation and objective function
- Model architecture (layers, dimensions, activation functions)
- Algorithm / training procedure (optimizer, learning rate schedule, batch size)
- Loss function and any regularization

**Experimental Setup:**
- Datasets used (name, size, split ratios, preprocessing)
- Baselines compared against
- Evaluation metrics (accuracy, F1, BLEU, etc.)
- Hardware requirements mentioned (GPU type, memory)
- Hyperparameters (all reported values)

**Expected Results:**
- Main result table values
- Ablation study results
- Any figures showing training curves

**Code & Resources:**
- Official code repository link (check paper, arXiv page, PWC)
- Community implementations
- Pre-trained model checkpoints
- Dataset download links

### 1.3 Create Reproduction Plan

Generate a structured plan file `reproduction_plan.md` in the working directory:

```markdown
# Reproduction Plan: [Paper Title]

## Paper Info
- arXiv: [ID]
- Authors: [list]
- Year: [year]

## Method Summary
[2-3 sentence description]

## Components to Implement
1. [Component 1] - [brief description]
2. [Component 2] - [brief description]
...

## Datasets
- [Dataset 1]: [source, size, preprocessing needed]

## Hyperparameters
| Param | Value |
|-------|-------|
| Learning rate | X |
| Batch size | X |
| Epochs | X |
...

## Expected Results
| Metric | Paper Value | Tolerance |
|--------|-------------|-----------|
| Accuracy | 95.2% | ±1% |

## Timeline
- [ ] Environment setup
- [ ] Data preparation
- [ ] Core implementation
- [ ] Training run
- [ ] Result validation
```

---

## Phase 2: Code Discovery & Decision

### 2.1 Search for Existing Implementations

Search in this priority order:

1. **Official code** — check paper, arXiv page, PWC for author-provided repo
2. **Papers with Code** — search `paperswithcode.com` for the paper, check "Code" tab
3. **GitHub search** — search for paper title, method name, or model name
4. **Hugging Face** — check for pre-trained models or datasets on `huggingface.co`

Use WebSearch and WebFetch for discovery. For each found implementation, assess:
- Stars/recency (actively maintained?)
- Completeness (does it cover the experiments to reproduce?)
- Language/framework match (Python/PyTorch preferred)

### 2.2 Decision Matrix

| Scenario | Action |
|----------|--------|
| Official repo exists, complete, runnable | Clone and run directly (Phase 2b) |
| Official repo exists but incomplete | Use as reference, implement missing parts |
| Good community implementation | Fork and adapt |
| No implementation found | Full implementation from scratch (Phase 3+) |

### 2b. Clone & Run Existing Code

When using existing code:

1. Clone the repository
2. Read the README for setup instructions
3. Check for `requirements.txt`, `environment.yml`, `setup.py`, `pyproject.toml`
4. Follow the paper's or repo's instructions to reproduce
5. If instructions fail, fall back to Phase 3 (environment setup) and debug

---

## Phase 3: Environment Setup

### 3.1 Create Isolated Environment

```bash
# Option A: conda (preferred for ML projects)
conda create -n paper-repro python=3.10 -y
conda activate paper-repro

# Option B: venv
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows
```

### 3.2 Install Dependencies

Determine dependencies from:
1. Paper's stated framework (PyTorch, TensorFlow, JAX)
2. Existing repo's `requirements.txt` / `environment.yml`
3. Inferred from methodology (e.g., "uses transformer" → `transformers`, `torch`)

```bash
# Install from file if available
pip install -r requirements.txt

# Or install core ML stack
pip install torch torchvision  # PyTorch
pip install tensorflow         # TensorFlow
pip install jax jaxlib         # JAX
```

### 3.3 Acquire Datasets

For each dataset in the reproduction plan:

1. Check if the paper provides a download link or script
2. Search for the dataset on Hugging Face Datasets (`huggingface.co/datasets`)
3. Use the dataset's official website
4. Verify downloaded data (checksums if available)

```bash
# Common dataset tools
pip install datasets  # Hugging Face datasets library
```

Store datasets in a `data/` directory. Document the source and any preprocessing applied.

---

## Phase 4: Implementation

### 4.1 Project Structure

Create a clean project layout:

```
paper-reproduction/
├── reproduction_plan.md
├── requirements.txt
├── configs/
│   └── default.yaml          # All hyperparameters
├── data/
│   └── .gitkeep
├── src/
│   ├── __init__.py
│   ├── model.py              # Model architecture
│   ├── data.py               # Dataset & dataloader
│   ├── train.py              # Training loop
│   ├── evaluate.py           # Evaluation metrics
│   └── utils.py              # Helper functions
├── scripts/
│   ├── download_data.sh      # Data download
│   ├── train.sh              # Training launcher
│   └── evaluate.sh           # Evaluation launcher
├── outputs/
│   └── .gitkeep
└── README.md
```

### 4.2 Implementation Order

Implement in this order (each step is testable before moving on):

1. **Data pipeline** — verify by loading a batch and printing shapes
2. **Model architecture** — verify by forward pass with dummy data
3. **Training loop** — verify by running 1-2 batches (loss should decrease)
4. **Evaluation** — verify by computing metrics on a small subset
5. **Full training** — run with paper's hyperparameters

### 4.3 Implementation Guidelines

- **Follow the paper exactly** for architecture and hyperparameters. Do not improvise.
- **Use the paper's notation** in variable names where practical (e.g., `lambda_reg` for λ)
- **Add shape assertions** after each layer to catch dimension mismatches early
- **Log everything** — use Python `logging` module, log loss per step, metrics per epoch
- **Save checkpoints** — every N epochs, save model state dict
- **Set random seeds** — for reproducibility: `torch.manual_seed(42)`, `numpy.random.seed(42)`, etc.

---

## Phase 5: Experiment Execution & Debugging

### 5.1 Run Training

```bash
python src/train.py --config configs/default.yaml
```

Monitor for common failure modes:

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| NaN loss | Learning rate too high, numerical instability | Reduce LR, add gradient clipping, check for log(0) |
| Loss not decreasing | Bug in forward pass, wrong loss function | Verify shapes, check loss computation |
| OOM error | Batch size too large, model too big | Reduce batch size, use gradient accumulation |
| Dimension mismatch | Architecture bug | Add shape prints at each layer |
| Import error | Missing dependency | Install from error message |

### 5.2 Iterative Debugging

When an error occurs:

1. Read the full error traceback
2. Identify the root cause (not just the symptom)
3. Fix the minimal code needed
4. Re-run and verify the fix
5. If the same error persists after 3 attempts, re-read the paper section for that component

### 5.3 Training Monitoring

Track and log:
- Training loss per step
- Validation loss per epoch
- Learning rate schedule
- Gradient norms (for detecting exploding gradients)
- GPU memory usage

---

## Phase 6: Result Validation

### 6.1 Compare Against Paper

Run evaluation on the same test set as the paper. Compare:

| Metric | Paper | Reproduced | Delta | Status |
|--------|-------|------------|-------|--------|
| Accuracy | 95.2% | 94.8% | -0.4% | PASS |
| F1 | 93.1% | 91.5% | -1.6% | WARN |

**Tolerance thresholds:**
- Within 1%: PASS — acceptable variance
- 1-3%: WARN — investigate but likely OK (hardware, seeds, minor implementation differences)
- >3%: FAIL — likely a bug, re-check implementation

### 6.2 Generate Reproduction Report

Create `reproduction_report.md`:

```markdown
# Reproduction Report: [Paper Title]

## Summary
- Paper: [title, arXiv link]
- Reproduction date: [date]
- Hardware: [GPU type, RAM]
- Time: [total training time]

## Results
[Comparison table from 6.1]

## Observations
- [Any discrepancies and likely causes]
- [Implementation choices not specified in paper]
- [Harder/easier than expected]

## Issues Encountered
- [Issue 1]: [How resolved]
- [Issue 2]: [How resolved]

## Conclusion
[Overall assessment: full reproduction / partial / failed]
```

---

## Error Recovery Protocol

When stuck at any phase:

1. **Re-read the relevant paper section** — often the detail is there but was missed
2. **Search for clarifications** — use WebSearch for blog posts, tweets, or discussions about the paper
3. **Check GitHub issues** — if using an existing repo, check issues for similar problems
4. **Ask the user** — if a detail is truly ambiguous, ask rather than guess
5. **Document the issue** — add to the reproduction report even if unresolved

---

## Key Principles

1. **Reproduce, don't reimagine** — follow the paper's choices, not your preferences
2. **Verify each component independently** — don't write everything then test
3. **Log extensively** — future-you will thank present-you
4. **Set random seeds everywhere** — reproducibility requires determinism
5. **Report honestly** — if results don't match, say so with analysis

---

## Additional Resources

### Reference Files

For detailed guidance on specific phases, consult:
- **`references/paper-analysis.md`** — detailed techniques for parsing papers, extracting methodology, identifying hidden assumptions
- **`references/environment-setup.md`** — framework-specific setup (PyTorch, TensorFlow, JAX), GPU configuration, Docker containers
- **`references/result-validation.md`** — statistical significance testing, common sources of discrepancy, reporting standards

### Scripts

Utility scripts in `scripts/`:
- **`scripts/setup_env.sh`** — automated environment creation (conda/venv + deps)
- **`scripts/download_data.py`** — dataset download and preprocessing helper
- **`scripts/compare_results.py`** — automated result comparison with tolerance checks
