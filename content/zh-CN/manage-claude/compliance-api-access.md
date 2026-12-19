---
title: 设置 Compliance API
url: https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access
description: 为您的组织启用 Compliance API，然后创建 Compliance Access Key（具有限定范围的权限）或 Admin API 密钥，并了解应使用哪一种。
---

<Note>
  Claude Enterprise 组织和符合条件的独立 Claude Console 组织可以自助访问 Compliance API。本页介绍如何为您的组织启用 Compliance API 并创建 API 密钥。
</Note>

<Check>
  **所需角色：** 组织管理员（Claude Console），或主要所有者或组织所有者（claude.ai），或父组织所有者（admin.claude.com）。
</Check>

Compliance API 使用两种密钥类型，您创建哪一种取决于您的组织使用哪种 Claude 产品。主要所有者和组织所有者在 claude.ai 中创建 “Compliance Access Key”（合规访问密钥）；这些密钥可解锁完整的 Compliance API，但 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) 的部分功能除外。新密钥仅覆盖一个组织，除非它是在 admin.claude.com 创建的。组织管理员在 Claude Console 中创建 “Admin API key”（Admin API 密钥）；这些密钥仅解锁 [Activity Feed](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)（活动源）。例外是 Safety Cases API：在该 API 对您的组织可用期间创建的 Admin API 密钥也可以访问该 API。通过该 API，该密钥可以读取被标记的消息并响应 Safety Cases。

## 您需要哪种密钥？

