# 在 Apple Watch 上使用 Claude

使用 Claude for Apple Watch 从手腕上与 Claude 交谈。本文介绍如何设置 Claude for Apple Watch、开始新的语音对话或继续最近的对话、批准操作以及登出。

Claude for Apple Watch 适用于所有计划（免费版、专业版、Max、Ultra、Team 和 Enterprise）。在 Enterprise 计划上，默认情况下在启动时关闭，所有者可以将其打开。它在 Claude for Intune 中不可用，也不适用于以下组织：

- 已启用 HIPAA

- 使用客户管理的加密密钥 (CMEK)

- 已为 FERPA 设置

- 已关闭聊天

- 阻止 Claude Mobile

## 开始前

您需要：

- 装有 watchOS 26 或更高版本的 Apple Watch

- 配对的 iPhone，其中安装了最新版本的 Claude for iOS

## 设置 Claude for Apple Watch

要设置 Claude for Apple Watch，请执行以下操作：

1. 在 iPhone 上将 Claude for iOS 更新到最新版本。

2. 打开应用并登录。

3. 如果 Claude 未出现在您的手表上，请从 iPhone 上的“Watch”应用中安装它。

4. 在 iPhone 靠近的情况下，在 Apple Watch 上打开 Claude。

您的 Apple Watch 会自动登录到 Claude，您会收到一封电子邮件，说明已添加新的 Apple Watch。大约每 14 天，您的手表需要 iPhone 靠近才能再次登录。

## 与 Claude 交谈

1. 点击“新建会话”或选择最近的聊天。

2. 开始说话。屏幕会显示 Claude 是在听、思考还是在说话。

在对话期间，您可以静音、更改音量、结束对话或打开设置以更改语音、语言、速度或模型。如果音乐或来电中断且对话没有自动继续，请点击“继续”。

当手表连接到 Wi-Fi 或蜂窝网络时，无需 iPhone 靠近即可工作。

详细了解**[语音模式](https://support.claude.com/en/articles/11101966-use-voice-mode)**。

## 批准操作

当 Claude 需要您的许可来使用工具（例如发送消息）时，您的手表会显示一张卡片：

1. 点击“显示详情”查看请求。

2. 点击“仅允许一次”、“始终允许”或“拒绝”。对于位置、日历和提醒，仅显示“仅允许一次”和“拒绝”。

如果您为连接的工具选择“始终允许”，该选择将适用于您使用 Claude 的所有地方。

在英文中，Claude 也可能大声询问连接的工具，您可以说“是”或“否”。要响应位置、日历或提醒的请求，请点击卡片上的按钮。在设置为“自动”的聊天中，某些操作可以在不请求您批准的情况下运行。

## 位置、日历和提醒

Claude 可以根据您在 iPhone 上的**设置 > 连接器**中的选择，读取您手表上的位置、日历和提醒：

- **始终：**Claude 无需询问即可读取它们。

- **询问：**Claude 每次都会询问。

- **从不：**Claude 不会读取它们。

Claude 也可能在第一次时请求系统权限。只有在 Claude for iOS 中的**设置 > 连接器 > 日历**中选择了所有日历，Claude 才能读取您的日历。如果仅选择了部分日历，Claude 无法读取手表上的任何日历。位置在 Team 和 Enterprise 计划上不可用。要检查是否缺少任何内容，请在手表上的 Claude 中打开设置，并查看**此设备上**下的内容。如果缺少某些内容，一行会显示“需要系统权限”或“需要选择所有日历”。Claude 无法从手表创建或更改日历事件或提醒。

## 登出或停止在手表上使用 Claude

如果您在 Apple Watch 上结束与 Claude 的会话，当手表靠近 iPhone 时，手表会再次登录到 Claude。要登出 Claude，您可以执行以下任一操作：

- **在 iPhone 上登出 Claude。**这也会在您的手表上登出 Claude。

- **在 iPhone 上的“Watch”应用中移除 Claude。**如果您只想停止在 Apple Watch 上使用 Claude，请执行此操作。

## 故障排除

### 我收到了关于新 Apple Watch 的电子邮件

当 iPhone 首次为您的手表登录、重新安装 Claude 后以及 iPhone 更新其安全密钥时，我们会发送此电子邮件。它显示“未知位置”，这是正常的。

如果不是您，请从所有设备登出：

1. 转到 claude.ai 并导航到**设置 > 账户**。

2. 点击“从所有设备登出”。

### 我的手表显示“正在查找 iPhone…”

将您的手表靠近 iPhone 并在 iPhone 上打开 Claude。

### 我丢失了手表

结束手表的会话，然后将其标记为丢失：

1. 转到 claude.ai 并导航到**设置 > 账户**。

2. 在**活跃会话**或**您已登录的位置**下找到 Apple Watch。

3. 从其菜单中选择“终止”。

在“查找”中将手表标记为丢失。我们建议在手表上设置密码并保持腕部检测打开。