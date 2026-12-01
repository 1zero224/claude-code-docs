# 为 Intune 设置 Claude

Claude for Intune 是 Claude iOS 版本的托管版本，适用于使用 Microsoft Intune 的组织。本文介绍如何在 Microsoft Intune 管理中心添加 Claude for Intune、启用浏览器单点登录 (SSO) 以及告知员工要安装哪个应用。

## 什么是 Claude for Intune？

Claude for Intune 专为使用 Microsoft Intune 管理移动设备的组织而构建，包括允许员工从个人 iPhone 和 iPad 工作的组织。

- Claude for Intune 是独立于标准 Claude 应用的单独应用。两者都在 App Store 中列出。

- IT 团队可以将 Intune 应用保护策略应用于公司拥有和员工拥有的 iPhone 和 iPad 上的 Claude for Intune。

- 它使用 Microsoft 登录，然后在浏览器中登录您公司的 SSO 页面。

- 它支持 Intune 应用保护策略和 Microsoft Entra 条件访问。

## 要求

在设置 Claude for Intune 之前，请检查您是否满足以下要求：

- 您拥有企业计划。您还为 Claude 设置了 SSO。

- 您的组织使用 Microsoft Intune，并且您有权访问 Microsoft Intune 管理中心。您可能有不同的人员作为管理员执行这些任务。

- Claude 所有者、主要所有者或能够更改 SSO 设置的人员可用于启用浏览器 SSO。这通常不是管理 Intune 的人员。

- 员工使用 Microsoft 登录 Claude for Intune，然后登录您公司的 SSO。其他登录方法（如“使用电子邮件登录”）在 Claude for Intune 中不可用。

- 您使用的是 iOS 或 iPadOS 版本 18.0 或更高版本。

- 员工拥有 Claude for Intune 版本 1.261116 或更高版本。

- Anthropic 已为您组织的电子邮件域启用 Microsoft 登录。

- 您的 Microsoft Entra 租户中的管理员已为 Claude for Intune 授予管理员同意。这对每个组织都是必需的。

- 您拥有包含 Claude for Intune 的 Intune 应用保护策略，并已分配给将使用它的所有人。在任何人登录之前分配它。

- 将使用 Claude for Intune 的每个员工都拥有 Microsoft Intune 许可证。

- 每个员工都拥有 Claude 账户，您的 SSO 发送给 Claude 的电子邮件与其 Entra Mail 或 UPN 完全匹配，位于 Anthropic 启用的域上。邮件不能为空。

- 每个员工都是您的 Microsoft Entra 租户的成员。Claude for Intune 目前不支持来宾账户。

## 准备您的组织

### 1.⁠ 请求 Anthropic 启用 Microsoft 登录

在员工可以登录 Claude for Intune 之前，Anthropic 需要为您组织的电子邮件域启用 Microsoft 登录。首先，在 Claude 中验证这些域，如果您的 SSO 提供商不是 Microsoft Entra ID，请启用“要求 Claude 使用 SSO。”要求 SSO 适用于所有 Claude 应用。如果已启用，则无需更改。然后联系您的 Anthropic 账户团队或支持，并告诉他们您的员工用于登录的电子邮件域。

### 2.⁠ 在您的 Entra 租户中注册 Claude for Intune

在员工可以登录之前，您的 Microsoft Entra 租户中的管理员需要为 Claude for Intune 授予管理员同意。这对每个组织都是必需的。它批准 Claude for Intune 用于与 Microsoft Intune 应用保护配合工作的权限，并在您的租户中注册该应用，以便您可以在条件访问策略中选择它。

**授予管理员同意。**租户管理员打开以下 URL，将 {organization} 替换为您的租户 ID 或域：`https://login.microsoftonline.com/{organization}/adminconsent?client_id=bb747f0e-002b-4882-9960-916fe00a2b90`

选择“接受”后，浏览器可能会显示空白页面。这是正常的。在“权限”页面上确认同意，如下所述。要确认其有效，请在 Microsoft Entra 管理中心转到“企业应用程序”，打开“Claude for Intune (Public)”，然后选择“权限”。“Microsoft Mobile Application Management”应在“管理员同意”选项卡上列出。如果没有，请在该页面上选择“授予管理员同意”。

