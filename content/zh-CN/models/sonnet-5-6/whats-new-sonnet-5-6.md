---
title: Claude Sonnet 5.6 的新功能
url: https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6
description: 从 Claude Sonnet 5.5 到 Claude Sonnet 5.6 的变化：破坏性变更、行为差异、功能支持和拒绝。
---

让 Claude 检查哪些内容会出问题

```text
/claude-api 列出迁移到 claude-sonnet-5-6 时会出问题的内容。不要编辑代码。
```

Claude Sonnet 5.6 为范围明确的编码、智能体和企业工作负载提供了速度与智能的最佳组合。它[默认使用 `medium` effort](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#the-default-effort-is-medium)，而 Claude Sonnet 5.5 默认使用 `high`。

以下变化可能会破坏为 Claude Sonnet 5.5 编写的代码：

* [无法禁用思考](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#thinking-cant-be-disabled)
* [响应可能以思考块开头](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#responses-can-start-with-thinking-blocks)
* [编辑之前的轮次默认会返回错误](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#editing-earlier-turns)
* [结构化输出针对罕见的 schema 不匹配情况新增了停止原因](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#schema-checks)
* [大多数非标准 schema 关键字会返回错误](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#schema-keywords)
* [计算机使用需要工具集](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#computer-use-toolset)
* [Advisor 工具接受的顾问模型更少](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#advisor-tool)
* [部分 MCP 服务器名称会返回错误](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#mcp-server-names)
* [扩展批处理输出不可用](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/whats-new-sonnet-5-6#extended-batch-output)

要更新您的代码，请遵循 [Claude Sonnet 5.6 迁移指南](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide)。如果您使用云平台，请先查看您的[平台的模型 ID 和设置](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#use-the-claude-sonnet-5-6-model-id)。

## 破坏性变更

### 无法禁用思考

Claude Sonnet 5.6 在每个请求中都使用 “adaptive thinking”（[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)）运行。在 Claude Sonnet 5.5 上关闭思考的设置 `thinking: {"type": "between_tools"}` 会返回 400 错误。错误消息以下面这句话开头：

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

如果您的代码在关闭思考的情况下运行，请查看[针对您用例的建议](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-off-use-cases)。然后，[改用 `low` effort 的自适应思考](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#turn-off-up-front-thinking)。要使用自适应思考，请省略 `thinking` (csharp, go: `Thinking`) 字段或发送 `thinking: {"type": "adaptive"}`。

### 响应可能以思考块开头

在您改用自适应思考后，原先在关闭思考情况下运行的代码仍可能出问题，且不会产生 API 错误。在 Claude Sonnet 5.6 上，响应可能以 `thinking` 块开头，并且思考会计入 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`)。模型的[工具调用之间的进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)默认返回为空。

要处理这些变化，请[更新您读取响应的方式](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#thinking-in-responses)。

### 编辑之前的轮次默认会返回错误

当您将思考块发回时，API 会检查其之前的系统提示、工具和消息是否未发生更改。在 Claude Sonnet 5.6 上，未通过此检查的 Messages API 请求默认会返回 [“bound to a different conversation” 400 错误](https://platform.claude.com/docs/zh-CN/api/errors#thinking-block-conversation-mismatch)。在历史记录中遗漏空的思考块可能导致检查失败，MCP 服务器工具列表的变化也可能导致检查失败。

同样的请求在 Claude Sonnet 5.5 上可能会成功，因此在切换之前，请[检查您的代码是否编辑了之前的轮次](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#keep-earlier-turns-unchanged)。如果本页上的其他修复会更改您的工具，请在新对话中应用它。

### 结构化输出针对罕见的 schema 不匹配情况新增了停止原因

与您的 schema 不匹配的响应可能带有 `schema_enforcement_failed` 停止原因，而 Claude Sonnet 5.5 不会返回该停止原因。Amazon Bedrock 则会返回错误。这适用于[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)和[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)。要了解更多信息，请参阅[结构化输出故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed)。

在解析 JSON 或运行严格工具调用之前，请[检查停止原因并处理失败情况](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-checks)。

### 大多数非标准 schema 关键字会返回错误

使用结构化输出或严格工具使用时，对于大多数不属于 JSON Schema 的关键字，Claude Sonnet 5.6 会返回 400 错误。请[移除或替换非标准关键字](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#schema-keywords)，例如 `nullable`，即使 Claude Sonnet 5.5 接受它们。

### 计算机使用需要工具集

对于 `computer_20251124` 工具，Claude Sonnet 5.6 会返回 400 错误，而 Claude Sonnet 5.5 在 Amazon Bedrock 上接受该工具。如果您使用该工具，请[改用 `computer_toolset_20260801` 工具集](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#computer-use-toolset)并更新您的智能体循环。

### Advisor 工具接受的顾问模型更少

使用处于 beta 阶段的 [Advisor 工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool)时，如果顾问模型是 Claude Sonnet 5.5，Claude Sonnet 5.6 会返回 400 错误。如果您使用该顾问模型，请[切换到受支持的顾问模型](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#advisor-tool)，例如 Claude Sonnet 5.6 本身。

### 部分 MCP 服务器名称会返回错误

使用 [MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)时，对于某些 Claude Sonnet 5.5 接受的服务器名称，Claude Sonnet 5.6 会返回 400 错误。例如，`localhost:8080` 会失败，因为它包含冒号。由 ASCII 字母、数字、连字符和下划线组成的短名称无需更改。请测试任何其他名称，并[在 API 拒绝时重命名服务器](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#mcp-server-names)。

### 扩展批处理输出不可用

在 Claude Sonnet 5.5 上，`output-300k-2026-03-24` beta 标头[会提高批处理请求的输出限制](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing#extended-output-beta)。该标头对 Claude Sonnet 5.6 无效，因此 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 超过标准限制的请求会返回错误。如果您发送了该标头，请[将批处理输出保持在标准限制内](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#extended-batch-output)。

## 行为差异

即使 API 未返回错误，这些差异也可能影响您的应用程序：

* **Effort：**&#x9ED8;认的 [effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#effort-levels)在 Claude Sonnet 5.5 上为 `high`，在 Claude Sonnet 5.6 上为 `medium`。要保持 `high`，请显式设置。同一级别在不同模型上并不代表相同的思考量，因此请[在您自己的任务上测试多个级别](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#recommended-changes)。
* **思考摘要：**&#x4F7F;用 `display: "summarized"` 时，Claude Sonnet 5.5 会在推理过程中以流式传输方式发送每个摘要。Claude Sonnet 5.6 在推理结束后才返回每个摘要，而响应的其余部分仍以流式方式传输。如果您使用流式传输，请更新您的客户端，以便在等待期间[显示进度并避免超时](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)。
* **模型切换：**&#x43;laude Sonnet 5.5 的思考块可以延续到[其他若干模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning)。Claude Sonnet 5.6 的思考块仅能延续到 Claude Opus 5.6，因此 API 会在发往其他模型的请求中丢弃它们。请[继续发送完整的历史记录](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#switching-models)，以便在您切换回来时 Claude Sonnet 5.6 能读取其思考块。
* **上下文编辑：**&#x6B64; beta 功能可以从对话中[清除旧的工具结果](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing)。Claude Sonnet 5.5 会先收到警告，Claude Sonnet 5.6 则不会，因此请[检查您的智能体是否及时保存了所需的结果](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#context-editing-warning)。

### API 会将模型的速度添加到系统提示中

API 会在系统提示中添加一条简短说明，告知 Claude Sonnet 5.6 其大致的写作速度。模型使用此速度进行粗略的时间估算。对于您交给它的任务，估算通常假定由模型完成工作。它的计划也可能省略时间线和等待期，例如发布所需的时间。如果您需要时间线，请明确要求并说明由谁来完成工作。

即使您未发送系统提示，模型也会收到该说明，并且没有任何请求参数可以将其关闭。该说明的文本不会向您计费，但它会计入 “context window”（上下文窗口）以及任何[任务预算](https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets)。模型可能会提及其速度或复述该说明。

## 功能支持

推理可以从更多模型延续过来。Claude Sonnet 5.6 能读取来自 Claude Opus 5.5 和 Claude Opus 5 的思考块，而 Claude Sonnet 5.5 无法读取这些思考块。从这两个 Opus 模型之一或从 Claude Sonnet 5.5 迁移到 Claude Sonnet 5.6 的对话会[保留其推理](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#switching-models)。从 Claude Opus 5.6 迁移过来的对话则不会。

Claude Sonnet 5.6 具有更高的 [schema 复杂度限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#explicit-limits)。一个请求可以包含 256 个严格工具，而 Claude Sonnet 5.5 上为 20 个。

使用 `display: "titles"` 时，Claude Sonnet 5.6 可以流式传输简短的标题，说明它正在处理的内容，以便您的界面显示进度。这些[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)取代了思考摘要，并在 Claude 4 及更高版本的模型上处于 beta 阶段。

## 拒绝和回退

当安全分类器拒绝某个请求时，您会收到一个带有 `stop_reason: "refusal"` 的正常响应。该响应还可能指明一个[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)。与 Claude Sonnet 5.5 相比，预计会有以下差异：

* **生物学：**&#x43;laude Sonnet 5.6 可能比 Claude Sonnet 5.5 拒绝更多的生物学请求。这些拒绝的类别为 `"bio"`，有益的生命科学工作也可能触发此类拒绝。如果它们阻碍了您组织在 Claude API 上的工作，请申请加入 [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)。

* **密码学和数学研究：**&#x43;laude Sonnet 5.6 的安全防护措施可能会拒绝旨在破解现实系统中部署的广泛使用的密码技术（包括旧版或已弃用的方案）的研究。

  这些安全防护措施还可能拒绝可能间接有助于破解已部署密码系统的[密码学、数学和理论计算机科学领域的其他研究](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#math-research-refusals)。这包括一些看似与密码学无关的良性研究。所有这些拒绝的类别均为 `"cryptanalysis"`，而 Claude Sonnet 5.5 不会返回该类别。

[服务端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)除了可以在 Claude Sonnet 5 上重试被拒绝的请求外，还可以在 Claude Sonnet 5.5 上重试。该功能在[支持它的平台](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback#feature-availability)上处于 beta 阶段。

使用 `fallbacks: "default"` 时，[由拒绝的类别决定模型](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide#safety-classifiers-and-fallback)，并且某些类别没有对应的模型。Claude Sonnet 5.6 为 `"bio"` 和 `"cryptanalysis"` 拒绝提供了默认设置，它们会转到 Claude Sonnet 5.5。如果您指定自己的回退模型，可以将 `claude-sonnet-5-5` 添加到列表中。这两种设置都不会重试 `"general_harms"` 或 `"reasoning_extraction"` 拒绝。

## 关于 Claude Sonnet 5.6 的更多信息

<CardGroup cols={3}>
  <Card title="Claude Sonnet 5.6" icon="book" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview">
    模型 ID、限制和价格。
  </Card>

  <Card title="为 Claude Sonnet 5.6 编写提示" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6">
    您的提示中需要更改的内容。
  </Card>

  <Card title="Claude Sonnet 5.6 迁移指南" icon="arrows-left-right" href="https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/migration-guide">
    您的代码中需要更改的内容。
  </Card>
</CardGroup>
