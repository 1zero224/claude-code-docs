---
title: Claude Enterprise 中的 MCP 隧道
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview
description: 让您组织的成员在 claude.ai 中使用您的私有 MCP 服务器。
---

在 Claude Enterprise 中，[MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/overview)让您可以将私有 [Model Context Protocol (MCP)](https://claude.com/docs/connectors/building/mcp) 服务器添加为[自定义连接器](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url)。如需从 Messages API 或 Claude Managed Agents 使用该服务器，请另行设置 [Claude Platform 上的 MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-platform/overview)。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 获取 MCP 隧道的访问权限

Anthropic 会为每个组织单独开启 MCP 隧道。您组织中的任何人都无法在 claude.ai 中自行开启。您需要使用 Enterprise 计划，并且某些合规配置会[排除隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#availability)。

获取访问权限的唯一方式是向您的 Anthropic 客户团队申请。请附上您在 [**组织设置 > 组织与访问权限**](https://claude.ai/admin-settings/organization) 中的组织 ID。

在这些页面中，所有者是指具有所有者或主要所有者角色的成员。您的组织获得访问权限后，所有者会在 **组织设置** 中看到 **Tunnels**（隧道）。参与 claude.ai 研究预览版的组织已经拥有该页面。在升级之前，它们仍需申请访问权限。

## MCP 隧道的工作原理

为了连接 MCP 服务器，所有者会在 claude.ai 的 [**组织设置 > Tunnels**](https://claude.ai/admin-settings/tunnels) 中创建隧道及其令牌。您的基础设施团队使用这些令牌在您的网络中运行隧道栈：即来自 Anthropic 已发布镜像的几个容器。然后，所有者在 **组织设置 > 连接器** 中添加连接器。

每个隧道都有一个隧道域名，例如 `abc123.tunnel.anthropic.com`。该栈为每个 MCP 服务器设置一条路由。您为每条路由指定一个名称，该名称会成为隧道域名的一个子域名。路由指向服务器的内部 HTTP 或 HTTPS URL。如果路由名称为 `docs`，服务器路径为 `/mcp`，则连接器 URL 为 `https://docs.abc123.tunnel.anthropic.com/mcp`。

安装实例是栈在集群中或主机上的一次部署。典型的安装实例由三部分组成：

* **`tunnel-client`，即隧道客户端：** 使用连接令牌向 Anthropic 发起出站连接。
* **`mcp-proxy`，即代理：** 将每个请求的主机名与路由进行匹配。
* **`setup`，即设置组件：** 创建代理的服务器证书以及为其签名的证书颁发机构（CA）。它使用设置令牌将 CA 添加到隧道，以便 Anthropic 能够验证证书。定时运行会为证书续期。

两个令牌、CA 和服务器证书就是[隧道凭据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)。

```mermaid
sequenceDiagram
  accTitle: How a request from Claude reaches an MCP server through a tunnel
  accDescr: The tunnel client connects out from your network to Anthropic. Claude's request then passes through the tunnel client and the proxy to the MCP server. The response returns along the same path.
  participant A as Claude<br/>(at Anthropic)
  participant C as Tunnel client
  participant P as Proxy
  participant M as MCP server

  note over C,M: Inside your network
  C->>A: Connects out and<br/>stays connected
  note over A: A member uses<br/>the connector
  A->>C: Encrypted request
  C->>P: Encrypted request
  note over P: Decrypts the request,<br/>finds the docs route
  P->>M: Request
  M-->>P: Response
  P-->>C: Encrypted response
  C-->>A: Encrypted response
```

隧道仅为创建它的组织提供服务。TLS 会加密从 Anthropic 到代理的每个请求。对于 `http://` 路由，从代理到 MCP 服务器的流量是未加密的。

如需设置隧道，请按照适用于您运行栈所在位置的指南操作：

<CardGroup cols={2}>
  <Card title="使用 Helm 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    从 Kubernetes 建立隧道，并获得一个经过测试的连接器。
  </Card>

  <Card title="使用 Docker Compose 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    从您的 Linux 主机建立隧道，并获得一个经过测试的连接器。
  </Card>
</CardGroup>

## 最佳实践

* **要求使用 OAuth：** 隧道不会对调用方进行身份验证，因此请要求[在每个 MCP 服务器上进行身份验证](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication)。如果您的授权服务器也是私有的，请通过隧道[设置 OAuth 登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth)。
* **为过期做好计划：** 为令牌和证书[跟踪过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)。
* **人员离职时替换令牌：** 创建或部署令牌的人员离职后，令牌仍然有效。对于他们经手过的连接令牌，请[替换连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token)。让所有者撤销设置令牌，然后[检查隧道的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#monitor-changes)。
* **让长时间运行的工具可以安全地重复执行：** [MCP 服务器的限制](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#limits-to-design-for)涵盖了被中断的调用。

## 注意事项

* **网络：** 栈需要[出站连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections)，并且可以通过 HTTP [正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy)访问 Anthropic。
* **测试：** 只有 Claude 能够向您的隧道域名发送请求，因此请从 Claude 进行测试，而不是使用浏览器或 `curl`。
* **证书：** 除非您使用[您自己的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)，否则设置组件会使用处于测试阶段的[隧道证书 API](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-certificate-api)。

## 可用性

claude.ai 中的 MCP 隧道仅适用于 Claude Enterprise 计划。您只有在[获取 MCP 隧道的访问权限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#get-access)后才能使用。在某些合规配置下（例如 [HIPAA 配置](https://claude.com/docs/cowork/hipaa-setup)）无法使用 MCP 隧道。

## MCP 隧道的更多内容

<CardGroup cols={2}>
  <Card title="使用 Helm 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    在 Kubernetes 上部署并测试工具调用。
  </Card>

  <Card title="使用 Docker Compose 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    在 Linux 主机上部署并测试工具调用。
  </Card>

  <Card title="迁移" icon="code" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration">
    升级发行版或退出研究预览版。
  </Card>

  <Card title="故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting">
    将症状或错误与其修复方法相匹配。
  </Card>
</CardGroup>

## 参考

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

  <Card title="安全模型" icon="shield" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    隧道保护的内容以及仍存在的风险。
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

  <Card title="证书要求" icon="lock" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    您的 CA 和服务器证书的规则。
  </Card>
</CardGroup>
