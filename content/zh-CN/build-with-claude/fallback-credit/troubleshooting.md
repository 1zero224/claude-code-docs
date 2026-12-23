---
title: 回退抵扣故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/troubleshooting
description: 针对令牌缺失、抵扣未生效以及重试可能返回的每种错误的修复方法。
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

## 拒绝响应中没有令牌

不带令牌重试。如果该字段缺失，请在第一次请求中发送 `fallback-credit-2026-07-01` beta。如果该字段为 `null`，则该拒绝没有可抵扣的内容，最常见的原因是请求没有从缓存中读取任何内容。[拒绝何时带有令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption#when-a-refusal-has-a-token)列出了相关条件。

## 重试成功，但缓存仍按写入计费

读取 `usage.fallback_credit.status`。如果为 `not_applied`，`reason` 会指出未通过的检查项，修正后的重试通常仍可在 5 分钟内兑换。如果为 `redeemed`，则只有第一个模型从其缓存中读取的部分会被抵扣。

## 请求体一致，但 API 提示不一致

在两个请求中发送相同的 beta。仅在其中一个请求中包含某个 beta 可能导致匹配失败，且错误消息与请求体差异时相同。此外，请检查您的代码是否删除了 thinking 块。

## 两种形式的重试都被拒绝

丢弃该令牌。当服务器工具已运行，且请求还设置了输出格式或强制使用某个工具时，该令牌无法兑换。不带令牌的重试会再次运行这些工具并再次计费，因此请向您的调用方展示费用或错误。

## 错误

每个令牌错误都以 `fallback_credit_token:` 开头。没有该前缀的 400 错误是回退模型自身的验证错误。

除非条目另有说明，否则以下均为 400 `invalid_request_error` 响应。

### 请求不匹配

```text wrap
fallback_credit_token: request body (including render-shaping fields such as tool_choice/thinking) does not match the original refused request
```

* 您添加了部分响应，但它不匹配或不被接受。请重新发送不含 assistant 消息的请求，仍然带上令牌。
* 某个字段、消息或 beta 与被拒绝的请求不同。请恢复它，或不带令牌重试。

### 令牌已过期

```text wrap
fallback_credit_token: has expired; retry without it
```

已超过 5 分钟。请不带令牌重试。

### 模型不被允许

```text wrap
fallback_credit_token: is not valid for model `{model}`
```

重试所用的模型不是此次拒绝允许的回退模型。请使用[允许的回退模型](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models#permitted-fallback-models)之一，或去掉令牌。

### 必须继续响应

```text wrap
fallback_credit_token: this token must be redeemed by continuing the partial response (append the assistant content from the refusal)
```

服务器工具在拒绝之前已运行。请[接续部分响应](https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit#continue-a-partial-response)。

### 输出格式不允许继续

```text wrap
fallback_credit_token: the appended-assistant retry form is not available for requests with output_format set; resend the original request body (without the appended assistant message) to redeem this token.
```

请求设置了 `output_config.format`。请重新发送不含 assistant 消息的请求。

### 强制工具选择不允许继续

```text wrap
fallback_credit_token: the appended-assistant retry form is not available for requests with a forced tool_choice; resend the original request body (without the appended assistant message) to redeem this token.
```

请求的 `tool_choice` 为 `any` 或 `tool`。请重新发送不含 assistant 消息的请求。

### 必须省略某些字段

```text wrap
fallback_credit_token: {fields} must be omitted from the retry to redeem the token
```

回退模型不接受被拒绝请求所使用的某些设置。请移除列出的字段，并使用相同的令牌重新发送。

### 与 `fallbacks` 同时使用

```text wrap
fallback_credit_token: cannot be combined with `fallbacks`
```

重试设置了 `fallbacks`。请移除 `fallbacks`。

### 令牌格式错误

```text wrap
fallback_credit_token: invalid or malformed
```

令牌被修改或截断。请按收到时的原样发送，或不带令牌重试。

### 工作区错误

```text wrap
fallback_credit_token: does not belong to this workspace
```

重试来自另一个工作区。请从收到拒绝的工作区发送。

### 组织错误

```text wrap
fallback_credit_token: does not belong to this organization
```

重试来自另一个组织。在 Amazon Bedrock 和 Claude Models on Google Cloud (Google managed) 上，消息以 `this account` 结尾。请使用与被拒绝请求相同的凭据发送。

### 平台错误

```text wrap
fallback_credit_token: was issued on a different platform
```

令牌来自另一个平台。请在该平台上重试，或去掉令牌。

### 已兑换

```text wrap
fallback_credit_token: has already been redeemed; retry without it
```

来自消息线程的令牌只能使用一次。请不带令牌重试。

### 受限沙箱

```text wrap
fallback_credit_token: cannot be redeemed from a sandbox with restricted network access; retry without it
```

重试是由网络受限沙箱中的代码发送的。请不带令牌重试。

### 对象形式需要 beta

```text wrap
fallback_credit_token: Input should be a valid string
```

令牌是一个对象，但请求缺少 `fallback-credit-2026-07-01`。请发送该 beta，或以字符串形式发送令牌。

### 兑换暂不可用

这是一个 529 `overloaded_error` 响应。

```text wrap
fallback_credit_token: redemption temporarily unavailable
```

目前无法校验该令牌。请在 5 分钟内使用相同的令牌发送相同的请求。SDK 会自动为您重试此状态。

## 调试技巧

* **比较请求：**&#x8BB0;录两个请求体以及两个 `anthropic-beta` 标头。键的顺序和空白字符无关紧要。
* **获取原因：**&#x5728;测试中使用 `mode: "best_effort"` 发送令牌，并读取响应中的 `reason`。该请求会被计费。
* **寻求帮助：**&#x5C06;拒绝请求和重试请求的[请求 ID](https://platform.claude.com/docs/zh-CN/api/errors#request-id) 发送给支持团队。

## 更多关于回退抵扣的内容

<CardGroup cols={2}>
  <Card title="回退抵扣" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit">
    在另一个模型上重试被拒绝的请求，而无需为缓存对话支付两次费用。
  </Card>

  <Card title="回退抵扣定价" icon="coins" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/pricing">
    抵扣会从重试账单中扣除哪些费用，以及响应在何处显示这些信息。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="回退抵扣兑换" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption">
    拒绝响应何时包含抵扣令牌、重试必须匹配哪些内容，以及每种模式和平台如何处理。
  </Card>
</CardGroup>

## 示例

<CardGroup cols={2}>
  <Card title="从被拒绝的回退抵扣重试中恢复" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    当 API 拒绝抵扣令牌时，逐步降级到更简单的重试，而不会让服务器工具运行两次。
  </Card>
</CardGroup>
