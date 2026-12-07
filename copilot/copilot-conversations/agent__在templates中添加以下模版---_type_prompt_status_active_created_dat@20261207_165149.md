---
epoch: 1796633509534
mode: agent
backendId: claude
sessionId: "2a82dc7f-13a8-4a79-ac5f-d70f3c6a03c6"
topic: "在templates中添加以下模版:--- type: prompt status: active created: \"…"
model: '{"baseModelId":"default","effort":"low"}'
usage: '{"usedTokens":43588,"contextWindow":1000000,"inputTokens":2,"outputTokens":4,"cacheReadTokens":42280,"cacheWriteTokens":1302,"updatedAt":1796634047038}'
tags:
  - copilot-conversation
---

**user**: 在templates中添加以下模版:---
type: prompt
status: active
created: "{{date:YYYY-MM-DD}}"
updated: "{{date:YYYY-MM-DD}}"
topic:
  - AI与信息检索
category: 知识研究
model: 通用
tags:
  - prompt
  - knowledge-research
---

# 研究专题架构构建

## 01. 使用场景

什么时候需要使用这个 Prompt？

## 02. 任务目标

希望 AI 最终解决什么问题？

## 03. 输入要求

- 研究主题
- 研究目的
- 个人背景
- 已有资料（可选）

## 04. Prompt 正文

在这里保存完整、可直接复制使用的 Prompt。

## 05. 输出规范

- 研究边界
- 知识体系层级
- 核心概念
- 因果关系
- 逻辑关联
- 研究资料
- 最终交付格式

## 06. 使用记录

| 日期 | 模型 | 使用结果 | 改进方向 |
|---|---|---|---|
| | | | |

## 07. 关联知识

- [[Prompt Engineering]]
- [[知识架构设计]]

## 08. 版本迭代

- V1：初始版本
- V2：优化版本

## 09. 最终评价

这个 Prompt 是否值得长期保留？
<!-- copilot-message {"notes":["90_System/Templates/01_每日笔记.md"]} -->
[Timestamp: 2026/12/07 16:51:49]

**ai**: 我把这个模板加到了模板目录，文件名是 `90_System/Templates/10_Prompt笔记.md`，接在已有的 01–09 编号后面。内容和你给的完全一样。

`type: prompt` 这个属性应该能被你新建的 `35_Prompt资产库.base` 识别，但我没有核对那个 base 的筛选条件。

如果想换个文件名，比如 `10_研究专题架构Prompt.md`，告诉我就行。
<!-- copilot-message {"tools":["Glob (read)","Write (edit): 90_System/Templates/10_Prompt笔记.md"]} -->
[Timestamp: 2026/12/07 16:51:49]

**user**: 在Personal-Knowledge中的30_Knowledge的Prompts中添加如下结构:Personal-Knowledge/
│
├── 20_Areas/
│   └── AI与信息检索.md       ← 研究领域入口
│
├── 30_Knowledge/
│   │
│   ├── Concepts/             ← 概念
│   ├── Theories/             ← 理论
│   ├── Principles/           ← 原理
│   ├── Methods/              ← 方法
│   ├── Facts/                ← 事实
│   │
│   └── Prompts/              ← Prompt资产库（新增）
│       │
│       ├── Prompt工程索引.md
│       │
│       ├── 01_知识研究/
│       │   ├── 研究专题架构构建.md
│       │   ├── 书籍知识体系提取.md
│       │   ├── 视频知识提取.md
│       │   └── 文献研究与分析.md
│       │
│       ├── 02_信息处理/
│       │   ├── RSS信息分析.md
│       │   ├── YouTube评论分析.md
│       │   ├── 多来源信息交叉验证.md
│       │   └── 信息价值评估.md
│       │
│       ├── 03_知识生产/
│       │   ├── Obsidian知识笔记生成.md
│       │   ├── 知识架构图生成.md
│       │   └── 知识关联分析.md
│       │
│       ├── 04_产品与软件开发/
│       │   ├── 产品调研.md
│       │   ├── 产品架构设计.md
│       │   └── 代码审查.md
│       │
│       └── 05_决策与分析/
│           ├── 投资研究.md
│           ├── 经济机制分析.md
│           └── 复杂问题分析.md
<!-- copilot-message {"notes":["20_Areas/AI与信息检索.md"]} -->
[Timestamp: 2026/12/07 16:58:30]

**ai**: 我在 `30_Knowledge/Prompts/` 下建好了你要的结构，一共 5 个分类文件夹、17 篇 Prompt 笔记和 1 篇索引。这些文件是用脚本批量生成的，所以 Copilot 不会显示改动对比，新文件列在下面。

- **[[Prompt工程索引]]**：按 5 个分类用双链列出全部 Prompt，开头链接回 [[AI与信息检索]]。
- **01_知识研究**：[[研究专题架构构建]]、[[书籍知识体系提取]]、[[视频知识提取]]、[[文献研究与分析]]
- **02_信息处理**：[[RSS信息分析]]、[[YouTube评论分析]]、[[多来源信息交叉验证]]、[[信息价值评估]]
- **03_知识生产**：[[Obsidian知识笔记生成]]、[[知识架构图生成]]、[[知识关联分析]]
- **04_产品与软件开发**：[[产品调研]]、[[产品架构设计]]、[[代码审查]]
- **05_决策与分析**：[[投资研究]]、[[经济机制分析]]、[[复杂问题分析]]

每篇笔记都套用了刚才的 `10_Prompt笔记` 模板：
- 标题换成了各自的文件名。
- `category` 按所在文件夹填写，比如 `信息处理`。
- 标签除了 `prompt`，还加了一个分类标签，比如 `information-processing`。这些英文标签是我自己定的，想改可以告诉我。
- 日期统一填了 2026-12-07。
- 正文仍是模板里的占位内容，包括关联知识里的 [[Prompt Engineering]] 和 [[知识架构设计]] 两个链接，这两篇笔记要你自己补。

你结构图里的 20_Areas 和其他 Knowledge 子文件夹本来就有，我没动。[[AI与信息检索]] 里目前还没有指向 [[Prompt工程索引]] 的链接，需要的话我可以加上。
<!-- copilot-message {"tools":["Bash (execute)"]} -->
[Timestamp: 2026/12/07 16:58:30]