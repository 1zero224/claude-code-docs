---
title: 工作负载授权许可
url: https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants
description: 让智能体以自身身份调用受 OAuth 保护的 MCP 服务器，无需您存储任何密钥。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
---

<Note>
  工作负载授权许可目前处于 beta 阶段，需申请后方可使用。请为您的组织[申请访问权限](https://claude.com/form/workload-authorization-grants)。
</Note>

“Workload authorization grants”（工作负载授权许可），即 WAG，是 Claude Managed Agents 中智能体身份的一部分。它们让智能体能够以其自己的身份（而不是以您的身份）访问 MCP 服务器。您无需创建、存储或轮换任何令牌或密钥。WAG 基于 [Workload Authorization Grant 草案规范](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/)。

当智能体不代表任何一个用户执行操作时（例如分拣所有新支持工单的智能体），请使用 WAG。相比之下，如果智能体代表特定用户执行操作（例如读取该用户的电子邮件），请改为存储该用户的令牌（请参阅[使用 vault 进行身份验证](https://platform.claude.com/docs/zh-CN/managed-agents/vaults)）。

## 工作原理

您只需设置一次凭据，之后每当智能体需要访问令牌时，Anthropic 都会获取一个：

1. **您向 vault 添加一个 `wag` 凭据。** 响应中包含一个标识您组织的颁发者（issuer）URL。您需要将该颁发者注册到 MCP 服务器的授权服务器。
2. **Anthropic 签署授权许可。** 当会话调用 MCP 服务器时，Anthropic 会签署一个授权许可，即一个标识智能体和您组织的短期 “JSON Web Token”（JSON Web 令牌），即 JWT。有关授权许可包含的全部内容，请参阅[授权许可声明](https://platform.claude.com/docs/zh-CN/managed-agents/accept-workload-authorization-grants#grant-claims)。
3. **Anthropic 用授权许可交换访问令牌。** 它将授权许可发送到 MCP 服务器的授权服务器，并获得一个访问令牌作为回应。然后它使用该令牌调用 MCP 服务器。

## 开始之前

您需要具备以下条件：

* **您组织的访问权限：** 如果您尚未申请，请[申请访问权限](https://claude.com/form/workload-authorization-grants)。
* **支持 WAG 的 MCP 服务器：** 请查阅服务器的文档以确认其支持 WAG。如果您自行运行服务器，请参阅[接受工作负载授权许可](https://platform.claude.com/docs/zh-CN/managed-agents/accept-workload-authorization-grants)。
* **使用该服务器的智能体：** 请参阅[在智能体上声明 MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#declare-mcp-servers-on-the-agent)。
* **在智能体运行的工作区中创建 vault 和凭据的权限：** `developer` 组织角色在 Default Workspace 中拥有此权限，[Workspace Developer 角色](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#workspace-roles-and-permissions)在其他工作区中拥有此权限。使用 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)、[Workload Identity Federation](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation) 或[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)进行身份验证。不支持 Admin API 密钥。

## 设置凭据

<Steps>
  <Step title="创建 vault">
    为您的 `wag` 凭据[创建一个 vault](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#create-a-vault)。`wag` 凭据指定要调用哪个服务器，而不是由哪个智能体调用。共享同一 vault 的智能体并不共享身份：每个智能体的授权许可都携带其自己的智能体 ID，并且每个智能体都会获得自己的访问令牌。

    <CodeGroup>
      <CodeGroupItem>
        此示例使用来自 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)的令牌。在服务器或 CI 中，请改用来自 [Workload Identity Federation](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation) 的令牌。您也可以在此请求头中传递开发者 API 密钥。

        ```bash cURL
        curl --fail-with-body -sS https://api.anthropic.com/v1/vaults \
          -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01" \
          -H "content-type: application/json" \
          -d '{"display_name": "Service accounts"}'
        ```
      </CodeGroupItem>

      <CodeGroupItem>
        ```bash CLI
        ant apply vaults/service_accounts.yaml
        ```

        <File filename="vaults/service_accounts.yaml">
          ```yaml
          # yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/vault.json
          display_name: Service accounts
          ```
        </File>

        [`ant apply`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/apply) 会根据 `vaults/service_accounts.yaml` 创建 vault，打印其 ID，并将其记录到 `claude-lock.json` 中。
      </CodeGroupItem>

      ```python Python
      vault = client.beta.vaults.create(display_name="Service accounts")
      print(vault.id)
      ```

      ```typescript TypeScript
      const vault = await client.beta.vaults.create({ display_name: "Service accounts" });
      console.log(vault.id);
      ```

      ```csharp C#
      var vault = await client.Beta.Vaults.Create(new() { DisplayName = "Service accounts" });
      Console.WriteLine(vault.ID);
      ```

      ```go Go
      vault, err := client.Beta.Vaults.New(ctx, anthropic.BetaVaultNewParams{
      	DisplayName: "Service accounts",
      })
      if err != nil {
      	panic(err)
      }
      fmt.Println(vault.ID)
      ```

      ```java Java
      var vault = client.beta().vaults().create(VaultCreateParams.builder()
          .displayName("Service accounts")
          .build());
      IO.println(vault.id());
      ```

      ```php PHP
      $vault = $client->beta->vaults->create(displayName: 'Service accounts');
      echo $vault->id . "\n";
      ```

      ```ruby Ruby
      vault = client.beta.vaults.create(display_name: "Service accounts")
      puts vault.id
      ```

      ```rust Rust
      let params = VaultCreateParams::new("Service accounts");
      let vault = client.beta().vaults().create(params).await?;
      println!("{}", vault.id);
      ```

      ```hcl Terraform
      resource "anthropic_beta_vault" "service_accounts" {
        display_name = "Service accounts"
      }
      ```
    </CodeGroup>

    从输出中复制 vault 的 ID。您将在下一步中使用它。
  </Step>

  <Step title="将凭据添加到 vault">
    创建一个 `type` 设置为 `wag` 的凭据，并包含以下字段。MCP 服务器的文档会告诉您需要设置哪些可选字段。这些字段不可更改，因此如需更改某个字段，请[替换凭据](https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants#if-you-need-to-change-a-credential)。

    * **`mcp_server_url` (java: `mcpServerUrl`; php: `mcpServerURL`; csharp: `McpServerUrl`; go: `MCPServerURL`)：** 服务器的 `https` URL，与智能体上声明的一致。
    * **`scope` (csharp, go: `Scope`)（可选）：** 要请求的 OAuth 作用域（scope），以空格分隔。授权服务器决定授予哪些作用域。如果省略，授权服务器将应用其默认作用域或拒绝该请求。
    * **`aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`)（可选）：** 您在授权服务器上的账户标识符，例如 `acme-prod`。如果服务器要求提供，请设置此字段，通常是在您[在同一服务器上拥有多个账户](https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants#if-you-have-several-accounts-on-one-server)时。

    运行示例之前，请替换以下值：

    * **`vlt_011CZkZDLs7fYzm1hXNPeRjv`：** 您创建的 vault 的 ID。
    * **`https://mcp.example.com/mcp`：** 您的 MCP 服务器的 URL。
    * **`tickets:read`：** 要请求的作用域。如果不需要任何作用域，请删除该字段。

    <CodeGroup>
      <CodeGroupItem>
        此示例使用来自 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)的令牌，但任何[受支持的凭据](https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants#before-you-begin)都可用于此请求头。

        ```bash cURL
        curl --fail-with-body -sS \
          https://api.anthropic.com/v1/vaults/vlt_011CZkZDLs7fYzm1hXNPeRjv/credentials \
          -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01" \
          -H "content-type: application/json" \
          -d '{
            "display_name": "Tickets",
            "auth": {
              "type": "wag",
              "mcp_server_url": "https://mcp.example.com/mcp",
              "scope": "tickets:read"
            }
          }'
        ```
      </CodeGroupItem>

      <CodeGroupItem>
        请使用 `--auth` 标志传递 `auth`，而不要通过标准输入传递。某些 `ant` 版本在通过标准输入传递 `scope` 时会静默丢弃它。

        ```bash CLI
        ant beta:vaults:credentials create \
          --vault-id vlt_011CZkZDLs7fYzm1hXNPeRjv \
          --display-name Tickets \
          --auth '{type: wag, mcp_server_url: "https://mcp.example.com/mcp", scope: "tickets:read"}'
        ```
      </CodeGroupItem>
    </CodeGroup>
  </Step>

  <Step title="复制您的颁发者 URL">
    从响应的 `auth` 对象中复制 `issuer` URL。它在每个授权许可中标识您的组织，且无法在浏览器中打开。您的所有 `wag` 凭据共享同一个颁发者。

    ```json
    {
      "type": "wag",
      "mcp_server_url": "https://mcp.example.com/mcp",
      "aud_tenant": null,
      "scope": "tickets:read",
      "issuer": "https://identity.anthropic.com/issuers/iss_abcdefghijklmnopqrstuv"
    }
    ```
  </Step>

  <Step title="向授权服务器注册颁发者">
    在何处注册颁发者取决于 MCP 服务器。请在服务器的文档或管理设置中查找如何接受工作负载授权许可。在那里注册您的完整颁发者 URL，并为您的智能体授予访问权限。如果您自行运行服务器，请参阅[信任客户颁发者](https://platform.claude.com/docs/zh-CN/managed-agents/accept-workload-authorization-grants#trust-a-customer-issuer)。

    您可能还需要以下信息：

    * **智能体 ID：** 包括在[多智能体会话](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#connect-agents-to-mcp-servers)中调用该服务器的每个智能体。[内联智能体](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#predefined-and-inline-agents)使用会话智能体的身份。
    * **工作区 ID：** 使用[运行会话的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)的 ID。它涵盖该工作区中当前及未来的所有智能体。
  </Step>

  <Step title="使用该 vault 启动会话">
    像使用任何其他 vault 一样，[在创建会话时引用该 vault](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#reference-the-vault-at-session-creation)。
  </Step>
</Steps>

## 检查结果

创建凭据不会联系服务器，因此请运行一个会话来测试设置：

1. 向会话发送一条需要使用该服务器某个工具的消息。如果调用需要批准，请[确认工具调用](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#confirm-a-tool-call)。
2. 在[会话事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#list-past-events)中，查找包含工具输出的 `agent.mcp_tool_result` 事件。如果看到的是错误，请参阅[如果调用失败](https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants#if-a-call-fails)。
3. 如果 MCP 服务器提供日志或仪表板，请检查该调用是否显示在您预期的智能体下。

[OAuth 凭据的验证端点](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#diagnose-an-o-auth-refresh-failure)不支持 `wag` 凭据。

## 技术细节、规则和特殊情况

### 令牌如何共享和续期

Anthropic 会在调用首次需要访问令牌时请求令牌。当令牌即将过期或服务器返回 401 时，它会请求新令牌。每个智能体针对每个凭据获得自己的访问令牌。同一智能体使用该凭据的所有会话共享该令牌。内联智能体或[结果评估](https://platform.claude.com/docs/zh-CN/managed-agents/define-outcomes)使用会话智能体的令牌。

### 如果调用失败

如果 Anthropic 无法获取有效令牌，或者 MCP 服务器拒绝该令牌，会话会报告错误：

* **连接服务器时：** 会话会发出一个 [`session.error` 事件](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#handle-connection-and-authentication-failures)，并且该轮次在没有服务器工具的情况下继续进行。对于被拒绝的授权许可或令牌，错误类型为 `mcp_authentication_failed_error`；当令牌端点不可用时，错误类型为 `mcp_connection_failed_error`。
* **工具调用期间：** 会话会发出一个设置了 `is_error` (java, php: `isError`; csharp, go: `IsError`) 的 `agent.mcp_tool_result` 事件。

要重试，请向会话发送另一条消息。授权服务器拒绝授权许可后，Anthropic 会先退避一段时间再发送新的授权许可，即使对于新会话也是如此。要立即请求新令牌，请[替换凭据](https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants#if-you-need-to-change-a-credential)。

Anthropic 会限制每分钟为您的组织签署的授权许可数量。如果超出限制，需要新令牌的调用将失败，直到下一分钟。

### 如果您在同一服务器上拥有多个账户

名称 `aud_tenant` 是 “audience tenant”（受众租户）的缩写。受众是接收授权许可的授权服务器，租户是您在该服务器上的账户。

一个授权服务器通常为许多账户提供服务，而您的颁发者对您的所有账户都相同。例如，您可能在某个问题跟踪系统中拥有两个账户 `acme-prod` 和 `acme-sandbox`，它们位于同一个 MCP 服务器 URL 之后。请为每个账户在单独的 vault 中创建一个凭据，并将 `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) 设置为该账户的标识符。这样授权服务器就能为正确的账户颁发令牌。会话对每个服务器 URL 使用一个凭据，因此请只引用您所需账户对应的 vault。

### 如果您使用身份提供商

使用身份提供商来控制哪些智能体获得访问权限的功能目前处于 beta 阶段。如需了解集成详情，请在申请访问权限时注明您的提供商。

### 如果您需要更改凭据

您可以更新 `display_name` (java, php: `displayName`; csharp, go: `DisplayName`) 和 `metadata` (csharp, go: `Metadata`)，但不能更新 `auth` (csharp, go: `Auth`) 中的字段。要更改其中某个字段，请记录凭据的当前值，归档或删除该凭据，然后创建一个新凭据。已归档的 `wag` 凭据没有 `scope` (csharp, go: `Scope`)、`aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) 或 `issuer` (csharp, go: `Issuer`) 的值。

### 如果另一个凭据匹配同一服务器

`wag` 凭据遵循与其他 MCP 凭据相同的规则。有关同一 vault 中的重复凭据，请参阅[添加凭证](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#add-a-credential)；有关多个 vault 中的匹配，请参阅[在创建会话时引用 vault](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#reference-the-vault-at-session-creation)。

### 字段限制

| 字段 | 最大值 | 格式 |
| ----- | ----- | ----- |
| `mcp_server_url` (java: `mcpServerUrl`; php: `mcpServerURL`; csharp: `McpServerUrl`; go: `MCPServerURL`) | 2,047 个字符 | 默认端口，公共 ASCII 主机名且末尾无点，不含用户名或密码 |
| `scope` (csharp, go: `Scope`) | 512 个字符，16 个值 | OAuth 作用域值，不包括 Anthropic 保留的作用域 |
| `aud_tenant` (java, php: `audTenant`; csharp, go: `AudTenant`) | 256 个字符 | 不含空格的可打印 ASCII 字符 |

MCP 服务器 URL 不能指向 [MCP 隧道](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-tunnels/overview)。

## 可用性

工作负载授权许可在所有模型上处于 beta 阶段。

### API 支持

#### Claude API

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |

### 所需的 beta 请求头

[Beta 请求头概览](https://platform.claude.com/docs/zh-CN/api/beta-headers)

Beta 请求头让您可以在实验性功能和新模型能力成为标准 API 的一部分之前访问它们。

* `managed-agents-2026-04-01`

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 不具备资格 | 不具备资格 |
| 详细信息 | 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。 [了解更多](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-data-and-access#how-long-data-is-kept) | 不具备 HIPAA 资格。适用于所有 Managed Agents 子功能。 |

适用的端点：

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`

## 后续步骤

<CardGroup cols={2}>
  <Card title="权限策略" icon="check" href="https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies">
    控制智能体何时可以运行服务器的工具。
  </Card>
</CardGroup>
