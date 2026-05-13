# Paper Analysis Deep Dive

Detailed techniques for parsing academic papers and extracting reproduction-critical information.

## Reading Strategy

### Priority Order

1. **Abstract** — problem, method name, headline result
2. **Experiments section** — datasets, metrics, baselines, hyperparameters
3. **Method section** — architecture, algorithm, loss function
4. **Related Work** — what they improve upon (sets expectations for baselines)
5. **Appendix** — often contains critical implementation details the main text omits

### What Papers Often Hide

Papers frequently omit details that are critical for reproduction:

- **Data preprocessing** — tokenization, normalization, augmentation specifics
- **Initialization** — Xavier, Kaiming, or custom? Often unstated.
- **Learning rate warmup** — many papers use warmup but don't mention it in the main text
- **Gradient clipping** — max norm value, whether it's used at all
- **Random seeds** — performance can vary 1-3% across seeds
- **Hardware-specific behavior** — cuDNN non-determinism, different GPU architectures
- **Pre-training data** — for fine-tuning papers, what was the base model trained on?

## Extracting Architecture Details

For neural network papers, document:

```
Model: [name]
Input: [shape, type]
Layers:
  1. [type] - [params] - [activation]
  2. [type] - [params] - [activation]
  ...
Output: [shape, type]
Total params: [if stated]
```

### Common Architecture Pitfalls

| What the paper says | What it might mean |
|---------------------|-------------------|
| "We use a Transformer" | Which variant? Original Vaswani? Pre-norm or post-norm? |
| "MLP with 2 layers" | Hidden dim? Activation? Dropout between layers? |
| "Attention with 8 heads" | Head dim = hidden/8, or fixed 64? Scaling factor? |
| "Residual connections" | Add? Concatenate? Project then add? |

## Extracting Training Details

Document the complete training recipe:

```yaml
optimizer:
  type: Adam/AdamW/SGD
  lr: [value]
  weight_decay: [value]
  betas: [if Adam, list beta1, beta2]
  eps: [if non-default]

scheduler:
  type: cosine/linear/step/constant
  warmup_steps: [value]
  min_lr: [if cosine]

training:
  epochs: [value]
  batch_size: [value]
  gradient_accumulation: [value]
  gradient_clip: [max_norm or null]
  mixed_precision: [fp16/bf16/no]

regularization:
  dropout: [value]
  weight_decay: [value]
  label_smoothing: [value]
```

## Reading Tables and Figures

### Result Tables

When extracting numbers from tables:
- Note which dataset split the metric is on (train/val/test)
- Check if the metric is averaged over multiple runs (mean ± std)
- Identify which rows are baselines vs. the proposed method
- Note any bold/italic formatting (often indicates best/second-best)

### Figures

Training curves in figures often reveal:
- Whether the model converged (loss plateau?)
- Overfitting (train loss ↓ but val loss ↑)
- Learning rate schedule effects
- Whether the paper cherry-picked the best run

## Handling Missing Information

When a detail is not in the paper:

1. **Check the appendix** — many details are deferred there
2. **Check the code** — if official code exists, the implementation is the ground truth
3. **Check citations** — the method may reference another paper for the detail
4. **Use standard defaults** — for the framework/year, use community-standard defaults
5. **Try multiple values** — if unsure, run ablation on the uncertain parameter

### Standard Defaults by Era

| Era | Common Defaults |
|-----|-----------------|
| Pre-2017 (CNNs) | SGD + momentum (0.9), step LR decay, batch norm, He init |
| 2017-2020 (Transformers) | Adam (β=(0.9, 0.98)), warmup + inverse sqrt decay, pre-norm |
| 2020+ (Large models) | AdamW, cosine LR, bf16, gradient checkpointing, RoPE |

## Cross-Referencing with Code

When official code exists, verify:

1. **Hyperparameters match** — code config vs. paper table
2. **Architecture matches** — count layers, check dimensions
3. **Data loading matches** — preprocessing, augmentation, tokenization
4. **Evaluation matches** — same metric implementation, same test set

Discrepancies between paper and code are common. **Code is ground truth** — if they differ, trust the code and note the discrepancy in the report.
