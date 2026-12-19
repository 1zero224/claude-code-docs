---
title: 对 Terraform provider 进行身份验证
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication
description: 在流水线中或终端上为 Terraform provider 提供凭据，并使用多个身份。
---

在设置凭据之前，请查看[各资源的凭据](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource)，了解您的资源所需的范围。对于流水线和其他自动化场景，请使用 [Workload Identity Federation](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)（工作负载身份联合）。当您自己在终端上运行 Terraform 时，请使用 `ant auth login` 配置文件。 除[云平台](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#cloud-platforms)部分中的内容外，本页中的 provider 块和凭据均适用于 Claude API。

## 从流水线运行 Terraform

1. [设置联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#set-up-federation)以创建服务账户、颁发者和规则。 如果要改用 Terraform 创建这三者，请先使用 `ant auth login --profile admin --scope org:admin` 登录。然后在终端上应用一次 [示例：团队的工作区和 CI 身份](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity)。
2. 在作业中，将工作负载的身份令牌保存到文件中。您的[身份提供商](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#identity-providers)对应的指南说明了令牌的来源。
3. 编写一个[联合配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#federation-profile-example)，在其中指定您的规则、服务账户、组织和令牌文件。如果规则涵盖所有工作区或多个工作区，则由配置文件中的 `workspace_id` 设置指定要使用的工作区。将其保存为[配置目录](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#configuration-directory)中的 `configs/<name>.json`。
4. 将 `ANTHROPIC_PROFILE` 设置为 `<name>`。

如果您的作业或 shell 导出了 `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN`，请从作业或 shell 中移除该变量。除非 provider 块设置了 `profile`，否则已设置的变量会优先于配置文件，并且 provider 不会打印任何警告。

请使用配置文件而不是[联合环境变量](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#environment-variables)，否则 `terraform apply` 会在 GitHub Actions 上失败。`terraform apply` 会连接两次，一次用于计划，一次用于应用。默认情况下，API 只接受一次 GitHub Actions 身份令牌（请参阅 [JWT 验证](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#jwt-verification)），因此第二次连接需要配置文件所保存的访问令牌。

## 在终端上运行 Terraform

在终端上，运行 [`ant auth login`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#interactive-login)。每次登录都会将其配置文件设为活动配置文件，因此 provider 无需设置任何变量即可找到它。在[查找顺序](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order)中排在更前面的变量（例如 `ANTHROPIC_API_KEY`）会优先于登录，因此请取消设置该变量。

如果您既无法使用联合也无法登录，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)了解其他身份验证方式。

## 将 provider 固定到一个凭据

关于 provider 查找凭据的顺序，请参阅[凭据查找顺序](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order)。

要让某个配置始终使用同一个配置文件，请在 provider 块中设置 `profile`。这样该块就会忽略环境中的所有其他凭据。

不要在 provider 块中写入密钥或令牌，因为您在那里写入的任何内容也会出现在计划文件中。

## 组织凭据

在 Claude API 上，[Workload Identity Federation 配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#profile-configuration-file)可以在[权限和约束](https://platform.claude.com/docs/zh-CN/manage-claude/wif-admin-api#permissions-and-constraints)规定的限制范围内管理[组织资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#organization-resources)。 该配置文件的联合规则必须授予 `org:admin` 范围，并且必须以 `organization_role` 为 `admin` 的服务账户为目标。默认值 `developer` 是不够的。请按照[引导工作负载以管理 WIF](https://platform.claude.com/docs/zh-CN/manage-claude/wif-admin-api#bootstrap-a-workload-to-manage-wif) 中的说明，在 Claude Console 中创建 `org:admin` 规则。

在终端上，组织管理员可以使用 `ant auth login --profile admin --scope org:admin` 登录（请参阅[管理员访问](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#admin-access)）。这会使 `admin` 成为活动配置文件。要切换回来，请运行 `ant profile activate default`。

不要在共享运行器上保留长期有效的组织管理员凭据。同一配置中的 provisioner、外部数据源和其他 provider 都可以从环境中读取凭据。

### 示例：团队的工作区和 CI 身份

此示例基于 provider 仓库中的 [`organization/federated-ci`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/organization/federated-ci)。它为一个团队进行设置：一个工作区、一个在该工作区中具有开发者角色的服务账户、一个联合颁发者，以及一条联合规则。该颁发者和规则使团队的 GitHub Actions 工作流能够以该服务账户的身份运行，而无需存储任何凭据。

声明并设置变量 `github_repository_id` 和 `github_repository_owner_id`，它们是字符串，分别保存团队 GitHub 仓库及其所有者的数字 ID。要查找这两个 ID，请运行 `gh api repos/example-org/research-agents --jq '.id, .owner.id'`，并将 `example-org/research-agents` 替换为您仓库的完整名称。该命令会先打印仓库的 ID，然后打印其所有者的 ID。

该示例的资源块使用默认 provider 块，因此在应用之前请使用 `ant auth login --profile admin --scope org:admin` 登录。只有当您的配置还在已存在的工作区中管理[Managed Agents 资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources)时，您才需要[同时管理组织和工作区资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#manage-organization-and-workspace-resources-together)中的别名块。 对于 Terraform 创建的工作区，请参阅[使用 Terraform 创建的工作区](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#use-a-workspace-that-terraform-creates)。

如果您的组织已经有用于 GitHub Actions 的颁发者，请不要新建。请按照[导入现有资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/operations#import-existing-resources)中的说明将其纳入 Terraform 管理，并将 `name` 设置为它现有的名称。如果该颁发者支持一条具有 `org:admin` 范围的规则，请在 Claude Console 中对该颁发者进行之后的任何更改。

将以下资源块添加到[添加 provider 块](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform#add-the-provider-block)中的配置：

```hcl
resource "anthropic_workspace" "research" {
  name = "research"
}

resource "anthropic_service_account" "ci" {
  name        = "research-ci"
  description = "Deploys the research team's agents from CI."

  # 重命名会替换该账户，而当本示例后面的联合规则仍以旧账户为目标时，
  # API 不会归档旧账户。
  lifecycle {
    create_before_destroy = true
  }
}

resource "anthropic_workspace_service_account" "ci" {
  workspace_id       = anthropic_workspace.research.id
  service_account_id = anthropic_service_account.ci.id
  workspace_role     = "workspace_developer"
}

# GitHub 的 OIDC 颁发者。其签名密钥来自 OIDC 发现。
resource "anthropic_federation_issuer" "github" {
  name       = "github-actions"
  issuer_url = "https://token.actions.githubusercontent.com"
}

# 当推送到仓库 main 分支触发工作流运行时，此规则生效。
# 该运行会将其 OIDC 令牌交换为一个短期访问令牌，
# 该令牌在工作区中充当服务账户。此规则匹配的是
# 声明而非令牌的主题，因为 GitHub Actions 会以
# 多种格式写入主题。
resource "anthropic_federation_rule" "deploy" {
  name      = "research-deploy"
  issuer_id = anthropic_federation_issuer.github.id
  match = {
    claims = {
      repository_id       = var.github_repository_id
      repository_owner_id = var.github_repository_owner_id
      ref                 = "refs/heads/main"
      event_name          = "push"
    }
  }
  oauth_scope = "workspace:developer"
  target = {
    service_account = { service_account_id = anthropic_service_account.ci.id }
  }
  workspace_id = anthropic_workspace.research.id
}

# 工作流使用此规则进行身份验证。
output "federation_rule_id" {
  value = anthropic_federation_rule.deploy.id
}
```

服务账户只是一个身份。它能执行的操作取决于其工作区成员资格以及以它为目标的联合规则。令牌只能获得规则的 `oauth_scope` 和服务账户的 `organization_role` 都允许的权限。`organization_role` 是一个可选参数，用于设置该账户在组织中的角色。本示例未设置它，因此该账户获得默认值 `developer`。有关详细信息，请参阅[权限边界](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#permission-boundaries)。

要从团队的工作流运行 Terraform，请按照[从流水线运行 Terraform](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#run-terraform-from-a-pipeline) 中的步骤操作。该规则的范围是 `workspace:developer`，因此该工作流可以管理工作区内的资源，但不能管理组织资源，例如本示例中的那些资源。

### 同时管理组织和工作区资源

只为每个 provider 块提供其所需的访问权限。[各资源的凭据](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credentials-for-each-resource)说明了每个资源接受哪种凭据。要在一个配置中同时管理组织资源和[Managed Agents 资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources)，请使用两个 provider 块：

* [添加 provider 块](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform#add-the-provider-block)中的默认 provider 块没有别名。每个没有 `provider` 行的资源都使用此块。在终端上，此块使用活动配置文件，因此请将其设为工作区登录。运行 `ant profile activate default`。如果您没有名为 `default` 的配置文件，请改为运行 `ant auth login --profile default`。
* 第二个块具有别名，其 `profile` 参数指定组织级别的配置文件。此块不能设置 `workspace_id`。每个组织资源或数据源都在其 `provider` 行中指定此块。

此示例展示了第二个块，以及一个使用它的资源：

```hcl
# 由 `ant auth login --profile admin --scope org:admin` 创建的配置文件。
provider "anthropic" {
  alias           = "admin"
  organization_id = var.organization_id
  profile         = "admin"
}

resource "anthropic_workspace" "research" {
  provider = anthropic.admin
  name     = "research"
}
```

默认块的 Managed Agents 资源位于其凭据所操作的工作区中，该工作区必须在您进行计划之前就已存在。对于 Terraform 创建的工作区，请参阅[使用 Terraform 创建的工作区](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#use-a-workspace-that-terraform-creates)。

## 使用 Terraform 创建的工作区

要在 Terraform 创建的工作区中管理 [Managed Agents 资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#managed-agents-resources)，请使用两个配置。一次 `terraform apply` 无法既创建工作区又管理这些资源，因为 provider 会在计划之前进行身份验证，而凭据决定了工作区。第一个配置创建工作区及其联合规则，就像[示例：团队的工作区和 CI 身份](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/authentication#example-a-teams-workspace-and-ci-identity)那样。第二个配置使用该工作区的凭据运行。

在第二个配置的 provider 块中设置 `workspace_id`，这样如果凭据在其他工作区中操作，provider 就会停止。对于范围限定为组织的个人密钥或服务账户密钥，由 `workspace_id` 而不是凭据决定工作区。

## 多个身份

要在单个配置中以多个身份工作，请为每个额外身份提供其自己的别名 provider 块。然后，资源通过 `provider` 选择块，模块通过 `providers` 选择块：

```hcl
# 身份 1：由环境提供的任何凭据，例如 ANTHROPIC_PROFILE 中的联合
# 配置文件，或当前活动的 `ant auth login` 配置文件。
provider "anthropic" {
  organization_id = var.organization_id
}

# 身份 2：仅使用 `ant auth login --profile research` 配置文件，
# 不使用其他任何凭据，且位于不同的组织中。
provider "anthropic" {
  alias           = "research"
  organization_id = var.research_organization_id
  profile         = "research"
}

module "research" {
  source    = "./modules/research"
  providers = { anthropic = anthropic.research }
}
```

provider 仓库中的 [`managed-agents/multiple-identities`](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/managed-agents/multiple-identities) 示例展示了完整的模式，包括一个被使用两次的模块。

执行 `ant auth login --profile research` 之后，第一个块也会使用 research 配置文件，除非在[查找顺序](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order)中有环境变量排在更前面。该配置文件属于另一个组织，因此 provider 会在任何计划或应用之前报错停止。要切换回来，请运行 `ant profile activate default`。

## 将联合规则固定到其工作负载

* 基于能够识别工作负载的 `claims` 进行匹配，例如仓库、其所有者、分支或环境，以及启动运行的事件。优先使用保存 ID 而不是名称的声明，因为在重命名或删除之后，其他人可能会重用某个名称。
* 有些颁发者服务于许多客户，例如托管 CI 服务的颁发者。在这种情况下，每条规则都必须指定您在该平台上自己的组织、项目或仓库。否则，该规则将接受来自该颁发者所有客户的令牌。
* API 会在某些共享颁发者（例如 GitHub Actions 和 GitLab.com）上拒绝此类规则。对于其他颁发者，请不要依赖该检查。在 GitHub Actions 上，请使用 `repository_id` 声明来识别您的仓库。
* 如果您的颁发者始终以相同格式写入主题，请使用 `subject_prefix`。该前缀应指定您的组织或项目，以及分支或环境。如果末尾没有 `*`，则 `subject_prefix` 必须与整个主题完全相等。
* 仅当您的工作负载使用自定义受众签发令牌时，才设置 `audience`。
* 优先使用 `workspace_id` 而不是 `applies_to_all_workspaces`，除非该规则必须适用于组织中的每个工作区。
* 让颁发者通过 OIDC 发现查找其签名密钥。避免在颁发者的 `jwks` 属性中设置内联密钥。内联密钥只有在您更改配置时才会轮换。

关于每个匹配字段的工作方式，请参阅[规则匹配语义](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#rule-matching-semantics)。

通过 API，规则的 `oauth_scope` 只能是 `workspace:developer` 或 `workspace:inference`。具有其他任何范围（例如 `org:admin`）的规则请在 Claude Console 中管理。请参阅[权限和约束](https://platform.claude.com/docs/zh-CN/manage-claude/wif-admin-api#permissions-and-constraints)。

通过引用来设置规则的 `issuer_id` 和 `target.service_account.service_account_id`，例如 `issuer_id = anthropic_federation_issuer.github.id`，而不是使用字面字符串。这样，Terraform 会先销毁规则，再销毁颁发者或服务账户。当有未归档的规则引用某个颁发者或服务账户时，API 无法归档该颁发者或服务账户。

## 云平台

要在云平台上管理资源，请在 provider 块中设置 `platform`。[Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) 列出了所有参数。关于每个平台的资源，请参阅[各云平台上的资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/terraform/behavior#resources-on-each-cloud-platform)。

### Claude Platform on AWS

在 AWS Console 中创建您的第一个工作区。要查找其 ID，请参阅[获取您的工作区 ID](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#obtain-your-workspace-id)。将 `aws_region` 设置为[工作区的 AWS 区域](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#workspace-scoping)。

以下所有参数都是必需的：

```hcl
provider "anthropic" {
  platform       = "aws"
  aws_region     = "us-west-2"
  aws_account_id = "123456789012"
  workspace_id   = "wrkspc_01AbCdEf23GhIj"
}
```

provider 使用来自[默认 AWS 凭据提供程序链](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#sig-v4-authentication)或来自 `aws_profile` 中配置文件的 AWS 凭据对请求进行签名。除非这些凭据属于 `aws_account_id` 中的账户，否则它会停止。这些凭据还需要 [IAM 策略](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#iam-policies)中的权限。

`anthropic_workspace` 会在块的 `aws_region` 中创建工作区。要使用该工作区，请在一个配置中应用该资源。然后将该工作区的 ID 放入第二个配置的 provider 块中。

### Claude Models on Google Cloud (Anthropic managed)

使用默认工作区（Default Workspace），或[创建另一个工作区](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#workspaces)：可以在 Claude Console 中创建，也可以在单独的配置中使用 `anthropic_workspace` 创建。要查找工作区的 ID，请参阅[查找您的工作区 ID](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id)。

以下所有参数都是必需的：

```hcl
provider "anthropic" {
  platform             = "google_cloud"
  google_cloud_project = "my-project-id"
  workspace_id         = "wrkspc_01AbCdEf23GhIj"
}
```

provider 使用 [Application Default Credentials](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication)（应用默认凭据）进行身份验证。其背后的账户需要在项目上拥有 [IAM 角色](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles)。作用于整个组织的资源（例如 `anthropic_external_key` 和 `anthropic_workspace`）需要 `roles/claude.admin`。

### Claude Managed Agents on Amazon Bedrock

要设置您的 AWS 账户，请参阅[适用于 Amazon Bedrock 的 Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/amazon-bedrock#set-up-your-aws-account)。将 `aws_region` 设置为[提供 Claude Managed Agents 的 AWS 区域](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents-regions)之一。

除 `workspace_id` 外，以下所有参数都是必需的：

```hcl
provider "anthropic" {
  platform       = "bedrock"
  aws_region     = "us-east-1"
  aws_account_id = "123456789012"
  workspace_id   = "proj_01AbCdEf23GhIj"
}
```

`workspace_id` 指定 Amazon Bedrock 项目：`default`，或以 `proj_` 开头的 ID。其默认值为 `default`，并且 provider 不会检查该项目是否存在。provider 不会创建 IAM 角色或 Amazon Bedrock 项目。

provider 使用来自默认 AWS 凭据提供程序链或来自 `aws_profile` 中配置文件的 AWS 凭据对请求进行签名。除非这些凭据属于 `aws_account_id` 中的账户，否则它会停止。请取消设置 `AWS_BEARER_TOKEN_BEDROCK`：Claude Managed Agents 不接受 Amazon Bedrock API 密钥，因此如果设置了该变量，provider 会停止。

如果您的 AWS 账户在 `aws_region` 中没有 Claude Managed Agents，则读取或删除资源的运行会以 `Cannot tell whether the resource exists` 停止。如果该项目不存在，也会发生同样的情况。无论哪种情况，该资源都会保留在状态中。请检查 `aws_region` 和 `workspace_id`，然后重新运行该命令。仅当该资源确实已不存在时，才运行 `terraform state rm`。

以下参数在此平台上不可用：

* `organization_id`
* `profile`
* `api_key`
* `auth_token`
* `base_url`
