# 在 Chrome 中开始使用 Claude

Chrome 中的 Claude 是一个浏览器扩展程序，允许 Claude 与您一起读取、点击和浏览网站。您可以从 Chrome 浏览器的侧边栏启动 Claude in Chrome 任务，或通过 Claude Cowork 或 Claude Code 启动。

## 可用性

Claude in Chrome 在付费计划（Pro、Max、Ultra、Team 和 Enterprise）上可用，在 Chrome 侧边栏、Claude Cowork 和 Claude Code 中可用。侧边栏作为 Claude Cowork 会话运行。在 Enterprise 计划上，这需要所有者启用 Claude in Chrome 和云中的 Cowork；在此之前，侧边栏使用经典体验。

**重要提示：**Claude in Chrome 允许 Claude 代表您直接与网站交互。Claude in Chrome 已通过我们的安全分类器进行增强，但仍存在风险。使用前请查看 **[安全使用 Claude in Chrome](https://support.claude.com/en/articles/12902428-using-claude-in-chrome-safely)**。

---

## 您可以在哪里使用 Claude in Chrome

### Claude Code 集成

Claude Code 和 Chrome 扩展程序一起工作，用于构建-测试-验证工作流：

- 在您的终端中使用 Claude Code 构建，然后部署到 Claude 可以访问的 URL。

- 使用 Chrome 扩展程序在浏览器中测试和验证。

- 使用控制台日志调试问题——Claude 可以直接读取错误、网络请求和 DOM 状态。

此集成对于设计验证（比较 Figma 模型与构建输出）、实时调试和自动化测试特别有用。

### 从 Claude Desktop 控制浏览器操作（Chat、Claude Cowork 和 Claude Code）

当您在 Claude Cowork 中启动涉及网站的聊天、任务或会话时，Claude 可以直接在 Chrome 中打开浏览器并完成工作，像人一样点击、输入和填写表单。您可以让 Claude 处理浏览器中的工作，而无需切换窗口。

**注意：**Claude Cowork 还在 Claude Desktop 应用中内置了浏览器，无需安装任何内容。它本周逐步推出。如果您已经使用 Claude in Chrome，它将保持为 Cowork 的首选浏览器；否则 Cowork 默认使用内置浏览器。在 **Settings > Cowork > Preferred browser** 中选择其中任一个。在 **[在 Claude Cowork 中使用内置浏览器](https://support.claude.com/en/articles/16607400)**中了解更多信息。

按照以下步骤在您的桌面应用中连接 Claude in Chrome：

1. 点击左下角的您的首字母缩写，然后选择 “Settings”。

2. 转到 **[连接器页面](https://claude.ai/customize/connectors)**。

3. 在列表中找到 **Claude in Chrome** 并点击 “Configure”。

4. 打开连接器，然后下载并安装扩展程序（如果您还没有安装）。

完成这些步骤将把 Claude in Chrome 添加到您与 Claude 聊天的 “Connectors” 下拉菜单中。这在默认情况下是禁用的，因此您需要为每个对话手动启用它。

### 在浏览器侧边栏中与 Claude 聊天

打开 Claude 侧边栏，在您所在页面的旁边与 Claude 一起工作。Claude 可以看到页面上的内容并对其进行操作，读取、点击、输入、导航和填写表单，因此您可以获得帮助而无需离开浏览器窗口。

在 Max、Ultra 和 Team 计划上，在 Pro 计划上（当推出到达您时），以及在您的管理员启用了它的 Enterprise 计划上，侧边栏作为 Claude Cowork 会话运行，这意味着：

- **您的对话已保存。**每个侧边栏会话都会像任何其他 Cowork 会话一样出现在您的历史记录中。

- **会话随您移动。**在侧边栏中启动会话，然后在网络、Claude Desktop 或 Claude Mobile 上继续。会话与您的 Claude 账户一起存在，而不是与您启动的机器一起存在。

- **您的技能、插件和连接器在这里工作。**它们的行为方式与在桌面上的 Cowork 中相同。在侧边栏中保存技能，然后从任何界面运行它。

侧边栏非常适合即时浏览任务：

- 总结或比较您的标签页中打开的内容。

- 从页面中提取详细信息到笔记、文档或表单中。

- 在您观看时逐步完成网站上的任务。

侧边栏以 “Automatically approve” 模式启动：Claude 持续工作，审查每个操作的安全性，并在需要您批准时暂停询问。如果您切换到不同的模式，**侧边栏会为将来的会话保留您的选择**。在[**Claude in Chrome 权限指南**](https://support.claude.com/en/articles/12902446)中了解更多信息。

**注意：**在 Enterprise 计划上，Cowork 侧边栏需要您的管理员启用云中的 Cowork 和您的组织的 Claude in Chrome。如果您看到经典侧边栏，请联系您的管理员。在 **[Claude in Chrome 管理员控制](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls#h_bdb63199e1)**中了解更多信息。

要打开侧边栏，请点击 Chrome 工具栏中的 Claude 图标。它在您浏览时保持可见。如果您还没有安装扩展程序，请参阅下面的 **[安装 Claude in Chrome](#h_e0aabae2db)**。

**注意：**侧边栏无需额外设置即可读取您所在的标签页。需要您的本地文件、您的计算机或 Claude 从另一个界面驱动 Chrome 的任务仍然需要 Claude Desktop 应用打开并连接，即使您的会话在云中运行。

**注意：**录制的工作流仅在经典侧边栏中可用。

## 模型选择

Claude in Chrome 在所有公开模型上可用。

---

## 安装 Claude in Chrome

1. 打开 Google Chrome 浏览器窗口。

  1. **注意：**Claude in Chrome 在其他基于 Chromium 的网络浏览器或移动设备上不受支持。

2. 访问 **[Chrome Web Store](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)** 以查找 Claude in Chrome。

3. 点击 “Add to Chrome” 安装扩展程序。

4. 出现提示时使用您的 Claude 账户凭据登录。

5. 通过点击拼图图标，然后点击 “Claude” 旁边的图钉来固定扩展程序。

6. 授予必要的权限以使 Claude 能够与您的浏览器交互。

Claude 图标将出现在您的 Chrome 工具栏中。点击它在侧边栏中打开 Claude，该侧边栏在您浏览时保持可见。

---

## 安装 Claude in Chrome 所需的权限

您需要授予 Claude in Chrome 以下权限以安装和使用扩展程序：

| **权限**                              | **Claude 为什么需要这些权限**                                                         |
| ----------------------------------- | ---------------------------------------------------------------------------- |
| sidePanel                           | 这让 Claude 可以作为浏览器侧边栏出现，这样你可以在浏览任何网站时与 Claude 聊天。                             |
| storage                             | 这让 Claude 可以保存你的偏好设置，这样当你关闭并重新打开浏览器时，这些设置仍然存在。                               |
| scripting                           | 这让 Claude 可以读取网页上的文本，以便帮助你完成任务。                                              |
| debugger                            | 这是让 Claude 能够实际控制你的浏览器的功能——点击按钮、输入文本和截图——当你要求它为你完成任务时。                       |
| tabGroups                           | 这让 Claude 可以将它打开的标签页组织到一个单独的组中，并使用不同的颜色，这样你可以轻松区分 Claude 使用的标签页和你个人浏览的标签页。   |
| tabs                                | 这让 Claude 可以在为你完成任务时打开、关闭和切换浏览器标签页。                                          |
| alarms                              | 这让 Claude 可以在你选择的特定时间运行计划任务——比如每天在设定的时间检查网站上的某些内容。                           |
| notifications                       | 这让 Claude 可以在完成任务或需要你采取行动时向你的计算机发送通知。                                        |
| system.display                      | 这让 Claude 知道你的屏幕大小，这样在自动化任务时可以准确地点击正确的位置。                                    |
| webNavigation                       | 这让 Claude 可以在检测到你访问高风险网站时进行干预。                                               |
| declarativeNetRequestWithHostAccess | 这让扩展程序向 Anthropic 的服务器标识自己，帮助我们了解浏览器扩展的使用情况并排查任何问题。                          |
| offscreen                           | 这让 Claude 可以在后台播放通知声音，当需要你的注意时。                                              |
| nativeMessaging                     | 这将让扩展程序与你计算机上的其他 Anthropic 产品（如 Claude Desktop 或 Claude Code）无缝集成，一旦我们启用该功能。 |
| downloads                           | 这让 Claude 可以从网站下载文件并在你要求保存或处理文件时打开它们，作为自动化工作流的一部分。                           |
| unlimitedStorage                    | 这让 Claude 可以在本地存储更多数据（如详细工作流的复杂说明），超过 Chrome 为扩展程序设置的正常限制。                   |

有关更多信息，请参阅 **[Google Chrome 权限文档](https://developer.chrome.com/docs/extensions/reference/permissions-list)**。

## 核心功能

### 录制工作流（经典侧边栏）

录制工作流仅在经典侧边栏中可用，某些企业组织仍在使用该侧边栏。如果你的侧边栏作为 Cowork 会话运行，你无法切换回经典侧边栏。在 Pro、Max、Ultra 和 Team 计划上，你可以在 Claude for Mac 中**[录制技能](https://support.claude.com/en/articles/12512198)**。

在经典侧边栏中，你可以通过自己录制步骤来教 Claude 一个工作流，Claude 会学会重复这些步骤。这对于遵循相同模式的重复浏览器任务很有用。要录制工作流：

1. 点击扩展程序面板中的录制图标。

2. 执行你希望 Claude 学习的步骤。

3. 完成后停止录制。

4. 将工作流保存为快捷方式以供将来使用。

### 控制台日志

Claude 现在可以读取浏览器控制台输出，包括错误、网络请求和 DOM 状态。这帮助开发者在不离开浏览器的情况下识别和调试问题。

### 计划任务

要按计划运行任务，请使用 **[Claude 中的计划任务](https://support.claude.com/en/articles/13854387)**。如果任务需要 Chrome，请在 Claude Desktop 中设置并打开**需要此计算机**。它在你的计算机处于唤醒状态且 Claude Desktop 打开时运行。

在 Team 和 Enterprise 计划上，你已在扩展程序中计划的快捷方式继续运行，经典侧边栏仍可以计划新的快捷方式。

### 多标签页功能

Claude 可以同时管理多个浏览器标签页。将标签页拖到 Claude 的指定标签页组中，以便 Claude 可以一次查看和交互所有分组的标签页——无需手动在标签页之间切换来编译信息。

### 增强的网站导航

Claude 内置了如何导航流行平台的知识，包括 Slack、Google Calendar、Gmail、Google Docs 和 GitHub。简单的命令如“安排会议”或“更新文档”无需详细的分步说明即可工作。我们正在不断扩展 Claude 的特定网站功能。

### 使用 1Password 登录

当任务需要登录时，Claude 可以从 1Password 请求登录，而不是在登录页面停止。你用生物识别技术批准每个请求，1Password 直接填充凭证，这样 Claude 永远看不到你的密码或一次性代码。1Password for Claude 在 macOS 上处于测试阶段。在**[1Password for Claude 入门](https://support.claude.com/en/articles/15936181)**中了解更多信息。

### 使用安全表单登录

当任务需要登录时，Claude 可以在 Claude Desktop 中为您显示安全登录表单，该表单位于打开了 Chrome 的计算机上。检查表单是否显示了您期望的网站，然后输入您的密码或一次性代码。浏览器会为您填充。PIN 和 API 密钥的支持正在逐步推出。Claude 还可以在您连接的应用（如电子邮件）中查找一次性代码，并要求您批准。

当 Claude Desktop 在 macOS 或 Windows 上打开时，表单和代码可在聊天和 Cowork 任务中使用。它们不适用于某些组织，包括已启用 HIPAA 的组织。详细了解 Claude 可以在 **[在 Chrome 中安全使用 Claude](https://support.claude.com/en/articles/12902428)** 中看到的内容。

该表单并非在每个网站上都可用。如果未显示，请在网站上自行登录，不要在聊天中输入您的密码。

### 后台工作流

Claude 处理复杂的多步骤工作流，即使您切换标签页也会继续工作（只要 Chrome 保持打开）。启用通知以在 Claude 需要权限或完成任务时接收提醒，这样您可以专注于其他工作，而 Claude 在后台处理任务。

### 视觉上下文共享

通过上传图像或捕获特定屏幕区域的屏幕截图，直接与 Claude 共享视觉信息。指向 Claude 确切的按钮、字段或细节——比用文字描述复杂布局快得多。

### 图像上传

给 Claude 一张图像并告诉它上传到哪里，无论是费用报告、表单附件还是图片上传。

### 技能和快捷方式

要重复使用说明，请将其保存为 **[技能](https://support.claude.com/en/articles/12512180)**，然后在侧面板中输入 “/” 来运行它。

快捷方式是执行此操作的较旧方式。它们仅在经典侧面板中适用于 Team 和 Enterprise 计划：

1. 制作出效果良好的提示后，将其保存为快捷方式。

2. 通过在聊天中输入 “/” 来访问您保存的快捷方式。

3. 选择您的快捷方式以立即应用相同的说明。

4. 通过扩展程序设置编辑或删除快捷方式。

在 Pro 和 Max 计划上，快捷方式不再运行。如果您保存了一些，您仍然可以在扩展程序的设置中查看和复制它们。

### 上下文建议

根据您访问的网站获取提示建议和有用的提示，这样您总是有一个与 Claude 的起点。

---

## 对于 Team 和 Enterprise 用户

如果您在 Team 或 Enterprise 计划上在 Chrome 中使用 Claude，您的管理员可能已配置影响您体验的设置：

- **扩展程序可用性：**您的管理员控制是否为您的组织启用扩展程序。

- **网站访问：**您的管理员可以使用允许列表和阻止列表限制 Claude 可以访问的网站。

如果您无法安装或使用扩展程序，请联系您组织的管理员。有关管理员文档，请参阅 **[Chrome 中的 Claude 管理员控制](https://support.claude.com/en/articles/13065128-claude-for-chrome-admin-controls)**。