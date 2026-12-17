---
title: Claude Enterprise 中的 MCP 隧道发行版
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases
description: 受支持的发行版，以及 Helm chart、隧道客户端镜像和代理镜像的版本与摘要。
---

[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)的每个发行版都按其 chart 版本列出，对于使用 `helm` 创建的安装实例，`helm list -n mcp-tunnel` 会显示该版本。在 Docker Compose 上，请通过部署目录中 `.env` 文件里的镜像摘要来查找您的发行版。

部署之前，请[验证发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release)。该步骤在 Helm 和 Docker Compose 上相同。要将安装实例迁移到较新的发行版，请按照[升级到新发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release)操作。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 支持的发行版

Anthropic 支持 Helm chart 3.0.0 及更高版本，同时也支持这些发行版的镜像。Anthropic 会在提高此最低版本之前发出通知。

## 3.0.0

发布于 2026 年 12 月 15 日。这是 Helm chart 3 以及[参考 Docker Compose 文件](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose#write-docker-compose-yaml)的首个公开发行版。

| 组件 | 名称 | 版本 | 摘要 |
| ----- | ----- | ----- | ----- |
| Helm chart | `tunnel` | `3.0.0` | `sha256:0a37c8cdadc366611c92db24d0c13bb616484d036acf7454b1d275fe9d92aa17` |
| 代理镜像，同时运行设置组件 | `tunnel-gateway` | `v1.0.0` | `sha256:c146ff0fe686494319ef97252d598165e0ae04f75ab0be15b1639bb4db176593` |
| 隧道客户端镜像 | `tunnel-client` | `v0.4.9` | `sha256:c2c8d7e0b49f5cd892d76e9912d87a7c543d929425637d7d2fa7a57d1444f94b` |

这些镜像适用于 `linux/amd64` 和 `linux/arm64`。设置组件创建的证书颁发机构（CA）使用 ECDSA P-384。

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

  <Card title="安全模型" icon="shield" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security">
    隧道保护的内容以及仍存在的风险。
  </Card>

  <Card title="设置程序修复" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/repairs">
    重新运行设置程序，或撤销未使用的 CA。
  </Card>

  <Card title="错误的域名或 ID" icon="tool" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id">
    更正设置程序存储的值。
  </Card>
</CardGroup>
