---
title: 服务器端回退请求
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests
description: fallbacks 字段的规则、每次尝试的设置如何解析，以及它如何与其他功能配合使用。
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

## `fallbacks` 字段

(See `create.fallbacks` on `beta/messages/create` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/messages/create#create.fallbacks).)

只有来自安全分类器的拒绝才会触发回退。仅启用 beta 不会带来任何变化：不带 `fallbacks` 的请求不会回退。

## 默认路由

使用 `"default"` 时，拒绝的类别决定所选模型。Anthropic 为每个模型设置路由，并且可能会更改它。

* 路由只有一层。如果所选模型也拒绝，则其拒绝即为响应。
* 没有推荐模型的类别会返回拒绝。`reasoning_extraction` 没有推荐模型。
* 您无权访问的模型会被移除，且不会报错。如果因此该类别没有剩余模型，则拒绝保持不变。
* 在没有回退模型的模型上，请求仅在该模型上运行。
* 没有可供设置的条目，因此请明确指定您的模型以控制其设置。

## 列表

| 限制 | 值 | 达到限制时 |
| ----- | ----- | ----- |
| 条目 | 1–3 | 400 错误 |
| 每个条目的尝试次数 | 1 | 运行下一个条目 |

* 条目按顺序运行。在别名解析之后，每个条目必须与请求的模型以及其他条目不同。
* 每个条目必须是请求模型的[允许的回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)之一。
* 条目接受 `model`、`max_tokens`、`thinking`、`output_config` 和 `speed`。任何其他键都会返回 400 错误。
* API 会在第一个模型运行之前，针对每个指定的模型验证请求。在设置解析之后，请求必须作为对每个模型的直接请求都有效。API 也可能接受一个无法在回退模型上强制执行的 schema。此时，该模型及后续条目都不会运行任何尝试，您将收到拒绝。请参阅[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use)。
* 在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，即使您指定了回退模型，服务器端回退也绝不会重试 `general_harms` 或 `reasoning_extraction` 拒绝。对于 `reasoning_extraction`，请改为[修改提示](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。
* `fallbacks` 仅作用于一个请求。它不会延续到您的工具发起的模型调用中。

## 每次尝试的设置

每次尝试都从原始请求开始，再加上其自身的条目。尝试之间从不相互继承。`messages`、`system`、`tools`、`tool_choice` 及其他字段原样延续。

使用 `server-side-fallback-2026-07-01` beta 时，`output_config.effort`、`output_config.task_budget`、`thinking` 和 `speed` 按以下顺序解析：

1. 条目自身的值。
2. 请求的值（如果回退模型支持）。
3. 回退模型的默认值，且不报错。

[`fallbacks` 字段](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests#the-fallbacks-field)的各行给出了每项设置的判断条件。

* 条目上的 `null` 会跳过第 2 步，因此该尝试使用模型的默认值。
* 每次尝试的 `max_tokens` 仅限制其自身的输出，因此流的总量可能更高。
* 将未设置字段作为 `null` 发送的客户端库会清除每个条目上的这些设置。SDK 会省略未设置的字段。
* 条目的 `thinking` 类型不能是 `between_tools`。
* 当带有 `between_tools` 的 Claude Sonnet 5.5 请求回退到 Claude Sonnet 5 时，该尝试以 `thinking: {"type": "disabled"}` 运行，且不返回思考文本。
* 受支持字段上的无效值仍会返回 400 错误，例如在没有快速模式的模型上，条目设置了 `speed: "fast"`。
* 除 `usage.speed` 外，响应不会报告尝试解析后的设置。[快速模式下的回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode)介绍了速度相关内容。

## Beta

|  | `server-side-fallback-2026-07-01` | `server-side-fallback-2026-06-01` |
| ----- | ----- | ----- |
| `"default"` | 接受 | 400 错误 |
| 列表 | 接受 | 接受 |
| 不受支持的 `thinking`、effort 或 task budget | 回落到模型的默认值 | 400 错误。请在条目上设置整个字段 |
| 来自请求的不受支持的 `speed: "fast"` | 标准速度 | 标准速度 |
| 条目上的 `output_config` | 逐字段合并 | 替换整个对象 |
| 条目上的 `null` | 取消设置该值。对于 `max_tokens`，视为未设置 | 视为未设置 |

使用任何其他 `server-side-fallback` beta 时，`fallbacks` 会返回 400 错误。两者也都是[回退抵扣 beta](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#betas)，因此拒绝会包含令牌字段。

## 其他功能

| 功能 | 与 `fallbacks` 配合使用 |
| ----- | ----- |
| [批处理](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing) | 不接受 |
| [回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)令牌 | 不能在同一请求中使用。拒绝仍可能返回令牌 |
| [客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback) | SDK 会抛出错误。请使用不带中间件的客户端 |
| [提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching) | 缓存属于单个模型，因此回退模型不会读取第一个模型的缓存 |
| [服务器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/server-tools)、[MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)、[advisor 工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/advisor-tool) | 延续。回退模型可以调用它们 |
| [强制工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use) | 每个列出的模型都必须接受它 |
| [异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#fallback-models) | 每个列出的模型都必须支持它们。默认路由会跳过不支持的模型 |
| [对话中途变更](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#feature-availability) | 每个列出的模型都必须支持 `system` 消息。Claude Sonnet 5 不支持 |
| [按消息设置 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message) | Claude Opus 4.8 会忽略它，且不报错。它是一条 `system` 消息，因此适用对话中途变更的规则 |
| [结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs) | 格式会延续。使用 `server-side-fallback-2026-07-01` 时，条目上为 `null` 的 `output_config` 或 `format` 会清除它。使用 `server-side-fallback-2026-06-01` 时，条目中不含 `format` 的 `output_config` 会清除它。在流式传输中途发生拒绝后，未完成的 JSON 可能出现在 `fallback` 块之前，因此请读取最后一个 `text` 块。带有 schema 的请求可能不会发生回退。请参阅[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use) |
| [工具运行器](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-runner) | 在非流式传输下可用。回退后流可能会失败 |
| [消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#fallbacks) | 在线程的每个请求上都发送 `fallbacks`，或都不发送。由回退模型撰写的轮次不会被存储。API 可能会跳过某个回退模型 |
| [压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction)、[上下文编辑](https://platform.claude.com/docs/zh-CN/build-with-claude/context-editing) | 延续。被拒绝的摘要不会回退 |
| [保留思考](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking) | 回退模型在回答时不带其无法读取的[思考块](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#thinking-blocks) |
| 带有 `"oversized_image": "error"` 的图像 | 预先针对每个列出的模型进行检查，错误中给出的目标尺寸适用于所有模型。默认路由会移除会[调整图像大小](https://platform.claude.com/docs/zh-CN/build-with-claude/vision-coordinates#oversized-image-error)的模型 |
| [令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting) | 不接受。请使用每个模型的 ID 分别计数 |
| [服务层级](https://platform.claude.com/docs/zh-CN/api/service-tiers) | 每次尝试都使用请求的 `service_tier` |
| [来自 MCP 工具的图像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#handle-images-that-the-api-leaves-out) | 回退模型接管后会被省略，且不报错 |
| [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#server-side-fallback) | 回退模型会重新开始被中断的文本。在 `max_tokens` 或服务器超时后恢复的请求上不会运行回退 |

## 关于服务器端回退的更多内容

<CardGroup cols={2}>
  <Card title="服务器端回退" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback">
    让 API 在另一个模型上重试被拒绝的请求，并返回单个响应。
  </Card>

  <Card title="服务器端回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    请求的每次尝试如何计费，以及响应在何处报告计费信息。
  </Card>

  <Card title="服务器端回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    针对未发生回退的请求、来自意外模型的响应以及 fallbacks 字段错误的解决方法。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="服务器端回退响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    回退后响应包含的内容（流式传输和非流式传输），以及在下一轮中应发回的内容。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="使用服务器端回退进行流式响应" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    在流式传输时显示文本，标记另一个模型接管的位置，并找出作答的模型。
  </Card>
</CardGroup>
