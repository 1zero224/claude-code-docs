---
title: Claude Enterprise 中的 MCP 隧道安全模型
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security
description: 哪些机制保护通过 MCP 隧道的请求、哪些威胁仍然存在，以及您的组织需要承担哪些责任。
---

MCP 隧道保护 Anthropic 与您网络中的[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)之间的流量。

## 数据路径和保护层

当成员从 Claude 使用 MCP 服务器时，数据经过三跳：

1. **成员的应用与 Anthropic 之间：** 工具参数和结果与任何其他 Claude 请求或响应一样，通过 Anthropic 的 “content delivery network”（内容分发网络，CDN）传输。
2. **Anthropic 与您的代理之间：** 请求穿过 CDN，并通过隧道客户端的连接到达您的代理。
3. **您的代理与 MCP 服务器之间：** 代理解密请求并沿路由转发。`http://` 路由会使这一跳保持未加密状态。

以下各层保护请求：

| 层 | 说明 | 防范的威胁 |
| ----- | ----- | ----- |
| 出站连接 | 来自隧道客户端的 TLS，使用连接令牌进行身份验证 | 没有有效令牌的客户端接收您隧道的请求 |
| TLS 会话 | 从 Anthropic 通过隧道到您的代理的加密 | Anthropic 与您的代理之间的网络和系统读取或更改 MCP 负载 |
| OAuth | 每个 MCP 服务器上的登录 | 已到达服务器的流量未经授权使用 MCP 工具 |

