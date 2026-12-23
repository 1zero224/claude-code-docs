---
title: 进度更新参考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates/reference
description: 哪些模型会编写进度更新、这些块位于何处、它们如何进行流式传输，以及如何处理提前停止的响应。
featureMetadata:
  status: beta
  betaHeader: thinking-display-updates-2026-08-18
  zdr:
    eligibility: eligible
    note: Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 在请求正文的 `anthropic_beta` 数组中发送该 beta。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

## 模型

[支持的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates#feature-availability)以 `thinking` 块的形式编写进度更新。其他模型以 `text` 块的形式编写此类说明。

在 Claude Opus 5.6、Claude Sonnet 5.6 和 Claude Sonnet 5.5 上，长于一两句话的说明是进度更新，较短的评论则保持为 `text`。

## 返回文本的设置

这些模型上的默认 `display` 值为 `"omitted"`，这会使进度更新块为空。思考配置中的[Display 取值](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#display-values)列出了每个值返回的文本。

* 使用 `display: "updates"` 和 `thinking-display-updates-2026-08-18` beta 时，每个带有文本的 `thinking` 块都是进度更新。
* 在 Claude Sonnet 5.5 上使用 `type: "between_tools"` 时，无需 beta 也同样如此，并且没有推理块。
* 使用 `display: "summarized"` 时，更新带有文本，且无法将它们与推理区分开来。
* 使用 `display: "titles"` 时，一个更新块最多有一个[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)。

如果没有 beta，`"updates"` 会返回与未知值相同的 400 `invalid_request_error`。要在云平台上发送 beta，请参阅 [Beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)。

## 块的位置

* 更新是一个独立的 `thinking` 块，带有自己的签名。
* 它紧挨在其所引出的 `tool_use` 或 `server_tool_use` 块之前，位于任何推理块之后。
* 每个工具调用之前最多有 1 个更新，并且 Claude 可以跳过其中任何一个。
* 无论是否启用[交错思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/interleaved)，都会出现更新，并且一个响应可以同时包含两者。
* 在任何 `display` 值下，更新块都可能为空。对此不显示任何内容。

```json Response wrap
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EqMBCkYICxIM..."
    },
    {
      "type": "thinking",
      "thinking": "Tokens in auth.py last an hour. Checking whether session.py refreshes them.",
      "signature": "Es8CCkYICxIM..."
    },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "read_file",
      "input": { "path": "session.py" }
    }
  ]
}
```

## 文本与计费

* 文本是说明的摘要，通常为一两句话。不要依赖其长度。
* 您发送回去的块会向 Claude 提供完整的说明。
* 说明按其完整长度计入 `usage.output_tokens`。它不属于 `thinking_tokens`。
* 当 Claude 需要在一轮中显示确切文本（例如代码）时，请为其提供一个向用户发送消息的工具。

## 流式传输

更新以 `thinking_delta` 事件进行流式传输，然后是一个 `signature_delta`，之后工具调用的块才会打开。使用 `"updates"` 时，一旦某个块的某个 delta 带有文本，就将该块视为更新。更新之前暂停几秒钟是正常的。

```sse Stream with display updates wrap
event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"thinking","thinking":"","signature":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"thinking_delta","thinking":"Tokens in auth.py last an hour. Checking whether session.py refreshes them."}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"signature_delta","signature":"Es8CCkYICxIM..."}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: content_block_start
data: {"type":"content_block_start","index":2,"content_block":{"type":"tool_use","id":"toolu_01A09q90qw90lq917835lq9","name":"read_file","input":{}}}
```

## 提前停止的响应

响应可能在工具调用或结果之后不久因 `max_tokens`、`model_context_window_exceeded` 或 `stop_sequence` 而停止。此时其最后一个块可能是代替未完成工作的更新。如果开启了 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases#other-features)（可恢复消息），则不会有此类块。

* 使用 `"updates"` 或 `"summarized"` 时，其文本恰好为 `This part of the response was interrupted before it finished.`使用 `"titles"` 时，为相同的文本后跟一个换行符。使用 `"omitted"` 时，文本为空。
* 要继续，请原样发送回 assistant 消息，并添加一条 `user` 消息，其中针对每个 `tool_use` 块包含一个 `tool_result`。

## Claude 编写更新的频率

在较高的 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（努力程度）下以及在较长的工具调用链中，Claude 编写的更新较少。请在系统提示中要求编写更新，或参照[提醒沉默的智能体发送进度更新](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates)。

## 有关进度更新的更多内容

<CardGroup cols={2}>
  <Card title="进度更新" icon="message" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/progress-updates">
    显示 Claude 在工具调用之间编写的简短说明，并隐藏其推理过程。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="提醒沉默的智能体发送进度更新" icon="message" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates">
    统计静默的工具调用步骤，并发送一条作用于当前轮次的系统消息，要求 Claude 提供更新。
  </Card>
</CardGroup>
