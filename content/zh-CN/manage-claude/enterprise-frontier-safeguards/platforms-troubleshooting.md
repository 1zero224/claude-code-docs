---
title: 为您的客户排除 Enterprise Frontier Safeguards 故障
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting
description: 解决被拒绝的更改、缺失的控件、未获批准的用户配置文件，以及客户的存储桶或密钥相关错误。
---

当您[向您的客户提供 Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)时，适用以下解决方法。首先，请确保您使用的是最新版本的[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 或 [`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart)。资格列表示例和标记示例需要使用最新版本。

## Anthropic 拒绝对工作区的更改

| Anthropic 拒绝的内容 | 解决方法 |
| ----- | ----- |
| 在 Compliance API 关闭时开启 EFS 或关闭 [Anthropic Human Review](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency#turn-off-anthropic-human-review) | [开启 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。 |
| 在默认工作区上开启 EFS 或关闭 Human Review | 使用默认工作区以外的工作区。 |
| 在 Human Review 仍开启时附加存储桶或密钥 | 使用 Admin API，在一个[同时设置两个存储字段](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-attach-transcripts)的请求中附加存储桶并关闭 Human Review。 |

## 您无法下载资格列表或标记客户

如果您的客户[直接向 Anthropic 申请](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply)，您不会获得该列表，也无需标记客户。请求最新列表版本时返回的 404 错误以及标记时返回的 403 错误均属预期情况，无需解决。

| 您看到的现象 | 解决方法 |
| ----- | ----- |
| 请求最新列表版本时返回 404 错误，或 `data` 列表为空 | 检查凭据是否并非来自您的[内部组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization)，以及您的组织是否已获批准提供 EFS 并已[接受 EFS 条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms)。下载需要同时满足这两个条件。<br />如果错误仍然存在或列表为空，请咨询您的 Anthropic 客户团队。 |
| 标记客户的请求返回 403 错误 | 咨询您的 Anthropic 客户团队。 |
| 您无法使用 API | 向您的 Anthropic 客户团队索取列表及每个新版本。<br />他们会以 CSV 文件的形式发送每个版本，并附带该版本的 ID。 |
| 任一请求返回 400、429 或 503 错误，或下载列表文件时返回 404 错误 | 按照[使用 API 下载列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)或[标记每个符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)操作。 |

## Claude Console 中缺少某个控件

| 缺失的控件 | 解决方法 |
| ----- | ----- |
| **添加用户个人资料** | [使用 API 创建用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#create-a-profile-for-each-end-customer)。 |
| **计划**页面上的**配置** | [检查您对 EFS 的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup)。 |
| **符合 EFS 条件** | 检查您是否拥有组织管理员角色，以及您的组织是否已[接受 EFS 条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms)。<br />如果两者都满足，请咨询您的 Anthropic 客户团队。 |
| **加密密钥** | 检查您是否拥有组织管理员角色，以及是否在**数据保留**页面上选择了**组织**。<br />如果在您获得 [EFS 访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup)一天后该控件仍然缺失，请咨询您的 Anthropic 客户团队或[联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。 |
| **资格列表版本** | Console 无法记录列表匹配结果。<br />对于您在列表中找到的客户，请[使用 API 标记该客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)。 |
| **资格列表版本**下您所匹配的版本 | 首先，将客户与[最新的资格列表](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#check-for-new-versions)进行匹配。 |
| 资格列表的下载选项 | Console 不提供下载。<br />[使用 API 下载列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)。 |
| **将此工作区专用于您的某一位客户** | 请先创建客户的用户配置文件，因为该复选框需要至少存在一个用户配置文件。<br />如果该复选框仍然缺失，请咨询您的 Anthropic 客户团队。 |

## 客户没有状态

如果您的组织未针对计划进行设置，或客户未被标记为符合条件，则该客户的 [EFS 状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field) `programs.efs` (csharp, go: `Programs.Efs`) 为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`)。`null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) 值并不能说明 Anthropic 是否拒绝了该用户配置文件。对于已标记的用户配置文件，拒绝通常显示为 `rejected`。

[直接向 Anthropic 申请](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply)的客户没有标记，因此只有以下步骤中的第一步适用。在 Anthropic 批准该客户之前，其状态可能为空。如果完成该步骤后状态仍为空，请询问客户其申请的进展情况。

如果您预期会有状态，可以通过以下步骤查找原因：

<Steps>
  <Step title="再次读取状态">
    在不使用任何名称以 `user-profiles-` 开头的 beta 的情况下检索该单个用户配置文件，因为其中一些 beta 会省略 `programs` (csharp, go: `Programs`)。
  </Step>

  <Step title="查找标记">
    使用 `platform-efs-attestation-2026-11-05` beta 再次检索，并读取 `policy_attestations` (java, php: `policyAttestations`; csharp, go: `PolicyAttestations`)。如果不使用该 beta，`policy_attestations` (java, php: `policyAttestations`; csharp, go: `PolicyAttestations`) 可能为空，因此响应无法确认标记。在 Console 中创建的标记的类型可能为 `unspecified`，但它仍然有效。
  </Step>

  <Step title="如有需要，标记客户">
    如果客户没有标记，而您确认其符合条件，请按照[创建并标记用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)操作。不要标记[用于您整个应用程序的用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-whole-application)。
  </Step>

  <Step title="咨询您的 Anthropic 客户团队">
    如果已标记客户的 `programs.efs` (csharp, go: `Programs.Efs`) 仍为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`)，请咨询您的 Anthropic 客户团队。
  </Step>
