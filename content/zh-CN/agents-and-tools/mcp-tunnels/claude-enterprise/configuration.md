---
title: Claude Enterprise 中的 MCP 隧道栈配置
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration
description: 隧道栈的代理设置、Helm chart 值、升级选项、镜像仓库和镜像、安装实例名称以及 Argo CD 行为。
---

在正在运行的[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)安装实例上编辑设置后，请[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。在 Argo CD 或 `kubectl apply` 上，请按照 Helm 说明操作，除非某个章节或选项卡指明了您的工具。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 代理设置

这些字段配置的是 `mcp-proxy`，而不是[正向代理](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy)。只有 `routes` 是必需的。点号表示嵌套键。当代理的配置中包含无法识别的键时，代理不会启动。

| 字段 | 默认值 | 描述 |
| ----- | ----- | ----- |
| `routes` | 无 | 从路由名称到不含路径的 `scheme://host:port` 的映射 |
| `upstream.allowed_ips` | `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16` | 代理可以连接的 IPv4 地址或范围（取代整个默认列表） |
| `upstream.tls.ca_file` | 无 | 用于验证 `https://` 路由的 CA 证书包的路径 |
| `upstream.tls.include_system_cas` | `false` | 对于 `https://` 路由，代理是否信任公共 CA 以及您添加到镜像中的任何 CA |
| `log_level` | `info` | `debug`、`info`、`warn` 或 `error` |

`https://` 路由需要 `include_system_cas: true` 或 `ca_file`，后者的证书包需要挂载到代理的容器中。

| 部署方式 | 设置字段的位置 | 如何挂载证书包 |
| ----- | ----- | ----- |
| Helm | `values.yaml` 中的 `gateway.config` 下 | `gateway.extraVolumes` 和 `gateway.extraVolumeMounts` |
| Docker Compose | `config/mcp-proxy.yaml` 中 | 在 `mcp-proxy` 服务上使用只读绑定挂载 |

### 允许其他地址范围

如果代理针对某个 MCP 服务器记录了 [`IP validation failed`](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#proxy-logs-ip-validation-failed)，请仅在该地址合法时才允许它，例如位于 RFC 1918 之外的 Kubernetes Service 范围内的地址。

<Warning>
  IP 验证是代理针对 “server-side request forgery”（服务器端请求伪造）的防护，而 `0.0.0.0/0` 或 `disable_ip_validation` 会移除该防护。
</Warning>

请保持 IP 验证开启，并在 `upstream.allowed_ips` 中允许该地址：

<Steps>
  <Step title="列出范围">
    在这些行中填入能覆盖该地址的最小范围。同时列出您的其他服务器使用的每个私有范围，例如 `10.0.0.0/8`，因为该列表会取代默认范围。

    ```yaml
    upstream:
      allowed_ips:
        - 10.0.0.0/8
        - 100.64.12.0/22   # example: a cluster Service range outside RFC 1918
    ```
  </Step>

  <Step title="将这些行添加到您的配置">
    合并这些行，不要添加第二个 `upstream` 键：

    * **Helm：** 缩进放在 `values.yaml` 中的 `gateway.config` 下
    * **Docker Compose：** 放在 `config/mcp-proxy.yaml` 的顶层
  </Step>

  <Step title="启用这些范围">
    [应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>
</Steps>

## Helm chart 值

要查看所有值，请使用[安装 chart](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#install-the-chart) 中的 chart 地址运行 `helm show values`。不要在 `values.yaml` 中重复某个键，因为 Helm 只保留其最后一个块，并且不会给出警告。

| 情况 | 值 |
| ----- | ----- |
| 带污点的节点 | `tolerations`，以及（为了让 pod 保持在这些节点上）`nodeSelector` |
| 受限或默认拒绝的出站流量 | [出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy) |
| 您自己的镜像仓库 | [私有镜像仓库](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#use-your-own-registry) |

### 出站策略

要限制隧道 pod 的出站流量，请设置 `networkPolicy.egress.enabled: true`。空的 `networkPolicy.egress.mcpServers` 列表允许访问 Helm release 所在命名空间中的所有 pod，而添加第一个条目后该默认行为即结束。请列出您路由到的每个服务器，包括该命名空间中的服务器。只有当您的网络插件强制执行 NetworkPolicy 时，该策略才会生效。

[设置正向代理的地址](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#set-the-address)中的示例展示了 `mcpServers` 条目。仅在使用正向代理时才复制该示例中的其他值。

如果集群默认拒绝出站流量，还需要根据 chart 其他 pod 的 `app.kubernetes.io/component` 标签为它们编写您自己的规则：

| 标签 | 需要允许的连接 |
| ----- | ----- |
| `setup` | DNS、Kubernetes API 服务器，以及端口 443 上的 `api.anthropic.com` 或您的正向代理 |
| `cert-renew` | DNS 和 Kubernetes API 服务器 |

## Helm 升级选项

`gateway.drainSeconds` 设置正在停止的隧道客户端等待未完成调用结束的时间：默认为 60 秒，最多 300 秒。

如果您丢失了 chart 摘要，请通过 [MCP 隧道发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/releases)查找已安装的版本及其摘要。或者，[升级到新发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrade-to-a-new-release)。

### 达到隧道客户端上限时的滚动发布策略

如果您必须在 Helm 上以[隧道客户端上限](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)运行，请使用先停止旧 pod 再启动新 pod 的策略。

<Warning>
  使用此策略且只有一个副本时，集群在滚动发布期间没有连接，并且如果新 pod 无法连接，连接将一直中断。
</Warning>

在现有的 `gateway` 键下添加 `strategy`，然后[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。

```yaml values.yaml
gateway:
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 0, maxUnavailable: 1}
```

## 私有镜像仓库

要从您自己的镜像仓库运行隧道栈，请按照以下步骤操作：

<Steps>
  <Step title="复制前先验证">
    在公共地址上[验证发行版](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup#verify-the-release)。
  </Step>

  <Step title="复制发行版">
    使用能保留摘要的工具（例如 `crane copy`）按摘要复制发行版。
  </Step>

  <Step title="使用复制后的发行版">
    将您的部署指向复制后的发行版：

    * **Docker Compose：** 在 `.env` 中设置 `PROXY_IMAGE` 和 `TUNNEL_CLIENT_IMAGE`。
    * **Helm：** 在 `imagePullSecrets` 下列出您的拉取 Secret。在 `gateway.image` 和 `tunnel.client.image` 下只设置 `repository`，以便应用 chart 的摘要。对于您[为正向代理构建](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images)的镜像，还需设置 `digest`。
  </Step>
</Steps>

每次升级前都请复制新镜像。

## 保持正向代理镜像为最新

如果您为正向代理构建了镜像，请在以下时间仅重复[将正向代理的 CA 添加到镜像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/forward-proxy#add-the-ca-to-the-images)中的五个步骤（包括固定摘要）：

* **每次升级前：** 基于新发行版构建，因为升级会保留您固定的摘要。
* **正向代理的 CA 更改前：** 将旧证书和新证书都放入 `forward-proxy-ca.crt`，这是它唯一一次包含两个 CA。固定摘要后，[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
* **正向代理的 CA 更改后：** 仅使用新证书再次构建、固定并应用。

## 安装实例名称

如果现有安装实例名为 `mcp-tunnel`，请不要改动它，因为复用其名称可能会替换正在运行的栈。请为新安装实例命名，例如 `mcp-tunnel-3`。

请在 Helm release 名称中保留 `mcp-tunnel`。否则，Deployment、Secret 和 Job 的名称将以 `<release-name>-mcp-tunnel` 开头，这些页面中的命令将无法找到它们。

仅针对新安装实例，在每个步骤和命令中（包括设置隧道期间及之后）用其名称替换 `mcp-tunnel`：

* **Helm：** 将其用于 Helm release 和命名空间。证书的 Secret 使用相同的名称。请在新目录中工作，以便现有安装实例保留其 `values.yaml` 和 `rendered.yaml`。
* **Argo CD：** 将其用于 Application 及其命名空间。
* **Docker Compose：** 将其用于存放 `docker-compose.yaml` 的部署目录，因为 Compose 会以项目所在目录命名项目。

## Argo CD 上的设置程序运行

每次完整同步都会运行设置组件，除非 `setup.skip` 为 `true` 或者您使用自己的服务器证书。该组件会将证书存储在与 Application 同名的 Secret 中。

后续同步取决于[由谁创建证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/certificates#choose-who-creates-the-certificates)：

* **设置令牌：** 首次成功运行后，该组件不再进行 API 调用，因此同步无需令牌即可工作。
* **您自己的 CA：** 请将 CA 的 Secret 排除在 Application 的清单之外，否则清理（prune）或级联删除可能会将其移除。首次同步后，在您的 chart 值中设置 `setup.skip: true`，然后再次同步。该组件无法将您的 CA 或域名与隧道进行核对。因此，在 CA 的 Secret 或 `tunnel.domain` 更改后运行该组件，可能会为正在运行的 pod 提供隧道不信任的证书。

使用您自己的 CA 时，在以下每种情况下使用 `setup.skip: false` 运行一次完整同步，然后将其改回 `true`：

* 新的 CA（在[替换您自己的 CA](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca#replace-your-own-ca) 中的同步时）
* 新的集群
* 组件创建的 Secret 丢失
* 新的隧道 ID 或域名（在更正[错误的 MCP 隧道域名或 ID](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id#correct-a-wrong-tunnel-domain-or-id) 的同步时）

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
</CardGroup>
