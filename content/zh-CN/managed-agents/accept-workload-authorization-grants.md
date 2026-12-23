---
title: 接受工作负载授权许可
url: https://platform.claude.com/docs/zh-CN/managed-agents/accept-workload-authorization-grants
description: 设置 OAuth 授权服务器和 MCP 服务器，以便通过工作负载授权许可为 Claude Managed Agents 提供访问权限。
featureMetadata:
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
---

<Note>
  工作负载授权许可目前处于 beta 阶段，需申请才能使用。[申请访问权限](https://claude.com/form/workload-authorization-grants)以测试您的服务器。
</Note>

配置您的 OAuth 授权服务器，使 [Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) 中的智能体能够以其自身身份获取您的 MCP 服务器的访问令牌。Anthropic 会向您的令牌端点发送一个 [workload authorization grant](https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants)（工作负载授权许可），这是一个短期有效的 “JSON Web Token”（JSON Web 令牌），即 JWT，用于标识智能体及其所属组织。您验证该授权许可并返回访问令牌。

本页面面向运行 MCP 服务器及其授权服务器的团队。该授权许可格式基于 [Workload Authorization Grant 规范草案](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/)。

本页面仅涉及 Claude Managed Agents。Claude Tag 的令牌采用不同的格式，无法通过本页面中的检查。如需接受这些令牌，请参阅[连接授权服务器](https://claude.com/docs/claude-tag/admins/federated-access/authorization-server)。

本页面涉及两个颁发者 URL。**客户颁发者**是一个 Anthropic URL，用于标识客户，即运行智能体的组织。**您的服务器的颁发者**是标识您的授权服务器的 URL。

## 开始之前

您需要以下内容：

* **一个 MCP 服务器：** 该服务器必须实现 [MCP 授权](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)，使用可流式 HTTP 传输，并在默认端口上拥有公共 `https` URL。
* **一个 OAuth 授权服务器：** 该服务器必须在无客户端身份验证的情况下接受 JWT bearer 令牌请求（[RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)），并允许您检查 JWT 的标头和声明。

## 更新您的元数据

Anthropic 通过 [MCP 授权](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)所定义的元数据来发现您的令牌端点。将以下值添加到您的授权服务器元数据中：

* **`grant_types_supported`：** 添加 `urn:ietf:params:oauth:grant-type:jwt-bearer`。
* **`authorization_grant_profiles_supported`（可选）：** 添加 `urn:ietf:params:oauth:grant-profile:wag`，以声明支持工作负载授权许可。

如果您的受保护资源元数据列出了多个授权服务器，Anthropic 会使用第一个。

## 信任客户颁发者

针对每个客户完成一次以下步骤：

1. 告知客户应请求哪些 scope（作用域）。如果客户可能拥有多个账户，还需为每个账户提供一个标识符（例如 `acme-prod`），以设置为 `aud_tenant`。
2. 通过您能够确认客户身份的渠道从客户处获取颁发者 URL。检查它是否以 `https://identity.anthropic.com/issuers/` 开头。
3. 将完整 URL 与该客户的一个或多个账户一起存储。
4. 为客户提供一种方式，以决定允许其智能体执行哪些操作。让客户能够对其所有智能体应用同一策略，或按工作区或智能体 ID 缩小访问范围。

## 验证每个授权许可

Anthropic 在 `assertion` 参数中发送授权许可，不附带客户端 ID 或密钥。`resource` 参数包含来自您的受保护资源元数据的值，`scope` 参数可能不存在。以下示例为便于阅读添加了换行：

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer
&assertion=eyJhbGciOiJFUzI1NiIs...
&resource=https%3A%2F%2Fmcp.example.com%2Fmcp
&scope=tickets%3Aread
```

在颁发令牌之前，请对[授权许可的标头和声明](https://platform.claude.com/docs/zh-CN/managed-agents/accept-workload-authorization-grants#grant-claims)执行以下所有检查：

1. **颁发者：** 检查 `iss` 是否与您存储的某个客户颁发者完全匹配。还可以考虑要求 `tenant` 声明与该客户匹配。Claude Managed Agents 为每个客户使用唯一的颁发者 URL，但其他一些颁发者为许多客户提供服务，并通过 `tenant` 区分它们。
2. **签名：** 使用[由 `kid` 标识的颁发者密钥](https://platform.claude.com/docs/zh-CN/managed-agents/accept-workload-authorization-grants#how-to-get-the-signing-keys)验证签名。授权许可的 `alg` 必须等于该密钥的 `alg`（目前为 `ES256`）。切勿接受 `none` 或 HMAC 算法。
3. **类型：** 检查 `typ` 标头是否为 `oauth-wag+jwt`。
4. **受众：** 检查 `aud` 是否恰好为您的服务器的颁发者，可以是字符串形式，也可以是数组中的唯一项。
5. **时间：** 检查当前时间是否介于 `nbf` 和 `exp` 之间。如果您的服务器还检查 `iat`（签名时间），请允许几秒钟的时钟偏差。
6. **资源：** 检查 `resource` 参数是否标识了该客户被允许使用的 MCP 服务器。
7. **您的标识符：** 如果您使用 `aud_tenant`，请拒绝不包含该声明的授权许可。检查其标识的账户是否属于 `iss` 所标识的客户，并为该账户颁发令牌。
8. **调用方：** 对智能体应用该客户的策略。如果您只检查颁发者，则该客户组织中的每个智能体都可以获得访问权限。您可以按 `workspace` 或 `agent_id` 缩小访问范围。通过 `iss` 和 `sub` 的组合来标识智能体，不要使用 `nickname` 进行授权。
9. **作用域：** 检查调用方是否被允许使用 `scope` 参数中的作用域；如果该参数不存在，则检查您的默认作用域。
10. **重放：** 检查您是否尚未接受过具有此 `jti` 的授权许可。

## 响应令牌请求

如果所有检查均通过，则返回一个 bearer 令牌，其受众限定为 `resource` 值。始终包含 `expires_in`，以便 Anthropic 能在令牌过期前续订。不要颁发刷新令牌。为续订令牌，Anthropic 会签署一个新的授权许可。

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "tickets:read"
}
```

如果某项检查失败，则返回标准 OAuth 错误，例如 `invalid_grant` 或 `invalid_scope`。

在 MCP 服务器上，像验证其他任何访问令牌一样验证该访问令牌。

## 技术细节和规则

### 授权许可声明

授权许可最多在颁发后 45 秒过期。忽略任何您无法识别的声明。以下示例显示了解码后的标头：

```json
{
  "alg": "ES256",
  "typ": "oauth-wag+jwt",
  "kid": "key-..."
}
```

以下示例显示了解码后的声明：

```json
{
  "iss": "https://identity.anthropic.com/issuers/iss_abcdefghijklmnopqrstuv",
  "sub": "wimse://identity.anthropic.com/issuers/iss_abcdefghijklmnopqrstuv/agent/agent_011CYm1BLqPXpQRk5khsSXrs",
  "aud": ["https://auth.example.com"],
  "iat": 1796745600,
  "nbf": 1796745585,
  "exp": 1796745645,
  "jti": "K7QZ3M2XVBN4WJ5RT6YHCD2PLE",
  "tenant": "iss_abcdefghijklmnopqrstuv",
  "workspace": "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  "agent_id": "agent_011CYm1BLqPXpQRk5khsSXrs",
  "nickname": "Ticket triage",
  "platform": "managed_agents",
  "scope": "tickets:read"
}
```

| 声明 | 设置方 | 值 |
| ----- | ----- | ----- |
| `iss` | Anthropic | 客户的颁发者 URL。末尾的 ID 是不透明的。 |
| `sub` | Anthropic | 智能体的标识符，由 `tenant` 和 `agent_id` 构建而成 |
| `aud` | 您的元数据 | 一个仅包含您的服务器颁发者 URL 的数组，与其在您的元数据中的形式完全一致 |
| `iat`、`nbf`、`exp`、`jti` | Anthropic | 颁发时间、生效时间、过期时间和唯一 ID |
| `tenant` | Anthropic | `iss` 末尾的 ID |
| `workspace` | Anthropic | 会话运行所在工作区的 ID |
| `agent_id` | Anthropic | 发起调用的智能体的 ID。对于内联智能体或结果评估，这是会话智能体的 ID。 |
| `platform` | Anthropic | `managed_agents` |
| `nickname` | 客户 | 智能体的名称，截断为 64 个字符。可能不存在。 |
| `scope` | 客户 | 在客户凭据上配置的作用域（如有） |
| `aud_tenant` | 客户 | 您为客户账户设定的标识符（如果凭据中包含） |

### 如何获取签名密钥

仅在 `iss` 与您存储的某个客户颁发者匹配后才获取签名密钥。读取该 URL 下的 `/.well-known/openid-configuration`，检查其 `issuer` 是否等于该 URL，然后从其 `jwks_uri` 获取密钥。Anthropic 会轮换这些密钥，因此请定期刷新密钥集，并在授权许可包含您无法识别的 `kid` 时刷新。
