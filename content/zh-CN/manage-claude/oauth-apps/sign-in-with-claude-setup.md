---
title: 设置并发布您的登录应用
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup
description: 创建您的 OAuth 应用，进行测试，并向您的用户开放。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

要支持[使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude)，请在 Claude Console 中创建一个 OAuth 应用（步骤 1–3），然后[编写使用该应用的登录代码](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#write-the-code)（步骤 4）。之后，对其进行测试（步骤 5）并发布（步骤 6）。

## 开始之前

您需要在 [Claude Console](https://platform.claude.com/) 组织中创建应用，而不是在 claude.ai 组织中创建。该组织必须使用第一方 Claude API（`api.anthropic.com`）。如果您仅通过云平台使用 Claude，请在 Claude API 上为该应用创建一个单独的组织。

您还需要以下条件：

* 该组织中的 Admin 角色。
* 对于具有后端的应用，需要一种[以您的应用身份进行认证](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#client-authentication)的方式：可以是您在 Console 中创建的客户端密钥，也可以是签名的 JWT。JWT 来自 AWS、Google Cloud 或 Kubernetes 等[身份提供商](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#set-up-client-authentication)。

## 步骤 1：选择客户端类型

类型取决于您的应用是否有后端，即由您运行的服务器：

* **您的应用有后端**：选择机密客户端（confidential client）。您的后端使用签名的 JWT（称为客户端断言，`private_key_jwt`）或客户端密钥来认证您的应用。您将在步骤 3 中进行设置。只有此类型可以添加 Linked billing。
* **您的应用仅在浏览器中运行**：添加一个后端并选择机密客户端，尽管 Console 将浏览器列在 **Public client** 下。令牌端点不支持 CORS。
* **您的桌面、移动或 CLI 应用没有后端**：选择公共客户端（public client）。它不发送凭据，因此跳过步骤 3。请参阅[公共客户端](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#public-clients)。

## 步骤 2：创建应用

<Warning>
  对于同一个人，每个应用会收到不同的用户标识符（`sub`），因此两个应用可能导致产生两个账户。在您的集成的整个生命周期内，请将登录保持在同一个生产应用上。
</Warning>

要创建应用，请按照以下步骤操作：

<Steps>
  <Step title="填写表单">
    在 Claude Console 中打开 [OAuth apps](https://platform.claude.com/customers/oauth-apps) 页面，然后点击 **Create**。输入以下值：

    * **App name**：您的用户在批准登录时看到的名称。
    * **What the app can do**：仅选择 **Sign in with Claude for individuals**。
    * **Authentication mode：**[您选择的客户端类型](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type)。
    * **Redirect URI**：登录后浏览器返回的地址，位于您的产品中或您的连接器的授权服务器上。请参阅[重定向 URI 规则](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#redirect-uri-rules)。
  </Step>

  <Step title="接受条款">
    勾选复选框，代表您的组织接受 [Linked Identity Terms](https://www.anthropic.com/legal/linked-identity-terms)（使用 Claude 登录的条款）。
  </Step>

  <Step title="完成表单">
    最后的点击操作取决于您的客户端类型：

    * **机密客户端**：点击 **Continue**，然后点击 **Skip for now**。您将在步骤 3 中设置客户端认证。
    * **公共客户端**：点击 **Create**。
  </Step>

  <Step title="复制客户端 ID">
    它位于新应用的页面上，并且是公开的。
  </Step>

  <Step title="添加您的主页和徽标">
    在 **Appearance** 选项卡上，添加您应用的主页并点击 **Save changes**。然后，上传其徽标。
  </Step>

  <Step title="添加其他重定向 URI">
    如果您的产品和连接器使用不同的重定向 URI，请在 **Settings** 选项卡上添加另一个，然后点击 **Save changes**。
  </Step>
</Steps>

## 步骤 3：设置客户端认证

公共客户端跳过此步骤。机密客户端使用以下方法之一。

### 使用客户端密钥

在应用的 **Client authentication** 选项卡上点击 **Create client secret**，然后按照提示操作。请复制该密钥，因为 Console 只显示一次。将其保存在您的后端，不要放入源代码中。

在请求正文中以 `client_secret` 发送它，以替代 `client_assertion_type` 和 `client_assertion` 字段。不支持 HTTP Basic 认证。

### 使用签名的 JWT

您的后端通过发送客户端断言（client assertion）来证明向 `auth.claude.com` 发出的请求来自您的应用。客户端断言是由您的身份提供商颁发给您后端的短期 JWT。要设置客户端身份验证，请按照以下步骤操作：

<Steps>
  <Step title="选择您的身份提供商">
    在应用的 **Client authentication** 选项卡上，选择您的 **Identity provider**，即为您后端的令牌签名的颁发者，例如 AWS、Google Cloud 或 Kubernetes。如需添加，请点击 **Register a new issuer**，填写相关信息，然后点击 **Register**，或参阅[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)。
  </Step>

  <Step title="设置匹配哪些令牌">
    设置一个 **Subject pattern**（主体模式），您后端令牌的 `sub` 声明须与之匹配，或在 **Advanced match options** 下设置声明条件。`auth.claude.com` 会接受来自您身份提供商且与这些条件匹配的任何令牌，因此请在后端允许的范围内尽可能收窄这些条件。有关模式的语法，请参阅[规则匹配语义](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#rule-matching-semantics)。
  </Step>

  <Step title="保存设置">
    点击 **Save**。该选项卡随后会显示 **Expected audience**。
  </Step>

  <Step title="颁发客户端断言">
    让您的身份提供商为您后端颁发客户端断言，其 `aud` 声明须与该受众完全一致。请保持较短的有效期，不超过您颁发者的[最长有效期](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#jwt-verification)（默认为 1 小时）：任何截获客户端断言的人都可以在其过期前使用它。
  </Step>
</Steps>

有关客户端断言必须包含的所有声明，请参阅[客户端断言声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#client-assertion-claims)。

有关每个提供商如何颁发令牌，请参阅[身份提供商](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#identity-providers)中的指南。如果其他 OpenID Connect（OIDC）提供商允许您设置 JWT 的受众（audience），它也可以作为[联合颁发者](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#federation-issuers)使用。

## 步骤 4：编写登录代码

添加将用户引导至 Claude 并让其登录的代码：

* **从您的应用或网站**：请按照[如何让用户登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow)操作。
* **从您的连接器**：请按照[让用户从您的连接器注册](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector)操作，它基于上述步骤构建。

## 步骤 5：添加测试用户并进行测试

新应用从测试状态开始，此时只有其测试用户才能登录。创建该应用的人已经是测试用户之一。要添加其他人（包括同事），请在应用的 **Settings** 选项卡上找到 **Test users**。输入每个人的 Claude 账户电子邮件地址，然后点击 **Add**。然后，点击 **Save changes**。有关列表的限制，请参阅[测试用户规则](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#test-user-rules)。

要进行测试，请以其中一位测试用户的身份登录。Claude 的批准页面应显示您应用的名称，并且令牌响应中应包含 `id_token`。

## 步骤 6：发布应用以供审核

测试登录后，发布应用，以便任何 Claude 用户都能登录。对于 Linked billing、仅限组织的应用、发票计费或位于欧盟的默认工作区，请先参阅[工作方式不同的应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#other-ways-to-publish)。

### 先检查应用

发布时可能会要求您添加一条 “DNS record”（DNS 记录），以证明您控制应用的域名。DNS 更改最多可能需要 48 小时才能生效，因此请在需要应用上线之前尽早开始。要设置 “homepage”（主页）并提前获取该记录，请使用应用页面上检查清单中的 **Prove your domain**（证明您的域名）步骤。

发布之前，请检查主页：

* 它已在该步骤中或在 **Appearance**（外观）选项卡上设置。
* 它位于您自己的域名上。托管服务的共享域名不符合要求。
* 您可以更改其域名的 DNS 记录，除非您的组织已经证明了该域名。

还请检查以下事项：

* 主页的主机名已确定，并且您需要的每个重定向 URI 都已注册。[之后的更改](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#change-a-live-app)可能会启动审核并限制登录，而且届时新的重定向 URI 必须位于[已证明的域名](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#domain-rules)上。
* 机密客户端已设置[客户端认证](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#set-up-client-authentication)。
* 您位于组织的[默认工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#how-workspaces-work)中。Console 无法从其他工作区发送审核。

### 发送应用以供审核

要发布应用，请按照以下步骤操作：

<Steps>
  <Step title="开始提交">
    请保存应用各个标签页上所有未保存的更改，因为在您保存之前，Console 不允许您发布。然后，在应用页面上点击 **Submit for review**。
  </Step>

  <Step title="证明您的域名">
    如果对话框显示 **Prove your domain**，请在您管理域名 DNS 的位置添加对话框提供给您的 TXT 记录。然后，点击 **Check**。当域名显示为 **Proven** 时，点击 **Continue**。
  </Step>

  <Step title="选择是否包含连接器">
    如果对话框显示 **Include your connectors**，请在选择任何连接器之前，参阅[随应用审核一起提交连接器](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#include-connectors)。
  </Step>

  <Step title="提交应用">
    如果对话框显示接受条款的复选框，请勾选它。然后，点击 **Submit for review**。
  </Step>
</Steps>

如果域名未显示 **Proven**，请参阅 Linked billing 部分的[如果您无法证明域名](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing/test-and-publish#if-you-cant-prove-the-domain)，该内容同样适用于您的应用。

之后，应用的状态将变为 **In review**，除非 Anthropic 立即批准。您的测试用户仍可登录。Anthropic 通常会将结果通过电子邮件发送给发布该应用的人：

* **Active**：任何 Claude 用户都可以登录。
* **Not approved**：只有测试用户可以登录。要申请再次审核，请联系 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 更改已上线的应用

以下更改会立即保存，并将已上线的应用重新送回审核：

* 新的名称、徽标或主页
* 新的重定向 URI，除非[域名规则](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#domain-rules)对其予以豁免

在审核期间，用户通常仍可登录，但他们看到的是您主页的主机名，而不是应用的名称和徽标。

<Warning>
  新的主页主机名会将登录限制为仅测试用户，直到 Anthropic 批准为止。
</Warning>

如果发生以下任一情况，则只有测试用户可以登录：

* 您添加、删除或更改了主页的主机名，包括 `www.` 或其他子域名。改回原值并不会解除限制。
* 主页的主机名包含或模仿 `claude` 或 `anthropic`。
* Anthropic 拒绝了该更改，或在 14 天后仍未批准。再次更改不会重新开始计算这 14 天。

## 将应用限制为您的组织或开放应用

面向您的 Claude Console 组织成员的应用无需审核。在 **Settings** 选项卡上的 **Who can link** 下，选择您的组织并保存。状态随后会显示为 **Active**，但其他人无法登录。

<Warning>
  之后将应用开放给其他人可能会导致成员无法登录，直到 Anthropic 批准为止。
</Warning>

要开放应用，请在 **Who can link** 下选择以下可用选项之一：

* **Any Claude user**：如果 Anthropic 已批准该应用，则可用。主页必须位于已证明的域名上。
* **Test users only**：如果尚未批准，则可用。在保存之前，在 **Test users** 下添加最多 10 名成员，然后[发布应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app)。

## 规则和特殊情况

### 工作方式不同的应用

在以下情况下，发布和更改的工作方式有所不同：

| 情况 | 不同之处 |
| ----- | ----- |
| 应用还提供 Linked billing | 对于 Linked billing，请按照[测试并发布您的应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing/test-and-publish)操作。本页上的登录规则仍然适用。 |
| 仅您组织的成员登录 | 该应用[无需审核即可上线](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#open-an-organization-app)，并且在更改审核期间成员仍可登录。 |
| Anthropic 向您的组织开具发票 | 应用在您发布后立即上线，且更改无需审核。请参阅[如果您的组织使用发票计费](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing/test-and-publish#with-invoiced-billing)。 |
| 您的默认工作区位于欧盟 | Console 无法发送应用或更改以供审核。请联系 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。 |

### 测试用户规则

**Test users** 列表有以下规则：

* 最多可容纳 10 人。
* 地址必须与账户地址完全匹配，但不区分大小写。`name+test@example.com` 与 `name@example.com` 是不同的地址。
* 不在列表中的任何人都会看到一条消息，提示该应用正处于测试阶段。如果他们返回您的应用，您的应用会收到 `access_denied`。
* 删除某个地址后，您的应用为该用户持有的令牌可能在过期前仍然有效。

### 域名规则

“domain”（域名）是不带前导 `www.` 的主机名，因此位于 `https://www.example.com` 的主页，其域名为 `example.com`。您的应用的域名就是其主页的域名。已证明的域名涵盖其自身及其子域名，并且会保持已证明状态。

要发布应用，您只需证明主页的域名。重定向 URI 可以位于其他域名上，例如认证服务商的域名。要发送更改以供审核，您的主页必须位于已证明的域名上，除非您只是删除主页或徽标。

应用上线后，以下规则适用于重定向 URI 更改：

| 更改 | 必须位于已证明域名上的内容 | 是否启动已上线应用的审核 |
| ----- | ----- | ----- |
| 添加位于 `localhost`、`127.0.0.1` 或 `[::1]` 上的 URI | 无 | 否 |
| 添加与主页或已注册重定向 URI 位于同一已证明域名下的 URI | 新 URI 和主页 | 否 |
| 添加位于任何其他域名上的 URI | 新 URI 和主页 | 是 |
| 删除 URI 或重新排序 | 无 | 否 |

在审核期间，任何重定向 URI 更改都需要主页位于已证明的域名上。每个非本地的新 URI 也是如此。已注册的 URI 无需证明。
