---
title: 让用户从您的连接器注册
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector
description: 让新用户在 Claude 中添加您的连接器时注册您的应用程序。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

新用户可以在添加您的连接器时[使用 Claude 注册](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude)。当有人从 [Connectors Directory](https://claude.com/docs/connectors/directory)（连接器目录）或[聊天建议](https://claude.com/docs/connectors/building/directory-vs-custom#suggested-connectors)中添加它时，会出现一个对话框，提供 **Continue with Claude** 选项。

要了解其优势以及您的用户会看到什么，请先阅读[将 Claude 添加为您连接器的登录选项](https://claude.com/docs/connectors/building/sign-in-with-claude)。本页面介绍您需要构建的内容。

## 从您的连接器注册的工作原理

该流程从用户在 Claude 对话框中的选择开始：

* **Continue with Claude** 会在 Claude 发送给您的请求中添加参数 `idp_hint=claude`。它要求您使用 Claude 让该用户登录，并跳过您的登录表单。
* **Use a different login** 则不包含该参数。

使用 Claude 登录涉及两个独立的请求，第二个请求嵌套在第一个请求中：

* **Claude 的请求**发送到您的 “authorization server”（授权服务器），请求访问该用户在您这里的账户。
* **您的登录请求**发送到 `auth.claude.com`，询问该用户是谁。用户在 Claude 的批准页面上批准该请求。

无论从[哪个显示该对话框的位置](https://claude.com/docs/connectors/building/sign-in-with-claude#where-claude-offers-the-sign-in-option)发起，Claude 的请求都是相同的，因此一次实现即可覆盖所有位置。

## 开始之前

您需要满足以下所有条件：

* 一个远程连接器，其目录条目的 **Authentication requirement** 设置为 **Always required**。
* 连接器连接之前，Claude 中没有任何表单，例如区域选择器或服务器 URL 字段。
* 该连接器的[已验证目录条目](https://claude.com/docs/connectors/verification#list-your-own-connector)（Verified listing），而不是社区目录条目（Community listing）。该目录条目必须已发布，并且只有一个服务器地址。
* 在 [Claude Console 组织](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#prerequisites)中拥有 Admin 角色。
* 一个位于[您能证明自己控制的域名](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#check-the-app-first)上的主页。
* 对您的授权端点和登录页面的控制权，即使它们由供应商托管。
* 对于[机密客户端](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type)，需要让您的授权服务器能够[以您的应用身份进行认证](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#client-authentication)的方式，例如客户端密钥，或来自 AWS、Google Cloud 或 Kubernetes 的客户端断言。
* 一个 “permission screen”（权限页面）：即用户允许某个 OAuth 客户端（例如 Claude）访问其在您这里的账户的页面。
* 一个测试服务器：您的连接器及其授权服务器的副本，且不被您的目录条目使用。
* 为了测试和审核，需要一位使用同一 Claude 账户在 claude.ai 上[管理您目录条目](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#before-you-begin)的 Console Admin。

## 步骤 1：设置您的 OAuth 应用

在 Claude Console 中为您的产品和连接器使用同一个 OAuth 应用。每个应用会为同一用户分配不同的标识符（`sub`），因此两个应用可能导致产生两个账户。要为您的连接器准备好应用，请按以下步骤操作：

<Steps>
  <Step title="打开或创建应用">
    使用第一个符合的情况：

    * 如果您的产品已支持使用 Claude 登录，请打开该应用，即使您另有一个用于 Linked billing 的应用。
    * 否则，[创建一个属于机密客户端的应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup)。
  </Step>

  <Step title="添加重定向 URI">
    <Warning>
      在已上线的应用上，新的重定向 URI 可能会触发审核，从而可能将登录限制为仅测试用户。请先参阅[更改已上线的应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#change-a-live-app)。
    </Warning>

    在 **Settings** 选项卡上，添加一个指向您授权服务器的重定向 URI，除非已注册的 URI 中已有一个指向它。点击 **Save changes**。
  </Step>

  <Step title="设置客户端认证">
    对于机密客户端，请[设置客户端认证](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#set-up-client-authentication)，使其也接受您的授权服务器。
  </Step>

  <Step title="设置谁可以登录">
    检查 **Settings** 选项卡上的 **Who can link** 设置：

    * **Limited to your organization**：开放应用可能会导致非测试用户的成员在 Anthropic 批准之前无法登录。要继续，请[向其他人开放应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app)。
    * **Test users only：**[添加您的测试用户](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#manage-test-users)。
  </Step>
</Steps>

### 创建测试应用

为您的测试服务器创建一个相同客户端类型的独立应用，并以相同方式进行设置。使用测试服务器的重定向 URI，并将此应用的客户端 ID 提供给该服务器。您无需发布测试应用。

## 步骤 2：在您的登录页面添加 Claude 按钮

在您的其他选项旁边添加一个[Claude 登录按钮](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/buttons#sign-in-with-claude)。使用 Claude 注册的用户在您这里没有密码，因此他们回访时需要这个按钮。[有些用户永远不会看到该对话框](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#when-claude-doesnt-send-the-parameter)，因此请确保页面对他们仍然可用。此外，请[为失去 Claude 访问权限的用户做好准备](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#lost-access)。

### 可选：添加 Continue with Claude 页面

当 Claude 发送 `idp_hint=claude` 时，您可以将用户直接重定向到 Claude 的批准页面。如果您希望他们先看到您的网站，请显示一个只有一个按钮的页面，该按钮使用任一[允许的措辞](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/buttons#sign-in-with-claude)。请在页面上注明您的产品名称，因为用户可能来自并非由您发布的插件（一组连接器和工具的集合）。

## 步骤 3：处理 Claude 的请求

如果用户点击了 **Continue with Claude**，Claude 会将浏览器发送到带有 `idp_hint=claude` 的授权端点。此处，`CLAUDE_CLIENT_ID` 是您的服务器为 Claude 使用的客户端 ID，而不是您 OAuth 应用的客户端 ID：

```text wrap
https://auth.example.com/authorize?response_type=code&client_id=CLAUDE_CLIENT_ID&...&idp_hint=claude
```

要让用户登录并完成连接，请按以下顺序处理 Claude 的每个请求：

<Steps>
  <Step title="保存 Claude 的请求">
    像验证任何其他授权请求一样验证 Claude 的请求。将其与当前时间一起保存在浏览器会话中，并以一个新的随机值作为键。在您的页面中传递该值，以免两个打开的标签页相互混淆。
  </Step>

  <Step title="选择先发生什么">
    使用第一个符合的情况：

    * 如果用户已登录您的产品，请直接跳到您的权限页面。您也可以将其视为未登录。
    * 如果请求包含 `idp_hint=claude`，请立即发送您的登录请求，或先显示您的[可选页面](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector#continue-page)。每个已保存的请求只对该参数处理一次，以免用户陷入重定向循环。
    * 否则，显示您的登录页面。如果用户点击其中的 Claude 按钮，则继续下一步。如果他们以其他方式登录，则直接跳到您的权限页面。
  </Step>

  <Step title="发送您的登录请求">
    按照[将用户发送到 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#start-the-sign-in)中的描述构建请求，并做以下更改：

    * 发送指向您授权服务器的重定向 URI。
    * 将该随机值作为您的 `state` 发送，替代示例中创建的值。
    * 以该随机值为键存储您的 `nonce` 和 code verifier。
    * 不要重用 Claude 请求中的任何值。
    * 不要在 `scope` 中包含 `offline_access`，因为带有它的新登录可能会终止您产品中[该用户的刷新令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#refresh-rules)。如需获取刷新令牌，请在用户从您的产品登录时请求。
  </Step>

  <Step title="让用户登录">
    要在用户返回时识别其身份，请按以下步骤操作：

    1. 通过您的 `state` 找到 Claude 的请求，并[检查回调的 `iss`](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#handle-the-callback)。
    2. [交换授权码](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#exchange-the-code-for-tokens)并[验证 ID 令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#validate-the-id-token)。
    3. 先按 `sub`、再按电子邮件地址[查找其账户](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#map-the-user-to-your-own-account-data-model)。匹配的地址可能[需要先登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector#handle-other-outcomes)。
    4. 如果他们没有账户，请在创建账户之前[展示您的隐私政策和您自己的条款](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#sign-in-data)。

    如果您的服务器在登录时会重置会话，请将 Claude 的请求转移到新会话中。
  </Step>

  <Step title="显示您的注册步骤">
    对于新账户，如果您有注册步骤，请在同一浏览器会话中显示它们。请保持简短，因为 Claude 的请求有效期为 30 分钟。
  </Step>

  <Step title="始终显示您的权限页面">
    任何人都可以在 URL 中添加 `idp_hint=claude`，因此该参数无法证明用户或发送请求的 OAuth 客户端的身份。在此页面上，用户可以看到是哪个客户端在请求访问，以防它不是 Claude。请显示以下详细信息：

    * 客户端的名称
    * 客户端 `redirect_uri` 的主机
    * 该用户在您这里的账户的电子邮件地址
  </Step>

  <Step title="保护您的权限页面">
    有人可能诱使浏览器登录到错误的账户，例如通过电子邮件发送的登录链接。页面上的电子邮件地址能让用户察觉到这一点。为确保他们看到的账户就是要连接的账户，请添加以下保护措施：

    * 将允许按钮设为受您的 “cross-site request forgery”（跨站请求伪造），即 CSRF 防护覆盖的 `POST` 表单，并使用与会话绑定的令牌。
    * 在表单中放入所显示账户的 ID。表单提交时，仅当该 ID 与此浏览器会话中已登录的账户匹配时才继续。否则，显示您的登录页面，或为当前已登录的账户再次显示该页面。
    * 不要允许其他网站在框架（frame）中显示该页面。
  </Step>

  <Step title="完成 Claude 的请求">
    如果您保存 Claude 请求的时间不到 30 分钟，请使用您的授权码和 Claude 的 `state` 重定向到其 `redirect_uri`。表单提交后的任何重定向都请使用状态码 302 或 303，因为 307 会将表单内容发送给客户端。
  </Step>
</Steps>

您的页面可能会在小型浏览器窗口或手机浏览器中打开，因此请检查它们在该尺寸下能否正常工作。

### 处理其他结果

除非某行另有说明，否则此表中的重定向均使用 Claude 请求中的 `redirect_uri` 和 `state`。

| 结果 | 处理方式 |
| ----- | ----- |
| 电子邮件地址与现有账户匹配，且用户必须先[登录该账户](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#map-the-user-to-your-own-account-data-model) | 保留 Claude 的请求并要求重新登录。如果他们登录了该账户，则将其关联，并在您的权限页面继续。如果他们登录了其他账户，则不要关联。 |
| 您将已登录的用户视为未登录，而他们以其他身份登录 | 由您决定使用哪个账户。让用户登录该账户，并在您的权限页面上注明该账户。不要将 `sub` 存储在浏览器先前已登录的账户上。 |
| 您的登录请求返回 [`access_denied`](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors) | 保留 Claude 的请求，并显示带有取消选项的登录页面。如果用户取消，则使用 `error=access_denied` 重定向。 |
| 用户在您的权限页面上拒绝 | 使用 `error=access_denied` 重定向。 |
| 您的登录请求因其他原因失败 | 保留 Claude 的请求并提供重试选项。如果仍然失败，则使用 `error=server_error` 重定向。 |
| 返回的 `state` 既不匹配已保存的请求，也不匹配您的产品发起的流程，或者 `iss` 缺失或错误 | 重定向到您自己网站上的错误页面，而不是 Claude 的 `redirect_uri`。 |
| 您保存 Claude 请求的时间距重定向已超过 30 分钟 | 不要重定向，因为 Claude 会拒绝它。请用户从 Claude 重新连接。 |

## 在测试服务器上检查结果

将您的更改部署到测试服务器。您需要以下内容：

* 一个未登录您产品的浏览器
* 一个 Claude 账户，其电子邮件地址在测试服务器上没有对应账户，并且在测试应用的 **Test users** 列表中

要检查该流程，请按以下步骤操作：

<Steps>
  <Step title="连接测试服务器">
    以该 Claude 账户身份，将您的测试服务器作为自定义连接器添加到 Claude 并进行连接。
  </Step>

  <Step title="添加参数">
    当浏览器到达您的授权端点时，在 URL 中添加 `&idp_hint=claude` 并重新加载。如果端点立即重定向，请从浏览器的网络面板中复制其 URL。如果您有 **Continue with Claude** 页面，请点击其中的按钮。
  </Step>

  <Step title="登录并批准">
    使用该 Claude 账户登录。您应该会看到 Claude 的批准页面。批准请求后，您应该会看到您的注册步骤（如果有），然后是您的权限页面。检查您的隐私政策和条款是否在账户创建之前显示。
  </Step>

  <Step title="允许访问">
    您应该会返回 Claude，且连接器已连接。然后，移除该自定义连接器。
  </Step>
</Steps>

如果某个步骤未产生所描述的结果，请参阅[连接器故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#troubleshooting)。

在您[完成测试并请求 Anthropic 开启](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test)之前，您目录条目的对话框将保持关闭状态。

## 如果用户先从您的产品登录

登录您的产品不会将您的连接器添加到 Claude。为帮助您的用户添加它，请在登录后的页面上放置一个 **Connect to Claude** 按钮，并将其链接到您的目录条目 URL：

```text wrap
https://claude.ai/directory/connectors/SLUG
```

将 `SLUG` 替换为您目录条目的 slug。有关此 URL 的更多信息，请参阅[分享安装链接](https://claude.com/docs/connectors/building/directory-vs-custom#share-an-install-link)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="测试并开启从您的连接器注册" icon="check" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test">
    使用您的目录条目进行测试，并向 Anthropic 申请开启对话框
  </Card>
</CardGroup>
