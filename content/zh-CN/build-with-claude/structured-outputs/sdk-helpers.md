---
title: 结构化输出 SDK 辅助工具
url: https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers
description: SDK 如何为结构化输出转换 schema，以及 Java、PHP 和 Ruby 中的 schema 选项。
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

## SDK 转换的工作原理

大多数 SDK 辅助工具会按以下步骤转换使用了不受支持功能的 schema：

1. **移除不受支持的约束**（例如 `minimum`、`maximum`、`minLength`、`maxLength`）。
2. **更新描述**，将每个不受支持的约束添加到字段的描述中（例如 `{minimum: 100}`）。
3. 为所有对象**添加 `additionalProperties: false`**。
4. **过滤字符串格式**，仅保留受支持的列表。
5. 如果辅助工具会验证响应，则根据您的原始 schema 及其所有约束**验证响应**。

Claude 接收的是简化后的 schema。例如，带有 `minimum: 100` 的字段在发送的 schema 中会变成普通整数，SDK 会将 `{minimum: 100}` 添加到该字段的描述中。会验证响应的辅助工具仍会在您的代码中根据 `minimum: 100` 检查响应。

Java SDK 不会转换 schema。它的[本地 schema 验证](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#local-schema-validation)会拒绝不受支持的约束。

## Java

请将您的 schema 类声明为顶层类或 `static` 嵌套类。SDK 使用 Jackson Databind 库（`com.fasterxml.jackson.databind`）将 JSON 响应反序列化为您的类实例，而 Jackson 无法实例化非静态内部类。

### 泛型类型擦除

Java 会在类的元数据中保留字段的泛型类型信息，但在其他作用域中会发生 “generic type erasure”（泛型类型擦除）。虽然可以从类型为 `List<Book>` 的 `BookList.books` 字段派生出 JSON schema，但无法从相同类型的局部变量派生出有效的 JSON schema。

### 转换错误

如果在将 JSON 响应转换为 Java 类实例时发生错误，错误消息会包含 JSON 响应以帮助诊断。如果您的 JSON 响应可能包含敏感信息，请避免直接记录它，或确保从错误消息中删除任何敏感细节。

### 本地 schema 验证

结构化输出支持 [JSON Schema 语言的一个子集](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#json-schema-limitations)。SDK 会根据类自动生成与该子集相符的 schema。`outputConfig(Class<T>)` 方法会对从指定类派生的 schema 执行验证检查。

* **本地验证：** SDK 在不发送请求的情况下验证 schema。
* **远程验证：** API 在收到请求时也会验证 JSON schema。
* **版本兼容性：** 如果 SDK 版本过旧，本地验证可能会拒绝远程验证所接受的 schema。
* **禁用本地验证：** 如果遇到兼容性问题，请传入 `JsonSchemaLocalValidation.NO`：

```java
import com.anthropic.core.JsonSchemaLocalValidation;
// ...

static class BookList {
    public List<String> books;
}

void main() {
    StructuredMessageCreateParams<BookList> createParams = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(2048)
        .outputConfig(BookList.class, JsonSchemaLocalValidation.NO)
        .addUserMessage("List some famous late twentieth century novels.")
        .build();
}
```

### 流式传输

结构化输出同样适用于 “streaming”（流式传输）。由于响应以流事件的形式到达，您需要先累积完整的响应，然后再反序列化 JSON。

使用 `MessageAccumulator` 从流中收集 JSON 字符串。累积完成后，调用 `MessageAccumulator.message(Class<T>)` 将累积的 `Message` 转换为 `StructuredMessage`，后者会自动将 JSON 反序列化为您的 Java 类。

### JSON schema 属性

当 SDK 从您的 Java 类派生 JSON schema 时，默认会包含由 `public` 字段或 `public` getter 方法表示的所有属性，并排除非 `public` 的字段和 getter 方法。

要更改包含的内容，请使用 [Jackson 注解](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/sdk-helpers#annotations-jackson-and-swagger)。

如果您定义了带有 `public` getter 方法的 `private` 字段，SDK 会根据 getter 派生属性名（例如，带有 `public` 方法 `getMyValue()` 的 `private` 字段 `myValue` 会生成 `"myValue"` 属性）。要使用非常规的 getter 名称，请使用 `@JsonProperty` 注解该方法。

每个类必须为 JSON schema 定义至少一个属性。如果没有任何字段或 getter 方法能够生成 schema 属性，就会发生验证错误，例如以下情况：

* 类中没有字段或 getter 方法
* 所有 `public` 成员都使用了 `@JsonIgnore` 注解
* 所有非 `public` 成员都缺少 `@JsonProperty` 注解
* 某个字段使用了 `Map` 类型，这会生成空的 `"properties"` 字段（要避免这种情况，请参阅[具有任意键的对象](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#objects-with-arbitrary-keys)）

### 组合与继承

在定义 JSON schema 时，您的 Java 类可以使用组合和继承来共享结构。每种模式对输出结构的影响不同。

**组合**会生成嵌套的 JSON 输出。从组合了 `A` 和 `B` 的类 `Composed` 派生 schema：

```java
static class A {
    public String a;
}

static class B {
    public String b;
}

static class Composed {
    public A composedA;
    public B composedB;
}
```

JSON 输出具有如下嵌套结构：

```json Output
{
  "composedA": { "a": "hello" },
  "composedB": { "b": "world" }
}
```

**继承**会生成扁平的 JSON 输出。从继承 `Base` 的类 `Derived` 派生 schema：

```java
static class Base {
    public String a;
}

static class Derived extends Base {
    public String b;
}
```

JSON 输出具有如下扁平结构：

```json Output
{
  "a": "hello",
  "b": "world"
}
```

### 注解（Jackson 和 Swagger）

您可以使用 Jackson Databind 注解来丰富从 Java 类派生的 JSON schema：

```java
import com.fasterxml.jackson.annotation.JsonClassDescription;
import com.fasterxml.jackson.annotation.JsonIgnore;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;

static class Person {

    @JsonPropertyDescription("The first name and surname of the person")
    public String name;

    public int birthYear;

    @JsonPropertyDescription("The year the person died, or 'present' if the person is living.")
    public String deathYear;
}

@JsonClassDescription("The details of one published book")
static class Book {

    public String title;
    public Person author;

    @JsonPropertyDescription("The year in which the book was first published.")
    public int publicationYear;

    @JsonIgnore
    public String genre;
}

static class BookList {
    public List<Book> books;
}
```

注解摘要：

* `@JsonClassDescription`：为类添加描述
* `@JsonPropertyDescription`：为字段或 getter 方法添加描述
* `@JsonIgnore`：从 schema 中排除 `public` 字段或 getter
* `@JsonProperty`：在 schema 中包含非 `public` 字段或 getter

如果您使用 `@JsonProperty(required = false)`，SDK 会忽略 `false` 值。从类派生的 schema 始终将所有属性标记为必需。

您还可以使用 Swagger Core（OpenAPI 3）的 `@Schema` 和 `@ArraySchema` 注解来设置特定类型的约束：

```java
import io.swagger.v3.oas.annotations.media.ArraySchema;
import io.swagger.v3.oas.annotations.media.Schema;

static class Article {

    @ArraySchema(minItems = 1)
    public List<String> authors;

    public String title;

    @Schema(format = "date")
    public String publicationDate;

    public int pageCount;
}
```

本地验证会检查您是否使用了任何不受支持的约束关键字，但不会在本地验证约束值。例如，不受支持的 `"format"` 值可能会通过本地验证，但会导致远程错误。

如果您同时使用 Jackson 和 Swagger 注解来设置同一个 schema 字段，则 Jackson 注解优先。

## PHP

### 类型推断

SDK 将原生 PHP 8 属性类型映射到 JSON Schema：

| PHP 类型 | JSON Schema |
| ----- | ----- |
| `string` | `"string"` |
| `int` | `"integer"` |
| `float` | `"number"` |
| `bool` | `"boolean"` |
| `array` | `"array"`（请参阅此表后的段落） |
| `?type`（可为 null） | 可选字段 |
| 实现 `StructuredOutputModel` 的类 | 嵌套对象 |

对于 `array` 属性，只有当元素类型是通过 `#[Constrained(itemClass: MyModel::class)]` 或 `/** @var MyModel[] */` 文档块声明的嵌套 `StructuredOutputModel` 时，SDK 才会添加 `items` schema。标量数组（`string[]`、`int[]`）会生成无约束的 `{"type":"array"}`。

所有不可为 null 的属性都会成为必需字段。

### 约束

使用 `#[Constrained]` 属性添加约束：

```php
use Anthropic\Lib\Attributes\Constrained;
use Anthropic\Lib\Concerns\StructuredOutputModelTrait;
use Anthropic\Lib\Contracts\StructuredOutputModel;

class Address implements StructuredOutputModel { use StructuredOutputModelTrait; public string $street; }

class Profile implements StructuredOutputModel
{
    use StructuredOutputModelTrait;

    #[Constrained(description: 'Age in years', minimum: 0, maximum: 150)]
    public int $age;

    #[Constrained(format: 'email')]
    public string $email;

    #[Constrained(itemClass: Address::class, minItems: 1)]
    public array $addresses;
}
```

**由 API 强制执行的约束**（在 schema 中发送）：`description`、`format`、`const`、`itemClass`、`minItems`（仅限 0 或 1）。

**由 SDK 验证的约束**（从发送的 schema 中移除、附加到描述中，并根据响应进行验证）：`minimum`、`maximum`、`multipleOf`、`minLength`、`maxLength`。

## Ruby

Ruby SDK 支持额外的模型定义功能，以生成更丰富的 schema：

* **`doc:` 关键字：** 为字段添加描述，使 schema 输出信息更丰富
* **`Anthropic::ArrayOf[T]`：** 类型化数组。请将数组级约束（`min_items:`、`max_items:`）作为 `required`/`optional` 上的关键字传入，而不是传给 `ArrayOf` 本身
* **`Anthropic::EnumOf[:a, :b]`：** 具有受限值的枚举字段
* **`Anthropic::UnionOf[T1, T2]`：** 映射到 `anyOf` 的联合类型

```ruby
class FamousNumber < Anthropic::BaseModel
  required :value, Float
  optional :reason, String, doc: "why is this number mathematically significant?"
end

class Output < Anthropic::BaseModel
  required :numbers, Anthropic::ArrayOf[FamousNumber], min_items: 3, max_items: 5
end

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [{ role: "user", content: "give me some famous numbers" }],
  output_config: { format: Output }
)

message.parsed_output
# => #<Output numbers=[#<FamousNumber value=3.14159... reason="Pi is...">...]>
```

## 后续步骤

<CardGroup cols={2}>
  <Card title="结构化输出 schema 规则" icon="check" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules">
    支持的 JSON Schema 功能、属性顺序、复杂度限制和 schema 编译。
  </Card>

  <Card title="为结构化输出使用原始 JSON schema" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/raw-json-schema">
    从文件、OpenAPI 规范或代码发送 schema。
  </Card>
</CardGroup>
