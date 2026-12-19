---
title: 结构化输出 schema 规则
url: https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules
description: 结构化输出支持的 JSON Schema 功能、属性顺序、复杂度限制以及 schema 缓存。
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

## JSON Schema 限制

“Structured outputs”（结构化输出）支持标准 JSON Schema，但存在一些限制。JSON 输出和[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)共享这些限制。

### 支持的功能

您可以在 schema 中使用以下功能：

* 所有基本类型：object、array、string、integer、number、boolean、null
* `enum` 和 `const`（仅限字符串、数字、布尔值或 null），但需注意[大小写问题](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#enum-value-casing)
* `anyOf` 和 `allOf`，[不支持的功能](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#unsupported-features)中列出的用法除外
* `$ref`、`$defs` 和 `definitions`
* 适用于所有支持类型的 `default` 属性
* `required` 和 `additionalProperties`（对于对象必须设置为 `false`）
* 字符串格式：`date-time`、`time`、`date`、`duration`、`email`、`hostname`、`uri`、`ipv4`、`ipv6`、`uuid`
* `pattern`，支持[正则表达式模式](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#regex-patterns)中列出的功能
* 数组 `minItems`（仅支持值 0 和 1）

### 不支持的功能

以下功能会返回带有详细信息的 400 错误：

* 递归 schema
* `oneOf`（请改用 `anyOf`）
* `not`
* 在同一 schema 对象中将 `anyOf` 与 `type` 或 `properties` 等关键字一起使用（`title` 和 `description` 等注解可以使用）
* 包含相互冲突的 schema 的 `allOf`（例如，不同的 `type` 值）
* 包含两个或更多 schema 且其中一个直接包含 `$ref`、`anyOf` 或 `allOf` 的 `allOf`
* 枚举中的复杂类型
* 外部 `$ref`（例如，`'$ref': 'http://...'`）
* 数值约束（例如 `minimum`、`maximum`、`multipleOf`）
* 字符串约束（`minLength`、`maxLength`）
* 超出 `minItems` 为 0 或 1 的数组约束
* 将 `additionalProperties` 设置为 `false` 以外的任何值（请参阅[具有任意键的对象](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys)）

大多数 SDK 辅助工具可以[转换](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works)使用了不支持约束的 schema。

### 正则表达式模式

`pattern` 关键字支持以下正则表达式功能：

* 完全匹配（`^...$`）和部分匹配
* 量词：`*`、`+`、`?`、简单的 `{n,m}` 情况
* 字符类：`[]`、`.`、`\d`、`\w`、`\s`
* 分组：`(...)`

它不支持以下功能：

* 对分组的反向引用（例如，`\1`、`\2`）
* 前瞻/后顾断言（例如，`(?=...)`、`(?!...)`）
* 单词边界：`\b`、`\B`
* 范围较大的复杂 `{n,m}` 量词

简单的正则表达式模式效果良好。复杂的模式可能会导致 400 错误。

## 具有任意键的对象

列出对象的每个键，可以在 `properties` 中列出，也可以作为您传递给 SDK 的类或 schema 的字段列出。由于 `additionalProperties` 必须为 `false`，Claude 只能返回您列出的键。

API 接受 `properties` 为空或缺失的对象，但 Claude 对其只能返回 `{}`。map、dictionary 或 record 类型不会列出任何键：

* **Python 和 TypeScript：** SDK 会将 `dict` 或 `z.record()` 字段作为 `properties` 为空的对象发送。如果您知道这些键，请使用嵌套的 Pydantic 模型或 `z.object()`。
* **Java 和 Ruby：** SDK 会抛出错误。

如果您事先不知道这些键，请改用数组。为每个元素提供一个 `key` 和一个 `value`，如以下 schema 所示：

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "key": { "type": "string" },
      "value": { "type": "string" }
    },
    "required": ["key", "value"],
    "additionalProperties": false
  }
}
```

## 属性顺序

属性会保持您 schema 中的顺序，但有一点需要注意：**必需属性排在前面，其后是可选属性**。

例如，给定以下 schema：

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

输出会先列出 `name` 和 `email`（必需，按 schema 顺序），然后是 `notes` 和 `age`（可选，按 schema 顺序）：

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "notes": "Interested in enterprise plan",
  "age": 35
}
```

如果输出中的属性顺序对您的应用程序很重要，请将所有属性标记为必需，或在解析逻辑中考虑这种重新排序。

## Schema 复杂度限制

结构化输出的工作原理是将您的 JSON schema 编译为语法（grammar）。越复杂的 schema 会生成越大的语法，编译所需时间也越长。为防止编译时间过长，API 强制执行若干复杂度限制。

### 显式限制

以下限制适用于所有带有 `output_config.format` 或 `strict: true` 的请求：

| 限制 | 值 | 描述 |
| ----- | ----- | ----- |
| 每个请求的严格工具数 | 20 | 带有 `strict: true` 的工具的最大数量。非严格工具不计入此限制。 |
| 可选参数 | 24 | 所有严格工具 schema 和 JSON 输出 schema 中可选参数的总数。每个未在 `required` 中列出的参数都计入此限制。 |
| 具有联合类型的参数 | 16 | 所有严格 schema 中使用 `anyOf` 或类型数组（例如，`"type": ["string", "null"]`）的参数总数。这些参数的开销尤其大，因为它们会产生指数级的编译成本。 |

这些限制适用于单个请求中所有严格 schema 的合计总数。例如，四个各有六个可选参数的严格工具就会达到 24 个参数的限制，即使没有任何单个工具看起来很复杂。

### 其他内部限制

编译后的语法大小还受其他内部限制的约束。可选参数、联合类型、嵌套对象和工具数量等功能会相互作用，可能使编译后的语法变得不成比例地庞大。即使请求满足每项显式限制，也可能超出这些限制。

超出内部限制的请求会返回 400 错误，消息为 `Schema is too complex for compilation.`。该错误表示您的 schema 的综合复杂度超出了可高效编译的范围。作为最终限制，API 还强制执行 **180 秒的编译超时**。通过所有显式检查但生成了非常大的编译语法的 schema 可能会达到该超时。要解决这两种问题，请[降低 schema 的复杂度](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#tips-for-reducing-schema-complexity)。

## 语法编译与缓存

API 会将每个 schema 编译为语法并进行缓存：

* **首次请求延迟：** 首次使用特定 schema 时，语法编译期间会产生额外的 “latency”（延迟）。
* **自动缓存：** 编译后的语法自最后一次使用起缓存 24 小时，使后续请求快得多。
* **缓存失效：** 更改 JSON schema 结构会使语法缓存失效。当请求同时使用结构化输出和工具使用时，更改其工具集也会使缓存失效。仅更改 `name` 或 `description` 字段则不会。
* **语法状态：** 语法状态在各部分之间会重置，因此[思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)不受 schema 约束。

## 后续步骤

<CardGroup cols={2}>
  <Card title="结构化输出故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting">
    修复 schema 错误以及与您的 schema 不匹配的输出。
  </Card>

  <Card title="结构化输出 SDK 辅助工具" icon="terminal" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers">
    SDK 如何转换 schema，以及 Java、PHP 和 Ruby 的选项。
  </Card>
</CardGroup>
