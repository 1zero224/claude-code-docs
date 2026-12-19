# 在 Claude Cowork 中为团队和企业计划设置浏览器使用

Claude 可以在 Claude Cowork 中以两种方式使用网络：Claude Desktop 应用中内置的浏览器，或通过 Claude in Chrome 扩展程序使用用户自己的 Chrome 浏览器。本文介绍了两者的区别、如何为您的组织启用每一种方式，以及当两者都启用时用户会看到什么。

## 可用性

Cowork 的浏览器控制在团队和企业计划中可用。内置浏览器在 macOS、Windows 和 Linux（测试版）上的 Claude Desktop 应用中运行。当桌面应用在线时，它也可在 Cowork 网页版或移动版中使用。

新的 Claude 体验将聊天和 Cowork 结合在一起，在专业版、最大版和超级版计划中可用。在团队和企业计划中，当启用**聊天和 Cowork 统一**时可用。未启用此功能的组织将聊天和 Cowork 保持为单独的选项，因此本文仍然适用。所有者可以在适用于您计划的文章中了解更多信息：

- **[为您的团队组织设置和管理新的统一 Claude 体验](https://support.claude.com/en/articles/18342806)**

- **[为您的企业组织设置和管理新的统一 Claude 体验](https://support.claude.com/en/articles/17444462)**

## Claude 使用网络的两种方式

- **内置浏览器。**Claude 在自己的浏览器中运行，该浏览器在 Cowork 桌面应用内的 Claude 侧面板中打开。无需安装任何内容。它与用户自己的浏览器分离，因此 Claude 看不到他们的登录信息，除非他们选择导入。它需要桌面应用处于打开和在线状态。

- **Claude in Chrome。**Claude 通过 Claude in Chrome 扩展程序在用户自己的 Chrome 浏览器中运行，在他们已经访问的页面上，使用他们已经登录的账户。您的用户浏览器需要部署或安装该扩展程序。当 Claude in Chrome 是用户首选浏览器时，网页和移动版上的 Cowork 会话也可以使用它。

两者都运行相同的安全层：在 Claude 在新网站上采取行动前的每个网站权限提示、高风险网站的阻止列表，以及对每个操作的安全检查。这些自动检查可以看到最新的屏幕截图，Anthropic 可以在其检查记录中保留该屏幕截图的副本。两者也都设计用来隐藏用户输入的某些敏感信息，例如密码和信用卡信息，但检测不会捕获所有内容。在**[在 Claude Cowork 中使用内置浏览器](https://support.claude.com/en/articles/16607400)**和**[安全使用 Claude in Chrome](https://support.claude.com/en/articles/12902428)**中了解更多信息。

您可以启用一个、两个或都不启用。

## 启用或禁用内置浏览器

- **团队计划：**默认启用。

- **企业计划：**默认启用，除非您已将其关闭。

  - 在启用了 HIPAA 的组织中，内置浏览器保持关闭状态，直到所有者在**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**中将其打开。应用**[HIPAA 配置到 Claude Code（本地模式）和 Cowork（本地模式）](https://support.claude.com/en/articles/17318731)**后，内置浏览器不可用，没有任何设置可以将其打开。

要为您的组织打开或关闭内置浏览器：

1. 以所有者或主要所有者身份登录 Claude。

2. 导航到**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**。

3. 找到**内置浏览器**并将其打开或关闭。

当内置浏览器关闭时，用户无法打开它，Claude 也无法使用它。此设置不影响 Claude in Chrome。它也涵盖 Claude Code 中的浏览器：关闭时，最新桌面应用上的该浏览器仅打开本地开发服务器。

两个 Claude Code 托管设置也适用于 Cowork 和聊天中的内置浏览器。如果您将 `browserExternalPageTools` 设置为 `disabled`，Claude 无法在内置浏览器中打开、读取或操作网站，但用户仍然可以浏览。如果您将 `disableBrowserExternalNavigation` 设置为 `true`，内置浏览器在 Cowork 或聊天中不可用。这两个设置都不会关闭 Claude in Chrome。在**[限制您的组织的外部浏览](https://code.claude.com/docs/en/desktop#restrict-external-browsing-for-your-organization)**中了解更多信息。

**注意：**在企业计划中，当您打开内置浏览器时，用户不会自动收到通知。您可能希望通过内部渠道传达可用性。

## 允许或阻止 Cookie 导入

用户可以从计算机上的另一个浏览器导入 Cookie 和网站数据，以便网站已登录状态打开。在团队和企业计划中，Cookie 导入默认启用。在启用了 HIPAA 的组织中，它保持关闭状态，直到所有者将其打开。

要打开或关闭 Cookie 导入：

1. 导航到**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**。

2. 在**内置浏览器**下，打开或关闭**从其他浏览器导入 Cookie**。此设置仅在**内置浏览器**打开时显示。

关闭时，用户看不到任何导入 Cookie 的选项，桌面应用会拒绝导入。他们仍然可以直接登录网站。之前导入的 Cookie 和网站数据会保留，直到用户清除浏览数据或它们过期。更改最多需要一小时才能到达已在运行的桌面应用。

如果您的组织启用了合规性 API，对此设置的更改会记录为 `built_in_browser_data_import_enabled`。它们不会在审计日志导出中显示为单独的事件。

## 允许或阻止一次性登录代码

当网站要求一次性代码时，Claude 可以在用户的连接应用（如电子邮件）中查找它，并要求用户批准。这在 Claude 的浏览器中有效，但在 Claude Code 中无效。Claude 会看到它找到的代码，它们会保留在聊天和任何合规性日志中。

- **团队计划：**默认启用。

- **企业计划：**默认关闭。2027 年 1 月 19 日，它在可用的地方默认打开，除非所有者选择保持关闭。要保持关闭，请在 2027 年 1 月 18 日之前导航到**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**。在**一次性登录代码**下，点击“保持禁用，”即使设置已显示为关闭。

要打开或关闭它：

1. 导航到**[组织设置 > 功能](https://claude.ai/admin-settings/capabilities)**。

2. 打开或关闭**一次性登录代码**。

该设置也涵盖 Claude 找到的共享密码，例如活动的密码。关闭时，用户仍然可以在安全登录表单中自己输入密码和代码。该表单旨在将他们输入的内容保留在聊天之外，但如果网站显示它，Claude 可能会看到。该表单没有自己的设置。

安全登录表单和登录代码在某些组织中不可用，包括启用了 HIPAA、零数据保留 (ZDR) 或客户管理的加密密钥 (CMEK) 的组织。

## 启用或禁用 Claude in Chrome

Claude in Chrome 有自己的切换开关，位于内置浏览器的切换开关旁边。导航到**[组织设置 > 功能](https://claude.ai/admin-settings/browser-extension)**，在**浏览器访问**下找到**Claude in Chrome**。在团队计划中默认启用。在企业计划中，除非您已禁用它，否则默认打开。在启用了 HIPAA 的组织中，Claude in Chrome 扩展程序保持关闭状态，直到所有者或主要所有者在**[组织设置](https://claude.ai/admin-settings/browser-extension)**中将其打开。

网站允许列表和阻止列表适用于扩展程序和内置浏览器，包括 Claude Code 中的浏览器。要编辑它们，请在**浏览器访问**下选择“管理网站权限”。同一列表管理两者，因此无需维护单独的列表。有关设置、部署和试点指导，请参阅**[Claude in Chrome 管理员控制](https://support.claude.com/en/articles/13065128)**。

**注意：**如果您找不到**浏览器访问**，您的组织使用的是较旧的布局。请改为在**组织设置**菜单中选择“Claude in Chrome”。在那里，切换开关标记为**为您的团队启用**，网站列表在**网站权限**下。

## 允许或阻止 CAPTCHA 尝试

当网站有 CAPTCHA 或其他检查用户是否为真人时，Claude 可以询问用户该怎么做。此设置控制用户是否可以授予 Claude 权限在内置浏览器和 Claude in Chrome 中尝试。在团队和企业计划中默认关闭。

要打开或关闭 CAPTCHA 尝试：

1. 以所有者或主要所有者身份登录 Claude。

2. 导航到**组织设置 > 功能**。

3. 找到**CAPTCHA 和其他人类检查**并将其打开或关闭。

关闭时，用户仍然可以自己完成检查或关闭请求。

在企业计划中，自定义角色的成员也需要**CAPTCHA 和其他人类检查**功能。在**[在企业计划中管理自定义角色](https://support.claude.com/en/articles/13930452-manage-custom-roles-on-enterprise-plans)**中了解更多信息。

启用了 HIPAA 的组织无法打开此功能。如果您的组织使用网站允许列表，它可以阻止 Claude 尝试检查。

## 当两者都启用时

如果您的组织同时启用了内置浏览器和 Claude in Chrome，每个用户都可以使用**[设置 > Cowork](https://claude.ai/settings/cowork)**中的**首选浏览器**切换开关选择 Claude 使用哪一个。已经使用 Claude in Chrome 的用户会将其保留为首选浏览器。没有扩展程序的用户会获得内置浏览器。

Claude 使用首选浏览器执行网络任务。如果任务需要浏览器时首选浏览器不可用：

- 如果用户要求 Claude 通常使用浏览器，Claude 会告诉他们首选浏览器离线，并继续使用另一个。

- 如果用户按名称要求特定浏览器，Claude 会告诉他们它不可用，并在使用另一个之前询问。

首选浏览器设置也适用于网页和移动版上的 Cowork 会话。在网页或移动版上启动的会话在内置浏览器是用户首选项且桌面应用打开并在线时使用它。如果 Claude in Chrome 是首选项，会话会使用扩展程序。对于网页和移动版会话使用 Claude in Chrome，它们必须连接到桌面，但应用不必打开。