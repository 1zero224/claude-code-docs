---
title: 运维 Terraform provider
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations
description: 首次 apply 之后的任务：导入现有资源、确保 state 和计划的安全，以及开启日志。
---

## 固定 provider 的版本

`terraform init` 会选择最新版本，并将其记录在 `.terraform.lock.hcl` 中。请提交该文件，以便在您运行 `terraform init -upgrade` 之前，每台机器都使用相同的版本。

## 在模块中使用 provider

任何使用该 provider 的资源或数据源的模块，都需要在其自身的 `required_providers` 块中包含 `source = "anthropics/anthropic"`。如果没有此设置，Terraform 会搜索 `hashicorp/anthropic`，并且 `terraform init` 会失败。

## 销毁或替换受保护的资源

要销毁或替换受保护的资源，请先设置 `deletion_protection = false`，并单独 apply 该更改。

然后再销毁或替换该资源。替换之后，请重新设置 `deletion_protection = true`，然后 apply。[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)解释了为什么关闭保护需要单独进行一次 apply。

## 在不归档的情况下进行重构

使用 `moved` 块更改资源的地址，并使用带有 `lifecycle { destroy = false }` 的 `removed` 块停止管理某个资源。为任何绝不能因错误计划而被归档的资源添加 `lifecycle { prevent_destroy = true }`。

`moved` 块无法更改资源的类型：计划会因 `Unable to Move Resource State` 而停止。要将工作区从 `anthropic_workspace` 更改为 `anthropic_beta_workspace`，请按照 [`anthropic_beta_workspace`](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs/resources/beta_workspace) 参考页面上的步骤操作。

## 重命名服务账户

重命名会替换服务账户。要重命名被联合规则指向的服务账户：

1. 为该服务账户添加 `lifecycle { create_before_destroy = true }`。
2. 关闭该服务账户的[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)，并单独 apply 该更改。
3. 更改账户名称，然后 apply。
4. 重新设置 `deletion_protection = true`，然后 apply。

使用 `create_before_destroy` 时，Terraform 会先创建新账户并更新规则，然后再归档旧账户。

## 将加密密钥关联到工作区

一旦将密钥关联到工作区，就无法再解除关联或替换该密钥。

在将密钥关联到工作区之前，请先[授予 Anthropic 访问该密钥的权限](https://platform.claude.com/docs/zh-CN/manage-claude/cmek#set-it-up)。关联方式取决于您的 provider 块所使用的平台，而不是密钥所在的位置：

* 在 Claude API 上，单独 apply `anthropic_external_key` 资源，并[验证密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-admin-api#create-validate-attach)。然后在 `anthropic_workspace` 上设置 `external_key_id`。
* 在 Claude Platform on AWS 上，声明 `anthropic_external_key` 资源，并在 `anthropic_workspace` 上设置 `external_key_id`。关联时会检查密钥，如[在 Claude Platform on AWS 上设置 CMEK](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-claude-platform-on-aws#register-the-key-with-anthropic) 中所述。
* 在 Claude Models on Google Cloud (Anthropic managed) 上，apply `anthropic_external_key` 资源。然后在 Claude Console 中验证密钥并进行关联，如[使用 Google Cloud KMS 设置 CMEK](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-google-cloud-kms#register-the-key-with-anthropic) 中所述。

一旦任何工作区使用了某个 `anthropic_external_key`，就无法再更改该资源的 `provider_config`。要使用其他密钥，请使用该密钥创建一个新工作区，如[更换密钥或停止使用 CMEK](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-key-lifecycle#change-keys) 中所述。

## 导入现有资源

您可以导入 [Terraform provider 的行为方式](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#resources-and-what-terraform-destroy-does)中列出的每一种资源。每个资源的参考页面（位于 [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 上）都列出了其导入 ID。添加一个 `import` 块，然后生成资源块：

```hcl
import {
  to = anthropic_workspace.research
  id = "wrkspc_01AbCdEf23GhIj"
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

生成的配置中缺少您所导入资源内部的一些值：

* 密钥（secret），它们无法被导入。它们位于 vault 凭据以及部署的 GitHub 仓库的只写参数中。这些参数的名称以 `_wo` 结尾。
* Skill 文件，它们无法被导入。它们位于每个 skill 的 `file` 块中。
* URL，它们属于敏感信息，因此生成的配置将其保留为 `null`。它们位于每个 agent 的 `mcp_servers` 中，以及 vault 凭据的 `mcp_server_url` 和 `token_endpoint` 中。

请在 `generated.tf` 中添加这些值。

导入的 `anthropic_beta_telemetry_destination` 会保留其发送到您的可观测性平台的请求标头（例如该平台的 API 密钥）。生成的配置中没有 `headers_wo`，因为 API 从不返回这些标头的值。要在 Terraform 中管理它们，请在同一次 apply 中设置 `headers_wo` 和新的 `headers_wo_version`。

然后运行 `terraform plan` 检查结果，并运行 `terraform apply` 完成导入。

## 创建失败后的恢复

在发生服务器错误或连接中断后，provider 不会重试大多数创建操作，以避免产生重复对象。在发生上述任一情况或 apply 被中断之后，该对象可能已经存在，但不在 Terraform state 中。

请检查该对象是否存在，如果存在，请按照[导入现有资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#import-existing-resources)中的说明将其导入。如果不导入，下一次 apply 可能会创建重复对象或失败。

## 确保 state 和计划的安全

* 将 state 存储在加密、启用版本控制、记录访问日志、受访问控制且支持锁定的远程后端中，并仅允许执行 apply 的流水线读取。例如，使用配合 KMS 密钥和最小权限 IAM 的 S3、配合客户管理密钥的 GCS，或 HCP Terraform。
* 切勿提交 `.tfstate` 文件，并将保存的计划以及 CI 中的任何 state 或计划产物视为机密。
* 使用 `ephemeral = true` 声明为只写参数提供值的变量，因为保存的计划会记录每个非 ephemeral 变量的值。

HashiCorp 的[管理敏感数据](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)指南涵盖了其余内容。

## 通过 Terraform 输出启动会话

会话不是资源。要按计划启动会话，请改用[定时部署](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deployments)。

会话需要 agent 的 `id` 和 `environment_id`。它还可以指定 agent 的 `version`、`vault_ids`，以及作为 `resources` 挂载的任何记忆存储。请从您的配置中输出这些值。

[`managed-agents/coding-agent`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/managed-agents/coding-agent) 示例将整个请求体渲染为 `session_request` 输出。运行 `terraform output -raw session_request` 可打印出一个请求体，您可以将其传递给 SDK 中用于创建会话的方法。请参阅[启动会话](https://platform.claude.com/docs/zh-CN/managed-agents/sessions)。

## 捕获在 Terraform 之外所做的更改

按计划运行 `terraform plan` 以捕获 “drift”（配置漂移）。同时按相同的计划运行 `terraform plan -refresh-only`。该命令会显示[有人在另一个工作区中启用的联合规则](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#federation-rules)，但前提是自该更改以来没有运行过 `terraform apply`。

## 开启日志

要记录每个请求和响应，请设置 `TF_LOG_PROVIDER=DEBUG`：

```bash
TF_LOG_PROVIDER=DEBUG terraform apply 2> provider.log
```

在记录的 API 请求和响应中，provider 会对其自身的凭据以及 schema 标记为敏感的每个字段进行脱敏处理。密钥（secret）仍可能出现在其他位置，例如另一个字段或错误消息中，因此在分享日志之前请先检查日志。