**注意：**员工使用“继续使用 Microsoft”登录 Claude for Intune 不会授予此同意；Entra 管理员必须授予它。

如果员工在登录后几秒内被登出，请参阅下面的**[员工登录后立即被登出](#h_d28e61fd3f)**。

可选。不需要新的条件访问规则。要在登录时要求应用保护，请将条件访问规则定位到“所有资源”，授予 = 要求应用保护策略。在**条件 > 设备平台**下，仅包括“iOS。”没有该限制，规则可能会阻止在计算机和 Android 设备上登录 Entra 应用。从报告模式开始，使用试点组，并排除您的紧急访问账户。

此规则涵盖范围内用户的每个 Entra 应用，他们需要 Edge（请参阅**[启用浏览器 SSO](#h_f81ad77b42)**）。仅命名 Office 365 或 Claude SSO 的规则不涵盖 Claude for Intune。Microsoft Authenticator 必须安装在设备上。

## 在 Microsoft Intune 管理中心添加 Claude for Intune

### 1.⁠ 在员工设备上安装 Claude for Intune

在第 2 步中创建应用保护策略，然后再让任何人登录，否则员工通常会在登录后立即被登出。

员工如何获取 Claude for Intune 取决于其 iPhone 或 iPad 的管理方式：

- **未在 Intune 中注册的个人设备（仅应用保护）：**您无需在 Intune 中添加或分配应用。员工从 App Store 安装 Claude for Intune（它在那里显示为“**[Claude Intune](https://apps.apple.com/us/app/claude-intune/id6812855318)**”）并使用“继续使用 Microsoft”登录。您的应用保护策略（第 2 步）在他们登录后应用。

  - 可选：要在公司门户中也列出它，请将其添加为 iOS 商店应用并将用户组分配为“可用，无论是否注册。”

- **使用 Apple 用户注册注册的设备：**员工自己从 App Store 安装 Claude for Intune。Intune 无法在这些设备上安装添加为“iOS 商店应用”的应用，公司门户显示“需要管理此设备才能安装应用。”

- **在 Intune 中注册的公司拥有的设备：**将 Claude for Intune 添加为 iOS 商店应用，并使用以下步骤将其分配给用户或设备组。员工从公司门户安装它，或者您可以将分配设为“必需”以将其推送到他们的设备。

要为注册的公司拥有的设备添加 Claude for Intune：

1. 在 Microsoft Intune 管理中心，从左侧导航面板选择“应用”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700192269/ce2bf95a18aba11042da50f4c1ad/dda0f9a2-d585-4b09-ae4f-a1ff70b1e010?expires=1796191200&amp;signature=ab5335fced2b4784ccb763970094b7ef6696343b50ff238fc79c5c81fef6aa7e&amp;req=dicnFsh3n4NZUPMW3nq%2BgeEhD2I1d%2Frv8Vd9%2FRCGJ8GsEDyD%2FV2uVQi0%2Bk78%0AKfQHK7aVsWRB%2FhUvlYLLLEQRqp0%3D%0A)

2. 在“平台”下，选择“iOS/iPadOS”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700195036/b70c6c0bdeff5f2b72568ef4943b/67cc834c-5e91-42da-9d3b-1f32c8dd8c05?expires=1796191200&amp;signature=1599651417415e58bd185c41e9ebf626dcd498d54865e3734427d7e2c46582e9&amp;req=dicnFsh3mIFcX%2FMW3nq%2BgfGOegmD2y0W7v1K0uXwHwpkfiWFoc0WtGNoksHc%0Aejh9ZsTAzSSZk48v6WXF27tKVS0%3D%0A)

3. 单击“+ 创建。”对于应用类型，选择“iOS 商店应用，”然后单击底部的“选择”按钮：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700195791/9a01290b4189e6a39c473af0a448/cfed06da-f35a-4b22-b687-286ea48864c1?expires=1796191200&amp;signature=b4f352497a88035ea4c577eecb7a7f178c5e8ec2e1be152f2034e5de78f4ac4b&amp;req=dicnFsh3mIZWWPMW3nq%2BgbjlrI2ZT5M9WnZw34L3DNZGK1SUPeEcXnfGtW4d%0Aoti2v5nLG0SdypbjqbWDapT5KFA%3D%0A)

