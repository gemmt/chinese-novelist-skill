---
name: chinese-novelist
description: |
  分章节创作引人入胜的中文小说。支持各种题材（悬疑/言情/奇幻/科幻/历史等），支持10-50章长篇创作，每章3000-5000字，结尾设置悬念钩子。强调深度润色去除AI痕迹，确保文字自然流畅。
  当用户要求：写小说、创作故事、分章节写作、连续剧情、章节悬念、长篇小说时使用。
metadata:
  trigger: 创作中文小说、分章节故事、长篇小说创作
  source: 基于小说创作最佳实践设计
---

# Chinese Novelist: 中文小说创作助手

## 三大黄金法则

1. **展示而非讲述** - 用动作和对话表现，不要直接陈述
2. **冲突驱动剧情** - 每章必须有冲突或转折
3. **悬念承上启下** - 每章结尾必须留下钩子

## 特性说明

- **中断续写**：自动检测未完成项目，从断点继续创作
- **质量门控**：规划阶段完成后自动进行5维度地基评分，foundationScore ≥ 8 才允许进入写作阶段
- **自动校验**：创作完成后自动检查字数和质量，不合格自动修复
- **批量委托**：中长篇支持通过 `task` 工具并行派生子 Agent 批量写章节，大幅缩短创作时间

## 核心流程

进入每个阶段时，先阅读对应的流程文档以获取详细执行指令。

### 第0步：初始化与偏好加载

读取用户偏好，检测未完成项目（中断续写），展示个性化欢迎。 → 详见 [phase0-initialization.md](references/flows/phase0-initialization.md)

### 第一阶段：三层递进式问答

通过递进式问答收集创作需求，确定小说定位与标题：

- **核心定位**（必答，Q1-Q3）：题材创意、主角设定、核心冲突 → 详见 [phase1-layer1-core.md](references/flows/phase1-layer1-core.md)
- **深度定制与规格**（Q4-Q8）：世界观、视角基调、核心主题、读者定位、章节数量、配置确认 → 详见 [phase1-layer2-customize.md](references/flows/phase1-layer2-customize.md)
- **标题生成**：AI 基于创意元素生成候选标题，用户选择或自定义 → 详见 [phase1-layer3-title.md](references/flows/phase1-layer3-title.md)

### 第二阶段：规划 + 二次确认

创建项目文件夹（`./chinese-novelist/{timestamp}-{小说名称}/`），生成大纲、人物档案和写作计划JSON。 → 详见 [phase2-planning.md](references/flows/phase2-planning.md)

### 第2.5步：地基质量评分（质量门控）

规划完成后，对人物档案、大纲、写作计划进行5维度评分（世界观一致性、角色深度、大纲可行性、情节吸引力、人物与情节融合），计算加权总分。**foundationScore ≥ 8 才允许进入写作阶段**。未达标则退回修改，最多重试3轮。 → 详见 [quality-gate.md](references/flows/quality-gate.md)

### 第3步：写作模式选择

质量门控通过后，选择写作模式：
- **逐章串行**（`serial`）：主 Agent 自己逐章写，全程无中断，适合短中篇
- **子Agent并行**（`subagent-parallel`）：将章节分成批次，通过 `task` 工具并行派生子 Agent 批量写作，适合中长篇
- **Agent Teams**（`agent-teams`）：Claude Code 多 Agent 协作模式，Agent 间可通讯（需手动开启）

→ 详见 [phase3-writing.md](references/flows/phase3-writing.md)

### 第三阶段：疯狂创作（无需用户确认）
> 切记，一旦进入这个阶段，所有过程都禁止向用户确认。用户就是你的读者，你必须把完整的小说创作完成才能与用户报告

根据用户选择的写作模式（串行/并行/Teams）逐章执行创作流程。每章创作前必须读取 `01-大纲.md` 中对应章节的规划信息，严格按大纲创作。支持中断续写。 → 详见 [phase3-writing.md](references/flows/phase3-writing.md)

### 第四阶段：自动校验与修复（无需用户确认）

全程无需用户介入，自动检查所有章节完成度和字数，不合格章节自动重写（最多3轮）。 → 详见 [phase4-validation.md](references/flows/phase4-validation.md)

## 共享机制

偏好系统、写作计划系统、地基质量评分系统、黄金法则详解、字数检查脚本等跨阶段共享机制。 → 详见 [shared-infrastructure.md](references/flows/shared-infrastructure.md)

---

## 新增：网感热梗融入指南

**将 2025-2026 年最新网络热梗融入小说，增加当代网感和读者共鸣。**

### 何时使用
- 小说时代背景设定在2020年代以后
- 角色需要展现年轻、接地气的语言风格
- 对话中需要制造幽默效果
- 希望提升小说的「网感」和传播力

### 核心原则
1. **贴角色**：梗的使用要符合角色的年龄、身份和性格（不要让50岁的严肃角色满嘴网络梗）
2. **贴场景**：用梗要自然融入对话或心理活动，不要为玩梗而玩梗
3. **不过度**：每章1-2个梗点足够，多了像段子合集
4. **选对梗**：优先使用2024-2026年的新梗；2022年之前的梗要确认是否已过气
5. **宁缺毋滥**：吃不准的梗不用，过气梗比没有梗更尴尬

### 参考文件
- `references/guides/internet-memes-2025-2026.md` — 按年份+场景分类的完整梗库（包含数码类、搞钱类、万能吐槽类等）
