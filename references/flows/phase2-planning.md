# 第二阶段：规划 + 二次确认

> **前置条件**：本阶段使用 Phase 1 Layer 3 用户确认的小说标题。标题信息从对话上下文中获取，用于命名项目目录、写入大纲文件头和写作计划 JSON。

执行以下步骤：

1. **创建项目文件夹**：`./chinese-novelist/{YYYYMMDD-HHmmss}-{Layer 3 确认的标题}/`（相对当前工作目录，使用用户在 Layer 3 选定的小说标题）
2. **生成人物档案**：创建 `00-人物档案.md`，使用 [character-template.md](../guides/character-template.md) 模板，参考 [character-building.md](../guides/character-building.md) 创建主角、反派、配角档案。**人物档案必须详细**：每个角色的性格核心、致命缺陷、说话风格/口头禅、恐惧/弱项、背景故事都要具体到可以直接指导写作的程度
3. **生成大纲**：创建 `01-大纲.md`，使用 [outline-template.md](../guides/outline-template.md) 模板，参考 [plot-structures.md](../guides/plot-structures.md) 填入完整的章节规划。**大纲必须以人物驱动情节** 参照 `00-人物档案.md`，确保情节服务于人物成长弧线
4. **生成写作计划**：创建 `02-写作计划.json`，基于大纲内容填充，结构如下：
   ```json
   {
     "version": 1,
     "novelName": "[小说名称]",
     "projectPath": "./chinese-novelist/{timestamp}-[小说名称]",
     "totalChapters": [章节数],
     "minWordsPerChapter": 3000,
     "createdAt": "[ISO时间]",
     "updatedAt": "[ISO时间]",
     "status": "planning",
     "writingMode": "[serial|subagent-parallel|agent-teams]",
     "foundationScore": null,
     "foundationDetails": null,
     "chapters": [
       {
         "chapterNumber": 1,
         "title": "[章节标题]",
         "filePath": "第01章-[章节标题].md",
         "status": "pending",
         "wordCount": null,
         "wordCountPass": null,
         "retryCount": 0
       }
     ]
   }
   ```

完成后，执行地基质量评分：

**地基质量评分（质量门控）** → 详见 [quality-gate.md](quality-gate.md)

对 `00-人物档案.md`、`01-大纲.md`、`02-写作计划.json` 进行 5 维度评分（每项 1-10）：

| 维度 | 权重 | 评分说明 |
|:----|:----|:---------|
| 世界观一致性 | 20% | 设定内部有无矛盾？因果关系是否成立？ |
| 角色深度 | 25% | 每个角色有清晰的欲望、恐惧和弧光吗？ |
| 大纲可行性 | 20% | 章节布局合理吗？节奏分布理想吗？ |
| 情节吸引力 | 20% | 核心冲突和悬念是否让读者想追读？ |
| 人物与情节融合 | 15% | 情节是否服务于人物成长？动机合理？ |

计算公式：`foundationScore = Σ(维度分 × 权重)`

评分后执行门控判断：
- **foundationScore ≥ 8** → 通过！更新 JSON 的 `foundationScore` 和 `foundationDetails`，进入下一步
- **foundationScore < 8** → 未通过。展示各维度得分，输出具体修改建议，回到步骤 2-3 修改对应文件。最多重试 3 轮，3 轮后仍不达标则建议用户重新审视种子概念

评分通过后，执行以下两步：

**1. 展示规划摘要并请求确认**

向用户展示规划摘要（小说名称、总章数、目标字数、主要人物、foundationScore）并请求确认。

**2. 写作模式选择**（用户确认规划后）

使用 `AskUserQuestion` 询问：

```
Question: 选择写作模式
Options:
- 逐章串行（主 Agent 自己逐章写，全程无中断，适合短中篇）
- 子Agent并行（分批派生子 Agent 并行写作，大纲驱动连贯性，适合中长篇）
- Agent Teams（Claude Code 多 Agent 协作模式，Agent 间可通讯，需手动开启）
```

用户选择后：
- 更新 `02-写作计划.json` 的 `writingMode` 字段
- 更新 `status` 为 `"in_progress"`
- 进入第三阶段：疯狂创作 → 详见 [phase3-writing.md](phase3-writing.md)
