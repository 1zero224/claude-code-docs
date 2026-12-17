---
title: 登录范围、令牌和声明
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims
description: 查找使用 Claude 登录时的范围、令牌、声明和错误。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

本页面列出了[使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude)特有的值和规则。

[OAuth 端点和参数](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters)涵盖登录与 [Linked billing](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing) 共有的内容：端点、客户端身份验证、令牌请求、有效期、重定向 URI 规则和[术语定义](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#terms)。当两个页面有所不同时，登录请求请以本页面为准。

## 发现文档

“Discovery document”（发现文档）位于 `https://identity.anthropic.com/users/.well-known/openid-configuration`。请从其 `jwks_uri` 获取签名密钥，而不要将其硬编码。如果该文档未列出您需要的端点，请使用 OAuth 端点和参数中的[端点 URL](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#endpoints)。

该文档包含以下值：

| 字段 | 值 |
| ----- | ----- |
| `issuer` | `https://identity.anthropic.com/users` |
| `authorization_endpoint` | `https://auth.claude.com/oauth/authorize` |
| `pushed_authorization_request_endpoint` | `https://auth.claude.com/v1/oauth/par` |
| `token_endpoint` | `https://auth.claude.com/v1/oauth/token` |
| `jwks_uri` | `https://identity.anthropic.com/users/jwks.json` |
| `response_types_supported` | `code` |
| `response_modes_supported` | `query` |
| `grant_types_supported` | `authorization_code`, `refresh_token` |
| `code_challenge_methods_supported` | `S256` |
| `token_endpoint_auth_methods_supported` | `private_key_jwt`, `client_secret_post`, `none` |
| `id_token_signing_alg_values_supported` | `ES256`, `RS256`。您的应用使用其中之一：请参阅[签名算法和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#signing-algorithm-and-keys)。 |
| `token_endpoint_auth_signing_alg_values_supported` | `ES256`, `ES384`, `ES512`, `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`, `PS256`, `PS384`, `PS512`, `RS256`, `RS384`, `RS512` |
| `scopes_supported` | `openid`, `email`, `profile`, `offline_access` |
| `claims_supported` | [ID 令牌声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims)中的声明 |
| `subject_types_supported` | `public`, `pairwise`。您的应用始终会收到[成对的 `sub`](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims)。 |
| `authorization_response_iss_parameter_supported` | `true` |
| `request_uri_parameter_supported` | `false` |

`request_uri_parameter_supported` 为 `false`，因为 `auth.claude.com` 不会从您托管的 URL 获取授权请求。[推送授权请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#pushed-authorization-request)仍然有效：请将其返回的 `request_uri` 放入授权 URL 中。

## 公共客户端

[Public client](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type)（公共客户端）不发送客户端断言。在[客户端身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#client-authentication)参数中，它只发送 `client_id`。它可以使用标准授权请求或推送授权请求。

## 本地重定向 URI

任一客户端类型的桌面应用或 CLI 应用都可以在 `localhost`、`127.0.0.1` 或 `[::1]` 上接收回调。若要接受任意端口，请将星号注册为端口，例如 `http://localhost:*/callback`。然后，在 `redirect_uri` 中发送实际端口。请参阅[重定向 URI 规则](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#redirect-uri-rules)。

## 授权请求参数

请在标准授权请求的查询字符串中，或在推送授权请求的正文中发送[授权请求参数](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#authorization-request-parameters)。以下参数在登录时有所不同：

| 参数 | 必需 | 描述 |
| ----- | ----- | ----- |
| `scope` | 必需 | 一个或多个[登录范围](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes)，例如，`openid email`。包含 `openid` 以获取 ID 令牌。 |
| `nonce` | 推荐 | 一个随机值，最多 512 个字符，`auth.claude.com` 会在 ID 令牌中返回该值。如果您发送了该值，请对其进行检查。 |
| `request_uri` | 仅在推送授权请求之后 | 推送授权请求（PAR）端点返回的值 |

请省略 `connection_type`、`connection_auth_target` 和 `user_profile_id`：登录不使用它们。

`prompt=login` 和 `max_age` 参数不会让该用户重新登录 Claude。若要了解其上次登录的时间，请读取 `auth_time` 声明。

## 范围

两种客户端类型都可以请求以下范围。您为登录创建的应用在初始状态下会开启 `openid`、`email` 和 `profile`。有关 Linked billing，请参阅 OAuth 端点和参数中的[计费范围](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#scopes)。

| 范围 | 描述 |
| ----- | ----- |
| `openid` | 用于标识登录者身份的 ID 令牌 |
| `email` | ID 令牌中该用户的电子邮件地址。需要 `openid`。 |
| `profile` | ID 令牌中该用户的姓名。需要 `openid`。 |
| `offline_access` | 为应用提供一个代表其他所请求范围的刷新令牌。请先在应用的 **Permissions** 选项卡上开启 **Offline access**。 |

仅包含这些范围且不含 `connection_type` 的请求不需要组织，因此批准页面不会要求该用户选择组织。所有其他请求（例如用于 Linked billing 的请求）都需要该用户的某个 Claude 组织。应用的 **Who can link** 设置仍可将登录限制为您组织的成员。

## 令牌响应

对[令牌请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#token-request-and-response)的响应包含以下字段：

| 响应字段 | 值 |
| ----- | ----- |
| `access_token` | 1 小时后过期的访问令牌。登录不使用它：ID 令牌携带该用户的详细信息。 |
| `token_type` | `Bearer` |
| `expires_in` | `3600` |
| `scope` | 已授予的范围 |
| `id_token` | 唯一能够标识该用户身份的字段。仅当 `scope` 包含 `openid` 时返回。请参阅 [ID 令牌声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims)。 |
| `refresh_token` | 仅当登录包含 `offline_access` 时返回 |
| `refresh_token_expires_in` | `refresh_token` 过期前的秒数。没有 `refresh_token` 时不存在。请参阅[令牌有效期](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#lifetimes)。 |

## 签名算法和密钥

除非您在 Claude Console 中[将应用切换为 RS256](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#switch-to-rs256)，否则您应用的 ID 令牌使用 ES256。发现文档列出了这两种算法。请仅接受您的应用所设置的算法，切换期间除外。

刷新遵循相同的设置。切换生效后，刷新会返回使用新算法签名的 ID 令牌，即使对于之前已登录的用户也是如此。

`jwks_uri` 上的密钥集包含用于 ES256 的 P-256 椭圆曲线密钥和用于 RS256 的 RSA 密钥。每个密钥都有 `kid` 和 `alg`。ID 令牌的标头包含为其签名的密钥的 `kid` 和 `alg`。请使用它们来[选择密钥](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures#verify-the-signature)。

## 刷新规则

当您的应用需要最新的 ID 令牌时（例如，检查该用户的访问权限是否已终止），请进行刷新。请以[令牌请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#token-request-and-response)的形式发送刷新请求，将 `grant_type` 设置为 `refresh_token` 并附上您的 `refresh_token`。

这些规则取代 OAuth 端点和参数以及[刷新 OAuth 令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing/credential-for-each-customer#refresh-the-tokens)中的刷新规则，两者均仅涵盖计费连接。

* **每次刷新都会替换令牌。** 响应中的 `refresh_token` 会替换旧的刷新令牌，旧令牌会立即失效，没有宽限期。
* **每次只发送一个刷新请求。** 一旦某个响应替换了 `refresh_token`，请不要再次发送旧令牌：这可能也会终止您最新的令牌。
* **如果您没有收到响应，或收到 429 或 5xx，请使用相同的 `refresh_token` 重试。** 等待时间至少应达到任何 `retry-after` 标头所指示的时长。如果之前的请求已完成，您会收到 `invalid_grant`：请让该用户重新登录。
* **新的登录可能会终止之前的令牌。** 这适用于两次登录都包含 `offline_access` 且仅包含[登录范围](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes)的情况。该用户之前的刷新令牌会在授权码交换时失效，之前的访问令牌会在几分钟内失效。这包括其他设备上的令牌。
* **刷新请求可以发送范围更窄的 `scope`。** 请仅发送该用户已批准的范围。若要获取仍为您的应用开启的所有已批准范围，请省略 `scope`。在范围更窄的刷新之后，这同样有效。

## ID 令牌声明

ID 令牌是已签名的 JWT。在使用其声明之前，请[验证 ID 令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#validate-the-id-token)。[通过刷新获得的 ID 令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-tokens-from-a-refresh)包含的声明少于此表所列。

| 声明 | 值 |
| ----- | ----- |
| `iss` | `https://identity.anthropic.com/users` |
| `sub` | 用户的 Claude 账户在您的 OAuth 应用内的稳定标识符。它是成对的：每个应用（包括您自己的其他应用）对同一账户都会收到不同的 `sub`。 |
| `aud` | 您的客户端 ID |
| `iat`, `exp` | 签发时间和过期时间。ID 令牌在签发 10 分钟后过期。 |
| `nbf` | ID 令牌在此时间之前无效 |
| `jti` | ID 令牌的唯一 ID |
| `auth_time` | 用户最后一次向 Claude 进行身份验证的时间 |
| `nonce` | 您在授权请求中发送的 `nonce`。如果您未发送，则不存在。 |
| `email` | 用户 Claude 账户上的电子邮件地址。仅当您的授权请求包含 `email` 范围时才存在。 |
| `email_verified` | 要么为 `true`，要么不存在，绝不会为 `false`。登录时，请将不存在该声明视为未验证。需要 `email` 范围。请参阅 [`email_verified` 声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#email-verified)。 |
| `name` | 用户 Claude 账户上的全名。仅当您的授权请求包含 `profile` 范围且该账户有姓名时才存在。 |
| `amr` | 用户登录 Claude 的方式，以仅含一个值的数组表示。`otp` 表示通过电子邮件发送的登录链接、登录码或组织邀请链接。`fed` 表示 Google、Apple、Microsoft 或单点登录。其他情况下不存在。 |

请将 `sub` 视为不透明的、区分大小写的字符串，最多 255 个 ASCII 字符，且不要对其进行解析。

`email` 声明可能是位于 `privaterelay.appleid.com` 或 `private.icloud.com` 上的 Apple 中转地址。您发送的消息可能无法送达该地址，因此请向该用户索要联系地址。

### `email_verified` 声明

在具有 `email` 范围的情况下，如果用户通过以下方式之一登录 Claude，登录所得 ID 令牌中的 `email_verified` 会设置为 `true`：

* **Google：** Google 报告该地址已验证。
* **其组织的单点登录（SSO）：** 该地址位于该组织的某个已验证域上。
* **通过电子邮件发送的登录链接或登录码：** Anthropic 将其发送到该地址，且该用户使用它进行了登录。

### 通过刷新获得的 ID 令牌

当刷新的范围包含 `openid` 时，刷新会返回一个 ID 令牌。该令牌具有相同的 `sub`，但不包含 `nonce`、`auth_time`、`email_verified` 或 `amr`。请不要对其检查 `nonce`。

如果刷新的范围包含 `email`，ID 令牌会包含该账户的当前地址。缺失的 `email_verified` 并不表明该地址是否已验证。在每次登录您的应用时，请存储该地址以及 ID 令牌是否包含 `email_verified`。刷新后，请比较这两个地址：

* **地址相同：** 按登录时的方式处理。
* **地址不同：** 将新地址视为未验证。

## 撤销

在[撤销请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#revocation)中，请发送 `token`：登录没有用户配置文件，其令牌响应中也没有 `connection_id`。公共客户端只发送 `client_id` 和 `token`。

包含 `offline_access` 的登录会在该用户与您的应用之间建立[登录连接](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-connections)。若要终止该连接及其所有访问令牌和刷新令牌，请发送其最新的刷新令牌或随之返回的访问令牌。该用户最近一次使用 `offline_access` 登录之前的令牌不会终止该连接。有关后续情况，请参阅[处理已结束的登录连接](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-connections#handle-an-ended-connection)。

不包含 `offline_access` 的登录不会建立连接。发送其访问令牌只会终止该令牌，且响应中的 `revoked_connection_ids` 为空。

## 错误

OAuth 端点和参数中的[协议错误](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#errors)同样适用于登录，与计费相关的错误除外。以下情况有所不同：

| 错误 | 何时出现 | 处理方式 |
| ----- | ----- | ----- |
| 重定向中的 `access_denied` | 该用户拒绝了此请求或无法批准此请求。 | 说明登录未完成，且不要假定该用户拒绝了请求。提供其他登录方式。 |
| 没有重定向的错误页面 | 标准授权请求缺少参数或包含无效参数。 | 在您的代码中修正该请求。 |
| 没有重定向的错误页面 | 标准授权请求请求了不允许您的应用使用的范围。 | 在应用的 **Permissions** 选项卡上开启该范围，或不要请求该范围。 |
| PAR 端点或令牌端点返回的 `invalid_scope` | 所请求的范围不允许用于您的应用。 | 在应用的 **Permissions** 选项卡上开启该范围，或不要请求该范围。 |
| 刷新时的 `invalid_scope` | 刷新请求了该用户未批准的范围。 | 请省略 `scope` 或仅发送已批准的范围。 |
| 刷新时的 `invalid_grant` | 刷新令牌已过期或不再有效。 | 让该用户重新登录。 |
| 刷新时的 `invalid_client` | 除客户端断言失败外，也可能是应用的 **Permissions** 选项卡上的 **Offline access** 已关闭。 | 如果已关闭，请重新开启 **Offline access**。仍然有效的刷新令牌将恢复可用。 |
| 授权码交换时的 `unauthorized_client` | 在该用户批准了包含 `offline_access` 的请求之后，**Offline access** 被关闭。 | 重新开启 **Offline access**。此次拒绝不会消耗该授权码，因此请在其过期前再次发送。 |
| 授权码交换时的 `unauthorized_client` | 任何其他原因。 | 请联系您的 Anthropic 客户团队。 |
| 撤销端点返回的 `unauthorized_client` | 公共客户端发送了 `connection_id` 或 `user_profile_id`。 | 发送 `token`。 |

有些用户无法批准任何登录请求。例如，如果某人仅属于 Claude Enterprise 组织，且其中某个组织已验证其电子邮件域，则该用户无法批准。

## 标准

登录流程和 ID 令牌遵循 [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)，发现文档遵循 [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)。以下是已知的例外情况：

* ID 令牌[默认使用 ES256](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#signing-algorithm-and-keys)，而 OpenID Connect 的默认值是 RS256。请参阅[验证 ID 令牌签名](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures)。
* 您的应用[无法要求重新登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#authorization-request-parameters)。

[推送授权请求（RFC 9126）](https://www.rfc-editor.org/rfc/rfc9126)是可选的。其他标准请参阅 OAuth 端点和参数中的[标准列表](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters#standards)。
