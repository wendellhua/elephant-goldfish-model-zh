> **项目来源声明**
>
> 本项目原始版本来源：[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)（Apache License 2.0）。本仓库为其 fork：[wendellhua/elephant-goldfish-model-zh](https://github.com/wendellhua/elephant-goldfish-model-zh)。原版权归 Google LLC 所有（见各源文件头部的版权声明）。许可证全文见 [LICENSE](LICENSE)，未作任何修改。
>
> **中文化目的**：本中文化版本仅为方便中文学习、中文语境下阅读与使用而制作，属于非官方版本，与 Google 或原项目维护者无隶属或背书关系。译文由 AI 辅助生成，尚未经母语者逐句审校；如与英文原文有出入，以 [README.md](README.md)（英文原版）为准。
>
> **保留英文的内容**：智能体读取的指令与技能文件（`skills/`、`agents/`、各平台插件目录、`resources/`）、被打包或被工具读取的文档（`docs/*.md`、`TESTING.md`），以及贡献与政策文件（`AGENTS.md`、`CONTRIBUTING.md`、`AI_POLICY.md`）保持英文原文，以保证行为与测试结果不变。

<p align="center">
  <a href="https://egm.dev"><img src="docs/assets/readme-header.svg" width="480" height="116" alt="Elephant-Goldfish Model"></a>
</p>

<p align="center">用大象设计，用金鱼评审。</p>

<p align="center">
  <a href="#install">安装</a> &ensp;·&ensp;
  <a href="#try-your-first-design">快速开始</a> &ensp;·&ensp;
  <a href="docs/getting_started.md">文档</a> &ensp;·&ensp;
  <a href="https://egm.dev">官网</a>
</p>

<br>

带着上下文打磨想法，用全新的视角评审文档。EGM 是一个面向 AI 助手的开源插件。

**大象（Elephant）** 保存你的项目上下文，并起草规格说明。**金鱼（Goldfish）** 评审者只看文档及其引用的源材料，看不到之前的对话，帮助发现未说明的假设和盲点。**你** 在实现前做出架构上的取舍，并批准规格说明。

内置的设计起草与评审流程面向软件规格。对于其他类型的文档，请使用 `/egm-review-loop` 选择评审者与标准。引导（bootstrap）与漂移报告仅适用于软件代码库。

https://github.com/user-attachments/assets/93c799a2-10a3-4266-af02-eb79dd33a9a2

<a id="install"></a>
## 安装（Install）

选择你使用的编码智能体。请安装完整插件，以便技能能够读取评审者的提示词与文档标准。

### ChatGPT 与 Codex 桌面版

在桌面应用中打开[已发布的 EGM 插件](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357)并安装。该插件列表仅适用于桌面版。如需使用 Codex CLI，请执行下方的命令。

### Antigravity CLI

```sh
agy plugin install https://github.com/google/elephant-goldfish-model
```

如需在 **Antigravity 应用** 或 **Antigravity for IDEs**（Visual Studio Code 扩展）中安装，请运行 `/plugin`，或参阅[安装说明](docs/harnesses.md#antigravity-app-and-antigravity-for-ides)。

### Claude Code

```sh
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

### Codex CLI

```sh
codex plugin marketplace add google/elephant-goldfish-model
codex plugin add egm@egm
```

安装后请开启新会话。关于 **Claude Cowork** 与 **ChatGPT Work**，请参阅[设置指南](docs/harnesses.md)。

然后选择一个起点：

- **你已有设计文档、README 或 PR 计划：**[对照代码进行评审](#try-a-60-second-review-on-existing-code)。
- **你有想法，但还没有文档：**[编写你的第一份设计](#try-your-first-design)。

<a id="try-a-60-second-review-on-existing-code"></a>
## 用现有代码做一次一分钟审查（Try a 60-second review on existing code）

对照当前代码评审现有的设计文档、README 或 PR 计划。你无需编写新的规格说明。下方命令在 Antigravity（agy CLI）与 Claude Code 中使用 `/egm:` 前缀；在 Codex 中，请从技能选择器中选择对应的 EGM 技能。评审需要能够创建全新子智能体的会话，参阅[支持环境与验证限制](docs/harnesses.md#support-status--contributing-other-harnesses)。

<img src="skills/egm-review/assets/icon.svg" width="20" height="20" align="top" alt=""> **评审现有文档**

```text
/egm:egm-review docs/designs/webhooks.md
```

请使用你的设计文档路径，或保存为 Markdown 的 PR 计划路径。全新的评审者会检查设计本身、表述是否清晰、与代码是否吻合，以及实现计划。

评审分阶段进行。每个阶段都会把发现写入一份报告文件，第一份是 `zoom_out_report.md`，智能体会告诉你文件路径。阅读报告后，你可以选择进入下一阶段、先修改文档，或暂停评审。

<img src="skills/egm-drift-report/assets/icon.svg" width="20" height="20" align="top" alt=""> **检查漂移**

```text
/egm:egm-drift-report docs/designs/
```

智能体会把文件夹中的每份文档与当前源代码进行比较，并把差异写入一个带日期的文件，文件名为 `YYYY-MM-DD_DRIFT_REPORT.md`。对于每一处差异，由你决定更新文档还是更新代码。

<a id="try-your-first-design"></a>
## 试试你的第一个设计（Try your first design）

请在编码智能体中打开你的项目，选择一个需要做设计决策的功能。本例添加 webhook 投递：投递失败时应如何处理？同一事件被接收两次又该怎么办？

下方命令不带前缀。在 Antigravity（agy CLI）与 Claude Code 中，请加上 `/egm:` 前缀，例如 `/egm:egm-brainstorm`。在 agy CLI 1.4.10 中，不带前缀的名称会被补全为带前缀的命令（[#220](https://github.com/google/elephant-goldfish-model/issues/220)），但 1.4.8 不会（[#196](https://github.com/google/elephant-goldfish-model/issues/196)），因此请保留前缀。在 Codex 中，请从技能选择器中选择对应的 EGM 技能。头脑风暴与评审都需要能够创建全新子智能体的会话。

<img src="skills/egm-brainstorm/assets/icon.svg" width="20" height="20" align="top" alt=""> **探索想法**

```text
/egm-brainstorm Add webhook delivery to this project.
```

与智能体讨论需求与权衡。全新的评审者会质疑该方案，智能体会把商定的方向保存到 `concepts_brief.md`。请阅读该简报，确认它与你们的共识一致。然后选择继续起草、继续完善简报，或停止并留待以后再用。

<img src="skills/egm-draft/assets/icon.svg" width="20" height="20" align="top" alt=""> **起草规格说明**

```text
/egm-draft
```

智能体会把简报转换为 `design_draft.md`，每写完一节都会暂停，在对话中等待你的反馈。请先批准每一节或要求修改，再让智能体写下一节。

<img src="skills/egm-review/assets/icon.svg" width="20" height="20" align="top" alt=""> **评审草稿**

```text
/egm-review design_draft.md
```

使用智能体返回的草稿路径。

全新的评审者会检查设计本身、表述是否清晰、与代码是否吻合，以及实现计划。每个阶段都会把发现写入报告文件并等待你。由你选择要处理哪些发现，可以与智能体一起处理，也可以自己修改草稿。当你批准设计后，请让编码智能体去实现它。

关于包括把已批准规格保存到 `docs/designs/` 在内的完整流程，请参阅[工作流指南](docs/getting_started.md)。

## 工作原理

<table>
  <thead><tr><th align="left">角色</th><th align="left">上下文</th><th align="left">职责</th></tr></thead>
  <tbody>
    <tr valign="top"><td><strong>大象</strong></td><td>你的项目、需求与此前的决定</td><td>探索问题，起草规格说明。</td></tr>
    <tr valign="top"><td><strong>金鱼</strong></td><td>文档及其引用的源材料，不含此前的对话</td><td>找出未说明的假设、表述不清的需求与实现风险。</td></tr>
    <tr valign="top"><td><strong>你</strong></td><td>真正重要的目标与约束</td><td>权衡取舍，批准设计，并决定构建什么。</td></tr>
  </tbody>
</table>

金鱼评审需要全新的子智能体上下文。如果你的智能体无法创建它们，EGM 会停止评审。评审不能替代测试或人工判断。参阅[支持环境与验证限制](docs/harnesses.md#support-status--contributing-other-harnesses)。

## 选择技能

你可以在需要时使用任一技能，无需遵循完整流程。

<table>
  <thead><tr><th align="left">技能</th><th align="left">用途</th></tr></thead>
  <tbody>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-brainstorm/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-brainstorm/SKILL.md">头脑风暴</a></td><td>检验一个想法，并写出概念简报。</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-draft/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-draft/SKILL.md">起草</a></td><td>把简报或已有笔记转换为设计文档。</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-resolve/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-resolve/SKILL.md">处理</a></td><td>逐条处理评审发现，并就修改达成一致。</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-bootstrap/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-bootstrap/SKILL.md">初始化</a></td><td>为已有代码库创建或更新文档。</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-lite/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-lite/SKILL.md">轻量</a></td><td>快速完成小迭代、规格修订、重构与缺陷修复。</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-review/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-review/SKILL.md">评审</a></td><td>由全新的智能体分五个阶段评审设计。</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-review-loop/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-review-loop/SKILL.md">评审循环</a></td><td>为特定评审任务运行一组已配置的评审者。</td></tr>
    <tr valign="top"><td width="160" valign="top"><img src="skills/egm-drift-report/assets/icon.svg" width="20" height="20" alt="" align="top">&nbsp;<a href="skills/egm-drift-report/SKILL.md">漂移报告</a></td><td>比较已入库的文档与当前源代码。</td></tr>
  </tbody>
</table>

## 了解更多

- [入门指南](docs/getting_started.md)：工作流与项目结构。
- [设置](docs/harnesses.md)：安装方法、智能体能力与已知限制。
- [架构](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/architecture.md)：技能与评审者如何协同工作。
- [测试](https://github.com/google/elephant-goldfish-model/blob/main/TESTING.md)：检查项、执行记录与验证限制。
- [Dave Rensin 的原文](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874)：EGM 背后的思想。

## 参与贡献

初次接触 EGM？可以挑选一个[适合新手的 issue](https://github.com/google/elephant-goldfish-model/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22)。

请参阅[无障碍声明](https://github.com/google/elephant-goldfish-model/blob/main/ACCESSIBILITY.md)，了解无障碍目标、已知限制以及如何报告障碍。

关于 PR 请阅读[贡献指南](https://github.com/google/elephant-goldfish-model/blob/main/CONTRIBUTING.md)，报告缺陷请使用 [issues](https://github.com/google/elephant-goldfish-model/issues)，提问请使用 [discussions](https://github.com/google/elephant-goldfish-model/discussions)。

## 许可证

[Apache 2.0](LICENSE)。本项目不是 Google 官方支持的产品。
