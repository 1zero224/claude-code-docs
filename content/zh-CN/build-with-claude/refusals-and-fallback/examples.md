---
title: 拒绝与回退示例
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples
description: 通过示例及其结果，了解拒绝处理和回退的实际应用。
---

<CardGroup cols={2}>
  <Card title="在另一个模型上重试被拒绝的请求" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model">
    在您自己的代码中检测拒绝，将请求发送到第二个模型，并在该模型上继续对话。
  </Card>

  <Card title="使用服务器端回退进行流式响应" icon="lightning" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback">
    在文本流式传输时进行显示，标记另一个模型接管的位置，并找出作答的模型。
  </Card>

  <Card title="从被拒绝的回退抵扣重试中恢复" icon="scales" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry">
    当 API 拒绝抵扣令牌时，逐步降级到更简单的重试方式，且不会重复运行服务器工具。
  </Card>

  <Card title="重试被拒绝的批处理请求" icon="stack" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests">
    在批处理结果中找出被拒绝的请求，并通过第二个批处理将它们发送到另一个模型。
  </Card>

  <Card title="Claude Fable 5 的分类器回退与计费" icon="book" href="https://platform.claude.com/cookbook/fable-5-fallback-billing-guide">
    检测被拒绝的请求，并在服务器端或 SDK 中回退到另一个模型。
  </Card>
</CardGroup>
