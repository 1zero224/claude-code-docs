---
title: 验证 ID 令牌签名
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures
description: 检查 ID 令牌是否来自 Anthropic，并修复算法错误。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

Anthropic 会对来自 [使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude) 的每个 “ID token”（ID 令牌）进行签名，以便您的应用检查该令牌是否真实。签名使用 ES256 或 RS256 两种算法之一。在您于 Claude Console 中将应用切换为 RS256 之前，Anthropic 会为您的应用使用 ES256。

如果您的库或服务拒绝了 ID 令牌，请将令牌头部中的 `alg` 值与其预期的算法进行比较。如果两者不同，或者您没有使用库，请采用第一个适用的方法：

* **[将您的库或服务设置为 ES256](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#signing-algorithm)：** 如果您的库或服务预期 RS256，但能够验证 ES256，请使用此方法。
* **[将您的应用切换为 RS256](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#switch-to-rs256)：** 如果您的库或服务无法验证 ES256，请使用此方法。
* **[自行验证签名](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#verify-the-signature)：** 如果没有库为您选择密钥，请使用此方法。

签名验证通过后，请[检查 ID 令牌的声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#validate-the-id-token)。

## 将您的库或服务设置为 ES256

在下表或您的库或服务的文档中找到算法设置：

| 库或服务 | 设置 |
| ----- | ----- |
| `openid-client` v5 | 在客户端的元数据中将 `id_token_signed_response_alg` 设置为 `ES256`。 |
| NextAuth.js v4 | 在提供商的 `client` 选项中将 `id_token_signed_response_alg` 设置为 `ES256`。 |
| Spring Security | 配置一个返回 ES256 作为预期算法的解析器。有关 OAuth 2.0 登录，请参阅 [Advanced Configuration](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/advanced.html)。 |
| WorkOS | 在 OIDC 连接的 **Advanced settings** 中，将 WorkOS 的 **ID token signing algorithm** 设置为 ES256。请参阅 WorkOS 文档中的 [ID token signing algorithm](https://workos.com/docs/integrations/oidc)。 |

## 将您的应用切换为 RS256

切换会在 2 分钟内生效。在此之前，ID 令牌可能使用任一算法，因此如果可以，请同时接受两种算法。只接受其中一种算法的库可能会在此期间拒绝登录。

您需要在 Claude Console 组织中拥有 Admin 角色。从 [OAuth apps](https://platform.claude.com/customers/oauth-apps) 页面打开您的应用。在 **Settings** 选项卡上，将 **ID token signing algorithm** 设置为 **RS256**，然后点击 **Save changes**。

只有此切换会改变 Anthropic 对您的 ID 令牌的签名方式。您的库或服务中的设置只会改变其接受的内容。

此切换适用于登录和刷新。它不会更改 `sub`，也不会撤销刷新令牌。要切换回来，请将 **ID token signing algorithm** 设置为 **ES256**。

## 自行验证签名

ID 令牌的头部指明了签名所用的算法（`alg`）和密钥（`kid`）。有关密钥类型，请参阅[签名算法和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#signing-algorithm-and-keys)。要验证签名，请按照以下步骤操作：

1. 从[发现文档](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#discovery-document-values)中的 `jwks_uri` 获取密钥。
2. 检查 `alg` 是否为 Claude Console 中您应用的 **Settings** 选项卡上的 **ID token signing algorithm**。拒绝任何其他算法。在[算法切换](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#switch-to-rs256)期间，同时接受 ES256 和 RS256。
3. 选择 `kid` 和 `alg` 与头部匹配的密钥。
4. 如果没有匹配的密钥，请重新获取密钥，因为密钥会轮换。
5. 如果仍然没有匹配项，请拒绝该 ID 令牌。
6. 使用适用于您所用语言的加密库，用该密钥验证签名。
