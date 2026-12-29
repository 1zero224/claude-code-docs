---
title: 回退抵扣定价
url: https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/pricing
description: 抵扣会从重试的账单中扣除什么，以及响应中在哪里显示它。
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

## 费率

“Fallback credit”（回退抵扣）本身不收费。在重试时，被拒绝的请求从其缓存中读取的令牌按回退模型的缓存读取价格计费，而不是按其写入价格计费。其他所有内容均按常规[模型价格](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)计费。

## 用量如何计算

该抵扣会在重试的 `usage` 的两个字段之间转移令牌。`cache_creation_input_tokens` 会减少，而 `cache_read_input_tokens` 会增加相同的数量。只有账单会发生变化：缓存仍然会被写入，因此该模型上的下一轮对话可以读取它。

* 该数量按回退模型对提示的计数来衡量，并且绝不会超过被拒绝的请求从其缓存中读取的数量。
* 对于已兑换的令牌，该数量可能为零，例如当回退模型的缓存中已包含该提示时。
* 该抵扣按 5 分钟写入价格对缓存进行估值。
* 您发回的部分响应按正常输入计费。
* 该抵扣不会退还拒绝本身或在拒绝之前运行的服务器工具的费用。[拒绝与回退定价](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/pricing)说明了哪些拒绝会被计费。
* 被 API 驳回的重试不会计费。以正常价格提供服务的重试之后永远不会获得抵扣。

## 计算示例

假设一个请求从 Claude Opus 5.5 的缓存中读取了 100,000 个令牌，并被拒绝。您在 Claude Opus 4.8 上重试，该提示在其中的计数相同。价格以美元计。

| 重试 | 缓存令牌的计费方式 | 这些令牌的费用 |
| ----- | ----- | ----- |
| 无令牌 | 5 分钟缓存写入，每百万 $6.25 | $0.625 |
| 使用令牌 | 缓存读取，每百万 $0.50 | $0.05 |

## 控制支出

* **在每个可能被拒绝的请求上发送该 beta：** 只有当请求带有该 beta 时，拒绝才会附带令牌。
* **在 5 分钟内重试：** 超过该时间后，令牌将过期，重试需支付写入价格。
* **尽可能继续生成：** 回退模型只需写入答案的剩余部分，且已完成的服务器工具不会再次计费。
* **关注尽力而为的重试：** 当令牌失效时，它们会以正常价格成功执行。记录 `usage.fallback_credit.status.reason` 以查找原因。

## 有关回退抵扣的更多信息

<CardGroup cols={2}>
  <Card title="回退抵扣" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit">
    在另一个模型上重试被拒绝的请求，而无需为对话支付两次缓存费用。
  </Card>

  <Card title="回退抵扣故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/troubleshooting">
    针对缺失令牌、抵扣未生效以及重试可能返回的各种错误的修复方法。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="回退抵扣兑换" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption">
    拒绝何时会附带抵扣令牌、重试必须匹配哪些内容，以及各模式和平台如何处理它。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="从被拒绝的回退抵扣重试中恢复" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    当 API 拒绝抵扣令牌时，逐步降级为更简单的重试，而不会重复运行服务器工具。
  </Card>
</CardGroup>
