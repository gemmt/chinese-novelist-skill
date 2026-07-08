<p align="center">
  <img src="https://img.shields.io/badge/chinese--novelist-v2.0-blue?style=for-the-badge&logo=markdown&logoColor=white" alt="Version">
  <img src="https://img.shields.io/badge/opencode-Skill-FF6B35?style=for-the-badge&logo=windowsterminal&logoColor=white" alt="OpenCode Skill">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</p>

<h1 align="center">Chinese Novelist Skill<br><sub>面向 opencode 的全自动中文小说创作流水线</sub></h1>

<p align="center">
  <strong>从一句话灵感种子到完整手稿，全程无人介入</strong><br>
  三层问答采集需求 → AI 自主规划 → 质量门控把关 → 串行/并行/团队三种写作模式 → 自动校验修复
</p>

<p align="center">
  <a href="README.md">English</a> | 中文
</p>

---

## 特性一览

| 特性 | 说明 |
|:----|:------|
| 🎯 **三层递进式问答** | 核心定位（必答）→ 深度定制（可选）→ 标题生成。支持随机生成和直接跳过 |
| 🧠 **偏好记忆系统** | 跨会话自动学习你的题材、视角、基调偏好，越用越贴心 |
| ⏸️ **中断续写** | 意外中断自动检测，从断点继续，不丢进度 |
| 🏗️ **质量门控** | 5 维度地基评分（世界观/角色/大纲/情节/融合），**≥8 分才允许进入写作** |
| 🚀 **三种写作模式** | 串行 / 子 Agent 并行（`task` 工具） / Agent Teams，按需选择 |
| 🔧 **自动校验修复** | 完成后自动检查字数，不合格章节自动重写（最多 3 轮） |
| 🧹 **深度润色** | 自动去除 AI 痕迹——削形容词堆砌、破四字格律、增口语化表达 |

---

## 快速开始

### 安装

```bash
# 将技能目录放入 opencode skills 路径
cp -r chinese-novelist ~/.config/opencode/skills/

# 确认安装
ls ~/.config/opencode/skills/chinese-novelist/
```

### 使用

在 opencode 会话中触发：

> 帮我写一部 20 章的悬疑小说
> 使用 chinese-novelist 创作一部言情小说

---

## 完整工作流

```
用户输入灵感
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 0: 初始化                           │
│  · 加载 user-preferences.json 偏好        │
│  · 扫描未完成项目，询问是否续写            │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 1: 三层递进式问答                    │
│                                          │
│  Layer 1 — 核心定位（必答）               │
│  · 题材创意 · 主角设定 · 核心冲突          │
│                                          │
│  Layer 2 — 深度定制（可选）               │
│  · 世界观 · 视角基调 · 核心主题           │
│  · 读者定位 · 章节数量                   │
│                                          │
│  Layer 3 — 标题生成                       │
│  · AI 生成候选标题 · 用户选择或自定义      │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 2: 规划 + 地基质量评分               │
│                                          │
│  ① 生成 00-人物档案.md                    │
│  ② 生成 01-大纲.md（7列章节规划表）        │
│  ③ 生成 02-写作计划.json                   │
│                                          │
│  ┌──── 质量门控 ────────────────────┐    │
│  │ 5 维度评分（每项 1-10）           │    │
│  │ 加权计算 foundationScore         │────┤── 若 < 8 → 退回修改（最多 3 轮）
│  │ 门槛：≥ 8 通过                    │    │
│  └──────────────────────────────────┘    │
│                                          │
│  ④ 展示规划摘要 + foundationScore         │
│  ⑤ 用户确认 → 选择写作模式                │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 3: 疯狂创作（全自动，无需确认）       │
│                                          │
│  串行模式          并行模式                │
│  ┌─────────┐   ┌──────────────────┐     │
│  │主Agent  │   │task(1-6章)       │     │
│  │逐章创作  │   │task(7-12章)      │     │
│  │         │   │task(13-18章)     │     │
│  └─────────┘   └──────────────────┘     │
│                                          │
│  每章：写前分析 → 撰写(3000-5000字)       │
│       → 润色去AI味 → 字数检查 → 更新摘要  │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 4: 自动校验与修复                    │
│  · 逐章检查文件存在性和字数                 │
│  · 不合格章节自动重写（最多 3 轮）          │
│  · 全部通过 → 项目 status = "completed"   │
└──────────────────────────────────────────┘
     │
     ▼
    ✅ 全稿完成
```

---

## 质量门控详解

Phase 2 规划完成后，自动对产出进行量化评分。评分标准来自 `references/flows/quality-gate.md`。

### 评分维度

