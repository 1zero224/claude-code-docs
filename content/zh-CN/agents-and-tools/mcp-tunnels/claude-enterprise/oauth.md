---
title: 在 Claude Enterprise 中通过 MCP 隧道设置 OAuth 登录
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth
description: 当授权服务器为私有或阻止 Anthropic 访问时，使通过 MCP 隧道访问的 MCP 服务器能够完成 OAuth 登录。
---

如果只有您的网络能够访问 MCP 服务器的 OAuth “authorization server”（授权服务器，即您的身份提供商），成员就无法从 Claude 登录。要使登录正常工作，请将 Claude 对授权服务器的调用也通过隧道发送。

如果您的授权服务器是公开的、发布公开的端点 URL，并且没有使用会阻止 Anthropic 的源 IP 允许列表，请跳过此设置。

## 前提条件

您需要以下各项：

* 一个正在运行的隧道，通过[使用 Helm 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup)或[使用 Docker Compose 设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose)创建，具有您可以编辑的配置以及到 MCP 服务器的路由
* 一名所有者（所有者或主要所有者）来添加 MCP 服务器的连接器
* 授权服务器的元数据，通常位于 `/.well-known/oauth-authorization-server` 或 `/.well-known/openid-configuration`

## 如有需要，注册 OAuth 客户端

