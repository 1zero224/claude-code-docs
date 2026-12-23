---
title: 服务器端回退定价
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/pricing
description: 请求的每次尝试如何计费，以及响应在何处报告计费信息。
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

## 费率

“Server-side fallback”（服务器端回退）不收取额外费用。每次尝试均按运行该尝试的模型的[模型价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)计费。

| 尝试 | 是否计费 |
| ----- | ----- |
| 回答了请求 | 是 |
| 在输出过程中途拒绝 | 是，包括非流式响应中省略的输出 |
| 在产生任何输出之前拒绝 | 仅限[计费类别](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing#rates) |
| 被[粘性路由](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing)跳过或无法启动 | 否 |

## 用量如何计算

`usage.iterations` 是每次尝试的记录。顶层 `usage` 计数仅描述生成所返回消息的那次尝试，绝不会将来自不同模型的令牌相加。此处，`FALLBACK_MODEL_ID` 代表作出回答的模型。

```json Response
{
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
        "model": "FALLBACK_MODEL_ID",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

* 被拒绝的尝试无论是否计费都会报告其令牌数。可从紧随其后的 `fallback` 块中的 `trigger.category` 读取其类别。
* 在流中，第一个模型写出的文本会计入其输出令牌，并再次计入回退模型的输入令牌。
* API 会自动为您应用[回退抵扣](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit)。它在回退尝试的条目中显示为缓存读取而非缓存写入，且可能为零。由粘性路由提供服务的轮次不会获得抵扣。
* 以快速模式运行的尝试遵循[快速模式定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#fast-mode-pricing)。

## 控制支出

* **在后续轮次中保留 `fallbacks`：** 这样粘性路由会跳过第一个模型，您就无需为可能被拒绝的尝试付费。
* **指定您的模型：** 列表可让您提前了解可能适用哪些价格。之后您需要自行保持该列表为最新状态。
* **限制单次尝试：** 在条目上设置 `max_tokens` 或 `output_config.effort`，以限制回退模型的输出量。
* **设置速度：** 在条目上将 `speed` 设置为 `null`，使其以标准速度和价格运行。

## 关于服务器端回退的更多内容

<CardGroup cols={2}>
  <Card title="服务器端回退" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback">
    让 API 在另一个模型上重试被拒绝的请求，并返回单个响应。
  </Card>

  <Card title="服务器端回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting">
    针对未发生回退的请求、来自意外模型的响应以及 fallbacks 字段错误的修复方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="服务器端回退请求" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    fallbacks 字段的规则、每次尝试的设置如何解析，以及它如何与其他功能协同工作。
  </Card>

  <Card title="服务器端回退响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    回退后响应包含的内容（包括流式和非流式），以及在下一轮中应发回的内容。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="使用服务器端回退进行流式响应" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    在文本流式传输时显示文本，标记另一个模型接管的位置，并找出作出回答的模型。
  </Card>
</CardGroup>
