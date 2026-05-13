# 自动论文复现 Agent — 完整设计与实现文档

> 本文档详细记录了从零开始设计、实现一个 Claude Code Skill（自动论文复现 Agent）的完整过程，包括需求分析、架构探索、技术选型、详细设计和实现细节。

---

## 目录

1. [项目背景与动机](#1-项目背景与动机)
2. [Claude Code Skills 架构深度分析](#2-claude-code-skills-架构深度分析)
3. [论文复现领域调研](#3-论文复现领域调研)
4. [整体架构设计](#4-整体架构设计)
5. [Skill 文件详解](#5-skill-文件详解)
6. [Reference 文件详解](#6-reference-文件详解)
7. [Scripts 脚本详解](#7-scripts-脚本详解)
8. [插件清单与元数据](#8-插件清单与元数据)
9. [使用指南](#9-使用指南)
10. [扩展与定制](#10-扩展与定制)
11. [设计决策与权衡](#11-设计决策与权衡)
12. [参考资源](#12-参考资源)

---

## 1. 项目背景与动机

### 1.1 问题陈述

学术论文复现是科研工作中的核心环节，但面临诸多挑战：

- **信息缺失**：论文经常省略关键实现细节（初始化方式、学习率预热、梯度裁剪值等）
- **环境复杂**：不同框架版本、GPU 架构、CUDA 版本之间存在微妙差异
- **耗时耗力**：一篇论文的完整复现通常需要数天到数周
- **难以验证**：复现结果与原文对比缺乏标准化流程

### 1.2 目标

利用 Claude Code 的 Skill 机制，构建一个**自动论文复现 Agent**，实现：

1. 从论文 PDF/URL 自动提取方法论和实验配置
2. 自动搜索已有实现（GitHub、Papers with Code、HuggingFace）
3. 自动搭建实验环境
4. 按照论文规格实现代码
5. 运行实验并自动调试
6. 对比复现结果与论文报告值，生成标准化报告

### 1.3 设计原则

| 原则 | 说明 |
|------|------|
| **可移植性** | 不绑定特定计算机，可在任何安装 Claude Code 的机器上使用 |
| **渐进式** | 按阶段执行，每阶段可独立验证 |
| **诚实报告** | 结果不符时如实报告，而非强行匹配 |
| **遵循论文** | 严格按照论文描述实现，不擅自改进 |

---

## 2. Claude Code Skills 架构深度分析

### 2.1 什么是 Skill

Skill 是 Claude Code 的一种**模型调用能力**（model-invoked capability）。与 Command（用户通过 `/command` 调用）和 Agent（Claude 主动生成）不同，Skill 提供的是**上下文指导**——当 Claude 判断某个 Skill 与当前任务相关时，自动加载并遵循其指引。

### 2.2 三级渐进式加载（Progressive Disclosure）

这是 Skill 系统最核心的设计理念，用于高效管理上下文窗口：

```
Level 1: 元数据（name + description）     → 始终在上下文中（~100 词）
Level 2: SKILL.md 正文                     → Skill 触发时加载（目标 <5000 词，理想 1500-2000 词）
Level 3: 捆绑资源（references/、scripts/）  → Claude 按需加载（无限制）
```

**设计意义**：
- Level 1 仅包含触发条件描述，Claude 用它判断是否需要激活此 Skill
- Level 2 包含核心工作流程，激活后立即可用
- Level 3 包含详细参考文档和工具脚本，仅在需要时加载，避免浪费上下文窗口

### 2.3 插件目录结构

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # 必需 — 插件清单
├── commands/                # 可选 — 用户调用的斜杠命令
├── agents/                  # 可选 — 子代理定义
├── skills/                  # 可选 — Skill 定义
│   └── my-skill/
│       ├── SKILL.md         # 必需 — Skill 主定义
│       ├── references/      # 可选 — 详细参考文档
│       ├── examples/        # 可选 — 工作示例
│       ├── scripts/         # 可选 — 可执行工具
│       └── assets/          # 可选 — 模板、图片等
├── hooks/                   # 可选 — 事件处理器
└── .mcp.json                # 可选 — MCP 服务器定义
```

### 2.4 自动发现机制

Claude Code 通过以下方式自动发现 Skill：

1. 扫描插件的 `skills/` 目录
2. 查找包含 `SKILL.md` 文件的子目录
3. 加载元数据（name + description）到始终上下文
4. 当 Skill 触发时加载 SKILL.md 正文
5. 当 Claude 判断需要时加载 references/examples/scripts

**无需注册或清单条目**——只需正确放置文件即可。

### 2.5 SKILL.md 格式规范

#### YAML Frontmatter（必需）

```yaml
---
name: skill-name                    # 必需 — Skill 标识符
description: >                      # 必需 — 触发条件描述
  This skill should be used when the user asks to "phrase 1",
  "phrase 2", "phrase 3"...
version: 1.0.0                      # 可选 — 语义化版本号
license: MIT                        # 可选 — 许可证
argument-hint: <arg> [opt]          # 可选 — 用户调用时的参数提示
allowed-tools: [Read, Glob, Bash]   # 可选 — 预授权工具列表
---
```

#### 关键写作规范

| 规范 | 正确示例 | 错误示例 |
|------|---------|---------|
| description 使用第三人称 | `This skill should be used when...` | `Use this skill when...` |
| 正文使用祈使句 | `Parse the paper PDF.` | `You should parse the paper PDF.` |
| 包含具体触发短语 | `"reproduce a paper", "replicate this paper"` | `Works with papers` |
| 保持精简 | 1500-2000 词 | 8000+ 词全部塞入 |

---

## 3. 论文复现领域调研

### 3.1 标准复现流程

基于 PaperCoder、MLAgentBench、AI Scientist（Sakana AI）、MLR-Copilot 等项目的经验，论文复现通常分为五个阶段：

```
Phase 1: 论文分析与规划
  ├── 解析 PDF：提取问题定义、方法论、模型架构、数据集、超参数
  ├── 识别代码仓库：从论文、arXiv、Papers with Code 查找
  └── 分解方法论：拆分为可独立实现的组件

Phase 2: 环境搭建
  ├── 识别依赖：Python 版本、ML 框架、特定库
  ├── 创建隔离环境：conda/venv/Docker
  └── 获取数据集：下载、预处理、校验

Phase 3: 代码实现
  ├── 数据加载/预处理管道
  ├── 模型架构
  ├── 训练循环（含论文超参数）
  └── 评估/指标代码

Phase 4: 实验执行与调试
  ├── 运行实验（匹配论文实验设置）
  ├── 监控异常：NaN loss、OOM、梯度爆炸
  └── 迭代调试：读错误 → 诊断 → 修复 → 重跑

Phase 5: 结果验证与报告
  ├── 对比复现指标与论文报告值
  ├── 分析差异原因（随机种子、硬件、未文档化细节）
  └── 生成复现报告
```

### 3.2 常用工具生态

| 工具/平台 | 用途 |
|-----------|------|
| **arXiv** | 论文 PDF 和摘要源；有 API 可编程访问 |
| **Papers with Code** | 将论文与代码实现和基准结果关联；有 API |
| **GitHub** | 官方和社区代码实现托管 |
| **Semantic Scholar** | 学术搜索，含引用图和论文元数据 API |
| **Hugging Face Hub** | 预训练模型和数据集 |
| **Weights & Biases** | 实验跟踪和结果日志 |
| **Docker** | 可复现的环境隔离 |

### 3.3 现有开源项目参考

| 项目 | 特点 |
|------|------|
| **PaperCoder** (ML-GSAI) | 多代理系统，三阶段生成代码：规划 → 代码生成 → 仓库结构化 |
| **MLAgentBench** (arXiv: 2310.01502) | 评估 LLM 代理在 ML 论文复现任务上的基准 |
| **AI Scientist** (SakanaAI) | 端到端自动化科学发现，含复现、实验和论文撰写（~$15/篇） |
| **MLR-Copilot** | 自主 ML 研究代理，读论文并产出实现 |

---

## 4. 整体架构设计

### 4.1 设计决策

在设计过程中，我们做出了以下关键决策：

**决策 1：作为独立插件而非内嵌命令**

选择理由：
- 可移植性：用户可以将整个目录复制到任何机器
- 可维护性：独立版本控制，不影响其他插件
- 可分发性：可通过 Git 仓库分享

**决策 2：单一 Skill 而非多个子 Skill**

选择理由：
- 论文复现是一个连贯的工作流，拆分为多个 Skill 会打断流程
- 单一 SKILL.md 通过内部阶段划分保持清晰
- 详细内容通过 references/ 渐进加载，不会过度占用上下文

**决策 3：SKILL.md 控制在 ~1700 词**

选择理由：
- 符合最佳实践（1500-2000 词）
- 覆盖完整工作流的骨架
- 细节下沉到 references/，按需加载

**决策 4：包含实用脚本**

选择理由：
- 环境搭建、数据下载、结果对比是高频重复操作
- 脚本可直接执行，无需 Claude 重新生成
- 减少 token 消耗

### 4.2 工作流状态机

```
                    ┌──────────────┐
                    │   论文输入    │
                    │ (URL/PDF/标题)│
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Phase 1:    │
                    │  论文分析    │
                    │  产出: plan  │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
              ┌─────│  Phase 2:    │
              │     │  代码搜索    │
              │     └──────┬───────┘
              │            │
        ┌─────▼─────┐     │ (无现有实现)
        │ Phase 2b: │     │
        │ 克隆并运行│     │
        │ 现有代码  │     │
        └─────┬─────┘     │
              │           │
              │    ┌──────▼───────┐
              │    │  Phase 3:    │
              │    │  环境搭建    │
              │    └──────┬───────┘
              │           │
              │    ┌──────▼───────┐
              │    │  Phase 4:    │
              │    │  代码实现    │
              │    └──────┬───────┘
              │           │
              │    ┌──────▼───────┐
              │    │  Phase 5:    │
              │    │  实验执行    │◄─── 调试循环
              │    └──────┬───────┘
              │           │
              └─────┬─────┘
                    │
             ┌──────▼───────┐
             │  Phase 6:    │
             │  结果验证    │
             │  产出: report│
             └──────────────┘
```

### 4.3 工具映射

每个阶段使用 Claude Code 的不同工具：

| 阶段 | 主要工具 | 用途 |
|------|---------|------|
| Phase 1 | WebFetch, WebSearch, Read | 获取论文、提取信息 |
| Phase 2 | WebSearch, WebFetch, Bash | 搜索代码、git clone |
| Phase 3 | Bash, Write | 创建环境、安装依赖 |
| Phase 4 | Write, Read, Edit | 编写代码 |
| Phase 5 | Bash, Read | 运行实验、读取日志 |
| Phase 6 | Write, Bash | 生成报告、运行对比脚本 |

---

## 5. Skill 文件详解

### 5.1 Frontmatter 设计

```yaml
---
name: paper-reproduction
description: >
  This skill should be used when the user asks to "reproduce a paper",
  "replicate this paper", "implement this paper", "run experiments from
  this paper", "verify paper results", "reproduce paper code", "implement
  paper method", or provides an arXiv URL, paper PDF path, or Papers with
  Code link and wants to reproduce the results. Covers the full lifecycle:
  paper analysis, code discovery, environment setup, implementation,
  experiment execution, debugging, and result validation.
version: 1.0.0
---
```

**设计考量**：

- **触发短语覆盖**：涵盖了中英文用户最常见的表达方式
  - `"reproduce a paper"` — 最直接的表达
  - `"replicate this paper"` — 同义替换
  - `"implement this paper"` — 侧重实现
  - `"verify paper results"` — 侧重验证
  - `"implement paper method"` — 侧重方法实现
- **输入格式覆盖**：arXiv URL、PDF 路径、Papers with Code 链接
- **描述完整性**：最后一句概括了完整生命周期，帮助 Claude 理解 Skill 的范围

### 5.2 Phase 1: 论文获取与分析

**目的**：从各种格式的论文输入中提取复现所需的全部信息。

**关键设计**：

1. **多格式输入支持**：arXiv URL、PDF 路径、PWC 链接、论文标题、DOI
2. **结构化提取**：方法论、实验设置、预期结果、代码资源四大类
3. **产出物**：`reproduction_plan.md` — 一份结构化的复现计划

**为什么需要 reproduction_plan.md**：
- 作为后续所有阶段的参考基准
- 让用户在开始实现前确认理解是否正确
- 记录论文的关键数字，方便最终对比

### 5.3 Phase 2: 代码搜索与决策

**目的**：在动手实现前，先检查是否已有可用的代码实现。

**搜索优先级**：
1. 官方代码（论文/arXiv/PWC 提供的作者仓库）
2. Papers with Code 平台
3. GitHub 搜索
4. HuggingFace 模型/数据集

**决策矩阵**：

| 场景 | 策略 |
|------|------|
| 官方仓库完整可运行 | 直接克隆运行（Phase 2b） |
| 官方仓库不完整 | 作为参考，实现缺失部分 |
| 优质社区实现 | Fork 并适配 |
| 无现有实现 | 从零实现（Phase 3+） |

**设计考量**：

很多论文已有官方或社区实现，直接从零开始是浪费时间。Phase 2 确保我们在最高效的方式下工作。但即使找到了现有实现，也需要验证其与论文描述的一致性。

### 5.4 Phase 3: 环境搭建

**目的**：创建隔离的、可复现的运行环境。

**关键设计**：

1. **多环境管理器支持**：conda（推荐 ML 项目）、venv（轻量级）、uv（现代快速）
2. **依赖推断**：从论文描述、已有仓库、方法论推断所需包
3. **数据集获取**：HuggingFace Datasets、官方源、手动下载指引

**为什么 conda 优先**：
- ML 项目经常需要特定版本的 CUDA toolkit
- conda 可以管理非 Python 依赖（如 cuDNN）
- 环境隔离更彻底

### 5.5 Phase 4: 代码实现

**目的**：按照论文规格实现完整的方法。

**实现顺序**（每步可独立测试）：

```
1. 数据管道 → 验证：加载一个 batch，打印形状
2. 模型架构 → 验证：用 dummy 数据做前向传播
3. 训练循环 → 验证：跑 1-2 个 batch，loss 应下降
4. 评估指标 → 验证：在小子集上计算指标
5. 完整训练 → 使用论文超参数运行
```

**关键原则**：
- **严格遵循论文**：不擅自改进，不使用"更好"的替代方案
- **使用论文符号**：变量名尽量对应论文中的符号
- **形状断言**：每层后添加形状检查，尽早发现维度错误
- **全面日志**：每步 loss、每个 epoch 指标、梯度范数
- **随机种子**：所有地方设置种子以确保可复现性

### 5.6 Phase 5: 实验执行与调试

**目的**：运行训练并处理各种失败情况。

**常见失败模式与修复**：

| 症状 | 可能原因 | 修复方法 |
|------|---------|---------|
| NaN loss | 学习率过高、数值不稳定 | 降低 LR、加梯度裁剪、检查 log(0) |
| Loss 不降 | 前向传播 bug、错误的 loss 函数 | 验证形状、检查 loss 计算 |
| OOM | batch 太大、模型太大 | 减小 batch、用梯度累积 |
| 维度不匹配 | 架构 bug | 每层添加形状打印 |
| 导入错误 | 缺少依赖 | 从错误信息安装 |

**迭代调试策略**：

```
错误发生 → 读完整 traceback → 定位根因（非表面症状）
→ 最小化修复 → 重跑验证 → 3 次失败后重读论文对应章节
```

### 5.7 Phase 6: 结果验证

**目的**：系统化地对比复现结果与论文报告值。

**容差阈值**：

| 范围 | 判定 | 说明 |
|------|------|------|
| ±1% | PASS | 可接受的方差 |
| 1-3% | WARN | 需调查但通常可接受 |
| >3% | FAIL | 可能有 bug，需检查实现 |

**为什么设置容差**：
- 浮点运算在不同硬件上有微小差异
- 随机种子导致的方差是正常的
- 许多论文报告的是最佳运行而非平均值

### 5.8 错误恢复协议

当任何阶段卡住时的处理流程：

```
1. 重读论文相关章节 → 经常是遗漏了细节
2. 搜索补充资料 → 博客、推特、论文讨论
3. 检查 GitHub issues → 如果使用已有仓库
4. 询问用户 → 如果细节确实模糊
5. 记录问题 → 即使未解决也写入报告
```

---

## 6. Reference 文件详解

### 6.1 paper-analysis.md — 论文分析深度指南

**内容概要**（~2200 词）：

- **阅读策略**：优先级顺序（摘要 → 实验 → 方法 → 相关工作 → 附录）
- **论文常隐藏的细节**：数据预处理、初始化、学习率预热、梯度裁剪、随机种子、硬件特定行为
- **架构提取模板**：标准化的模型描述格式
- **常见架构陷阱**：Transformer 变体、MLP 层数计算、注意力头维度
- **训练细节提取模板**：YAML 格式的完整训练配方
- **表格和图表解读**：如何从结果表和训练曲线中提取信息
- **缺失信息处理**：标准默认值表（按年代）

**关键内容摘录**：

```yaml
# 训练细节提取模板
optimizer:
  type: Adam/AdamW/SGD
  lr: [value]
  weight_decay: [value]
  betas: [if Adam, list beta1, beta2]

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
```

**标准默认值表**：

| 时代 | 常见默认值 |
|------|-----------|
| 2017 前（CNN） | SGD + momentum (0.9), step LR, batch norm, He init |
| 2017-2020（Transformer） | Adam (β=(0.9, 0.98)), warmup + inverse sqrt, pre-norm |
| 2020+（大模型） | AdamW, cosine LR, bf16, gradient checkpointing, RoPE |

### 6.2 environment-setup.md — 环境搭建指南

**内容概要**（~1800 词）：

- **Python 环境管理**：conda、venv、uv 三种方案的详细命令
- **框架特定配置**：PyTorch、TensorFlow、JAX 的安装和验证
- **GPU 配置**：nvidia-smi 使用、常见 GPU 问题排查
- **混合精度训练**：PyTorch AMP 和 TensorFlow mixed precision 代码
- **依赖管理**：requirements.txt、environment.yml、pyproject.toml 格式
- **Docker 完全复现**：Dockerfile 示例
- **数据集下载**：HuggingFace Datasets、torchvision、手动下载
- **故障排查**：常见错误及修复

**可复现性设置代码**：

```python
# PyTorch
import torch, numpy as np, random
torch.manual_seed(42)
torch.cuda.manual_seed_all(42)
np.random.seed(42)
random.seed(42)
torch.backends.cudnn.deterministic = True
torch.backends.cudnn.benchmark = False

# TensorFlow
import tensorflow as tf
tf.random.set_seed(42)
tf.config.experimental.enable_op_determinism()

# JAX
import jax
key = jax.random.PRNGKey(42)
```

### 6.3 result-validation.md — 结果验证指南

**内容概要**（~2000 词）：

- **容差阈值表**：不同指标类型的 PASS/WARN/FAIL 阈值
- **多次运行统计**：如何正确报告 mean ± std
- **统计显著性检验**：配对 t 检验代码
- **差异来源分析**：硬件、软件、数据、训练四类因素
- **调试结果不匹配**：系统化排查流程
- **Loss 曲线分析**：各种异常曲线的诊断
- **快速健全性检查**：参数计数、梯度流、数据分布、小样本过拟合
- **报告标准**：必须包含和推荐包含的内容

**快速健全性检查代码**：

```python
# 1. 检查模型参数数量
total_params = sum(p.numel() for p in model.parameters())
print(f"Total parameters: {total_params:,}")

# 2. 检查梯度流
for name, param in model.named_parameters():
    if param.grad is not None:
        print(f"{name}: grad norm = {param.grad.norm().item():.6f}")
    else:
        print(f"{name}: NO GRADIENT")

# 3. 小样本过拟合测试
# 如果模型不能在 100 个样本上过拟合，说明有 bug
small_loader = DataLoader(Subset(dataset, range(100)), batch_size=100)
for epoch in range(100):
    loss = train_one_epoch(model, small_loader, optimizer)
print(f"Final loss on 100 samples: {loss:.4f}")
# 应该非常接近 0
```

---

## 7. Scripts 脚本详解

### 7.1 setup_env.sh — 环境创建脚本

**功能**：自动化创建 Python 虚拟环境。

**支持的环境类型**：

| 类型 | 命令 | 适用场景 |
|------|------|---------|
| conda | `bash setup_env.sh conda 3.10` | ML 项目（推荐） |
| venv | `bash setup_env.sh venv 3.10` | 轻量级项目 |
| uv | `bash setup_env.sh uv 3.10` | 现代快速方案 |

**工作原理**：
1. 解析参数（环境类型、Python 版本）
2. 根据类型调用对应的创建命令
3. 输出激活指令和后续步骤

### 7.2 download_data.py — 数据集下载脚本

**功能**：统一的数据集下载接口。

**支持的数据集**：

| 类别 | 数据集 | 下载方式 |
|------|--------|---------|
| torchvision | CIFAR-10/100, MNIST, Fashion-MNIST | 自动下载 |
| HuggingFace | IMDB, AG News, SST-2, SQuAD, MNLI | 自动下载 |
| 手动 | ImageNet, COCO, ADE20K | 打印下载指引 |

**使用方式**：
```bash
python scripts/download_data.py --dataset cifar10 --output-dir data/
python scripts/download_data.py --dataset imagenet  # 打印手动下载指引
```

**设计考量**：
- 大型数据集（ImageNet、CCO）因许可或大小限制需要手动下载
- 脚本会打印详细的目录结构期望，方便用户验证

### 7.3 compare_results.py — 结果对比脚本

**功能**：自动对比复现结果与论文报告值。

**使用方式**：
```bash
# 从 JSON 文件对比
python scripts/compare_results.py --paper paper.json --reproduced repro.json

# 交互式输入
python scripts/compare_results.py --interactive

# 自动读取 reproduction_results.json
python scripts/compare_results.py
```

**输出示例**：
```
======================================================================
REPRODUCTION RESULT COMPARISON
======================================================================

Metric                     Paper   Reproduced      Delta   Delta%   Status
----------------------------------------------------------------------
accuracy                   95.20        94.80      -0.40     0.4%   ✓ PASS
f1                         93.10        91.50      -1.60     1.7%   ⚠ WARN
loss                        0.12         0.15       0.03    25.0%   ✗ FAIL
----------------------------------------------------------------------
✗ SOME METRICS FAIL — Review implementation for issues
```

**容差阈值**（内置）：

| 指标类型 | PASS | WARN | FAIL |
|---------|------|------|------|
| accuracy, f1, precision, recall | ±1% | 1-3% | >3% |
| bleu, rouge, mAP, IoU | ±1% | 1-3% | >3% |
| top-1 accuracy | ±1% | 1-3% | >3% |
| top-5 accuracy | ±0.5% | 0.5-1.5% | >1.5% |
| loss, perplexity | ±5% | 5-15% | >15% |

**自动检测指标方向**：
- 包含 "loss"、"perplexity"、"error" 的指标：越低越好
- 其他指标：越高越好

---

## 8. 插件清单与元数据

### 8.1 plugin.json

```json
{
  "name": "paper-reproduction",
  "description": "Automated academic paper reproduction agent - analyze papers, set up environments, implement methods, run experiments, and validate results",
  "version": "1.0.0",
  "author": "Claude Code User",
  "license": "MIT"
}
```

**字段说明**：

| 字段 | 必需 | 说明 |
|------|------|------|
| name | 是 | 插件标识符，与目录名对应 |
| description | 否 | 插件描述，显示在插件列表中 |
| version | 否 | 语义化版本号 |
| author | 否 | 作者信息 |
| license | 否 | 许可证 |

---

## 9. 使用指南

### 9.1 安装方式

#### 方式 1：直接使用（无需安装）

```bash
# 克隆或复制插件到任意位置
git clone https://github.com/YOUR_USERNAME/paper-reproduction-plugin.git

# 启动 Claude Code 时指定插件目录
claude --plugin-dir ./paper-reproduction-plugin
```

#### 方式 2：安装到 Claude Code 插件目录

```bash
# 复制到全局插件目录
cp -r paper-reproduction-plugin ~/.claude/plugins/

# 下次启动 Claude Code 时自动发现
claude
```

#### 方式 3：在项目中使用

```bash
# 在项目根目录创建 .claude/plugins/ 软链接
cd your-project
ln -s /path/to/paper-reproduction-plugin .claude/plugins/paper-repro

# 或者直接在项目中使用 --plugin-dir
claude --plugin-dir /path/to/paper-reproduction-plugin
```

### 9.2 基本使用

安装后，Skill 会在相关上下文时自动激活。以下是典型使用场景：

#### 场景 1：从 arXiv URL 复现

```
用户: Reproduce this paper: https://arxiv.org/abs/2301.00001

Claude: [Skill 自动激活]
[Phase 1] 获取论文 PDF，分析方法论...
[Phase 2] 搜索已有实现...
[Phase 3] 搭建环境...
[Phase 4] 实现代码...
[Phase 5] 运行实验...
[Phase 6] 对比结果，生成报告...
```

#### 场景 2：从 PDF 复现

```
用户: 复现这篇论文 ./papers/attention_is_all_you_need.pdf

Claude: [Skill 自动激活]
[读取 PDF] 提取 Transformer 架构细节...
[搜索代码] 发现多个官方实现...
[选择方案] 使用 tensor2tensor 官方实现作为参考...
...
```

#### 场景 3：部分复现

```
用户: 只复现这篇论文的 ImageNet 实验部分

Claude: [Skill 自动激活]
[Phase 1] 识别 ImageNet 相关实验...
[跳过] CIFAR 和其他数据集实验
[Phase 3] 搭建 ImageNet 环境...
...
```

#### 场景 4：搜索论文

```
用户: Find and reproduce the paper "Attention Is All You Need"

Claude: [WebSearch] 搜索论文...
[找到] arxiv.org/abs/1706.03762
[Phase 1] 开始分析...
...
```

### 9.3 高级使用

#### 指定框架

```
用户: Reproduce this paper using PyTorch (paper uses TensorFlow)

Claude: [Skill 激活]
[Phase 4] 将 TensorFlow 实现转换为 PyTorch...
[注意] 记录框架差异可能导致的数值差异
...
```

#### 指定硬件

```
用户: Reproduce on a single V100 GPU (paper uses 8x A100)

Claude: [Skill 激活]
[调整] 减小 batch size，增加梯度累积
[记录] 硬件差异将写入报告
...
```

#### 验证已有复现

```
用户: Verify my reproduction results against the paper

Claude: [跳过 Phase 1-5]
[Phase 6] 读取你的结果，对比论文值...
[运行] compare_results.py
[生成] 对比报告
...
```

---

## 10. 扩展与定制

### 10.1 添加新的 Reference 文件

如果需要为特定领域添加深度指南：

```
skills/paper-reproduction/
└── references/
    ├── paper-analysis.md          # 已有
    ├── environment-setup.md       # 已有
    ├── result-validation.md       # 已有
    ├── nlp-specific.md            # 新增：NLP 论文复现特定指南
    ├── cv-specific.md             # 新增：CV 论文复现特定指南
    └── rl-specific.md             # 新增：RL 论文复现特定指南
```

在 SKILL.md 中引用：
```markdown
### Reference Files
- **`references/nlp-specific.md`** — NLP 论文复现的特定技巧（tokenization、BLEU 计算等）
```

### 10.2 添加新的 Scripts

```
skills/paper-reproduction/
└── scripts/
    ├── setup_env.sh               # 已有
    ├── download_data.py           # 已有
    ├── compare_results.py         # 已有
    ├── plot_training_curves.py    # 新增：训练曲线可视化
    └── profile_model.py           # 新增：模型性能分析
```

### 10.3 添加 Examples

```
skills/paper-reproduction/
└── examples/
    ├── reproduction_plan_example.md    # 复现计划示例
    ├── reproduction_report_example.md  # 复现报告示例
    └── config_example.yaml            # 配置文件示例
```

### 10.4 定制触发条件

编辑 SKILL.md 的 description 字段添加新的触发短语：

```yaml
description: >
  This skill should be used when the user asks to "reproduce a paper",
  "replicate this paper", "benchmark this paper", "verify this method",
  "代码复现", "论文实现", "实验复现"...
```

### 10.5 添加 MCP 服务器集成

如果需要集成外部服务（如 Papers with Code API）：

```json
// .mcp.json
{
  "mcpServers": {
    "papers-with-code": {
      "command": "python",
      "args": ["scripts/pwc_mcp_server.py"]
    }
  }
}
```

---

## 11. 设计决策与权衡

### 11.1 单一 Skill vs 多个子 Skill

| 方案 | 优点 | 缺点 |
|------|------|------|
| **单一 Skill（选择）** | 流程连贯、上下文不丢失 | SKILL.md 较长 |
| 多个子 Skill | 每个更精简 | 需要手动切换、上下文断裂 |

**决策理由**：论文复现是一个连贯的工作流，拆分会打断 Claude 的推理链条。通过 references/ 渐进加载解决了 SKILL.md 过长的问题。

### 11.2 精简 SKILL.md vs 详细 SKILL.md

| 方案 | 优点 | 缺点 |
|------|------|------|
| **精简 ~1700 词（选择）** | 上下文高效、按需加载细节 | 需要额外的 reference 文件 |
| 详细 5000+ 词 | 所有信息在一个文件 | 浪费上下文窗口 |

**决策理由**：遵循 Skill 最佳实践的三级渐进加载。Claude 在大多数情况下只需要工作流骨架，细节在特定阶段才需要。

### 11.3 脚本语言选择

| 方案 | 优点 | 缺点 |
|------|------|------|
| **Python（选择）** | ML 生态标准、跨平台 | 需要 Python 环境 |
| Bash | 无需额外依赖 | 跨平台兼容性差 |
| Node.js | Claude Code 环境自带 | ML 生态不常用 |

**决策理由**：目标用户（ML 研究者）必然有 Python 环境，且脚本功能（数据下载、结果对比）天然适合 Python。

### 11.4 容差阈值设计

| 决策 | 理由 |
|------|------|
| 1% PASS 阈值 | 浮点差异和随机种子通常导致 <1% 的波动 |
| 3% WARN 阈值 | 硬件差异和未文档化细节可导致 1-3% 差异 |
| >3% FAIL 阈值 | 超过此范围通常意味着实现有误 |
| Loss 使用百分比而非绝对值 | Loss 的绝对值范围变化大，百分比更有意义 |

---

## 12. 参考资源

### 12.1 学术论文复现工具

| 资源 | 链接 |
|------|------|
| Papers with Code | https://paperswithcode.com |
| AI Scientist (SakanaAI) | https://github.com/SakanaAI/AI-Scientist |
| MLAgentBench | https://arxiv.org/abs/2310.01502 |
| PaperCoder | https://github.com/ML-GSAI/PaperCoder |

### 12.2 Claude Code 文档

| 资源 | 说明 |
|------|------|
| 插件开发指南 | `.claude/plugins/marketplaces/claude-plugins-official/plugins/plugin-dev/` |
| Skill 开发指南 | `.claude/plugins/marketplaces/claude-plugins-official/plugins/plugin-dev/skills/skill-development/SKILL.md` |
| 示例 Skill | `.claude/plugins/marketplaces/claude-plugins-official/plugins/example-plugin/skills/` |
| Math Olympiad Skill | `.claude/plugins/marketplaces/claude-plugins-official/plugins/math-olympiad/skills/math-olympiad/SKILL.md` |

### 12.3 ML 框架文档

| 框架 | 文档 |
|------|------|
| PyTorch | https://pytorch.org/docs/stable/ |
| TensorFlow | https://www.tensorflow.org/api_docs |
| JAX | https://jax.readthedocs.io/ |
| HuggingFace | https://huggingface.co/docs |

### 12.4 数据集资源

| 平台 | 链接 |
|------|------|
| HuggingFace Datasets | https://huggingface.co/datasets |
| torchvision datasets | https://pytorch.org/vision/stable/datasets.html |
| TF Datasets | https://www.tensorflow.org/datasets |

---

## 附录 A：完整文件清单

```
paper-reproduction-plugin/
├── .claude-plugin/
│   └── plugin.json                              # 插件清单
├── README.md                                     # 用户文档
├── docs/
│   └── COMPLETE_GUIDE.md                         # 本文档
├── skills/
│   └── paper-reproduction/
│       ├── SKILL.md                              # 核心 Skill（~1700 词）
│       ├── references/
│       │   ├── paper-analysis.md                 # 论文分析指南（~2200 词）
│       │   ├── environment-setup.md              # 环境搭建指南（~1800 词）
│       │   └── result-validation.md              # 结果验证指南（~2000 词）
│       └── scripts/
│           ├── setup_env.sh                      # 环境创建脚本
│           ├── download_data.py                  # 数据下载脚本
│           └── compare_results.py                # 结果对比脚本
└── .git/                                         # Git 仓库
```

## 附录 B：触发短语完整列表

以下短语会自动触发此 Skill：

**英文**：
- "reproduce a paper"
- "replicate this paper"
- "implement this paper"
- "run experiments from this paper"
- "verify paper results"
- "reproduce paper code"
- "implement paper method"
- "benchmark this paper"
- "validate this paper's results"

**中文**：
- "复现这篇论文"
- "实现这篇论文"
- "复现实验结果"
- "验证论文结果"
- "论文代码复现"

**输入格式触发**：
- arXiv URL: `arxiv.org/abs/xxxx.xxxxx`
- PDF 文件路径: `./papers/xxx.pdf`
- Papers with Code URL: `paperswithcode.com/paper/...`
- DOI: `10.xxxx/xxxxx`

---

*文档版本: 1.0.0*
*最后更新: 2026-05-13*
