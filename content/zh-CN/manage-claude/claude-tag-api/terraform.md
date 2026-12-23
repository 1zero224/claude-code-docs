---
title: 使用 Terraform 管理 Claude Tag
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform
description: 声明和导入 Slack 频道及工作区设置，并停止管理或移除频道。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

Terraform 是一种通过配置文件管理系统的工具。Anthropic 的 Terraform 提供程序中的 `anthropic_beta_claude_tag_*` 资源会替您调用 [Claude Tag API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api)。这样，对 Claude 在 Slack 中行为的更改就会经过与您的基础设施相同的审查流程。

## 何时使用 Terraform 管理 Claude Tag

在以下情况下使用 Terraform 管理 Claude Tag：

* 您的其他配置也保存在 Terraform 中
* 您希望在 Claude 在 Slack 中的设置发生更改之前审查计划

如果您运行自己的流水线，请改用 API [从版本控制同步设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#sync)。

## Terraform 管理 Claude Tag 的工作方式

一个资源声明一个 Slack 频道或工作区的完整设置。Terraform 会[清除您省略的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#what-terraform-clears)，但频道的[回复模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#reply-mode)除外。之后将应用[继承的值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#inheritance)，例如频道中采用工作区的值。

## 开始之前

您需要满足 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)，并具备以下条件：

* **Enterprise Admin API 密钥：**&#x63D0;供程序从 `ANTHROPIC_API_KEY` 环境变量读取密钥。该密钥需要 `read:claude_tag` 作用域，若要应用更改还需要 `write:claude_tag`。
* **已配置的提供程序：**&#x5B89;装 [Terraform 提供程序](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform)。在 provider 块中，将 `organization_id` 设置为您的 Claude Enterprise 组织的 ID。[提供程序配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#provider-configuration)说明了在哪里可以找到该 ID。

## 管理频道

添加频道资源以[在 Claude Tag 中对频道进行初始设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/channel-rules#set-up-and-ownership)并管理其设置。首先，使用 API [查找该频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)：

* **查找未返回该频道：**&#x6DFB;加资源。
* **查找返回了该频道：**&#x8BE5;频道已完成初始设置。请[导入该频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform#import)，或写出您想要保留的每项设置。

<Warning>
  如果频道已完成初始设置，首次 apply 会清除 `settings` 中省略的已存储设置，且您无法恢复它们。清除这些设置可能会开启或关闭 Claude。
</Warning>

将 Slack 自身的 ID 放入 `slack` 中，然后运行 `terraform apply`。此块会在频道中开启 Claude 并存储指令：

```hcl
resource "anthropic_beta_claude_tag_slack_channel" "incidents" {
  slack = {
    workspace_id = "T01ABCD2EFG"
    channel_id   = "C0123456789"
  }

  settings = {
    enabled = true

    instructions = <<-EOT
      Answer in the thread of the alert or report you're asked about.
      Lead with what's broken and who's affected, then the next step.
    EOT
  }
}
```

之后不要将 `slack` 更改为其他频道。在关闭删除保护的情况下，这种[频道替换](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#replace-the-channel)会移除第一个频道，并删除其会话和记忆。此操作无法撤消。

## 管理工作区

添加工作区资源以管理已完成初始设置的 Slack 工作区的设置，例如由组织所有者连接的工作区。写出您想要保留的每项设置，或改为[导入该工作区](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform#import)。

在新连接的工作区中开启 Claude 之前，请检查 [Claude Tag 支出限额](https://claude.com/docs/claude-tag/admins/set-spend-limit)。在有人于 claude.ai 中保存月度限额之前，Claude Tag 本身没有月度限额。

<Warning>
  工作区的首次 apply 会清除 `settings` 中省略的已存储设置，且您无法恢复它们。清除这些设置可能会开启或关闭 Claude。
</Warning>

此示例会在每个未设置自身值的频道中开启 Claude。数据源根据 Slack 自身的 ID 查找工作区的 [`slws_` ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#ids)：

```hcl
data "anthropic_beta_claude_tag_slack_workspace" "main" {
  find_one_by = {
    slack_workspace_id = "T01ABCD2EFG"
  }
}

resource "anthropic_beta_claude_tag_slack_workspace" "main" {
  id = data.anthropic_beta_claude_tag_slack_workspace.main.id

  settings = {
    enabled = true
  }
}
```

销毁工作区资源会保留该工作区及其设置。

## 导入频道或工作区

若要管理已完成初始设置的频道并保留其已存储的设置，请导入它：

1. [查找频道的 `slch_` ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/settings#change-a-channel)，它不是 Slack 自身的 ID。

2. 不要编写资源块，而是添加一个带有 `slch_` ID 的 `import` 块：

   ```hcl
   import {
     to = anthropic_beta_claude_tag_slack_channel.incidents
     id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
   }
   ```

3. 运行 `terraform plan -generate-config-out=channel.tf`。Terraform 会将包含已存储设置的资源块写入 `channel.tf`。

4. 审查生成的设置。

5. 运行 `terraform apply`。之后您可以删除 `import` 块。

以相同方式导入工作区，使用 `anthropic_beta_claude_tag_slack_workspace` 地址以及 [列出 Slack 工作区](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/slack_workspaces/list) 返回的 `slws_` ID。

## 停止管理频道

使用 `removed` 块停止管理频道，同时将其保留在 Claude Tag 中。

<Steps>
  <Step title="保留频道">
    将频道的资源块替换为设置了 `destroy = false` 的 `removed` 块：

    ```hcl
    removed {
      from = anthropic_beta_claude_tag_slack_channel.incidents

      lifecycle {
        destroy = false
      }
    }
    ```
  </Step>

  <Step title="保留所有 Bundle 附加">
    `anthropic_beta_claude_tag_bundle_target` 资源用于附加 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles)，销毁该资源会将其分离。如果频道有此类资源，请将每个资源替换为设置了 `destroy = false` 的 `removed` 块。
  </Step>

  <Step title="应用更改">
    运行 `terraform apply`。
  </Step>
</Steps>

## 移除频道

销毁频道资源以[从 Claude Tag 中移除频道](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel)。

被移除的频道会继承 Claude 是否开启的设置，因此 Claude 可能会重新出现。如果您只想关闭 Claude，请保留该资源并设置 `enabled = false`。

<Warning>
  移除频道无法撤消。它会删除频道的设置、会话、记忆以及[其他 Claude Tag 数据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/remove-a-channel#after-removal)，即使该频道并非由 Terraform 进行初始设置。
</Warning>

该资源具有[删除保护](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#deletion-protection)，因此移除需要两次 apply：

<Steps>
  <Step title="关闭保护和 Claude">
    在资源上（`settings` 之外）设置 `deletion_protection = false`。当 Claude 处于开启状态时（即使是通过继承开启），API 通常会拒绝移除，因此还需在 `settings` 中设置 `enabled = false`。

    如果使用[受限合规配置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#restricted-compliance)，在 Claude 开启时也可以移除，因此不要更改 `enabled`。

    运行 `terraform apply`。
  </Step>

  <Step title="销毁资源">
    请先在 claude.ai 中检查该频道，因为移除操作还会删除 Terraform 不显示的配置，例如频道的插件列表。

    接下来，[导出您必须保留的所有对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-remote-sessions)。这些记录通过频道的 [agent ID](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events#ids) 来标识频道。然后，删除资源块并再次运行 `terraform apply`。
  </Step>
</Steps>

如果 apply 失败，请查看 [API 何时拒绝移除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#removal-conditions)，或在 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting)中查找该错误。

## 注意事项

Terraform 会还原手动编辑。下一次 apply 会撤消大多数[在 Terraform 之外所做的更改](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules#outside-changes)。若要在大多数手动编辑发生之前阻止它们，请使用 [Claude Tag 只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)。

## 参考

<CardGroup cols={2}>
  <Card title="Claude Tag Terraform 规则" icon="code" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/terraform-rules">
    查找资源、数据源，以及 apply 会清除或移除的内容
  </Card>

  <Card title="Claude Tag 设置值与继承" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values">
    查找每项设置的值、限制和继承规则
  </Card>
</CardGroup>