</Steps>

## 客户的某项功能一直为 `inactive`

[客户的批准所涵盖的某项功能](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field)（例如 `storage`）可能一直为 `inactive`。请检查您是否在仅拥有零数据保留（ZDR）条款时标记了该客户。该标记会使 `storage` 保持为 `inactive`，且状态可能一直为 `pending`。

要将该客户迁移到 EFS，请按照以下步骤操作：

1. 完成[设置您的组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up)，包括接受 EFS 条款。
2. 请您的 Anthropic 客户团队确认您可以为 EFS 标记该客户。请等待答复，因为后续步骤会终止该客户的 ZDR。
3. 将该客户的 ZDR 请求迁移到 [30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)或暂停这些请求。
4. [移除标记](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#remove-a-mark)。
5. [再次标记该客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)。
6. [检查其状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)。请等待 Anthropic 批准该用户配置文件后，再将其请求迁移到已开启 EFS 的工作区。

对于任何其他原因，请咨询您的 Anthropic 客户团队。如果您没有客户团队，请联系 [Anthropic 销售团队](https://claude.com/contact-sales)。

## 删除客户的用户配置文件后，存储桶的激活被拒绝

删除该存储桶的注册，然后使用客户当前的用户配置文件和新的存储桶名称[再次注册客户的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#connect-the-bucket)。将**完成设置**中的新文件和命令提供给您的客户。

## 您无法响应 Safety Case 或读取消息

| 您看到的现象 | 解决方法 |
| ----- | ----- |
| 响应 [Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases) 时返回 403 错误 | 如果您的客户从其自己的存储桶审查该 Safety Case，请将响应交由客户处理。 |
| [读取消息](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)时返回 404 错误 | 如果您持有该存储桶，请在其中查找[该消息的对话记录](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript)。<br />如果由您的客户持有该存储桶，则由客户进行审查。 |

在以下两种情况下，重试无法解决 404 错误：

* 访问令牌无法读取承载您客户流量的组织中的消息。
* 任何密钥或访问令牌都无法读取来自当前或曾经关联到用户配置文件的工作区的消息。

## 注册 webhook 端点时返回 403 或 404 错误

查看[组织 webhook 错误](https://platform.claude.com/docs/zh-CN/manage-claude/organization-webhooks#errors)。如果该部分未解释该错误，请咨询您的 Anthropic 客户团队。

## 错误

### `storage_not_approved` 及其他批准错误

在已开启 EFS 的工作区中，Anthropic 可能会以 400 错误拒绝请求。其 `error.details.error_code` 为以下之一：

* `storage_not_approved`
* `human_review_exemption_not_approved`
* `access_transparency_not_approved`

请检查以下原因。其中两个原因涉及 `storage` 和 `human_review_exemption` 功能。

| 原因 | 解决方法 |
| ----- | ----- |
| 没有已获批准的用户配置文件 ID | 检查请求是否携带[已获批准的用户配置文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)。 |
| 您自己的请求 | 不要通过该工作区发送您自己的请求。 |
| 未激活的功能 | 如果几分钟后任一功能仍为 `inactive`，请按照[未激活功能的解决方法](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#feature-stays-inactive)操作。 |
| 持续被拒绝 | 如果两项功能都变为 `active` 几分钟后请求仍持续被拒绝，请咨询您的 Anthropic 客户团队。 |

不要使用此错误来查找未获批准的用户配置文件，因为它们的某些请求可能不会被拒绝。EFS 仍适用于这些请求，并且工作区的存储桶会持有它们的安全数据。

不使用 EFS 的工作区也可能返回 `access_transparency_not_approved`。对于这些请求，请按照[不使用 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)操作。

### `storage_not_ready`

如果在工作区获得存储桶后，Messages API 请求返回此 503 错误，请在一分钟后重试。在发送真实流量之前，请[验证设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup)。

### `grant_required`

当您使用客户的用户配置文件 ID 注册其存储桶时，可能会收到此错误。请联系您的 Anthropic 客户团队。不要在不带用户配置文件 ID 的情况下重试。

### `key_profile_mismatch`

当您附加客户的密钥时，可能会收到此错误。如果外部密钥的 `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) 有误或缺失，并且没有工作区使用该密钥，您可以[删除该外部密钥](https://platform.claude.com/docs/zh-CN/api/organization/external_keys/delete)，然后[再次添加客户的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#add-the-key)。

## 关于为您的客户提供 EFS 的更多信息

<CardGroup cols={2}>
  <Card title="向您的客户提供 EFS" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms">
    工作原理，以及适合您的路径。
  </Card>

  <Card title="设置您的组织" icon="settings" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up">
    条款、存储桶和工作区，只需设置一次。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="工作区和平台规则" icon="sitemap" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    凭据、访问透明度和其他平台。
  </Card>

  <Card title="状态字段和事件" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    状态值、功能和状态变化事件。
  </Card>
</CardGroup>
