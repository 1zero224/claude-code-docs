---
title: Claude Enterprise 中的 MCP 隧道限制和凭据
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits
description: 隧道使用的凭据、隧道的上限，以及 MCP 服务器必须满足的限制。
---

## 隧道凭据

所有者（所有者或主要所有者）在 claude.ai 中创建 “connect token”（连接令牌）和 “setup token”（设置令牌），并选择其有效期。每个令牌仅适用于一个隧道。下表假定由[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的设置组件创建证书：

| 凭据 | 作用 | 有效期 | 维护 |
| ----- | ----- | ----- | ----- |
| 连接令牌 | 允许隧道客户端连接到隧道并接收其请求 | 90、180 或 365 天 | 所有者创建一个新令牌，然后由您[替换连接令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token)。 |
| 服务器证书 | 向 Anthropic 标识您的代理 | 90 天 | **Helm：** chart 会安排续期。**Docker Compose：** 由您[安排续期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#schedule-certificate-renewal)。 |
| 证书颁发机构（CA） | 为服务器证书签名 | 5 年 | 您使用所有者提供的新设置令牌[替换 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca)。 |
| 设置令牌 | 允许设置组件添加、查看和撤销隧道的 CA | 1 或 7 天 | 设置程序运行完成后，由所有者撤销该令牌。正在运行的安装实例不需要它。 |

当连接令牌、服务器证书或 CA 过期时，请求会失败。如果使用[您自己的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)，则不需要设置令牌，维护方式也有所不同。[跟踪过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)介绍了每种情况。

### 隧道证书 API

设置组件通过 Anthropic 的隧道证书 API 添加其 CA，该 API 目前处于测试阶段。如果您的代码使用设置令牌调用该 API，请发送必需的 `anthropic-beta: mcp-tunnels-2026-06-22` 标头。

## 隧道上限

| 限制 | 值 | 计数内容 | 达到上限时 |
| ----- | ----- | ----- | ----- |
| 组织中的隧道 | 10 | 未归档的隧道，包括每个 [claude.ai 中的研究预览版隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview) | claude.ai 显示[已达到 10 个隧道的上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#limit-of-10-tunnels-reached)。 |
| 隧道上的路由 | 100 | 每条路由，包括用于 OAuth 授权服务器的路由 | 超过 100 条时，栈的隧道客户端无法连接，其所有路由都无法工作。 |
| 隧道上的隧道客户端 | 同时 4 个（最多运行 3 个） | 运行隧道栈的每个 pod 或主机 | 超过 4 个时，隧道客户端可能起初能够连接，但在之后重新连接时被拒绝。 |
| 隧道上的 CA | 2 | 未撤销的 CA 证书，包括已过期的证书 | claude.ai 显示[已达到 2 个证书的上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#limit-of-2-certificates-reached)，或[设置程序在达到上限时失败](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#setup-fails-with-a-maximum-of-2-certificates)。 |

在所有集群和主机中最多运行三个隧道客户端，因为一次更改可能会增加一个。

一个隧道的令牌上限为 20 个连接令牌和 20 个设置令牌。每个令牌在被撤销之前都会计入上限，即使已过期也是如此。

## MCP 服务器的限制

| 限制 | 详细信息 |
| ----- | ----- |
| IP 版本 | 代理仅通过 IPv4 连接到 MCP 服务器。 |
| 允许的地址范围 | 代理仅连接到允许范围内的地址，对于任何其他地址都会记录 `IP validation failed`。默认情况下，它仅允许 [RFC 1918 私有范围](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)，您可以[允许其他地址范围](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#allowed-ips)。 |
| 调用时长 | 在[连接器的大小和超时限制](https://claude.com/docs/connectors/building/index#design-within-the-size-and-timeout-limits)下，一次工具调用最多可运行 240 秒。 |
| 中断的调用 | 当隧道客户端的连接关闭时，任何正在进行的调用都可能失败，这种情况在一天中的任何时间都会例行发生。成员或 Claude 必须重新发送失败的调用。长时间调用的风险更高，因此请确保长时间运行的工具可以安全地多次调用。 |
| OAuth 登录 | 每个成员都需要登录 MCP 服务器，因为 [Enterprise Managed Auth](https://claude.com/docs/connectors/building/enterprise-managed-auth) 的自动连接无法通过隧道工作。 |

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
