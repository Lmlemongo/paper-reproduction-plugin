# Paper Reproduction Agent — Claude Code Skill

A Claude Code skill that automates academic paper reproduction end-to-end: from PDF to verified results.

## What It Does

This skill guides Claude through the complete paper reproduction workflow:

1. **Paper Analysis** — Parse PDFs, extract methodology, architecture, hyperparameters
2. **Code Discovery** — Search arXiv, Papers with Code, GitHub, HuggingFace for existing implementations
3. **Environment Setup** — Create isolated environments, install dependencies, download datasets
4. **Implementation** — Build the paper's method following the exact specifications
5. **Experiment Execution** — Run training, monitor for issues, debug failures
6. **Result Validation** — Compare reproduced metrics against reported values, generate reports

## Installation

### Option 1: Use directly (no install needed)

```bash
# Run Claude Code with the plugin directory
claude --plugin-dir /path/to/paper-reproduction-plugin

# Then ask: "Reproduce this paper: https://arxiv.org/abs/2301.00001"
```

### Option 2: Install to your plugins directory

```bash
# Copy to Claude Code plugins directory
cp -r paper-reproduction-plugin ~/.claude/plugins/

# The skill will be auto-discovered on next Claude Code launch
```

### Option 3: Clone from Git (if published)

```bash
git clone https://github.com/YOUR_USERNAME/paper-reproduction-plugin.git
cd paper-reproduction-plugin
claude --plugin-dir .
```

## Usage

Once installed, the skill activates automatically when you ask Claude to reproduce a paper:

```
# By arXiv URL
"Reproduce this paper: https://arxiv.org/abs/2301.00001"

# By paper title
"Implement and reproduce the results from 'Attention Is All You Need'"

# By PDF path
"Reproduce the paper at ./papers/my_paper.pdf"

# By Papers with Code link
"Reproduce the experiments from https://paperswithcode.com/paper/..."

# Partial reproduction
"Reproduce only the ImageNet experiments from this paper"
"Implement the model architecture from this paper"
```

## What You Get

After running the skill, you'll have:

```
your-project/
├── reproduction_plan.md      # Structured plan extracted from paper
├── reproduction_report.md    # Final comparison report
├── requirements.txt          # Exact dependencies
├── src/
│   ├── model.py              # Model architecture
│   ├── data.py               # Data loading
│   ├── train.py              # Training loop
│   └── evaluate.py           # Evaluation
├── configs/
│   └── default.yaml          # All hyperparameters
└── data/                     # Downloaded datasets
```

## Included Scripts

| Script | Purpose |
|--------|---------|
| `scripts/setup_env.sh` | Automated environment creation (conda/venv/uv) |
| `scripts/download_data.py` | Dataset download helper |
| `scripts/compare_results.py` | Result comparison with tolerance checks |

## Skill Structure

```
paper-reproduction-plugin/
├── .claude-plugin/
│   └── plugin.json           # Plugin manifest
├── skills/
│   └── paper-reproduction/
│       ├── SKILL.md           # Main skill definition (~2000 words)
│       ├── references/
│       │   ├── paper-analysis.md      # Paper parsing techniques
│       │   ├── environment-setup.md   # Framework setup guides
│       │   └── result-validation.md   # Statistical testing & reporting
│       └── scripts/
│           ├── setup_env.sh
│           ├── download_data.py
│           └── compare_results.py
└── README.md
```

## Requirements

- Claude Code CLI or IDE extension
- Python 3.10+ (for the scripts)
- Internet access (for paper fetching and code discovery)

## License

MIT
