---
title: 思考功能故障排查
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting
description: 诊断并修复思考功能故障：配置导致的 400 错误、空的或缺失的思考块、max_tokens 停止以及缓存未命中。
featureMetadata:
  status: stable
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

<Note>
  要了解"zero data retention"（零数据保留），即 ZDR 如何适用于此功能，请参阅 [API 与数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention)。
</Note>

本页涵盖配置思考功能或往返传递思考块（即在后续请求中将返回的思考块发送回去）时出现的故障。第一部分列出了每个模型所支持的思考配置以及它会拒绝的配置。其后的各部分均从您观察到的症状出发，以便您可以将错误消息或意外响应直接对应到其原因和修复方法。要了解思考功能的工作原理，请参阅[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)概述。

## 各模型的思考支持、默认值和被拒绝的配置

大多数思考配置错误都源于请求中的 `thinking.type` 值与模型支持的内容不匹配。在大多数模型上，思考以 `thinking: {type: "adaptive"}` 的形式运行，并且许多模型默认开启思考。一些较早的模型则使用 “extended thinking”（[扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)），这是一种旧版手动模式，配置为 `thinking: {type: "enabled", budget_tokens: N}`。

“Extended thinking”（扩展思考）（`thinking.type: "enabled"` 搭配 `budget_tokens`）在 Claude 4.6 模型上已被弃用（使用它的请求仍会成功）。Claude 4.7 及更高版本的模型不支持它，并会拒绝使用它的请求，返回 400 错误。在支持思考的 Claude 4.5 及更早版本的模型上，扩展思考是唯一可用的思考模式。Claude Mythos Preview 同时支持两种模式。在两种模式均可用的情况下，请改用[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)。

