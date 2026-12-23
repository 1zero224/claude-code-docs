---
title: 回退抵扣兑换
url: https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption
description: 拒绝何时带有抵扣令牌、重试必须匹配哪些内容，以及各模式和平台如何处理。
featureMetadata:
  status: beta
  betaHeader: fallback-credit-2026-07-01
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
    Amazon Bedrock:
      availability: beta
      note: 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed):
      availability: beta
      note: 在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，该令牌绑定到您的调用方身份（没有工作区）。
    Microsoft Foundry: beta
---

## Beta 版本

在可能被拒绝的请求上发送其中一个，并在重试时发送其中一个。两者不必相同。结果为 `usage.fallback_credit` 对象。

| Beta | 拒绝时的令牌字段 | 对象形式和结果 |
| ----- | ----- | ----- |
| `fallback-credit-2026-07-01` | 是 | 是 |
| `fallback-credit-2026-06-01` | 是 | 否 |
| `server-side-fallback-2026-07-01` | 是 | 否 |
| `server-side-fallback-2026-06-01` | 是 | 否 |

Amazon Bedrock 和 Claude Models on Google Cloud (Google managed) 对 `server-side-fallback-2026-07-01` 返回 400 错误。

## 拒绝何时带有令牌

只有在以下所有条件都成立时，`stop_details.fallback_credit_token` 才有值。否则，它和 `fallback_has_prefill_claim` 均为 `null`。

