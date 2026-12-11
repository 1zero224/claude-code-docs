# Claude Cowork 中的 Dispatch 发生了什么

Dispatch 是一项有限的测试版功能，让你可以从手机向 Claude 发送消息，并在计算机上执行任务。Dispatch 已停用。本文介绍如何保留你的 Dispatch 记忆和聊天记录、哪些功能已停止，以及接下来在哪里工作。

## 保留你的记忆和聊天记录

在 Dispatch 中出现通知后的至少 30 天内，你可以将 Dispatch 数据复制到项目、下载数据或两者兼有，具体取决于你的计划和组织的限制。这两个选项都不会更改或删除 Dispatch 中的数据，你的记忆和聊天记录不会移动，除非你选择移动它们。

复制或下载 Dispatch 数据：

1. 在你用于 Dispatch 的计算机上打开 Claude Desktop，并登录到同一个 Claude 账户。

2. 转到**设置 > Desktop 应用**，找到 **Dispatch 即将停用**卡片。

3. 点击“复制到项目”或“下载文件”。

两个选项都保留相同的三项内容：你的 Dispatch 记忆、聊天历史记录和计划任务列表。

- **复制到项目（Pro、Max 和 Ultra 计划）：**创建一个名为“Claude Dispatch”的私有项目。这会将你计算机中的数据上传到你的 Claude 账户。你不需要已经拥有新版本的项目。复制会为你启用它，这可能需要几分钟。

- **下载文件（所有计划，除了应用了 HIPAA 配置的组织）：**将 zip 文件保存到你的“下载”文件夹。

在 Team、Enterprise 和 Free 计划上，以及对于具有零数据保留或其他合规限制的账户，只有“下载文件”可用。应用了 HIPAA 配置的组织无法使用任何一个选项。

两个选项在**设置 > Desktop 应用**中至少保留 30 天，从通知出现之后开始计算。

## 复制到项目时会发生什么

- **记忆：**你的偏好设置、正在进行的工作和 Claude 保留的笔记会被复制到项目的记忆和库中。超过 100 KB 的笔记仅进入库中。

- **聊天历史记录：**你的聊天历史记录作为文件添加到项目的库中，Claude 可以读取，这样你可以从中断的地方继续。很长的聊天会保留最新的消息，复制时最多 20 MiB，下载时最多 64 MiB。

- **计划任务：**一个文件列出每个任务的功能、运行时间和使用的文件夹。一次性任务不会被列出。该文件仅是一个列表，不会运行任务。

## 你的数据保留在哪里

移除这些选项后，你计算机上的 Dispatch 文件仍会保留在那里，但你无法从 Claude Desktop 复制或下载它们。

要找到它们，在 macOS 上打开 ~/Library/Application Support/Claude，或在 Linux 上打开 ~/.config/Claude，然后打开 local-agent-mode-sessions 文件夹。在 Windows 上，搜索 local-agent-mode-sessions。在该文件夹内，打开以你的账户 ID 命名的文件夹，然后打开以你的组织 ID 命名的文件夹，再打开 agent 文件夹。你的记忆笔记在 memory 中，你的聊天日志是以 local_ditto_ 开头的文件夹中的原始文件。复制这些文件，而不是移动或删除它们。你的计划任务列表通常不在此文件夹中。

## Dispatch 关闭时会停止什么

- 你无法向 Dispatch 发送消息或配对新手机。

- Dispatch 通知停止。

- 你在 Dispatch 中创建的计划任务如果仍在你的计算机上，当 Dispatch 对你的账户关闭时会停止运行。已经移到云端的任务会继续运行，所以在设置新任务之前请检查你的计划任务。在**[在 Claude Cowork 中安排定期任务](https://support.claude.com/en/articles/13854387)**中了解更多信息。

- Dispatch 不再出现在 Claude Desktop 或网页中。

- 在 Claude Mobile 中，如果你有聊天历史记录，Dispatch 标签页变为只读。你现在可以在那里阅读过去的聊天，所以请保存你想保留的内容。

## 接下来在哪里工作

- **项目（测试版）：**新版本的项目正在逐步推出。如果你已有项目，请启动一个项目来继续你的工作。你可以从手机向 Claude 发送消息，Claude 可以在你的计算机处于唤醒和连接状态时处理计算机上的文件。要使用你的文件，请连接你计算机上的一个文件夹，然后要求 Claude 在那里运行一个线程。在**[什么是项目？](https://support.claude.com/en/articles/9517075-what-are-projects#h_e9fb2a161e)**中了解更多信息。

- **在云中进行 Cowork：**在网页、Claude Desktop 或 Claude Mobile 中启动任务，Claude 即使在你的计算机关闭时也会继续工作。每个任务都是独立的会话。使用你计算机上的文件、应用或浏览器的任务需要 Claude Desktop 打开。当你在 Claude Mobile 中启动任务时，你可以在“设备”下选择你的计算机，Claude 会在使用文件夹前询问。你的计算机必须处于唤醒状态且 Claude Desktop 已打开。在 Team 和 Enterprise 计划上，还必须为你的组织启用计算机访问权限（也称为远程控制）。应用了 HIPAA 配置的组织无法使用云中的 Cowork。在**[在网页、桌面和移动设备上使用 Claude Cowork](https://support.claude.com/en/articles/15520349)** 中了解更多信息。

- **Claude Code：**Claude Code 的远程控制不受此更改的影响。

**注意：**项目和 Cowork 在功能上与 Dispatch 不完全相同。