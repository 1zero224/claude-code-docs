---
title: 客户端回退参考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference
description: 各 SDK 中中间件的名称和选项、其重试规则，以及它在不同语言之间的差异。
featureMetadata:
  status: beta
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-haiku-5-5
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock: beta
    Amazon Bedrock (bedrock-runtime): beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

## 名称

| SDK | 中间件 | 状态 | 传递状态的方式 |
| ----- | ----- | ----- | ----- |
| Python | `BetaRefusalFallbackMiddleware` | `BetaFallbackState()` | `with state:` |
| TypeScript | `betaRefusalFallbackMiddleware()` | `new BetaFallbackState()` | `fallbackState` 请求选项 |
| C# | `BetaRefusalFallbackHandler` | `BetaFallbackState.Create()` | `using (state.Use())` |
| Go | `betafallback.BetaRefusalFallbackMiddleware()` | `&betafallback.BetaFallbackState{}` | `betafallback.WithBetaFallbackState(state)` |
| Java | `BetaRefusalFallbackInterceptor` | `BetaFallbackState.create()` | `RequestOptions.builder().fallbackState(state)` |
| PHP | `RefusalFallbackMiddleware` | `new BetaFallbackState()` | `fallbackState` 请求选项或构造函数的 `state` |
| Ruby | `Anthropic::BetaRefusalFallbackMiddleware` | `Anthropic::BetaFallbackState.new` | `request_options: {fallback_state: state}` |

Rust SDK 和 `ant` CLI 没有该中间件。

## 选项

