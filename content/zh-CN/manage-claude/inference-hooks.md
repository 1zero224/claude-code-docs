---
title: 推理钩子
url: https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks
description: 在 Claude 对其采取行动之前，将受管控的提示和工具调用，以及（beta 阶段）部分上传文件的详细信息，发送到您组织的 AI 安全服务器，以获取允许或拒绝的裁决。
---

<Note>
  推理钩子仅面向 Claude Enterprise 组织提供。配置推理钩子需要 claude.ai 中的 `organization:manage` 权限，只有所有者（Owner）和主要所有者（Primary owner）角色拥有该权限；请参阅[配置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)。
</Note>

推理钩子让 Claude Enterprise 组织能够在推理运行之前，将受管控的提示路由到一个 AI 安全服务器——即由该组织或其安全供应商运营的 HTTPS 服务。在 beta 阶段，该服务器还可以检查部分上传的文件：检查其详细信息；如果所有者（Owner）开启了**Send file content**，则检查整个文件。当用户提交提示时，Anthropic 会将对话记录发送到您的 AI 安全服务器，并等待允许或拒绝的裁决；被拒绝的请求永远不会到达模型。安全与合规团队使用推理钩子来内联执行数据策略，而开发人员则构建用于评估每个请求的 AI 安全服务器。

由于钩子运行在 Anthropic 的服务器上——在请求离开客户端之后、模型运行之前——它会统一应用于您组织中所有 Claude 产品的每个受管控的请求，无需在用户设备上安装或部署任何内容。[文件检查](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks)目前处于 beta 阶段，也运行在 Anthropic 的服务器上，但仅涵盖 claude.ai 上的部分上传。

