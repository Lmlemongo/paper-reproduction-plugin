# Result Validation Guide

Statistical testing, common discrepancy sources, and reporting standards.

## Comparing Results

### Tolerance Thresholds

| Metric Type | PASS | WARN | FAIL |
|-------------|------|------|------|
| Accuracy / F1 (percentage) | ±1% | 1-3% | >3% |
| Loss (scalar) | ±5% | 5-15% | >15% |
| BLEU / ROUGE | ±1.0 | 1.0-3.0 | >3.0 |
| mAP / IoU | ±1% | 1-3% | >3% |
| Perplexity | ±5% | 5-20% | >20% |

These are guidelines. Some papers have tighter margins (e.g., SOTA claims where 0.1% matters).

### Multiple Run Statistics

Always run at least 3 seeds and report:

```python
import numpy as np

results = [94.8, 95.1, 94.6, 95.0, 94.9]  # 5 runs
mean = np.mean(results)
std = np.std(results)
print(f"{mean:.2f} ± {std:.2f}")
# Output: 94.88 ± 0.19
```

Report format: `mean ± std` (not just the best run).

### Statistical Significance

For rigorous comparison, use paired tests:

```python
from scipy import stats

# Your results vs paper's results (if multiple seeds reported)
your_results = [94.8, 95.1, 94.6, 95.0, 94.9]
paper_results = [95.2, 95.0, 95.3, 95.1, 95.2]

# Paired t-test
t_stat, p_value = stats.ttest_rel(your_results, paper_results)
print(f"p-value: {p_value:.4f}")
# p > 0.05 → no significant difference (good)
# p < 0.05 → significant difference (investigate)
```

## Common Sources of Discrepancy

### Hardware Differences

| Factor | Impact | Mitigation |
|--------|--------|------------|
| GPU architecture (V100 vs A100) | 0.1-0.5% | Use same GPU type if possible |
| cuDNN version | 0.01-0.1% | Pin cuDNN version |
| Floating point non-determinism | 0.01-0.1% | Set deterministic mode |
| CPU vs GPU | Varies | Always use GPU for ML |

### Software Differences

| Factor | Impact | Mitigation |
|--------|--------|------------|
| Framework version (PyTorch 1.x vs 2.x) | 0.1-1% | Pin exact versions |
| Random seed implementation | 0.1-1% | Use same seed strategy |
| Default parameter changes | 0-5% | Check changelog for defaults |
| Numerical precision (fp32 vs bf16) | 0.1-1% | Match paper's precision |

### Data Differences

| Factor | Impact | Mitigation |
|--------|--------|------------|
| Data split (different random split) | 0.5-3% | Use paper's split if provided |
| Preprocessing order | 0.1-1% | Match exact preprocessing |
| Data augmentation randomness | 0.1-0.5% | Fix augmentation seed |
| Missing data / different version | 0-10% | Verify data checksums |

### Training Differences

| Factor | Impact | Mitigation |
|--------|--------|------------|
| Learning rate schedule | 0.5-3% | Match exactly |
| Batch size (effective) | 0.1-1% | Account for gradient accumulation |
| Training duration | 0-2% | Train to same epochs |
| Gradient clipping | 0.1-1% | Match clip value |
| Weight decay | 0.1-1% | Match exactly |

## Debugging Result Mismatches

### Systematic Approach

1. **Verify data** — check shapes, ranges, distributions match paper's description
2. **Verify model** — count parameters, check layer shapes, compare with official code
3. **Verify training** — plot loss curves, compare with paper's Figure X
4. **Verify evaluation** — ensure same metric implementation, same test set
5. **Verify hyperparameters** — create a diff between your config and paper's table

### Loss Curve Analysis

```
Good reproduction:
Paper:    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ (smooth descent)
Yours:    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ (similar shape, maybe slightly different final value)

Possible issues:
- Your loss higher: LR too low, bug in loss computation, different data
- Your loss diverges: LR too high, gradient explosion, bug in backward pass
- Your loss plateaus early: LR schedule wrong, model capacity issue
- Your loss oscillates: LR too high, batch size too small
```

### Quick Sanity Checks

```python
# 1. Check model parameter count
total_params = sum(p.numel() for p in model.parameters())
print(f"Total parameters: {total_params:,}")
# Compare with paper's reported number

# 2. Check gradient flow
for name, param in model.named_parameters():
    if param.grad is not None:
        print(f"{name}: grad norm = {param.grad.norm().item():.6f}")
    else:
        print(f"{name}: NO GRADIENT")

# 3. Check data distribution
batch = next(iter(dataloader))
print(f"Input shape: {batch[0].shape}")
print(f"Input range: [{batch[0].min():.3f}, {batch[0].max():.3f}]")
print(f"Label distribution: {torch.bincount(batch[1])}")

# 4. Overfit on small subset
# If model can't overfit 100 samples, there's a bug
small_loader = DataLoader(Subset(dataset, range(100)), batch_size=100)
for epoch in range(100):
    loss = train_one_epoch(model, small_loader, optimizer)
print(f"Final loss on 100 samples: {loss:.4f}")
# Should be very close to 0
```

## Reporting Standards

### What to Include in Report

**Required:**
- Exact versions of all frameworks and libraries
- Hardware used (GPU model, count, RAM)
- Random seeds used
- Number of runs and statistics (mean ± std)
- Comparison table with paper's reported numbers
- Any deviations from paper's stated methodology

**Recommended:**
- Training curves (loss, metrics over epochs)
- Wall-clock training time
- GPU memory usage
- Any issues encountered and how resolved
- Code repository link (if making public)

### Report Template

```markdown
# Reproduction Report

## Environment
- OS: Ubuntu 22.04
- GPU: 1x NVIDIA A100 80GB
- Python: 3.10.12
- PyTorch: 2.1.0+cu118
- CUDA: 11.8
- cuDNN: 8.7.0

## Results

### Main Results (Table 1 from paper)

| Method | CIFAR-10 | CIFAR-100 | ImageNet |
|--------|----------|-----------|----------|
| Paper | 95.2% | 78.3% | 76.1% |
| Ours (mean ± std) | 94.9 ± 0.2% | 77.8 ± 0.4% | 75.6 ± 0.3% |
| Delta | -0.3% | -0.5% | -0.5% |
| Status | PASS | PASS | WARN |

### Training Details
- Seeds: [42, 123, 456, 789, 1024]
- Training time: 12.5 hours
- Peak GPU memory: 24.3 GB

## Deviations from Paper
- Used AdamW instead of Adam (paper was ambiguous, code used AdamW)
- Applied gradient clipping at 1.0 (not mentioned in paper, but in code)

## Issues Encountered
- NaN loss at LR=0.01 with default initialization → fixed by reducing to 0.001
- OOM with batch_size=128 → reduced to 64 with gradient_accumulation_steps=2

## Conclusion
Successful reproduction within tolerance. Minor differences likely due to
hardware (V100 vs A100) and floating-point non-determinism.
```
