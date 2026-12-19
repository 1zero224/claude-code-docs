---
title: Rust SDK
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust
description: 安装和配置 Anthropic Rust SDK，支持异步调用、类型化的请求和响应以及流式传输辅助工具
---

Anthropic Rust 库让您可以在 Rust 应用程序中便捷地访问 Claude API。它是异步的，并且每个请求和响应都有类型。

<Info>
  Rust SDK 目前处于 beta 阶段。1.0 版本之前的次要版本可能包含破坏性变更。
</Info>

## 安装

将 SDK 和 [Tokio 运行时](https://tokio.rs)添加到您的项目中：

```bash
cargo add anthropic
cargo add tokio --features macros,rt-multi-thread
```

## 要求

Rust 1.94.1 或更高版本。

## 用法

```rust
use anthropic::Client;
use anthropic::types::messages::{MessageCreateParams, MessageParam};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let params = MessageCreateParams::new(
        "claude-opus-5-5",
        [MessageParam::user("Hello, Claude")],
        1024, // max_tokens
    );
    let message = client.messages().create(params).await?;
    println!("{}", message.text());
    Ok(())
}
```

要在代码中配置客户端，请使用 `ClientBuilder::from_env()`：

```rust
let client = anthropic::ClientBuilder::from_env()
    .api_key("my-anthropic-api-key")
    .build()?;
```

有关包括 Workload Identity Federation（工作负载身份联合）在内的身份验证选项，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)。如果您的 API 密钥是限定到组织的[个人或服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)，请在 `anthropic-workspace-id` 请求标头中设置工作区 ID。有关此 SDK 的按请求设置选项，请参阅开发者 API 密钥页面上的[选择工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)。

### 请求参数

`new()` 接受必需参数。使用同名方法设置可选参数：

```rust
use anthropic::types::messages::{EffortLevel, OutputConfig, ThinkingConfigAdaptive};

let question = MessageParam::user("Hello, Claude");
let params = MessageCreateParams::new("claude-opus-5-5", [question], 1024)
    .system("Be brief.")
    .thinking(ThinkingConfigAdaptive::new())
    .output_config(OutputConfig::new().effort(EffortLevel::High));
let message = client.messages().create(params).await?;
```

### 内容块

`text()` 返回回复的文本。要读取其他内容，请对其内容块进行匹配：

```rust
use anthropic::types::messages::ContentBlock;

let message = client.messages().create(params).await?;
for block in &message.content {
    match block {
        ContentBlock::Thinking(block) => println!("Thinking: {}", block.thinking),
        ContentBlock::Text(block) => println!("{}", block.text),
        _ => {}
    }
}
```

### 对话

要继续对话，请将回复和您的下一条消息添加到参数中：

```rust
let reply = client.messages().create(&params).await?;
let params = params
    .add_message(reply)
    .add_message(MessageParam::user("Tell me more."));
let reply = client.messages().create(&params).await?;
```

### 图像和文档

