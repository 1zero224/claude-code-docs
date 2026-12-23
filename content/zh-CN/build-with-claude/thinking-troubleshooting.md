---
title: 思考功能故障排查
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting
description: 修复空的或缺失的思考块、被截断的答案、丢失的缓存命中以及与思考块相关的错误。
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
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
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

## thinking 字段为空

在 `thinking` 中将 `display` 设置为 `"summarized"`。许多模型默认使用 `"omitted"`，它返回的思考块只带有签名而没有文本。"思考配置"中的[各模型的 display 默认值](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#display-defaults-by-model)列出了这些模型。使用 `"titles"` 时，只有流式传输请求才会获得[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)，且并非每个块都有标题。

使用 `"summarized"` 时，Claude Opus 5.6 和 Claude Sonnet 5.6 仍可能[返回空块](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#missing-summary)，即使在正常结束的响应中也是如此。请检查停止原因，以确定是[拒绝](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback)还是[输出限制](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#stopped-at-max-tokens)截断了推理。

空块只要带有签名就仍然有效。请像处理其他块一样将其发回。

## 流式传输时思考文本延迟到达

请保持流处于打开状态。在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，[每个摘要都在推理结束后才到达](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)，任何请求设置都无法改变这一点。要在 Claude 思考时显示进度，请流式传输[估计的令牌数](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#showing-progress)，该功能处于 beta 阶段。要显示 Claude 正在处理的内容，请请求[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)（同样处于 beta 阶段）来代替摘要。

## Claude 思考时流超时

在每个事件上重置您的客户端或代理的计时器，或提高其超时时间。"思考块"中的[避免在 Claude 思考时超时](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#avoiding-timeouts)提供了具体步骤。

## 代码在第一个内容块上失败

按 `type` 选择块，并从 `text` 块中读取答案。包含思考的响应以 `thinking` 块开头，因此 `content[0]` 没有 `text` 字段。

## 某些响应没有思考块

如果这些请求需要更多推理，请提高 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。请按可能性从高到低检查以下原因：

* **Claude 不需要思考：** 使用[自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)时，对于可以直接回答的请求，Claude 会跳过思考。没有任何 effort 级别能保证一定出现思考块。
* **该模型默认不思考：** 在某些模型上，思考在您设置 `thinking` 之前处于关闭状态。"思考配置"中的[各模型支持的思考类型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)列出了是哪些模型。
* **您强制了工具调用：** 当 `tool_choice` 设置为 `any` 或指定的工具时，响应会直接以该调用开始。请使用 `auto`，并在提示中说明何时调用该工具。
* **设置在工具循环中发生了更改：** API 可能会为该请求丢弃思考，且不报错。请在轮次之间更改设置。"思考与工具使用"中的[轮次中的更改](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use#changes-during-a-turn)说明了相关规则。

## 智能体在工具调用之间没有任何输出

显示[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)。在会写出进度更新的模型上，工具调用之间的说明会以思考块的形式返回，而这些块默认为空。

## 切换模型后成本上升

降低 effort，并比较切换前后的 `usage.output_tokens_details.thinking_tokens`。Claude 5 及更高版本的模型默认开启思考，而思考按输出计费。为默认关闭思考的模型编写的代码，在这些模型上会为思考付费。

## 响应在答案完成前停止

如果请求需要推理，请提高 `max_tokens`；如果不需要，请降低 effort。`stop_reason` 为 `max_tokens` 表示思考和文本加起来达到了限制。仅够容纳答案的限制，一旦 Claude 对困难的请求进行思考，往往就会太小。

当思考用完了全部 `max_tokens` 时，[Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 可让 Claude 在另一个请求中继续同一段推理。

## SDK 拒绝较大的 `max_tokens` 值

以流式方式发送请求，并使用 SDK 的辅助方法收集最终消息。对于不使用流式传输时可能运行超过 10 分钟的请求，SDK 可能会拒绝。[长请求](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#long-requests)列出了每个 SDK 的阈值。

## 更改设置后缓存命中率下降

在整个对话中保持 `thinking.type` 和顶层 effort 不变。两者都是被缓存提示的一部分，因此更改它们可能导致缓存内容不再匹配。要在中途更改 effort 并保留缓存，请使用[按消息设置 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message)。

## 输出令牌数高于可见文本

读取 `usage.output_tokens_details.thinking_tokens`，查看用于思考的部分。输出令牌计入完整的思考内容，而响应只显示摘要或不显示任何内容。[思考定价](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing#how-usage-is-counted)提供了一个示例。

## Claude 拒绝在答案中写出其推理

请阅读思考摘要，而不是要求在响应文本中给出推理。Claude 可能会拒绝此类请求，并将 `stop_details.category` 设为 `reasoning_extraction`。[拒绝类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories)说明了哪些模型会这样做以及应该如何提出请求。

## 错误

与 `"enabled"` 相关的错误请参阅[扩展思考故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/troubleshooting)，与 `"disabled"` 和 `"between_tools"` 相关的错误请参阅[关闭思考的故障排除](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting)。对于包含 `The block is bound to a different conversation` 的错误，请参阅[修复绑定到其他对话的思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation)。

导致该错误的一个原因是：某个[异步工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)在[在令牌阈值处进行压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold)期间正在运行，而您之后编辑或移除了它。请在 `messages` (csharp, go: `Messages`) 中保持该调用及其最新结果原样不变，并将之后的结果放在新的块中发送。"异步工具与其他功能"中的[保留的思考](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking)说明了相关规则。

这些错误都是 400 `invalid_request_error` 响应。

### 思考块被修改

```text wrap
messages.{i}.content.{j}: `thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified. These blocks must remain as they were in the original response.
```

某个思考块被编辑、重新排序，或从一组连续的块中被删除。它可能位于任何助手轮次中，尽管消息中写的是 `latest`。请将每个助手轮次按返回时的原样发回，包括 `redacted_thinking` 块。

### 签名无效

```text wrap
messages.{i}.content.{j}: Invalid `signature` in `thinking` block
```

签名被截断、修改或以空值发送。请存储完整的签名。使用流式传输时，请用 SDK 的辅助方法构建消息，以保留 `signature_delta` 事件。

### 缺少签名

```text wrap
messages.{i}.content.{j}.thinking.signature: Field required
```

该块在重建时丢失了签名。请发回响应中的原始块。思考块无法手动编写。

### 用户消息中包含思考块

```text wrap
messages.{i}.content: thinking blocks may only be in `assistant` messages
```

某个思考块位于 `user` 消息中。请将该块移回其原本所在的助手消息。

### 思考块上设置了缓存断点

```text wrap
messages.{i}.content.{j}.thinking.cache_control: Extra inputs are not permitted
```

某个思考块上设置了缓存断点。请将 `cache_control` 放在后面的某个块上。其之前的思考会随之一起被缓存。

### 请求以思考结尾

```text wrap
messages.{i}: The final block in an assistant message cannot be `thinking`.
```

请求以一条最后一个块为思考的助手消息结尾，这通常来自被截断的响应。请在其后添加一条 `user` 消息，或移除被截断的消息，并以更高的 `max_tokens` 重新发送请求。

### 不支持自适应思考

```text wrap
adaptive thinking is not supported on this model
```

该模型仅支持已弃用的扩展思考。请迁移到支持自适应思考的模型，或在迁移之前使用[扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)。

### 自适应思考中设置了预算

```text wrap
thinking.adaptive.budget_tokens: Extra inputs are not permitted
```

自适应思考不接受令牌预算。请移除 `budget_tokens` 并设置 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)。

### 不接受的 display 值

```text wrap
thinking.{type}.display: Input should be 'summarized', 'omitted'
```

`display` 值未知，或者该值为 `"updates"` 但请求缺少对应的 beta。请发送列出的值，或为[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)发送 `thinking-display-updates-2026-08-18` beta。值 `"titles"` 需要为[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)发送 `thinking-display-titles-2026-12-01` beta。

## 调试技巧

* **查看 Claude 是否进行了思考：** 在 `content` 中查找 `thinking` 块，并读取 `usage.output_tokens_details.thinking_tokens`。
* **阅读推理内容：** 将 `display` 设置为 `"summarized"` 后重新发送请求，查看 Claude 在哪里误解了提示。
* **检查模型：** 从 [Models API](https://platform.claude.com/docs/zh-CN/models/overview#using-the-models-api) 读取 `capabilities.thinking.types`，查看该模型接受哪些值。
* **寻求帮助：** 将响应的 `request-id` 标头和完整的错误消息发送给支持团队。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答之前对问题进行推理，并选择您能看到多少推理内容。
  </Card>

  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示什么、成本多少以及需要存储和发回什么的简短解答。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、display 默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何将它们发回。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中如何工作，包括需要发回的块、轮次中的更改、工具选择以及思考出现的位置。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型会保留哪些之前的思考块、思考如何计入上下文窗口，以及哪些因素会使提示缓存失效。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时将其显示出来，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它会在工具调用之间进行推理，并在轮次之间保留其推理内容。
  </Card>
</CardGroup>
