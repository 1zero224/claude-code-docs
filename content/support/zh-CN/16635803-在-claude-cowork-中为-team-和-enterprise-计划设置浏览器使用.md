# 在 Claude Cowork 中为 Team 和 Enterprise 计划设置浏览器使用

Claude 可以在 Claude Cowork 中以两种方式使用网络：Claude Desktop 应用中内置的浏览器，或通过 Claude in Chrome 扩展程序使用用户自己的 Chrome 浏览器。本文介绍了两者的区别、如何为您的组织启用每一种方式，以及当两者都启用时用户会看到什么。

## 可用性

Cowork 的浏览器控件在 Team 和 Enterprise 计划中可用。内置浏览器在 macOS、Windows 和 Linux（测试版）上的 Claude Desktop 应用中运行。当桌面应用在线时，它也可在 Cowork 网页版或移动版中使用。

新的 Claude 体验结合了聊天和 Cowork，在 Pro、Max 和 Ultra 计划中可用。在 Team 和 Enterprise 计划中，当启用**聊天和 Cowork 统一**时可用。未启用此功能的组织将聊天和 Cowork 保持为单独的选项，因此本文仍然适用。所有者可以在适用于您计划的文章中了解更多信息：

- **[为 Team 组织设置和管理新的统一 Claude 体验](https://support.claude.com/en/articles/18342806)**

- **[为 Enterprise 组织设置和管理新的统一 Claude 体验](https://support.claude.com/en/articles/17444462)**

## Claude 使用网络的两种方式

- **内置浏览器。**Claude 在自己的浏览器中运行，该浏览器在 Cowork 桌面应用内的 Claude 侧面板中打开。无需安装任何内容。它与用户自己的浏览器分离，因此 Claude 看不到他们的登录信息，除非他们选择导入。它需要桌面应用处于打开和在线状态。

- **Claude in Chrome。**Claude 通过 Claude in Chrome 扩展程序在用户自己的 Chrome 浏览器中运行，在他们已经访问的页面上，使用他们已经登录的账户。您的用户浏览器需要部署或安装该扩展程序。网页和移动版 Cowork 会话在 Claude in Chrome 是用户首选浏览器时也可以使用它。

两者都运行相同的安全层：在 Claude 在新网站上采取行动前的按网站权限提示、高风险网站的阻止列表，以及对每项操作的安全检查。这些自动检查可以看到最新的屏幕截图，Anthropic 可以在其检查记录中保留该屏幕截图的副本。两者也都设计用来隐藏用户输入的某些敏感信息，例如密码和信用卡信息，但检测不会捕获所有内容。在**[在 Claude Cowork 中使用内置浏览器](https://support.claude.com/en/articles/16607400)**和**[安全使用 Claude in Chrome](https://support.claude.com/en/articles/12902428)**中了解更多信息。

您可以启用一个、两个或都不启用。

## 启用或禁用内置浏览器

- **Team 计划：**默认启用。

- **Enterprise 计划：**默认启用，除非您已将其关闭。

  - 在启用了 HIPAA 的组织中，内置浏览器保持关闭状态，直到所有者在**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**中将其打开。应用了**[HIPAA 配置到 Claude Code（本地模式）和 Cowork（本地模式）](https://support.claude.com/en/articles/17318731)**后，内置浏览器不可用，没有设置可以将其打开。

要为您的组织打开或关闭内置浏览器：

1. 以所有者或主要所有者身份登录 Claude。

2. 导航到**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**。

3. 找到**内置浏览器**并将其打开或关闭。

当内置浏览器关闭时，用户无法打开它，Claude 也无法使用它。此设置不影响 Claude in Chrome。它也涵盖 Claude Code 中的浏览器：关闭时，最新桌面应用上的该浏览器仅打开本地开发服务器。

**注意：**在 Enterprise 计划中，当您打开内置浏览器时，用户不会自动收到通知。您可能希望通过内部渠道传达可用性。

## 允许或阻止 Cookie 导入

用户可以从计算机上的另一个浏览器导入 Cookie 和网站数据，以便网站已登录状态打开。Cookie 导入在 Team 和 Enterprise 计划中默认启用。在启用了 HIPAA 的组织中，它保持关闭状态，直到所有者将其打开。

要打开或关闭 Cookie 导入：

1. 导航到**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**。

2. 在**内置浏览器**下，打开或关闭**从其他浏览器导入 Cookie**。此设置仅在**内置浏览器**打开时显示。

关闭时，用户看不到任何导入 Cookie 的选项，桌面应用会拒绝导入。他们仍然可以直接登录网站。之前导入的 Cookie 和网站数据会保留，直到用户清除浏览数据或过期。更改最多需要一小时才能到达已在运行的桌面应用。

如果您的组织启用了 Compliance API，对此设置的更改会记录为 `built_in_browser_data_import_enabled`。它们不会在审计日志导出中显示为单独的事件。

## 启用或禁用 Claude in Chrome

Claude in Chrome 有自己的切换开关，位于内置浏览器的切换开关旁边。导航到**[组织设置 > 功能](https://claude.ai/admin-settings/browser-extension)**，在**浏览器访问**下找到**Claude in Chrome**。在 Team 计划中默认启用。在 Enterprise 计划中，除非您已禁用，否则默认启用。在启用了 HIPAA 的组织中，Claude in Chrome 扩展程序保持关闭状态，直到所有者或主要所有者在**[组织设置](https://claude.ai/admin-settings/browser-extension)**中将其打开。

网站允许列表和阻止列表适用于扩展程序和内置浏览器，包括 Claude Code 中的浏览器。要编辑它们，请在**浏览器访问**下选择“管理网站权限”。同一列表管理两者，因此无需维护单独的列表。有关设置、部署和试点指导，请参阅**[Claude in Chrome 管理员控件](https://support.claude.com/en/articles/13065128)**。

**注意：**如果您找不到**浏览器访问**，您的组织使用的是旧版布局。请改为在**组织设置**菜单中选择“Claude in Chrome”。在那里，切换开关标记为**为您的团队启用**，网站列表位于**网站权限**下。

## 当两者都启用时

如果您的组织同时启用了内置浏览器和 Claude in Chrome，每个用户都可以通过**[设置 > Cowork](https://claude.ai/settings/cowork)**中的**首选浏览器**切换开关选择 Claude 使用哪一个。已经使用 Claude in Chrome 的用户会将其保留为首选浏览器。没有该扩展程序的用户会获得内置浏览器。

Claude 使用首选浏览器执行网络任务。如果任务需要浏览器时首选浏览器不可用：

- 如果用户要求 Claude 通常使用浏览器，Claude 会告诉他们首选浏览器离线，并继续使用另一个。

- 如果用户按名称要求特定浏览器，Claude 会告诉他们该浏览器不可用，并在使用另一个前询问。

首选浏览器设置也适用于网页和移动版 Cowork 会话。在网页或移动版上启动的会话在内置浏览器是用户首选且桌面应用打开并在线时使用内置浏览器。如果 Claude in Chrome 是首选，会话使用该扩展程序。要使网页和移动版会话使用 Claude in Chrome，它们必须连接到桌面，但应用无需打开。