可以从字节、URL、base64 数据或[已上传的文件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#file-uploads)创建图像和文档：

```rust
use anthropic::types::messages::{
    Base64ImageSourceMediaType, ContentBlockParam, DocumentBlockParam, ImageBlockParam,
    MessageParam,
};

let chart = std::fs::read("chart.png")?;
let question = MessageParam::user([
    ImageBlockParam::from_bytes(chart, Base64ImageSourceMediaType::Png).into(),
    ImageBlockParam::from_url("https://example.com/photo.jpg").into(),
    ImageBlockParam::from_base64("iVBORw0KGgo=", Base64ImageSourceMediaType::Png).into(),
    DocumentBlockParam::from_file_id("file_abc123").into(),
    ContentBlockParam::text("How do these compare?"),
]);
```

## 流式传输

`create_stream()` 会在事件到达时返回它们。在 `.await` 之前调用 `accumulate()` 即可同时构建消息：

```rust
let mut stream = client.messages().create_stream(params).accumulate().await?;
while let Some(event) = stream.try_next().await? {
    if let Some(text) = event.text_delta() {
        print!("{text}");
    }
}
let message = stream.final_message().await?;
println!("\n{} output tokens", message.usage.output_tokens);
```

要取消流或任何其他尚未完成的请求，只需将其 drop 即可。

对于 `max_tokens` 值较大的回复，请使用流式传输，因为如果不以流式传输方式获取，SDK 会返回错误。如果只需要最终完成的消息，可以跳过循环：

```rust
let call = client.messages().create_stream(params.max_tokens(64_000));
let message = call.accumulate().await?.final_message().await?;
```

## 工具使用

将工具的输入定义为 Rust 类型，而不是手动编写 JSON schema。[`schemars`](https://docs.rs/schemars) 会根据类型及其文档注释派生出 schema，而 `parse_input()` 会以该类型返回每个工具调用的输入：

```rust
use anthropic::types::messages::{StopReason, Tool, ToolInputSchema};

#[derive(serde::Deserialize, schemars::JsonSchema)]
struct GetWeather {
    /// The city to look up
    city: String,
}

let schema = ToolInputSchema::try_from(schemars::schema_for!(GetWeather).to_value())?;
let tool = Tool::new("get_weather", schema).description("Get the weather in a city");

let question = MessageParam::user("What's the weather in Paris?");
let mut params =
    MessageCreateParams::new("claude-opus-5-5", [question], 1024).add_tool(tool);
let mut reply = client.messages().create(&params).await?;

// 持续响应工具调用，直到 Claude 完成
while reply.stop_reason == Some(StopReason::ToolUse) {
    let results: Vec<_> = reply
        .tool_uses()
        .map(|call| match call.parse_input::<GetWeather>() {
            Ok(input) => call.result(format!("It's sunny in {}", input.city)),
            Err(error) => call.error_result(error.to_string()),
        })
        .collect();
    params = params
        .add_message(reply)
        .add_message(MessageParam::user(results));
    reply = client.messages().create(&params).await?;
}
println!("{}", reply.text());
```

## 结构化输出

启用 `schemars` [Cargo 特性](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#cargo-features)后，`parse()` 会让 Claude 以与您的 Rust 类型相匹配的 JSON 进行回复，并对其进行反序列化：

```rust
#[derive(serde::Deserialize, schemars::JsonSchema)]
struct Order {
    product: String,
    /// Unit price in dollars
    price: f64,
}

let question = MessageParam::user("Extract the order: one notebook for $4.50");
let params = MessageCreateParams::new("claude-opus-5-5", [question], 1024);
let reply = client.messages().parse::<Order>(params).await?;

let order = reply.parsed_output?;
println!("{}: ${}", order.product, order.price);
```

有关结构化输出的更多信息，请参阅[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)。

## 错误处理

调用失败时会返回 `CallError`。对 `CallError::Api` 进行匹配，即可处理[来自 API 的错误](https://platform.claude.com/docs/zh-CN/api/errors)，例如 “rate limit”（速率限制）：

```rust
use anthropic::{ApiErrorKind, CallError};

match client.messages().create(params).await {
    Ok(message) => println!("{}", message.text()),
    Err(CallError::Api(error)) if error.kind() == ApiErrorKind::RateLimit => {
        eprintln!("Rate limited: {error}");
    }
    Err(error) => return Err(error.into()),
}
```

### 响应验证

如果响应与其类型不匹配，调用会返回 `Decode` 错误。对该错误调用 `unvalidated()` 可以逐个字段读取响应：

```rust
use anthropic::CallError;
use anthropic::types::messages::Message;

match client.messages().create(params).await {
    Ok(message) => println!("{}", message.id),
    Err(CallError::Decode(error)) => {
        eprintln!("{error}");
        if let Some(message) = error.unvalidated::<Message>() {
            println!("{}", message.id()?);
        }
    }
    Err(error) => return Err(error.into()),
}
```

## 重试

默认情况下，SDK 会对某些错误最多重试两次（总共尝试三次）。它会重试连接错误、超时、408 Request Timeout、409 Conflict、429 Too Many Requests 以及 5xx 服务器错误。

如果响应带有 `x-should-retry` 标头（`true` 或 `false`），SDK 会遵循该标头而不是状态码。在两次尝试之间，SDK 会按照 `retry-after` 标头指定的时长等待，否则使用短暂的指数退避。

为避免创建重复资源，SDK 对某些创建方法（例如 `client.messages().batches().create()`）仅在收到 429 或无法连接时才会重试。

使用 `max_retries()` 配置或禁用重试：

```rust
use anthropic::ClientBuilder;

// 为所有请求配置默认值：
let client = ClientBuilder::from_env().max_retries(0).build()?;
// 或者，按请求单独配置：
let message = client.messages().create(params).max_retries(5).await?;
```

## 超时

默认情况下，请求会在 10 分钟后超时。使用 `timeout()` 可以为客户端或单个请求更改此设置：

```rust
use anthropic::ClientBuilder;
use std::time::Duration;

// 为所有请求配置默认值：
let client = ClientBuilder::from_env()
    .timeout(Duration::from_secs(60))
    .build()?;
// 或者，按请求单独配置：
let message = client
    .messages()
    .create(params)
    .timeout(Duration::from_secs(20))
    .await?;
```

## 分页

列表方法一次返回一页。使用 `auto_pager()` 可以读取所有条目，SDK 会根据需要获取更多页面：

```rust
use anthropic::types::models::ModelListParams;

let mut models = client.models().list(ModelListParams::new()).auto_pager();
while let Some(model) = models.try_next().await? {
    println!("{}", model.id);
}
```

## 文件上传

从磁盘或内存上传文件，然后在消息中使用其 ID：

```rust
use anthropic::Upload;
use anthropic::types::messages::DocumentBlockParam;

// 从磁盘：
let upload = Upload::from_path("report.pdf")
    .await?
    .content_type("application/pdf");
// 或者，从内存：
let upload = Upload::from_bytes("Crabs walk sideways.", "notes.txt").content_type("text/plain");

let file = client.files().upload(upload).await?;
let document = DocumentBlockParam::from_file_id(&file.id);
```

## 响应标头

在调用中添加 `with_response()` 即可获取状态、标头和正文：

```rust
let response = client.messages().create(params).with_response().await?;
println!("{} {:?}", response.status(), response.headers());
println!("{}", response.into_body().text());
```

## 中间件

中间件会在每个请求前后运行您的代码，例如用于记录日志。有关更多信息，请参阅 [SDK 中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware)。

```rust
use anthropic::{ClientBuilder, middleware};

let log = middleware::from_fn(|request, next| async move {
    let response = next.run(request).await?;
    println!("{}", response.status());
    Ok(response)
});
let client = ClientBuilder::from_env().middleware(log).build()?;
```

## 日志

SDK 通过 [`tracing` crate](https://docs.rs/tracing) 记录日志。要查看每个请求和响应，请添加一个 subscriber（例如 `tracing_subscriber::fmt::init()`），并使用 `RUST_LOG=anthropic=debug` 运行您的程序。

## OpenTelemetry 追踪

启用 `opentelemetry-0_33` [Cargo 特性](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#cargo-features)后，SDK 会为每个请求向您的应用程序注册的 OpenTelemetry tracer provider 发出一个 span。`telemetry` 的 [docs.rs 参考文档](https://docs.rs/anthropic)展示了设置方法。

## 测试

启用 `test-util` [Cargo 特性](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#cargo-features)后，您可以使用模拟客户端测试您的代码。在模拟客户端上排队响应，并检查它记录的请求：

```rust
use anthropic::transport::mock::MockHttpClient;
use anthropic::types::messages::Message;

let api = MockHttpClient::new();
api.push_message(Message::mock("Hi!"));

let message = api.client().messages().create(params).await?;
assert_eq!(message.text(), "Hi!");
assert_eq!(api.last_request().json()["max_tokens"], 1024);
```

## Beta 功能

要使用 beta API 功能，请使用 `anthropic::types::beta` 中的类型调用 `client.beta()`，并通过 `add_beta()` 指定该 beta 的名称：

```rust
use anthropic::types::beta::AnthropicBeta;
use anthropic::types::beta::messages::{BetaMessageParam, MessageCreateParams};

let question = BetaMessageParam::user("Hello, Claude");
let params = MessageCreateParams::new("claude-opus-5-5", [question], 1024)
    .add_beta(AnthropicBeta::ContextManagement2025_06_27);
let message = client.beta().messages().create(params).await?;
```

## 向前兼容性

您可以使用 SDK 尚无对应类型的 API 功能。使用 `extra_field()` 发送参数。要读取响应字段，请使用 `serde_json` crate（`cargo add serde_json`）将响应转换为 JSON：

```rust
let message = client
    .messages()
    .create(params.extra_field("new_parameter", true))
    .await?;
let fields = serde_json::to_value(&message)?;
println!("{}", fields["new_field"]); // null if the response has no such field
```

要调用 SDK 尚无对应方法的端点，请使用客户端的 `get()`、`post()` 以及其他 HTTP 方法：

```rust
let body = serde_json::json!({"name": "my-widget"});
let widget: serde_json::Value = client.post("/v1/widgets").json_body(&body).await?;
```

## 平台集成

SDK 为每个云平台都提供了一个客户端。启用该平台的 [Cargo 特性](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#cargo-features)，并从 `anthropic::platforms` 导入其模块：

| 平台 | 特性 | 模块 |
| ----- | ----- | ----- |
| [Amazon Bedrock (`bedrock-mantle`)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock) | `bedrock` | `bedrock_mantle` |
| [Amazon Bedrock (`bedrock-runtime`)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy) | `bedrock` | `bedrock` |
| [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) | `aws` | `aws` |
| [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed) | `vertex` | `vertex` |
| [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) | `google-cloud` | `google_cloud` |
| [Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry) | `foundry` | `foundry` |

例如，使用 `vertex` 特性：

```rust
use anthropic::platforms::vertex;

let client = vertex::ClientBuilder::from_env()
    .region("global")
    .project("my-project")
    .build()?;
```

## Cargo 特性

要启用某个特性，请运行 `cargo add anthropic --features <feature>`。

| 特性 | 新增内容 |
| ----- | ----- |
| `admin` | [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) |
| `schemars` | 从您的类型派生的 JSON schema，用于[结构化输出](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#structured-outputs) |
| `bedrock`、`aws`、`vertex`、`google-cloud`、`foundry` | 适用于[云平台](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#platform-integrations)的客户端 |
| `opentelemetry-0_33` | [OpenTelemetry span](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#open-telemetry-tracing) |
| `test-util` | 用于测试的[模拟客户端](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#testing) |
| `native-tls` | 使用系统的 TLS 库代替 rustls |

[docs.rs 参考文档](https://docs.rs/anthropic)列出了其他特性。

## 语义化版本控制

SDK 遵循 [Cargo 所定义的 SemVer](https://doc.rust-lang.org/cargo/reference/semver.html)。

对 Claude API 的每个请求都会使用一个 API 版本。此版本的 SDK 发送的是 `2026-10-21`。

如需提问、报告错误或提出建议，请[在 GitHub 上提交 issue](https://github.com/anthropics/anthropic-sdk-rust/issues)。

## 其他资源

* [GitHub 仓库](https://github.com/anthropics/anthropic-sdk-rust)
* [docs.rs 上的参考文档](https://docs.rs/anthropic)
* [API 概述](https://platform.claude.com/docs/zh-CN/api/overview)
* [流式传输消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)
