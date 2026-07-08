<p align="center">
  <img src="https://img.shields.io/badge/chinese--novelist-v2.0-blue?style=for-the-badge&logo=markdown&logoColor=white" alt="Version">
  <img src="https://img.shields.io/badge/opencode-Skill-FF6B35?style=for-the-badge&logo=windowsterminal&logoColor=white" alt="OpenCode Skill">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</p>

<h1 align="center">Chinese Novelist Skill<br><sub>An autonomous Chinese novel writing pipeline for opencode</sub></h1>

<p align="center">
  <strong>From a single spark of inspiration to a complete manuscript, zero manual intervention.</strong><br>
  3-layer Q&A → AI-driven planning → quality gate → serial/parallel/team writing → auto validation
</p>

<p align="center">
  English | <a href="readme_cn.md">中文</a>
</p>

---

## Features

| Feature | Description |
|:--------|:------------|
| 🎯 **3-layer Questionnaire** | Core setup (required) → deep customization (optional) → title generation. Supports random generation and skip |
| 🧠 **Preference Memory** | Learns your genre, POV, tone preferences across sessions |
| ⏸️ **Session Resume** | Auto-detects incomplete projects and continues from where you left off |
| 🏗️ **Quality Gate** | 5-dimension foundation scoring. **Score ≥ 8 required to enter writing phase** |
| 🚀 **3 Writing Modes** | Serial / sub-agent parallel (`task` tool) / Agent Teams |
| 🔧 **Auto Validation** | Post-completion word count checks; failing chapters auto-rewritten (up to 3 rounds) |
| 🧹 **AI-tone Removal** | Automatic cleanup: adjective-stacking, four-character rhythm, monotonous patterns |

---

## Quick Start

### Installation

```bash
# Place the skill into opencode's skills directory
cp -r chinese-novelist ~/.config/opencode/skills/

# Verify
ls ~/.config/opencode/skills/chinese-novelist/
```

### Usage

Trigger the skill in an opencode session:

> Write a 20-chapter mystery novel
> Use chinese-novelist to create a romance novel

---

## Pipeline Overview

```
User provides concept
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 0: Initialization                   │
│  · Load user-preferences.json             │
│  · Scan for incomplete projects (resume)  │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 1: 3-layer Q&A                      │
│                                          │
│  Layer 1 — Core (required)               │
│  · Genre · Protagonist · Core conflict   │
│                                          │
│  Layer 2 — Deep (optional)               │
│  · World · POV · Theme · Reader · Length │
│                                          │
│  Layer 3 — Title Generation               │
│  · AI generates candidates · User picks  │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 2: Planning + Quality Gate          │
│                                          │
│  ① Generate 00-人物档案.md (characters)   │
│  ② Generate 01-大纲.md (outline)          │
│  ③ Generate 02-写作计划.json (plan)       │
│                                          │
│  ┌──── Quality Gate ────────────────┐    │
│  │ 5 dimensions (score 1-10 each)   │    │
│  │ Weighted foundationScore         │────┤── If < 8 → revise (up to 3 rounds)
│  │ Threshold: ≥ 8 to pass           │    │
│  └──────────────────────────────────┘    │
│                                          │
│  ④ Show summary + foundationScore         │
│  ⑤ User confirms → select writing mode   │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 3: Writing (fully automatic)        │
│                                          │
│  Serial Mode      Parallel Mode          │
│  ┌─────────┐   ┌──────────────────┐     │
│  │MainAgent│   │task(Ch 1-6)      │     │
│  │one by   │   │task(Ch 7-12)     │     │
│  │one      │   │task(Ch 13-18)    │     │
│  └─────────┘   └──────────────────┘     │
│                                          │
│  Per chapter: analyze → write(3K-5K)    │
│       → polish → word-count → summary   │
└──────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────┐
│ Phase 4: Auto Validation                  │
│  · Check file existence & word count     │
│  · Auto-rewrite failing chapters (≤3)    │
│  · All pass → status = "completed"       │
└──────────────────────────────────────────┘
     │
     ▼
    ✅ Manuscript complete
```

---

## Quality Gate

After planning (Phase 2), the system automatically scores the output across 5 dimensions. Full rubric in `references/flows/quality-gate.md`.

### Scoring Dimensions

| Dimension | Weight | 1-3 | 4-6 | 7-8 | 9-10 |
|:----------|:------|:----|:----|:----|:-----|
| World Consistency | 20% | Contradictions, broken logic | Mostly consistent, 1-2 gaps | Tight rules, no contradictions | Highly original, layered |
| Character Depth | 25% | Flat tools, no desire/arc | Motivated protagonist, flat side chars | Clear arcs, rich relationships | Complex as real people |
| Outline Feasibility | 20% | Chaotic layout, pacing gaps | Basic 3-act, some events missing | Clear structure, good suspense | Exquisite, foreshadowing planned |
| Plot Appeal | 20% | Bland conflict, no pull | Has conflict but feels generic | Tension builds, high stakes | Unique concept, page-turner |
| Character-Plot Fusion | 15% | Plot works with any cast | Some plot-for-plot's-sake | Plot driven by character choices | Character and plot mutually causal |