| 选项 | SDK | 默认值 | 描述 |
| ----- | ----- | ----- | ----- |
| 回退列表 | 全部 | 无 | 形式为 [`fallbacks` 条目](https://platform.claude.com/docs/zh-CN/api/beta/messages/create#create.fallbacks)的条目，按顺序尝试。空列表会关闭中间件 |
| `betas` | Python、TypeScript、C#、Java、Ruby | `fallback-credit-2026-07-01` | 添加到中间件处理的每个请求中的 beta。空列表则不发送任何 beta，此时拒绝将不带抵扣令牌 |
| `onError` | TypeScript | 记录错误 | 当流式传输的拒绝到达您的代码时调用，`kind` 设置为 `no_credit_token`、`chain_exhausted` 或 `request_failed` |
| `onFallback` | PHP | 无 | 在每次重试之前调用，参数为被拒绝的消息、条目及其索引 |

Go 和 PHP SDK 始终发送 `fallback-credit-2026-07-01`。

## 它处理的请求

* 它处理通过 beta 命名空间发起的创建消息调用，无论是否使用流式传输（streaming）。其他调用会原样通过。适用于 Amazon Bedrock（`bedrock-mantle`）和 Microsoft Foundry 的 PHP 客户端没有 beta 命名空间，因此在这些情况下请自行编写重试逻辑。
* 它仅在 `stop_reason: "refusal"` 时重试，适用于任何类别。第一个请求上的错误会照常返回。
* 设置了 `fallbacks` 的请求会在发送任何内容之前引发 SDK 错误。
* 重试只会经过在此中间件之后注册的中间件。请将其注册在客户端上，使其在云平台的客户端改写请求之前获得该请求。

## 条目

每次重试都从您的原始请求开始，并应用一个条目。条目之间从不相互叠加。

| 在条目中 | 在重试中 |
| ----- | ----- |
| 有值的字段 | 替换请求中的值 |
| 设置为 `null` 的字段 | 被移除 |
| 省略的字段 | 使用请求中的值 |
| `output_config` | 对每个子字段适用同样的三条规则 |

* 列表没有长度限制，并且可以指定任何模型。[允许的回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)之外的模型会按正常价格回答，不享受抵扣。
* 中间件不会为回退模型调整设置，因此不受支持的 effort 级别或 `speed` 会返回该模型的 400 错误。请在条目上设置它们。
* `thinking: {"type": "between_tools"}` 是例外。它会以 `disabled` 发送，除非条目自身的 `thinking` [适用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#streaming)。
* 省略 `thinking` 的请求会获得回退模型的默认值，在 Claude Opus 4.8 上为不思考。要保留思考，请在请求中发送 `{"type": "adaptive"}`。
* 抵扣令牌以 `mode: "best_effort"` 发送，因此令牌失败不会导致重试失败。

## 非流式传输

中间件会重试每一次拒绝，无论是否带有令牌。您获得的消息以每次交接对应的一个 `fallback` 块开头，其 `usage` 为最后一个请求的用量。当列表用尽时，您会获得未经修改的最后一次拒绝。

| 当重试返回错误时 | SDK |
| ----- | ----- |
| 引发该错误 | Python、TypeScript、Java |
| 引发该错误。发生 400 错误后，带有令牌的重试会先在不带令牌的情况下再发送一次 | Go、PHP |
| 运行下一个条目，并引发最后一个条目的错误。发生 400 错误后，带有令牌且条目包含 `model` 以外字段的重试会先在不带令牌的情况下再发送一次 | C# |
| 运行下一个条目，如果最后一个条目失败，您会获得该拒绝 | Ruby |

PHP SDK 仅为携带令牌的重试添加 `fallback` 块，并且此时还会填充 `usage.iterations`。

## 流式传输

中间件会将回退模型的事件添加到已打开的流中：一个 `message_start`、每次交接时的一个 `fallback` 块，以及最终 `message_delta` 中的 `usage.iterations`。当拒绝允许时，回退模型会接续部分输出。如果 API 拒绝这种形式，中间件会在不使用该形式的情况下发送一次重试。

| 情况 | Python、Go、PHP | TypeScript、C#、Java、Ruby |
| ----- | ----- | ----- |
| 带有抵扣令牌的拒绝 | 重试 | 重试 |
| 无令牌且发生在任何输出之前的拒绝 | 重试 | 返回给您 |
| 无令牌且发生在中途的拒绝 | 返回给您 | 返回给您 |
| 适用的条目字段 | 全部 | 仅 `model` 和 `speed` |

[拒绝何时带有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token)列出了相关条件。失败的回退请求会被跳过，令牌会转到下一个条目。如果每个条目都失败，您会获得该拒绝。

## 历史记录

中间件在发送请求之前会从历史记录中移除 `fallback` 块，因此您可以原样存储响应。没有中间件的客户端会按原样发送它们，此时 API 需要 `server-side-fallback` beta。

| SDK | 从包含 `fallback` 块的轮次中移除的其他块 |
| ----- | ----- |
| C#、Go、Java | 最后一个 `fallback` 块之前的：thinking 块、`connector_text`、每个 `tool_use`，以及每个没有结果的 `server_tool_use` |
| Python、TypeScript、Ruby | 无。在流中途发生回退后，请自行[省略这些块](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#send-the-turn-back) |
| PHP | 流式请求中未得到回应的 `tool_use` 块。请自行省略其他块 |

其他轮次中的思考块会原样通过，API 会丢弃回退模型无法读取的思考块，具体见[哪些模型切换会保留推理](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning)中的列表。

## 消息线程

中间件会更改 `model` 并保留 `thread`。[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)只保持一个模型，因此继续请求的重试会以 `thread_fingerprint_mismatch` 失败。请在不带 `thread` 的情况下发送请求。[工具运行器](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner)默认使用线程，因此请[关闭线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#sdk-helper-more)。

## 状态

* 状态保存接管的条目的位置。共享该状态的请求从该条目开始。
* 为每个对话或任何应一起变动的更大范围使用一个状态。
* 如果没有状态，每个请求都从您请求的模型开始。除 Go 外的每个 SDK 都会记录一条警告。
* 状态存储在内存中。要跨进程保留它，请存储其索引并在新状态上设置该索引。在 Python、TypeScript、PHP 和 Ruby 中为 `index`，在 C# 中为 `Index`，在 Go 中为 `Index()` 和 `SetIndex()`，在 Java 中为 `index()`。
* 索引是一个位置，因此将状态用于更短的列表会引发错误。

## 有关客户端回退的更多内容

<CardGroup cols={2}>
  <Card title="客户端回退" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback">
    让 SDK 在您列出的模型上重试被拒绝的请求。
  </Card>

  <Card title="客户端回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting">
    针对中间件未重试的拒绝以及重试时出现的错误的修复方法。
  </Card>
</CardGroup>
