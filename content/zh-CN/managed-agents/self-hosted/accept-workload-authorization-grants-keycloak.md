---
title: 为工作负载授权许可设置 Keycloak
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak
description: 将 Keycloak realm 设置为自托管 Claude Managed Agents 部署所签名授权许可的授权服务器。
---

[Keycloak](https://www.keycloak.org) 是一个开源的身份和访问管理服务器，您可以将其作为授权服务器运行。它可以[接受工作负载授权许可](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants)，这些授权许可来自[自托管 Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted) 部署，但它不会检查 `typ`、`agent_id` 或 `resource`。以下步骤用于弥补这些检查，因此请不要跳过任何一步。

作为 Keycloak 管理员，请先设置一次 realm，然后添加其作用域和智能体。对于每个新的作用域或智能体，请重复这些步骤。对于本页步骤未更改的每项默认设置，请保持不变。

## 开始之前

请确保您具备以下条件：

* 位于 `https` URL 且没有重定向的 Keycloak
* Keycloak 与部署服务器上的时钟相差不到 30 秒
* 部署的颁发者（issuer）URL 和密钥集文件
* MCP 服务器的确切 URL 和 scope（作用域）名称

## 设置 realm

请为每个 MCP 服务器执行一次这些步骤。其他 MCP 服务器或部署需要各自的 realm。

<Warning>
  在共享 realm 中，一个 MCP 服务器可能获得另一个 MCP 服务器会接受的令牌。
</Warning>

<Steps>
  <Step title="创建 realm">
    为替代 `resource` 检查，请创建一个仅供一个部署的智能体以及一个单租户 MCP 服务器使用的 realm。
  </Step>

  <Step title="添加身份提供商">
    将该部署添加为 **JWT Authorization Grant** 身份提供商（identity provider），并填写其颁发者 URL。关闭 **Use JWKS URL**，并将密钥集粘贴到 **Validating public key** 中。
  </Step>

  <Step title="添加部署的客户端">
    添加一个客户端，其 ID 不能是部署的颁发者 URL，开启 **Client authentication**，并将 **JWT Authorization Grant** 设为其唯一的流程。允许您添加的提供商，并更改以下选项卡：

    * **Credentials：** 选择 **Signed JWT**。
    * **Keys：** 将密钥集作为 **JSON Web Key Set** 导入。
    * **Client scopes：** 移除除 `basic` 以外的所有项。列表的第二页还有两项需要移除：`roles` 和 `web-origins`。在专用作用域中，关闭 **Full scope allowed**。
    * **Advanced：** 添加一个从该提供商到 realm 颁发者 URL 的 **Custom audience mapping**，例如 `https://keycloak.example.com/realms/tickets`。
  </Step>

  <Step title="要求 platform 声明">
    为替代 `typ` 检查，请要求声明 `platform`，只有授权许可才携带该声明。添加一个客户端配置文件（client profile），其 `jwt-claim-enforcer` 执行器将该声明限制为 `managed_agents`。通过一个客户端策略应用该配置文件，该策略的 `identity-provider-alias` 条件中列出该提供商。
  </Step>

  <Step title="如有需要，添加内省客户端">
    如果 MCP 服务器会对令牌进行内省（introspect），请添加第二个开启 **Client authentication** 且关闭 **Standard Token Exchange** 的客户端。
  </Step>

  <Step title="告知部署的运营方">
    按照[信任部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants#trust-the-deployment)中的第 7 步操作。让运营方为该 realm 仅列出此 MCP 服务器的完整 URL，且其路径下不得有其他服务器。
  </Step>

  <Step title="让所有者设置 MCP 服务器">
    让 MCP 服务器的所有者按照[设置 MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants#set-up-the-mcp-server)进行操作。缺少角色的智能体仍会获得令牌，只有受众和作用域检查会阻止该令牌。
  </Step>
</Steps>

## 添加作用域

请为 MCP 服务器的每个作用域执行这些步骤，并为每个新作用域再次执行。

<Steps>
  <Step title="添加角色">
    添加一个不包含任何其他角色的 realm 角色。使其不属于默认角色，也不属于任何组。
  </Step>

  <Step title="添加客户端作用域">
    添加一个以该作用域名称命名的客户端作用域，并更改以下选项卡：

    * **Settings：** 开启 **Include in token scope**。
    * **Mappers：** 添加一个 **Audience** 映射器，在 **Included Custom Audience** 中填写 MCP 服务器的 URL。如果您有内省客户端，请添加第二个 **Audience** 映射器，在 **Included Client Audience** 中填写该客户端。
    * **Scope：** 分配该角色。没有角色的作用域会授予每个智能体。
  </Step>

  <Step title="将作用域添加到部署的客户端">
    将该客户端作用域作为可选项添加到部署的客户端。
  </Step>

  <Step title="将新作用域分配给其智能体">
    首次设置时请跳过此步骤。对于之后添加的每个作用域，请将该角色分配给其智能体已有的任何用户。然后，运行[角色移除测试](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak#check-the-result)。
  </Step>
</Steps>

## 添加智能体

为替代 `agent_id` 检查，每个智能体和子智能体都有自己的用户。请使用运营方提供的 ID 和作用域，为每个现有智能体和子智能体执行这些步骤。在运营方[设置好其服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants#set-up-your-server)之后，为每个新的智能体和子智能体重复这些步骤。在此之前，部署可能会拒绝保存指定了该 MCP 服务器的智能体。

<Steps>
  <Step title="添加用户">
    添加一个不属于任何组的用户。
  </Step>

  <Step title="分配其角色">
    在 **Role mapping** 选项卡上，仅分配该智能体的作用域对应的角色。Keycloak 添加的 `default-roles-` 角色可以保留。
  </Step>

  <Step title="将用户链接到智能体">
    在 **Identity provider links** 选项卡上，链接该提供商，将智能体 ID 作为 **Username**，将授权许可的 `sub` 作为 **User ID**。`sub` 的构成方式是：将部署颁发者 URL 中的 `https` 替换为 `wimse`，然后加上 `/issuers/default/agent/` 和智能体 ID。如果运营方为该智能体提供了租户 ID，请用它替换 `default`。
  </Step>
</Steps>

## 检查结果

在使用之前，请运行[接受授权许可的测试](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants#check-the-result)，运营方的测试也要运行。在运营方的作用域测试中，添加的作用域是 `roles`，且必须得到 `invalid_scope`。表中的 URL 更改涵盖了使用其他受众的测试。

任何能够启动测试智能体会话的人都拥有所有作用域，因此在任何测试之后请删除该测试智能体的用户。如需添加该用户，请按照[添加智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/accept-workload-authorization-grants-keycloak#add-an-agent)操作，并分配每个作用域的角色。

对于每一行，请进行更改，让该智能体调用一个工具，然后撤销更改。每次撤销后，相同的调用必须成功。每次调用都需要一个新会话，以及一个拥有所有作用域的 vault 凭据。

| 更改 | 会话的部署日志中必须包含 |
| ----- | ----- |
| 对于每个角色，仅从用户中移除该角色，并调用需要该角色的工具 | `did not accept` |
| 更改每个作用域的映射器中 MCP 服务器的 URL | `did not accept` |
| 更改 **Custom audience mapping** 的值 | `answer` 为 `invalid_grant` |
| 将执行器的声明名称替换为授权许可中不存在的名称，例如 `platform_test` | `answer` 为 `invalid_request` |

如果一个必须成功的调用得到的 `answer` 为 `invalid_client` 或 `invalid_grant`，原因可能是时钟。如果某项测试失败，请修复相应的检查并重复所有测试。任何升级之后也要在没有智能体工作时重复这些测试，因为除移除角色之外的每项更改都可能使任何智能体停止工作。

## 处理其他变更

请按以下方式处理每项变更：

* **对角色的更改：** 重复角色移除测试。
* **新的密钥集：** 立即替换提供商和部署的客户端中的密钥集。然后，在该客户端的 **Settings** 选项卡上点击 **Save**，否则已移除的密钥可能仍然有效。
* **新的 `sub` 或 `platform`：** 在您更新链接或配置文件之前，授权许可都会失败，因此请让运营方[在升级之前](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants#if-you-upgrade)告知您。
* **必须停止某个智能体：** 禁用运营方指定的每个用户。已颁发的令牌还可能继续有效 5 分钟，除非 MCP 服务器每次都对其进行内省。
