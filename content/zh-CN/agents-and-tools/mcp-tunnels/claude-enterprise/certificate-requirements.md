---
title: Claude Enterprise 中的 MCP 隧道证书要求
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements
description: 您自己的 CA 和服务器证书必须满足的要求。
---

这些要求适用于[您自己的证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates)。上传成功并不能证明您的证书颁发机构（CA）满足所有这些要求，因此如果您从该 CA 签发服务器证书，还请[检查服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#check-a-server-certificate)。

## CA 证书要求

指明某个[证书选项](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)的行仅适用于该选项。对于新的 CA，请使用 ECDSA P-384。

| 项目 | 要求 |
| ----- | ----- |
| 文件 | 一个 PEM 编码的证书，最大 8 kB |
| 类型 | 私有的自签名根证书 |
| 用途 | 专用于隧道 |
| 有效期 | 处于有效期内 |
| 有效期，**您自己的 CA** | 剩余有效期超过 90 天（请参阅[替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca)） |
| 签名 | SHA-256 或更强 |
| 密钥，**您自己的 CA** | 仅限 ECDSA（无密码短语） |
| 密钥，**您自己的服务器证书** | RSA（2,048 位或更大）或 ECDSA |
| ECDSA 曲线 | 命名曲线 P-256、P-384 或 P-521 |
| `BasicConstraints` | `CA:TRUE`，标记为关键 |
| `KeyUsage` | 包含 `keyCertSign` |
| `SubjectKeyIdentifier` | 存在 |

有两种 CA 不满足类型要求：

* **中间 CA：** 上传时不会报错，但当隧道没有其他 CA 时，每个请求都会失败。
* **公开受信任的根证书：** Anthropic 会拒绝它。

## 服务器证书要求

这些要求仅在由您签发 “server certificate”（服务器证书）时适用。

| 项目 | 要求 |
| ----- | ----- |
| 文件 | `tls.crt` 和 `tls.key`，均为 PEM 编码 |
| 颁发者 | 由在隧道上处于有效状态（已添加，且未被撤销或过期）的 CA 直接签名 |
| 有效期 | 处于有效期内 |
| 签名 | SHA-256 或更强 |
| 密钥 | RSA（2,048 位或更大），或使用命名曲线 P-256、P-384 或 P-521 的 ECDSA |
| 密钥密码短语 | 无 |
| `AuthorityKeyIdentifier` | 存在，且与 CA 的 `SubjectKeyIdentifier` 匹配 |
| Subject Alternative Name | 为每个[路由的主机名](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)提供一个 DNS 名称，或使用覆盖所有路由的通配符 `*.<your-tunnel-domain>` |
| `ExtendedKeyUsage` | 如果存在该扩展，则包含 `serverAuth` |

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

  <Card title="发行版" icon="list" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases">
    版本和摘要。
  </Card>
</CardGroup>