| 密钥类型 | 创建位置 | 用途 | 是否适用于 Compliance API？ |
| ----- | ----- | ----- | ----- |
| **Compliance Access Key** (`sk-ant-api01-...`) | claude.ai 中的 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**） | 活动源、聊天、文件、项目、会话（在 Cowork 和 Claude Code 等应用中）、用户、组织元数据和组织设置 | 是（所有端点，Safety Cases API 的部分功能除外） |
| **Admin API 密钥** (`sk-ant-admin01-...`) | Claude Console 中的[管理员密钥](https://platform.claude.com/keys/admin-keys)页面 | [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) 和 Compliance API 活动源 | 活动源以及 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)（适用于在该 API 可用期间创建的密钥） |
| **Analytics API 密钥** | claude.ai 中的 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**） | Claude Enterprise Analytics API（请参阅[分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api)） | 否 |
| **Claude API 密钥** (`sk-ant-api03-...`) | Claude Console 中的 [API 密钥](https://platform.claude.com/keys/api-keys)页面 | 通过 [Claude API](https://platform.claude.com/docs/zh-CN/api/overview) 调用 Claude 模型 | 否 |

一个 Claude Enterprise 租户有一个**父组织**（parent organization），它为其下的每个工作负载组织集中管理身份、SSO 和 SCIM。这些工作负载组织是父组织的**关联组织**（linked organizations）。

<Warning>
  **Claude Enterprise 父组织不会出现在 Claude Console（`platform.claude.com`）中。** 父组织不承载任何工作负载，没有 Claude API 密钥，也没有 Admin API 密钥。请在 claude.ai 的**组织设置**中创建 Compliance Access Key，而不是在 Claude Console 中。
</Warning>

## 设置 Compliance API

设置从启用 Compliance API 开始。接下来的步骤取决于您的组织：

* **Claude Enterprise 组织：** 在 claude.ai 中创建 Compliance Access Key。以下步骤从头到尾介绍了此路径。
* **使用 Claude API 的独立 Claude Console 组织：** 完成第一步后，[创建新的 Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#create-an-admin-api-key)。Admin API 密钥能访问[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)。
* **Claude Models on Google Cloud (Anthropic managed) 和 Claude Platform on AWS 组织：** 仅完成第一步。您不会创建任何一种密钥。
* **已接受 Enterprise Frontier Safeguards 和 Enterprise Data Controls 条款的关联 Claude Console 组织：** 跳过这些步骤。请参阅[具有 Enterprise Frontier Safeguards 的关联 Claude Console 组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#linked-organizations-with-efs)。

接受 Enterprise Frontier Safeguards (EFS) 和 Enterprise Data Controls 条款会为您的组织开启 Compliance API。

<Warning>
  具有 `read:compliance_user_data` 的 Compliance Access Key 可以读取该密钥覆盖的每个组织中的每个聊天、 文件、项目和会话记录，包括主要所有者未曾看过的内容。具有 `delete:compliance_user_data` 的密钥可以永久删除聊天、文件、 项目和代码工件。请像对待生产数据库凭据一样对待 Compliance Access Key： 将它们存储在密钥管理器中，切勿存储在源代码控制或 SIEM 转发器配置中。请以同样的方式对待 Admin API 密钥：在 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) 对您的组织可用期间创建的 Admin API 密钥可以读取被标记消息的提示和响应。
</Warning>

<Steps>
  <Step title="启用 Compliance API">
    启用 Compliance API 会开始活动记录；对于 Claude Enterprise 组织，还会开始[本地会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)（用户机器上的会话）的转录内容捕获。在何处启用它取决于您的组织的设置方式：

    * **Claude Enterprise 组织：**&#x4E3B;要所有者在 claude.ai 中的 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**）上启用 Compliance API。如果您的父组织已加入 [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management)，则改为由父组织所有者在 [admin.claude.com 的 API 密钥页面](https://admin.claude.com/api-keys)上启用它。启用操作在父组织级别进行，并会级联应用到每个关联的组织，包括 claude.ai 和 Claude Console 组织。
    * **独立 Claude Console 组织：** 组织管理员在 Claude Console 的[合规](https://platform.claude.com/data-controls/compliance)页面（`platform.claude.com/data-controls/compliance`）上打开 **Compliance API** 开关。更改会立即生效。
    * **关联到父组织的 Claude Console 组织（不含 EFS）：** 在 Claude Console 中无需打开任何设置。请让管理您父组织的人员启用 Compliance API，或联系您的客户团队。
    * **Claude Platform on AWS 组织：** 使用管理员角色，[打开 Claude Console](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#using-the-claude-console)。然后，在[合规](https://platform.claude.com/data-controls/compliance)页面上打开 **Compliance API** 开关。您也可以使用 AWS 凭据调用[更新合规设置](https://platform.claude.com/docs/zh-CN/api/organization/compliance_settings/update)。无论采用哪种方式，您的 IAM 主体都需要对 `Resource: "*"` 具有 `UpdateComplianceSettings` 操作权限。
    * **Claude Models on Google Cloud (Anthropic managed) 组织：** 使用 `roles/claude.admin` IAM 角色，[从 Google Cloud 控制台打开 Claude Console](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console)。然后，在[合规](https://platform.claude.com/data-controls/compliance)页面上打开 **Compliance API** 开关。

    对于使用 Claude API 的 Claude Console 组织，**合规**页面可能会显示"页面未找到"错误，或缺少 **Compliance API** 部分。如果出现这种情况，请检查您是否具有管理员角色，以及您的组织是否没有父组织。如果两者都满足，您的组织可能不符合自助启用的条件。请联系您的客户团队或 [Anthropic 支持](https://support.claude.com)。

    其余步骤用于配置 Compliance Access Key，这些密钥仅适用于属于 Claude Enterprise 租户的组织。以下组织在启用后跳过这些步骤：

    * **使用 Claude API 的独立 Claude Console 组织：** 请改为[创建新的 Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#create-an-admin-api-key)。
    * **Claude Models on Google Cloud (Anthropic managed) 组织：** 要读取活动源，请使用 [Google Cloud 凭据](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication)向[不含工作区的基础 URL](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests) 发送请求。将 `/v1/compliance/activities` 附加到该 URL。
    * **Claude Platform on AWS 组织：** 要读取活动源，请使用 [AWS 凭据](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#authentication)。调用主体需要具有 [`ListComplianceActivities` IAM 操作](https://platform.claude.com/docs/zh-CN/api/claude-platform-on-aws-iam-actions#compliance)。
  </Step>

  <Step title="确定密钥的范围">
    密钥的访问权限在创建时设定。请确定密钥覆盖哪些组织：

    * **父组织**的密钥可以访问父组织下的每个组织。要创建此类密钥，请按照 [Centralized Management 下的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#keys-under-centralized-management)操作，而不是按照后续步骤操作。
    * **单个组织**的密钥只能访问该组织。
  </Step>

  <Step title="使用匹配的角色登录">
    登录 claude.ai。组织的主要所有者或组织所有者可以创建该密钥。

    如果下一步中的 **API** 页面不可见，或者您创建密钥时合规范围不可用，可能有两种原因。要么您的角色无法创建 Compliance Access Key，要么您的组织未启用 Compliance API（请返回第一步）。
  </Step>

  <Step title="打开 API 设置">
    前往 claude.ai 中的 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**）并找到**密钥**部分。
  </Step>

  <Step title="创建密钥">
    点击**创建密钥**，为密钥命名，并从下表中选择一个或多个范围。点击**创建**。

    | 范围 | 授予权限 |
    | ----- | ----- |
    | `read:compliance_activities` | 读取活动源。覆盖父组织的密钥可读取父组织及所有关联组织的事件。 |
    | `read:compliance_user_data` | 读取用户聊天、消息、文件、项目、会话元数据和记录、组织用户、用户偏好以及群组成员。与 `read:compliance_org_data` 一起使用时，还可读取是谁做出了 [Security posture 声明](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference#who-attested-and-comments)（在端点返回该信息的情况下）：用户 ID。 |
    | `delete:compliance_user_data` | 删除用户聊天、文件、项目和代码工件。 |
    | `read:compliance_org_data` | 读取组织元数据（名称、类型、角色和群组）以及父组织下各组织当前生效的设置。还可读取组织的 [Security posture](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-security-posture/results-reference)：其大多数安全控制项的当前结果，以及响应中包含的声明。用户列表和群组成员资格需要 `read:compliance_user_data`。 |

    通过 Admin API，`read:compliance_org_data` 还可以读取您组织的插件和插件市场，包括成员的个人插件及其文件（请参阅[访问成员的插件文件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#access-to-members-plugin-files)）。它还可以读取您组织的连接器以及成员的连接器请求（beta 版）。这些读取可识别成员：它们包含用户 ID，部分还包含姓名和电子邮件地址。请参阅[读取插件和插件市场](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#read-plugins-and-plugin-marketplaces)和[读取连接器和连接器请求](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-org-data#read-connectors-and-connector-requests)。

    选择您的集成所需的最小范围集：

    * 仅读取活动源的审计管道只需要 `read:compliance_activities`。
    * 读取聊天和文件但从不删除它们的 eDiscovery 工具不需要 `delete:compliance_user_data`。
    * 如果您的工作流既读取又删除，请使用具有不同范围的**两个密钥**，这样泄露的读取密钥就无法删除数据。

    Compliance Access Key 的范围在创建后不可更改。要更改范围，请创建一个具有所需范围的新密钥，然后删除旧密钥。
  </Step>

  <Step title="复制并存储密钥">
    复制显示的密钥（以 `sk-ant-api01-` 开头）并将其存储在您的密钥管理器中。完整密钥仅显示一次。
  </Step>

  <Step title="导出密钥以用于本指南中的示例">
    将密钥设置为环境变量，以便本指南中的 shell 示例可以读取它：

    ```bash
    export ANTHROPIC_COMPLIANCE_ACCESS_KEY=sk-ant-api01-...
    ```
  </Step>
</Steps>

## 创建 Admin API 密钥

<Note>
  在 Admin API 密钥可以调用活动源之前，必须已[为您的 Claude Console 组织启用](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api) Compliance API。
</Note>

按照 Admin API 密钥和令牌页面上[为 Claude Console 组织创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization)中的步骤操作。然后，将密钥设置为环境变量：

```bash
export ANTHROPIC_ADMIN_KEY=sk-ant-admin01-...
```

使用不同的变量名可以防止在您同时配置两种密钥时 Admin API 密钥覆盖 Compliance Access Key。本指南中的 cURL 示例从 `$ANTHROPIC_COMPLIANCE_ACCESS_KEY` 读取密钥；使用 Admin API 密钥调用[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)时，请替换为 `$ANTHROPIC_ADMIN_KEY`。

仅当创建密钥时组织已启用 Compliance API，Admin API 密钥才会带有 `read:compliance_activities` 范围；请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。它们无法被授予任何其他 Compliance API 范围，因此对活动源以外的任何端点的调用都会返回 [403 Forbidden](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#403-forbidden)。例外是 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)：在该 API 可用期间创建的密钥还会带有该 API 的三个范围。您之前创建的密钥永远不会获得这些范围，因此要访问该 API，请创建一个新密钥。

有关同一密钥在管理您的 Claude Console 组织中的作用，请参阅 [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api)。

## 具有 Enterprise Frontier Safeguards 的关联 Claude Console 组织

当关联的 Claude Console 组织接受 [EFS 和 Enterprise Data Controls 条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#get-access)时，Compliance API 会开启并开始记录该组织的活动。它不会扩展到父组织或父组织下的其他组织。您无法自行[关闭 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#turn-off-the-compliance-api)。

要读取您组织的活动，请在接受条款后[创建新的 Console Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#create-an-admin-api-key)。新密钥仅限于您的组织，因此无法读取父组织下的其他组织。较旧的密钥可能会因 [Insufficient scope: Activity Feed](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#insufficient-scope-activity-feed) 或 [Key not restricted to the organization](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#key-not-restricted-to-the-organization) 而失败。

要确认 Compliance API 已开启，请打开 Claude Console 中的[合规](https://platform.claude.com/data-controls/compliance)页面，其中 **Compliance API** 开关被锁定为开启状态。您也可以使用该密钥调用 Admin API 的[获取合规设置](https://platform.claude.com/docs/zh-CN/api/organization/compliance_settings/retrieve)端点。在响应中，`state.type` 为 `enabled`。

### 父组织的 Compliance API 关闭期间

只有以下 Compliance API 端点可用，并且只能使用仅限于您组织的密钥：

| 功能 | 端点 |
| ----- | ----- |
| [活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)，包括[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency)事件 | `GET /v1/compliance/activities` |
| [透明度日志](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency-log#transparency-log-endpoints) | `/v1/compliance/transparency_log/` 下的端点 |
| [Safety Cases 和 Safety Notices](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) | `/v1/compliance/review/cases` 和 `/v1/compliance/review/notices` 下的端点 |
| [被标记的消息](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message) | `GET /v1/compliance/review/items/{item_id}` |

其他所有端点（例如用于用户、群组、角色、聊天、文件和项目的端点）都会返回错误。Console Admin API 密钥会收到 [403 错误](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#403-forbidden)，因为它无法带有这些端点的范围。具有正确范围的密钥会收到 400 错误 [Compliance API not enabled](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#compliance-api-not-enabled)。

属于父组织的活动（例如您成员的登录和群组变更）不会被记录。

### 如果父组织开启 Compliance API

每个关联组织都会开始活动记录。此后，父组织的密钥可以读取您组织的活动，包括较早的活动。

## 检查您的密钥范围

要检查您已有密钥的范围，请使用以下信号之一。

* **密钥前缀。**`sk-ant-admin01-` 表示 Console Admin API 密钥。在 Compliance API 的作用域中，它仅带有 `read:compliance_activities`，并且仅当创建该密钥时组织已启用 Compliance API 时才带有。例外情况是在 Safety Cases API 可用期间创建的密钥，它还带有该 API 的作用域。`sk-ant-api01-` 表示 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)，带有您在创建时选择的作用域。仅持有 Compliance API 作用域的此类密钥也称为 Compliance Access Key。
* **设置界面。**&#x5BF9;于 Compliance Access Key，请打开 claude.ai 中 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**）的**密钥**部分。**作用域**列列出了每个密钥的作用域。Console Admin API 密钥列在 Claude Console 的[管理员密钥](https://platform.claude.com/keys/admin-keys)页面（`platform.claude.com/keys/admin-keys`）上，没有可选择的作用域。
* **错误响应。**&#x8D85;出密钥范围的调用会返回 403，其消息格式为 `Missing required scopes. Got: [<scopes the key carries>] Needed one of: [<scopes the endpoint accepts>]`（删除端点上为 `Needed: [...]`）。有关完整的错误目录，请参阅[处理 Compliance API 错误](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-errors#403-forbidden)。

```json
{
  "error": {
    "type": "permission_error",
    "message": "Missing required scopes. Got: ['read:compliance_activities'] Needed one of: ['read:compliance_user_data', 'read:org_audit']"
  }
}
```

## 管理和轮换密钥

在 claude.ai 中 [API 设置](https://claude.ai/admin-settings/api-access)页面（**组织设置**下的 **API**）的**密钥**部分删除 Compliance Access Key。从 Claude Console 的[管理员密钥](https://platform.claude.com/keys/admin-keys)页面（`platform.claude.com/keys/admin-keys`）删除 Console Admin API 密钥。

删除密钥在下一次请求时生效：没有宽限期。Compliance Access Key 不会自行过期。

要在不中断服务的情况下轮换密钥：

1. 创建一个具有相同范围的新密钥。要替换同时读取其他组织的密钥，请参阅 [Centralized Management 下的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#keys-under-centralized-management)。在 Safety Cases API 对您的组织可用期间，新的 Admin API 密钥还会获得该 API 的范围。
2. 更新您的集成以使用新密钥。
3. 验证集成使用新密钥能够成功运行。
4. 删除旧密钥。

轮换前存储的分页游标仍然有效：游标的范围限定于组织，而非密钥。

如果 Compliance Access Key 或 Admin API 密钥泄露，请立即删除它，审计[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中由被泄露密钥产生的 `compliance_api_accessed` 活动，并轮换泄露密钥可能触及的任何下游凭据。传递 `activity_types[]=compliance_api_accessed` 以限定查询范围，然后在您的客户端中保留 `actor.type` 为 `api_actor` 且 `actor.api_key_id` 与被泄露密钥匹配的活动；有关 actor 架构，请参阅[了解 Activity 对象](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed#understand-the-activity-object)。Admin API 密钥对 Admin API 的调用会显示在其他活动类型下。要找到这些调用，请在不使用该筛选条件的情况下查询，并保留 `actor.type` 为 `admin_api_key_actor` 且 `actor.admin_api_key_id` 与该密钥匹配的活动。此 ID 的前缀与该密钥的 `api_key_id` 不同。

对 Compliance API 的某些调用（包括成功的调用）不会在活动源中留下任何活动。因此，找不到该密钥的 `compliance_api_accessed` 活动并不能表明该密钥未被使用。

## 关闭 Compliance API

<Warning>
  在 Compliance API 关闭期间未捕获的活动和转录内容以后无法恢复。
</Warning>

要关闭 Compliance API，请使用与[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api) 中相同的 **Compliance API** 开关。关闭它对各类数据的影响各不相同：

| 数据 | Compliance API 关闭期间 | 重新开启后 |
| ----- | ----- | ----- |
| [活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)事件 | 不会记录新活动。较早的事件不会被删除。 | 从该时间点起恢复记录。 |
| [访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/access-transparency)事件（如果您的组织已加入） | 事件会被记录，但您无法读取它们。 | 活动源会返回它们。 |
| [本地会话](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions#retrieve-local-sessions)转录内容（适用于 Claude Enterprise 组织） | 不会捕获转录内容。 | 从该时间点起恢复捕获。 |
| 插件、连接器和连接器请求 | 密钥无法通过 Admin API 使用 `read:compliance_org_data` 读取它们。 | 密钥可以再次读取它们。 |

具有 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview) 的 Claude Console 组织无法自行关闭 Compliance API，因为 Safety Cases 和访问透明度需要它。为父组织关闭它后，[具有 Enterprise Frontier Safeguards 的关联 Claude Console 组织](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#linked-organizations-with-efs)的 Compliance API 仍保持开启。

如果您无法关闭 Compliance API，请咨询您的 Anthropic 客户团队或 [Anthropic 支持](https://support.claude.com)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="查询活动源" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed">
    使用任何具有 `read:compliance_activities` 的密钥读取组织范围的活动事件。
  </Card>

  <Card title="检索和删除聊天、文件和项目" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-content-data">
    使用具有 `read:compliance_user_data` 的 Compliance Access Key 检索 claude.ai 聊天、文件和项目，并使用 `delete:compliance_user_data` 删除它们。
  </Card>

  <Card title="检索会话记录" href="https://platform.claude.com/docs/zh-CN/manage-claude/compliance-sessions">
    使用具有 `read:compliance_user_data` 的 Compliance Access Key 列出您的用户在 Claude 应用和代理（例如 Cowork 和 Claude Code）中运行的会话，并检索其记录。
  </Card>
</CardGroup>
