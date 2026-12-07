# OpenAI 专用技能源

`skills/egm-in-chat/` 为现有的 EGM OpenAI 插件提供文档工作流。它没有单独的清单（manifest）、身份标识或发布归档。

为 ChatGPT 网页版和桌面版构建同一个包：

```sh
python3 scripts/pack_plugin.py --target openai --output /tmp/egm-chatgpt
```

打包器会将此技能放在 `skills/egm-in-chat/` 中，与 `egm-openai.zip` 中的八个标准 EGM 技能并列，共计九个 OpenAI 技能。Claude 归档以及基于仓库的编码 harness 安装包含八个技能。

v0.2.0 同时包含用于小型仓库工程任务的 `egm-lite` 和用于文档工作的 `egm-in-chat`。Engineering Lite 会检查其当前阶段所需的工具；其 Goldfish 评审仍需要隔离的子智能体。

`egm-in-chat` 使用同上下文评审（same-context critique）。完整工作流会在启动前检查当前对话可用的工具；独立评审则需要经过验证的隔离子智能体。请参阅[设计文档](../docs/designs/egm_chat.md)和[测试说明](../docs/codex.md#test-a-local-package)。
