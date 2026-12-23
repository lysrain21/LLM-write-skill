# zh-write-skill：中文写作与去 AI 味 Skill

用于约束大模型的中文文章写作与文本润色。从零写文章时保证结构逻辑清晰、表达地道克制，润色旧稿时去除 AI 味、翻译腔、黑话造词、防御性声明和破折号滥用，同时严格保留原文事实与确定程度。

本仓库基于 [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) 改造精简，定位为单文件、轻量、写改两用的中文写作规范。

## 核心规则一览

- **事实与确定程度保真**：不编造数据、来源或经历，不把“可能”改成“确定”，不把“计划”改成“已完成”。
- **术语纪律**：不造词、少黑话、少英文。专业概念只用学术界或工业界可信材料中的标准术语，除公认专有名词或首次消歧外不在中文句中夹杂英文。
- **零防御性声明**：删除“不要误会，我并不是说……”“当然这并不意味着……”等叠甲与找补语句，真实适用边界直接作为客观前提陈述。
- **明线与暗线分离**：正文内部沿 What → Why → How 暗线讲透讲细；大标题和小标题作为明线，单独抽出来是一条连贯、有逻辑的故事，禁止把“是什么 / 为什么 / 怎么做”直接当模板标题。
- **中文美感与朗读检验**：参考王小波《我的师承》，追求纯正现代白话的韵律与克制，逐句默念清理打结、拗口与粗糙口癖。
- **高频 AI 病灶清理**：精简为 11 条核心检查点，默认禁用破折号（`——`），重点清理假对比、凑数三段式、宏大开头、意义拔高、层叠“的”、“进行+动词”、被字句堆叠和套话收尾。
- **视觉呈现与交付协同**：配图单独抽离正文必须能看懂逻辑与用意；架构图、机制图、流程图与框架图委托 [FigGenie-paper-diagram-skill](https://github.com/Sleepy-Avacado/FigGenie-paper-diagram-skill) 绘制；轻量网页汇报、方案总结及统计数据图表委托 [html-report-stable-base](https://github.com/Lucas-Fong/html-report-stable-base) 直出 HTML 报告。

完整规范见 [SKILL.md](SKILL.md)。

## 安装

### 1. 安装本 Skill

通过 `skills` CLI 安装：

```bash
npx skills add https://github.com/lysrain21/LLM-write-skill.git
```

或直接克隆到本地 skills 目录（以 Claude Code / Antigravity 为例）：

```bash
# Claude Code
git clone https://github.com/lysrain21/LLM-write-skill.git ~/.claude/skills/zh-write-skill

# Antigravity（全局）
git clone https://github.com/lysrain21/LLM-write-skill.git ~/.gemini/config/skills/zh-write-skill
```

### 2. 可选：配套安装配图 Skill（FigGenie）

如果文章需要生成顶会风格的架构图、机制图或流程图，建议一并安装 `figgenie-paper-diagram`：

```bash
npx -y skills add Sleepy-Avacado/FigGenie-paper-diagram-skill --skill figgenie-paper-diagram
```

未安装或缺少运行依赖（如 Python 3 / Chromium）时，本 Skill 会在正文对应位置输出结构化配图说明（论点、组件、主路径与图注草稿），方便后续补图。

### 3. 可选：配套安装轻量 HTML 报告 Skill（html-report-stable-base）

如果希望把文章、调研总结或项目复盘直接输出为可阅览、可在浏览器微调样式的 HTML 报告（默认长屏单页，支持 16:9 演示模式与 ECharts 统计图表），建议一并安装 `html-report-stable-base`：

```bash
npx -y skills add Lucas-Fong/html-report-stable-base
```

未安装或无法运行时，本 Skill 会直接交付干净的 Markdown 正文，不阻断流程。

## 使用示例

从零写作：

```text
请按 zh-write-skill 的规范，写一篇解释 KV Cache 的中文技术文章，面向刚入门大模型推理的工程师。
```

轻量直出 HTML 报告：

```text
请按 zh-write-skill 的规范把这份项目复盘整理成中文报告，并用 html-report-stable-base 输出成可浏览的单页 HTML。
```

润色文本或文件：

```text
请用 zh-write-skill 润色 draft.md 的正文，保留其中的代码块和表格。
```

## 验证与结构保护

润色已有 Markdown 文件后，可以用内置脚本检查 frontmatter、代码块、行内代码、标题层级、链接目标与表格是否保持完整：

```bash
python3 tests/check_structure.py /path/to/original.md /path/to/edited.md
```

## 来源与许可

- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)：事实保真优先级、中文去 AI 味检查点及结构保护脚本的基础来源。
- [Sleepy-Avacado/FigGenie-paper-diagram-skill](https://github.com/Sleepy-Avacado/FigGenie-paper-diagram-skill)：架构图、机制图与框架图的配套绘制 Skill。
- [Lucas-Fong/html-report-stable-base](https://github.com/Lucas-Fong/html-report-stable-base)：轻量长屏单页 HTML 报告、16:9 演示与统计数据图表的配套交付 Skill。
- 王小波《我的师承》（[爱思想原文](https://www.aisixiang.com/data/37089.html)）：现代汉语纯正白话与朗读韵律的审美参考。

遵循仓库中的 [MIT License](LICENSE)。