### Formula

```
foundationScore = World×0.20 + Character×0.25 + Outline×0.20
                + Plot×0.20 + Fusion×0.15
```

### Gate Rules

| Range | Result |
|:------|:-------|
| **≥ 8.0** | ✅ Pass. Update `02-写作计划.json` with scores, proceed to mode selection |
| **≥ 6.0 and < 8.0** | 🔄 Revise. Show dimension scores & suggestions, max **3 rounds** |
| **< 6.0** | 🔴 Insufficient. Recommend rethinking the core concept |

Example JSON record:

```json
{
  "foundationScore": 8.5,
  "foundationDetails": {
    "scores": {
      "worldConsistency": {"score": 8, "weight": 0.20, "reason": "Magic system cost mechanism is sound"},
      "characterDepth": {"score": 9, "weight": 0.25, "reason": "Protagonist's desire-fear conflict is well designed"},
      "outlineFeasibility": {"score": 8, "weight": 0.20, "reason": "Clear 3-act structure, suspense well distributed"},
      "plotAppeal": {"score": 9, "weight": 0.20, "reason": "Core twist makes you want to read on"},
      "characterPlotFusion": {"score": 8, "weight": 0.15, "reason": "Plot mostly driven by character choices"}
    },
    "weightedScore": 8.5,
    "retryCount": 0,
    "forceProceed": false
  }
}
```

---

## Batch Delegation: Sub-Agent Parallel Writing

For medium-to-long novels (≥20 chapters) or when the user selects `subagent-parallel` mode. Uses opencode's `task` tool under the hood.

### How It Works

```
Main Agent                       Sub-Agents
   │                                 │
   ├─ Shard: 5-8 chapters/batch      │
   │                                 │
   ├─ task(Ch 1-6) ─────────────────→ SubAgent A
   │                                 │  ├─ Ch 1: analyze→write→polish→check
   │                                 │  ├─ Ch 2: analyze→write→polish→check
   │                                 │  └─ ...
   ├─ task(Ch 7-12) ───────────────→ SubAgent B
   │                                 │  ├─ Ch 7: ...
   │                                 │  └─ ...
   ├─ task(Ch 13-18) ──────────────→ SubAgent C
   │                                 │  └─ ...
   │                                 │
   ├─ ← Collect all task results     │
   ├─ Global word-count verification  │
   └─ → Phase 4 Auto Validation      │
```

### Task Invocation

```markdown
task(
  description="Ch 1-6",
  prompt="(full self-contained instructions)",
  subagent_type="general"
)
```

- `description`: 3-5 word summary
- `prompt`: Complete instructions (sub-agents have no conversation context)
- `subagent_type`: Always `"general"`
- Multiple tasks can be launched in parallel in a single step

### Concurrency Safety

- Each sub-agent writes to non-overlapping files (`第XX章-*.md`)
- `02-写作计划.json` is indexed by `chapterNumber` — batches never conflict
- Filesystem isolation ensures no write contention

---

## Writing Mode Comparison

| Mode | Identifier | Mechanism | Best For |
|:-----|:-----------|:----------|:---------|
| 🐢 **Serial** | `serial` | Main agent writes one chapter at a time | ≤20 chapters / fine control needed |
| 🚀 **Sub-agent Parallel** | `subagent-parallel` | Parallel `task` sub-agents per batch | ≥20 chapters / speed preferred |
| 👥 **Agent Teams** | `agent-teams` | Claude Code team collaboration | Very long / complex multi-POV |

---

## Generated Project Layout

```
chinese-novelist/
├── user-preferences.json                # Cross-session preferences
│
└── {YYYYMMDD-HHmmss}-{Novel Name}/
    ├── 00-人物档案.md                    # Character profiles
    ├── 01-大纲.md                        # Chapter outline (7-column table)
    ├── 02-写作计划.json                  # Writing plan (incl. foundationScore)
    ├── 第01章-{Title}.md
    ├── 第02章-{Title}.md
    └── ...
```

### Writing Plan JSON Structure

