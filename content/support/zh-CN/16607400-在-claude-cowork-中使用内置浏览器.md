# 在 Claude Cowork 中使用内置浏览器

Claude Cowork 在 Claude Desktop 应用中内置了浏览器。本文介绍了内置浏览器的工作原理、它与 Chrome 中的 Claude 有何不同，以及如何选择 Claude 使用哪一个。

## 可用性

内置浏览器在 Claude Desktop 的 Cowork 中可用，支持 macOS、Windows 和 Linux（测试版），适用于 Pro、Max 和 Ultra 计划，以及 Team 和 Enterprise 计划（除非所有者已将其关闭）。当桌面应用在线时，它也可在网页或移动设备上的 Cowork 中使用。

新的 Claude 体验将聊天和 Cowork 结合在一起，适用于 Pro、Max 和 Ultra 计划。在 Team 和 Enterprise 计划中，它在启用了**聊天和 Cowork 统一**的地方可用。如果您的消息框不再显示“聊天”和“Cowork”选项，说明您已使用新体验，本文中的某些步骤可能看起来不同。详细了解**[Claude Cowork 和聊天合为一体](https://support.claude.com/en/articles/16761823)**。

## 内置浏览器的工作原理

当 Cowork 任务涉及网站时，浏览器会在任务旁边的侧面板中打开。Claude 会打开网站、阅读页面、点击、输入和填写表单，您可以全程观看，无需切换窗口。任务记录中的链接会在同一面板中打开。

内置浏览器具有与 Chrome 中的 Claude 相同的浏览功能。它不依赖您自己的浏览器，无论您通常使用哪个浏览器都能正常工作。

内置浏览器位于桌面应用中，因此即使您的 Cowork 会话在云中运行，Claude 使用它时 Claude Desktop 也需要打开并在线。如果您在桌面上启动任务，只要桌面应用保持打开，您可以继续从网页版 Claude 或 Claude Mobile 进行操作。

## 登录网站

内置浏览器首次打开时，您会看到“保持登录您的网站”的选项。点击“导入 Cookie”按钮，选择要导入的浏览器，然后确认。导入按网站进行。列表中的每个网站默认都被选中，因此请清除您不需要的网站。银行、电子邮件和登录提供商网站会被标记并首先列出。

在 macOS 和 Linux（测试版）上可从 Chrome、Edge、Brave、Chromium 和 Firefox 导入，在 Windows 上可从 Firefox 导入。无法从 Safari 导入。

在 Team 和 Enterprise 计划中，所有者可以为组织关闭 Cookie 导入。关闭后，您将看不到任何导入 Cookie 的选项。您仍然可以直接在内置浏览器中登录网站。

您也可以随时登录网站，Claude 会在 Cowork 会话中记住您的登录信息，因此您无需再次登录。

## Claude 可以看到什么

内置浏览器与您自己的浏览器是分开的。除非您选择导入，否则 Claude 看不到您保存的登录信息。

**注意：**您在内置浏览器中登录的任何内容都可供 Claude 在该计算机上的未来 Cowork 会话中使用。请谨慎选择登录的网站，特别是处理金钱或个人信息的网站。

### 您输入的敏感信息

当您在内置浏览器中的页面上输入内容时，Claude 的设计目的是不查看：

- 密码字段中的密码

- 信用卡信息

- 一次性代码

- 我们检测到的其他敏感信息，例如社会安全号码

检测不会捕获所有内容。您输入的其他敏感信息可能会进入 Claude 的上下文。

**重要提示：**不要在浏览器中输入您不希望 Claude 看到的信息。

## 内置浏览器或 Chrome 中的 Claude

Cowork 可以通过两种方式使用网络：

- **内置浏览器。**Claude 在侧面板中的自己的浏览器中工作。无需安装任何内容，也不会影响您的标签页或登录。当您想交接任务的网络部分并继续工作时，请使用它。

- **Chrome 中的 Claude。**Claude 通过 Claude in Chrome 扩展程序在您自己的 Chrome 浏览器中工作，在您已经打开的页面上，使用您已经登录的帐户。当工作在您面前的页面上时，请使用它。详细了解**[Chrome 中的 Claude 入门](https://support.claude.com/en/articles/12012173)**。

如果您已经使用 Chrome 中的 Claude，它将保持为 Cowork 中网络任务的默认选项。如果您没有该扩展程序，或者您是 Cowork 中浏览器使用的新手，Claude 会使用内置浏览器。

## 更改 Claude 使用的浏览器

您可以随时切换默认值：

1. 打开 Claude Desktop 应用并转到**设置 > Cowork**。

2. 在**首选浏览器**下，选择“内置浏览器”或“Chrome（Chrome 中的 Claude）”。

Claude 为网络任务使用您的首选浏览器，除非您要求它使用另一个。

如果您选择内置浏览器作为首选浏览器，在网页或移动设备上启动的任务将使用桌面应用中的浏览器，只要应用打开并在线。如果您的首选浏览器是 Chrome 中的 Claude，网页或移动设备上的任务将直接使用该扩展程序；您的会话需要连接到桌面，但应用不必打开。

如果您的首选浏览器不可用，Claude 会告诉您并继续使用另一个。如果您按名称请求特定浏览器且不可用，Claude 会告诉您并在使用另一个浏览器前询问。

---

## 安全性

内置浏览器运行与 Chrome 中的 Claude 相同的安全措施：

- Claude 在首次对网站采取行动前会请求您的许可。

- 高风险网站被阻止。

- 每项操作都通过安全检查，将 Claude 的操作与您的要求进行比较。

任何在浏览器中操作的 AI 代理都可能成为提示注入的目标，其中网页中隐藏的指令试图重定向 Claude。这些安全措施降低了该风险，但无法完全消除。从您信任的网站开始，密切关注具有真实后果的任务，如果发现异常，请停止任务。

详细了解**[安全使用 Chrome 中的 Claude](https://support.claude.com/en/articles/12902428)**和**[安全使用 Claude Cowork](https://support.claude.com/en/articles/13364135)**。

**重要提示：**我们强烈建议不要使用内置浏览器或 Chrome 中的 Claude 来管理或采取涉及敏感信息的操作，例如财务帐户、医疗信息或他人的个人数据。

---

## 在 Team 和 Enterprise 计划中

您组织的所有者控制内置浏览器和 Chrome 中的 Claude 是否可用。如果您看不到内置浏览器，或**首选浏览器**设置缺少选项，请联系您的管理员。有关管理员文档，请参阅**[为 Team 和 Enterprise 计划在 Claude Cowork 中设置浏览器使用](https://support.claude.com/en/articles/16635803)**。