# 在 Claude Cowork 中从任何地方分配任务

**重要提示：**Dispatch 正在停用。它将分阶段为账户关闭，在为您的账户关闭前七天，您会在 Dispatch 中看到通知。在它关闭之前，您可以继续使用 Dispatch。您的记忆和聊天记录不会移动，除非您选择移动它们。要保留您的记忆和聊天记录，请参阅下方的 **[保存您的 Dispatch 数据并选择下一步工作地点](#h_200467ec94)**。

Claude Cowork 为您提供一个持续的 Claude 对话，您可以从手机或桌面访问。使用 Dispatch，您可以从手机向 Claude 发送消息，让它在桌面计算机上工作，使用您的本地文件、连接器、插件和应用，然后返回完成的工作。

Dispatch 在您的桌面上运行任务，因此当 Claude 工作时，您的计算机需要处于唤醒状态且 Claude Desktop 应用处于打开状态。这与云会话不同，云会话在 Anthropic 的服务器上运行，即使您的计算机关闭也会继续工作。有关 Cowork 在各个平台上的运行位置，请参阅 **[在网络、桌面和移动设备上使用 Claude Cowork](https://support.claude.com/en/articles/15520349)**。

## 可用性

Dispatch 在某些 Pro、Max、Ultra 和 Team 计划中处于有限测试版，不适用于新用户。对于应用了 HIPAA 配置的 Claude Code（本地模式）和 Cowork（本地模式）的组织，Dispatch 不可用。如果您已经使用 Dispatch，可以继续使用它直到它为您的账户关闭，本文将在此之前适用。它需要 Claude Desktop 应用和 Claude 移动应用。如果您在 Cowork 侧边栏中看不到 Dispatch，请改用云中的 Cowork。

新的 Claude 体验（结合了聊天和 Cowork）在 Pro、Max 和 Ultra 计划上可用。在 Team 和 Enterprise 计划上，当 **聊天和 Cowork 统一**打开时可用。如果您的消息框不再显示 “聊天”和 “Cowork” 选项，您拥有新体验，本文中的某些步骤可能看起来不同。在 **[Claude Cowork 和聊天是一个 Claude](https://support.claude.com/en/articles/16761823)** 中了解更多信息。

---

## 保存您的 Dispatch 数据并选择下一步工作地点

Dispatch 分阶段关闭，因此您的账户可能比其他人的账户更早或更晚关闭。在网络和 Claude Mobile 上，通知会指向 Claude Desktop，您可以在那里保留您的记忆和聊天记录。

### 保留您的记忆和聊天记录

您的记忆和聊天记录不会移动，除非您选择移动它们。通知出现后，您可以将 Dispatch 数据复制到项目、下载或两者兼有，具体取决于您的计划和组织的限制。这两个选项都不会更改或删除 Dispatch 中的数据。

要复制或下载 Dispatch 数据：

1. 在您与 Dispatch 一起使用的计算机上打开 Claude Desktop，并登录到同一个 Claude 账户。

2. 在 Dispatch 中找到通知，或转到 **设置 > Desktop 应用**并找到 **Dispatch 即将停用**卡片。

3. 点击 “复制到项目”或 “下载文件。”

两个选项都保留相同的三项内容：您的 Dispatch 记忆、您的聊天历史记录和您的计划任务列表。

- **复制到项目（Pro、Max 和 Ultra 计划）：**创建一个名为 “Claude Dispatch” 的私有项目。这会将您计算机中的数据上传到您的 Claude 账户。您不需要已经拥有新版本的项目。复制会为您打开它，这可能需要几分钟。

- **下载文件（所有计划，除了应用了 HIPAA 配置的组织）：**将 zip 文件保存到您的“下载”文件夹。

在 Team、Enterprise 和 Free 计划上，以及对于具有零数据保留或其他合规限制的账户，只有 “下载文件”可用。应用了 HIPAA 配置的组织无法使用任何一个选项。

两个选项在通知出现后至少 30 天内保留在 **设置 > Desktop 应用**中。

### 复制到项目时会发生什么

- **记忆：**您的偏好设置、您的进行中的工作以及 Claude 保留的笔记会被复制到项目的记忆和库中。超过 100 KB 的笔记仅进入库。

- **聊天历史记录：**您的聊天历史记录作为文件添加到项目的库中，Claude 可以读取，因此您可以从中断的地方继续。很长的聊天会保留最新的消息，复制时最多 20 MiB，下载时最多 64 MiB。

- **计划任务：**一个文件列出每个任务的功能、运行时间以及它使用的文件夹。一次性任务不会列出。该文件仅是一个列表，因此不会运行任务。

## 您的数据保留的位置

删除这些选项后，您计算机上的 Dispatch 文件会保留在那里，但您无法从 Claude Desktop 复制或下载它们。

要找到它们，在 macOS 上打开 ~/Library/Application Support/Claude，或在 Linux 上打开 ~/.config/Claude，然后打开 local-agent-mode-sessions 文件夹。在 Windows 上，搜索 local-agent-mode-sessions。在该文件夹内，打开以您的账户 ID 命名的文件夹，然后打开以您的组织 ID 命名的文件夹，然后打开 agent。您的记忆笔记在 memory 中，您的聊天日志是 local_ditto_ 开头的文件夹中的原始文件。复制文件而不是移动或删除它们。您的计划任务列表通常不在此文件夹中。

### Dispatch 关闭时会停止什么

- 您无法向 Dispatch 发送消息或配对新手机。

- Dispatch 通知停止。

- 您在 Dispatch 中创建的仍在您计算机上的计划任务在 Dispatch 为您的账户关闭时停止运行。已经移到云的任务会继续运行，因此在再次设置任务之前检查您的计划任务。在 **[在 Claude Cowork 中安排定期任务](https://support.claude.com/en/articles/13854387)**中了解更多信息。

- Dispatch 不再出现在 Claude Desktop 或网络上。

- 在 Claude Mobile 中，如果您有聊天历史记录，Dispatch 标签页变为只读。您现在可以在那里阅读过去的聊天，所以保存您想保留的内容。

### 下一步工作地点

- **项目（测试版）：**新版本的项目正在逐步推出。如果您有它，启动一个项目以继续您的工作。您可以从手机向 Claude 发送消息，当 Claude 处于唤醒状态并连接时，Claude 可以处理您计算机上的文件。要使用您的文件，连接您计算机上的文件夹，然后要求 Claude 在那里运行一个线程。在 **[什么是项目？](https://support.claude.com/en/articles/9517075-what-are-projects#h_e9fb2a161e)**中了解更多信息。

- **云中的 Cowork：**在网络、Claude Desktop 或 Claude Mobile 上启动任务，即使您的计算机关闭，Claude 也会继续工作。每个任务都是自己的会话。使用您计算机上的文件、应用或浏览器的任务需要 Claude Desktop 打开。当您在 Claude Mobile 中启动任务时，您可以在 “设备”下选择您的计算机，Claude 在使用文件夹之前会询问。您的计算机必须处于唤醒状态且 Claude Desktop 打开。在 Team 和 Enterprise 计划上，还必须为您的组织打开计算机访问（也称为远程控制）。应用了 HIPAA 配置的组织无法使用云中的 Cowork。在 **[在网络、桌面和移动设备上使用 Claude Cowork](https://support.claude.com/en/articles/15520349)** 中了解更多信息。

- **Claude Code：**Claude Code 的远程控制不受此更改的影响。

**注意：**项目和 Cowork 不会逐个功能匹配 Dispatch。

---

## 要求

要使用此功能，您需要：

- 在您的计算机（macOS、Windows x64 或 Linux）上安装并运行最新版本的 **Claude Desktop 应用**。当 Claude 处理任务时，您的计算机必须处于唤醒状态且应用必须打开。在 **[claude.com/download](https://claude.com/download)** 下载或更新。

- 在您的手机上安装最新版本的 **Claude 移动应用**。现有移动应用用户在使用此功能之前需要更新到最新版本。

- **已经拥有 Dispatch 的计划**。

- **两个设备上的活跃互联网连接**。

---

## 工作原理

您不是为每个任务启动新会话，而是与 Claude 有一个单一的持续线程。此线程不会重置。Claude 保留来自先前任务的上下文，因此您可以从中断的地方继续。

在上班途中从手机向 Claude 发送消息，然后在坐下时从桌面跟进。这是相同的对话、相同的上下文，无论您从哪里访问它。

当您分配任务时，Claude 会确定需要什么样的工作并启动正确的会话。开发任务在 Claude Code 中运行；知识工作在 Cowork 中运行。这些会话出现在各自的侧边栏中。您可以点击任何会话以获取详细信息，或在线程中等待结果。

Claude 向您发送结果消息（电子表格、备忘录、比较表、拉取请求），而不是向您显示过程的每一步。当任务完成或 Claude 需要您的批准时，您会在手机上收到推送通知。

---

## 您可以做什么

从您的手机，您可以向 Claude 分配使用桌面上所有内容的任务，包括您无法在手机上打开的内容。例如：

- 要求 Claude 从本地电子表格中提取数据并编译摘要报告。

- 让 Claude 搜索您的 Slack 消息和电子邮件，然后起草简报文档。

- 请求从 Google Drive 中的文件构建的格式化演示文稿。

- 告诉 Claude 组织或处理您计算机上特定文件夹中的文件。

Claude 使用您已在 Cowork 中配置的相同连接器、插件和文件访问。您不需要为移动设备单独设置任何内容。

### 检索文件和输出

当 Claude 完成生成文件的任务时，您可以直接从移动设备访问它，或在 Claude 指定的位置在桌面上找到它。

### 记忆

Claude 记住您所做的工作并学习您的工作方式。上下文跨会话进行，因此您不必重新解释您的偏好设置、您的项目或您喜欢的做事方式。

您可以控制 Claude 记住的内容。您可以随时查看、编辑和删除您的记忆。

### 计划任务

您可以设置 Claude 按计划自动运行的任务。告诉 Claude 一次每天早上检查您的电子邮件、每周提取您的指标或编译周五报告，它会从那里处理而无需再次被要求。

有关设置和管理计划任务的更多信息，请参阅 **[在 Cowork 中安排定期任务](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork)**。

### 计算机使用

Claude 可以使用您计算机上的应用来完成您通过 Dispatch 分配的任务。如果您要求 Claude 在 Excel 中更新电子表格、导航内部仪表板或运行您的开发工具，Claude 可以直接在您的桌面上使用这些应用。

有关计算机使用的工作原理、权限和安全指导的详细信息，请参阅 **[让 Claude 在 Cowork 中使用您的计算机](https://support.claude.com/en/articles/14128542-computer-use-safety)**。

**注意：**计算机使用在 Linux 测试版中不可用。在 Linux 桌面上，Dispatch 仍然可以使用您的文件、连接器和插件，但它无法通过计算机使用驱动桌面应用。

---

## 安全考虑

从您的手机，您现在可以通过 Claude 访问桌面上的所有内容——包括文件、连接器、您安装的任何插件以及通过计算机使用的应用。

给移动 AI 代理远程控制桌面 AI 代理会创建一条链，其中来自您手机的指令可以触发您计算机上的真实操作：读取、移动或删除本地文件、与连接的服务交互、控制您的浏览器以及使用您的桌面应用。这很强大，但这也意味着错误（或模型在途中遇到的恶意内容）可能会产生真实的后果。被篡改的指令、意外命令或在浏览器中打开的网络钓鱼链接可能会级联为难以或不可能撤销的操作。

使用 Dispatch 时，请确保您：

- 信任链中的每个应用和服务

- 了解哪些文件和账户可访问

- 知道如何快速断开连接或撤销访问权限

仅在您对它们*可能*做什么感到满意时才连接这些代理，而不仅仅是您打算让它们做什么。

有关其他安全指导，请参阅 **[安全使用 Cowork](https://support.claude.com/en/articles/13364135-use-cowork-safely)**。

---

## 当前限制

以下限制适用：

- **您的桌面必须处于活跃状态。**Dispatch 使用桌面计算机上的本地文件和应用，因此当 Claude 工作时，您的计算机需要处于唤醒状态且 Claude Desktop 应用打开。如果您希望 Claude 在计算机关闭时继续工作，请改为启动云会话。请参阅 **[在网络、桌面和移动设备上使用 Claude Cowork](https://support.claude.com/en/articles/15520349)**。

- **计算机使用具有与其他 Cowork 工具不同的安全属性。**Claude 直接点击、输入和导航您的屏幕，而不是通过连接器或权限门控文件访问。有关详细信息，请参阅 **[让 Claude 在 Cowork 中使用您的计算机](https://support.claude.com/en/articles/14128542-computer-use-safety)**。

- **一个持续的线程。**没有办法启动新线程或管理多个线程。所有消息都存在于单个对话中。

- **在 Linux 上，依赖计算机使用的任务不可用**，因为计算机使用不是 Linux 测试版的一部分。文件、连接器和插件任务正常工作。