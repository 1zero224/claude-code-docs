---
title: Resumable Messages 定价
url: https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-pricing
description: 了解 API 如何对恢复的轮次中的请求计费，以及如何限制一个轮次的成本。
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

## 费率

使用 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption) 时，API 会对该轮次中其处理的每个请求计费，包括重试。[模型定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing)列出了每个模型的费率。对于云平台，请参阅[云平台定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#cloud-platform-pricing)。

Resumable Messages 目前处于 beta 阶段。这是一项 beta 功能，根据您与 Anthropic 之间的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)）以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)中的 Beta Services 部分提供。

## 用量的计算方式

* **输出：** 任何输出都不会重复计入 `output_tokens`。如果另一个模型[重新开始被拒绝的文本](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-refusals#fallback-blocks)，您需要为两个模型的输出付费。
* **输入：** 在 “resuming request”（恢复请求）中，模型看到的先前输出按输入计费。不完整的块计入 `input_tokens`。
* **提示缓存：** 使用 [提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching) 时，直到缓存断点为止的完整的块计为缓存写入或缓存读取。5 分钟缓存可能会在长响应期间过期，此时恢复请求会再次将提示写入缓存。
* **不断增长的提示：** 在某些模型上，先前输出可能触发[长上下文定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#long-context-pricing)，或使上一次缓存写入落在[回溯窗口](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#how-automatic-prefix-checking-works)之外，从而导致又一次写入。

## 控制支出

如果您恢复每一次暂停，请累加 `usage` 并在达到您为轮次设定的限制时停止。`max_tokens`、`server_timeout_minutes` 以及服务器工具的 `max_uses` 仅用于限制单个请求。如果 SDK [自动恢复](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption#resume-automatically)，请设置其对恢复请求的限制。

## 有关 Resumable Messages 的更多信息

<CardGroup cols={2}>
  <Card title="Resumable Messages" icon="book" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption">
    决定是否使用 Resumable Messages，并恢复轮次。
  </Card>

  <Card title="Resumable Messages 故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-troubleshooting">
    在没有令牌的情况下继续轮次，或修复失败的请求。
  </Card>
</CardGroup>

## 参考

<CardGroup cols={2}>
  <Card title="Resumable Messages 请求和限制" icon="settings" href="https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests">
    可以更改的字段、令牌有效期和大小，以及没有令牌的停止。
  </Card>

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
