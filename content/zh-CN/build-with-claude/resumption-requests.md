---
title: Resumable Messages 请求和限制
url: https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests
description: 查阅恢复请求可以更改的内容、令牌的限制、服务器超时，以及没有令牌的停止。
featureMetadata:
  status: beta
  betaHeader: resumption-2026-10-08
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
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock:
      availability: beta
      note: 在 AWS GovCloud 中不可用。
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: 仅可通过 InvokeModel 使用（不支持 Converse）。在 AWS GovCloud 中不可用。
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

这些规则适用于启用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 的请求。对于相同的停止情况，它们取代其他功能页面上的步骤。

Resumable Messages 目前处于 beta 阶段。这是一项 beta 功能，根据您与 Anthropic 之间的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)）以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)中的 Beta Services 部分提供。

## 可以更改的字段

除了追加的块和令牌之外，“resuming request”（恢复请求）只能更改以下字段：

* `max_tokens`、`stream`、[`server_timeout_minutes`](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#server-timeout)、`service_tier` 和 `thread`
* `cache_control`，但线程 “continue request”（继续请求）上的顶层值除外
* [`thinking.block_binding` 设置](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#preserved-thinking-controls)
* `mcp_servers` 中的授权令牌

保持所有其他字段、beta 标头、[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)和完整的块不变。例外情况是最新的 `container` ID 以及 [Resumable Messages 与其他功能](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases)和[启用 Resumable Messages 时的拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals)中描述的更改。

同样保持 `tools` 和 `output_config` 中 JSON 键的顺序不变。某些 JSON 库和数据库会对键重新排序，此时请求可能会返回 `resumption_request_changed`。

对 `thinking.block_binding` 等字段的更改可能会改变 Claude 看到的块。如果发生这种情况，并且令牌来自于在 `max_tokens` 或服务器超时处的停止，则请求会返回 `resumption_request_changed`。

## 令牌有效期、范围和大小

* **有效期：** “resumption token”（恢复令牌）在返回它的响应之后 24 小时过期。[`available_on_other_model` 令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#retry-on-another-model)在 5 分钟后过期。
* **范围：** 只有接收令牌的组织和工作区才能使用它。`available_on_other_model` 令牌还绑定到平台。
* **大小：** 令牌会随着不完整的块增长，并计入[请求大小限制](https://platform.claude.com/docs/zh-CN/api/overview#request-size-limits)。不要将其存储在有大小限制的列或标头中。

## 服务器超时

“Server timeout”（服务器超时）是 API 处理单个请求的时长，默认为 60 分钟。要缩短它，请发送 beta 标头，并将顶层 `server_timeout_minutes` 字段设置为 15 到 60 之间的整数。

启用 Resumable Messages 后，达到服务器超时的请求会以带有 `stop_reason: "server_timeout"` 的 200 响应结束，有时会早于设定值。如果它有令牌，请像恢复 `max_tokens` 停止那样恢复它。仅当请求没有新输出或 API 无法干净地停止它时，请求才会以 [`timeout_error` 响应](https://platform.claude.com/docs/zh-CN/api/errors#http-errors)结束。

## 没有令牌的停止

在 `max_tokens`、`server_timeout` 或 `pause_turn` 处，没有令牌的停止具有类型为 `unavailable` 的 `stop_details.resumption`。以下请求只能紧接在服务器工具调用或结果之后暂停：

* 发送到[无法继续不完整块的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#feature-availability)的请求
* 带有[严格工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)的请求
* 带有[输出格式](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)的请求
* 某些带有 `stop_sequences` 的请求

[压缩请求](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand)永远不会获得令牌。如果响应的恢复请求无法容纳在请求大小限制或上下文窗口内，该响应也不会获得令牌。较短的响应可能不会获得令牌。其他条件也可能导致无法获得令牌。

要继续这样的轮次，请参阅[响应没有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting#the-response-has-no-token)。

## 云平台

在[支持 Resumable Messages 的云平台](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#feature-availability)上，请按照[其他平台上的 beta 功能](https://platform.claude.com/docs/zh-CN/api/beta-headers#beta-features-on-other-platforms)中的说明发送 beta 标头。令牌计入该平台的[请求大小限制](https://platform.claude.com/docs/zh-CN/api/overview#request-size-limits)。

### Amazon Bedrock（`bedrock-mantle` 和 `bedrock-runtime`）

* 在[令牌的范围](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#token-lifetime-scope-and-size)中，AWS 账户取代组织和工作区。
* 在 [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy) 上，请使用 InvokeModel API（无论是否使用流式传输），而不是 Converse API。
* Amazon Bedrock 批量推理作业中的请求不会获得恢复令牌，也无法发送恢复令牌。
* 无论是否使用 Resumable Messages，[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)均不可用。

### Claude Models on Google Cloud (Anthropic managed)

* 请求可能会在 30 分钟后结束，这早于默认的服务器超时，此时没有恢复令牌。
* 将 `server_timeout_minutes` 设置为 15 到 29 之间的值，以便轮次可以先暂停。

### Claude Models on Google Cloud (Google managed)

* 对第一个请求和每个恢复请求都[使用流式传输](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)。否则，您可能无法恢复轮次。
* 在每个请求正文中将 `resumption` 放在 `messages` 之后。否则，恢复请求可能无法命中提示缓存，并产生更多费用。
* 在[令牌的范围](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#token-lifetime-scope-and-size)中，Google Cloud 项目取代组织和工作区。
* Google Cloud 批量预测作业中的请求不会获得恢复令牌，也无法发送恢复令牌。
* 无论是否使用 Resumable Messages，[消息线程](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads)均不可用。

## 有关 Resumable Messages 的更多信息

<CardGroup cols={3}>
  <Card title="Resumable Messages" icon="book" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption">
    决定是否使用 Resumable Messages，并恢复轮次。
  </Card>

  <Card title="Resumable Messages 定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing">
    了解轮次中的请求如何计费。
  </Card>

  <Card title="Resumable Messages 故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting">
    在没有令牌的情况下继续轮次，或修复失败的请求。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={3}>
  <Card title="Resumable Messages 响应和流" icon="code" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-responses">
    响应字段、停止原因和流事件。
  </Card>

  <Card title="Resumable Messages 与其他功能" icon="link" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-special-cases">
    适用于 SDK、工具、消息线程和 Message Batches API 的规则。
  </Card>

  <Card title="启用 Resumable Messages 时的拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals">
    另一个模型如何接管被拒绝的轮次。
  </Card>
</CardGroup>
