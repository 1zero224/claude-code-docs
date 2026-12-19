---
title: 提供 Enterprise Frontier Safeguards 的工作区和平台规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules
description: 在提供 Enterprise Frontier Safeguards 时，查阅有关凭据、工作区选择、访问透明度、现有工作区和其他平台的规则。
---

本页面列出了向您的客户提供 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)时的凭据、工作区和平台规则。

## 用于接入调用的凭据

接入调用是用于[为客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)的用户配置文件和资格列表调用。这些调用可以使用承载您客户流量的组织中任意工作区的凭据。

请使用以下凭据之一：

* **在您自己的计算机上：** [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)
* **用于工作负载：** 具有 `workspace:developer` 范围的 [Workload Identity Federation](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#set-up-federation)（工作负载身份联合）令牌

## 请求所使用的工作区

Messages API 请求会经过其凭据所作用的工作区。经过错误工作区的请求可能会在没有 EFS 的情况下成功。请根据凭据类型选择该工作区：

* **CLI 登录：** [在该工作区的 CLI 配置文件下登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#switch-between-workspaces)，使用 `ant profile activate <profile>` 激活该配置文件，并使用 `ant auth status` 进行确认。
* **联合令牌：** 如果您的联合规则涵盖多个工作区，请在[联合令牌交换](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)中设置 `workspace_id`。
* **适用于多个工作区的凭据：** 使用 `anthropic-workspace-id` 标头选择工作区。
* **适用于单个工作区的开发者 API 密钥：** 由[该密钥的范围](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#scope)决定工作区。

## 访问透明度何时以及在何处开启

访问透明度是 Compliance API 中关于 Anthropic 人员访问您数据的记录，涵盖[访问透明度涵盖的所有内容](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency#what-access-transparency-covers)。如有不同，本部分中的规则将取代[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency)页面上的规则以及 EFS 指南中[检查访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#check-access-transparency)部分的规则。

这些规则适用于 Claude Platform、Claude Platform on AWS 和 Claude Models on Google Cloud (Anthropic managed)。在 [Anthropic 完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup)后，在承载您客户流量的组织中，访问透明度会一次针对一个工作区永久开启：

| 主题 | 规则 |
| ----- | ----- |
| 开启它的操作 | 为新的或现有的工作区开启 EFS 或关闭 [Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review)。注册存储桶不会开启任何内容。 |
| 开启的位置 | 仅限该工作区。除非访问透明度已对您的整个组织开启，否则您的其他工作区不会获得记录。 |
| 开始记录的时间 | 开启后最多 2 小时内，新工作区也是如此。这段时间内的访问可能没有记录。 |
| 新工作区 | 您在开启 EFS 的情况下创建的工作区，在其第一个请求之前就已开启访问透明度，但记录仍可能在最多 2 小时后才开始。 |
| 已承载流量的工作区 | 在访问透明度开启后不久发送的请求，在其保留期间可能始终不受访问透明度涵盖。将该流量迁移到新工作区可以避免这种持久的缺口。 |

## 现有工作区和 Legacy ZDR

如果该工作区关联到某一位客户，请遵循[已关联的工作区的规则](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#existing-linked-workspace)。如果该工作区使用[旧版零数据保留（Legacy ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)，则您无法为其开启 EFS，因此请[创建新工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket)。

否则，以下步骤会在除默认工作区以外的任何现有工作区中开启 EFS：

<Steps>
  <Step title="检查会发生哪些变化">
    阅读[开启 EFS 会带来哪些变化](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket)。如果该工作区承载流量，还请阅读[访问透明度何时开启](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on)。
  </Step>

  <Step title="让用户配置文件获得批准">
    如果该工作区承载流量，请让其客户的用户配置文件获得批准，并[发送其 ID](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer)。将任何其他流量迁出。EFS 开启后，Anthropic 可能会拒绝不带已获批准 ID 的请求。
  </Step>

  <Step title="开启 EFS">
    在 Claude Console 中该工作区的 **数据保留** 页面上，选择 **Enterprise Frontier Safeguards**，为[两个存储设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#the-two-storage-settings)选择您的存储桶，并选择您的密钥（如果您使用密钥）。然后保存。如果该页面询问有关您的终端用户的问题，请按照[创建工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up?method=console#console-workspace)中的方式回答。

    使用 Admin API 时，请在一个[附加存储桶并关闭 Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach) 的请求中开启 EFS。在该请求中，[在两个存储字段中指定同一个存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach-transcripts)，即 `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`) 和 `transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`)。
  </Step>
</Steps>

## 包含 PHI 的流量

要[让受保护的健康信息（PHI）远离 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#phi)，请为您客户的流量使用两个组织：

* **当前组织：** 继续承载包含 PHI 的流量，不获得 EFS。
* **第二个组织：** 承载不包含 PHI 的流量。它被设置为 **Customer use**，并与您的内部组织分开。

如果 Verification Portal 提供了客户用途的组织选项，请在那里创建或关联第二个组织。否则，请咨询您的 Anthropic 客户团队。接受条款后，在第二个组织中设置 EFS 并为客户完成接入。

## 其他平台上的设置

在 Claude Models on Google Cloud (Anthropic managed) 和 Claude Platform on AWS 上，[获批准的公司](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#become-a-platform-provider)无需申请 EFS 访问权限。以下步骤用于开始设置：

<Steps>
  <Step title="接受条款">
    以管理员身份前往 Console 的[计划](https://platform.claude.com/settings/programs)页面，然后点击 **打开验证门户**。接着，按照[在 Claude Models on Google Cloud (Anthropic managed) 上接受条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-claude-models-on-google-cloud-anthropic-managed#accept-the-terms)或[在 Claude Platform on AWS 上接受条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-claude-platform-on-aws#accept-the-terms)进行操作。
  </Step>

  <Step title="等待您的 Anthropic 客户团队">
    联系您的 Anthropic 客户团队，了解后续设置步骤。在该团队确认 [Anthropic 完成设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup)之前，请勿开始这些步骤。
  </Step>
</Steps>

在这些平台上还有四点不同：

* 要在[内部组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization)中为您自己团队的工作使用 EFS，请联系您的 Anthropic 客户团队，而不是使用门户。
* 要[为您的整个应用程序使用一个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application)，请在创建任何用户配置文件之前咨询您的客户团队。
* 要设置客户[自己的存储桶和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket)，请在客户创建任何内容之前向您的 Anthropic 客户团队询问相关步骤。
* 要获取[资格列表](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility)，请使用 API 从已获批准提供 EFS 并已接受 EFS 条款的 Claude Platform 组织中下载。您的 Anthropic 客户团队也可以发送该文件。

## 关于为您的客户提供 EFS 的更多信息

<CardGroup cols={3}>
  <Card title="向您的客户提供 EFS" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms">
    工作原理，以及适合您的路径。
  </Card>

  <Card title="设置您的组织" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    条款、存储桶和工作区，只需设置一次。
  </Card>

  <Card title="故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting">
    被拒绝的更改、缺失的控件和错误代码。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="状态字段和事件" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    状态值、功能和状态变化事件。
  </Card>

  <Card title="存储桶查找和设置文件" icon="file" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    查找存储桶、复用已关联的工作区并审查文件。
  </Card>
</CardGroup>
