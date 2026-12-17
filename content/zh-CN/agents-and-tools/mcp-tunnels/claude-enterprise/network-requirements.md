---
title: Claude Enterprise 中的 MCP 隧道网络要求
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements
description: 隧道栈所需的出站连接、IP 允许列表行为和正向代理设置。
---

## 出站连接

[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)需要 DNS 和以下出站连接，不需要任何入站防火墙规则。

| 组件 | 目标 | 端口和协议 | 使用时机 |
| ----- | ----- | ----- | ----- |
| `tunnel-client`，即隧道客户端 | `elm.relay.anthropic.com` 和 `maple.relay.anthropic.com` | 443 TCP | 运行时（长连接） |
| `setup`，即设置组件 | `api.anthropic.com` | 443 TCP | 每次使用[设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)运行时，包括之后的 CA 替换 |
| `mcp-proxy`，即栈的代理 | 您的 MCP 服务器 | 按您的路由中的配置 | 运行时 |
| Helm、集群节点和 Docker | `us-docker.pkg.dev` 或您自己的镜像仓库镜像站 | 443 TCP | 安装和升级 |
| cosign | `us-docker.pkg.dev` 和 `tuf-repo-cdn.sigstore.dev` | 443 TCP | 安装或升级前的验证 |

您的规则取决于您的网络如何过滤流量：

* **按主机名：** 允许您的部署所使用的主机名。Anthropic 会在添加新主机名之前发出通知。
* **按通配符：** 您可以允许 `*.relay.anthropic.com` 来代替两个隧道客户端主机名，这样新增主机名时无需更改防火墙。
* **按 IP 地址：** 对于到 Anthropic 的连接，允许出站 TCP 443 访问 [IP 地址](https://platform.claude.com/docs/zh-CN/api/ip-addresses)页面中列为入站的地址范围。
* **通过正向代理：** [为隧道设置正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy)。只有栈到 Anthropic 的连接会使用它。

## IP 允许列表

如果您的组织设置了 [Claude IP 允许列表](https://support.claude.com/en/articles/13200993-restrict-access-to-claude-with-ip-allowlisting)，它将适用于连接令牌和设置令牌。所有者（所有者或主要所有者）需要添加每个集群、主机或正向代理的出站地址。

Anthropic 会在设置程序运行时以及隧道客户端连接时检查该地址。对于已连接的隧道客户端，允许列表的更改会在其下一次连接时生效，这会在 24 小时内发生。如果缺少某个地址，[设置程序会因 403 而失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-fails-with-403)，或者[隧道客户端会记录 `HTTP 403 Forbidden`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#the-tunnel-client-logs-http-403-forbidden)。

## 正向代理设置

对于任何正向代理，请让您的网络团队允许栈[到 Anthropic 的连接](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/network-requirements#outbound-connections)。请要求不对隧道客户端的连接设置时间或大小限制，因为关闭某个连接会结束其上的调用。

如果正向代理会拦截 TLS，请[选择正向代理检查的内容](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#choose-what-it-inspects)。请申请您所选方案标题下的设置，以及以下适用于两种方案的设置：

* 在设置组件发往 `api.anthropic.com` 的请求中，原样传递 `anthropic-beta` 标头。
* 不要将 `Authorization` 标头记录到正向代理的日志中。
* 如果您使用 [Tenant Restrictions](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions)（租户限制），请保持对 `api.anthropic.com` 的拦截，并将拥有该隧道的组织包含在 Tenant Restrictions 列表中。

### 如果豁免隧道客户端

将 `elm.relay.anthropic.com` 和 `maple.relay.anthropic.com` 排除在拦截之外。仅对隧道栈的出站地址应用此豁免，以便检查和 Tenant Restrictions 仍覆盖其他机器。

### 如果检查所有连接

此时正向代理可以读取这两种令牌，并向您的 MCP 服务器发送它自己的请求。

隧道客户端通过 WebSocket 连接到 `elm.relay.anthropic.com` 和 `maple.relay.anthropic.com`，所有调用共享该连接。对于这些主机名，正向代理必须执行以下操作：

* 允许通过 HTTP/1.1 进行 WebSocket 升级。
* 原样传递 `Authorization` 和 `X-Relay-*` 标头。
* 允许最大 128 KiB 的二进制消息。
* 转发每条二进制消息、ping 和 pong，且不增加任何延迟。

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
</CardGroup>
