---
title: Claude Opus 5.6 的新功能
url: https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6
description: 从 Claude Opus 5.5 到 Claude Opus 5.6 的变化：破坏性变更、行为差异、新功能、功能支持和拒绝。
---

让 Claude 检查哪些内容会出问题

```text
/claude-api 列出迁移到 claude-opus-5-6 时会出问题的地方。不要编辑代码。
```

Claude Opus 5.6 专为长时间运行的智能体编码和知识工作而构建。它接受与 Claude Opus 5.5 相同的思考、effort 和工具选择设置。

以下变化可能会导致为 Claude Opus 5.5 编写的代码出错：

* [需要 30 天数据保留，符合条件的组织除外](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#data-retention)
* [编辑之前的轮次默认会返回错误](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#editing-earlier-turns)
* [结构化输出针对罕见的 schema 不匹配情况新增了停止原因](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#schema-checks)
* [大多数非标准 schema 关键字会返回错误](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#schema-keywords)
* [Amazon Bedrock 上的计算机使用需要工具集](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#computer-use-toolset)
* [某些 MCP 服务器名称会返回错误](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#mcp-server-names)
* [快速模式请求可能返回错误](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#fast-mode)
* [扩展批处理输出不可用](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#extended-batch-output)

要更新您的代码，请按照 [Claude Opus 5.6 迁移指南](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide)操作。如果您使用云平台，请先查看您的[平台的模型 ID 和设置](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#use-the-claude-opus-5-6-model-id)。

## 破坏性变更

### 需要 30 天数据保留，符合条件的组织除外

Claude Opus 5.6 需要 30 天数据保留，除非您的组织有资格在 “zero data retention”（零数据保留，即 ZDR）下使用它。在 Claude API 上，不满足此要求的请求会返回 400 错误。在 Claude Models on Google Cloud (Google managed) 上，此类请求会返回 403 错误，直到您[开启数据共享](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed#data-sharing)。Claude Opus 5.5 没有此类要求。

如果您使用 [Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope) 或云平台，请在切换之前[检查是否需要开启数据保留](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#data-retention)。

### 编辑之前的轮次默认会返回错误

当您回传思考块时，API 会检查其之前的系统提示、工具和消息是否未被更改。在 Claude Opus 5.6 上，未通过此检查的 Messages API 请求默认会返回 [“bound to a different conversation” 400 错误](https://platform.claude.com/docs/zh-CN/api/errors#thinking-block-conversation-mismatch)。在历史记录中省略空的思考块可能导致检查失败，MCP 服务器工具列表的变化也可能导致检查失败。

同样的请求在 Claude Opus 5.5 上可能会成功，因此请在切换之前[检查您的代码是否会编辑之前的轮次](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#keep-earlier-turns-unchanged)。如果本页上的其他修复会更改您的系统提示或工具，请在新对话中应用它。

### 结构化输出针对罕见的 schema 不匹配情况新增了停止原因

与您的 schema 不匹配的响应可能带有 `schema_enforcement_failed` 停止原因，而 Claude Opus 5.5 不会返回该停止原因。Amazon Bedrock 则会返回错误。这适用于[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)和[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)。要了解更多信息，请参阅[结构化输出故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed)。

在解析 JSON 或运行严格工具调用之前，请[检查停止原因并处理失败情况](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#schema-checks)。

### 大多数非标准 schema 关键字会返回错误

使用结构化输出或严格工具使用时，对于大多数不属于 JSON Schema 的关键字，Claude Opus 5.6 会返回 400 错误。请[移除或替换非标准关键字](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#schema-keywords)，例如 `nullable`，即使 Claude Opus 5.5 接受它们。

### Amazon Bedrock 上的计算机使用需要工具集

对于 `computer_20251124` 工具，Claude Opus 5.6 会返回 400 错误，而 Claude Opus 5.5 在 Amazon Bedrock 上接受该工具。如果您使用该工具，请[迁移到 `computer_toolset_20260801` 工具集](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#computer-use-on-amazon-bedrock)并更新您的智能体循环。

### 某些 MCP 服务器名称会返回错误

使用 [MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)时，对于某些 Claude Opus 5.5 接受的服务器名称，Claude Opus 5.6 会返回 400 错误。例如，`localhost:8080` 会失败，因为它包含冒号。由 ASCII 字母、数字、连字符和下划线组成的短名称无需更改。请测试其他任何名称，并[在 API 拒绝时重命名服务器](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#mcp-server-names)。

### 快速模式请求可能返回错误

如果快速模式不适用于您的 Claude Opus 5.6 请求，设置 `speed: "fast"` 会返回错误。请在切换之前查看[快速模式的可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/fast-mode#feature-availability)，并[更新要求使用快速模式的请求](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#fast-mode)。

### 扩展批处理输出不可用

在 Claude Opus 5.5 上，`output-300k-2026-03-24` beta 标头会[提高批处理请求的输出限制](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing#extended-output-beta)。该标头对 Claude Opus 5.6 无效，因此 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 超过标准限制的请求会返回错误。如果您发送了该标头，请[将批处理输出保持在标准限制内](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#batch-output)。

## 行为差异

即使 API 未返回错误，以下差异也可能影响您的应用程序：

* **Effort：** Claude Opus 5.6 和 Claude Opus 5.5 具有相同的五个 [effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#effort-levels)，但同一级别在两个模型上代表的思考量并不相同。请从 `medium`（两者的默认值）开始，并[在您自己的任务上测试多个级别](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#calibrate-effort)。
* **思考摘要：** 使用 `display: "summarized"` 时，Claude Opus 5.5 会在推理过程中流式传输每个摘要。Claude Opus 5.6 会在推理结束后返回每个摘要，而响应的其余部分仍然流式传输。如果您使用流式传输，请更新您的客户端，以便在等待期间[显示进度并避免超时](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)。在模型思考期间，API 大约每秒发送一次空的 `thinking_delta` 事件。如果您的客户端设有空闲超时，请在收到任何事件时重置它。
* **模型切换：** Claude Opus 5.5 的思考块可以延续到[其他几个模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning)。Claude Opus 5.6 的思考块不会延续，因此 API 会在发往其他模型的请求中丢弃它们。请[继续发送完整的历史记录](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#switching-models)，以便在您切换回来时 Claude Opus 5.6 可以读取它的思考块。
* **账户：** Claude Opus 5.5 的思考块不与账户绑定。Claude Opus 5.6 的思考块仅在[生成它们的账户](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#accounts-by-platform)或关联账户中有效，在其他地方 API 会丢弃它们。如果您使用多个账户（在 Claude API 上为组织），请[在发起对话的账户中继续该对话](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#replay-thinking-blocks-through-the-producing-account)。
* **压缩：** 对于处于 beta 阶段的 [compaction](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction)（压缩），Claude Opus 5.6 编写的摘要比 Claude Opus 5.5 更长。如果 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 较低，摘要可能会被截断或缺失，因此请[为摘要留出空间](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#compaction-max-tokens)。
* **上下文编辑：** 此 beta 功能可以从对话中[清除旧的工具结果](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing)。Claude Opus 5.5 会先收到警告，而 Claude Opus 5.6 不会，因此请[检查您的智能体是否及时保存了所需的结果](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#context-editing-warning)。
* **工具调用：** 与 Claude Opus 5.5 相比，Claude Opus 5.6 更常在同一响应中同时调用服务器工具和客户端工具。如果您同时使用这两种工具，请[检查您的工具循环](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#recommended-changes-from-claude-opus-5-5)。

模型的工作风格也有所不同。您可以在新对话中通过提示进行调整，从而避免[编辑之前的轮次](https://platform.claude.com/docs/zh-CN/models/opus-5-6/whats-new-opus-5-6#editing-earlier-turns)：

* **研究：** 使用搜索或文档工具时，Claude Opus 5.6 可能比 Claude Opus 5.5 阅读更多内容，有时会超出任务所需。如果额外的阅读增加了您的成本，请[让其研究保持聚焦](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#keep-research-focused)。
* **写作：** Claude Opus 5.6 的写作比 Claude Opus 5.5 更简洁。在极少数情况下，对于法律审查等需要详尽内容的工作，它会过于简略。对于此类工作，请[要求提供完整细节](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#full-detail-in-written-work)。
* **计划：** 在智能体编码中，Claude Opus 5.6 可能会在说明其计划之前就开始调用工具。如果您的用户需要先看到计划，请[要求提供进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#user-facing-progress-updates)。

### API 会将模型的速度添加到系统提示中

API 会在系统提示中添加一条简短说明，告诉 Claude Opus 5.6 其大致的写作速度。模型使用此速度进行粗略的时间估算。对于您交给它的任务，估算通常假定由模型来完成工作。它的计划也可能省略时间线和等待期，例如发布的等待期。如果您需要时间线，请明确要求，并说明由谁来完成工作。

即使您没有发送系统提示，模型也会收到这条说明，并且没有任何请求参数可以关闭它。您无需为这条说明的文本付费，但它会计入上下文窗口以及任何[任务预算](https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets)。模型可能会提及其速度或复述这条说明。

## 新功能

Claude Opus 5.6 可以通过编写代码来构建 3D 场景、模拟和动画讲解。它还可以推理物理部件如何组装和协同工作。

## 功能支持

Claude Opus 5.6 可以读取来自 Claude Sonnet 5.6、Claude Fable 5.2 和 Claude Mythos 5.2 的思考块。Claude Opus 5.5 无法读取这些块。从上述模型之一或从 Claude Opus 5.5 迁移到 Claude Opus 5.6 的对话会[保留其推理](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#switching-models)。

Claude Opus 5.6 具有更高的 [schema 复杂度限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#explicit-limits)。一个请求可以包含 256 个严格工具，而 Claude Opus 5.5 上为 20 个。

使用 `display: "titles"` 时，Claude Opus 5.6 可以流式传输简短的标题，说明它正在处理的内容，以便您的界面显示进度。这些[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)取代了思考摘要，并在 Claude 4 及更高版本的模型上处于 beta 阶段。

## 拒绝和回退

当安全分类器拒绝某个请求时，您会收到带有 `stop_reason: "refusal"` 的正常响应。响应还可以指明[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)。与 Claude Opus 5.5 相比，预计会有以下差异：

* **生物学：** Claude Opus 5.6 可能会拒绝某些 Claude Opus 5.5 会回答的生物学请求。这些拒绝属于 `"bio"` 类别，有益的生命科学工作也可能触发该类别。如果这些拒绝阻碍了您组织在 Claude API 上的工作，请申请 [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)。
* **LLM 开发：** `"frontier_llm"` 拒绝类别涵盖的请求可能涉及有可能加速前沿 AI 开发的工作。在此类别中，对于涉及 [LLM 开发特定方面](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#safeguard-refusals)（例如预训练研究）的请求，Claude Opus 5.6 比 Claude Opus 5.5 拒绝得更多。
* **密码学和数学研究：** 两个模型都可能拒绝旨在破解广泛使用的密码技术的研究。与 Claude Opus 5.5 相比，Claude Opus 5.6 更有可能拒绝可能间接帮助破解此类密码技术的研究。此类研究涵盖[密码学、数学和理论计算机科学](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)，包括一些看似无关的良性工作。所有这些拒绝都属于 `"cryptanalysis"` 类别。
* **有争议的拒绝：** 如果您的应用程序将拒绝情况告知 Claude Opus 5.6 并继续，模型可能会表示该拒绝看起来是错误的。要减少此类表述，请[使用建议的措辞描述拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#after-a-classifier-stop)。

[服务端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)除了可以在 Claude Opus 5 和 Claude Opus 4.8 上重试被拒绝的请求外，还可以在 Claude Opus 5.5 上重试。该功能在[支持它的平台](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability)上处于 beta 阶段。

使用 `fallbacks: "default"` 时，[拒绝的类别决定使用哪个模型](https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide#fallback-models)，并且某些类别没有对应的模型。如果您自行指定回退模型，可以将 `claude-opus-5-5` 添加到列表中。如果您自己编写重试逻辑，处于 beta 阶段的[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)适用于全部三个模型。服务端回退从不重试 `"general_harms"` 或 `"reasoning_extraction"` 拒绝。

## 关于 Claude Opus 5.6 的更多信息

<CardGroup cols={3}>
  <Card title="Claude Opus 5.6" icon="book" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview">
    模型 ID、限制和价格。
  </Card>

  <Card title="为 Claude Opus 5.6 编写提示" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5-6">
    您的提示中需要更改的内容。
  </Card>

  <Card title="Claude Opus 5.6 迁移指南" icon="arrows-left-right" href="https://platform.claude.com/docs/zh-CN/models/opus-5-6/migration-guide">
    您的代码中需要更改的内容。
  </Card>
</CardGroup>
