---
title: 结构化输出故障排除
url: https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting
description: 修复与您的 schema 不匹配的响应、意外值以及 schema 错误。
featureMetadata:
  status: stable
  zdr:
    eligibility: qualified
    note: "Restrictions apply to [Covered Models](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). 您的提示和 Claude 的输出不会被存储。仅缓存 JSON schema，自上次使用起最长保留 24 小时。这也涵盖严格工具使用（工具上的 `strict: true`），它使用相同的语法管道。"
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Amazon Bedrock: stable
    Amazon Bedrock (bedrock-runtime): stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Claude Models on Google Cloud (Google managed): stable
    Microsoft Foundry: stable
---

在大多数情况下，“structured outputs”（结构化输出）可保证符合 schema。仅当 `stop_reason` 为 `end_turn` 时才解析 JSON 输出，仅当其为 `tool_use` 时才解析严格工具的输入。如果是其他停止原因，输出可能与您的 schema 不匹配。

## JSON 被截断

使用更高的 `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) 值重试，以获取完整的结构化输出。请为思考和 JSON 都预留空间：思考令牌会计入该限制，并且[许多模型默认开启思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking#configuring-thinking)。

达到限制的响应具有 `stop_reason: "max_tokens"`。其输出可能不完整，且与您的 schema 不匹配。

## Claude 拒绝请求

如果某个属性要求提供模型的思考过程或逐步推理，请改为要求提供简短说明。此类属性可能会导致 `reasoning_extraction` 拒绝。有关详细信息，请参阅"拒绝与回退"中的[将推理保留在思考块中](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks)。

使用结构化输出时，Claude 仍保持其安全性和有用性特性。如果 Claude 出于安全原因拒绝请求：

* 响应的状态码为 200，且 `stop_reason: "refusal"`。
* 您需要为已生成的令牌付费。
* 输出可能与您的 schema 不匹配，因为拒绝消息优先于 schema 约束。

## 枚举值的大小写不同

请以不区分大小写的方式比较枚举值，并避免使用仅大小写不同的枚举值。

结构化输出不保证字符串 `enum` 和 `const` 值的大小写。Claude 可能会返回与您的 schema 仅大小写不同的值，通常是空格后单词的首字母。例如，给定以下 schema：

```json
{
  "type": "string",
  "enum": ["Conversation Topic 1", "Conversation Topic 2", "Conversation topic 3"]
}
```

输出可能包含 `"Conversation Topic 3"`（大写的"T"），即使该确切值并不在枚举中。响应会正常完成，不会出现错误，也没有特殊的 `stop_reason`。这同时适用于 JSON 输出和严格工具使用。

## 某个字段返回为空对象

列出该对象的键；如果您不知道这些键，请使用数组。请参阅"结构化输出 schema 规则"中的[具有任意键的对象](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys)。

## API 以 400 错误拒绝 schema

从您的 schema 中移除[不受支持的功能](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#unsupported-features)。大多数 SDK 辅助工具可以[转换](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works)使用了不受支持约束的 schema。

## Schema 过于复杂

如果请求达到[复杂度限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-complexity-limits)或返回 `Schema is too complex for compilation.`，请按顺序尝试以下策略：

1. **仅将关键工具标记为严格。** 如果您有许多工具，请将严格工具使用保留给那些违反 schema 会造成实际问题的工具，对于较简单的工具则依赖 Claude 的自然遵循能力。
2. **减少可选参数。** 尽可能将参数设为 `required`。每个可选参数大致会使语法状态空间的一部分翻倍。如果某个参数始终有合理的默认值，请考虑将其设为必需，并让 Claude 显式提供该默认值。
3. **简化嵌套结构。** 带有可选字段的深层嵌套对象会加剧复杂度。请尽可能扁平化结构。
4. **拆分为多个请求。** 如果您有许多严格工具，请考虑将它们拆分到不同的请求或子代理中。

对于有效 schema 的持续性问题，请附上您的 schema 定义[联系支持团队](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="结构化输出 schema 规则" icon="check" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules">
    支持的 JSON Schema 功能、属性顺序、复杂度限制和缓存。
  </Card>

  <Card title="结构化输出" icon="book" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs">
    什么是结构化输出、何时使用以及第一个请求。
  </Card>
</CardGroup>