钩子事件有三种。`prompt` 会在每个受管控的推理请求开始推理之前触发一次。`tool_call` 会在 Claude 的响应包含工具调用时、在任何工具调用运行之前触发，前提是组织已开启 **Validate tool calls（验证工具调用）**。两者都需要开启 **Check prompts and tool calls**，该选项默认开启；请参阅[选择要检查的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#choose-what-to-check)。`file` 会针对文件检查所涵盖的文件、在该文件被存储之前触发，前提是组织已开启 **Check files**。

***

## 推理钩子的工作原理

1. 用户在受管控的界面上提交提示。
2. Anthropic 向您组织配置的 AI 安全服务器端点发送 HTTPS `POST` 请求。请求正文携带对话记录，并且一旦您的组织生成了签名密钥，每个请求都会按照 [Standard Webhooks](https://www.standardwebhooks.com/) 规范进行签名，以便您的服务器可以验证它来自 Anthropic。
3. 您的 AI 安全服务器评估内容，并在您组织配置的裁决超时时间内（默认为 5 秒）返回裁决。
4. 若为 `allow`，推理正常进行。若为 `deny`，请求将被拒绝，用户会看到一条由两部分组成的"被策略阻止"消息：首先是您的 AI 安全服务器在裁决的 `deny_reason` 字段中提供的针对该请求的原因，其后是您的管理员配置的常设消息（例如，应联系谁或在哪里申请例外）。如果您的管理员尚未配置，内置的默认消息会引导用户联系管理员。每次拒绝也会记录在您组织的[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中。

下图追踪了一个示例（一个 Cowork 请求，其中 Claude 还调用了 O365 工具），以说明流程中哪些部分会被钩子拦截。被钩子拦截的点是图中的步骤 1、2 和 3，即提示到达、Claude 调用工具以及工具结果返回之处。在每个点上，您的 AI 安全服务器都会在流程继续之前返回裁决。步骤 2 仅在开启 **Validate tool calls** 时才会被钩子拦截，并且其单个裁决涵盖响应中的所有工具调用。

<Frame>
  ![流程图：提示、工具调用和工具结果均由 AI security server（AI 安全服务器）检查；响应则不检查](https://platform.claude.com/docs/zh-CN/images/inference-hooks-flow-2.svg)

  * 被钩子拦截的流程（高亮显示）
  * 高亮的流程在 Claude 推理使用它们之前，会先由您的安全服务器检查。
  * 图例
    * 高亮：被钩子拦截。发送到 AI 服务器进行验证。
    * 灰色：目前未被钩子拦截。
  * 组件
    * 应用 / Harness Cowork
    * Claude 推理
      * 由 Anthropic 托管
    * MCP 连接器
      * O365
  * 步骤（按顺序）
    * 1
      * 提示
      * “查找我明天的日程”
      * 被钩子拦截：从应用 / Harness 到 Claude 推理
    * 2 工具调用
      * “查看日程”
      * 新增
      * 需要工具调用设置
      * 被钩子拦截：从 Claude 推理到 MCP 连接器
    * 3
      * 工具结果
      * “返回会议”
      * 被钩子拦截：从 MCP 连接器到 Claude 推理
    * 4
      * 响应
      * “明天的日程”
      * 目前未被钩子拦截：从 Claude 推理到应用 / Harness
</Frame>

裁决是一个小型 JSON 对象：`{"action": "allow"}` 允许请求继续，而拒绝则携带面向用户的原因。有关完整的裁决架构，请参阅[返回裁决](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#return-a-verdict)。

在提示帧和工具调用帧中，您的 AI 安全服务器可以看到消息文本、工具调用及其结果，以及从附件中提取的文本。这些帧永远不会包含系统提示、原始文件字节或原始图像字节。文件帧包含文件的元数据和敏感度标签，并且仅当所有者开启**Send file content**时才包含整个文件。

推理钩子系统本身不会保留提示或响应内容的副本。它仅存储您的钩子配置以及有关钩子活动的元数据，例如裁决、时间戳和请求标识符。无论是否启用钩子，您使用的 Claude 产品都会按照其自身的数据保留规则存储提示和响应。例如，在 claude.ai 上被钩子阻止的消息仍会保留在对话中。

文件检查遵循相同的规则。文件检查在给出裁决后不会保留文件或其文件帧的任何副本，文件检查自身的记录也不包含文件名、标签或内容。被检查拒绝的上传不会被存储。

如果您的 AI 安全服务器无法访问、返回错误或未在超时时间内响应，则由您组织的故障处理设置决定结果：阻止请求，或允许请求在不经检查的情况下继续。由您的服务器导致的持续故障会触发"circuit breaker"（熔断器）。随后 Anthropic 会停止联系您的服务器，并将您的故障处理设置应用于每个请求。当您的服务器再次返回裁决时，熔断器可以自动重置；请参阅[熔断器](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#circuit-breaker)。

执行可以按照您的节奏逐步推出，因此没有人需要在第一天就被阻止：影子模式在实时流量上观察裁决而不据此采取行动，推出百分比检查所选比例的请求，而排除项仅豁免被设置为**自定义角色**且被分配了所选角色的成员。请参阅[配置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration)。

有关完整的请求和响应架构、签名验证和操作细节，请参阅[开发推理钩子集成](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint)。

***

## 在请求被拒绝后继续对话

每个请求都包含整个对话，因此被拒绝的消息会随之后的每条消息再次发送。如果您的 AI 安全服务器评估整个对话记录，它也会拒绝这些请求。要继续对话，用户需要从应用接下来发送的内容中移除被拒绝的内容，包括 Claude 会再次读取的任何文件。

具体步骤取决于所使用的应用：

* **claude.ai，包括 Claude Desktop 和移动应用。** 用户应编辑被拒绝的消息或更早的消息，而不是将更正后的副本作为新消息发送。在网页端和 Claude Desktop 中，除非用户移除附件，否则编辑操作会重新发送该消息的附件。新建聊天也可以。
* **Claude Code。** 用户运行 `/rewind` 并选择最初引入该内容的提示。如果系统询问，用户选择 **Restore conversation**，然后编辑或清除返回到输入框中的提示。`/clear` 会重新开始。请参阅[检查点](https://code.claude.com/docs/zh-CN/checkpointing)。
* **Cowork。** 如果被拒绝的消息是用户的最新消息，用户可以编辑该消息。编辑操作会重新发送附加的文件，而 **Restart from here（从此处重新开始）** 会原样重新发送整条消息。如果该内容位于文件或更早的消息中，用户应选择**新建任务**。
* **Claude Tag。** 在 Slack 中，用户首先编辑被拒绝的消息；如果该消息是回复，则改为将其删除。然后在 Claude 回答的位置单独发送 `@Claude !restart`：即在该线程中，或在频道的顶层。新会话会重新读取仍保留在 Slack 中的消息，因此必须先进行编辑或删除。请参阅 [`!restart` 命令](https://claude.com/docs/claude-tag/users/commands#restart-a-stuck-or-wrong-context-session)。

***

## 使用场景

* **“Data loss prevention”（数据丢失防护），即 DLP。** 将对话记录转发到您的 DLP 扫描器，并拒绝携带受监管或机密材料的提示。这是最常见的部署方式。
* **敏感度标签检查。** 根据上传文件的 Microsoft Purview 敏感度标签（MIP 标签）允许或拒绝该文件，而无需开启**Send file content**。请参阅[在不发送文件内容的情况下检查 Microsoft Purview 敏感度标签（MIP 标签）](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#check-labels-only)。
* **实时对话记录归档。** 在每份对话记录到达时进行归档并始终返回 `allow`，作为轮询 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 的一种基于推送的替代方案。
* **提示遥测。** 在使用发生的当下衡量您的组织如何使用 Claude。
* **策略引擎。** 在推理之前执行您自己的规则：模型允许列表、项目范围的限制或工作时间控制。

***

## 当前限制

* 提示帧可以包含附件的元数据和提取的文本，不包含原始文件或图像字节。因此，提示检查不会检查仅含图像的内容，例如文档的屏幕截图。
* 文件检查并不涵盖每一次上传，也不涵盖内容到达 Claude 的每一种方式；请参阅[文件检查不涵盖的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover)。
* 对话记录可能只包含 Claude 以文本形式读取的文档部分。
* 系统提示永远不会被发送。用户在消息之外提供的内容，例如已保存的偏好设置、项目说明、项目文档或所选代码，可能不会被检查。
* 裁决只有允许或拒绝。不支持重写或编辑（脱敏）提示。
* Claude Platform 组织（通过 Platform 进行 API 访问）不在适用范围内。

***

## 可用性

推理钩子面向 Claude Enterprise 组织提供。配置推理钩子需要 `organization:manage` 权限，只有所有者（Owner）和主要所有者（Primary owner）角色拥有该权限。

一个钩子即可管控您 Claude Enterprise 组织中所有 Claude 产品的对话，包括但不限于 claude.ai、Cowork、Claude Code、Claude for Microsoft 365、Claude Tag 和 Claude in Chrome，无论它们运行在网页端、桌面或移动应用、CLI 还是 Slack 中。推理钩子在 Amazon Bedrock 或 Google Cloud 上不可用。文件检查的涵盖范围比这更小；请参阅[文件检查涵盖的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-covers)。

受管控的请求是指用户对话或会话背后的推理请求。系统提示和工具定义永远不会包含在发送的内容中。在语音模式下，提示和工具调用也会发送到您的端点，但有一小部分工具调用不会发送，因此不要将推理钩子作为语音的唯一控制手段。如果您的端点在语音模式下拒绝了请求，语音通话通常会以一条通用错误消息结束，并且不会显示您的拒绝原因。

在开启 **Validate tool calls** 时，`tool_call` 事件可能会遗漏对 claude.ai 部分自有工具的调用，例如执行以下操作的工具：

* 列出、搜索或推荐连接器、插件或技能
* 建议开始研究或开启网络搜索
* 搜索其他工具
* 切换到更大的模型
* 结束聊天
* 向 Claude 提供用户的本地时间
* 读取用户自己的过往聊天和已保存的记忆

这些调用及其结果会保留在对话中，因此该对话的下一个 `prompt` 事件（如果有）会包含它们。

Anthropic 为您的组织运行的某些功能会自行进行模型调用。您的组织可以看到这些调用的结果，但看不到其对话记录。这些调用不是受管控的请求，也不会发送到您的端点。它们包括以下内容：

* **Claude Approvals（beta）。** [Claude Approvals](https://code.claude.com/docs/zh-CN/approvals) 会进行模型调用来评估您的 GitHub 拉取请求，包括运行您的代码仓库所定义的[自定义分类器](https://code.claude.com/docs/zh-CN/approvals-classifiers)。这些调用中的拉取请求内容、分类器提示和工具调用不会发送到您的端点。
* **Claude Security 扫描（beta）。** [Claude Security](https://claude.com/product/claude-security) 会对您连接的代码仓库运行托管扫描。用户为修复某项发现而打开的会话，以及 Claude Code 中的 Claude Security 插件，均受管控。
* **Code Review（研究预览）。** [Code Review](https://code.claude.com/docs/zh-CN/code-review) 会对您的 GitHub 拉取请求运行审查。用户在 Claude Code 中使用 `/code-review` 在本地运行的审查受管控。
* **智能报告。** Anthropic 会进行模型调用来构建您组织的[智能报告](https://support.claude.com/en/articles/16893491-get-started-with-smart-reports)。用户在创建报告时输入或上传的内容受管控。

***

## 推理钩子与 Compliance API 的对比

这两项功能都服务于 Claude Enterprise 组织的安全、法务和合规团队。

|  | 推理钩子 | Compliance API |
| ----- | ----- | ----- |
| 何时生效 | 内联，在推理运行之前 | 事后 |
| 作用 | 实时允许或拒绝每个受管控的请求及所涵盖的文件 | 检索活动、聊天、文件、项目、会话记录和用户，用于审计和导出 |
| 方向 | Anthropic 调用您的 AI 安全服务器 | 您调用 Anthropic 的 API |

使用推理钩子可在请求到达模型之前将其阻止，使用 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 可在事后审计发生的情况。

***

## 本节内容

<CardGroup>
  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration" title="配置推理钩子">
    允许您的组织使用推理钩子，设置并测试您的 AI 安全服务器，选择要检查的内容以及故障的处理方式，并执行裁决。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks" title="文件检查（beta）">
    检查成员在 claude.ai 上上传的文件，并了解文件检查涵盖和不涵盖的内容。
  </Card>

  <Card href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint" title="开发推理钩子集成">
    用于构建 AI 安全服务器的请求和裁决架构、签名验证、运维语义以及集成模式。
  </Card>
</CardGroup>
