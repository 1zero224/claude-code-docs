---
title: 自托管 Claude Managed Agents 的 MCP 服务器
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers
description: 选择您的智能体可以连接的 MCP 服务器，包括您私有网络上的 MCP 服务器。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

Model Context Protocol (MCP) 服务器为智能体提供在其他系统（例如问题跟踪器）中工作的工具。您的自托管 Claude Managed Agents 服务器从您的网络内部连接到这些服务器，因此智能体无需 [MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/overview)即可使用内部工具。它只连接到您允许列表中的主机，该列表初始为空。

## 何时使用 MCP 服务器

在以下情况下使用 MCP 服务器：

* 希望智能体读取或更新您团队所使用服务中的数据
* 拥有只能从您的网络访问的内部工具

## 允许 MCP 服务器

要为智能体提供某个 MCP 服务器的工具，请在保存智能体之前允许该主机：

1. 在您的[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中，添加 MCP 服务器的确切主机名。主机名不包括其子域名。如果该文件已有 `mcp` 部分，请编辑该部分。

   ```yaml
   mcp:
     allowed_hostnames:
       - mcp.example.com
   ```

2. 如果该主机运行其他服务，请在条目中添加端口，例如 `mcp.example.com:443`。如果不指定端口，任何能够保存智能体的人都可以将其指向该主机上的任意端口。

3. [应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。

4. 使用 [MCP 连接器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector)将 MCP 服务器的 URL 添加到智能体。除非主机是环回地址，否则 URL 必须使用 HTTPS。

如果主机不在允许列表中，保存智能体时会返回 `400` 错误，并显示 `MCP server URL host "{host}" is not allowed`。

## 访问私有地址

默认情况下，您的服务器仅在公共地址上连接到允许的主机名。如果该名称仅解析为私有地址，您可以保存智能体，但其 [MCP 工具会缺失](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#mcp-tools-missing)。

### 信任私有证书颁发机构

如果主机的证书由您自己的证书颁发机构签发，请先将该颁发机构的证书保存为 `ca.pem` 并提供给您的服务器。然后，允许该主机并应用该更改。

<Tabs>
  <Tab title="Kubernetes">
    如果您的服务器 values 文件已设置 `server.trustedCA.configMapName`，请将证书添加到该 ConfigMap 的 `ca.pem` 中。否则，请将该值设置为 `cma-trusted-ca` 并创建 ConfigMap：

    ```bash
    kubectl -n cma-server create configmap cma-trusted-ca --from-file=ca.pem
    ```
  </Tab>

  <Tab title="Docker Compose">
    如果 `.env` 已设置 `SSL_CERT_FILE`，请将证书添加到它所指定的文件中。否则，请将证书挂载到您服务器的容器中：

    1. 将 `ca.pem` 放在 `docker-compose.yml` 旁边，并运行 `chmod go+r ca.pem`。
    2. 在 `docker-compose.yml` 中，取消注释到 `/etc/cma-server/ca.pem` 的挂载。如果 `cma-server` 服务有自己的 `volumes:` 列表，也请在那里添加该挂载。
    3. 在 `.env` 中，设置 `SSL_CERT_FILE=/etc/cma-server/ca.pem`。
    4. 在未设置任何 `ANTHROPIC_`、`CMA_`、`SSL_CERT_` 或代理变量的终端中，运行 `docker compose up -d --force-recreate cma-server`。使用与启动该堆栈时相同的 `COMPOSE_FILE` 值或 `-f` 选项。
  </Tab>
</Tabs>

### 允许私有主机名

当主机名解析为 `10.0.0.0/8`、`172.16.0.0/12` 或 `192.168.0.0/16` 中的地址时，请使用主机名。

<Warning>
  仅当您控制某个主机名的 DNS 记录时，才将其列为私有。控制这些记录的任何人都可以将您的服务器指向您网络中的其他私有地址。
</Warning>

将主机名添加到 `mcp.allowed_hostnames`，并以不带端口的形式添加到 `mcp.private_hostnames`：

```yaml
mcp:
  allowed_hostnames:
    - mcp.internal.example.com
  private_hostnames:
    - mcp.internal.example.com
```

然后，[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。

### 允许私有 IP 地址

当 MCP 服务器位于其他地址范围内，或者您不控制其 DNS 记录时，请使用 IP 地址。仅当您信任其他已允许的 MCP 服务器时才列出该地址，因为它们可以将请求重定向到该地址。

将该地址添加到 `mcp.allowed_hostnames`，应用更改，并在智能体的 MCP 服务器 URL 中使用该地址。MCP 服务器的证书必须包含该地址。

## 使用 OAuth 凭据

如果 MCP 服务器使用 OAuth，请将其令牌存储在 `mcp_oauth` [vault 凭据](https://platform.claude.com/docs/zh-CN/managed-agents/vaults)中。您的服务器需要以下条件来存储和刷新这些令牌：

* **加密存储：** 除非您的服务器拥有加密密钥或[密钥管理器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#secret-manager)，否则它会拒绝该凭据。Kubernetes 和 Docker Compose 安装会设置加密密钥。
* **对令牌端点的访问权限：** 将令牌端点的确切主机名添加到 `mcp.allowed_hostnames`。否则，您的服务器无法刷新访问令牌，智能体会在令牌过期时失去访问权限。

## 注意事项

* **超过 8 MiB 的响应会被拒绝：** 模型读取到的是错误，而不是工具的结果。
* **较长的结果会被缩短：** 您的服务器最多存储 8 MiB，但模型可能只读取其中一部分。要存储更少的内容，请在 [MCP 服务器设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#mcp-servers)中调低 `mcp.max_result_bytes`。

## 后续步骤

<CardGroup cols={2}>
  <Card title="使用 vault 进行身份验证" icon="lock" href="https://platform.claude.com/docs/zh-CN/managed-agents/vaults">
    存储您的 MCP 服务器所需的凭据。
  </Card>
</CardGroup>