如果授权服务器既不支持 “dynamic client registration”（动态客户端注册），也不支持 Claude 的 OAuth 客户端（该客户端使用 Client ID Metadata Document），则您需要[您自己的 OAuth 客户端](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings)。请在该服务器上注册它，将其[回调 URL](https://claude.com/docs/connectors/building/authentication#callback-urls) 设置为 `https://claude.ai/api/mcp/auth_callback`，并记录客户端 ID。

使用 **Tunnel OAuth configuration**（隧道 OAuth 配置）时，请使用动态客户端注册或您自己的 OAuth 客户端。当所有者开启该设置时，表单会选择 **您自己的 OAuth 客户端**。

## 选择 Claude 查找端点的方式

一次登录有两个调用方：

* **成员的浏览器**调用授权端点，该端点必须是公开的，或位于设备所在的企业网络上。
* **Claude** 调用元数据、令牌端点以及动态客户端注册端点（如有）。其中每一项都必须是公开的，或位于隧道主机名上。

[隧道主机名](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel)只接受来自 Claude 的连接，因此浏览器无法加载它。

默认情况下，Claude 从两个元数据文档中读取 URL：授权服务器的元数据和 MCP 服务器的 `/.well-known/oauth-protected-resource`。如果私有授权服务器列出的是内部主机名（这很常见），登录就会失败。如果公开授权服务器的源 IP 允许列表阻止了 Anthropic 的[出站 IP 地址](https://platform.claude.com/docs/zh-CN/api/ip-addresses#outbound-ip-addresses)，登录也会失败。无论哪种情况，请选择一种方法：

| 方法 | 适用情况 | 权衡 |
| ----- | ----- | ----- |
| **Tunnel OAuth configuration：** 由连接器设置保存 URL，文档保持不变。 | 您自己网络上的客户端读取任一元数据文档来登录、这两个文档中至少有一个您无法编辑，或者您不希望文档中出现隧道主机名。如果您的授权服务器在登录后的重定向中添加其自身的颁发者（如 Keycloak 那样），也请使用此方法。 | 您需要一个新连接器，因此已连接的成员必须重新连接。 |
| **拆分元数据：** 文档为浏览器列出一个主机名，为 Claude 列出一个隧道主机名。 | 以上情况均不适用。 | `issuer` 会发生变化，这会影响每个验证它的应用程序，并且已连接的成员可能需要重新连接。 |

## 通过隧道路由授权服务器

两种方法都需要此路由。其名称加上 claude.ai 中隧道页面上的隧道域名即构成一个隧道主机名，例如名为 `auth` 的路由对应 `https://auth.abc123.tunnel.anthropic.com`。该 URL 不含端口，且该路由不需要连接器。

要添加路由，请在运行隧道栈的每个集群或主机上执行以下步骤。如果使用 Argo CD，请在执行这些步骤期间关闭自动同步。

<Steps>
  <Step title="添加路由">
    如果可以，请路由到仅提供 OAuth 端点的地址。

    <Warning>
      路由会将其内部主机和端口上的每个路径暴露给 Claude 以及任何能够访问代理的进程。
    </Warning>

    为您的部署添加路由：

    * **Helm、Argo CD 或 `kubectl apply`：** 在您的 chart 值中的 `gateway.config.routes` 下添加路由。
    * **Docker Compose：** 在 `config/mcp-proxy.yaml` 中的 `routes` 下添加路由，并在 `config/tunnel-client.yaml` 中的 `servers` 下添加其名称，如 `- name: auth`。

    在此摘录中，`docs` 是 MCP 服务器，`auth` 是授权服务器：

    ```yaml
    routes:
      docs: http://docs-mcp.example.corp:8080
      auth: https://sso.example.corp:8443
    ```
  </Step>

  <Step title="让代理连接到授权服务器">
    所有路由共享[代理设置](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#proxy-settings)，因此请保留您的其他服务器所需的内容。复用任何现有的 `upstream` 键，并将点号理解为嵌套键。在您的 chart 值中的 `gateway.config` 下，或在 Docker Compose 上的 `config/mcp-proxy.yaml` 中，进行每项适用的更改：

    | 如果路由使用 | 更改 |
    | ----- | ----- |
    | `https://`，且使用公共证书颁发机构（CA）或您已添加到代理镜像中的 CA | 将 `upstream.tls.include_system_cas` 设置为 `true`。 |
    | `https://`，且使用任何其他私有 CA | 将 `upstream.tls.ca_file` 设置为包含此 CA 的证书包，并按照代理设置所示将其挂载到代理的容器中。保留证书包中已有的任何 CA。 |
    | 允许范围之外的地址，默认允许范围为 RFC 1918 私有范围 | 将覆盖该地址的最小范围添加到 `upstream.allowed_ips`。该列表会替换默认值，因此请包含您的其他服务器使用的范围。 |

    开启 Helm chart 的[出站策略](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/configuration#egress-policy)后，顶层值 `networkPolicy.egress.mcpServers` 也需要包含该服务器。第一个条目会终止允许访问 Helm release 所在命名空间中所有 pod 的默认规则，因此如果该列表为空，请同时添加您的其他服务器。
  </Step>

  <Step title="检查代理的服务器证书">
    通配符证书（例如来自设置组件的证书）涵盖该路由的新主机名。如果使用任何其他类型的证书，请[续期您的服务器证书](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/manage-your-certificates#renew-your-server-certificate)，改用同样涵盖该主机名的证书。
  </Step>

  <Step title="应用更改">
    对正在运行的隧道栈[应用更改](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change#apply-a-change)。
  </Step>
</Steps>

然后，仅完成您选择的方法：[设置 Tunnel OAuth configuration](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration) 或[发布拆分元数据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#publish-split-metadata)。

## 设置 Tunnel OAuth configuration

在[授权服务器拥有路由](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel)之后，为所有者收集以下值：

<Steps>
  <Step title="收集值">
    从授权服务器的元数据中原样复制每个端点的路径，例如 `/oauth/token`。

    | 字段 | 输入内容 |
    | ----- | ----- |
    | **Issuer**（颁发者） | 服务器元数据和令牌中的 `https://` 颁发者标识符。它可以是内部的，因为 Claude 仅用它进行验证，不会连接到它。示例：`https://sso.example.corp:8443` |
    | **Authorization endpoint**（授权端点） | `https://` 登录 URL，公开或位于您的企业网络上，使用成员浏览器所用的主机和端口。它不能位于 `tunnel.anthropic.com` 之下。示例：`https://sso.example.corp/authorize` |
    | **Token endpoint**（令牌端点） | 该端点在路由隧道主机名上的 `https://` URL。示例：`https://auth.abc123.tunnel.anthropic.com/oauth/token` |
    | **Registration endpoint (optional)**（注册端点（可选）） | 与 **Token endpoint** 相同类型的 URL。动态客户端注册需要此项，使用您自己的 OAuth 客户端时必须留空。示例：`https://auth.abc123.tunnel.anthropic.com/oauth/register` |
    | **Requested scopes**（请求的作用域） | Claude 在登录时请求的作用域，以空格分隔。如果授权服务器的元数据列出了 `offline_access`，请包含它，以便成员保持连接。使用动态客户端注册时，Claude 会注册 MCP 服务器的 `401` 响应中指定的作用域。如果响应未指定任何作用域，Claude 会注册 MCP 服务器的受保护资源文档在 `scopes_supported` 中列出的作用域。此处的每个作用域都必须在其中。否则，请使用您自己的 OAuth 客户端。示例：`openid docs:read docs:write offline_access` |

    令牌和注册字段也可以改为填写 Claude 能够访问的公开 `https://` URL。该 URL 必须与 **Authorization endpoint** 具有相同的源（协议、主机和端口）。这些字段只接受该源上或 `tunnel.anthropic.com` 之下的 URL，因为 Claude 会将令牌交换和客户端凭据发送到这些 URL。
  </Step>

  <Step title="将值交给所有者">
    请检查这些值，因为所有者添加连接器后它们就固定不变了。然后，将它们移交。

    向所有者提供连接器 URL、要选择的[身份验证设置](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings)以及 OAuth 客户端 ID（如有）。连接器 URL 是 MCP 服务器的隧道主机名加上其路径。
  </Step>
</Steps>

要使用这些值添加连接器，所有者需按以下步骤操作：

<Steps>
  <Step title="移除现有连接器">
    <Warning>
      移除连接器后，每个成员都必须重新连接。
    </Warning>

    如果 MCP 服务器已有连接器，请在 [**组织设置 > 连接器**](https://claude.ai/admin-settings/connectors)中将其移除。
  </Step>

  <Step title="开始添加自定义连接器">
    在 claude.ai 中，前往 **组织设置 > 连接器**，然后点击 **添加** 或 **添加连接器**。选择自定义连接器选项。如果对话框要求选择类型，请选择 **网页版**。
  </Step>

  <Step title="输入 URL、名称和身份验证设置">
    输入连接器 URL，检查或输入名称，然后选择身份验证设置。
  </Step>

  <Step title="开启该设置">
    如果对话框中有 **高级**，请将其展开。在 **登录方式** 为 OAuth 的情况下，开启 **OAuth 客户端** 下的 **Tunnel OAuth configuration**。
  </Step>

  <Step title="输入值">
    <Warning>
      这些值之后无法更改。要更正某个值，请移除连接器并重新添加。
    </Warning>

    输入这些值以及客户端 ID（如有）。然后，点击 **添加** 并[验证登录](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#verify)。
  </Step>
</Steps>

## 发布拆分元数据

在[授权服务器拥有路由](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#route-the-authorization-server-through-the-tunnel)之后，编辑两个元数据文档，将 Claude 引导到该路由。

<Steps>
  <Step title="检查编辑的影响">
    <Warning>
      进行这些编辑后，每个读取这两个文档的客户端都会获得隧道主机名。此后，您自己网络上的客户端（例如成员计算机上的 Claude Code）将无法登录。
    </Warning>

    如果您有此类客户端，请改为[设置 Tunnel OAuth configuration](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/oauth#set-the-tunnel-oauth-configuration)，而不是执行这些步骤。这些编辑还会将 `issuer` 更改为路由的隧道主机名，因此请检查其他每个验证它的应用程序。
  </Step>

  <Step title="为新颁发者做准备">
    要为新的 `issuer` 做准备，请进行以下每项适用的更改：

    * **MCP 服务器：** 如果授权服务器在其令牌中放入 `issuer`，请让 MCP 服务器同时接受旧值和新值。
    * **登录后的重定向：** 如果其中有 `iss` 值（[RFC 9207](https://www.rfc-editor.org/rfc/rfc9207)），请使其与新的 `issuer` 完全匹配，否则 Claude 会拒绝该登录。
  </Step>

  <Step title="编辑授权服务器的文档">
    编辑 `/.well-known/oauth-authorization-server`。如果服务器只发布 `/.well-known/openid-configuration`，则改为编辑该文档。如果新的 `issuer` 带有路径（例如 `/realms/example`），请编辑 `/.well-known/oauth-authorization-server/realms/example`。根据调用方选择每个主机名：

    * **Claude：** 对 `issuer`、令牌和注册端点以及撤销端点和 userinfo 端点（如有），使用路由的隧道主机名。
    * **浏览器：** 对 `authorization_endpoint`，使用浏览器能够访问的主机名。
    * **MCP 服务器：** 将 `jwks_uri` 和 introspection 端点（如有）保留在 MCP 服务器能够访问的主机名上。

    在 `code_challenge_methods_supported` 中保留 `S256`，如以下摘录所示：

    ```json
    {
      "issuer": "https://auth.abc123.tunnel.anthropic.com",
      "authorization_endpoint": "https://sso.example.corp/authorize",
      "token_endpoint": "https://auth.abc123.tunnel.anthropic.com/oauth/token",
      "registration_endpoint": "https://auth.abc123.tunnel.anthropic.com/oauth/register",
      "code_challenge_methods_supported": ["S256"]
    }
    ```
  </Step>

  <Step title="编辑 MCP 服务器的文档">
    在 `/.well-known/oauth-protected-resource` 中，将 `authorization_servers` 指向同一个隧道主机名。请原样使用新的 `issuer`（如有路径，也包括在内），如以下摘录所示：

    ```json
    {
      "resource": "https://docs.abc123.tunnel.anthropic.com/mcp",
      "authorization_servers": ["https://auth.abc123.tunnel.anthropic.com"]
    }
    ```
  </Step>

  <Step title="让 Claude 读取文档">
    找到与 MCP 服务器的连接器对应的情况：

    * **没有连接器：** 请所有者在 **Tunnel OAuth configuration** 关闭的情况下[添加连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server#add-the-connector)。
    * **已开启 Tunnel OAuth configuration 的连接器：** 此更改后，成员必须重新连接。请所有者移除该连接器，并在关闭该设置的情况下重新添加。
    * **其他任何连接器：** 等待 5 分钟，以便 Claude 在下次登录时[重新读取元数据](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#metadata-changes)。
  </Step>
</Steps>

## 验证

在能够访问授权端点的设备上，从您自己在 claude.ai 中的连接器设置[连接该连接器](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url)。登录并批准访问后，连接器会显示为已连接。如果没有，请在[登录故障排除条目](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting#oauth-sign-in)中查找对应症状。

如果还要检查服务器的工具，请[通过工具调用测试隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/claude-enterprise/check-a-tunnel#test-the-tunnel-with-a-tool-call)。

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
