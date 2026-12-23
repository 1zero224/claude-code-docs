---
title: 服务器端回退响应
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses
description: 发生回退后响应包含哪些内容（包括流式传输和非流式传输两种情况），以及在下一轮中应发回什么。
featureMetadata:
  status: beta
  betaHeader: server-side-fallback-2026-07-01
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
  supportedPlatforms:
    Claude API: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

如果请求启用了 Resumable Messages，则由不同的规则决定哪些块保留在 `content` 中。请参阅 启用 Resumable Messages 时的拒绝与回退中的[服务器端回退规则](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#server-side-fallback)。

## 哪个模型作答

顶层的 `model` 指明生成所返回消息的模型。`usage.iterations` 中的 `fallback_message` 条目是回退模型已运行的信号。

| 轮次 | `fallback` 块 | `usage.iterations` |
| ----- | ----- | ----- |
| 所请求的模型作答 | 无 | 没有 `fallback_message` 条目 |
| 回退模型作答 | 每个拒绝的模型各一个 | 每个拒绝的模型各一个 `message` 条目，然后是 `fallback_message` |
| 所有模型都拒绝 | 每次交接各一个 | 同上，且 `stop_reason` 为 `refusal` |
| 由粘性路由提供服务 | 无 | `fallback_message`，且没有所请求模型的条目 |

运行服务器工具的尝试会有多个条目。

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-4-8",
  "content": [
    {
      "type": "fallback",
      "from": { "model": "claude-fable-5" },
      "to": { "model": "claude-opus-4-8" },
      "trigger": { "type": "refusal", "category": "cyber" }
    },
    {
      "type": "text",
      "text": "Start with bounds checks on every copy into a buffer."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-fable-5",
        "input_tokens": 535,
        "output_tokens": 0,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      },
      {
        "type": "fallback_message",
        "model": "claude-opus-4-8",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

## `fallback` 块

(See `beta_fallback_block` on `beta/messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/messages#beta_fallback_block).)

## 非流式响应

`fallback` 块排在最前，然后是回退模型的内容。如果在生成中途发生拒绝，响应会省略第一个模型的输出，回退模型也会在没有该输出的情况下开始。该输出仍会显示在 `usage.iterations` 中并会计费。

## 流式响应

重试在同一个流上继续，您已经收到的任何内容都不会被撤回。

| 拒绝 | `message_start` 指明 | 后续内容 |
| ----- | ----- | ----- |
| 在任何输出之前 | 回退模型 | `fallback` 块，然后是答案。第一个事件会等到回退尝试开始后才发出 |
| 生成中途 | 所请求的模型 | 打开的块关闭，`fallback` 块到达，回退模型继续生成 |

* `fallback` 块由一个 `content_block_start` 和一个 `content_block_stop` 组成，没有增量（delta）。
* 回退模型仅从第一个模型的 `text` 块继续。其他块保留在 `content` 中，但回退模型不会读取它们。带有 schema 的请求此时可能不会发生回退。请参阅[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use)。
* 在生成中途发生拒绝后，请从最后一个 `fallback` 块的 `to.model` 或最终 `message_delta` 中的 `fallback_message` 条目读取模型。
* `usage.service_tier`、`usage.inference_geo` 和 `usage.speed` 来自 `message_start`，因此它们描述的是打开该流的那次尝试。

## 工具使用

回退模型可以像所请求的模型一样调用工具。

当流中仍有打开的工具使用块时（无论是客户端工具、服务器工具还是 MCP 工具），流中的拒绝不会被重试。拒绝会被返回，且打开的块的输入可能被截断。如[拒绝何时带有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token)所述，它仍可能带有供您自行重试使用的令牌。不带 schema 的非流式请求在此时会被重试。

## 结构化输出和严格工具使用

使用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)或[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)时，您可能会收到拒绝且不再进行后续回退尝试。当所请求的模型或某个回退模型晚于 Claude 5.5 时适用此情况。

以下情况无论是否使用流式传输都适用：

* 拒绝发生在与您的 schema 不匹配的输出之后。如果该输出是工具调用，则拒绝不带有[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)令牌。如果是 JSON 输出，兑换该令牌可能返回 400 错误。如果返回了该错误且没有运行服务器工具，请不带令牌发送请求。如果运行了服务器工具，请将错误返回给您的调用方，因为重试会再次运行该工具并再次计费。
* 所请求的模型接受您的 schema，但 API 无法在回退模型上强制执行它。例如，schema 中包含[不属于 JSON Schema 的关键字](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-keywords)。或者请求超出了该模型的 schema 限制，这些限制[在 Claude 5.5 及更早的模型上更严格](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#complexity-limits)。API 不会预先拒绝此类请求。

以下情况仅在流上适用：

* 拒绝截断了一个严格工具调用。
* 流已经传送了文本，且请求设置了 JSON 输出格式。

如果请求带有 schema，且所请求的模型是 [Claude 5.5 或更早的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models)，则以下规则也适用：

* 仅当您在 `fallbacks` 中列出晚于 Claude 5.5 的模型时，请求才会回退到该模型。该尝试遵循该模型的规则，因此在极少数情况下会以 [`schema_enforcement_failed`](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed) 停止。
* 使用 `fallbacks: "default"` 时，API 会跳过晚于 Claude 5.5 的模型，因此拒绝可能会保持不变。
* 如果您列出了晚于 Claude 5.5 的模型，且请求带有代码执行以外的严格服务器工具，API 会返回 400 错误。

## 不运行回退的情况

在这些情况下，响应是前一个模型的拒绝，后续条目不会运行。

| 原因 | `stop_details.recommended_model` |
| ----- | ----- |
| 回退模型受到速率限制或过载 | 该模型 |
| 值为 0 的工作区速率限制阻止了回退模型 | `null` |
| 默认路由没有适用于该类别的模型 | `null` |
| 流中有打开的工具使用块 | `null` |
| 压缩摘要被拒绝 | `null` |

在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，即使您指定了回退模型，服务器端回退也绝不会重试 `general_harms` 或 `reasoning_extraction` 拒绝。在消息线程上，API [可能会跳过某个回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#fallbacks)。

[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use)列出了带有 schema 的请求的各种情况。

回退模型的 429 或 529 错误不会被返回。在其尝试开始后发生的服务器错误会被返回，与直接请求相同。

## 发回该轮次

请按以下更改发回助手轮次。这些更改仅在流中途发生拒绝后、即最后一个 `fallback` 块之前存在块时才有意义。

| 块 | 在下一轮中 |
| ----- | ----- |
| `fallback` | 保留在其出现的位置 |
| 最后一个 `fallback` 块之后的任何块 | 保留 |
| `text` | 保留 |
| 最后一个 `fallback` 块之前的 `server_tool_use` | 连同其结果一起保留。没有结果时省略 |
| 最后一个 `fallback` 块之前的 `tool_use` | 省略，且不为其发送 `tool_result` |
| 最后一个 `fallback` 块之前的 `thinking`、`redacted_thinking` 或 `connector_text` | 省略 |

* 只有带有 `server-side-fallback` beta 时才接受 `fallback` 块，即使请求未设置 `fallbacks` 也是如此。
* API 使用该块的位置来验证其周围的思考内容。如果请求发送了来自两侧的思考内容，而该块缺失或被移动，则请求会被拒绝。
* `connector_text` 块包含某些响应在工具调用之间的文本。

## 粘性路由

回退模型作答后，该对话中设置了 `fallbacks` 的后续请求会直接发送到该模型。所请求的模型不会运行，也不会计费。

* **匹配：** 请求必须以相同的 `system`、`tools` 和消息开头，并且必须指定相同的模型。
* **条目：** 适用该模型在 `fallbacks` 中条目的设置。
* **范围：** 一个工作区。
* **持续时间：** 自其服务的最近一次请求起约 1 小时。
* **存储：** 对话开头和模型 ID 的哈希值。内容不会被存储。在零数据保留（ZDR）下或使用客户管理的加密密钥时不会记录任何内容，因此这些请求没有粘性路由。
* **线程：** 延续消息线程的请求永远不会启动或使用粘性路由。
* **尽力而为：** 所请求的模型随时可能再次运行，因此您的代码必须处理这两种情况。
* **流：** 路由在流打开之前生效，因此 `message_start` 指明的是回退模型。

## 速率限制

每次运行的尝试都计入其自身模型的限制，包括拒绝的那次尝试。由粘性路由提供服务的轮次仅计入回退模型的限制。被速率限制阻止的尝试不使用令牌，计为一次请求。

## 关于服务器端回退的更多内容

<CardGroup cols={2}>
  <Card title="服务器端回退" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback">
    让 API 在另一个模型上重试被拒绝的请求，并返回一个响应。
  </Card>

  <Card title="服务器端回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    请求的每次尝试如何计费，以及响应在何处报告计费。
  </Card>

  <Card title="服务器端回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    针对未回退的请求、来自意外模型的响应以及 fallbacks 字段错误的修复方法。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="服务器端回退请求" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    fallbacks 字段的规则、每次尝试的设置如何解析，以及它如何与其他功能配合使用。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="使用服务器端回退进行流式响应" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    在文本流式传输时显示文本，标记另一个模型接管的位置，并找出作答的模型。
  </Card>
</CardGroup>