| 维度 | 权重 | 1-3 分 | 4-6 分 | 7-8 分 | 9-10 分 |
|:----|:----|:-------|:-------|:-------|:--------|
| 世界观一致性 | 20% | 设定矛盾，逻辑断裂 | 基本自洽，1-2 处漏洞 | 严密自洽，规则清晰 | 高度原创，层次丰富 |
| 角色深度 | 25% | 工具人角色，无欲望/弧光 | 主角有动机，配角扁平 | 角色有清晰弧光，关系网丰富 | 如真人般复杂，声音独特 |
| 大纲可行性 | 20% | 布局混乱，节奏断档 | 有三幕结构，部分章节缺事件 | 结构清晰，悬念分布得当 | 精妙，伏笔回收有规划 |
| 情节吸引力 | 20% | 冲突平淡，无追读动力 | 有冲突但套路感强 | 张力足，情感 stakes 高 | 概念独特，熬夜追读潜力 |
| 人物与情节融合 | 15% | 情节换角色也可发生 | 部分情节为推进而推进 | 情节由人物驱动 | 人物与情节互为因果 |

### 计算公式

```
foundationScore = 世界观一致性×0.20 + 角色深度×0.25 + 大纲可行性×0.20
                + 情节吸引力×0.20 + 人物与情节融合×0.15
```

### 门控规则

| 分数区间 | 结果 |
|:--------|:-----|
| **≥ 8.0** | ✅ 通过。更新 `02-写作计划.json` 的 `foundationScore` / `foundationDetails`，进入写作模式选择 |
| **≥ 6.0 且 < 8.0** | 🔄 退回。展示各维度得分和修改建议，回到 Phase 2 修改。最多重试 **3 轮** |
| **< 6.0** | 🔴 严重不足。建议用户重新审视种子概念 |

评分记录示例：

```json
{
  "foundationScore": 8.5,
  "foundationDetails": {
    "scores": {
      "worldConsistency": {"score": 8, "weight": 0.20, "reason": "魔法系统代价机制合理"},
      "characterDepth": {"score": 9, "weight": 0.25, "reason": "主角欲望与恐惧的内生矛盾设计到位"},
      "outlineFeasibility": {"score": 8, "weight": 0.20, "reason": "三幕结构清晰，悬念分布合理"},
      "plotAppeal": {"score": 9, "weight": 0.20, "reason": "核心反转设计让人想追读"},
      "characterPlotFusion": {"score": 8, "weight": 0.15, "reason": "情节基本由人物选择驱动"}
    },
    "weightedScore": 8.5,
    "retryCount": 0,
    "forceProceed": false
  }
}
```

---

## 批量委托：子 Agent 并行写作

中长篇（≥20 章）或用户选择 `subagent-parallel` 模式时启用。底层使用 opencode 的 `task` 工具。

### 工作流程

```
主 Agent                         子 Agent 们
   │                                 │
   ├─ 分片：每批 5-8 章               │
   │                                 │
   ├─ task(1-6章) ───────────────────→ 子Agent A
   │                                 │   ├─ ch_01: 分析→写→润色→检查
   │                                 │   ├─ ch_02: 分析→写→润色→检查
   │                                 │   └─ ...
   ├─ task(7-12章) ─────────────────→ 子Agent B
   │                                 │   ├─ ch_07: ...
   │                                 │   ├─ ch_08: ...
   │                                 │   └─ ...
   ├─ task(13-18章) ────────────────→ 子Agent C
   │                                 │   └─ ...
   │                                 │
   ├─ ← 收集所有 task 结果            │
   ├─ 全局字数校验                     │
   └─ → Phase 4 自动校验              │
```

### task 调用方式

```markdown
task(
  description="第1-6章",
  prompt="(完整创作指令)",
  subagent_type="general"
)
```

- `description`：3-5 字简短描述
- `prompt`：完整自包含的创作指令（子 Agent 无当前对话上下文）
- `subagent_type`：固定 `"general"`
- 多个 task 可在同一步并行调用

### 并发安全

- 每个子 Agent 写入不重叠的文件（`第XX章-*.md`）
- `02-写作计划.json` 按 `chapterNumber` 索引，批次间不冲突
- 文件系统天然隔离，无写入竞争

---

## 写作模式对比

| 模式 | 标识 | 机制 | 适用场景 |
|:----|:----|:-----|:---------|
| 🐢 **串行** | `serial` | 主 Agent 逐章创作，稳定可控 | ≤20 章 / 需要精细控制 |
| 🚀 **子 Agent 并行** | `subagent-parallel` | 通过 `task` 工具分批并行派发子 Agent | ≥20 章 / 追求速度 |
| 👥 **Agent Teams** | `agent-teams` | Claude Code 团队协作，Agent 间可通讯 | 超长篇 / 多视角复杂结构 |

---

## 产出项目结构

```
chinese-novelist/
├── user-preferences.json                # 跨项目偏好记忆
│
└── {YYYYMMDD-HHmmss}-{小说名称}/
    ├── 00-人物档案.md                    # 人物档案（主角、反派、配角）
    ├── 01-大纲.md                        # 章节大纲（7列规划表 + 章节摘要）
    ├── 02-写作计划.json                  # 机器可读写作计划（含 foundationScore）
    ├── 第01章-{标题}.md
    ├── 第02章-{标题}.md
    └── ...
```

### 写作计划 JSON 结构