下表列出了每个模型的思考类型、默认值，以及它会以 400 错误拒绝的 `thinking.type` 值。除 Claude Sonnet 5.5 之外的所有模型也都会拒绝 `"between_tools"`。有关每个可接受值的作用，请参阅[配置思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#configuring-thinking)。

| 模型 | 思考类型 | 默认值 | 以 400 拒绝 |
| ----- | ----- | ----- | ----- |
| Claude Fable 5.2 | 仅自适应 | 始终开启 | `"enabled"`、`"disabled"` |
| Claude Mythos 5.2 | 仅自适应 | 始终开启 | `"enabled"`、`"disabled"` |
| Claude Fable 5.1 | 仅自适应 | 始终开启 | `"enabled"`、`"disabled"` |
| Claude Mythos 5.1 | 仅自适应 | 始终开启 | `"enabled"`、`"disabled"` |
| Claude Fable 5 | 仅自适应 | 始终开启 | `"enabled"`、`"disabled"` |
| Claude Mythos 5 | 仅自适应 | 始终开启 | `"enabled"`、`"disabled"` |
| Claude Mythos Preview | 自适应、扩展 | 始终开启 | `"disabled"` |
| Claude Opus 5.5 | 仅自适应 | 始终开启 | `"enabled"`、`"disabled"` |
| Claude Opus 5 | 仅自适应 | 开启 | `"enabled"`、`"disabled"`<sup>2</sup> |
| Claude Opus 4.8 | 仅自适应 | 关闭 | `"enabled"` |
| Claude Opus 4.7 | 仅自适应 | 关闭 | `"enabled"` |
| Claude Sonnet 5.5 | 自适应、`between_tools`<sup>2</sup> | 开启 | `"enabled"`、`"disabled"` |
| Claude Sonnet 5 | 仅自适应 | 开启 | `"enabled"` |
| Claude Haiku 5.5 | 仅自适应 | 开启 | `"enabled"`、`"disabled"`<sup>2</sup> |
| Claude Opus 4.6 | 自适应、扩展（已弃用）<sup>1</sup> | 关闭 | 无 |
| Claude Sonnet 4.6 | 自适应、扩展（已弃用）<sup>1</sup> | 关闭 | 无 |
| Claude Opus 4.5 | 仅扩展 | 关闭 | `"adaptive"` |
| Claude Haiku 4.5 | 仅扩展 | 关闭 | `"adaptive"` |
| Claude Sonnet 4.5 | 仅扩展 | 关闭 | `"adaptive"` |

*<sup>1</sup> `enabled` 和 `budget_tokens` 在这些模型上仍然有效，但已弃用；请改用自适应思考。*\
*<sup>2</sup> 该模型仅在 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 为 `high` 或更低时接受此值。在思考关闭时，[按消息更改 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#error-effort-cannot-change) 可能会返回 400 错误。*

在标记为"始终开启"的模型上无法关闭思考。要在标记为"开启"的模型上关闭思考，请发送 `thinking: {type: "disabled"}`。例外是 Claude Sonnet 5.5，它使用 `thinking: {type: "between_tools"}` 来关闭前置思考（即响应之前的思考）。

Claude Opus 4.1 仅支持扩展思考。有关其可用性，请参阅[模型弃用](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)。

## 400 错误提示不支持 `"thinking.type.enabled"`

请求失败并返回 400 错误，其消息内容为：

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

出现此错误是因为您请求的模型不支持扩展思考（请参阅[各模型配置表](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#rejected-configurations)）。

将请求切换为 `thinking: {type: "adaptive"}`，并使用 `effort` 而非 `budget_tokens` 来控制思考深度。[迁移到自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#migrating-to-adaptive-thinking)详细介绍了转换过程。

## 发送 `thinking: {type: "disabled"}` 后出现 400 错误

错误消息和修复方法取决于模型。

**[思考始终开启的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#rejected-configurations)**（例如 Claude Opus 5.5）会返回此消息：

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

省略 `thinking` (csharp, go: `Thinking`) 字段。要降低成本或延迟，请降低 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 级别。如果您的目标是隐藏思考文本，这些模型已经[默认省略它](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#controlling-thinking-display)。

Claude Mythos Preview 适用相同的修复方法，但其消息为：

```text wrap
"thinking.type.disabled" is not supported for this model. Thinking defaults to adaptive mode when not specified; use "thinking.type.enabled" with "budget_tokens" for extended thinking.
```

**Claude Sonnet 5.5** 在任何 effort 级别下都会返回此消息：

```text wrap
To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.
```

要关闭前置思考，请在 effort 为 `high` 或更低时发送 `thinking: {type: "between_tools"}`。

**Claude Opus 5 和 Claude Haiku 5.5** 在 `xhigh` 或 `max` 时会返回[关于 effort 级别的消息](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#error-effort-thinking-disabled)。请将 effort 降低到 `high` 或更低，或发送 `thinking: {type: "adaptive"}`。

## 400 错误提示不支持 `"thinking.type.between_tools"`

请求失败并返回 400 错误，其消息开头为：

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

省略 `thinking` (csharp, go: `Thinking`) 字段，或发送[您的模型接受的值](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#configuring-thinking)。只有 Claude Sonnet 5.5 接受 `"between_tools"`。

## 400 错误提示禁用思考时不支持某个 effort 级别

请求失败并返回 400 错误，其消息会指出您发送的 effort 级别：

```text wrap
output_config.effort 'xhigh' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.
```

将 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 降低到 `high` 或更低。当您在 Claude Opus 5 和 Claude Haiku 5.5 上使用 `"disabled"`，或在 Claude Sonnet 5.5 上使用 `"between_tools"` 关闭思考时，此限制适用。

要以 `xhigh` 或 `max` 运行，请使用自适应思考：省略 `thinking` (csharp, go: `Thinking`) 字段或发送 `thinking: {type: "adaptive"}`。这就是错误中"enable thinking"的含义。不要发送 `"enabled"`，这些模型会拒绝它。

## 400 错误提示禁用思考时 effort 不能更改

设置了[按消息设置的 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message) 的请求会失败，并返回类似如下的 400 错误：

```text wrap
messages.N: output_config.effort 'low' differs from the 'high' in effect before it; effort cannot change when thinking is disabled on this model. Use effort 'high', or enable thinking.
```

移除 `messages` 中位置 `N` 处的按消息设置的 effort，或将其设置为当前生效的级别。当 `thinking.type` 为 `"disabled"` 或 `"between_tools"` 时，[某些模型无法在对话中途更改 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message#errors)。

要在每个轮次中改变 effort，请使用自适应思考：省略 `thinking` (csharp, go: `Thinking`) 字段或发送 `thinking: {type: "adaptive"}`。这就是错误中"enable thinking"的含义。

## 400 错误提示不支持自适应思考

请求失败并返回 400 错误，消息内容如下：

```text wrap
adaptive thinking is not supported on this model
```

出现此错误是因为该模型仅支持扩展思考（请参阅[各模型配置表](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#rejected-configurations)）。

请改用 `thinking: {type: "enabled", budget_tokens: N}`。有关配置，请参阅[扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)。要使用自适应思考，请[迁移到更新的模型](https://platform.claude.com/docs/zh-CN/about-claude/models/migration-guide)。

## 400 错误提示思考块不能被修改

返回工具结果的请求失败，并返回 400 `invalid_request_error`，其消息包含：

```text wrap
`thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified
```

在多轮对话和工具使用对话中，您会将之前的助手消息发送回 API，包括其 `thinking` 和 `redacted_thinking` 块。API 会验证它们的签名。

此错误可能表示请求中的思考块与 API 返回的内容不匹配。不匹配可能出现在任何助手轮次中，尽管错误消息中写的是"latest"。

请将助手轮次原样回传，包括思考块。有关规则，请参阅[保留思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#preserving-thinking-blocks)；有关各 SDK 中的正确代码，请参阅[工具和多轮工作流中的思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-tool-workflows#two-turn-tool-use-round-trip)中的完整往返示例。

## 400 错误提示思考块签名无效

向[具有保留思考功能的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#outcomes)重放思考块的请求可能会失败，并返回 400 `invalid_request_error`，其消息开头为：

```text wrap
messages.{i}.content.{j}: Invalid `signature` in `thinking` block. The block is bound to a different conversation. Remove the block, or set `thinking.block_binding.prefix_mismatch_behavior` to "drop_block".
```

该块未通过[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#prefix-check)：其之前的 `system` 提示、`tools` 或消息在两次请求之间发生了变化。只要您存储的历史记录中包含该更改，即使修复了代码，该错误也会重复出现。要继续对话，请执行以下操作之一：

* **让 API 丢弃无效的思考。** 在重试请求及之后的每个请求上，发送 `thinking-binding-controls-2026-08-01` beta 标头，并将 `thinking.block_binding.prefix_mismatch_behavior` 设置为 `"drop_block"`。这需要 `thinking: {type: "adaptive"}`，因此如需保持思考关闭，请使用下一个选项。
* **自行移除无效的思考。** 删除错误中指明的块及其之后的所有 `thinking` 和 `redacted_thinking` 块，并在之后的请求中不再包含它们。对于某些历史记录，您需要[删除所有思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#remove-by-hand)。

然后修复根本原因，以免新的对话再遇到该错误。错误消息的其余部分可能会[指出更改的内容](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation#prefix-mismatch-error-details)。原因包括以下几种：

* 某个轮次被编辑、重新排序或删除
* 某个按轮次注入的提醒后来被移除
* `system` 提示或 `tools` 数组被重新构建
* 客户端压缩原样保留了最近的轮次及其思考内容
* 某个[异步工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)在[在令牌阈值处压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold)期间正在运行，之后被编辑或移除（请参阅"异步工具与其他功能"中的[保留的思考](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking)）

对于此类调用，错误来自您的编辑或移除，而不是来自压缩。在摘要之后，Claude 仍会同时收到当时正在运行的调用及其最新结果。请在 `messages` 中保持该调用和该结果原样不变。将该调用之后的结果放在新的块中发送。

为避免这些更改，请保持历史记录仅追加。按照发送和接收时的原样传回之前的轮次，并使用[对话中途系统消息](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages)添加指令，而不是编辑 `system` 或 `tools`。要裁剪历史记录，请使用服务器端的[上下文编辑](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing)或[在令牌阈值处压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold)，它们永远不会导致此错误。如果您使用[按需压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand)，您保留的轮次必须满足[保留的思考的条件](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-thinking-blocks#conditions-for-kept-thinking-to-stay-valid)。

有两个类似的问题并不属于前缀检查失败：

* **签名损坏：** 如果错误消息在 ``Invalid `signature` in `thinking` block`` 之后就结束了，说明签名被截断、修改或以空值发送回来。请按接收时的原样发回签名。`"drop_block"` 设置无法清除此错误。
* **模型无法读取的块：** 在[切换模型](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#switching-models)之后，API 会丢弃此类块，而不会报错。

## 响应中的 thinking 字段为空

响应包含 `thinking` 块，但其 `thinking` 字段为空字符串，只有 `signature` 字段有值。

这在 Claude 4.7 及更高版本的模型和 Claude Mythos Preview 上属于预期行为，这些模型的 [`display` 默认为 `"omitted"`](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#controlling-thinking-display)。要接收文本，请在思考配置中将 `display` (ruby: `display_`; csharp, go: `Display`) 设置为以下值之一：

* `"summarized"` 返回 Claude 推理过程的摘要。
* `"updates"` 处于 beta 阶段，仅返回某些模型在工具调用之间写出的[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#progress-updates)。

`thinking` (csharp, go: `Thinking`) 字段为空的块仍然是完整的：签名中保存着推理内容。当您[发回该轮次](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/change-tools-or-instructions#append-assistant-turns-exactly-as-returned)时，请像处理其他块一样包含该块。

## 某些轮次没有出现思考块

即使已配置思考，某些响应也完全不包含 `thinking` 块。

这在自适应思考中是正常的：当 Claude 判断可以直接回答时，会跳过思考。如需更多思考，请提高 effort 级别或[通过提示进行引导](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-steering-and-cost#tuning-thinking-behavior)。

在接受它的模型上，[强制工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use)（工具选择为 `any` 或 `tool`）也会跳过思考。要让 Claude 先进行思考，请使用 `tool_choice: {"type": "auto"}`，并在提示中说明何时使用该工具。

## 文本输出中出现工具调用或 XML 标签

响应偶尔会将工具调用写入其文本中，而不是发出 `tool_use` 块，或者在其可见文本中包含 `<thinking>` 或其他内部 XML 标签。泄漏的工具调用永远不会运行，并且在智能体循环中，泄漏的文本会保留在对话历史中，因此后续轮次也会受到影响。

这种情况发生在禁用思考的 Claude Opus 5 上，最常见于搜索等大量使用工具的工作负载。指示模型不要思考或不要推理的系统提示规则会加剧标签泄露。

请重新启用思考（默认设置），并改用较低的 `effort` 级别来控制令牌成本。如果您的集成必须保持思考禁用，请应用[在禁用思考的情况下运行](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-engineering/prompting-claude-opus-5#running-with-thinking-disabled)中的提示缓解措施。

## 响应以 `stop_reason: "max_tokens"` 停止

响应以 `stop_reason: "max_tokens"` 结束，通常伴随被截断或缺失的文本块。

出现这种情况是因为思考令牌计入 `max_tokens`，因此较长的思考过程可能会在文本响应完成之前耗尽预算。

请提高 `max_tokens` 以便为思考和文本都留出空间，或降低 `effort` 以使 Claude 在思考上花费更少；请参阅[成本控制](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-steering-and-cost#cost-control)和[思考与上下文窗口](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-and-the-context-window)。

## 更改思考设置后缓存命中率下降

在之前命中缓存的请求上，`cache_read_input_tokens` 降为零。

出现这种情况是因为思考配置和 effort 级别（或其默认值）是缓存提示前缀的一部分，因此更改其中任何一项都会开始一个新的前缀。切换思考模式和更改 `budget_tokens` 会使消息缓存断点失效，更改 effort 值也可能如此。根据模型渲染配置的位置，它们还可能使工具和系统提示断点失效。

请在共享同一对话的请求之间保持思考配置和 effort 级别不变；将参数显式设置为其默认值等同于省略它，不会导致失效。请参阅[思考与提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-and-prompt-caching)。

## 设置 effort 不会改变思考

您更改了 `effort`，但思考频率或深度保持不变。

出现这种情况是因为 effort 仅在自适应模式下是主要的思考调节手段。在仅支持扩展思考的模型上，思考深度由 `budget_tokens` 设置。

请在这些模型上调整 `budget_tokens`，或检查您的模型运行在哪种模式下；请参阅[思考与 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#thinking-and-effort)。在 Claude Opus 4.5（唯一支持 effort 的仅扩展思考模型）上，effort 与预算共同作用；请参阅[预算规则与调优](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#budget-rules-and-tuning)。

## 后续步骤

<CardGroup cols={3}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    概述：什么是思考、如何配置它，以及它如何与工具、缓存和流式传输交互。
  </Card>

  <Card title="错误" icon="book" href="https://platform.claude.com/docs/zh-CN/api/errors">
    完整的错误参考，包括思考配置相关的 400 错误及其确切的服务器消息。
  </Card>

  <Card title="迁移到自适应思考" icon="arrow-right" href="https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking#migrating-to-adaptive-thinking">
    将 `budget_tokens` 请求转换为使用 effort 的自适应思考。
  </Card>
</CardGroup>
