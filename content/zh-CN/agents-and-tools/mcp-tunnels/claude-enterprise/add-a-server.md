---
title: 在 Claude Enterprise 中向隧道添加 MCP 服务器
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server
description: 为另一个 MCP 服务器向运行中的隧道添加路由，并将该服务器添加为自定义连接器。
---

要提供另一个 MCP 服务器，您需要向您的[隧道栈](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)添加路由，并由所有者（所有者或主要所有者）在 claude.ai 中添加连接器。如果该服务器已有路由但没有连接器，则只需[添加连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector)。

如果您在 claude.ai 中已有研究预览版隧道，请先阅读[从研究预览版升级](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/migration#upgrading-from-research-preview)。此类隧道的页面显示 **测试版** 徽章或 **Beta token**（测试版令牌），或没有 **Connect tokens**（连接令牌）部分。

## 添加路由

隧道栈至少需要一条[到服务器的路由](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/overview#how-it-works)。每条路由遵循以下规则：

* **名称：** 使用小写字母、数字和连字符。
* **内部 URL：** 使用 `scheme://host:port` 形式，不带路径。`https://` URL 还需要[代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)中的 `include_system_cas` 或已挂载的 `ca_file`。
* **服务器：** 仅路由到[要求 OAuth](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/security#require-authentication) 的 MCP 服务器，以及在登录需要时路由到其授权服务器。如果该授权服务器位于您的网络内部，或其源 IP 允许列表阻止了 Anthropic，则该服务器需要一条用于[通过隧道进行 OAuth 登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth)的路由。

如果[路由超过 100 条](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/limits#tunnel-limits)，隧道客户端将无法连接，并且其所有路由都无法工作。

要添加路由，请在运行隧道栈的每个集群或主机上执行以下步骤。如果使用 Argo CD，请在执行这些步骤期间关闭自动同步。

<Steps>
  <Step title="检查代理的服务器证书">
    通配符证书（例如来自设置组件的证书）涵盖该路由的新主机名。如果使用任何其他类型的证书，请[续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)，改用同样涵盖该主机名的证书。
  </Step>

  <Step title="将名称映射到服务器">
    路由为一行，例如 `docs: http://docs-mcp.example.corp:8080`。

    <Warning>
      路由会将其内部主机和端口上的每个路径暴露给 Claude 以及任何能够访问代理的进程。
    </Warning>

    为您的部署添加路由：

    * **Helm、Argo CD 或 `kubectl apply`：** 在您的 chart 值中的 `gateway.config.routes` 下添加路由。
    * **Docker Compose：** 在 `config/mcp-proxy.yaml` 中的 `routes` 下添加路由，并在 `config/tunnel-client.yaml` 中的 `servers` 下添加其名称，如 `- name: docs`。
  </Step>

  <Step title="检查代理设置">
    所有路由共享[代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)，因此请保留您的其他服务器所需的内容。复用任何现有的 `upstream` 键，并将点号理解为嵌套键。在您的 chart 值中的 `gateway.config` 下，或在 Docker Compose 上的 `config/mcp-proxy.yaml` 中，进行每项适用的更改：

    | 如果路由使用 | 更改 |
    | ----- | ----- |
    | `https://`，且使用公共证书颁发机构（CA）或您已添加到代理镜像中的 CA | 将 `upstream.tls.include_system_cas` 设置为 `true`。 |
    | `https://`，且使用任何其他私有 CA | 将 `upstream.tls.ca_file` 设置为包含此 CA 的证书包，并按照代理设置所示将其挂载到代理的容器中。保留证书包中已有的任何 CA。 |
    | 允许范围之外的地址，默认允许范围为 RFC 1918 私有范围 | 将覆盖该地址的最小范围添加到 `upstream.allowed_ips`。该列表会替换默认值，因此请包含您的其他服务器使用的范围。 |

    开启 Helm chart 的[出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy)后，顶层值 `networkPolicy.egress.mcpServers` 也需要包含该服务器。第一个条目会终止允许访问 Helm release 所在命名空间中所有 pod 的默认规则，因此如果该列表为空，请同时添加您的其他服务器。
  </Step>

  <Step title="应用更改">
    对正在运行的隧道栈[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>
</Steps>

## 添加连接器

每个 MCP 服务器需要一个自定义连接器。其 URL 由路由名称、隧道页面上的隧道域名以及服务器的路径组成，例如 `https://docs.abc123.tunnel.anthropic.com/mcp`。

如果 OAuth 授权服务器位于您的网络内部，或其源 IP 允许列表阻止了 Anthropic，请先确定其属于哪种情况：

* **隧道上没有路由：** 请[设置 OAuth 登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth)，以代替以下步骤。
* **有路由但没有[拆分元数据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata)：** 请[设置 Tunnel OAuth configuration](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration)，以代替以下步骤。
* **有路由且有拆分元数据：** 请检查此 MCP 服务器的 `/.well-known/oauth-protected-resource` 中的 `authorization_servers` 是否列出了该路由的主机名，否则登录可能会失败。如果已列出，请继续。如果未列出，请按照[发布拆分元数据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata)的第 4 步所示编辑该文档。

将连接器 URL、要选择的[身份验证设置](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings)以及 OAuth 客户端 ID（如有）提供给所有者。要添加连接器，所有者随后按照以下步骤操作：

<Steps>
  <Step title="开始添加自定义连接器">
    在 claude.ai 中，前往 **组织设置 > 连接器**，然后点击 **添加** 或 **添加连接器**。选择自定义连接器选项。如果对话框要求选择类型，请选择 **网页版**。
  </Step>

  <Step title="输入 URL、名称和身份验证设置">
    输入连接器 URL，检查或输入名称，然后选择身份验证设置。
  </Step>

  <Step title="添加连接器">
    保持 **Tunnel OAuth configuration**（隧道 OAuth 配置）关闭，然后点击 **添加**。
  </Step>
</Steps>

要确认路由是否正常工作，请[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。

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
</CardGroup>
