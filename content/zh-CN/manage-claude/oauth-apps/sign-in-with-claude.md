---
title: 让用户使用 Claude 登录
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude
description: 让您的用户从您的连接器或主页使用 Claude 注册或登录您的应用程序。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

将 Claude 添加为登录选项，让 Claude 用户成为您的用户。他们可以从您在 Claude 中的 connector（连接器）或从您的应用或网站，使用其 Claude 账户注册或登录。您会收到他们批准共享的姓名和电子邮件地址，但永远不会收到他们的 Claude 凭据。

## 为什么要将 Claude 添加为登录选项

使用 Claude 登录可以帮助您实现以下目标：

* **获取新用户：** 当用户添加具有[已验证列表](https://claude.com/docs/connectors/verification#list-your-own-connector)的连接器时，他们可以在 Claude 内部注册。
* **减少注册时的流失：** 新用户使用其 Claude 账户注册，而无需创建单独的登录凭据。
* **随处提供统一登录：** 同一个账户既可用于您的连接器，也可用于您的应用或网站。

如需让客户为您产品中的 Claude 用量付费，请使用另一项独立功能 [Linked billing](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing)。

## 使用 Claude 登录的工作原理

您只需注册一个 OAuth 应用，您的连接器和您的产品都使用它。登录流程如下：

1. 用户从您的连接器或您的登录页面选择 Claude，并登录 Claude。
2. Claude 的批准页面会显示您的应用名称及其请求的内容：用户账户的标识符，以及（如果您请求）其电子邮件地址和姓名。
3. 用户批准该请求，浏览器返回到您的服务器。
4. 您的应用会收到一个包含这些详细信息的已签名 ID 令牌。

对于仅请求这些详细信息的登录，除非该应用仅限于您的组织使用，否则用户[不需要拥有 Claude 组织](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes)。批准该登录并不会让您的应用代表用户使用 Claude 或向用户计费。

使用 Claude 登录基于 [Claude Platform OAuth](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/overview)。每次登录都是一个带有 “Proof Key for Code Exchange”（代码交换证明密钥），即 PKCE 的 OpenID Connect（OIDC）授权码流程，Anthropic 是 OpenID 提供方。

<Card title="设置您的登录应用" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup">
  将您的产品注册为 OAuth 应用并获取其客户端 ID
</Card>

## 让用户从您的连接器注册

当有人从列表或聊天中的建议添加您的连接器时，Claude 中的对话框会提供 **Continue with Claude** 选项。随后，负责处理连接器登录的授权服务器会让该用户使用 Claude 登录并创建其账户。用户返回 Claude 时，连接器已完成连接。

在您[请求 Anthropic 开启该对话框](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#turn-on-the-dialog-box)之前，您的列表不会显示该对话框。

有关其优势以及用户看到的内容，请阅读[为您的连接器添加 Claude 登录选项](https://claude.com/docs/connectors/building/sign-in-with-claude)。如需构建该流程，请按照[让用户从您的连接器注册](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector)操作。

## 让用户从您的产品登录

在您的登录页面上添加一个[Claude 登录按钮](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/buttons#sign-in-with-claude)。每次点击时，您的应用会将用户发送到 Claude，用返回的代码换取 ID 令牌，并查找或创建其账户。有关步骤和代码示例，请按照[如何让用户登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow)操作。

如需稍后获取新的 ID 令牌（例如检查用户的访问权限是否已结束），请请求 [offline access](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#refresh-token)（离线访问）。带有离线访问的登录会创建一个[登录连接](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-connections)，您或用户都可以结束该连接。

## 向任何 Claude 用户开放您的应用

新应用最初处于测试阶段，只有其测试用户可以登录。如需让其他人登录，您需要发布该应用，并由 Anthropic 进行审核。请参阅[发布应用以供审核](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#publish-the-app)。

## 注意事项

在开始构建之前，请检查以下几点：

* **您的组织：** 您需要一个使用第一方 Claude API（`api.anthropic.com`）的 Claude Console 组织。请参阅[设置要求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#prerequisites)。
* **您的用户：** Claude Enterprise 组织中的部分用户[无法使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors)，即使他们之前是通过这种方式注册的。请为每个账户提供另一种登录方式。
* **您的连接器的覆盖范围：** 部分用户[永远不会看到该对话框](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector-test#when-claude-doesnt-send-the-parameter)，例如 Claude Enterprise 组织的成员以及使用 Claude 移动应用的用户。
* **您的应用：** 如果桌面应用、移动应用或 CLI 应用[等待登录结果](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#if-an-app-starts-the-sign-in)，请不要让它从您的后端获取结果（例如通过轮询）。否则，其他人可能会以您用户的身份登录。

## 参考

<CardGroup cols={2}>
  <Card title="登录范围、令牌和声明" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims">
    登录请求和 ID 令牌所使用的值
  </Card>

  <Card title="OAuth 端点和参数" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters">
    端点、客户端身份验证和错误
  </Card>
</CardGroup>
