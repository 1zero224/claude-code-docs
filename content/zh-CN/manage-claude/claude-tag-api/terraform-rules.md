---
title: Claude Tag Terraform 规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules
description: Terraform 中的 Claude Tag 资源和数据源，以及关于一次 apply 会清除、保留和移除哪些内容的规则。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

当您[使用 Terraform 管理 Claude Tag](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform) 时，这些规则适用。提供程序会为您发送 beta 标头。Claude Tag API 的[设置值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values)、[速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#rate-limits)和[错误代码](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#errors)同样适用。

## 提供程序配置

provider 块在 `organization_id` 中接收您的 Claude Enterprise 组织的 ID。当该组织在 claude.ai 中处于活动状态时，[Account settings](https://claude.ai/settings/account) 页面（**Settings > Account**）会将其显示为 **Organization ID**。

提供程序需要该组织的 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。如果密钥属于其他组织，[组织锁定](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#organization-pin)会让提供程序停止运行。

Claude Console 组织与 Claude Enterprise 组织是相互独立的。要同时管理两者，请使用提供程序的[多个身份](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#multiple-identities)，并为每个组织各配置一个 provider 块。

## 资源

[Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 列出了每个资源的参数和属性。对于在 API 中为对象的设置（例如 `guest_policy`），请查阅该文档。它们在 Terraform 中采用不同的形式。

提供程序包含以下资源：

* **`anthropic_beta_claude_tag_slack_channel`：** 频道的初始设置、设置和移除
* **`anthropic_beta_claude_tag_slack_workspace`：** Slack 工作区的设置
* **`anthropic_beta_claude_tag_bundle_target`：** [Bundle 目标](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#how)，用于将 Bundle 附加到频道或工作区

频道资源在 `slack` 中接收 Slack 自身的工作区 ID 和频道 ID。工作区资源在 `id` 中接收 `slws_` [Claude Tag ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#ids)。

没有任何资源可以创建 Bundle 或连接工作区。这两项操作都可以在 claude.ai 中完成。

`anthropic_workspace` 资源与此无关。它管理的是 Claude Platform 工作区。

## 数据源

提供程序包含以下数据源：

* **`anthropic_beta_claude_tag_slack_channel`：** 单个频道
* **`anthropic_beta_claude_tag_slack_channels`：** 工作区中已完成初始设置的频道
* **`anthropic_beta_claude_tag_slack_workspace`：** 单个工作区
* **`anthropic_beta_claude_tag_slack_workspaces`：** 您已完成初始设置的工作区
* **`anthropic_beta_claude_tag_bundle`：** 单个 Bundle
* **`anthropic_beta_claude_tag_bundles`：** 您组织的 Bundle
* **`anthropic_beta_claude_tag_bundle_target`：** 单个 Bundle 目标
* **`anthropic_beta_claude_tag_bundle_targets`：** 某个 Bundle 的目标

用于单个频道或工作区的数据源的参数包括：

* **`find_one_by`：** 根据 Slack 自身的 ID 查找 `slch_` 或 `slws_` ID，如[管理工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform#manage-a-workspace)中所示。
* **`include_inherited = true`：** 读取继承后实际生效的设置，而不是存储的设置。

## Terraform 会清除的内容

频道和工作区资源要求提供 `settings`。直接的 API 请求会保持省略的设置不变，但 Terraform 会清除以下五项设置中您未填写的每一项：

* `enabled`
* `instructions`
* `model`
* `environment_id`
* `guest_policy`

随后，频道或工作区将[继承该设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#inheritance)。您无法恢复之前存储的值。应用 `settings = {}` 会清除全部五项。

清除值为 `restrict` 的 `guest_policy` 可能会使 Claude 在 Slack 访客位于频道中时进行回复。

频道的[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)（`reply_mode`）在您未填写时会保留其值。

### 首次 apply

工作区资源的首次 apply 始终会清除您未填写的设置。如果频道[已经完成初始设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership)，频道资源的首次 apply 也会如此。

plan 会警告该 apply 将清除设置，但不会列出存储的值。要查看并保留这些值，请先[导入频道或工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform#import)。

### 如果您未填写 `enabled`

当没有任何[设置层级](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#inheritance)设置 `enabled` 时，Claude 处于开启状态。未填写该项的效果取决于存储的值：

* **存储值为 `false`：** 清除它会开启 Claude，除非继承的值为 `false`。要保持 Claude 关闭，请设置 `enabled = false`。
* **存储值为 `true`：** 如果继承的值为 `false`，清除它会关闭 Claude。

## 在 Terraform 之外所做的更改

下一次 apply 会还原在 claude.ai 或 Slack 中对[Terraform 会清除的五项设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#what-terraform-clears)所做的更改。它会恢复您声明的设置，并清除您未填写的设置。您可以阻止此类更改，也可以保留它们：

* **阻止大多数更改：** 请组织所有者开启 [Claude Tag 只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)，该模式不会阻止提供程序。
* **保留对某项设置的更改：** 将其添加到资源 `lifecycle` 块中的 `ignore_changes`，例如 `ignore_changes = [settings.instructions]`。

`ignore_changes` 对[首次 apply](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#first-apply) 没有影响，首次 apply 仍会清除您未填写的设置。

## 受限的运行器池

如果频道或工作区存储了[受限的运行器池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#restricted-pools)，请将 `environment_id` 设置为该池的 `ccpool_` ID。频道或工作区数据源会在 `settings.environment_id` 中返回该 ID。

会更改或清除该 ID 的 apply 将以 [`runner_pool_restricted`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#runner-pool-restricted) 失败，并且不会存储该资源的任何更改。这包括首次 apply 以及应用 `settings = {}`。

在组织所有者将频道或工作区迁移到受限池之后，每次 apply 都会失败，直到 `environment_id` 指定了该池。

## 受限的合规配置

[受限的合规配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#compliance-configuration-restricted)（例如零数据保留）会限制 apply 可以执行的操作：

* **对频道进行初始设置、附加 Bundle 或更改设置：** API 会拒绝该请求。
* **移除频道：** 即使 Claude 处于开启状态，API 也会移除该频道。不要先更改 `enabled`。

## 销毁资源会产生什么影响

| 资源 | 结果 |
| ----- | ----- |
| 频道 | [从 Claude Tag 中移除该频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel)，包括其会话和记忆，且无法撤销 |
| 工作区 | 停止管理该工作区，工作区会保留其设置 |
| Bundle 目标 | 分离该 Bundle |

要清除工作区的设置，请在销毁资源之前应用 `settings = {}`。该 apply [可能会在整个工作区中开启或关闭 Claude](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#cleared-enabled)，并且在[受限池](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#restricted-pools)上会失败。

要保留频道或 Bundle 目标，请使用 `removed` 块，如[停止管理频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform#stop-managing)中所示。您也可以在删除资源块之前运行 `terraform state rm`。

### 删除保护

以下操作会销毁频道资源：

* 运行 `terraform destroy`
* 删除资源块
* 更改 `slack` 参数

当频道资源的 `deletion_protection` 参数为 `true` 时，上述每项操作的 plan 都会失败。保护遵循以下规则：

* 一次 apply 无法同时关闭保护并移除频道。提供程序从 state 中读取该参数，而不是从您的配置中读取。
* 它默认处于开启状态，包括对于导入的频道。
* 它不会阻止 `removed` 块或 `terraform state rm`。

提供程序的[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)规则说明了它还涵盖哪些内容。

### 当 API 拒绝移除时

解决方法取决于原因：

* **Claude 在该频道中处于开启状态：** 错误代码为 [`slack_channel_enabled`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#slack-channel-enabled)。请先应用 `enabled = false`。要检查 Claude 是否处于开启状态，请使用 `include_inherited = true` 从频道的数据源读取 `settings.enabled`。
* **该频道具有[阻止 API 移除它的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#cannot-remove)：** 错误为不带代码的 `400`，关闭 Claude 也无济于事。请[停止管理该频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform#stop-managing)，并请组织所有者在 claude.ai 中将其移除。

### 频道替换

更改 `slack` 参数会替换资源，这会影响两个频道：

* **旧频道：** 该 apply 会[从 Claude Tag 中移除该频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel)，且无法撤销。在 apply 之前，请在 claude.ai 中检查该频道是否有 Terraform 不显示的配置，例如其插件列表。新频道不会获得该配置，也不会获得旧频道的会话或记忆，因此还请[导出您必须保留的所有对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)。这些记录通过频道的 [agent ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#ids) 来标识频道。
* **新频道：** 如果它已经完成初始设置，该 apply 会像任何[首次 apply](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#first-apply) 一样清除设置。

一次替换需要三次 apply。如果第一次 apply 设置了 `enabled = false`，则在第二次和第三次 apply 之间，Claude 在新频道中处于关闭状态。请进行以下更改：

| Apply | 对资源块的更改 |
| ----- | ----- |
| 第一次 | `deletion_protection = false`，如果 Claude 在旧频道中处于开启状态，还需加上 `enabled = false` |
| 第二次 | 在 `slack` 中填写新频道的 ID |
| 第三次 | `deletion_protection = true` 以及新频道所需的 `enabled` 值 |
