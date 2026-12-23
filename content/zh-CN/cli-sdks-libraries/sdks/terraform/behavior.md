---
title: Terraform 提供程序的行为方式
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior
description: 关于 Anthropic Terraform 提供程序的可查阅事实：它在何处查找凭据、destroy 会执行什么操作，以及状态中保存了什么。
---

## 凭据查找顺序

提供程序按以下顺序使用它找到的第一个凭据：

1. 提供程序块中的 `profile`、`api_key` 或 `auth_token`。
2. `ANTHROPIC_API_KEY` 环境变量。
3. `ANTHROPIC_AUTH_TOKEN` 环境变量。
4. 由 `ANTHROPIC_PROFILE` 指定的配置文件。
5. [联合身份环境变量](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#environment-variables)。
6. 当前活动的配置文件。

## 组织锁定

在 Claude API 上，每个提供程序块都需要 `organization_id`。云平台使用其他参数，如[云平台](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#cloud-platforms)中所述。您可以在 Claude Console 的[组织设置](https://platform.claude.com/settings/organization)页面中，或在 `ant auth status` 的输出中找到该 ID。

在规划或应用任何内容之前，提供程序会确认其凭据属于该组织，如果不属于则停止：

```text wrap
the configured credentials belong to organization 11111111-..., but the
provider is pinned to organization_id = 00000000-...; refusing to plan or
apply. Use credentials for that organization or update organization_id
```

如果您切换组织，提供程序可能会因 `Resource belongs to another organization` 而停止，但如果规划会再次创建某个资源，应用该规划会将原始资源留在 Terraform 之外。

提供程序仅从提供程序块中读取其 `organization_id` 和 `workspace_id` 参数。`ANTHROPIC_ORGANIZATION_ID` 和 `ANTHROPIC_WORKSPACE_ID` [联合身份环境变量](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#environment-variables)，以及配置文件中同名的设置，属于凭据。例如，配置文件的 `workspace_id` 指定要登录的工作区。

## 工作区锁定

`workspace_id` 是可选的（在 Claude API 上），它还会检查工作区：

```hcl
provider "anthropic" {
  organization_id = "00000000-0000-0000-0000-000000000000"
  workspace_id    = "wrkspc_00000000000000000000000"
}
```

在 [Claude Console 的工作区](https://platform.claude.com/settings/workspaces)下找到该 ID。

凭据决定提供程序在哪个工作区中操作，而 `workspace_id` 只是对其进行检查。如果凭据在不同的工作区中操作，提供程序会报错并停止。例外情况是限定于组织的[个人密钥或服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)，它会在 `workspace_id` 所指定的工作区中操作。如果该密钥无法使用该工作区，提供程序会报错并停止。

凭据在哪个工作区中操作取决于其类型及其 [OAuth 作用域](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#oauth-scopes)：

| 凭据 | 其操作所在的工作区 |
| ----- | ----- |
| 联合身份配置文件，除非其唯一作用域是 `org:admin` | 其规则的工作区。如果规则涵盖所有工作区或多个工作区，则为配置文件自身 `workspace_id` 设置中的工作区，而不是提供程序块中的工作区。 |
| 登录，除非其唯一作用域是 `org:admin` | 您登录时选择的工作区。否则为组织的默认工作区。要使用其他工作区，请参阅[在工作区之间切换](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#switch-between-workspaces)。 |
| 工作区范围的[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types) | 其所限定的工作区。 |
| 唯一作用域为 `org:admin` 的联合身份令牌或登录令牌 | 无。 |
| Admin API 密钥 | 无。 |

最后两行中的凭据是组织级凭据。使用它们的块不能设置 `workspace_id`。

某些[个人密钥和服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)限定于组织，而不是某一个工作区。提供程序会将此类密钥视为组织级凭据，除非块设置了 `workspace_id`。设置 `workspace_id` 后，该密钥还可以管理[接受它的组织资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource)。

仅具有 `org:admin` 的登录不与任何工作区绑定。仅具有该作用域的联合身份令牌会与某个工作区绑定，但您无法使用 `workspace_id` 锁定它。要让此类令牌管理[组织 webhook](https://platform.claude.com/docs/zh-CN/manage-claude/organization-webhooks#before-you-begin)，该工作区必须是您组织的[默认工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#how-workspaces-work)。表格第一行说明了联合身份令牌如何获得其工作区。

## 资源以及 `terraform destroy` 的作用

有关每个资源的参数和属性，请参阅其参考页面，位于 [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 上。提供程序的资源类型比这些文档涵盖的更多，Registry 会列出全部资源类型。某些资源具有[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)，默认开启。在其开启时，`terraform destroy` 会报错并停止，而不是执行以下表格所述的操作。

### 组织资源

组织资源管理您组织的[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)及其成员、[服务账户和联合身份规则](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)、[加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)，以及 [OpenTelemetry 目标](https://platform.claude.com/docs/zh-CN/manage-claude/opentelemetry/api)。它们调用 [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api)。对于 Admin API 的其余部分，例如开发者 API 密钥、邀请和用量报告，请直接调用。有关完整示例，请参阅[示例：团队的工作区和 CI 身份](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity)。

| 资源 | `terraform destroy` |
| ----- | ----- |
| `anthropic_workspace` | 永久归档该工作区及其开发者 API 密钥。 |
| `anthropic_workspace_member` | 将用户从工作区中移除。 |
| `anthropic_service_account` | 永久归档该服务账户。 |
| `anthropic_workspace_service_account` | 将服务账户从工作区中移除。在[默认工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#how-workspaces-work)中，destroy 只会将该账户的角色重置为 `workspace_user`。 |
| `anthropic_federation_issuer` | 永久归档该颁发者。 |
| `anthropic_federation_rule` | 永久归档该规则。 |
| `anthropic_federation_rule_workspace` | 在该工作区中禁用该规则。`applies_to_all_workspaces` 设置为 `true` 的规则会在该工作区中保持启用状态，如[联合身份规则](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#federation-rules)中所述。 |
| `anthropic_external_key` | 删除密钥配置，但前提是没有任何工作区（无论是否已归档）使用该密钥。将密钥附加到工作区是单向操作。要停止管理该密钥，请使用带有 `lifecycle { destroy = false }` 的 `removed` 块。 |
| `anthropic_telemetry_destination` | 删除该目标。 |

对于具有用户或开发者等组织角色的人员，请使用 `anthropic_workspace_member`。组织管理员和计费成员已在每个工作区中拥有角色。API 会拒绝将他们添加到工作区或从工作区中移除。

`anthropic_beta_claude_tag_*` 资源为 Claude Enterprise 组织管理 Slack 中的 Claude Tag。它们使用 Enterprise Admin API 密钥，而不是[各资源的凭据](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource)中所列的凭据。请为它们提供单独的配置或单独的提供程序块，并锁定到该 Claude Enterprise 组织。如果其他提供程序块共享该配置，请在每个块中设置 `profile`。否则，这些块可能会从 `ANTHROPIC_API_KEY` 中获取 Enterprise Admin API 密钥（请参阅[多个身份](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#multiple-identities)）。请参阅[使用 Terraform 管理 Claude Tag](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform)。

### Managed Agents 资源

这些资源在提供程序操作所在的工作区中设置 Claude Managed Agents。您只需创建一次，它们会在各个会话中持续存在。有关概念，请参阅 [Claude Managed Agents 概述](https://platform.claude.com/docs/zh-CN/managed-agents/overview)。

| 资源 | `terraform destroy` | 在 Terraform 中展示它的页面 |
| ----- | ----- | ----- |
| `anthropic_beta_agent` | 永久归档该智能体及其部署。 | [定义您的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/agent-setup)、[工具](https://platform.claude.com/docs/zh-CN/managed-agents/tools)、[MCP 连接器](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector)、[多智能体编排](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration) |
| `anthropic_beta_environment` | 删除该环境。 | [云环境设置](https://platform.claude.com/docs/zh-CN/managed-agents/environments) |
| `anthropic_beta_vault` | 删除该保管库。 | [使用 vault 进行身份验证](https://platform.claude.com/docs/zh-CN/managed-agents/vaults) |
| `anthropic_beta_vault_credential` | 删除该凭据。 | [使用 vault 进行身份验证](https://platform.claude.com/docs/zh-CN/managed-agents/vaults) |
| `anthropic_skill` | 删除该技能及其所有版本。 | [技能](https://platform.claude.com/docs/zh-CN/managed-agents/skills) |
| `anthropic_beta_memory_store` | 删除该存储。 | [使用智能体记忆](https://platform.claude.com/docs/zh-CN/managed-agents/memory) |
| `anthropic_beta_memory` | 删除该文档。 | [使用智能体记忆](https://platform.claude.com/docs/zh-CN/managed-agents/memory) |
| `anthropic_beta_deployment` | 永久归档该部署，从而结束其调度计划。 | [计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments) |

每个 `beta_` 类型都会调用一个 beta API。提供程序会发送对该 API 的每次调用都需要的任何 [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)。要发送其他标头（例如单个参数所需的标头），请将其列在该类型的 `betas` 参数中（如果该类型有此参数）。

## 各资源的凭据

此表显示本页中的资源接受哪些凭据（在 Claude API 上）。

| 资源 | 联合身份配置文件 | 登录 | 工作区范围的[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types) | [Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys) |
| ----- | ----- | ----- | ----- | ----- |
| [Managed Agents 资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources) | [具有 `workspace:developer` 的规则](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#run-terraform-from-a-pipeline)。其他作用域均不可用。 | 使用默认作用域，如[在终端上运行 Terraform](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#run-terraform-at-a-terminal) 中所述。<br />`--scope org:admin` 会替换这些作用域。 | 是 | 否 |
| [组织资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#organization-resources)：工作区、工作区成员、外部密钥、OpenTelemetry 目标和组织用户数据源 | [具有 `org:admin` 的规则](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | [`--scope org:admin`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | 否 | 是，但对 OpenTelemetry 目标的更改除外。 |
| [组织资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#organization-resources)：服务账户、工作区服务账户、联合身份颁发者、联合身份规则和联合身份规则工作区 | [具有 `org:admin` 的规则](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | [`--scope org:admin`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials) | 否 | 否。这些端点需要 `org:admin` 令牌。 |

在此表中，来自[联合身份环境变量](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#environment-variables)的令牌视为联合身份配置文件。`ANTHROPIC_AUTH_TOKEN` 或块的 `auth_token` 中的令牌视为其来源凭据。

登录以您自己的角色进行操作。要创建、更改或销毁智能体、部署、保管库、保管库凭据或环境，您至少需要开发者角色。该角色可以是组织中的角色，也可以是登录所操作工作区中的角色，其中 Workspace Limited Developer 也算在内。如果角色较低（例如用户或计费），您可以读取这些资源，但 API 会拒绝这些更改。对于记忆存储和记忆，登录不需要开发者角色。对于技能，即使只是读取，登录也至少需要开发者角色。限定于某个工作区的[个人密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)同样受您角色的限制，包括在技能和读取环境方面。

即使拥有 `org:admin`，某些更改仍需要通过 Claude Console 进行，例如管理授予该作用域的联合身份规则。有关列表，请参阅[权限和约束](https://platform.claude.com/docs/zh-CN/manage-claude/wif-admin-api#permissions-and-constraints)。

如果您的联合身份配置文件或登录缺少 `org:admin`，API 会针对服务账户、工作区服务账户和联合身份资源返回"not found"。如果您的登录持有 `org:admin`，但其所属的人员已不再是组织管理员，您也会得到相同的答复。而 API 密钥则会收到明确的拒绝。

如果 Terraform 已在管理其中任何资源，它将无法判断这些资源是否仍然存在。`terraform plan`、`terraform apply` 和 `terraform destroy` 会因"Cannot tell whether the resource exists"之类的错误而停止，并将这些资源保留在状态中。

要修复该错误，请为管理这些资源的提供程序块提供具有 `org:admin` 的凭据，然后再次运行该命令。该凭据的用户或服务账户需要具有组织管理员角色。有关说明，请参阅[组织凭据](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#organization-credentials)。

限定于组织的[个人密钥或服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)无法通过提供程序管理 Managed Agents 资源。它也无法管理服务账户、工作区服务账户或联合身份资源。要管理工作区、工作区成员和外部密钥，其用户或服务账户需要具有组织管理员角色。该密钥可以读取 OpenTelemetry 目标，但无法创建、更改或销毁它们。如果某次 apply 撤销了某个目标在您的可观测性平台上使用的凭据，该密钥无法为该目标提供新凭据。随后，该目标的导出就会停止。

如果提供程序块设置了 [`workspace_id`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#workspace-pin)，则对 Managed Agents 资源的限制不适用。

## 各云平台上的资源

在 Claude Models on Google Cloud (Anthropic managed) 和 Claude Platform on AWS 上，提供程序块的 `workspace_id` 代替 `organization_id`，用于指定提供程序操作所在的工作区。该工作区必须在您运行 `terraform plan` 之前已存在。决定您的云凭据可以访问哪些内容的是您云平台的 IAM，而不是 `workspace_id`。

### Claude Platform on AWS

在[资源以及 `terraform destroy` 的作用](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#resources-and-what-terraform-destroy-does)下的表格中，您可以在此平台上使用以下资源及其拥有的任何数据源：

* `anthropic_workspace`
* `anthropic_external_key`
* `anthropic_telemetry_destination`
* `anthropic_beta_agent`
* `anthropic_beta_environment`
* `anthropic_beta_vault`
* `anthropic_beta_vault_credential`
* `anthropic_skill`
* `anthropic_beta_memory_store`
* `anthropic_beta_memory`

您还可以使用以下内容：

* `anthropic_beta_skill`
* `anthropic_beta_telemetry_destination`
* `anthropic_beta_workspace`
* `anthropic_compliance_settings`
* `anthropic_models` 数据源

### Claude Models on Google Cloud (Anthropic managed)

在[资源以及 `terraform destroy` 的作用](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#resources-and-what-terraform-destroy-does)下的表格中，您可以在此平台上使用以下资源及其拥有的任何数据源：

* `anthropic_workspace`
* `anthropic_external_key`
* `anthropic_telemetry_destination`
* `anthropic_beta_agent`
* `anthropic_beta_environment`
* `anthropic_beta_vault`
* `anthropic_beta_vault_credential`
* `anthropic_skill`
* `anthropic_beta_memory_store`
* `anthropic_beta_memory`
* `anthropic_beta_deployment`

您还可以使用以下内容：

* `anthropic_beta_skill`
* `anthropic_beta_telemetry_destination`
* `anthropic_beta_workspace`
* `anthropic_compliance_settings`
* `anthropic_models` 数据源
* `anthropic_rate_limits` 数据源
* `anthropic_workspace_rate_limits` 数据源

### Claude Managed Agents on Amazon Bedrock

在此平台上，您可以使用以下资源及其数据源：

* `anthropic_beta_bedrock_agent`
* `anthropic_beta_bedrock_memory_store`
* `anthropic_beta_bedrock_memory`

在这里，`workspace_id` 指定一个 Amazon Bedrock 项目，如 [Claude Managed Agents on Amazon Bedrock](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#claude-managed-agents-on-amazon-bedrock) 中所述。`terraform destroy` 会永久归档智能体，并删除记忆存储或记忆。智能体和记忆存储具有[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)。

## 删除保护

当 `deletion_protection` 开启时，提供程序会报错并停止，而不是销毁或替换资源。如果 `terraform destroy` 或已删除的资源块将会销毁受保护的资源，规划会失败，且不会销毁任何内容。`anthropic_workspace`、`anthropic_service_account`、`anthropic_federation_rule` 和 `anthropic_skill` 等资源具有此参数，每个资源在 [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 上的页面都会显示该参数。其默认值为 `true`，包括您导入的资源或由早期提供程序版本创建的资源。

提供程序从状态中读取此设置，因此一次 apply 无法同时关闭保护并销毁资源。出于同样的原因，与 `lifecycle { prevent_destroy = true }` 不同，在您删除资源块之后，保护仍然有效。有关步骤，请参阅[销毁或替换受保护的资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#destroy-or-replace-a-protected-resource)。

### 强制替换

对配置的某些更改会替换资源。在保护开启时，包含此类更改的规划会失败。

当 Terraform 通过 `-replace`、`replace_triggered_by` 或被污染（tainted）的资源强制替换时，它不会通知提供程序。在保护开启时，即使规划无错误地运行，apply 也会失败。在 apply 停止之前，它可能会销毁依赖于受保护资源的资源。要先关闭保护，请参阅[销毁或替换受保护的资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#destroy-or-replace-a-protected-resource)。

### 服务账户名称冲突

在对具有 `create_before_destroy` 的服务账户进行强制替换时，Terraform 会先创建新账户，然后再归档旧账户。两个未归档的服务账户不能同名，因此创建新账户会失败。请在替换旧账户的那次 apply 中为新账户指定不同的 `name`。要重命名账户，请参阅[重命名服务账户](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#rename-a-service-account)。

## 智能体版本

对智能体的每次更改都会发布一个新版本。`version` 属性从 1 开始，每次更改智能体的 apply 都会使其递增。仅指定智能体 ID 的会话使用最新版本。同时指定版本的会话会停留在该版本上。

## 多智能体设置

智能体的 `multiagent` 参数接受一个对象，其唯一的键是一个带日期的类型名称：`multiagent = { multiagent_20261001 = { ... } }`。使用 `multiagent_20261001` 类型，智能体可以将工作交给子智能体、启动工作流运行，以及咨询顾问模型。该类型的设置 `subagents`、`workflows` 和 `advisor` 位于 `multiagent_20261001` 对象内部。有关每个设置的作用，请参阅[多智能体编排](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration)。

`subagents.enabled.predefined_agents` 列出该智能体可以委派的智能体，`workflows.enabled.predefined_agents` 列出工作流可以使用的智能体。这两个设置采用相同的形式：`subagents = { enabled = { predefined_agents = [...] } }`。

要关闭某个设置，请在其中写入 `disabled = {}`，例如 `workflows = { disabled = {} }`。如果您从 Terraform 配置中移除 `subagents`、`workflows` 或 `advisor`，智能体会保留其现有值。

### 指定智能体的条目

指定智能体的条目采用 `{ agent = { id = ..., version = ... } }` 的形式。任一列表中的每个条目决定其智能体运行哪个版本：

* 诸如 `{ agent = { id = anthropic_beta_agent.researcher.id, version = anthropic_beta_agent.researcher.version } }` 的条目会跟踪 researcher，因此更改 researcher 的 apply 也会更新该列表。
* 仅包含 `id` 的条目在您首次应用该条目时获取智能体的最新版本。每当该条目在列表中的位置发生变化时（例如您在其上方添加或移除条目），它会再次获取最新版本。当智能体有新版本时，该条目会停留在其现有版本上。
* 带有字面量 `version` 的条目会固定在该版本上。

`{ self = {} }` 条目允许智能体委派给其自身的副本。

## 技能文件

`anthropic_skill` 将一个文件夹中的文件发布为技能。每个 `file` 块设置 `path`（文件在技能中的路径），以及以下选项中的恰好一项：

* `source`，磁盘上文件的路径。支持二进制文件。
* `content`，在配置中编写的文本。

每个 `file` 块的 `path` 都以相同的顶层文件夹开头，且 `SKILL.md` 直接位于该文件夹中，例如 `my-skill/SKILL.md`。文件夹的名称必须与 `SKILL.md` frontmatter 中的 `name` 一致。

更改 `display_name` 或 `SKILL.md` 中的 `name` 会替换该技能，从而删除其所有版本。在进行任一更改之前，请关闭[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)。

### 技能版本

每次更改文件的 apply 都会发布一个新版本，`latest_version_id` 显示最新的版本。在其 `skills` 参数中列出该技能但未指定 `version` 的智能体使用最新版本。

## 部署

### 部署版本

`agent` 指定智能体及其版本（可选），例如 `agent = { agent = { id = anthropic_beta_agent.reporter.id, version = anthropic_beta_agent.reporter.version } }`。以这种方式设置 `version` 后，更改智能体的 apply 也会将部署移到新版本。如果不设置 `version`，当智能体有新版本时，部署会停留在其现有版本上。

### 已暂停的部署

`anthropic_beta_deployment` 的运行可能会以重试无法修复的方式失败，例如其环境或保管库已被归档或删除。此时 API 会暂停该部署，而 Terraform 不会恢复它。只读的 `status` 显示 `paused`，原因记录在 `paused_reason` 中。修复原因后，按照[管理部署生命周期](https://platform.claude.com/docs/zh-CN/managed-agents/scheduled-deployments#managing-deployment-lifecycle)中的说明取消暂停该部署。

## 在 Terraform 之外进行的更改

### 联合身份规则

规则自身的 `workspace_id` 会在一个工作区中启用该规则。每个 `anthropic_federation_rule_workspace` 会在另一个工作区中启用该规则。

当 `applies_to_all_workspaces` 为 `true` 时，无论规则的 `workspace_ids` 列表包含什么，该规则都会在每个工作区中启用。此时创建或销毁 `anthropic_federation_rule_workspace` 只会编辑该列表，下表中的更改也是如此。

要将规则限制在特定工作区，请将 `applies_to_all_workspaces` 设置为 `false`，并在同一次 apply 中设置规则自身的 `workspace_id`。之后，该规则仅在其 `workspace_ids` 列表中的工作区中启用，该列表可能包含的工作区不止您设置的那一个。

| 有人在 Terraform 之外进行的更改 | Terraform 的行为 |
| ----- | ----- |
| 有人在 `anthropic_federation_rule_workspace` 所指定的工作区中禁用了该规则。 | 下一次 `terraform plan` 会显示该更改。下一次 `terraform apply` 会在该工作区中重新启用该规则。 |
| 有人在另一个工作区中启用了该规则。 | Terraform 不执行任何操作，因此该规则在该工作区中保持启用状态。普通的 `terraform plan` 报告没有更改。`terraform plan -refresh-only` 会在规则的 `workspace_ids` 属性中显示新增的工作区。下一次 `terraform apply` 会将新列表保存到状态中，因此之后的规划都不会再显示该更改。 |

[Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 会记录每项此类更改以及进行更改的人。

### 在其他地方发布的技能版本

如果有人在 Terraform 之外发布了该技能的版本，下一次规划会显示"Skill changed outside Terraform"警告。该规划无法显示技能文件中更改了什么。Terraform 会提议将您声明的文件发布为新版本，下一次 apply 会执行该操作。请参阅[技能](https://platform.claude.com/docs/zh-CN/managed-agents/skills)。

### 智能体编辑的记忆文档

由于智能体会在会话期间编辑文档，同时管理文档内容的配置可能会覆盖它们的编辑。对于由智能体拥有的文档，请在其 `anthropic_beta_memory` 资源中添加 `lifecycle { ignore_changes = [content] }`。请参阅[使用智能体记忆](https://platform.claude.com/docs/zh-CN/managed-agents/memory)。

### 已删除或已归档的对象

如果有人在 Terraform 之外删除或归档了某个对象，下一次规划会警告该对象已不存在，并提议重新创建它。对于服务账户、工作区服务账户和联合身份资源，缺少 `org:admin` 的联合身份配置文件或登录会改为收到错误。请参阅[各资源的凭据](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource)。

## 状态和规划输出

Terraform 会以纯文本形式将您配置的所有内容存储在其状态中，规划输出也会显示相同的值，包括在拉取请求评论和 CI 日志中。将值标记为敏感会在规划输出中隐藏它，但 Terraform 仍会将其存储在状态中。

对于组织资源，状态包含：

* 您的工作区和服务账户的布局
* 您的联合身份颁发者和规则
* 您的加密密钥的标识符
* 您的 OpenTelemetry 目标的端点 URL 和标头名称
* 成员的姓名、电子邮件和角色（如果您使用 `anthropic_organization_user` 或 `anthropic_organization_users` 数据源）

它不包含任何机密，但会显示哪些人和哪些服务账户可以在您的组织中操作。

对于 Managed Agents 资源，状态包含智能体的"system prompt"（系统提示）、自定义工具架构、记忆内容，以及以 `content` 形式编写的技能文件。对于以 `source` 形式提供的技能文件，状态仅存储其哈希值。保管库凭据机密和部署的 GitHub 仓库令牌是例外：它们是只写参数。

### 只写参数

`anthropic_beta_vault_credential` 的机密参数（例如 `token_wo` 和 `secret_value_wo`）是只写的。Terraform 会将只写值发送到 API，但从不将其存储在状态或规划中。使用 `ephemeral = true` 声明提供这些参数的变量，如[确保 state 和计划的安全](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#keep-state-and-plans-safe)中所述。

Terraform 无法检测只写值何时发生变化，且 API 从不返回机密。

每个只写参数都有一个配套的 `_wo_version` 参数，例如 `token_wo_version`。要发送新值（例如在您轮换机密之后），请更改其 `_wo_version`。

### 保管库凭据

API 仅通过 URL 将保管库凭据与智能体的 MCP 服务器匹配，因此凭据的 `mcp_server_url` 必须与智能体 `mcp_servers` 条目中的 URL 相同。如果服务支持 OAuth，请优先使用带有刷新令牌的 `mcp_oauth` 凭据，而不是长期有效的静态令牌。

## 错误消息

当 API 返回错误时，提供程序会报告其消息、类型、端点和请求 ID。要报告问题，请[在提供程序的 GitHub 仓库中提交 issue](https://github.com/anthropics/terraform-provider-anthropic/issues)，并附上请求 ID。

## 语义化版本

提供程序通常遵循[语义化版本 2.0.0](https://semver.org/spec/v2.0.0.html) 规范。某些不向后兼容的更改可能会在次要版本中发布。由于提供程序处于 beta 阶段，资源类型及其参数也可能以需要更新您配置的方式发生变化。请[提交您的锁文件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#pin-the-providers-release)，以便由您决定何时采用新版本。
