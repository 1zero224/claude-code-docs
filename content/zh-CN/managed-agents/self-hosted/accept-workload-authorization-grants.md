---
title: 接受工作负载授权许可
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants
description: 为自托管 Claude Managed Agents 部署所签名的授权许可设置 OAuth 授权服务器和 MCP 服务器。
---

为[自托管 Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted) 部署用来换取访问令牌的[工作负载授权许可](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants)设置您的授权服务器和 MCP 服务器。

## 检查您的授权服务器是否适用

授权许可是一个 “JSON Web Token”（JSON Web 令牌），即 JWT，以 JWT bearer 授权许可类型（[RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)）连同 `resource` 和 `scope` 参数一起发送。其 `typ` 遵循 [Workload Authorization Grant](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/)（工作负载授权许可）草案规范。

部署的用户会创建智能体并选择 MCP 服务器、scope（作用域）和租户（`aud_tenant`），因此请对每个请求执行所有检查：

* 签名为 `RS256`、`ES256`、`ES384` 或 `ES512`，且使用您为 `iss` 信任的密钥集。
* 授权许可的 `typ` 标头为 `oauth-wag+jwt`，`aud` 包含您的颁发者 URL，`exp` 尚未过期，且 `jti` 是新的。
* `iss` 和 `agent_id` 声明共同指向部署运营方为您列出的某个智能体。不要依据可能变化的 `sub`，也不要依据多个智能体共享的声明。
* 该智能体可以使用 `resource` 中的 MCP 服务器。
* 该智能体可以拥有 `scope` 参数所请求的权限；如果该参数不存在，则为您的默认值。

如果您无法执行某项检查，或者您或 MCP 服务器服务于多个租户，请不要接受授权许可。对于这些情况，请先让运营方咨询其 Anthropic 客户团队。

唯一的例外是 Keycloak，这是一个开源授权服务器，缺少 `typ`、`agent_id` 和 `resource` 检查。[为工作负载授权许可设置 Keycloak](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak) 弥补了这些检查，并替代下一节的第 1 至 6 步。

## 信任部署

作为授权服务器的管理员，请按照以下步骤操作：

1. 从运营方获取部署的颁发者 URL 以及其 `jwks_uri` 处的密钥集。
2. 将两者都作为授权许可的信任来源。获取的密钥集最多保留 5 分钟。每次有新密钥集时，立即用完整的新密钥集替换粘贴的密钥集，在任何已注册的客户端中也要如此。
3. 签发短期有效的 bearer 令牌，且不签发刷新令牌。为每个令牌指定仅 `resource` 中的 MCP 服务器接受的受众（audience）。
4. 如果您同时签发部署的单点登录令牌，请获取其 `auth.issuers` 条目的 `audiences`，并确保智能体的令牌中不包含这些受众。否则 MCP 服务器可能会调用部署的 API。
5. 在不重定向的情况下提供 [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) 或 OpenID Connect 元数据。它需要确切的 `issuer`、`grant_types_supported` 中的授权许可类型，以及不带查询字符串的 `https` `token_endpoint`。位于私有地址上的令牌端点必须与您的颁发者 URL 使用相同的主机。
6. 如果您要求使用客户端，请使用该密钥集以 `private_key_jwt` 注册一个客户端，其 ID 不同于部署的颁发者 URL。其断言的 `aud` 为您的颁发者 URL，其 `exp` 为 `iat` 之后 150 秒。仅允许此授权许可类型，并且每个 `jti` 只接受一次。
7. 向运营方提供您确切的颁发者 URL、令牌端点、作用域名称以及任何客户端 ID。说明这些端口或 MCP 服务器端口上是否有服务（例如管理 API）信任部署的网络。

## 设置 MCP 服务器

作为 MCP 服务器的所有者，请按照以下步骤操作：

1. 在 well-known 地址以及您 `401` 响应中的任何 `resource_metadata` 地址处提供 [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) 元数据，且不重定向。将 `resource` 设置为智能体调用的 URL，并将授权服务器确切的颁发者 URL 添加到 `authorization_servers`。
2. 在处理请求之前，验证或内省其令牌。检查颁发者、过期时间、作用域和受众。
3. 对缺失或无效的令牌返回 `401`，对缺失的作用域返回 `403`。工具开始运行后，请改为将任何失败报告为工具错误。否则，部署可能会再次发送请求，导致工具运行两次。
4. 不要在工具结果和描述中包含令牌。

## 检查结果

[运营方的测试](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants#check-the-result)仅测试您的 `agent_id` 和 `scope` 检查，并预期返回 `invalid_grant` 和 `invalid_scope`。请在您的配置中确认未经测试的检查。自签名的授权许可或客户端断言必须在签名验证上失败。向 MCP 服务器发送一个末尾附近两个字母被交换的有效令牌，然后发送一个针对其他受众的有效令牌。两者都必须得到 `401`。