* 模型支持[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit#feature-availability)。
* 请求从缓存中读取了令牌，或产生了可由另一个模型继续的输出。
* 请求不属于批处理。
* 拒绝并非发生在与您的 schema 不匹配的工具调用之后，如[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use)所述。
* 请求未开启 `resumption`。如果开启了，请[在另一个模型上恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#retry-on-another-model)。

在流式传输中，这两个字段都在最后的 `message_delta` 中到达。仅来自部分输出的令牌可让重试继续响应，但不抵扣任何费用。同样被拒绝的重试可以返回一个新令牌。

## 令牌字段

(See `create.fallback_credit_token` on `beta/messages/create` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/messages/create#create.fallback_credit_token).)

## 重试形式

(See `beta_refusal_stop_details.fallback_has_prefill_claim` on `beta/messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/messages#beta_refusal_stop_details.fallback_has_prefill_claim).)

* 值为 `true` 时，未更改的请求也可以兑换，除非在拒绝之前运行了服务器工具或 MCP 工具。
* `output_format` 也代表 `output_config.format`，强制的 `tool_choice` 类型为 `any` 或 `tool`。
* 当令牌有值时，该字段可能缺失。[云平台](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#cloud-platforms)说明了在哪些情况下会缺失，以及应发送哪种形式。
* 仅当部分输出以服务器工具或 MCP 工具结果结束时，继续的响应才会保持思考开启。否则，模型会直接继续文本。

### 要发回的内容

当令牌可以继续响应时，`content` 仅包含模型的输出，解释位于 `stop_details.explanation` 中。请按顺序进行以下更改：

1. 删除每个没有 `tool_result` 的客户端 `tool_use` 块。
2. 删除来自先前服务器端回退的 `fallback` 块。若要保留它，请发送 `server-side-fallback` beta，该块需要此 beta。
3. 如果最后一个块是 `text`，请删除其末尾的空白字符。

## 必须匹配的字段

API 比较的是解析后的请求，因此键的顺序和空白字符无关紧要。

| 规则 | 字段 |
| ----- | ----- |
| 必须匹配 | `system`、`messages`、`tools`、`tool_choice`、`thinking`、`cache_control`、`output_config`、`mcp_servers`、`context_management` 和 `container` |
| 可以更改 | `model`、`max_tokens`、`stop_sequences`、`stream`、`metadata`、`service_tier` |
| 可以删除，不能添加 | `speed: "fast"`。仅当回退模型支持快速模式时才能保留 |
| 必须删除 | `fallbacks` |

* 不要删除先前轮次中的 `thinking`、`redacted_thinking` 或 `connector_text` 块。API 会处理它们。
* 在 Claude API、Claude Platform on AWS 和 Microsoft Foundry 上，重试可以更改、添加或删除顶层的 `output_config.effort`，除非令牌来自消息线程，或者重试还必须删除 `thinking` 或 `output_config.task_budget`。
* 如果被拒绝的请求省略了 `thinking`，重试可以发送 `{"type": "disabled"}`，除非它还根据下一条规则省略了某个字段。
* 来自带有 `server-side-fallback-2026-07-01` 的请求的令牌，还允许重试在回退模型拒绝 `thinking`、`output_config.effort` 或 `output_config.task_budget` 的值时省略该字段。请删除该字段，不要替换为其他值。
* 对于任何其他令牌，除 effort 和 speed 外，回退模型拒绝的设置将导致没有有效的重试。请在不带令牌的情况下重试。

### 必须匹配的 Beta

在两个请求上发送相同的 beta。不要因为模型而添加或删除某个 beta。以下各项除外：

* `server-side-fallback` 和 `fallback-credit` beta。重试仍需要其中之一。
* Claude API 上的 `fast-mode-2026-02-01`。在 Claude Models on Google Cloud (Google managed) 上，重试必须省略它。
* `thinking-binding-controls-2026-08-01`，但 Amazon Bedrock 和 Claude Models on Google Cloud (Google managed) 上除外。

`context-1m-2025-08-07` 对上下文窗口为 1M 令牌的模型没有影响，因此请在两个请求上都省略它。

## 兑换模式

|  | `strict` | `best_effort` |
| ----- | ----- | ----- |
| 令牌检查失败 | 400 错误，不计费 | 按正常价格处理重试 |
| 兑换不可用 | 529 错误 | 按正常价格处理重试 |
| 令牌必须继续响应，但重试未继续 | 400 错误 | 会处理，因此服务器工具会再次运行并再次计费 |
| 继续的响应，但其令牌检查失败 | 400 错误 | 在拒绝预填充的模型上返回 400 错误 |

除了 `mode` 所列的两种失败之外，对于无法继续的请求发送继续的响应，在两种模式下都会返回 400 错误。

## 结果

(See `beta_fallback_credit_usage` on `beta/messages` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/messages#beta_fallback_credit_usage).)

在流式传输中，该对象在 `message_start` 中到达，并在最后的 `message_delta` 中再次到达。它仅描述该响应。

| `reason` | 含义 | 在 5 分钟内兑换的方法 |
| ----- | ----- | ----- |
| `body_mismatch` | 某个字段、消息或 beta 与被拒绝的请求不同 | 恢复它，或删除您添加的助手消息 |
| `variant_fields_present` | 回退模型不接受某些设置 | 删除 `remove_to_redeem` 中的字段 |
| `continuation_only` | 服务器工具已运行，而重试未继续响应 | 添加被拒绝的 `content` |
| `invalid_target_model` | 该模型不是此次拒绝所允许的回退模型 | 使用[允许的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models) |
| `wrong_organization`、`wrong_workspace`、`wrong_platform` | 令牌是在其他地方签发的 | 从产生拒绝的地方重试 |
| `temporarily_unavailable` | 无法检查令牌 | 再次发送相同的请求 |
| `expired` | 已超过 5 分钟，或单次使用的令牌无法使用 | 无法兑换 |
| `reprice_unavailable`、`not_enabled` | 请求已处理但未抵扣额度。这两项在任一模式下都会出现 | 无需更改 |
| `continuation_excluded` | 不会返回，因为这种情况在两种模式下都是 400 错误 | 无需处理 |

## 范围和有效期

| 限制 | 值 | 达到限制时 |
| ----- | ----- | ----- |
| 有效期 | 自拒绝起 5 分钟 | 400 错误，或 `expired` |
| 范围 | 收到拒绝的组织和工作区 | 400 错误，或 `wrong_organization` 或 `wrong_workspace` |
| 使用次数 | 有效期内不限次数。来自消息线程的令牌为 1 次 | 400 错误，或 `expired` |

在消息线程之外，令牌是无状态的：API 不存储有关它的任何信息。没有端点可以读取或撤销令牌。令牌计数会拒绝该字段。

## 消息线程

使用[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)时，被拒绝的请求会返回一个单次使用的令牌。请使用创建线程或不使用线程的请求进行重试。发送完整的对话，以及当时生效的 `system` 和 `tools`。继续请求无法兑换令牌。超时等失败可能会在不提示的情况下用掉令牌。

## 云平台

| 平台 | 差异 |
| ----- | ----- |
| Amazon Bedrock | 令牌绑定到您的调用方身份，并且只能通过未更改的请求兑换 |
| Claude Models on Google Cloud (Google managed) | 令牌绑定到您的调用方身份，并且只能通过未更改的请求兑换 |
| Microsoft Foundry | 令牌绑定到组织和工作区，与 Claude API 相同 |

在这些平台上，当令牌有值时，`fallback_has_prefill_claim` 可能缺失。在 Microsoft Foundry 上，请先尝试继续响应，然后再发送未更改的请求。在另外两个平台上，请发送未更改的请求。来自 Amazon Bedrock 或 Claude Models on Google Cloud (Google managed) 的令牌只能在签发它的平台上兑换。

## 关于回退抵扣的更多内容

<CardGroup cols={2}>
  <Card title="回退抵扣" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit">
    在另一个模型上重试被拒绝的请求，而无需为缓存对话支付两次费用。
  </Card>

  <Card title="回退抵扣定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/pricing">
    抵扣从重试账单中扣除的费用，以及响应中显示它的位置。
  </Card>

  <Card title="回退抵扣故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/troubleshooting">
    针对令牌缺失、抵扣未生效以及重试可能返回的各种错误的解决方法。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="从被拒绝的回退抵扣重试中恢复" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    当 API 拒绝抵扣令牌时，逐步改用更简单的重试方式，而不会让服务器工具运行两次。
  </Card>
</CardGroup>
