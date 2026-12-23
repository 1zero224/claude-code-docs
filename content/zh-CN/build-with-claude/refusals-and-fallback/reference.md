---
title: 拒绝与回退参考
url: https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference
description: 查阅拒绝、回退和回退抵扣的字段、规则和限制。
---

关于拒绝与回退是什么以及如何处理它们，请参阅[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback)。

<CardGroup cols={2}>
  <Card title="拒绝响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/responses">
    拒绝的字段、拒绝何时出现，以及它在批处理、线程、压缩和 Managed Agents 中如何呈现。
  </Card>

  <Card title="拒绝类别" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/categories">
    拒绝类别的每个值涵盖的内容、哪些模型会返回它，以及如何处理它。
  </Card>

  <Card title="回退模型" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fallback-models">
    哪些模型可以接管被拒绝的请求，以及当它们接管时需要在请求中更改什么。
  </Card>

  <Card title="快速模式下的回退" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/reference/fast-mode">
    回退尝试以何种速度运行，以及每种回退方式需要设置什么。
  </Card>

  <Card title="服务器端回退请求" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/requests">
    fallbacks 字段的规则、每次尝试的设置如何解析，以及它如何与其他功能配合使用。
  </Card>

  <Card title="服务器端回退响应" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback/responses">
    回退后响应包含的内容（使用和不使用流式传输时），以及在下一轮中需要回传什么。
  </Card>

  <Card title="客户端回退参考" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback/reference">
    中间件在每个 SDK 中的名称和选项、其重试规则，以及它在不同语言中的差异。
  </Card>

  <Card title="回退抵扣兑换" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/fallback-credit/redemption">
    拒绝何时带有抵扣令牌、重试必须匹配什么，以及每种模式和平台如何处理它。
  </Card>
</CardGroup>
