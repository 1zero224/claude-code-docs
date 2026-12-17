---
title: 测试并启用从您的连接器注册
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test
description: 测试从您的连接器注册，为您的用户启用该功能，并修复常见问题。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

借助[从您的连接器注册](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector)，Claude 中的对话框会向添加您的连接器的用户提供 **Continue with Claude** 选项。在您请求 Anthropic 启用之前，该功能对您的列表保持关闭状态。在此页面上，应用是指您的正式服务器所使用的 OAuth 应用，而不是您的测试应用。

## 开始之前

首先，[设置从您的连接器注册](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector)，并在您的测试服务器上检查结果。

要在 Claude Console 中找到连接器并请求对其进行审核，您需要一个同时拥有以下两个角色的 Claude 账户：

* **在 Console 组织中：** Admin 角色。
* **在拥有您列表的 claude.ai 组织中：** 一个可以管理列表的角色。在 Team 或 Enterprise 计划中，请使用 Owner 或 Primary owner。claude.ai 的 Admin 角色无法管理列表，自定义角色也可能无法使用。

## 测试您的连接器

每次点击 **Connect** 或 **Test again** 时，claude.ai 上您连接器的测试页面都会显示对话框。请先使用该页面，因为在 Anthropic 启用对话框之后，您无法将其限制为仅测试人员可见。测试不会启动审核。

进行测试时，您需要满足以下所有条件：

* 一个可以添加连接器的 Claude 账户。如果可以，请使用 Free、Pro、Max 或 Ultra 计划的账户。在 Team 或 Enterprise 计划中，测试可能会被阻止，或者会为整个组织添加连接器。
* 您的产品中不存在使用该 Claude 账户电子邮件地址的账户，以便测试创建一个新账户。
* 一个未登录您产品的浏览器。

如果应用 **Settings** 选项卡上的 **Who can link** 显示为 **Test users only**，请在部署之前完成以下事项：

* 将该账户的电子邮件地址添加到 **Test users** 列表中。
* 仅向您的测试用户显示登录按钮，例如通过检查 cookie。否则，访问您登录页面的所有人都会看到一个对他们无效的按钮。
* 确保您的登录页面能将该浏览器识别为测试人员的浏览器。

要运行测试，请按照以下步骤操作：

<Steps>
  <Step title="部署您的更改">
    部署到您的列表所使用的授权服务器。
  </Step>

  <Step title="打开测试页面">
    在 Console 中应用的 **Settings** 选项卡上，在 **Connectors** 下找到您的连接器。以您选择用于测试的账户身份打开测试页面：

    * **您在 Console 中使用的账户：** 在连接器所在行中，点击 **Test sign-in**。
    * **其他账户：** 从该行的菜单中选择 **Copy test link**，然后以该账户身份打开链接。
  </Step>

  <Step title="以新用户身份注册">
    在测试页面上，点击 **Connect**。在 Claude 的对话框中，点击 **Continue with Claude**，然后完成连接。您应该会看到与测试服务器上相同的页面。
  </Step>

  <Step title="重新登录">
    退出您的产品并返回测试页面。点击 **Test again**，点击 **Continue with Claude**，然后完成连接。您应该会进入与之前相同的账户。
  </Step>

  <Step title="从您的登录页面登录">
    再次退出您的产品并返回测试页面。点击 **Test again**，然后点击 **Use a different login**。您应该会看到您的登录页面。点击您的 Claude 登录按钮并完成连接。您应该会进入与之前相同的账户。
  </Step>

  <Step title="清理">
    从 Claude 中移除连接器，删除测试在您产品中创建的账户，然后退出登录。
  </Step>
</Steps>

