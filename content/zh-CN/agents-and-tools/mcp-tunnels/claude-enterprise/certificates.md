---
title: 在 Claude Enterprise 中为 MCP 隧道使用您自己的证书
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates
description: 在 MCP 隧道中使用您自己的证书颁发机构或服务器证书。
---

使用您自己的证书时，您需要为[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的代理创建证书颁发机构（CA），并可选择创建 “server certificate”（服务器证书）。所有者（所有者或主要所有者）在 claude.ai 中添加该 CA，因此栈需要 “connect token”（连接令牌），但不需要 “setup token”（设置令牌），也无需访问 `api.anthropic.com`。

## 何时使用您自己的证书

在以下情况下使用您自己的证书：

* 无法为部署提供设置令牌，或无法为其提供 `api.anthropic.com` 的访问权限
* 必须将 CA 密钥保留在部署之外，这需要您自己的服务器证书
* 使用 `kubectl apply` 或 Kustomize 进行部署，这同样需要您自己的服务器证书
* 希望多个集群共享一个 CA，而设置令牌不允许这样做

如果以上情况均不适用，请使用[设置令牌](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-credentials)。

## 您自己的证书的工作原理

各选项的区别在于您将哪些工作交给栈的 “setup component”（设置组件）。

| 选项 | 谁创建并添加 CA | CA 密钥所在位置 | 谁签发和续期服务器证书 |
| ----- | ----- | ----- | ----- |
| 设置令牌 | 设置组件 | 在部署中 | 设置组件 |
| 您自己的 CA | 您，然后是所有者 | 在部署中 | 设置组件 |
| 您自己的服务器证书 | 您，然后是所有者 | 在您自己的证书系统中 | 您 |

对于新的安装实例，请从头开始按照某个设置指南页面进行操作。

<CardGroup cols={2}>
  <Card title="使用 Helm 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup">
    使用 Helm、Argo CD、`kubectl apply` 或 Kustomize。
  </Card>

  <Card title="使用 Docker Compose 设置" icon="rocket" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose">
    在 Linux 主机上部署。
  </Card>
</CardGroup>

## 注意事项

* **服务器证书：**&#x5982;果由您签发，则由您负责[检查和续期该证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates)。
* **CA 过期：**&#x65E0;论选择哪个选项，您都需要及时[替换 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca)。有关截止时间，请参阅[跟踪过期日期](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/maintain#track-expiry-dates)。
* **运行中的安装实例：**&#x8981;[更改证书选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#change-the-certificate-option)，需要由第二个安装实例替换第一个安装实例。

## 可用性

您自己的证书的可用性与 [MCP 隧道的可用性](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#availability)相同。

## 参考

<CardGroup cols={2}>
  <Card title="证书要求" icon="lock" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements">
    您的 CA 和服务器证书的规则。
  </Card>

  <Card title="限制和凭据" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits">
    凭据有效期和上限。
  </Card>
</CardGroup>