4. 搜索“Claude Intune”并单击底部的“选择”按钮。

5. 在**应用信息**中，将**最低操作系统**设置为 iOS 18，然后单击“下一步”按钮：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700196458/588327ab209e9524c45111a244a1/258697c2-2f82-471b-9104-2bccb1b01614?expires=1796191200&amp;signature=4dc50e1828578deeb2450cfbecb506242a727ed126699c364fe8573d405c5182&amp;req=dicnFsh3m4VaUfMW3nq%2BgRCtAWs2Azr2Pd3LUUaTNb4r8gJjPTe%2BndHE4y%2BG%0AprAMZwwWYYhiXMuTmCIKF8UI8rU%3D%0A)

6. 对于**分配**，添加应该获取应用的组：在“必需”下自动安装，或在“可用”下用于注册的设备，以便员工可以从公司门户安装。您可以使用用户组或设备组。

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2741107114/8f15b0d179a54c2ca4effaad8577/55bed25a-4b20-47b0-9e89-7f8adc86c04f?expires=1796191200&amp;signature=bdc01d3d8e55315c6e82e01e0dd6ba7d9a00f416aea950973694628b148199c5&amp;req=dicjF8h%2BmoBeXfMW3nq%2Bgdj8J%2Frciw3CenPhgq7DzdD39b3fwu0D0UpOCAPc%0AgCvbbQBhKhgFtqTLnoz%2FCPoLl1g%3D%0A)

7. 单击“下一步，”审查并创建。

8. 如果您将应用分配为“必需”，它会自动安装；如果为“可用”，员工从公司门户安装。

### 2.⁠ 为 Intune 版 Claude 应用应用保护策略

针对“所有应用”的现有策略不涵盖 Intune 版 Claude。即使您已有一个策略，也请按照以下步骤操作。

1. 在 Microsoft Intune 管理中心，从左侧导航面板中选择“应用”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700190760/9f6412fe68632cffee29826f7d30/42fdeb30-64af-4089-a976-5094bb6b8292?expires=1796191200&amp;signature=1acb12168866e3a929bcef16d02f8da06b06b44f532e7c86cec9fb9aec826bc1&amp;req=dicnFsh3nYZZWfMW3nq%2BgcnP38ikozHp%2B89v3OwcHgxCZr8VqTVy3KxjdbBC%0AZwQZi%2Ftiw1J96cTe3uWLixjNVcY%3D%0A)

2. 在**管理应用**下，选择“保护”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700200858/a7ddd4265aeb6d61a7a096297cd5/fc9a1fe2-3d0e-4038-9b2c-f96bd19e4020?expires=1796191200&amp;signature=46ee1f8efe72491d2a1214ac8e4d1a8a0d6b74c74fe8232a618fda11323b4ae9&amp;req=dicnFst%2BnYlaUfMW3nq%2BgVfUh4EkTqww0IKc5VZwMObeGim1O6IzXJfQQ%2FXE%0A6cT%2BvlyWxM7BoEtSd7TE7OwV7Dk%3D%0A)

3. 点击“+ 创建”，然后选择“iOS/iPadOS”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700201382/6240e257b2b498b5fa5ac1111561/11ef4f59-aba1-4d2b-ac58-9aec1dd60a4d?expires=1796191200&amp;signature=ae22f284af18531d7a36afd2249420ef274dbd3daada7284bd14317e9ba6acd6&amp;req=dicnFst%2BnIJXW%2FMW3nq%2Bgcl7Oct5WHQS4JLbLzCpE1u7Rdp4UhzI%2BSIlBQ2A%0AKHuNWscbvnFYTL%2FmxTxdtENiuaQ%3D%0A)

4. 在**基础**选项卡中输入名称，然后点击“下一步”转到**应用**。将**目标策略设置为**“选定的应用。”点击“+ 选择自定义应用”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700201929/2edf45cedc0bc03204f86d01a49e/4d96c12d-962b-43f6-8b3f-668e3247d4c1?expires=1796191200&amp;signature=f05d55eb3e8d2a51dfb0cca386c5efa031b27ae0c91223df7ec5f49067ca5435&amp;req=dicnFst%2BnIhdUPMW3nq%2BgR4ZYiD6jgtJWIlJt4FTeszDrITyPXv3eYJhzyg9%0AALVGS80KDCcnRYTFmf60CZI4KRo%3D%0A)