如果某个步骤未得到其描述的结果，请参阅[连接器故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#troubleshooting)。

## 启用对话框

Anthropic 会在启用对话框之前审核连接器。通常，您应在应用处于 **Active** 状态、对任何 Claude 用户开放且没有其他未完成的审核时请求审核。之前的连接器请求也算作未完成的审核。

在您[测试连接器](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-your-connector)之后，要请求审核，请按照以下步骤操作：

<Steps>
  <Step title="向任何 Claude 用户开放应用">
    如果应用的状态为 **Testing**，请[发布应用以供审核](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app)。如果应用仅限于您的组织，请[向其他人开放](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app)。当其状态为 **Active** 且 **Who can link** 显示为 **Any Claude user** 时继续。
  </Step>

  <Step title="向所有人显示登录按钮">
    通过对话框注册的用户需要使用该按钮再次登录。
  </Step>

  <Step title="发起请求">
    在 Console 中切换到您组织的[默认工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#how-workspaces-work)，因为从其他工作区发起的请求会失败。在应用的 **Settings** 选项卡上，在 **Connectors** 下，点击 **Submit for review**。
  </Step>

  <Step title="选择您的连接器">
    在 **Submit connectors for review** 对话框中，选择最多 10 个其服务器使用此应用客户端 ID 的连接器。然后，点击 **Submit for review**。
  </Step>
</Steps>

Anthropic 不会通过电子邮件发送结果，因此请查看连接器所在行中的 **Sign-up with Claude** 列：

| 状态 | 含义 |
| ----- | ----- |
| **Test link only** | 对话框仅在测试页面上显示。 |
| **In review** | Anthropic 正在审核该连接器。 |
| **Live** | 对话框会在大约 2 小时内呈现给您的用户。对话框一出现，请立即[从您的列表进行测试](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-from-your-listing)。 |
| **Not approved** | 要了解原因，请联系 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。您可以再次请求审核。 |

已批准的连接器在 Anthropic 启用对话框之前会显示 **Test link only**，因此请勿再次提交。要了解 Anthropic 是否已批准您的连接器，请联系 Anthropic 支持。

要关闭对话框，请联系 Anthropic 支持。关闭同样需要大约 2 小时。

Console 可能允许您[随应用审核一起提交连接器](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#include-connectors)。某些更改和数据设置会[阻止或取消请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#if-you-cant-request-a-review)。

## 从您的列表进行测试

请使用一个 Free、Pro、Max 或 Ultra 计划的 Claude 账户，该账户既未添加您的连接器，也没有您产品中的账户。请使用未登录您产品的浏览器。

从您的列表中添加连接器。在 Claude 的对话框中，点击 **Continue with Claude** 并完成连接。您应该会看到与测试页面上相同的页面。

如果测试失败，请让Anthropic 支持在您修复问题期间关闭对话框。

要查找意外结果的原因，请参阅[连接器故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#troubleshooting)。要以新用户身份重复测试，请从 Claude 中移除连接器，删除您产品中的测试账户，然后退出登录。

## 故障排除

有关 `auth.claude.com` 返回的错误，请参阅[登录错误](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors)。

### 不显示对话框

首先，检查 Anthropic 是否已[启用对话框](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#turn-on-the-dialog-box)。如果启用时间不到 2 小时，请等待后重试。

在诸如以下这些情况下，Claude 不会显示对话框。其中一些取决于用户的账户：

* 该用户已经添加了连接器，并已完成登录您的产品。要再次看到对话框，请移除连接器并重新添加。
* 该用户属于 Claude Enterprise 组织。
* 该用户正在为其整个 Team 组织添加连接器。成员在首次连接时会看到对话框。
* 管理员管理成员登录您连接器的方式。

有些取决于连接器：

* 在连接之前，您的连接器会在 Claude 中显示一个表单，例如区域选择器、服务器 URL 字段或其他必填字段。
* 该用户将您的服务器添加为自定义连接器。
* 连接器的按钮显示为 **Reconnect** 或 **Re-authorize**，例如在连接失败之后。

有些取决于用户进行连接的位置：

* 该用户使用 Claude for iOS 或 Claude for Android。
* 该用户添加了一个包含您的连接器及其他连接器的插件（连接器和工具的捆绑包）。对话框仍可能在稍后插件设置期间出现。

[测试页面](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-your-connector)是一个例外：它也可以为 Enterprise 账户显示对话框。

### 对话框中的两个选项效果相同

要查找原因，请按顺序检查以下各项：

1. **浏览器已登录您的产品：** 对于这两个选项，您的服务器可能都会直接跳到您的权限屏幕。请退出登录后重试。
2. **您的授权 URL 有自己的 `idp_hint` 值：** Claude 不会添加 `idp_hint=claude`。请告知Anthropic 支持您的 URL 有自己的值。
3. **您的服务器未读取该参数：** 检查处理 `idp_hint` 的代码。

### 您的连接器缺失或没有测试按钮

请检查以下原因：

* 您的 Claude 账户未同时拥有[这两个角色](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#before-you-begin)：Console Admin 以及一个可以管理列表的角色。
* 列表未发布、未经 **Verified**，或有多个服务器地址。
* 列表的 **Authentication requirement** 不是 **Always required**，或者连接器在连接之前会在 Claude 中显示表单。

### Claude 的批准页面显示 Can’t sign in to Example

<Warning>
  如果 Anthropic 尚未批准该应用，那么在您开放应用后，不是测试用户的成员将无法登录。您可以在同一次保存中将最多 10 名成员添加为测试用户，以保留他们的登录权限。
</Warning>

[向其他人开放应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app)。结果取决于应用的批准情况：

* **Anthropic 已批准该应用：** 几分钟后任何人都可以登录。
* **Anthropic 尚未批准该应用：** 在批准之前，只有测试用户可以登录。

当 **Who can link** 仅限于您的组织时，您的 Claude Console 组织之外的人员会看到此消息。

### 测试人员无法登录，且 Who can link 显示为 Test users only

将测试人员的电子邮件地址添加到应用的 **Test users** 列表中。请参阅[添加测试用户](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#manage-test-users)。

### 用户返回时 Claude 的请求已丢失

如果您的会话 cookie 为 `SameSite=Strict`，请将其更改为 `SameSite=Lax`。如果您的服务器在登录时重置会话，请将该请求转移到新会话中。

### 表单提交后浏览器停留在您的页面上

如果您的内容安全策略（Content Security Policy）包含 `form-action` 指令，它可能会阻止重定向。请将 `https://auth.claude.com` 和 Claude 的 `redirect_uri` 的源添加到其中。

## 特殊情况

### 随应用审核一起提交连接器

当您发布应用时，Console 的对话框可能会显示 **Include your connectors**。这样，Anthropic 在批准应用后即可立即在 Claude 中启用对话框。仅当您届时能够向所有人显示登录按钮时，才包含连接器。要包含连接器，请按照以下步骤操作：

<Steps>
  <Step title="测试每个连接器">
    针对每个连接器，按照[测试您的连接器](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#test-your-connector)进行操作。
  </Step>

  <Step title="发布时包含连接器">
    开始[发布应用以供审核](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app)。在提交之前，在 **Include your connectors** 下，选择最多 10 个其服务器使用此应用客户端 ID 的连接器。Console 会在提交应用后立即提交这些连接器。
  </Step>

  <Step title="向所有人显示按钮">
    应用状态一变为 **Active** 就立即执行此操作。
  </Step>

  <Step title="检查每个连接器的状态">
    请参阅[连接器状态](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#turn-on-the-dialog-box)。Anthropic 可能会批准应用而不批准某个连接器。
  </Step>
</Steps>

如果应用已在审核中，**Settings** 选项卡上 **Connectors** 下的 **Submit for review** 可能可用。您可以从默认工作区使用它将连接器添加到同一审核中，以代替第 2 步。其他步骤保持不变。

### 如果审核请求被阻止或取消

有两种情况会阻止或取消连接器审核请求：

* **对应用的更改启动了审核：** 这会取消未完成的请求，其连接器将恢复为 **Test link only** 或 **Not approved**。请在应用审核结束后再次请求审核。
* **您的 Console 组织具有数据设置，例如零数据保留、HIPAA 就绪或客户管理的加密密钥：** 您无法在 Console 中提交连接器。请改为联系 Anthropic 支持。