```json
{
  "version": 1,
  "novelName": "Midnight Train",
  "projectPath": "./chinese-novelist/20260412-143000-midnight-train",
  "totalChapters": 20,
  "minWordsPerChapter": 3000,
  "status": "in_progress",
  "writingMode": "subagent-parallel",
  "foundationScore": 8.5,
  "foundationDetails": { ... },
  "chapters": [
    {
      "chapterNumber": 1,
      "title": "Last Train",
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

## Core Principles

| Principle | Description |
|:----------|:------------|
| 📖 **Show, don't tell** | Use action and dialogue; avoid direct exposition |
| ⚔️ **Conflict drives plot** | Every chapter needs conflict or a turning point |
| 🪝 **Hook every chapter end** | Each chapter must end with an unanswered question |
| 🔥 **First 20% must grab** | The opening must be compelling enough to keep reading |
| 🏗️ **Quality gate first** | Don't write on a weak foundation. Score ≥ 8 or revise |

---

## Skill File Structure

```
chinese-novelist/
├── SKILL.md                              # Skill definition (metadata + core flow)
├── README.md                             # English documentation
├── readme_cn.md                          # Chinese documentation
├── scripts/
│   └── check_chapter_wordcount.py        # Word count validation script
├── references/
│   ├── flows/                            # Phase flow instructions
│   │   ├── phase0-initialization.md      # Init & preference loading
│   │   ├── phase1-layer1-core.md         # Core Q&A
│   │   ├── phase1-layer2-customize.md    # Deep customization Q&A
│   │   ├── phase1-layer3-title.md        # Title generation
│   │   ├── phase2-planning.md            # Planning + quality gate
│   │   ├── quality-gate.md              # Scoring rubrics & retry logic
│   │   ├── phase3-writing.md             # Writing modes (serial/parallel/teams)
│   │   ├── phase4-validation.md          # Auto validation & rewrite
│   │   └── shared-infrastructure.md      # Shared systems
│   └── guides/                           # Writing guides
│       ├── chapter-guide.md              # Chapter writing guide
│       ├── chapter-template.md           # Chapter template
│       ├── character-building.md         # Character development
│       ├── character-template.md         # Character profile template
│       ├── content-expansion.md          # Content expansion techniques
│       ├── dialogue-writing.md           # Dialogue writing standards
│       ├── hook-techniques.md            # Hook & suspense techniques
│       ├── internet-memes-2025-2026.md   # Chinese internet meme DB
│       ├── outline-template.md           # Outline template
│       ├── plot-structures.md            # Plot structure templates
│       └── title-guide.md               # Title creation guide
```

---

## Reference Index

### Flow Documents

| Document | Purpose |
|:---------|:--------|
| `phase0-initialization.md` | Load preferences, detect incomplete projects, session resume |
| `phase1-layer1-core.md` | Q1-Q3: genre, protagonist, conflict |
| `phase1-layer2-customize.md` | Q4-Q8: world, POV, theme, length |
| `phase1-layer3-title.md` | Candidate title generation and user selection |
| `phase2-planning.md` | Characters → outline → writing plan → quality scoring |
| `quality-gate.md` | 5-dimension scoring rubric, gate logic, retry mechanics |
| `phase3-writing.md` | Serial / parallel / teams writing modes |
| `phase4-validation.md` | Auto word-count validation and rewrite |
| `shared-infrastructure.md` | Preferences, writing plan system, quality scoring system |

### Writing Guides

| Document | Purpose |
|:---------|:--------|
| `chapter-guide.md` | Opening techniques, Chinese prose craft, quality checklist |
| `hook-techniques.md` | 13 types of chapter-ending hooks |
| `character-building.md` | Character development techniques during writing |
| `dialogue-writing.md` | Dialogue rhythm and power dynamics |
| `plot-structures.md` | 3-act / 8-sequence / Hero's journey templates |
| `content-expansion.md` | Techniques for expanding under-length chapters |
| `outline-template.md` | 7-column chapter outline table template |
| `character-template.md` | Character profile template |
| `chapter-template.md` | Chapter file template |
| `title-guide.md` | Title creation techniques |
| `internet-memes-2025-2026.md` | Chinese internet meme database |

---

## Design Philosophy

### Create, Don't Fill

Traditional AI writing tools require the user to prompt every chapter. chinese-novelist is different: after receiving a seed concept in Phase 1, the AI autonomously plans character arcs, chapter hooks, and plot beats. The entire writing process runs without per-chapter user intervention.

### Don't Build on a Weak Foundation

Many novels stall midway because the opening wasn't thought through. The **Quality Gate** enforces planning quality with quantitative scoring before a single line of prose is written — world inconsistency, flat characters, pacing issues are all surfaced and fixed upfront.

### Let Humans Do Human Things

- **Machine's job**: outline planning, chapter writing, AI-tone cleanup, word-count validation, auto-fix
- **Human's job**: provide the creative seed, confirm story direction, fix low-scoring dimensions
- **Machine should NOT do**: decide what story you should write

---

## License

MIT
