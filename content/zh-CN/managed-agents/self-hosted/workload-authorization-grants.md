---
title: 工作负载授权许可
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants
description: 让您的自托管 Claude Managed Agents 服务器为每个智能体获取 OAuth 访问令牌，以便智能体可以调用受授权服务器保护的 MCP 服务器。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

“Workload authorization grants”（工作负载授权许可），即 WAG，是自托管 Claude Managed Agents 中[智能体身份](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#agent-identity)的一部分。借助授权许可，您的服务器可以为每个智能体获取 OAuth 访问令牌，以取代您提供的令牌。服务器会签署一个授权许可，即一个标识智能体而非用户的短期 “JSON Web Token”（JSON Web 令牌），即 JWT。然后，服务器在保护 MCP 服务器的授权服务器上兑换该授权许可。授权许可目前处于 beta 阶段。

## 开始之前

请确保您具备以下条件：

* 每台服务器上都运行[最新版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade)
* 一个其他部署均未使用的[颁发者和签名密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#set-up-the-issuer)
* 一个[符合要求的授权服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants#check-that-your-authorization-server-fits)，或开源服务器[经过额外设置的 Keycloak](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak)
* 一个使用可流式 HTTP 传输的 MCP 服务器，其 URL 为 `https` 且不含查询参数或 `%`
* 一个[指向您服务器的 API 客户端](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)

## 您将智能体的访问权限托付给谁

在设置授权许可之前，请考虑谁可以使用智能体的访问权限：

* **授权服务器设定限制。** 默认情况下，任何在[您的服务器上拥有角色](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#what-each-role-can-do)的调用方都可以创建智能体和 vault，从而选择 scope（作用域）。范围超出单个智能体的授权服务器规则会放行其他智能体。任何可以启动智能体会话或向其发送消息的人都会使用该智能体的访问权限。
* **MCP 服务器可以使用或转交它收到的每个令牌。** 它可以将令牌写入工具结果，而工具结果会[加入会话历史](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-data-and-access#grants-and-access-tokens)。只列出您信任其运营方的 MCP 服务器。
* **持有签名密钥的人可以以任何智能体的身份签名。** 泄露的密钥在每个授权服务器都将其弃用之前一直有效。

## 设置您的服务器

请以服务器运营方的身份，针对每个 MCP 服务器执行一次以下步骤。

<Warning>
  任何可以保存智能体或启动会话的人都可以让您的服务器向允许的主机和端口上的任意路径发送 MCP 请求。
</Warning>

如果某个端口上有服务信任来自您网络的请求，切勿允许该端口。在执行第 3 步之前，请让第 1 步中的两位所有者确认授权许可所需的任何端口上都没有此类服务。如果其中任何一方无法确认，则这些步骤不适用于您的情况，请停止。`urls` 设置不会限制这些请求。有关保护该服务的其他方法，请参阅[您版本归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)。

<Steps>
  <Step title="让其他所有者设置他们的服务器">
    让授权服务器和 MCP 服务器的所有者按照[接受工作负载授权许可](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants)进行操作。
  </Step>

  <Step title="检查这些步骤是否适用于您的服务器">
    通过 API 列出智能体。仅当某台服务器的 `info` 级别日志中有该调用的 `/v1/agents` `request` 行、状态为 `200` 且没有 `workspace` 字段时，才继续。如果该行缺失或状态不同，请修复调用或日志级别，然后重试。如果该行有此字段，这些步骤可能会开放其他主机，请停止。对于这种情况，请参阅[您版本归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)中有关 `config.mcp.allowed_hostnames` 的规则。
  </Step>

  <Step title="允许主机并列出授权服务器">
    在[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中，允许 MCP 服务器、授权服务器及其令牌端点的主机和端口。然后，[列出授权服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#workload-authorization-grant-settings)：

    ```yaml
    mcp:
      allowed_hostnames:
        # Keep your other entries here
        - mcp.example.com:443
        # The issuer URL and the token endpoint share this host
        - login.example.com:443
    agent_identity:
      # Keep your own issuer and signing key settings here
      wag:
        authorization_servers:
          - issuer: https://login.example.com
            # client_id: cma-deployment-1  # If it requires a client
            urls:
              # With Keycloak, list only one MCP server's full URL
              - https://mcp.example.com/tickets
    ```

    不要将任何令牌端点放入 `agent_identity.direct.audiences`，因为 MCP 服务器可能会在那里将智能体令牌作为授权许可提交。
  </Step>

  <Step title="检查所有主机条目">
    针对以下情况检查每个条目：

    * **没有端口：** 它允许所有端口，因此请改为逐一指定正在使用的端口。
    * **新的私有主机：** 如果您控制其 DNS 记录，也请将其名称列在 [`mcp.private_hostnames`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/differences#mcp-servers-need-an-allowlist-entry) 下，且不带端口。
    * **设置了 `CMA_MCP__ALLOWED_HOSTNAMES`（即使为空）：** 它优先于该文件，因此也请[更改该变量](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack)。
  </Step>

  <Step title="重启您的服务器">
    [重启您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。每台服务器都必须在日志中记录您的 `mcp.allowed_hostnames` 列表、`workload authorization grants are signed` 和 `cma-server listening`。
  </Step>
</Steps>

## 授予智能体访问权限

请以智能体开发者的身份，针对每个调用该 MCP 服务器的智能体执行以下步骤。

<Steps>
  <Step title="声明 MCP 服务器">
    [在智能体上声明 MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#declare-mcp-servers-on-the-agent)，而不是在会话上声明，并带上其工具集、其精确 URL，且不含 `auth` 字段。
  </Step>

  <Step title="让授权服务器允许该智能体">
    让授权服务器针对此 MCP 服务器和作用域，允许该智能体以及每个[调用该 MCP 服务器的子智能体](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#connect-agents-to-mcp-servers)的 ID。
  </Step>

  <Step title="创建 vault 并添加凭据">
    [创建 vault](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#create-a-vault)，并添加一个 `wag` 凭据。其作用域是一个以空格分隔的列表。如果不设置，则由授权服务器的规则决定访问权限。使用 Keycloak 时，请始终设置它。

    <CodeGroup exclude="python, typescript, csharp, go, java, php, ruby">
      <CodeGroupItem>
        使用[单点登录](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#single-sign-on)时，请将 `x-api-key` 标头替换为 `Authorization: Bearer <token>`。

        ```bash cURL
        curl -sS --fail-with-body "$ANTHROPIC_BASE_URL/v1/vaults/vlt_011CZkZDLs7fYzm3hXhGLUvx/credentials" \
          -H "x-api-key: $ANTHROPIC_API_KEY" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-2026-12-01" \
          -H "content-type: application/json" \
          -d '{
            "display_name": "Tickets",
            "auth": {
              "type": "wag",
              "mcp_server_url": "https://mcp.example.com/tickets",
              "scope": "tickets:read"
            }
          }'
        ```
      </CodeGroupItem>

      <CodeGroupItem>
        请通过 `--auth` 标志传递 `auth`，因为某些 `ant` 版本会在不报错的情况下丢弃标准输入中的 `scope`。`--beta` 标志会替换默认的 beta，因此请同时指定两者。

        ```bash CLI
        ant beta:vaults:credentials create \
          --vault-id vlt_011CZkZDLs7fYzm3hXhGLUvx \
          --display-name Tickets \
          --beta managed-agents-2026-04-01,self-hosted-2026-12-01 \
          --auth '{type: wag, mcp_server_url: "https://mcp.example.com/tickets", scope: "tickets:read"}'
        ```
      </CodeGroupItem>
    </CodeGroup>

    只有此请求需要 `self-hosted-2026-12-01` beta。
  </Step>

  <Step title="检查响应">
    如果您发送的作用域或租户在响应中缺失或为 `null`，请删除该凭据，并按第 3 步重新添加。
  </Step>
</Steps>

## 检查结果

在智能体依赖该授权许可之前，请按顺序运行以下测试：

1. [启动一个仅使用此 vault 的会话](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#reference-the-vault-at-session-creation)，请求一个 MCP 工具，如果它处于等待状态，请[确认该工具调用](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#confirm-a-tool-call)。[会话的事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#list-past-events)中必须有一个包含工具答复的 `agent.mcp_tool_result` 事件。
2. 在不使用 vault 的情况下重复此操作。必须有一个 `session.error` 事件针对此 MCP 服务器的条目显示 `no credential is stored`。
3. 使用授权服务器不认识的智能体重复此操作，条目和 vault 保持不变。
4. 使用被允许的智能体和一个测试 vault 重复此操作，该 vault 的凭据仅添加一个该智能体无权拥有的现有作用域。
5. 在服务器日志中找到第 3 步和第 4 步的会话 ID。每个都必须显示 `cause` 为 `grant_refused`，且 `answer` 为 `invalid_grant`（第 3 步）或 `invalid_scope`（第 4 步）。否则，只有当管理员确认其签发的令牌不含该作用域时，第 4 步才算通过。

如果某一步失败，请修复原因，等待 5 分钟，然后在智能体依赖该授权许可之前，在新会话中重复每一步。有关其他故障或私有证书颁发机构，请参阅[您版本归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)。

[OAuth 凭据的验证端点](https://platform.claude.com/docs/zh-CN/api/beta/vaults/credentials/mcp_oauth_validate)无法测试 `wag` 凭据，因此会返回 `400` 错误。

如果该凭据替换了另一个凭据，请在不再有任何东西使用之前的密钥后，在其签发处撤销该密钥，并删除其凭据。[归档可能会使密钥仍被存储](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/differences#features-that-behave-differently)。

## 停止智能体的访问权限

<Warning>
  如果您删除或归档 `wag` 凭据或其 vault，正在运行的会话将使用其他凭据或不使用凭据调用 MCP 服务器。
</Warning>

请将两者保留在原处。已签发的令牌在过期之前可能一直有效，即使已被撤销。您的服务器会重用会话的令牌，直到其接近过期，最长一小时。在此之前，该会话可能不会察觉授权服务器上的更改。以下步骤停止的是智能体，而不是其创建者，后者仍可以使用其他被允许的智能体：

1. 从该智能体以及其任何版本所列出的每个子智能体中移除 MCP 服务器的条目和工具集。此后，基于该授权许可的新调用将失败。已在运行的调用仍可完成。
2. 让授权服务器拒绝该智能体及这些子智能体，并让授权服务器撤销它们的令牌。
3. [重启您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。在所有服务器都重启之前，如果条目恢复，已持有的令牌将再次生效。
4. 在签发处撤销该 MCP 服务器的任何其他 vault 凭据。

## 特殊情况

### 如果签名密钥泄露

要切断泄露的密钥，请按照以下步骤操作：

1. 立即遵循[设置颁发者](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#set-up-the-issuer)下的每条泄露规则。接收方包括授权服务器。
2. 让每个授权服务器撤销您智能体的令牌。已撤销的令牌在过期之前可能仍然有效。

### 如果您升级

在[升级之前](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#before-you-upgrade)，请检查新版本的 `CHANGELOG.md` 中有关授权许可的更改，并将这些更改告知每个授权服务器的管理员。

### 如果您回滚升级

在[回滚升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#roll-back)之前，请保存 API 中每个有效 `wag` 凭据的记录。请使用可以读取所有 vault 的调用方，例如 `admin`。有关完整步骤，请参阅您要离开的版本的[归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)。0.17 或更早的版本不支持授权许可，如果设置了 `agent_identity.wag` 则无法启动。在该设置下不支持 `client_id` 的版本，如果设置了 `client_id` 则无法启动。

<Warning>
  恢复操作可能会移除 `wag` 凭据。此后，会话将使用其他凭据或不使用凭据调用其 MCP 服务器。
</Warning>

无论哪种情况，都请遵守以下规则：

* 将您已保存记录的每个凭据及其 vault 保留在原处，即使有错误提示要求删除该凭据。
* 对于 0.17 或更早的版本，请让客户端停止发送 `self-hosted-2026-12-01` beta。该版本会在环境和技能请求中拒绝它。
* 旧版本的文件可能会恢复您已移除的访问权限和较早的[签名密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#set-up-the-issuer)。在启动旧版本之前，请在文件中重复这些更改。
* 不要将任何授权服务器的颁发者 URL 和令牌端点放入旧版本的 `agent_identity.direct.audiences`。否则，MCP 服务器可能会在那里将智能体令牌作为授权许可提交。
* 不要将任何 `wag` 凭据或授权服务器的主机放入旧版本的 `mcp` 列表和 `CMA_MCP__ALLOWED_HOSTNAMES`。如果因为其他设置列出了这些主机而导致服务器无法启动，请也从中移除这些主机以及由此变为空的任何条目。
* 在支持授权许可的版本上，设置 `agent_identity.wag`，并按照[授予智能体访问权限](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants#give-an-agent-access)替换每个缺失或已更改的凭据。恢复之后，还要重复您在备份之后所做的每次删除，如果您之前已停止智能体的访问权限，请再次[停止智能体的访问权限](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants#stop-an-agents-access)。只有在此之后，才能恢复上一条规则所移除的内容。
