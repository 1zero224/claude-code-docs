# 在 Claude 中为您的组织设置 Salesforce

Claude 中的 Salesforce 是由 Salesforce 构建的插件，可将您组织的 Salesforce 数据和工作流程引入 Claude。本文将指导管理员启用该插件并为您的组织连接 Salesforce。

有关如何在 Claude 中使用 Salesforce 的最终用户说明，请参阅 **[在 Claude 中使用 Salesforce](https://support.claude.com/en/articles/16952186)**。

Claude 中的 Salesforce 可在 Team 和 Enterprise 计划中使用。它适用于聊天和 Claude Cowork（网页和桌面）。

如果您的组织使用测试版，请参阅下面的 **[从测试版迁移](#h_e944dd5bdf)**。

## 包含内容

Claude 中的 Salesforce 包括：

- 由 Salesforce 为销售、收入、营销和 B2B 商务团队构建的技能。每个集合都需要匹配的 Salesforce 许可证。

- Salesforce 连接器。用户可以单独连接可选服务，例如电子邮件或日历。

- 一个设置技能 `/configure`，可帮助每个用户快速入门。

## 开始前

您需要：

- **Salesforce：**Enterprise Edition 或更高版本，具有 Flex Credits，您可以通过 Salesforce Foundations 获得。如果您需要，请联系您的 Salesforce 客户主管。

- **Claude：**Team 或 Enterprise 计划，启用了插件（原称为技能）、代码执行和文件创建。您的 Claude 计划独立于您的 Salesforce 许可证。

## 步骤 1：设置 Salesforce（Salesforce 管理员）

按照 Salesforce 的指南 **[在 Claude 中设置 Salesforce](https://help.salesforce.com/s/articleView?id=platform.set_up_salesforce_in_claude.htm&type=5)** 进行操作：

1. 在 Salesforce Go 中启用 Claude 中的 Salesforce。

2. 为用户授予所需的权限。

3. 将 Claude 注册为代理以设置连接。这将替换测试版中使用的外部客户端应用。

4. 安全地与您的 Claude 组织的所有者共享使用者密钥和使用者密钥。将其视为密码。

## 步骤 2：添加插件和连接器（Claude 管理员）

您需要具有 Claude 组织的主所有者或所有者访问权限才能完成这些步骤。

### 添加插件并连接 Salesforce

1. 打开 **[Salesforce 插件页面](https://claude.ai/customize/plugins/id/a8c81f06-e5b9-4327-a57a-11c5fdf89b47%40anthropic-plugin-directory?via=directory)**，或点击侧边栏中的 **插件**并搜索 “Salesforce。”

2. 点击 “添加。”

3. 在同一页面上，点击 “向组织成员提供。”如果您的侧边栏显示 **自定义**，请打开插件的 **连接器**选项卡，然后点击 “为您的团队添加”。

4. 输入服务器 URL。标准生产地址是 `https://api.salesforce.com/platform/mcp/v1/platform/headless`。

5. 在 **OAuth 客户端 ID** 字段中输入使用者密钥，在 **OAuth 客户端密钥** 字段中输入使用者密钥。

6. 点击 “连接。”

浏览或搜索连接器时，Salesforce 连接器不会出现。如果您有自定义管理员角色或无法从插件页面添加它，请使用其 **[直接链接](https://claude.ai/directory/3506a031-fdd4-4a4e-9b6a-0af77a15efb2)**。

如果您的组织使用 Salesforce 沙箱或通过 My Domain 登录，请向您的 Salesforce 管理员询问该地址的服务器 URL。

### 选择谁可以获得该插件

此设置不会添加连接器，因此也要完成上述步骤。

1. 转到 **[组织设置 > 插件](https://claude.ai/admin-settings/plugins)**。在较旧的布局中，转到 **插件和技能**并点击 “库存”选项卡。

2. 找到 **Salesforce** 并点击其行末尾的菜单按钮。

3. 点击 “默认访问”或 “设置访问。”

4. 选择 “默认安装，”“可安装，”或 “必需。”了解有关 **[控制插件分发](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization#h_cef6a5f497)**的更多信息。

之后，每个用户都使用自己的账户登录 Salesforce。在您添加连接器之前，用户无法连接。

## 步骤 3：激活 Claude 中的 Salesforce 插件（您组织的成员）

完成步骤 1 和 2 后，您组织的成员可以启用并使用该插件。

如果您是组织成员，想了解有关使用 Claude 中的 Salesforce 插件的更多信息，请参阅 **[在 Claude 中使用 Salesforce](https://support.claude.com/en/articles/16952186)**。

## 从测试版迁移

您的测试版设置不会保留。现有的测试版连接将继续工作至 2027 年 3 月，新的测试版设置已关闭。

1. 完成上述步骤 1 和 2。工具限制不会转移到新连接器，因此在用户登录前请重新设置。

2. 让用户添加 Salesforce 插件、登录并断开测试版连接器。

3. 更新依赖于测试版的任何内容：

  1. 使用测试版插件的计划任务和 Slack、项目或代理设置可能需要添加新插件。

  2. 提取 Salesforce 数据的已保存工件在移除测试版连接器后可能停止加载。更新它们以使用新连接器。

4. 所有人迁移后，移除 **Sales Cloud** 测试版插件和 **Salesforce - Beta** 连接器。

如果 Sales Cloud 从您的插件中消失，请在 claude.ai 上搜索 “Sales Cloud” 并重新添加。这仅适用于获得测试版批准的组织。

## Claude 在 Salesforce 中可以看到和执行的操作

Claude 以每个用户自己的 Salesforce 账户身份登录，仅查看该用户现有 Salesforce 权限已允许的内容。Salesforce 管理员还可以控制 Claude 可以执行的操作。

如果用户为某个工具选择 “始终允许，”Claude 将使用该工具进行更改，无需再次询问，适用于任何技能或请求。

用户激活节奏后，其自动发送电子邮件步骤会向所有注册人员发送电子邮件，无需再次询问。