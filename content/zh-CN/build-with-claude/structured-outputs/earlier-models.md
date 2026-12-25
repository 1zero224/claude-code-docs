---
title: Claude 5.5 及更早模型上的结构化输出
url: https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models
description: 在 Claude 5.5 及更早版本的模型上，结构化输出的响应、schema 规则、复杂度限制和 schema 缓存有何不同。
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
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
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

本页涵盖 Claude Mythos Preview 以及所有版本号为 5.5 或更低的模型，例如 Claude Haiku 5.5 和 Claude Fable 5.2。

## 响应

响应在以下方面有所不同：

* **停止原因：** 这些模型不会返回 `schema_enforcement_failed`。
* **枚举值：** 值的大小写可能与您的 schema 不同。请参阅[枚举值大小写](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#enum-value-casing)。
* **可选属性：** 即使您的输入中有某个可选属性的值，如果您的 schema 将该可选属性列在必需属性之前，Claude 也可能[跳过该可选属性](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#property-ordering)。
* **流式传输：** 与较新的模型相比，结构化输出以更小的片段进行流式传输。

### 枚举值大小写

请以不区分大小写的方式比较枚举值，并避免使用仅在大小写上不同的枚举值。

结构化输出不保证字符串 `enum` 和 `const` 值的大小写。Claude 可能会返回仅在大小写上与您的 schema 不同的值，通常出现在空格后单词的首字母上。例如，给定以下 schema：

```json
{
  "type": "string",
  "enum": ["Conversation Topic 1", "Conversation Topic 2", "Conversation topic 3"]
}
```

输出可能包含 `"Conversation Topic 3"`（大写 “T”），即使该确切值不在枚举中。响应会正常完成，没有错误，也没有特殊的 `stop_reason`。这同时适用于 JSON 输出和严格工具使用。

### 属性顺序

Claude 按照您的 schema 列出属性的顺序写入属性，无论它们是必需的还是可选的。它可能会跳过某个可选属性，并且在写入后面的属性之后无法再返回该属性。

在此 schema 中，可选的 `notes` 位于必需属性之前：

```json
{
  "type": "object",
  "properties": {
    "notes": { "type": "string" },
    "name": { "type": "string" },
    "email": { "type": "string" },
    "age": { "type": "integer" }
  },
  "required": ["name", "email"],
  "additionalProperties": false
}
```

如果 Claude 从 `name` 开始，输出就无法包含 `notes`，即使您的输入中有它的值。请求仍会成功：

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "age": 35
}
```

为避免丢失值，请将所有属性标记为必需，并对输入中可能缺少的值允许 `null`。每个允许 `null` 的属性都会计入[联合类型限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#complexity-limits)。如果您保留可选属性，请将它们列在必需属性之后。

## Schema 规则

[JSON Schema 限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)同样适用，但存在以下差异：

* **非标准关键字：** 这些模型接受大多数[不属于 JSON Schema 的关键字](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-keywords)，例如 OpenAPI 的 `nullable`。请勿依赖它们，因为较新的模型会返回错误。
* **枚举值：** 输出可能在[大小写](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#enum-value-casing)上与 `enum` 或 `const` 值不同。
* **对根 schema 的引用：** API 接受 `$defs` 和 `definitions` 之外的 `"$ref": "#"`，但 Claude 无法在那里嵌套值。输出会包含空值或无效值，且没有错误。

### 复杂度限制

这些限制与[其他内部限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#additional-internal-limits)一同适用：

| 限制 | 值 | 描述 |
| ----- | ----- | ----- |
| 每个请求的严格工具数 | 20 | 带有 `strict: true` 的工具的最大数量。非严格工具不计入此限制。 |
| 可选参数 | 24 | 所有严格工具 schema 和 JSON 输出 schema 中可选参数的总数。每个未列在 `required` 中的参数都计入此限制。 |
| 具有联合类型的参数 | 16 | 所有严格 schema 中使用 `anyOf` 或类型数组（例如 `"type": ["string", "null"]`）的参数总数。这些参数的开销尤其大，因为它们会产生指数级的编译成本。 |

这些限制适用于单个请求中所有严格 schema 的合计总数。例如，四个严格工具各有六个可选参数，就会达到 24 个参数的限制，即使没有任何单个工具看起来很复杂。

如果请求达到可选参数的限制或返回 `Schema is too complex for compilation.`，请尽可能将参数设为 `required`。每个可选参数大约会使语法状态空间的一部分翻倍。如果某个参数始终有合理的默认值，请考虑将其设为必需，并让 Claude 显式提供该默认值。有关简化 schema 的其他方法，请参阅 [Schema 过于复杂](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#tips-for-reducing-schema-complexity)。

## 语法编译和缓存

API 会将每个 schema 编译为语法并进行缓存：

* **首次请求延迟：** 首次使用特定 schema 时，语法编译会带来额外的延迟。
* **自动缓存：** 编译后的语法从最后一次使用起缓存 24 小时，使后续请求快得多。
* **缓存失效：** 更改 JSON schema 结构会使语法缓存失效。当请求同时使用结构化输出和工具使用时，更改其工具集也会使缓存失效。仅更改 `description` 字段则不会。
* **语法状态：** 语法状态在各部分之间重置，因此[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)不受 schema 约束。

## 别名和回退

只有当您在 `model` 或 `fallbacks` 条目中指定较新的模型时，带有 schema 的请求才会从这些模型之一转移到较新的模型（请参阅[服务器端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)）。模型别名或 `fallbacks: "default"` 不会使其转移。

## 仅适用于较新模型的章节

以下页面和章节仅描述晚于 Claude 5.5 的模型：

* [流式传输结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs#streaming-structured-outputs)，以及[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs#feature-compatibility)中关于网络搜索引用的说明
* 结构化输出故障排除中的[严格工具调用缺失或被截断](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#a-strict-tool-call-is-missing-or-cut-off)，但仅在 `tool_use` 时运行工具的建议除外
* [JSON 被截断](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#the-json-is-cut-off)中关于为两倍输出预留空间、关于响应未返回的输出以及关于在达到限制之前停止的说明
* 严格工具使用中的[当调用不匹配时](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use#when-a-call-does-not-match)和[流式传输严格工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use#streaming-strict-tool-calls)。其中关于何时运行工具调用的警告适用于所有模型。
* [流式传输消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#input-json-delta)和[细粒度工具流式传输](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/fine-grained-tool-streaming)中关于严格工具输入的说明
* 结构化输出 schema 规则中[属性顺序](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#property-ordering)里的属性顺序，以及 [Schema 编译](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-compilation)，但 429 错误除外，它适用于所有模型

## 后续步骤

<CardGroup cols={2}>
  <Card title="结构化输出" icon="book" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs">
    什么是结构化输出、何时使用以及第一个请求。
  </Card>

  <Card title="迁移指南" icon="list" href="https://platform.claude.com/docs/zh-CN/about-claude/models/migration-guide">
    迁移到另一个 Claude 模型。
  </Card>
</CardGroup>
