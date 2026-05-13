# Environment Setup Guide

Framework-specific setup, GPU configuration, and reproducibility best practices.

## Python Environment Management

### conda (Recommended for ML)

```bash
# Create environment with specific Python version
conda create -n paper-repro python=3.10 -y
conda activate paper-repro

# Install CUDA toolkit if needed (match your GPU driver)
conda install cudatoolkit=11.8 -c nvidia

# Install PyTorch with CUDA
conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia
```

### venv (Lightweight)

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# Upgrade pip first
pip install --upgrade pip
```

### uv (Fast Modern Alternative)

```bash
# Install uv
pip install uv

# Create and activate
uv venv --python 3.10
source .venv/bin/activate

# Install with uv (much faster than pip)
uv pip install torch torchvision
```

## Framework-Specific Setup

### PyTorch

```bash
# Check CUDA availability
python -c "import torch; print(torch.cuda.is_available()); print(torch.version.cuda)"

# Install specific version
pip install torch==2.1.0 torchvision==0.16.0 --index-url https://download.pytorch.org/whl/cu118

# For CPU-only (faster download)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

**Reproducibility settings:**
```python
import torch
import numpy as np
import random

torch.manual_seed(42)
torch.cuda.manual_seed_all(42)
np.random.seed(42)
random.seed(42)
torch.backends.cudnn.deterministic = True
torch.backends.cudnn.benchmark = False
```

### TensorFlow

```bash
# Install with GPU support
pip install tensorflow[and-cuda]

# Verify GPU
python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
```

**Reproducibility settings:**
```python
import tensorflow as tf
tf.random.set_seed(42)
tf.config.experimental.enable_op_determinism()
```

### JAX

```bash
# Install with CUDA support
pip install jax[cuda11_pip] -f https://storage.googleapis.com/jax-releases/jax_cuda_releases.html

# CPU only
pip install jax jaxlib
```

**Reproducibility settings:**
```python
import jax
key = jax.random.PRNGKey(42)
```

## GPU Configuration

### Check GPU Status

```bash
# NVIDIA GPUs
nvidia-smi

# Detailed info
nvidia-smi --query-gpu=name,memory.total,memory.free --format=csv

# Watch GPU usage during training
watch -n 1 nvidia-smi
```

### Common GPU Issues

| Issue | Solution |
|-------|----------|
| CUDA out of memory | Reduce batch size, use gradient accumulation, use mixed precision |
| CUDA version mismatch | Match PyTorch CUDA version with `nvidia-smi` CUDA version |
| Multiple GPUs, wrong one used | Set `CUDA_VISIBLE_DEVICES=0` |
| Slow training | Check GPU utilization with `nvidia-smi`, should be >80% |

### Mixed Precision Training

```python
# PyTorch (AMP)
from torch.cuda.amp import autocast, GradScaler
scaler = GradScaler()

for batch in dataloader:
    with autocast():
        output = model(batch)
        loss = criterion(output, target)
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()

# TensorFlow
policy = tf.keras.mixed_precision.Policy('mixed_float16')
tf.keras.mixed_precision.set_global_policy(policy)
```

## Dependency Management

### requirements.txt

```bash
# Generate from current environment
pip freeze > requirements.txt

# Install from file
pip install -r requirements.txt
```

### environment.yml (conda)

```yaml
name: paper-repro
channels:
  - pytorch
  - conda-forge
  - defaults
dependencies:
  - python=3.10
  - pytorch=2.1.0
  - torchvision=0.16.0
  - numpy=1.24.0
  - pip:
    - transformers==4.35.0
    - datasets==2.14.0
```

### pyproject.toml (Modern)

```toml
[project]
name = "paper-reproduction"
requires-python = ">=3.10"
dependencies = [
    "torch>=2.0.0",
    "numpy>=1.24.0",
    "transformers>=4.30.0",
]
```

## Docker for Full Reproducibility

```dockerfile
FROM pytorch/pytorch:2.1.0-cuda11.8-cudnn8-runtime

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["python", "src/train.py"]
```

```bash
# Build and run
docker build -t paper-repro .
docker run --gpus all -v ./data:/app/data paper-repro
```

## Dataset Download Helpers

### Hugging Face Datasets

```python
from datasets import load_dataset

# Load a dataset
dataset = load_dataset("imdb")
dataset = load_dataset("imagefolder", data_dir="./data/images")

# Load with specific split
train = load_dataset("imdb", split="train")
```

### Common Dataset Commands

```bash
# ImageNet (requires manual download agreement)
# 1. Download from https://image-net.org/
# 2. Extract to data/imagenet/

# CIFAR-10 (auto-download)
python -c "from torchvision.datasets import CIFAR10; CIFAR10('./data', download=True)"

# COCO
wget http://images.cocodataset.org/zips/train2017.zip -P data/coco/
```

## Troubleshooting

### "No module named X"
```bash
pip install X
# or check if you're in the right environment
which python
```

### "CUDA out of memory"
```bash
# Check what's using GPU memory
nvidia-smi

# Reduce batch size or use gradient accumulation
# Add to config:
# batch_size: 16  # reduced from 32
# gradient_accumulation_steps: 2  # effective batch = 32
```

### "RuntimeError: CUDA error"
```bash
# Reset GPU
sudo nvidia-smi --gpu-reset

# Or just kill processes using GPU
fuser -v /dev/nvidia*
kill -9 <PID>
```

### Slow Training
```bash
# Check GPU utilization (should be >80%)
nvidia-smi

# Common causes:
# 1. DataLoader num_workers=0 (increase to 4-8)
# 2. Small batch size (GPU not saturated)
# 3. CPU bottleneck in preprocessing
# 4. Mixed precision not enabled
```
