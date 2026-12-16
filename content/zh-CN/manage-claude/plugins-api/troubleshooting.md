---
title: Plugins API 故障排除
url: https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting
description: 当内容扫描阻止某个插件版本、扫描以错误结束，或通过 Plugins API 上传失败而您需要知道上传内容是否已存储时，应如何处理。
---

当内容扫描阻止某个插件版本，或通过 [Plugins API](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api) 上传失败时，请使用本页。请从与您所见情况相符的部分开始：

* **由于扫描，成员失去了某个插件，或您无法提供某个版本：** [如果扫描阻止了某个版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#if-the-scan-blocks-a-version)
* **`content_scan.status` 为 `errored`：** [如果扫描以错误结束](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#errored-scans)
* **上传失败，或其响应丢失：** [如果上传失败](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#retrying-uploads)
* **上传返回 `registration_pending`，或成员无法使用插件的技能：** [如果上传返回 `registration_pending`](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#run-the-registration-again)

有关每个 HTTP 状态和 `error_code` 的含义，请参阅 Plugins API 指南中的[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#error-responses)。

## 如果扫描阻止了某个版本

当某个版本的[内容扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scanning)结果不是 `pass` 或 `warn`，或者在您自己设定的时间限制（例如 15 分钟）到达时仍为 `processing` 时，请使用本节。

此 API 中没有任何字段显示内容扫描是否已开启，因此除非您知道它已关闭，否则请按照本节操作。在关闭期间，扫描通常不会阻止任何内容，您可以继续使用该版本。如果之后有人将其开启，已存储的结果将从那时起生效。

如果被扣留的插件是[组织拥有的](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#organization-owned-and-member-owned-plugins)并且位于 `manual` 市场中，您可以先将其归还给成员。为此，请将较早的版本设为[提供的版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#versions-and-the-served-version)。这会永久[固定](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#pins)该插件，因此您的修复版本只有在有人选择时才会被提供。[设置 `served_version_id`](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#change-the-served-version) 为一个其扫描不会扣留该插件的较早版本。在修复版本的扫描结果显示为 `pass` 或 `warn` 后，将 `served_version_id` 设置为该版本。

| 结果 | 应对措施 |
| ----- | ----- |
| 仍为 `processing` | 不要再次上传相同的文件。稍后再次检查扫描。如果您已多次达到时间限制而它仍为 `processing`，请联系支持团队。 |
| `errored` | 按照[如果扫描以错误结束](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#errored-scans)操作，其中说明了应上传相同的文件、更改后的文件，还是什么都不上传。 |
| `completed` 且为 `fail` | 阅读 `reason` 了解主要问题（请参阅 [`content_scan` 对象](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scan-object)）。更改文件并[存储新版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#store-a-new-version)。若要改为接受该问题，请参阅[在 claude.ai 中允许失败的扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#failed-scans-allowed-in-claude-ai)。 |
| `completed` 且为 `unknown` | [存储新版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#store-a-new-version)。如果新版本也显示为 `unknown`，且您在文件中没有可更改的内容，请联系支持团队。 |

如果之后读取时显示了不同的结果，请改为根据该结果采取行动。

在[发布流水线](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#publish-each-build-from-a-release-pipeline)中，如何再次检查以及如何上传取决于您所处的阶段：[设置期间](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#during-the-setup)或[新构建时](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#for-a-new-build)。

### 设置期间

若要再次检查，请重复流水线的**检查您希望提供的版本的扫描**步骤。当扫描为 `processing` 时，您也可以转到另一个版本，但不能通过上传相同的文件来实现。

如果插件尚未固定，成员可能会在上传后失去它（请参阅[内容扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scanning)）。若要转到另一个版本，请采用以下情况中第一个符合的情况。您转到的版本将成为您想要提供的版本。

1. **另一个已存储的版本包含您想要提供的内容：** 针对该版本重复该步骤。
2. **插件未固定，且扫描不会扣留其提供的版本：** 使用提供的版本完成设置。然后，通过流水线中针对每个新构建的步骤上传新版本。
3. **任何其他情况：** [上传新版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#create-a-version)并针对它重复该步骤。如果得到相同的结果，且您在文件中没有更多可更改的内容，请不要再次上传，并联系支持团队。

### 新构建时

插件已固定，因此成员在此期间会保留提供的版本。将任何上传作为下一个构建进行。

若要再次检查，请在之后的运行中跳过上传，并使用您保存的 ID 从流水线的**检查新版本的扫描**步骤开始。您仍然可以上传之后的构建。在您提升之后的某个构建后，停止检查此构建。

## 如果扫描以错误结束

当 `status` 为 `errored` 时，[`content_scan` 对象](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scan-object)没有 `assessment`，而 `reason` 说明了原因。该 `reason` 并不是扫描发现的问题，因此在据此采取行动之前请先读取 `status`。

| `reason` | 含义 | 应对措施 |
| ----- | ----- | ----- |
| `scan_invalid_archive` | 扫描拒绝或无法处理该版本的归档，因此从未检查文件内容。再次运行扫描无济于事。 | [修复归档](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#fix-an-archive-that-the-scan-refused)。 |
| `scan_did_not_finish` | 扫描未完成，或其结果已不再可用。 | [获取新的扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#get-a-new-scan)。 |
| `scan_unavailable` | 扫描无法运行，或其结果暂时不可用。 | 在执行任何其他操作之前，[检查不可用的结果](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#check-an-unavailable-result)。 |
| `null` | 某种合规配置（例如客户管理的加密密钥或零数据保留）阻止了扫描。 | 在该配置生效期间，无法运行新的扫描：[存储新版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#store-a-new-version)，该版本不会被扫描，并显示为 `content_scan: null`。配置移除后，[获取新的扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#get-a-new-scan)。 |

发送 `ce-plugins-2026-09-01` beta 的请求会收到以连字符代替下划线的这些值（请参阅 [Plugins API 先决条件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#prerequisites)）。

如果对相同文件的新扫描以相同的 `reason` 结束为 `errored`，请不要再次上传这些文件，并联系支持团队。

### 修复被扫描拒绝的归档

更改文件，然后[存储新版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#store-a-new-version)。`scan_invalid_archive` 的原因包括以下几种：

* **内容高度重复：** 有关限制和修复方法，请参阅[内容高度重复的文件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#repetitive-files)。
* **两个文件路径仅在字母大小写、Unicode 规范化或末尾的点和空格上有所不同：** 重命名其中一个文件。这种情况可能发生在从 Git 同步的插件中，例如 `Read.md` 和 `read.md`。

### 存储新版本

在何处存储新版本取决于插件的所有者和[市场](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#marketplaces)：

* **`manual` 市场中组织拥有的插件：** [上传版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#create-a-version)。如果插件未固定，成员可能会失去它（请参阅[内容扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scanning)）。
* **`manual` 市场中成员拥有的插件：** 其所有者在 claude.ai 中存储新版本。此 API 无法向其上传。
* **从 Git 同步的市场中的插件：** 更改仓库中的文件。下一次同步会存储新版本。管理该市场的人员可以在 claude.ai 中启动一次同步，但此 API 不能。

### 获取新的扫描

此 API 没有请求新扫描的请求，通过它读取版本也从不会启动扫描。有两种方法可以对相同的文件获取新的扫描：

* **再次上传相同的文件：** 对于 `manual` 市场中组织拥有的插件，[将其作为新版本上传](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#create-a-version)。新版本会获得自己的扫描。
* **在 claude.ai 中重试扫描：** 如果 claude.ai 提供重试，它会扫描[等待中的版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#versions-and-the-served-version)，如果没有等待中的版本，则扫描提供的版本。它无法扫描任何其他版本，例如流水线的新构建。

如果这两种方法您都无法使用，请联系支持团队。

### 检查不可用的结果

当扫描结果不可用时，响应中的每个已扫描版本都会显示为 `scan_unavailable`，即使其扫描为 `completed`。若要确定是这种情况，还是此版本的扫描无法运行，请按照以下步骤操作：

1. 几分钟后再次读取该版本。如果结果已更改，请根据新结果采取行动。
2. 否则，[列出插件的版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#list-a-plugins-versions)。如果此版本在那里显示了不同的结果，请根据该结果采取行动。
3. 如果该响应中另一个已扫描的版本未显示为 `scan_unavailable`，则说明此版本的扫描无法运行。[获取新的扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#get-a-new-scan)。
4. 否则，结果可能仍不可用，因此请不要上传。返回第 1 步。

在您自己设定的限制（例如 1 小时）处停止。如果该插件的任何版本都从未有过 `pass` 或 `warn` 扫描，则此时获取新的扫描。否则，请稍后重试。

## 如果上传失败

本节适用于[创建插件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#create-a-plugin)和[创建版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#create-a-version)。没有任何端点接受 `Idempotency-Key`。因此，重复上传可能会将相同的文件存储两次，而单个版本无法删除。在再次发送失败的上传之前，请使用响应判断它是否已被存储：

| 上传的响应 | 是否已存储？ | 应对措施 |
| ----- | ----- | ----- |
| `400`、`401`、`403` 或 `413` | 否 | 修复原因（请参阅该端点的部分和[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#error-responses)）。 |
| `409` | 几乎从不 | 对于 `plugin_name_taken`，首先[检查是否是您自己之前的尝试创建了该插件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored)。否则，请按照[创建插件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#create-a-plugin)或[创建版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#create-a-version)中的失败表格操作。 |
| `429` | 否 | 等待 `retry-after` 中的时间，然后再次发送上传（请参阅[速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#rate-limiting)）。 |
| `503` 且 `error_code: "registration_pending"` | 是 | [再次运行注册](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#run-the-registration-again)。 |
| `404` | 几乎从不 | 检查您发送的 ID 以及[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#error-responses)中 `404` 的其他原因。如果都不符合，请将该响应视为 `5xx`。 |
| 任何其他 `5xx` 或无响应 | 可能已存储 | [确定上传是否已被存储](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored)。 |

该表格涵盖的是单个请求，而 SDK 可能会发送多个请求（请参阅 [SDK 的重试](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#retries-by-the-sdk)）。本节中的检查都是读取操作，因此密钥需要一个读取作用域和 `write:plugins`（请参阅[作用域](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#scopes)）。

### SDK 的重试

默认情况下，SDK 和 [`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart) 会自行再次发送失败的请求（请参阅 Claude API 错误中的[重试](https://platform.claude.com/docs/zh-CN/api/errors#retries)）。一次调用最多可能发送三次上传，而您的代码只能看到最后一次响应。即使最后一次响应表示没有存储任何内容，之前的某次尝试也可能已存储了上传。如果最后一次响应是 `429` 或没有 `error_code` 的 `409`，请在再次发送之前[确定上传是否已被存储](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#find-out-whether-an-upload-was-stored)。

若要每次调用只发送一个请求，请在执行上传的客户端上将 `max_retries` (typescript, php: `maxRetries`; java: `.maxRetries()`; csharp: `MaxRetries`; go: `option.WithMaxRetries()`) 设置为 `0`。CLI 没有关闭重试的选项。

### 如果上传返回 `registration_pending`

`registration_pending` 表示文件已存储，但服务器未完成将新版本的技能注册到 claude.ai。该步骤使技能可供成员使用。只有向未[固定](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#pins)的插件上传时才可能返回此错误。

再次上传相同的文件会再次运行注册。这还会再存储一个相同的版本，该版本通常会立即被提供。成员随后可能会失去该插件（请参阅[内容扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scanning)）。

1. 再次上传相同的文件。即使响应包含 `x-should-retry: false`，即使第一个版本的扫描仍为 `processing`，也要这样做。如何上传取决于返回错误的端点：

   * **创建插件：** 插件已创建，因此不要再次发送创建请求。重新发送会返回 `409 plugin_name_taken`。请改为将文件作为 `details.plugin_id` 的一个版本上传。
   * **创建版本：** 版本已存储为 `details.plugin_version_id`。再次发送相同的请求。如果响应包含 `retry-after` 标头，请先等待相应时长。

2. 如果新的上传成功，请继续使用其响应中的版本。

3. 如果新的上传也返回 `registration_pending`，请读取该响应的 `x-should-retry` 标头：

   * **`true`：** 服务器将该失败视为暂时性的。等待 `retry-after` 中的时间，然后重复第 1 步。每次上传都会多存储一个版本，因此请在您自己设定的限制处停止。
   * **`false`：** 停止并携带 `request_id` 联系支持团队。

如果您停止了，而之前的某个版本可以正常工作，您可以再次提供该版本。这会固定该插件，且无法撤销。[设置 `served_version_id`](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#change-the-served-version) 为该版本，服务器会再次注册其技能。

没有任何字段显示已存储的上传是否完成了注册。以其他方式失败的上传也可能使注册处于未完成状态。如果成员无法使用插件的技能，请首先排除版本的扫描和插件的[安装设置](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#installation-settings)方面的原因。接下来的操作取决于固定状态：

* **插件未固定：** 按照本节中的步骤操作。
* **插件已固定：** 将文件作为新版本上传，然后将 `served_version_id` 设置为该版本。在插件被固定期间，上传和设置已在提供的版本都不会注册任何内容。

### 确定上传是否已被存储

在出现 `5xx`、响应丢失或可能由您自己的重试导致的错误之后，请检查第一次尝试存储了什么。

如果某个插件或版本的 `created_by` 是一个带有您密钥的 `api_key_id` 的 `api_actor`，则它属于您。您可以在使用同一密钥进行的较早上传中读取该 ID。如果您不知道该 ID，或者多次运行共享同一密钥，还需将版本的 `release_notes` 与您上传的内容进行比较。请为每个构建在该字段中设置各自的值。对于插件，请读取其 `latest_version_id` 所指向的版本。如果 `release_notes` 为 `null`，或者由于其他原因无法判断，请将该插件或版本视为不属于您。

**创建插件之后**，再次发送创建请求。一个市场中通常只有一个具有给定名称的插件，因此响应本身就是检查结果：

* **成功：** 第一次尝试几乎可以肯定没有存储任何内容。继续使用此响应。
* **`409 plugin_name_taken`：** 如果响应包含 `details.plugin_id`，请[获取该插件](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#get-a-plugin)。如果它属于您，且其 `created_at` 不早于您的第一次尝试，请继续使用它。请考虑您的时钟与服务器时钟之间的差异。在任何其他情况下，请参阅[错误响应](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#error-responses)中的 `plugin_name_taken`。
* **任何其他响应：** 返回[如果上传失败](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#retrying-uploads)中的表格。

**创建版本之后**，将插件的版本与您在上传前记录的 `latest_version_id` 进行比较：

1. [列出插件的版本](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#list-a-plugins-versions)，并查看比您记录的版本更新的那些版本。如果您没有记录任何版本，请查看自您第一次尝试以来创建的版本。
2. 如果其中一个属于您，请继续使用它。
3. 否则，再次发送上传。如果第一次尝试最终还是被存储了，插件将有两个相同的版本。

如果您的上传已被存储，但成员无法使用插件的技能，请参阅[如果上传返回 `registration_pending`](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api/troubleshooting#run-the-registration-again)。

即使响应包含 `x-should-retry: false`，这两种检查也都适用；该标头仅警告不要在未经检查的情况下重复请求。在两次上传之间使用退避策略等待。达到您自己设定的限制时，停止并携带 `request_id` 联系支持团队。
