---
title: 思考配置
url: https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration
description: thinking 字段、每个模型对每个值的处理方式、display 默认值，以及启用思考时适用的限制。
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

## 请求字段

(See `create.thinking` on `messages/create` in [the API reference](https://platform.claude.com/docs/zh-CN/api/messages/create#create.thinking).)

| `type` | 作用 | 其他字段 |
| ----- | ----- | ----- |
| `"adaptive"` | [自适应思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)。Claude 自行决定是否思考以及思考多少。 | `display`、`block_binding` |
| `"disabled"` | 不思考。请参阅[关闭思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off)。 | 无 |
| `"between_tools"` | 不进行前置思考。返回的进度更新包含文本。 | 无 |
| `"enabled"` | [扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)，已弃用。Claude 根据令牌预算进行思考。 | `budget_tokens`（必填）、`display`、`block_binding` |

`block_binding` 是[保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking)的一部分，需要 `thinking-binding-controls-2026-08-01` beta。[思考块的前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls)列出了它的取值。

## 各模型支持的思考类型

"在 `high` 或更低"表示该请求在 `low`、`medium` 和 `high` effort 下有效，在 `xhigh` 或 `max` 下返回 400 错误。

| 模型 | 无 `thinking` 字段 | `"adaptive"` | `"disabled"` | `"enabled"` |
| ----- | ----- | ----- | ----- | ----- |
| [Fable 5.2](https://platform.claude.com/docs/zh-CN/models/fable-5-2/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Mythos 5.2](https://platform.claude.com/docs/zh-CN/models/mythos-5-2/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Opus 5.6](https://platform.claude.com/docs/zh-CN/models/opus-5-6/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Sonnet 5.6](https://platform.claude.com/docs/zh-CN/models/sonnet-5-6/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Opus 5.5](https://platform.claude.com/docs/zh-CN/models/opus-5-5/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Sonnet 5.5](https://platform.claude.com/docs/zh-CN/models/sonnet-5-5/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Haiku 5.5](https://platform.claude.com/docs/zh-CN/models/haiku-5-5/overview) | 自适应 | 自适应 | 关闭，在 `high` 或更低 | 400 错误 |
| [Fable 5.1](https://platform.claude.com/docs/zh-CN/models/fable-5-1/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Mythos 5.1](https://platform.claude.com/docs/zh-CN/models/mythos-5-1/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Fable 5](https://platform.claude.com/docs/zh-CN/models/fable-5/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| [Mythos 5](https://platform.claude.com/docs/zh-CN/models/mythos-5/overview) | 自适应 | 自适应 | 400 错误 | 400 错误 |
| Mythos Preview | 自适应 | 自适应 | 400 错误 | 扩展 |
| [Opus 5](https://platform.claude.com/docs/zh-CN/models/opus-5/overview) | 自适应 | 自适应 | 关闭，在 `high` 或更低 | 400 错误 |
| [Sonnet 5](https://platform.claude.com/docs/zh-CN/models/sonnet-5/overview) | 自适应 | 自适应 | 关闭 | 400 错误 |
| [Opus 4.8](https://platform.claude.com/docs/zh-CN/models/opus-4-8/overview) | 关闭 | 自适应 | 关闭 | 400 错误 |
| [Opus 4.7](https://platform.claude.com/docs/zh-CN/models/opus-4-7/overview) | 关闭 | 自适应 | 关闭 | 400 错误 |
| [Opus 4.6](https://platform.claude.com/docs/zh-CN/models/opus-4-6/overview) | 关闭 | 自适应 | 关闭 | 扩展，已弃用 |
| [Sonnet 4.6](https://platform.claude.com/docs/zh-CN/models/sonnet-4-6/overview) | 关闭 | 自适应 | 关闭 | 扩展，已弃用 |
| [Opus 4.5](https://platform.claude.com/docs/zh-CN/models/opus-4-5/overview) | 关闭 | 400 错误 | 关闭 | 扩展 |
| [Haiku 4.5](https://platform.claude.com/docs/zh-CN/models/haiku-4-5/overview) | 关闭 | 400 错误 | 关闭 | 扩展 |

只有 Claude Sonnet 5.5 接受 `"between_tools"`，它会在 `high` 或更低 effort 下关闭前置思考。其他所有模型对此都返回 400 错误。

当模型同时接受 `"adaptive"` 和 `"enabled"` 时，请使用 `"adaptive"`。在默认进行思考的模型上，发送 `{"type": "adaptive"}` 与省略该字段在行为和缓存方面完全相同。

要在代码中检查某个模型，请从 Models API 读取 [`capabilities.thinking.types`](https://platform.claude.com/docs/zh-CN/models/overview#using-the-models-api)。请单独读取每个键。受支持的值仍可能因其他原因被拒绝，例如 effort 级别。

## Display 取值

`display` 设置思考块中包含哪些文本。它不会改变 Claude 生成的内容、您的计费或签名，并且您可以在不同请求之间更改它。

| 取值 | 推理块 | 进度更新块 | Beta 标头 |
| ----- | ----- | ----- | ----- |
| `"summarized"` | 摘要文本 | 摘要文本，没有任何内容可将其与推理区分开 | 无 |
| `"omitted"` | 空 | 空 | 无 |
| `"updates"` | 空 | 摘要文本 | `thinking-display-updates-2026-08-18` |
| `"titles"` | 零个或多个[思考标题](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/titles)（如果您使用流式传输） | 最多一个标题 | `thinking-display-titles-2026-12-01` |

* 使用 `"omitted"` 时，流不会发送任何思考文本，因此答案会更早开始。
* 将 `display` 与 `"disabled"` 或 `"between_tools"` 一起使用会返回 400 错误。
* 当 Claude 跳过思考时，无论取值如何，都不会有思考块。
* 普通 Ruby hash 使用 `display:`，而类型化的 Ruby 类将其写作 `display_`。

## 各模型的 Display 默认值

| 默认值 | 模型 |
| ----- | ----- |
| `"omitted"` | Claude Fable 5.2、Claude Mythos 5.2、Claude Opus 5.6、Claude Sonnet 5.6、Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 5.5、Claude Fable 5.1、Claude Mythos 5.1、Claude Fable 5、Claude Mythos 5、Claude Mythos Preview、Claude Opus 5、Claude Sonnet 5、Claude Opus 4.8、Claude Opus 4.7 |
| `"summarized"` | Claude Opus 4.6、Claude Sonnet 4.6、Claude Opus 4.5、Claude Haiku 4.5 |

## 思考与 effort

`thinking` 设置 Claude 是否在思考块中进行思考。[Effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（位于 `output_config.effort`）设置整个响应投入的工作量。

| 目标 | 更改 |
| ----- | ----- |
| 降低成本或延迟 | 降低 effort。它会缩减整个响应，包括思考。 |
| 更频繁或更深入的思考 | 提高 effort，然后[通过提示引导思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive#steer-thinking-from-the-prompt)。 |
| 响应中不包含思考文本 | 将 `display` 设置为 `"omitted"`。 |
| 对输出设置硬性限制 | 设置 `max_tokens`。 |
| 为整个智能体循环设定目标 | 设置[任务预算](https://platform.claude.com/docs/zh-CN/build-with-claude/task-budgets)。 |

## 输出限制

`max_tokens` 同时涵盖思考和文本，Claude 不会超出该限制进行写作。在工具循环中，每个请求都有各自的限制。带有[服务器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/server-tools)的请求可能会多次调用模型，因此其 `usage.output_tokens` 可能高于 `max_tokens`。下表列出了每个模型的最大值，而[扩展输出](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing#extended-output-beta)可在批处理中提高该值。

| Model | Max output tokens | Batches beta ceiling |
| :---- | :---- | :---- |
| Claude Fable 5.2 | 128K | — |
| Claude Mythos 5.2 | 128K | — |
| Claude Fable 5.1 | 128K | — |
| Claude Mythos 5.1 | 128K | — |
| Claude Fable 5 | 128K | — |
| Claude Mythos 5 | 128K | — |
| Claude Mythos Preview | 128K | Not available |
| Claude Opus 5.6 | 128K | Not available |
| Claude Opus 5.5 | 128K | 300K |
| Claude Opus 5 | 128K | 300K |
| Claude Opus 4.8 | 128K | 300K |
| Claude Opus 4.7 | 128K | 300K |
| Claude Opus 4.6 | 128K | 300K |
| Claude Opus 4.5 | 64K | Not available |
| Claude Sonnet 5.6 | 128K | Not available |
| Claude Sonnet 5.5 | 128K | 300K |
| Claude Sonnet 5 | 128K | 300K |
| Claude Sonnet 4.6 | 128K | 300K |
| Claude Haiku 5.5 | 128K | 300K |
| Claude Haiku 4.5 | 64K | Not available |

启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption)（可恢复消息）后，未完成的 `thinking` 块会被排除在 `content` 之外，没有签名，也无法回传。只有令牌可以继续它。

## 长请求

当 Claude 进行思考时，响应时间会更长。思考超过约 32,000 个令牌的请求可能会遇到超时和连接限制，因此请对此类请求使用[批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing)。SDK 也可能在未使用流式传输时拒绝较大的 `max_tokens` 值，尽管 API 本身没有这样的规则。下表列出了每个 SDK 的阈值，[长请求](https://platform.claude.com/docs/zh-CN/api/errors#long-requests)展示了如何从流中获取一条完整消息。

| SDK | 拒绝条件 | 抛出 |
| ----- | ----- | ----- |
| Python | `max_tokens` 超过 21,333 | `ValueError` |
| TypeScript | `max_tokens` 超过 21,333 | `AnthropicError` |
| Go | `MaxTokens` 超过 21,333 | 一个错误 |
| Ruby | `max_tokens` 超过 21,333 | `ArgumentError` |
| Rust | `max_tokens` 超过 21,333 | 一个错误 |
| C#、Java、PHP 和 CLI | 对于 [Claude 模型](https://platform.claude.com/docs/zh-CN/models/overview)中的模型，从不拒绝 | 无。请求会一直运行直到超时 |

## 采样参数

| API 版本 | 模型 | `temperature` | `top_p` | `top_k` |
| ----- | ----- | ----- | ----- | ----- |
| `2026-10-21` | 全部 | 无 | 无 | 无 |
| `2023-06-01` | Claude 4.7 及更高版本模型、Claude Mythos Preview | 仅 1 | 仅 0.99 | 无 |
| `2023-06-01` | Claude Opus 4.6、Claude Sonnet 4.6、Claude Opus 4.5、Claude Haiku 4.5，启用思考时 | 仅 1 | 0.95–1 | 无 |
| `2023-06-01` | 上述四个模型，未启用思考时 | 0–1 | 0–1 | 0 或更大 |

任何其他值都会返回 400 错误。在 Claude 4.7 及更高版本模型上，`top_p` 为 1 会返回该错误，尽管该字段的说明允许 0.99 或更大的值。

同时包含 `temperature` 和 `top_p` 的请求在表中的每个模型上都会返回 400 错误，即使使用默认值也是如此。`top_k` 可以与其中任意一个组合使用。

## 其他请求字段

| 字段 | 启用思考时 |
| ----- | ----- |
| `temperature`、`top_p`、`top_k` | 在 API 版本 `2026-10-21` 中不被接受。对于更早的版本，请参阅[采样参数](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#sampling-parameters)。 |
| 最后一条 `assistant` 消息 | Claude 4.6 及更高版本模型和 Claude Mythos Preview 会拒绝[预填充](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages#putting-words-in-claudes-mouth)。在其他模型上，API 会在关闭思考的情况下处理预填充请求。 |
| `stop_sequences` | 仅在思考之外匹配。Claude 在思考时写出的序列不会结束响应。 |
| `tool_choice` | 请参阅"思考与工具使用"中的[工具选择](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use#tool-choice)。 |
| `output_config.format` | 可用。文本块仅包含 JSON，因此 Claude 在思考中推导出答案。 |
| `context_management` | 关闭思考时，[思考块清除](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing#thinking-block-clearing)会返回 400 错误。 |
| `compaction`，或 `compact_20260112` 编辑 | 摘要调用使用请求的 `thinking`，并受 `max_tokens` 限制。请参阅[按需压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand)和[在令牌阈值处进行压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-threshold)。 |
| `tools` 中的 advisor 工具 | `thinking` 仅适用于执行者。请参阅 [Advisor 工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool)。 |
| `thread` | 对于[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#what-to-send)，除 `display` 和 `block_binding` 外，`thinking` 是固定的。 |
| `fallbacks` | 请参阅[服务器端回退请求](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests)，了解每个回退模型使用的类型。 |
| `cache_control` | 请参阅"思考上下文与缓存"中的[提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching#prompt-caching)。 |

## 其他端点

* **OpenAI SDK 兼容性：**&#x5728;该端点中 `"adaptive"` 会返回 400 错误。[OpenAI SDK 兼容性](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/libraries/openai-sdk#thinking-support)列出了可用的取值。

## Managed Agents

Managed Agents 会设置思考配置，智能体没有 `thinking` 字段。它使用自适应思考，但 Claude 4.5 模型除外，这些模型使用带有固定预算的扩展思考，且您无法更改该预算。会话的 `agent.thinking` 事件表示进度，不携带任何思考文本。

## 更多关于思考的内容

<CardGroup cols={2}>
  <Card title="思考" icon="brain" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking">
    让 Claude 在回答前对问题进行推理，并选择您能看到多少推理内容。
  </Card>

  <Card title="定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/pricing">
    思考令牌如何计费、响应在何处报告它们，以及如何限制思考成本。
  </Card>

  <Card title="故障排查" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的思考块、被截断的答案、丢失的缓存命中，以及与思考块相关的错误。
  </Card>

  <Card title="常见问题" icon="help" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/faq">
    关于思考显示什么、成本多少以及需要存储和回传什么的简短解答。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="思考块" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/blocks">
    响应中的思考块和已隐去的思考块、它们的摘要和签名、它们如何流式传输，以及如何回传它们。
  </Card>

  <Card title="思考与工具使用" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/tool-use">
    思考在工具循环中如何运作，包括需要回传的块、轮次中的变更、工具选择，以及思考出现的位置。
  </Card>

  <Card title="思考上下文与缓存" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/context-and-caching">
    每个模型保留哪些较早的思考块、思考如何计入上下文窗口，以及哪些操作会使提示缓存失效。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="流式传输思考摘要" icon="lightbulb" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/streaming-thinking-summaries">
    在 Claude 的思考摘要到达时将其显示出来，然后显示答案。
  </Card>

  <Card title="构建跨工具调用进行思考的智能体" icon="graduation-cap" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/examples/think-with-tools-across-turns">
    构建一个小型库存智能体，它在工具调用之间进行推理，并将推理从一个轮次保留到下一个轮次。
  </Card>
</CardGroup>
