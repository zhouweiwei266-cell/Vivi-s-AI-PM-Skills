# Vivi's AI PM Skills Collection

一套完整的 Claude Code Skills，专为 AI 产品经理设计。这些 skills 涵盖了从产品分析、简历优化、面试备战到行业洞察的全流程工具。

## 核心 Skills

### 1. AI 行业热点深度分析引擎
**ai-industry-insight-analyzer**

从官方渠道 + 科技媒体交叉验证，对 AI 行业热点进行深度拆解和洞察分析。

**触发关键词**：
- "分析XX热点"、"深度分析XX"、"XX事件分析"
- "帮我研究XX"、"XX技术深度解读"
- "行业热点分析"、"AI资讯分析"

**核心能力**：
- 多源信息采集（官方渠道 + 科技媒体）
- 交叉验证分析
- 深度洞察提炼（技术、商业、行业三维度）
- 多格式输出（Markdown/HTML/Obsidian）

---

### 2. AI 产品逆向工程拆解引擎
**ai-product-teardown**

系统性深度拆解 AI 产品，从市场分析到基础数据层的六层逆向拆解。

**触发关键词**：
- "拆解XX产品"、"分析XX产品"、"XX产品怎么做的"
- "帮我拆一下XX"、"竞品分析"、"产品拆解"

---

### 3. AI 产品经理简历撰写与优化
**ai-pm-resume-writer** / **ai-pm-resume-writer-main**

全流程简历撰写、诊断、优化和 JD 适配工具。

**触发关键词**：
- "帮我写简历"、"优化简历"、"简历怎么写"
- "改简历"、"简历诊断"、"针对这个JD调简历"

**覆盖范围**：15-40k 全薪资段

---

### 4. AI 产品经理面试诊断与备战
**ai-pm-interview-diagnosis**

面试录音/文字转写的诊断分析到目标 JD 对齐的全场景面试准备。

**触发关键词**：
- "面试诊断"、"面试复盘"、"面试录音分析"
- "帮我看看面试"、"面试哪里有问题"
- "准备面试"、"模拟面试"

---

### 5. AI 产品灵感挖掘引擎
**product-insight-miner**

从小红书、X(Twitter)、Reddit 三平台采集用户痛点和需求信号，生成可视化 HTML 洞察报告。

**触发关键词**：
- "挖掘产品灵感"、"看看用户在抱怨什么"
- "痛点挖掘"、"需求发现"、"市场调研"
- "帮我搜一下用户反馈"

---

### 6. 一对一自适应学习引擎
**interactive-learning**

基于 Bloom 2 Sigma 理论的自适应学习工具。

**触发关键词**：
- "我想学X"、"我想了解X"、"给我讲解一下X"
- "帮我理解X"、"X是什么"、"教我X"

---

### 7. 48小时领域加速学习引擎
**48h-accelerated-learning**

基于"关键问题驱动"方法论，快速建立任意领域的认知全景图。

**触发关键词**：
- "我想快速搞懂XX"、"48小时学会XX"
- "快速入门XX"、"加速学习XX"
- "帮我速成XX"

---

### 8. AI Agent 产品 PRD 撰写工具
**ai-agent-prd-writer**

AI 产品 PRD 全流程撰写工具，覆盖所有类型的 AI 产品。

**触发关键词**：
- "帮我写PRD"、"写需求文档"、"梳理产品需求"
- "功能设计文档"、"帮我做产品设计"

---

### 9. 面向 AI 编程 Agent 的产品规范撰写
**vibe-prd-writer**

从调研报告出发，产出可直接喂给 Cursor/Claude Code 等 AI 编程 Agent 执行的 MD 项目规范。

**触发关键词**：
- "写给AI的PRD"、"vibe coding的PRD"
- "给编程Agent的规范"、"帮我从调研出发设计产品"
- "做一个最小MVP"、"帮我写项目规范"

---

### 10. 对话沉淀到 Obsidian 知识库
**obsidian-knowledge-saver**

自动将对话内容结构化沉淀到 Obsidian 本地知识库。

**触发关键词**：
- "帮我沉淀"、"沉淀到知识库"、"存到知识库"
- "帮我整理到ob"、"写入obsidian"、"记到笔记里"

---

## 安装方式

### 方式 1：自动安装（推荐）

这些 skills 已经集成到 Claude Code 中，直接使用即可。

### 方式 2：手动安装

1. 克隆本仓库：
```bash
git clone https://github.com/zhouweiwei266-cell/Vivi-s-AI-PM-Skills.git
```

2. 复制 skills 到 Claude Code 目录：
```bash
cp -r Vivi-s-AI-PM-Skills/* ~/.claude/skills/
```

3. 重启 Claude Code 即可使用

---

## 使用示例

### 示例 1：分析 MiniMax 2.7 发布

```
帮我分析一下 MiniMax 2.7 发布资讯
```

系统会自动触发 `ai-industry-insight-analyzer`，进行：
- 重点内容快速抓取
- 多源信息采集
- 交叉验证分析
- 深度洞察提炼

### 示例 2：拆解 Claude 产品

```
帮我拆解一下 Claude 产品
```

系统会自动触发 `ai-product-teardown`，进行系统性的产品拆解。

### 示例 3：优化简历

```
帮我优化这份简历，针对这个 AI PM 岗位
```

系统会自动触发 `ai-pm-resume-writer`，进行简历诊断和优化。

---

## 技术栈

- **Claude Code** - 基础平台
- **Claude API** - 核心 AI 能力
- **WebSearch/WebFetch** - 信息采集
- **Markdown/HTML** - 输出格式

---

## 贡献指南

欢迎提交 Issue 和 Pull Request 来改进这些 skills。

---

## 许可证

MIT License

---

## 联系方式

- GitHub: [@zhouweiwei266-cell](https://github.com/zhouweiwei266-cell)
- 邮箱: zhouweiwei266@gmail.com

---

**最后更新**: 2026-03-22

🚀 Happy Analyzing!
