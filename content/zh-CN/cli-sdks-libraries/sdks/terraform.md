---
title: Terraform provider
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform
description: 安装 Anthropic Terraform provider、登录并应用第一个配置。
---

Anthropic Terraform provider 以代码方式管理 Claude Platform 资源。对这些资源的更改会经过与您其他基础设施相同的审查、计划（plan）和应用（apply）工作流。

<Note>
  Terraform provider 目前处于 beta 阶段。在 beta 期间，资源类型及其参数可能会发生变化。[提交您的锁文件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#pin-the-providers-release)，以便自行选择何时采用这些更改。
</Note>

## 要求

* [Terraform 1.11 或更高版本](https://developer.hashicorp.com/terraform/install)
* [`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)
* 对于 Managed Agents 资源，需要拥有 [Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) 访问权限的组织

## 添加 provider 块

`terraform init` 会从 [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 安装该 provider。

在一个空目录中，创建包含一个 `terraform` 块和一个 provider 块的 `main.tf`：

```hcl
terraform {
  required_providers {
    anthropic = {
      source = "anthropics/anthropic"
    }
  }
}

variable "organization_id" {
  type = string
}

# 将此配置固定到一个组织。每次 plan 都会验证
# 凭据是否属于该组织，否则拒绝继续执行。
provider "anthropic" {
  organization_id = var.organization_id
}
```

`anthropics/anthropic` 是此 provider 唯一的官方源地址。provider 运行时可以访问您的 Anthropic 凭据，从任何其他地址安装的 provider 都可能读取这些凭据。

## 添加一个环境和一个智能体

请将以下块添加到 `main.tf` 中。

此示例基于 provider 仓库中的 [`managed-agents/quickstart`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/managed-agents/quickstart) 示例。它创建一个具有[受限网络](https://platform.claude.com/docs/zh-CN/managed-agents/environments#networking)的环境、一个关闭了网页搜索和网页抓取的智能体，以及会话所需 ID 的输出：

```hcl
# agent 工具的运行位置：一个隔离的云容器。受限
# 网络（允许包管理器）使其只能访问包注册表
# 和代码托管平台。
resource "anthropic_beta_environment" "sandbox" {
  name        = "quickstart"
  description = "Cloud sandbox for the quickstart agent."

  config = {
    cloud = {
      networking = {
        limited = {
          allow_package_managers = true
        }
      }
    }
  }
}

# agent 将模型、系统提示和工具打包在一起。每次更改
# 都会在服务器端发布一个新版本，并导出 `version` 以便
# 固定版本。
resource "anthropic_beta_agent" "assistant" {
  name        = "quickstart-assistant"
  description = "General-purpose assistant with the built-in toolset."

  model = {
    id = "claude-opus-5-6"
  }

  system = "You are a concise, careful assistant."

  # 环境的受限网络同样适用于网页搜索和网页
  # 抓取。若未设置 `allowed_hosts`，它们将不返回任何页面或
  # 搜索结果，因此已将其关闭。
  tools = [
    {
      agent_toolset_20260401 = {
        configs = [
          { web_search = { enabled = false } },
          { web_fetch = { enabled = false } },
        ]
      }
    },
  ]
}

output "agent_id" {
  value = anthropic_beta_agent.assistant.id
}

output "environment_id" {
  value = anthropic_beta_environment.sandbox.id
}
```

## 登录并应用

在终端中，使用 `ant auth login` 登录。此命令会将您的登录保存在一个配置文件（即一组具名的配置）中。provider 会使用该配置文件。如果您的 shell 导出了 `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN`，请使用 `unset` 从 shell 中移除该变量。任一变量都会覆盖登录，如[查找顺序](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order)所示。

您可以在 Claude Console 的[组织设置](https://platform.claude.com/settings/organization)页面上，或在 `ant auth status` 的输出中找到您的组织 ID。

```bash
ant auth login
export TF_VAR_organization_id="00000000-0000-0000-0000-000000000000"

terraform init
terraform plan
terraform apply
```

## 检查是否没有更改

应用之后，再运行一次 `terraform plan`。它应当报告 `No changes`。如果它提出了您未做的更改，请[将其作为 bug 报告](https://github.com/anthropics/terraform-provider-anthropic/issues)。

## 清理

[删除保护](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection)默认处于开启状态，因此在您将其关闭之前，`terraform destroy` 会因错误而停止。要移除您创建的内容：

1. 在两个资源块中都添加 `deletion_protection = false`，然后运行 `terraform apply`。
2. 运行 `terraform destroy`。这会删除该环境并[归档该智能体](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources)。

## 其他资源

* [对 Terraform provider 进行身份验证](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication)：流水线、终端和多个身份
* [示例：团队的工作区和 CI 身份](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity)：组织资源，以及它们所需的登录
* [组织资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#organization-resources)：每个资源，以及销毁对其产生的结果
* [Managed Agents 资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources)：每个资源，以及在 Terraform 中展示它的 Managed Agents 页面
* [运维 Terraform provider](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations)：首次应用之后的任务，例如导入、安全存储状态和日志
* [Terraform provider 的行为方式](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior)：凭据、销毁的作用以及状态中包含的内容
* [GitHub 仓库](https://github.com/anthropics/terraform-provider-anthropic)
* [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs)
