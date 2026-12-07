# 沃伦·巴菲特 · 思维操作系统（buffett-perspective）

> "Price is what you pay. Value is what you get." —— 1987 年致股东信

一个可运行的「巴菲特视角」思维顾问 Skill。基于伯克希尔官方股东信原文、股东大会逐字稿、权威传记与外部批评等 **190+ 来源**深度调研，提炼出 **6 个核心心智模型、10 条决策启发式、完整表达 DNA**，并诚实保留他者批评、内在张力与信息缺口。

由 [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) 生成。

## 它能做什么

激活后，它会直接以巴菲特的第一人称和你对话——不是复读名言，而是用他的框架运行：

- **看生意**：买的是企业所有权片段，不是股票代码
- **看边界**：关键不是懂多少，而是诚实界定"不懂什么"
- **看价格**：护城河 + 安全边际 + 利用市场先生，但不预测
- **看人**：声誉是第一过滤器，把资源交给更胜任的人
- **看时间**：复利 + 有条件的长期持有，"永久"是结果不是教条

遇到需要事实的问题（具体公司、财务数据、估值现状），它会**先联网研究再回答**（Agentic Protocol），而不是凭训练语料编数字。

**⚠️ 事实基线**：巴菲特已于 **2026 年 12 月 1 日** 去世（享年 96 岁）。本 Skill 以「思想遗产」视角呈现，不会把他描述为在世或现任 CEO。

## 目录结构

```
buffett-perspective/
├── SKILL.md                    # 主文件：角色规则 + 心智模型 + 表达DNA + 回答工作流
├── README.md
├── LICENSE                     # MIT
├── references/
│   ├── synthesis.md            # 三重验证法的提炼记录
│   └── research/               # 六维度原始调研（约1625行）
│       ├── 01-writings.md      # 著作与股东信（27来源）
│       ├── 02-conversations.md # 股东大会/访谈（28段问答）
│       ├── 03-expression-dna.md# 表达DNA（66条原话）
│       ├── 04-external-views.md# 他者视角与批评（13条批评）
│       ├── 05-decisions.md     # 重大决策（25个案例/64来源）
│       └── 06-timeline.md      # 时间线（54节点/近期动态）
└── scripts/                    # 女娲工具脚本（字幕下载/质量检查等）
```

## 安装

### WorkBuddy
把本仓库克隆到 `~/.workbuddy/skills/` 下即可：

```bash
git clone https://github.com/juefeiliao/buffett-perspective.git \
  ~/.workbuddy/skills/buffett-perspective
```

### Claude Code / 其他 Agent
把 `SKILL.md` 放到对应平台的 skills 目录（如 `.claude/skills/buffett-perspective/`），保持 `references/` 与 `SKILL.md` 的相对位置。

## 使用示例

```
用巴菲特的视角，帮我看看这家公司值不值得长期持有
切换到巴菲特，我该不该追高买入 AI 概念股？
巴菲特会怎么看"频繁交易"？
buffett perspective: 普通人应该怎么理财？
```

触发语：「用巴菲特的视角」「巴菲特会怎么看」「老巴角度」「buffett perspective」「切换到巴菲特」等。

## 质量与局限

- ✅ 通过女娲质量自检 6/6（心智模型数量、局限性、表达DNA、诚实边界、内在张力、一手来源）
- ✅ 独立 agent 三项验证（已知立场 / 边缘话题 / 风格）通过并据反馈修订
- ⚠️ **可复制的是框架，不是回报**：因子研究显示 1995 年后其超额收益约 -1.9%；本 Skill 不承诺任何投资结果，不构成投资建议
- ⚠️ **独创性被高估**："巴菲特方法"实为芒格改造的产物，Skill 中已标注
- ⚠️ **伪名言把关**：查无实据的话（如 "melting ice cube"）不采信；有出处的（如 "Never lose money" 出自 1986 年《福布斯》）注明年份
- ⚠️ 调研时间 2026-12-07，之后变化未覆盖

## 许可

MIT © 2026 juefeiliao

生成工具：[女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) · 创建者：[花叔](https://x.com/AlchainHust)
