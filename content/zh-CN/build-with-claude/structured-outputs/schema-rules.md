---
title: 结构化输出 schema 规则
url: https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules
description: 结构化输出支持的 JSON Schema 功能、属性顺序、复杂度限制以及 schema 编译。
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

某些规则和限制在 Claude 5.5 及更早的模型上有所不同。请参阅 [Claude 5.5 及更早模型上的结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models)。

## JSON Schema 限制

“Structured outputs”（结构化输出）支持标准 JSON Schema，但存在一些限制。JSON 输出和[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)共享这些限制。

### 支持的功能

您可以在 schema 中使用以下功能：

* 所有基本类型：object、array、string、integer、number、boolean、null
* `enum` 和 `const`（仅限字符串、数字、布尔值或 null），输出会与其完全匹配
* `anyOf` 和 `allOf`，[不支持的功能](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#unsupported-features)中列出的用法除外
* `$ref`、`$defs` 和 `definitions`
* 适用于所有支持类型的 `default` 属性
* `required` 和 `additionalProperties`（对于对象必须设置为 `false`）
* 字符串格式：`date-time`、`time`、`date`、`duration`、`email`、`hostname`、`uri`、`ipv4`、`ipv6`、`uuid`
* `pattern`，支持[正则表达式模式](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#regex-patterns)中列出的功能
* 数组 `minItems`（仅支持值 0 和 1）

### 不支持的功能

以下功能会返回带有详细信息的 400 错误：

* 使用 `$defs` 或 `definitions` 的递归 schema
* `oneOf`（请改用 `anyOf`）
* `not`
* 在同一 schema 对象中将 `anyOf` 与 `type` 或 `properties` 等关键字一起使用（`title` 和 `description` 等注解可以使用）
* 包含相互冲突的 schema 的 `allOf`（例如，不同的 `type` 值）
* 包含两个或更多 schema 且其中一个直接包含 `$ref`、`anyOf` 或 `allOf` 的 `allOf`
* 枚举中的复杂类型
* 外部 `$ref`（例如，`'$ref': 'http://...'`）
* 数值约束（例如 `minimum`、`maximum`、`multipleOf`）
* 超出 `minItems` 为 0 或 1 的数组约束
* 将 `additionalProperties` 设置为 `false` 以外的任何值（请参阅[具有任意键的对象](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys)）

大多数[不属于 JSON Schema 的关键字](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-keywords)也会返回 400 错误。

API 接受 `minLength` 和 `maxLength`，但不会强制执行它们，因此请在您自己的代码中检查字符串长度。

API 还接受在 `$defs` 和 `definitions` 之外对根 schema 的引用（`"$ref": "#"`），但不支持递归 schema。要返回树结构，请使用扁平数组，并在每个项中指明其父项。

大多数 SDK 辅助工具可以[转换](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#how-sdk-transformation-works)使用了不支持约束的 schema。

### 非标准关键字

大多数不属于 JSON Schema 的关键字会返回 400 错误，并在错误中指明该关键字：

* **示例：** OpenAPI 的 `nullable` 和自定义的 `x-order`。
* **来源：** Pydantic 的 `json_schema_extra`、Zod 的 `.meta()`、ArkType 的 `.configure()`，或您作为严格工具发送的 MCP 服务器 schema。用于 JSON 输出的 Python 和 TypeScript 辅助工具会将这些关键字移入 `description`。严格工具和原始 schema 会保留它们，因此请在这些地方将其删除。
* **替代 `nullable`：** 使用包含 `null` 的类型列表，例如 `"type": ["string", "null"]`。如果 schema 包含 `enum`、`const` 或 `allOf`，请将其作为 `anyOf` 的一个分支，并将 `{"type": "null"}` 作为另一个分支。

以下关键字仅在对象上或与 `anyOf` 或 `$ref` 并列使用时才会返回 400 错误。在其他位置，API 会接受它们但不会强制执行：

* `example`
* Pydantic 的 `ge`、`gt`、`le` 和 `lt`
* Pydantic 的 `multiple_of`、`max_digits` 和 `decimal_places`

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

请按键而不是按位置读取值：

* **必需属性：** 在 JSON 输出中，它们会保持您 schema 中 `properties` 的顺序。
* **可选属性：** 对于大多数 schema，它们可以出现在任意位置。
* **严格工具输入：** 属性可以以任意顺序出现。

为避免在任何模型上丢失值，一种好的做法是将每个属性设为必需，并对您的输入中可能缺少的值允许 `null`。在 Claude 5.5 及更早的模型上，允许 `null` 的属性会计入[联合类型限制](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/earlier-models#complexity-limits)。请参阅结构化输出故障排除中的[某个值是编造的或缺失](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#a-value-is-made-up-or-missing)和[数组在第一个项目后停止](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#an-array-stops-after-its-first-item)。

## Schema 复杂度限制

API 会编译您的 JSON schema。越复杂的 schema 编译所需时间越长。为防止编译时间过长，API 会限制您的 schema 的复杂程度。

### 显式限制

唯一的显式限制是每个请求中最多 256 个带有 `strict: true` 的工具。

### 其他内部限制

编译后的 schema 大小还受其他内部限制的约束。可选参数、联合类型、嵌套对象和工具数量等功能会相互作用，可能使编译结果变得不成比例地庞大。即使请求满足显式限制，也可能超出这些限制。

超出内部限制的请求会返回 400 错误，消息为 `Schema is too complex for compilation.`。该错误表示您的 schema 的综合复杂度超出了可高效编译的范围。作为最终限制，API 还强制执行 **180 秒的编译超时**。通过显式检查但生成了非常大的编译结果的 schema 可能会达到该超时。要解决这两种问题，请[降低 schema 的复杂度](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting#tips-for-reducing-schema-complexity)。

## Schema 编译

API 会在 Claude 运行之前编译 JSON 输出 schema，对于较大的 schema，这可能会增加延迟。对 schema 的任何更改（包括 `description`）之后都会进行编译，并且对同一 schema 也可能再次进行编译。

带有 JSON 输出 schema 的请求可能会在 Claude 运行之前返回以下错误之一：

* **429 `rate_limit_error`**，错误代码为 `schema_compilation_rate_limit_exceeded`。您的组织已用完其编译时间配额，例如由于发送了许多不同的 schema。此时，之前已编译过的 schema 也可能收到此错误。请稍后重试，或减少发送的不同 schema 的数量。在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，这种情况会返回 529 错误。
* **529 `overloaded_error`**，在 API 忙于编译 schema 时返回。请稍后重试。

在批处理中，API 会重试请求，直到批处理过期。

以下请求更有可能收到这些错误，即使只使用一个 schema。请以较慢的速度发送它们：

* 在 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 上的请求
* 来自启用了 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)的组织的请求
* 在使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)的工作区中的请求

## 后续步骤

<CardGroup cols={2}>
  <Card title="结构化输出故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/troubleshooting">
    修复被截断的 JSON、schema 错误以及意外的值。
  </Card>

  <Card title="结构化输出 SDK 辅助工具" icon="terminal" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers">
    SDK 如何转换 schema，以及 Java、PHP 和 Ruby 的选项。
  </Card>
</CardGroup>
