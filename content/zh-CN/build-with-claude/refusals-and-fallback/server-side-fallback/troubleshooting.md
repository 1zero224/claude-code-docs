---
title: 服务器端回退故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting
description: 针对未发生回退的请求、来自意外模型的响应以及 fallbacks 字段相关错误的修复方法。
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

## 响应仍然是拒绝

读取 `stop_details` 和 `usage.iterations` 以查找原因，按可能性从高到低排列：

* **存在 `fallback_message` 条目：** 回退模型已运行，并且同样拒绝了请求。请重新措辞请求。
* **`recommended_model` 指定了某个模型：** 该模型受到速率限制或过载。请直接将请求发送给该模型，或提高其 [速率限制](https://platform.claude.com/docs/zh-CN/api/rate-limits)。
* **请求设置了 `"default"`：** 该类别没有您可以访问的推荐模型。对于 `reasoning_extraction`，请修改提示。
* **该类别不会被重试：** 在 Claude Opus 5.6 和 Claude Sonnet 5.6 上，即使您指定了回退模型，服务器端回退也绝不会重试 `general_harms` 或 `reasoning_extraction` 拒绝。对于 `reasoning_extraction`，请改为[修改提示](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories#reasoning-extraction)。
* **请求位于消息线程上：** API [可能会跳过某个回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/message-threads#fallbacks)。要回退到被跳过的模型，请在不使用线程的情况下发送完整对话。
* **请求包含 schema：** 服务器端回退响应中的[结构化输出和严格工具使用](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#structured-outputs-and-strict-tool-use)列出了不会进行回退的情况。
* **某个工具调用正在流式传输：** 在流中某个工具使用块处于打开状态时发生的拒绝不会被重试。请自行重试，并兑换[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)。

## 回退模型给出了回答，但没有 `fallback` 块

通过其 `fallback_message` 条目识别该轮次。[粘性路由](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing)将其直接发送给了回退模型，因此没有模型拒绝。

## 流中显示了错误的模型

从最后一个 `fallback` 块的 `to.model` 中读取模型。在流进行到一半发生回退后，`message_start` 已经显示了所请求的模型。

## 回退回答忽略了我的 effort 或 thinking 设置

在 `fallbacks` 条目上设置该字段。回退模型不支持的值会回落到该模型的默认值，且不会报错。[每次尝试的设置](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests#settings-for-each-attempt)给出了优先顺序。

## 返回了速率限制或过载错误

按照[重试](https://platform.claude.com/docs/zh-CN/api/errors#retries)中的说明进行重试。只有来自安全分类器的拒绝才会触发回退。

## 错误

以下均为 400 `invalid_request_error` 响应。

### 缺少 Beta

```text wrap
fallbacks: Extra inputs are not permitted
```

* 请求中没有可接受的 `server-side-fallback` beta。请发送 `server-side-fallback-2026-07-01`。
* 该平台不接受此字段。请使用[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)。

### 模型不是允许的回退模型

```text wrap
'{entry}' is not a valid fallback target for '{model}'. See this model's `allowed_fallback_models` on GET /v1/models/{model}.
```

该条目指定的模型不在所请求模型的列表中、是所请求的模型本身，或者是您无法访问的模型。请指定一个[允许的回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)。

### 模型没有回退模型

```text wrap
'{model}' does not support the `fallbacks` parameter.
```

请求为一个没有回退模型的模型（例如 Claude Haiku 5.5）列出了回退模型。请移除 `fallbacks`，并在您的客户端中重试。

### 模型被列出两次

```text wrap
`fallbacks[{index}].model` '{entry}' duplicates an earlier entry in the fallback chain.
```

两个条目解析为同一个模型。请移除其中一个。

### 列表过长

```text wrap
fallbacks: List should have at most 3 items after validation, not {count}
```

列表包含超过三个条目。请保持在三个或更少。

### 值不是列表

```text wrap
fallbacks: Input should be a valid array
```

* 请求在使用 `server-side-fallback-2026-06-01` 时设置了 `"default"`。请发送 `server-side-fallback-2026-07-01` 或使用列表。
* 该值是其他字符串。请发送 `"default"` 或条目列表。

### 条目包含不受支持的字段

```text wrap
fallbacks.{index}: '{field}' is not a supported field. Supported: model, max_tokens, output_config, speed, thinking.
```

某个条目设置了只能由请求设置的字段。请从该条目中移除它。

### 条目设置了 `between_tools`

```text wrap
fallbacks.{index}.thinking: `thinking.type` "between_tools" cannot be set on a fallback entry; set it on the top-level `thinking` instead
```

某个条目自身的 `thinking` 类型为 `between_tools`。请在请求上设置它，或为该条目指定其他类型。

### 覆盖无效

```text wrap
the effective fallback request for '{entry}' is invalid with `fallbacks[].{field}` overridden: {reason}
```

应用该条目的设置后，请求对该模型无效。请按照 `{reason}` 的说明修改该条目的字段。

### 批处理请求

```text wrap
requests[{index}] (custom_id='{custom_id}'): The `fallbacks` parameter is not supported for batch requests.
```

批处理中的某个请求设置了 `fallbacks`，因此整个批处理被拒绝。请移除该字段，并按照[重试被拒绝的批处理请求](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests)操作。

### Microsoft Foundry 请求

```text wrap
The `fallbacks` parameter is not supported for Azure AI Foundry requests.
```

服务器端回退在 Microsoft Foundry 上不可用。错误消息使用了该平台的另一个名称。请使用[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)或您自己的重试逻辑。

### 不接受 fallback 块

```text wrap
messages.{i}.content.{j}: Input tag 'fallback' found using 'type' does not match any of the expected tags: {tags}
```

历史记录中包含 `fallback` 块，而请求中没有 `server-side-fallback` beta。请在对话的每个请求中都保留该 beta。

## 调试技巧

* **查看各次尝试：** `usage.iterations` 按顺序列出了运行过的每个模型。`fallback` 块给出了每次拒绝的类别。
* **检查列表：** 使用该 beta 检索模型，以查看其 `allowed_fallback_models`。
* **寻求帮助：** 向支持团队发送[请求 ID](https://platform.claude.com/docs/zh-CN/api/errors#request-id) 以及响应的 `stop_details`。

## 关于服务器端回退的更多内容

<CardGroup cols={2}>
  <Card title="服务器端回退" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback">
    让 API 在另一个模型上重试被拒绝的请求，并返回一个响应。
  </Card>

  <Card title="服务器端回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing">
    请求的每次尝试如何计费，以及响应在何处报告这些信息。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="服务器端回退请求" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    fallbacks 字段的规则、每次尝试的设置如何解析，以及它如何与其他功能配合使用。
  </Card>

  <Card title="服务器端回退响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    回退后响应包含的内容（包括使用和不使用流式传输的情况），以及在下一轮中应发回的内容。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="使用服务器端回退进行流式响应" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    在文本流式传输时显示文本，标记另一个模型接管的位置，并找出给出回答的模型。
  </Card>
</CardGroup>