5. 输入捆绑包 ID `com.anthropic.claudeforintune`。选择它使其显示在**选定的应用**下，然后点击“选择”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700202816/3565aea2d1b9c22a5f8d105825c5/3de6d241-6259-463e-a503-a6ca9f2095e0?expires=1796191200&amp;signature=13ec5f3bed6342d2764fd5d74c75fa91bdb4531eb92aae81b03eaf972a5fc1cd&amp;req=dicnFst%2Bn4leX%2FMW3nq%2BgXDRvmM1PfvePRtfeK8rUbqw5yYjIs7iz7UuOvkt%0AJQHKKQdEbx1RE3Ty3DsrWKa2o5s%3D%0A)

6. 在应用中，确认捆绑包 ID 现在显示在**自定义应用**下，然后点击“下一步”：

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/2700203780/24ed354ef0de87bf0a0c1bc129a1/46eed662-f488-48ee-a4d1-8a9a76079884?expires=1796191200&amp;signature=31812484602d34e1a9416e27a4ada2b0a68a5c1f6e7c7c3e2e75c648668f5c37&amp;req=dicnFst%2BnoZXWfMW3nq%2Bge%2BjBE5lRIxIVLPrU6V7f5PTl6imUSA90gdFR9dA%0A%2FfLUtWaoTeTmqTYlCZUWDQc9QKM%3D%0A)

7. 根据需要配置数据保护、访问要求和条件启动设置。

8. 在**分配**选项卡中，将策略分配给包含所有将使用 Intune 版 Claude 的用户的用户组——应用保护策略只能针对用户组，不能针对设备组。确保它也适用于非托管设备：不要使用设备类型设置或分配筛选器将其限制为 Intune 托管设备，即使您的所有手机都是公司所有。从 App Store 安装的 Intune 版 Claude 副本在已注册的手机上可能被视为非托管，因此策略会跳过它，员工通常在登录后立即被注销。还要检查没有排除的组会遗漏任何将使用该应用的人*。*

9. 审查并创建。继续之前，检查策略是否包含 `com.anthropic.claudeforintune`、已分配给包含所有将使用该应用的用户的用户组、没有排除任何人的排除组或筛选器，以及是否适用于所有设备类型。

10. 用户使用组织凭据登录后（可能需要重启），应用才会变为“托管”状态。

11. 等待约 30 分钟以使策略到达您的员工。在告知员工之前，请先与一个人进行测试，如“启用浏览器 SSO”末尾所述。

## 启用浏览器 SSO

启用浏览器 SSO 对每个组织都是必需的，包括使用 Entra 进行 SSO 的组织。在员工登录 Intune 版 Claude 之前启用此功能。它仅更改 Intune 版 Claude 的登录方式。Claude 网页版、桌面版和标准移动应用继续按现在的方式工作，启用它不会将任何人注销。

已在使用 Intune 版 Claude？在启用此功能之前，请向您的客户团队咨询迁移步骤。

| **设置**                                | **影响范围**                        |
| ------------------------------------- | ------------------------------- |
| 浏览器 SSO                               | 仅限 Intune 版 Claude              |
| 要求 Claude 使用 SSO（仅在您的提供商不是 Entra 时需要） | 此设置适用于所有 Claude 应用。如果已启用，则无需更改。 |

您无需更改 JIT、SCIM 或 SSO 映射。

1. 浏览器 SSO 使用您现有的 Claude SSO 登录页面。如果您在 iPhone 和 iPad 上阻止该登录，Intune 版 Claude 将无法完成登录。在更改阻止之前请联系您的客户团队，因为它也可能控制标准 Claude 应用和移动浏览器中的 claude.ai。

2. 如果应用保护策略涵盖 Microsoft Edge，请将 `https://applinks.claude.ai/*` 添加到该策略的**数据保护 > 数据传输 > 选择托管通用链接**下（不是豁免列表）。

3. 如果条件访问要求在登录时进行应用保护，员工需要 Microsoft Authenticator 和使用其工作帐户登录的 Edge。在 Intune 版 Claude 策略中，将**限制与其他应用的网络内容传输**设置为“Microsoft Edge。”如果登录打开另一个浏览器并被拒绝，请将 Edge 设为默认浏览器。

