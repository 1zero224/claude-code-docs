# Claude Code 模型配置

您可以选择 Claude Code 使用的 Claude 模型，并可以随时切换。本文介绍了在终端和 Claude Desktop 中切换模型的最快方法。

## 在终端中切换模型

1. 运行 `claude` 启动会话。

2. 输入 `/model` 并按 **Enter** 打开模型选择器。

3. 突出显示一个模型，然后按 **Enter** 切换并将其保存为默认值，或按 **s** 仅为此会话切换。

**注意：**要检查您正在使用的模型，请运行 `/status`。

## 在 Claude Desktop 中切换模型

在“Code”选项卡中，从提示框下方的模型选择器中选择一个模型。您也可以在会话期间更改它。

## 设置模型的更多方法

有关模型别名、`--model` 标志、环境变量和设置文件，请参阅 Claude Code 文档中的 **[模型配置](https://code.claude.com/docs/en/model-config)**。

如果您在 shell 配置文件（如 `~/.zshrc` 或 `~/.bashrc`）中设置了 `ANTHROPIC_MODEL`，新的终端会话将在该模型上启动，而不是使用 `/model` 保存的默认值。要使用保存的默认值，请删除该行并打开新的终端窗口。