```json
{
  "version": 1,
  "novelName": "午夜列车",
  "projectPath": "./chinese-novelist/20260412-143000-午夜列车",
  "totalChapters": 20,
  "minWordsPerChapter": 3000,
  "status": "in_progress",
  "writingMode": "subagent-parallel",
  "foundationScore": 8.5,
  "foundationDetails": { ... },
  "chapters": [
    {
      "chapterNumber": 1,
      "title": "最后一班列车",
      "filePath": "第01章-最后一班列车.md",
      "status": "completed",
      "wordCount": 3247,
      "wordCountPass": true,
      "retryCount": 0
    }
  ]
}
```

---

## 核心创作法则

| 法则 | 说明 |
|:----|:------|
| 📖 **展示而非讲述** | 用动作和对话表现，不要直接陈述 |
| ⚔️ **冲突驱动剧情** | 每章必须有冲突或转折 |
| 🪝 **悬念承上启下** | 每章结尾必须留下钩子 |
| 🔥 **开头即高潮** | 前 20% 必须极其吸引人 |
| 🏗️ **地基不牢不动工** | 质量门控 ≥ 8 才进入写作 |

---

## 技能文件结构

```
chinese-novelist/
├── SKILL.md                              # 技能主定义（元数据 + 核心流程）
├── README.md                             # 英文文档
├── readme_cn.md                          # 中文文档
├── scripts/
│   └── check_chapter_wordcount.py        # 字数检查脚本
├── references/
│   ├── flows/                            # 各阶段流程指令
│   │   ├── phase0-initialization.md      # 初始化与偏好加载
│   │   ├── phase1-layer1-core.md         # 核心定位问答
│   │   ├── phase1-layer2-customize.md    # 深度定制问答
│   │   ├── phase1-layer3-title.md        # 标题生成
│   │   ├── phase2-planning.md            # 规划 + 地基质量评分
│   │   ├── quality-gate.md              # 质量门控评分标准
│   │   ├── phase3-writing.md             # 三种写作模式
│   │   ├── phase4-validation.md          # 自动校验与修复
│   │   └── shared-infrastructure.md      # 共享机制
│   └── guides/                           # 写作指南
│       ├── chapter-guide.md              # 章节写作指南
│       ├── chapter-template.md           # 章节模板
│       ├── character-building.md         # 人物塑造
│       ├── character-template.md         # 人物档案模板
│       ├── content-expansion.md          # 内容扩充
│       ├── dialogue-writing.md           # 对话规范
│       ├── hook-techniques.md            # 悬念技巧
│       ├── internet-memes-2025-2026.md   # 网络热梗
│       ├── outline-template.md           # 大纲模板
│       ├── plot-structures.md            # 情节结构
│       └── title-guide.md               # 标题指南
```

---

## 参考文档索引

### 流程文档

| 文档 | 用途 |
|:----|:-----|
| `phase0-initialization.md` | 加载偏好、检测中断项目、续写流程 |
| `phase1-layer1-core.md` | Q1-Q3：题材、主角、冲突 |
| `phase1-layer2-customize.md` | Q4-Q8：世界观、视角、主题、字数 |
| `phase1-layer3-title.md` | 候选标题生成与用户选择 |
| `phase2-planning.md` | 人物档案→大纲→写作计划→质量评分 |
| `quality-gate.md` | 5 维度评分标准、门控逻辑、重试机制 |
| `phase3-writing.md` | 串行/并行/Teams 三种模式 |
| `phase4-validation.md` | 自动字数校验与修复 |
| `shared-infrastructure.md` | 偏好系统、写作计划系统、地基评分系统 |

### 写作指南

| 文档 | 用途 |
|:----|:-----|
| `chapter-guide.md` | 开头技巧、中文文学技法、质量检查表 |
| `hook-techniques.md` | 13 种章节结尾钩子类型 |
| `character-building.md` | 写作中的人物塑造技巧 |
| `dialogue-writing.md` | 对话节奏进阶与权力博弈 |
| `plot-structures.md` | 三幕 / 八序列 / 英雄之旅结构模板 |
| `content-expansion.md` | 字数不足时的扩充技巧 |
| `outline-template.md` | 7列章节规划表模板 |
| `character-template.md` | 人物档案模板 |
| `chapter-template.md` | 章节文件模板 |
| `title-guide.md` | 标题创作技巧 |
| `internet-memes-2025-2026.md` | 网络热梗数据库 |

---

## 核心原则与设计理念

### 创作而非填空

传统 AI 写作工具需要用户逐章提示"下一章写什么"。chinese-novelist 不同：用户在 Phase 1 提供种子概念后，AI 自主规划人物弧光、章节悬念、情节 beats，全过程无需用户逐章干预。

### 地基不牢不动工

很多小说写着写着就烂尾了，根本原因是开头的人物和大纲没想清楚。**质量门控**在 Phase 2 用 5 维度量化评分倒逼规划质量——世界观不自洽？角色没弧光？大纲节奏不对？全部在动笔前暴露并修复。

### 人力用在刀刃上

- 机器该干的：大纲规划、逐章写作、润色去AI味、字数校验、自动修复
- 人该干的：提供创意种子、确认故事方向、修改低分维度
- 机器不该干的：替你决定写什么故事

---

## 许可

MIT