4. 如果您筛选网络流量，请允许 claude.ai、*.claude.ai、*.anthropic.com、*.claude.com、*.workos.com、Microsoft 的登录和 Intune 端点以及您的 SSO 页面。

5. Claude 所有者、主要所有者或可以更改 SSO 设置的人打开**组织设置 > 组织和访问 > 安全**，启用“为 Intune 版 Claude 使用浏览器 SSO，”并确认对话框。不确认设置将无法保存。使用集中管理时，父组织所有者或管理员使用**admin.claude.com > 组织 > 安全**。应用可能需要约 10 分钟。

在告知其他所有人之前，让一名员工登录。在 Microsoft Intune 管理中心，转到“应用，”然后“监视，”然后“应用保护状态。”Intune 版 Claude 应该为该员工列出，并应用了您的策略。

**注意：**在关闭浏览器 SSO、移除 SSO 或移除已启用的域之前，请联系您的客户团队，因为每一项都可能导致 Intune 版 Claude 的登录停止。

## 告知员工要安装哪个应用

Intune 版 Claude 和标准 Claude 应用是独立的应用。您的 Intune 应用保护策略适用于 Intune 版 Claude。

在您的组织需要 Intune 保护的任何地方，请告知托管或员工自有 iPhone 和 iPad 上的员工安装**[Intune 版 Claude](https://apps.apple.com/us/app/claude-intune/id6812855318)**，而不是标准 Claude 应用。如果您的 SSO 提供商是 Entra，员工可能会看到 Microsoft 登录两次。这是正常的。

## 员工看到“Microsoft 登录对您组织的电子邮件域不可用”

检查**为 Intune 版 Claude 使用浏览器 SSO**是否已启用。Claude 所有者可以在**组织设置 > 组织和访问 > 安全**下启用它，然后确认对话框。应用可能需要约 10 分钟。如果已启用，请询问您的 Anthropic 客户团队或支持部门以确认您的域已启用。

## 员工在登录后立即被注销

登录似乎有效，然后 Intune 版 Claude 返回到登录屏幕，显示消息“无法使用 Microsoft 登录，”通常后跟“注册错误代码”和一个数字。错误代码示例包括：

- 225：没有应用保护策略适用于该员工。

- 203：通常，缺少管理员同意。

- 200：该员工没有 Intune 许可证。

- 216：Intune 未及时响应。让员工重试。如果重复出现，请参阅下面的公司网络或 VPN 检查。

如果只发生一次，让员工在稳定连接上重试。如果每次都发生，修复方案在您的 Intune 或 Entra 设置中。检查下面的两个原因，因为修复一个可能会揭示另一个。

最常见的是，没有应用保护策略适用于该员工。检查：

1. iOS/iPadOS 应用保护策略在**选定的应用**下包含自定义应用 `com.anthropic.claudeforintune`。针对“所有应用”的策略不涵盖它。

2. 该策略已分配给包含该员工的用户组。

3. 没有排除的组或分配筛选器会遗漏该员工。

4. 该策略适用于所有设备类型，而不仅仅是 Intune 托管设备。

5. 该员工拥有 Microsoft Intune 许可证。

6. 自您上次更改以来已过去约 30 分钟。

较少情况下，缺少管理员同意。按照**[在您的 Entra 租户中注册 Intune 版 Claude](#h_4889891bcc)**中的步骤进行确认。授予管理员同意后，要求员工删除 Intune 版 Claude，重新安装它，然后再次登录。

要区分这两种情况，请打开 Microsoft Entra 管理中心，转到“登录日志”，然后转到“用户登录（非交互式）”。按应用程序“Claude for Intune (Public)”进行筛选。“Microsoft Mobile Application Management”资源的失败条目表示管理员同意或条件访问策略问题。如果所有条目都成功，请检查应用保护策略。

如果仅在您的公司网络或 VPN 上发生此问题，请检查该网络是否允许 Microsoft Intune 的端点，以及是否未检查其 TLS 流量。

如果员工仍然无法登录，请联系 Anthropic 支持，并提供员工的电子邮件地址、他们尝试登录的时间（包括时区）和应用版本。我们可以查找原因。