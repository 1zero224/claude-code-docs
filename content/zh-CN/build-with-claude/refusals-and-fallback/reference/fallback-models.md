---
title: 回退模型
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models
description: 哪些模型可以接管被拒绝的请求，以及接管时需要在请求中更改哪些内容。
featureMetadata:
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
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

## 允许的回退模型

有两种情况需要使用您所请求模型的允许回退模型：`fallbacks` 列表中的条目，以及兑换 fallback credit（回退抵扣）的重试。不带令牌的重试可以发送到任何模型。

| 请求的模型 | 允许的回退模型 |
| ----- | ----- |
| Claude Fable 5.2 | `claude-fable-5-1`, `claude-opus-5`, `claude-opus-4-8` |
| Claude Fable 5.1 | `claude-opus-5`, `claude-opus-4-8` |
| Claude Fable 5 | `claude-opus-5`, `claude-opus-4-8` |
| Claude Opus 5.6 | `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8` |
| Claude Opus 5.5 | `claude-opus-5`, `claude-opus-4-8` |
| Claude Opus 5 | `claude-opus-4-8` |
| Claude Sonnet 5.6 | `claude-sonnet-5-5`, `claude-sonnet-5` |
| Claude Sonnet 5.5 | `claude-sonnet-5` |
| Claude Haiku 5.5 | 无 |

* 列表中的每个条目都会根据所请求模型的行进行检查，而不是根据前一个条目的行。
* 您无法访问的模型视为不允许。
* 在 Amazon Bedrock 和 Claude Models on Google Cloud (Google managed) 上，Claude Fable 5.1 仅接受来自 `cryptanalysis` 拒绝的抵扣。
* Claude Haiku 5.5 没有服务器端回退，也没有回退抵扣。使用 `fallbacks: "default"` 时，被拒绝的请求将保持被拒绝状态，而使用列表则会返回 400 错误。在其拒绝之后进行的重试需支付写入回退模型缓存的全额费用。

## 查询列表

在 Claude API、Claude Platform on AWS 和 Claude Models on Google Cloud (Anthropic managed) 上，[Models API](https://platform.claude.com/docs/zh-CN/models/overview#using-the-models-api) 会返回该列表。请在请求中发送 `server-side-fallback` beta。仅发送 `fallback-credit` beta 时，该字段不会返回。

(See `beta_model_info.allowed_fallback_models` on `beta/models` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/models#beta_model_info.allowed_fallback_models).)

Models API 不会公布 `fallbacks: "default"` 所使用的路由。对于 Claude Sonnet 5.5，它会在 Claude Sonnet 5 上重试 `cyber` 和 `frontier_llm` 拒绝，不重试其他类别。对于 Claude Sonnet 5.6，它会在 Claude Sonnet 5 上重试 `cyber` 和 `frontier_llm` 拒绝，在 Claude Sonnet 5.5 上重试 `bio` 和 `cryptanalysis` 拒绝，不重试其他类别。

## 思考块

没有任何允许的回退模型能够读取拒绝请求的模型的思考内容，因此它会在没有该推理的情况下作答。API 会丢弃模型无法读取的块，不返回错误，也不对其计费。

| 重试 | 先前的 `thinking` 和 `redacted_thinking` 块 |
| ----- | ----- |
| 服务器端或客户端回退 | 自动为您处理 |
| 您自己的重试，带抵扣令牌 | 原样发送。删除它们会导致匹配失败 |
| 您自己的重试，不带令牌 | 保留或删除均可。当回退模型可以读取它们时，请保留 |

[哪些模型切换会保留推理](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#which-model-switches-keep-reasoning)列出了哪些模型可以读取哪些块。例如，某些模型可以读取 Claude Haiku 5.5 的块。

## 在您自己的重试中需要更改的设置

回退模型会像验证任何请求一样验证重试，因此请检查依赖于模型的字段。例如，Claude Haiku 5.5 接受强制工具使用，而 Claude Sonnet 5.5 会拒绝它。

| 设置 | 更改 |
| ----- | ----- |
| `model` | 回退模型在您所用平台上的 ID |
| `thinking: {"type": "between_tools"}` | 仅 Claude Sonnet 5.5 接受此设置。请省略 `thinking`，或设置回退模型接受的类型。抵扣令牌仅在前一种情况下保持有效，且前提是被拒绝的请求发送了 `server-side-fallback-2026-07-01` |
| 无 `thinking` 字段 | 此时 Claude Opus 4.8 将在不思考的情况下运行。若要保留思考，请在第一次请求中也发送 `{"type": "adaptive"}`，因为仅在重试时添加它会导致抵扣令牌匹配失败 |
| `speed: "fast"` | 请删除它，除非您在回退模型上启用了 fast mode（快速模式）。相关规则请参阅[快速模式下的回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode) |
| `output_config.effort` | 使用回退模型的某个[effort 级别](https://platform.claude.com/docs/zh-CN/build-with-claude/effort#effort-levels) |
| `fallbacks` | 发送抵扣令牌时请将其删除 |
| `messages` 中的 `system` 消息 | Claude Sonnet 5 不支持这些消息。请在重试中省略它们，不发送抵扣令牌，并[将它们保留在您的历史记录中](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#unchosen-switches-details) |
| [按消息设置 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message#feature-availability) | Claude Opus 4.8 和 Claude Sonnet 5 不支持此功能。不带抵扣令牌时，请在重试中省略该消息。带令牌时，对于 Claude Opus 4.8 请保留该消息。对于 Claude Sonnet 5，或者如果重试因该消息返回 400 错误，请同时省略该消息和令牌 |
| [异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools) | 回退模型必须支持它们 |

兑换抵扣时，请仅更改[必须匹配的字段](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#fields-that-must-match)所允许的内容。

## 后续轮次

请让对话继续使用作答的模型。服务器端回退通过[粘性路由](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing)实现这一点，客户端回退则通过其[回退状态](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference#state)实现。回到您最初请求的模型后，Claude 会读取两个模型的思考内容，但保留思考中列出的仅在[云平台](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#account-bound-thinking)上有效的模型组合除外。

## 更多关于拒绝与回退的内容

<CardGroup cols={2}>
  <Card title="拒绝与回退" icon="shield" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback">
    被拒绝的请求是什么样的，以及如何从另一个模型获得回答。
  </Card>

  <Card title="拒绝与回退定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing">
    哪些拒绝会被计费，以及在另一个模型上重试会增加哪些费用。
  </Card>

  <Card title="拒绝与回退故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/troubleshooting">
    针对空响应、重复拒绝以及未被任何回退重试的拒绝的修复方法。
  </Card>
</CardGroup>

## 更多参考

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、拒绝出现的时机，以及它在批处理、线程、压缩和 Managed Agents 中的呈现方式。
  </Card>

  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖的内容、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="快速模式下的回退" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode">
    回退尝试以何种速度运行，以及每种回退方式应如何设置。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="在另一个模型上重试被拒绝的请求" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    在您自己的代码中检测拒绝，将请求发送到第二个模型，并在该模型上继续对话。
  </Card>
</CardGroup>