Anthropic 还会限制隧道访问，从而阻止互联网上的调用方。[冒充威胁](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#impersonation-threats-that-remain)和[其他威胁](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#other-threats-that-remain)仍然存在。

在 TLS 会话中，Anthropic 会根据隧道中既未撤销也未过期的证书颁发机构（CA）证书来验证您代理的服务器证书。它不会连接到没有 CA 证书的隧道。CA 和服务器证书的私钥始终由您保管。

设置程序完成后，撤销设置令牌（[在 Helm 上撤销](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#revoke-the-setup-token)或[在 Docker Compose 上撤销](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#revoke-the-setup-token)）。[隧道凭据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)列出了连接令牌和设置令牌的维护事项以及各自允许的操作。

## 每个服务器上的身份验证

按照 [MCP 授权规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)所述，在每个 MCP 服务器上要求 OAuth。检查您是否还需要通过隧道[设置 OAuth 登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth)。

隧道不会向您的 MCP 服务器进行身份验证，并且 Claude 可以代表任何成员调用路由。要限制哪些成员使用某个服务器，请在该服务器上限制访问。代理不会对其调用方进行身份验证，因此任何能够访问代理的进程都能访问您的 MCP 服务器。

路由会暴露其内部主机和端口上的每个路径。请在每个路径上要求身份验证。如果某个端点必须在无身份验证的情况下工作，请根据其类型放置：

* **OAuth 元数据、令牌或注册端点：** 它可以在路由的端口上保持开放。
* **任何其他端点，例如健康检查、指标或无需登录的 MCP 服务器：** 将其放在没有路由的端口上。

## TLS 会话保护的内容

TLS 会话仅保护 Anthropic 与您的代理之间的这一跳，该跳承载 MCP 请求及其中的凭据。在这一跳上，它可防范以下威胁：

* **使用窃取的连接令牌读取：** 仅拥有连接令牌的人无法读取您的请求，但可以转移它们。
* **传输中读取：** 仅转发或记录这一跳的系统（例如 CDN）无法在此处读取请求或其凭据。CDN 仍然可以[在第一跳读取工具数据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#other-threats-that-remain)。
* **投递给其他客户：** 路由故障不会将请求发送到其他客户的代理。

### 仍存在的冒充威胁

TLS 会话无法阻止冒充您代理的攻击者。拥有以下任意一组凭据，攻击者就可以运行一个 Anthropic 信任的代理并读取您的请求，包括 OAuth 令牌：

| 凭据 | 为何足够 |
| ----- | ----- |
| 一个连接令牌和一个设置令牌 | 攻击者可以添加自己的 CA。 |
| 一个连接令牌和一个私钥 | 该密钥可以是您 CA 的私钥，也可以是您服务器证书的私钥。 |
| 一个所有者的账户 | 所有者（所有者或主要所有者）可以创建这两种令牌，因此仅其 claude.ai 会话就已足够。 |

遭入侵的 CDN 可以在传输中窃取这两种令牌，或窃取所有者的 claude.ai 会话。TLS 会话无法阻止该 CDN 添加自己的 CA 并接收您的请求。

<Warning>
  如果某一种令牌可能已暴露，请[响应泄露](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak)。如果两种令牌都可能已暴露，或者私钥或所有者账户可能已暴露，请[响应入侵](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。
</Warning>

### 仍存在的其他威胁

TLS 会话无法防范以下威胁：

| 威胁 | 详情 |
| ----- | ----- |
| 读取工具数据 | CDN 可以读取成员的应用与 Anthropic 之间的工具参数和结果。 |
| 读取凭据 | CDN 还可以读取您发送给 Anthropic 的凭据，例如用于您 MCP 服务器的令牌或 OAuth 客户端密钥。 |
| 丢弃请求 | Anthropic 与您的代理之间的系统可以丢弃流量。 |
| 转移请求 | 仅拥有连接令牌的人可以将请求转移到自己的隧道客户端，这些请求可能会失败。 |
| 注入请求 | 尽管隧道访问受到限制，Anthropic 与您的代理之间的系统仍可以向代理发送自己的请求。TLS 会话无法证明请求来自 Anthropic，因此每个 MCP 服务器都必须对其调用方进行身份验证。 |
| 您网络中的调用方 | 代理[不会对其调用方进行身份验证](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication)。 |
| 未加密的路由 | 如果您的网络在代理之后需要加密，请使用 `https://` 路由，这需要在[代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)中配置 CA 设置。 |

## 隧道变更监控

请留意您未添加的 CA，因为 Anthropic 不会就 CA 变更发送电子邮件。在您撤销添加该 CA 的令牌之后，该 CA 仍会受到信任，直到所有者撤销该 CA。

添加的 CA 会显示在 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 中的隧道页面上，如果已开启 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api)，也会显示在其中。这两种记录都通过 CDN 传达给您。

使用 Compliance API 时，请针对以下活动设置告警：

| 活动 | 变更 |
| ----- | ----- |
| `tunnel_certificate_added`、`tunnel_certificate_revoked` | 添加或撤销了 CA |
| `tunnel_token_minted`、`tunnel_token_revoked` | 创建或撤销了任一类型的令牌 |
| `tunnel_archived` | 归档了隧道 |

不要仅依赖告警。请在设置程序完成后检查隧道的 CA，并按计划定期检查：

<Steps>
  <Step title="列出使用中的 CA">
    为该隧道的每个安装实例[打印 CA 指纹](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#print-the-ca-fingerprint)，包括已停止的安装实例以及任何共享集群或主机的安装实例。在 Helm 上使用每个安装实例自己的名称和集群上下文，在 Docker Compose 上使用其自己的部署目录。新增主机使用其首台主机的 CA。
  </Step>

  <Step title="将列表与隧道页面进行比较">
    将这些指纹与隧道页面上的 **证书** 进行比较。
  </Step>

  <Step title="处理无人能解释的 CA">
    如果没有人能解释列表中的某个 CA，请与所有者合作，按照[撤销未使用的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs#revoke-an-unused-certificate)进行操作，该流程会首先排除安装实例仍在提供的旧 CA。如果在该检查之后仍无法解释该 CA，即使所有者已将其撤销，也请[响应遭入侵的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise)。
  </Step>
</Steps>

## 责任共担

Anthropic 负责以下任务：

* 限制隧道访问，使只有 Anthropic 可以发送请求
* 在向您的代理发送请求之前，根据您的 CA 验证您的服务器证书
* 仅将 Claude 的请求发送到您的组织拥有的隧道

您的组织对通过您隧道传输的所有内容和流量负责，并负责以下任务：

* 使用您的密钥管理控制措施保护连接令牌、设置令牌和 TLS 私钥
* 按照[跟踪过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)所列，及时替换连接令牌、服务器证书和 CA
* 在每个 MCP 服务器上要求 OAuth
* 将每个 MCP 服务器限制为仅提供其用途所需的工具
* 限制对代理和 MCP 服务器的网络访问
* 如果您怀疑发生入侵，通知您的 Anthropic 客户团队

## 隧道数据和加密密钥

隧道客户端连接时，会向 Anthropic 发送以下数据：

* 隧道 ID
* 您为路由指定的名称，例如 `docs`
* 隧道客户端和代理的版本
* chart 的版本（如果您使用 Helm 部署）

如果您使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)，您的密钥会加密您在该密钥有效期间添加的隧道名称和 CA 证书。Anthropic 的密钥会加密以下数据：

* 您的令牌名称
* 证书指纹
* [连接器 URL](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url)

MCP 请求和响应遵循发送它们的 [Claude 产品的密钥覆盖范围](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-coverage-claude-enterprise)。

## MCP 隧道的更多内容

<CardGroup cols={2}>
  <Card title="MCP 隧道的工作原理" icon="link" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview">
    获取访问权限并跟踪请求的路径。
  </Card>

  <Card title="使用 Helm 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    在 Kubernetes 上部署并测试工具调用。
  </Card>

  <Card title="使用 Docker Compose 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    在 Linux 主机上部署并测试工具调用。
  </Card>

  <Card title="过期和续期" icon="clock" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain">
    跟踪令牌和证书的过期时间。
  </Card>

  <Card title="迁移" icon="code" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    升级发行版或退出研究预览版。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    将症状或错误与其修复方法相匹配。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="配置" icon="settings" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration">
    代理设置和 chart 值。
  </Card>

  <Card title="网络要求" icon="link" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements">
    主机名、端口和正向代理设置。
  </Card>

  <Card title="限制和凭据" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    凭据有效期和上限。
  </Card>

  <Card title="设置程序修复" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    重新运行设置程序，或撤销未使用的 CA。
  </Card>

  <Card title="发行版" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    版本和摘要。
  </Card>

  <Card title="错误的域名或 ID" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    更正设置程序存储的值。
  </Card>
</CardGroup>
