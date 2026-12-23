---
title: 思考块
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks
description: 响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何将它们发送回去。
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

## 块字段

(See `thinking_block` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#thinking_block).)

* 当 Claude 进行思考时，思考块会首先出现在 `content` 中，位于 `text` 和 `tool_use` 块之前。使用服务器工具时，同一响应中的工具结果之后还可能出现更多思考块。
* 一个响应可以没有思考块，也可以有一个或连续多个思考块。
* 一个块包含推理内容，或者包含一条[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)。
* 无论 `display` 为何值，`thinking` 都可以是空字符串。只要该块带有签名，它仍然有效。

## 摘要

当 `display` 设置为 `"summarized"` 时，`thinking` 包含的是摘要，而不是原始思考内容。

* 摘要由另一个模型编写，思考模型永远不会收到它。
* 摘要保留关键思路。根据模型的不同，它会在 Claude 思考时流式传输，或者[在推理结束后到达](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)。
* 在 Claude Opus 4.6、Claude Sonnet 4.6、Claude Opus 4.5 和 Claude Haiku 4.5 上，开头几行比其余部分更详细。
* 输出令牌按完整的思考内容计算，而不是按摘要计算。[思考定价](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing#how-usage-is-counted)展示了用量字段。

## 签名

`signature` 包含经过加密的完整思考内容。API 使用它来验证该块是由 Claude 编写的，并在后续请求中恢复推理内容。

* 它是不透明的，因此请勿解析它，也不要依赖其长度。
* 对于所有 `display` 值，它都是相同的。
* 它可以跨平台使用。某些模型生成的块只能在生成它们的账户或关联账户中使用，如[保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking)中所述。

## 已隐去的思考块

当部分推理内容出于安全原因被隐去时，API 可能会返回一个 `redacted_thinking` 块，其中包含加密数据而不包含文本。

(See `redacted_thinking_block` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#redacted_thinking_block).)

像发送任何思考块一样将其发送回去。如果代码只保留类型为 `thinking` 的块，就会在没有任何警告的情况下丢弃已隐去的块，从而破坏该轮对话。已隐去的块与 `display: "omitted"` 产生的空 `thinking` 块不同。

## 发送回思考块

将响应的 `content` 原封不动地作为一条助手消息添加到 `messages` 中。

| 情况 | 规则 |
| ----- | ----- |
| 返回工具结果 | 必需。发送当前进行中轮次的每个思考块。 |
| 后续的用户轮次 | 建议。API 会根据模型保留或剥离块，并且只对保留的块计费。 |
| 省略较早轮次的思考 | 在工具循环之外允许，但不适用于位于两个您保留的块之间的块 |
| 编辑、重新排序或丢弃连续块中的一部分 | 400 错误 |
| 向空块添加的文本 | 被忽略 |
| 不含思考块的助手消息 | 在自适应思考下有效，包括来自未进行思考的模型或设置的历史记录 |
| `user` 消息中的思考块 | 400 错误 |
| 思考块上的 `cache_control` | 400 错误 |
| 以思考块结尾的请求 | 400 错误 |
| 被 `max_tokens` 截断的块，其后跟随 `user` 消息 | 接受 |
| 来自其他模型的块 | 发送它们。API 会丢弃该模型无法读取的块，且不收费。自行剥离它们还会导致失去一次[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)。 |

在支持[保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking)的模型上，块还与其之前的系统提示、工具和消息绑定。[思考块的前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#what-counts-as-an-edit)说明了哪些内容算作更改，[哪些模型切换会保留推理](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning)列出了哪些模型可以读取彼此的块。

## 流式传输

思考块以空的 `thinking` 字符串开始，流式传输 `thinking_delta` 事件，发送一个 `signature_delta`，然后关闭。`redacted_thinking` 块会在 `content_block_start` 中完整到达，其后可能跟随一个[估计的令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#showing-progress)。[事件类型](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#event-types)列出了所有事件的顺序。

(See `thinking_delta` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#thinking_delta).)

(See `signature_delta` on `messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages#signature_delta).)

| `display` | `thinking_delta` 事件携带的内容 |
| ----- | ----- |
| `"summarized"` | 摘要文本，在某些模型上它会[在推理结束后到达](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream) |
| `"omitted"` | 空字符串，至少出现在一个事件中 |
| `"updates"` | 进度更新块中的文本，以及推理块中的空字符串 |
| `"titles"` | 每个包含文本的事件中有一个[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles) |

```sse Stream with display summarized wrap
event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"thinking","thinking":"","signature":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Compare both orders, then add tax."}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"signature_delta","signature":"EqQBCgIYAhIM1gbcDa9GJwZA2b..."}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"text","text":""}}
```

* 使用 SDK 的辅助函数构建最终消息，以便每个块都保留其签名。[无需处理事件即可获取最终消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#get-the-final-message-without-handling-events)列出了每种语言对应的辅助函数。
* 思考文本可能会在较小的块之间以较大的块到达，因为流会分批处理内容。
* 空的 `thinking_delta` 可能会出现在同样携带文本的块中，因此它并不意味着该块为空。

## 不进行流式传输的摘要

在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，每个 `thinking` 块的摘要会在该块中的推理结束后到达。没有任何请求设置可以让它在 Claude 思考时流式传输。

如果您使用 `display: "summarized"` 进行流式传输，预计会出现一段没有文本的停顿，然后摘要会在 `thinking_delta` 事件中到达。响应的其余部分照常流式传输，包括[进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates)。

### 在 Claude 思考时显示进度

要显示 Claude 正在处理的内容，请请求[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)来代替摘要。

要显示 Claude 到目前为止思考了多少，请流式传输估计的令牌计数（测试版）。发送 `thinking-token-count-2026-05-13` beta 标头（[如何在云平台上发送它](https://platform.claude.com/docs/zh-CN/api/beta-headers#beta-features-on-other-platforms)）。该标头会向 `thinking_delta` 事件添加一个 `estimated_tokens` 字段：

```sse Output wrap
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"","estimated_tokens":150}}
```

每个值是自上次估计以来推理令牌的近似数量，如果该事件没有估计值则为 `null`。将这些值相加即可得到累计总数。对于计费令牌，请改为读取 `usage`。如果您自行从流中构建块，请考虑到 `redacted_thinking` 块中也会出现这些事件，而这类块没有文本字段。

估计值以不规则的间隔到达，因此停顿并不意味着响应已停滞。在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，任何 display 值都会返回估计值。在其他模型上，除 `"summarized"` 之外的任何值都会返回估计值。

### 避免在 Claude 思考时超时

在 Claude 思考期间，API 会通过不携带文本的事件（例如空的 `thinking_delta` 事件）保持流处于打开状态。如果您的客户端或代理在等待文本时超时，请在每个事件到达时重置其计时器，或提高其超时时间。

如果您使用 LiteLLM 网关，其 OpenAI 格式的路由（例如 `/chat/completions`）会丢弃空事件。这样一来，即使您从不显示摘要，较长的思考也可能导致超时。为避免这种情况，请执行以下操作之一：

* 提高客户端的超时时间。
* 使用 LiteLLM 的 `/v1/messages` 路由。
* 在 LiteLLM 代理上，在其配置文件的 `litellm_settings` 下将 `sse_keepalive_ping_interval_seconds` 设置为 `15`。

### 处理缺失的摘要

[不进行流式传输的摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#summaries-that-dont-stream)会在推理结束后到达。如果拒绝、错误或诸如 `max_tokens` 之类的限制截断了推理，该块就没有摘要。流式和非流式请求都是如此。要处理这些情况，请参阅[停止原因与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/handling-stop-reasons)以及[错误事件](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#error-events)。

即使响应正常结束，摘要也可能缺失，因此请始终考虑到 `thinking` 字段为空的情况。如果该块带有签名，请照常[将其发送回去](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks#send-thinking-blocks-back)。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答之前对问题进行推理，并选择您能看到多少推理内容。
  </Card>

  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考的成本。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的思考块、被截断的回答、丢失的缓存命中，以及与思考块相关的错误。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示哪些内容、成本多少以及需要存储和发送回哪些内容的简短解答。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="思考配置" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration">
    `thinking` 字段、每个模型对每个值的处理方式、显示默认值，以及使用思考时适用的限制。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中如何工作，包括需要发送回的块、轮次中的更改、工具选择以及思考出现的位置。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型保留哪些较早的思考块、思考如何计入上下文窗口，以及哪些因素会使提示缓存失效。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时将其显示出来，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理内容从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>
