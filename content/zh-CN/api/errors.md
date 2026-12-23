---
title: Claude API 错误
url: https://platform.claude.com/docs/zh-CN/api/errors
description: 了解 Claude API 返回的 HTTP 状态码、错误响应结构和请求 ID，并使用 SDK 的类型化异常处理错误。
---

要查找某个 API 错误对应的 SDK 错误，请参阅 [SDK 错误类型](https://platform.claude.com/docs/zh-CN/api/errors#sdk-error-types)。要在代码中捕获它，请参阅[处理错误](https://platform.claude.com/docs/zh-CN/api/handle-errors)。有关 TLS 失败，请参阅 [TLS 握手错误](https://platform.claude.com/docs/zh-CN/api/errors#tls-handshake-errors)。

## HTTP 错误

API 遵循可预测的 HTTP 错误代码格式：

* 400 - `invalid_request_error`：您的请求格式或内容存在问题。API 也可能将此错误类型用于本节未列出的其他 4XX 状态码。当用量达到您为组织或工作区[设置的支出限制](https://platform.claude.com/docs/zh-CN/api/rate-limits#setting-your-own-spend-limit)时，API 也会返回 400。[Claude Code 工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#claude-code-workspace)上的限制属于例外：它们可能改为返回 429。如果消息指出了您请求中的某个问题，请在[常见验证错误](https://platform.claude.com/docs/zh-CN/api/errors#common-validation-errors)中查找。

* 401 - `authentication_error`：您的凭据存在问题（例如，API 密钥格式错误、已被撤销或已过期；请参阅[密钥过期](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-expiration)）。在 Claude Platform on AWS 上，这也可能表示您的 AWS 凭据或 SigV4 签名存在问题。有关您可以发送的凭据，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)。要创建密钥，请参阅[获取您的 Claude API 密钥](https://platform.claude.com/docs/zh-CN/get-api-key)。

  在 Claude Models on Google Cloud (Anthropic managed) 上，401 可能表示您的 [Google Cloud 凭证](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication)存在问题。

  如果 401 错误的消息以 `CORS requests are not allowed for this Organization` 开头，则问题并不在于您的凭据。该请求包含了 `Origin` 标头（浏览器会添加此标头），而您的组织或工作区上的某项设置阻止了直接从浏览器发送的请求。该消息后续为 `because of custom retention settings` 或 `because of its settings`。第一种结尾仅在数据保留安排（例如 “zero data retention”（零数据保留），即 ZDR）下出现。第二种结尾适用于其他所有阻止浏览器请求的设置。对浏览器请求做任何更改都无法解决此问题，因此请从您自己的后端发送请求；请参阅[基于浏览器的应用程序](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#browser-based-applications)。

* 402 - `billing_error`：您的账单或付款信息存在问题。请在 [Claude Console](https://platform.claude.com) 中检查您的付款详情；如果您使用的是 Claude Platform on AWS，请在 AWS Marketplace 中检查。

* 403 - `permission_error`：您的 API 密钥没有使用指定资源的权限。请在 [Claude Console](https://platform.claude.com) 中检查您组织的访问权限和工作区设置。

  在 Claude Code 和 Claude Agent SDK 中，继续来自另一个组织的对话可能会导致 403。有关修复方法，请参阅[来自另一个组织的对话出现 403 错误](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking#another-organization-403)。

  在 Claude Models on Google Cloud (Anthropic managed) 上，Google Cloud 会在将每个请求转发给 Anthropic 之前对其进行检查。要修复 403，请执行以下操作：

  * 检查您的项目是否已启用 `claude.googleapis.com`。
  * 检查调用方的 [IAM 角色](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#iam-roles)是否允许该请求。
  * 如果 403 显示 `Permission 'UNKNOWN' denied`，请检查请求的路径。Google Cloud 不提供该路由，因此任何 IAM 角色都无法解决此问题。

* 404 - `not_found_error`：未找到所请求的资源。请检查端点路径以及请求 URL 中的所有资源 ID。

* 409 - `conflict_error`：请求与资源的当前状态冲突。例如，资源被并发修改，或者某个必须唯一的值已被使用。请解决冲突，然后重试请求。

* 413 - `request_too_large`：请求超过了允许的最大字节数。有关各端点的最大值，请参阅[请求大小限制](https://platform.claude.com/docs/zh-CN/api/errors#request-size-limits)。

* 429 - `rate_limit_error`：您的组织已达到[速率限制](https://platform.claude.com/docs/zh-CN/api/rate-limits)、达到其使用层级的每月支出上限，或达到 Claude Code 工作区的支出限制。层级支出上限导致的 429 没有 `retry-after` 标头，并且在访问恢复之前会持续失败；有关如何识别它，请参阅[达到支出上限](https://platform.claude.com/docs/zh-CN/api/rate-limits#reaching-your-spend-cap)。即使您未超出速率限制，用量急剧增加也可能导致 429；请参阅[爬坡限制](https://platform.claude.com/docs/zh-CN/api/rate-limits#ramp-limits)。

  要在代码中区分支出上限和速率限制，请检查[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes)。

  429 也可能带有错误代码 `schema_compilation_rate_limit_exceeded`。这表示您的组织已用完其编译 JSON 输出 schema 的时间配额。请稍后重试，或减少发送的不同 schema 数量。请参阅"结构化输出 schema 规则"中的 [Schema 编译](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-compilation)。

* 500 - `api_error`：Anthropic 系统内部发生了意外错误。如果响应的 `x-should-retry` 标头为 `false`，请不要重试（请参阅[重试](https://platform.claude.com/docs/zh-CN/api/errors#retries)）。如果错误持续存在，请携带[请求 ID](https://platform.claude.com/docs/zh-CN/api/errors#request-id) 联系支持团队。如果错误类型为 `timeout_error`，请参阅 504 条目。

* 504 - `timeout_error`：请求在处理过程中超时。API 也会以其他状态码返回 `timeout_error`，例如当请求在响应开始之前达到服务器的时间限制时返回 500。对于长时间运行的 Messages API 请求，请使用[流式传输 Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)。有关更多选项，请参阅[长请求](https://platform.claude.com/docs/zh-CN/api/errors#long-requests)。

* 529 - `overloaded_error`：API 暂时过载。

  <Warning>
    当 API 在所有用户范围内遇到高流量时，可能会出现 529 错误。
  </Warning>

  529 也可能表示 API 目前无法编译您的 JSON 输出 schema。请稍后重试。请参阅"结构化输出 schema 规则"中的 [Schema 编译](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs/schema-rules#schema-compilation)。

当通过 “server-sent events”（服务器发送事件），即 SSE 接收[流式传输](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming)响应时，错误可能在 API 返回 200 响应之后发生。在这种情况下，错误处理不遵循这些标准机制。有关流中错误的结构，请参阅[错误事件](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#error-events)。

SDK 不会重试流中的错误。要捕获此类错误，请参阅[处理流中的错误](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-an-error-in-a-stream)。

### 重试

默认情况下，SDK 最多会将失败的请求重试两次（总共尝试三次）。要更改重试次数，请在客户端上设置 `max_retries` (typescript, php: `maxRetries`; java: `.maxRetries()`; csharp: `MaxRetries`; go: `option.WithMaxRetries()`; rust: `.max_retries()`)。值为 `0` 时将关闭重试。

对于每次失败的尝试，SDK 会确定两件事：

* **SDK 是否重试：** 如果响应带有 `x-should-retry` 标头（`true` 或 `false`），SDK 会遵循该标头。否则，SDK 会重试连接错误、超时，以及状态码 408、409、429 和 500 及以上。
* **SDK 等待多长时间：** 如果响应带有 `retry-after` 标头，SDK 会按该标头指示的时长等待。否则，它会使用 0.5 到 8 秒的指数退避。

Go SDK 对某些创建方法进行重试的情形更少。请参阅 [Go SDK 中创建方法的重试](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/go#retries-for-create-methods)。

如果不使用 SDK，请在您自己的代码中遵循 `x-should-retry` 和 `retry-after`，并使用退避和重试次数限制。

## 请求大小限制

第一方 Claude API 强制执行以下请求大小限制。有关其他平台，请参阅 [API 概述](https://platform.claude.com/docs/zh-CN/api/overview#request-size-limits)。

| 端点类型 | 最大请求大小 |
| ----- | ----- |
| Messages API | 128 MB |
| Token Counting API | 128 MB |
| [Batch API](https://platform.claude.com/docs/zh-CN/build-with-claude/batch-processing) | 256 MB |
| [Files API](https://platform.claude.com/docs/zh-CN/build-with-claude/files) | 500 MB |

如果您超过这些限制，您将收到 413 `request_too_large` 错误。在第一方 Claude API 上，Cloudflare 会在请求到达 API 服务器之前返回此错误。

## 错误结构

API 始终以 JSON 形式返回错误，其中包含一个顶级 `error` 对象，该对象始终包含 `type` 和 `message` 值。响应还包括一个 `request_id` 字段，以便于跟踪和调试。例如：

```json JSON
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "message": "The requested resource could not be found."
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

根据 [API 版本控制策略](https://platform.claude.com/docs/zh-CN/api/versioning)，这些对象中的值可能会扩展，并且可能会出现新的 `type` 值。

### 错误代码

某些错误还带有错误代码，位于 `error.details.error_code` 中。一个 `type` 可以涵盖多种原因，而错误代码会指明其中一种。

例如，达到速率限制和达到您的[每月支出上限](https://platform.claude.com/docs/zh-CN/api/rate-limits#reaching-your-spend-cap)都会导致 429 `rate_limit_error`。在 Messages API 上，支出上限的响应会添加一个代码：

```json JSON
{
  "type": "error",
  "error": {
    "type": "rate_limit_error",
    "message": "You have reached your API usage limits: ...",
    "details": { "error_code": "enforced_spend_limit_reached" }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```

返回此 429 的其他 API（例如 Claude Managed Agents）不会添加该代码。在这些 API 中，只有 `message` 能区分这两种原因，而您不应在代码中匹配它。支出上限导致的 429 在访问恢复之前会持续失败，因此请限制您在收到 429 后的重试次数。

错误代码的集合可能会增加。如果某个错误没有代码，或者带有您无法识别的代码，请根据其 `type` 或 HTTP 状态进行处理。

有关完整的代码列表，请参阅 API 参考中的 [`ErrorDetails`](https://platform.claude.com/docs/zh-CN/api/$shared#error_details)。要查找某个方法可能返回的代码，请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)。

## SDK 错误类型

本节列出了针对每种错误在 SDK 中需要捕获或检查的内容。要编写处理程序，请参阅[处理错误](https://platform.claude.com/docs/zh-CN/api/handle-errors)。

<Tabs>
  <Tab title="Python">
    除非某行指明了其他位置，否则这些类都位于 `anthropic` 包中。一个类也会捕获其子类，因此请将范围更窄的类放在前面。例如，`RateLimitError` 也会捕获 `EnforcedSpendLimitReachedError`。

    | 要处理的情况 | 捕获 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | 其专属的类，例如 `anthropic.EnforcedSpendLimitReachedError`（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)） |
    | 400 | `BadRequestError` |
    | 401 | `AuthenticationError` |
    | 403 | `PermissionDeniedError` |
    | 404 | `NotFoundError` |
    | 409 | `ConflictError` |
    | 413 | `ContentTooLargeError` |
    | 422 | `UnprocessableEntityError` |
    | 429 | `RateLimitError` |
    | 504 | `GatewayTimeoutError` |
    | 529 | `OverloadedError` |
    | 所有 5xx，例如 500、504 和 529 | `InternalServerError` |
    | 所有错误响应 | `APIStatusError` |
    | 流中的错误事件 | `APIStatusError` |
    | 客户端超时（SDK 停止等待） | `APITimeoutError` |
    | 响应到达之前的所有连接失败（包括客户端超时） | `APIConnectionError` |
    | 在流传输中途断开或停滞的连接 | `httpx2.TransportError`（`httpx2` 是 SDK 的 HTTP 库） |
    | 此表中的所有错误，断开的流除外 | `APIError` |

    对于没有对应行的状态（例如 402），请捕获 `APIStatusError` 并比较其 `status_code`。

    要访问底层异常或原始响应，请参阅 [Python 中的错误处理](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/python#handling-errors)。
  </Tab>

  <Tab title="TypeScript">
    除非某行另有说明，否则这些类是 `Anthropic` 的属性。一个类也会捕获其子类，因此请将范围更窄的类放在前面。例如，`RateLimitError` 也会捕获 `EnforcedSpendLimitReachedError`。

    | 要处理的情况 | 捕获 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | 其专属的类，例如 `Anthropic.EnforcedSpendLimitReachedError`（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)） |
    | 400 | `BadRequestError` |
    | 401 | `AuthenticationError` |
    | 403 | `PermissionDeniedError` |
    | 404 | `NotFoundError` |
    | 409 | `ConflictError` |
    | 413 | `ContentTooLargeError` |
    | 422 | `UnprocessableEntityError` |
    | 429 | `RateLimitError` |
    | 504 | `GatewayTimeoutError` |
    | 529 | `OverloadedError` |
    | 所有 5xx，例如 500、504 和 529 | `InternalServerError` |
    | 客户端超时（SDK 停止等待） | `APIConnectionTimeoutError` |
    | 响应到达之前的所有连接失败（包括客户端超时） | `APIConnectionError` |
    | 在流传输中途断开的连接 | 来自 `client.messages.stream()` 的 `AnthropicError`。使用 `stream: true` 时，请捕获运行时自身的错误，例如 `TypeError`。 |
    | 流中的错误事件 | `APIError` |
    | 此表中的所有错误，断开的流除外 | `APIError` |

    对于没有对应行的状态（例如 402），请捕获 `APIError` 并比较其 `status`。

    要读取响应标头，请参阅[在 TypeScript 中处理错误](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#handling-errors)。
  </Tab>

  <Tab title="C#">
    除非某行指明了其他位置，否则这些类都位于 `Anthropic.Exceptions` 命名空间中。一个类也会捕获其子类，因此请将范围更窄的类放在前面。例如，`AnthropicRateLimitException` 也会捕获 `AnthropicEnforcedSpendLimitReachedException`。

    | 要处理的情况 | 捕获 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | 其专属的类，例如 `Anthropic.Models.AnthropicEnforcedSpendLimitReachedException`（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)） |
    | 400 | `AnthropicBadRequestException` |
    | 401 | `AnthropicUnauthorizedException` |
    | 403 | `AnthropicForbiddenException` |
    | 404 | `AnthropicNotFoundException` |
    | 409 | `AnthropicConflictException` |
    | 413 | `AnthropicContentTooLargeException` |
    | 422 | `AnthropicUnprocessableEntityException` |
    | 429 | `AnthropicRateLimitException` |
    | 504 | `AnthropicGatewayTimeoutException` |
    | 529 | `AnthropicOverloadedException` |
    | 所有 4xx | `Anthropic4xxException` |
    | 所有 5xx，例如 500、504 和 529 | `Anthropic5xxException` |
    | 所有错误响应 | `AnthropicApiException` |
    | 流中的错误事件 | `AnthropicSseException` |
    | 所有错误响应以及流中的所有错误事件 | `AnthropicServiceException` |
    | 响应到达之前的连接失败 | `AnthropicIOException` |
    | 在流传输中途断开的连接 | .NET 自身的 `IOException`，位于 `System.IO` 中 |
    | 客户端超时（SDK 停止等待） | .NET 自身的 `TaskCanceledException`，位于 `System.Threading.Tasks` 中 |
    | 此表中的所有错误，客户端超时和断开的流除外 | `AnthropicException` |

    对于没有专属行的状态（例如 402），请捕获 `Anthropic4xxException` 并比较其 `StatusCode`。
  </Tab>

  <Tab title="Go">
    Go SDK 只有一种错误类型 `*anthropic.Error`。您需要比较其字段，而不是捕获某个类。在此表中，`apierr` 是由 `errors.As()` 填充的 `*anthropic.Error` 变量。

    | 要处理的情况 | 检查 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | `apierr.ErrorCode() == anthropic.ErrorCodeEnforcedSpendLimitReached` |
    | 某一个 HTTP 状态 | `apierr.StatusCode == http.StatusTooManyRequests` |
    | 所有错误响应 | `errors.As(err, &apierr)` |
    | 流中的错误事件 | `errors.As(stream.Err(), &apierr)` |
    | 连接失败、客户端超时，或在流传输中途断开的连接 | 任何其他不为 `nil` 的 `err` |

    每个错误代码都有其专属的常量（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)）。

    要打印 `*anthropic.Error` 的原始请求和响应，请参阅 [Go 中的错误处理](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/go#error-handling)。
  </Tab>

  <Tab title="Java">
    除非某行指明了其他位置，否则这些类都位于 `com.anthropic.errors` 包中。一个类也会捕获其子类，因此请将范围更窄的类放在前面。例如，`RateLimitException` 也会捕获 `EnforcedSpendLimitReachedException`。

    | 要处理的情况 | 捕获 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | 其专属的类，例如 `com.anthropic.models.EnforcedSpendLimitReachedException`（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)） |
    | 400 | `BadRequestException` |
    | 401 | `UnauthorizedException` |
    | 403 | `PermissionDeniedException` |
    | 404 | `NotFoundException` |
    | 409 | `ConflictException` |
    | 413 | `ContentTooLargeException` |
    | 422 | `UnprocessableEntityException` |
    | 429 | `RateLimitException` |
    | 504 | `GatewayTimeoutException` |
    | 529 | `OverloadedException` |
    | 所有 5xx，例如 500、504 和 529 | `InternalServerException` |
    | 流中的错误事件 | `SseException` |
    | 所有错误响应以及流中的所有错误事件 | `AnthropicServiceException` |
    | 连接失败、客户端超时，或在流传输中途断开的连接 | `AnthropicIoException` |
    | 此表中的所有错误 | `AnthropicException` |

    对于没有对应行的状态（例如 402），请捕获 `AnthropicServiceException` 并比较其 `statusCode()`。

    错误的 `errorCode()` 和 `type()` 均返回 `Optional`。

    要读取响应标头，请参阅 [Java 中的错误处理](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/java#error-handling)。
  </Tab>

  <Tab title="PHP">
    除非某行指明了其他位置，否则这些类都位于 `Anthropic\Core\Exceptions` 命名空间中。一个类也会捕获其子类，因此请将范围更窄的类放在前面。例如，`RateLimitException` 也会捕获 `EnforcedSpendLimitReachedException`。

    | 要处理的情况 | 捕获 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | 其专属的类，例如 `Anthropic\EnforcedSpendLimitReachedException`（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)） |
    | 400 | `BadRequestException` |
    | 401 | `AuthenticationException` |
    | 403 | `PermissionDeniedException` |
    | 404 | `NotFoundException` |
    | 409 | `ConflictException` |
    | 413 | `ContentTooLargeException` |
    | 422 | `UnprocessableEntityException` |
    | 429 | `RateLimitException` |
    | 504 | `GatewayTimeoutException` |
    | 529 | `OverloadedException` |
    | 所有 5xx，例如 500、504 和 529 | `InternalServerException` |
    | 所有错误响应 | `APIStatusException` |
    | 流中的错误事件 | `APIStatusException` |
    | 响应到达之前的连接失败，或客户端超时 | `APIConnectionException` |
    | 在流传输中途断开的连接 | HTTP 客户端自身的异常，或者没有异常（请参阅此表之后的段落）。使用 Guzzle 7 时，连接重置会引发 PHP 的 `\RuntimeException`。 |
    | 此表中的所有错误，断开的流除外 | `APIException` |

    如果服务器在流传输中途关闭连接，流会在没有错误的情况下结束。请检查是否收到了 `message_stop` 事件。

    对于没有对应行的状态（例如 402），请捕获 `APIStatusException` 并比较其 `status`。

    要访问底层异常，请参阅 [PHP 中的错误处理](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/php#error-handling)。
  </Tab>

  <Tab title="Ruby">
    除非某行指明了其他位置，否则这些类都位于 `Anthropic::Errors` 模块中。一个类也会捕获其子类，因此请将范围更窄的类放在前面。例如，`RateLimitError` 也会捕获 `EnforcedSpendLimitReachedError`。

    | 要处理的情况 | 捕获 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | 其专属的类，例如 `Anthropic::EnforcedSpendLimitReachedError`（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)） |
    | 400 | `BadRequestError` |
    | 401 | `AuthenticationError` |
    | 403 | `PermissionDeniedError` |
    | 404 | `NotFoundError` |
    | 409 | `ConflictError` |
    | 413 | `ContentTooLargeError` |
    | 422 | `UnprocessableEntityError` |
    | 429 | `RateLimitError` |
    | 504 | `GatewayTimeoutError` |
    | 529 | `OverloadedError` |
    | 所有 5xx，例如 500、504 和 529 | `InternalServerError` |
    | 所有错误响应 | `APIStatusError` |
    | 流中的错误事件 | `APIStatusError` |
    | 客户端超时（SDK 停止等待） | `APITimeoutError` |
    | 所有连接失败（包括客户端超时和在流传输中途断开的连接） | `APIConnectionError` |
    | 此表中的所有错误 | `APIError` |

    对于没有对应行的状态（例如 402），请捕获 `APIStatusError` 并比较其 `status`。

    错误的 `error_code` 和 `type` 是 Symbol。

    要访问底层异常，请参阅 [Ruby 中的错误处理](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/ruby#handling-errors)。
  </Tab>

  <Tab title="Rust">
    失败的调用会返回 `CallError`，而在开始后失败的流会返回 `StreamError`。这些类型位于 `anthropic` crate 的根目录中，`ErrorCode` 位于 `anthropic::error` 中。第一个匹配的分支生效，因此请将范围更窄的模式放在前面。

    | 要处理的情况 | 匹配 |
    | ----- | ----- |
    | 某一个[错误代码](https://platform.claude.com/docs/zh-CN/api/errors#error-codes) | `CallError::Api(error) if error.error_code() == Some(&ErrorCode::EnforcedSpendLimitReached)`（请参阅[处理特定错误代码](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-a-specific-error-code)） |
    | 某一个 HTTP 状态，例如 429 | `CallError::Api(error) if error.kind() == ApiErrorKind::RateLimit` |
    | 所有 4xx | `CallError::Api(error) if error.is_client_error()` |
    | 所有 5xx，例如 500、504 和 529 | `CallError::Api(error) if error.is_server_error()` |
    | 所有错误响应 | `CallError::Api(error)` |
    | 流中的错误事件 | `StreamError::Event(error)` |
    | 客户端超时（SDK 停止等待） | `CallError::Timeout(error)`，或在流传输中途为 `StreamError::Timeout(error)` |
    | 连接失败 | `CallError::Connection(error)`，或在流传输中途为 `StreamError::Connection(error)` |

    对于没有对应 `ApiErrorKind` 变体的状态，请比较 `error.status()`。

    有关更多信息，请参阅 [Rust 中的错误处理](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/rust#handling-errors)。
  </Tab>
</Tabs>

上表按 HTTP 状态和错误代码划分，而不是按 `error.type` 划分：

* 带有 `overloaded_error` 的 503 算作 5xx，而不算作 529。
* 流中的错误事件永远不会匹配状态行或错误代码的类。其 HTTP 状态是流的 200，或者不存在。

如果要改为按 `error.type` 处理，请检查错误的 `type` (csharp: `Type`; go: `Type()`; java: `type()`; php: `getType()`; rust: `error_type()`)，如[处理流中的错误](https://platform.claude.com/docs/zh-CN/api/handle-errors#handle-an-error-in-a-stream)中所示。

## 请求 ID

每个 API 响应都包含一个唯一的 `request-id` 标头。此标头包含类似 `req_018EeWyXxfu5pfWkrYcMdjWG` 的值。相同的标识符在[错误响应正文](https://platform.claude.com/docs/zh-CN/api/errors#error-shapes)中显示为 `request_id` 字段。当就特定请求联系支持团队时，请包含此 ID 以帮助快速解决您的问题。

在 [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) 上，响应包含两个请求 ID：AWS 请求 ID（`x-amzn-requestid`，主要，在 CloudTrail 中建立索引）和 Anthropic 请求 ID（`request-id`，次要）。使用 AWS 请求 ID 进行 CloudTrail 查找，使用 Anthropic 请求 ID 处理 Anthropic 支持工单。

当 API 返回错误响应时，请从 SDK 错误的 `request_id` (typescript: `requestID`; csharp, go: `RequestID`; java: `requestId()`; php: `getRequestID()`; rust: `request_id()`) 中读取 ID。有关示例，请参阅[按类型捕获错误](https://platform.claude.com/docs/zh-CN/api/handle-errors#catch-errors-by-kind)。当请求成功时，请从响应中读取 ID。

Python、TypeScript 和 Rust SDK 在顶层响应对象上以 `_request_id` (rust: `request_id()`) 的形式公开请求 ID。C#、Go、Java 和 PHP SDK 通过其原始响应访问器公开请求 ID，Ruby SDK 则通过[中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware)公开。在除 Ruby 之外的所有 SDK 中，使用 `with_raw_response` (typescript: `.withResponse()`; java: `.withRawResponse()`; csharp: `WithRawResponse`; go: `option.WithResponseInto()`; php: `->raw`; rust: `.with_response()`) 读取任何其他[响应标头](https://platform.claude.com/docs/zh-CN/api/overview#response-headers)，例如 `anthropic-organization-id` 和 [`anthropic-workspace-id`](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#identify-the-workspace-behind-an-api-response)。在 Ruby 中，请使用相同的中间件。在 Claude Platform on AWS 上，还可以使用原始响应访问器读取 AWS 请求 ID（`x-amzn-requestid`）：

<CodeGroup>
  ```bash cURL
  # -i 会在响应体之前打印响应头，包括 request-id
  curl -sS -i https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-sonnet-5",
      "max_tokens": 1024,
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  ```bash CLI
  # 使用 --debug 时，request-id 标头会打印到 stderr：
  ant --debug messages create \
    --model claude-sonnet-5 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  message = client.messages.create(
      model="claude-sonnet-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(f"Request ID: {message._request_id}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const message = await client.messages.create({
    model: "claude-sonnet-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }]
  });
  console.log("Request ID:", message._request_id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  using var response = await client.WithRawResponse.Messages.Create(new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }]
  });
  Console.WriteLine($"Request ID: {response.RequestID}");
  ```

  ```go Go
  client := anthropic.NewClient()

  var response *http.Response
  _, err := client.Messages.New(
  	context.Background(),
  	anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeSonnet5,
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		},
  	},
  	option.WithResponseInto(&response),
  )
  if err != nil {
  	panic(err)
  }

  fmt.Println("Request ID:", response.Header.Get("request-id"))
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.core.http.HttpResponseFor;
  import com.anthropic.models.messages.Message;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      HttpResponseFor<Message> response = client.messages().withRawResponse().create(
          MessageCreateParams.builder()
              .model(Model.CLAUDE_SONNET_5)
              .maxTokens(1024)
              .addUserMessage("Hello, Claude")
              .build()
      );

      IO.println("Request ID: " + response.requestId().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->messages->raw->create([
      'model' => 'claude-sonnet-5',
      'maxTokens' => 1024,
      'messages' => [['role' => 'user', 'content' => 'Hello, Claude']],
  ]);
  echo 'Request ID: ' . $response->getHeaderLine('request-id') . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # 在每个请求的中间件中读取响应标头，该中间件会接收
  # SDK 解析之前的原始 HTTP 响应
  request_id = nil
  read_request_id = lambda do |request, call_next|
    response = call_next.call(request)
    # response.headers 中的键为小写
    request_id = response.headers["request-id"]
    response
  end

  client.messages.create(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    request_options: { middleware: [read_request_id] }
  )
  puts "Request ID: #{request_id}"
  ```

  ```python Python (Claude Platform on AWS)
  from anthropic import AnthropicAWS

  client = AnthropicAWS(aws_region="us-west-2")

  response = client.messages.with_raw_response.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  print(f"AWS request ID: {response.headers.get('x-amzn-requestid')}")
  message = response.parse()
  print(f"Anthropic request ID: {message._request_id}")
  ```

  ```typescript TypeScript (Claude Platform on AWS)
  import AnthropicAws from "@anthropic-ai/aws-sdk";

  const client = new AnthropicAws({ awsRegion: "us-west-2" });

  const { response: raw, request_id } = await client.messages
    .create({
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    })
    .withResponse();
  console.log("AWS request ID:", raw.headers.get("x-amzn-requestid"));
  console.log("Anthropic request ID:", request_id);
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(1024)
      .messages([question])
      .build();
  let message = client.messages().create(params).await?;
  println!("Request ID: {}", message.request_id().unwrap_or_default());
  ```
</CodeGroup>

有关其他语言的 Claude Platform on AWS 请求 ID 示例，请参阅[请求 ID](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#request-ids)。

## 长请求

<Warning>
  对于长时间运行的请求，尤其是超过 10 分钟的请求，请考虑使用[流式传输 Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming) 或 [Message Batches API](https://platform.claude.com/docs/zh-CN/api/messages/batches/create)。
</Warning>

避免在不使用[流式传输 Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming) 或 [Message Batches API](https://platform.claude.com/docs/zh-CN/api/messages/batches/create) 的情况下设置较大的 `max_tokens` 值：

* 某些网络可能会在不定的时间段后断开空闲连接，这 可能导致请求失败或超时，而无法收到来自 Anthropic 的响应。
* 不同网络的可靠性各不相同。[Message Batches API](https://platform.claude.com/docs/zh-CN/api/messages/batches/create) 允许您轮询结果，而不需要不间断的网络连接，从而帮助您 管理网络问题带来的风险。

如果您正在构建直接的 API 集成，设置 [TCP socket keep-alive](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/programming.html)（TCP 套接字保活）可以减少某些网络上空闲连接超时的影响。

[Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 会验证您的非流式 Messages API 请求预计不会超过 10 分钟的超时时间。它还会为 TCP keep-alive 设置套接字选项。

如果您不需要增量处理事件，SDK 可以为您消费流并返回完整的 `Message` 对象，与非流式调用返回的内容完全相同：

<CodeGroup exclude="shell:cURL">
  <CodeGroupItem language="cURL">
    curl 请求会打印原始流事件，无法将它们合并为最终消息。要从流中获取完整的 `Message` 对象，请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview)。
  </CodeGroupItem>

  ```bash CLI
  # CLI 以流式传输方式输出事件；--format jsonl 每行输出一个事件
  ant messages create --stream --format jsonl <<'YAML'
  model: claude-sonnet-5
  max_tokens: 128000
  messages:
    - role: user
      content: Write a detailed analysis...
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  with client.messages.stream(
      max_tokens=128000,
      messages=[{"role": "user", "content": "Write a detailed analysis..."}],
      model="claude-sonnet-5",
  ) as stream:
      message = stream.get_final_message()

  print(next(block.text for block in message.content if block.type == "text"))
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const stream = client.messages.stream({
    max_tokens: 128000,
    messages: [{ role: "user", content: "Write a detailed analysis..." }],
    model: "claude-sonnet-5"
  });

  const message = await stream.finalMessage();
  const textBlock = message.content.find((block) => block.type === "text");
  if (textBlock && textBlock.type === "text") {
    console.log(textBlock.text);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeSonnet5,
      MaxTokens = 128000,
      Messages = [new UserMessageParam { Content = "Write a detailed analysis..." }]
  };

  var message = await client.Messages.CreateStreaming(parameters).Aggregate();
  Console.WriteLine(message);
  ```

  ```go Go
  client := anthropic.NewClient()

  stream := client.Messages.NewStreaming(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeSonnet5,
  	MaxTokens: 128000,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock("Write a detailed analysis...")),
  	},
  })

  message := anthropic.Message{}
  for stream.Next() {
  	event := stream.Current()
  	if err := message.Accumulate(event); err != nil {
  		log.Fatal(err)
  	}
  }
  if err := stream.Err(); err != nil {
  	log.Fatal(err)
  }

  for _, block := range message.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  		break
  	}
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.helpers.MessageAccumulator;
  import com.anthropic.models.messages.ContentBlock;
  import com.anthropic.models.messages.Message;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      MessageCreateParams params = MessageCreateParams.builder()
          .model(Model.CLAUDE_SONNET_5)
          .maxTokens(128000L)
          .addUserMessage("Write a detailed analysis...")
          .build();

      MessageAccumulator accumulator = MessageAccumulator.create();
      try (var streamResponse = client.messages().createStreaming(params)) {
          streamResponse.stream().forEach(accumulator::accumulate);
      }

      Message message = accumulator.message();
      message.content().stream()
          .filter(ContentBlock::isText)
          .findFirst()
          .flatMap(ContentBlock::text)
          .ifPresent(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Lib\Streaming\MessageAccumulator;

  $client = new Client();

  $stream = $client->messages->createStream(
      model: 'claude-sonnet-5',
      maxTokens: 128000,
      messages: [['role' => 'user', 'content' => 'Write a detailed analysis...']],
  );

  $accumulator = MessageAccumulator::forMessages();
  foreach ($stream as $event) {
      $accumulator->accumulate($event);
  }

  echo array_find($accumulator->message()->content, static fn ($block): bool => $block->type === 'text')->text;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  message = client.messages.stream(
    model: Anthropic::Model::CLAUDE_SONNET_5,
    max_tokens: 128000,
    messages: [{ role: "user", content: "Write a detailed analysis..." }]
  ).accumulated_message

  puts message.content.find { it.type == :text }.text
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let question = MessageParam::user("Write a detailed analysis...");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeSonnet5)
      .max_tokens(128_000)
      .messages([question])
      .build();
  let stream = client.messages().create_stream(params).accumulate().await?;
  let message = stream.final_message().await?;

  println!("{}", message.text());
  ```
</CodeGroup>

有关更多详细信息，请参阅[无需处理事件即可获取最终消息](https://platform.claude.com/docs/zh-CN/build-with-claude/streaming#get-the-final-message-without-handling-events)。

如果请求可能达到服务器的时间限制，您可以启用 Resumable Messages（目前处于 beta 阶段）。这样，达到该限制的请求将以带有 `stop_reason: "server_timeout"` 的 200 响应结束，而不是返回 `timeout_error`。要启用它们，请参阅 [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption)。有关该限制及其例外情况，请参阅[服务器超时](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption-requests#server-timeout)。

## 常见验证错误

### 不支持预填充

Claude 4.6 及更高版本的模型以及 [Claude Mythos Preview](https://anthropic.com/glasswing) 不支持 “prefilling”（预填充）助手消息。向这些模型中的任何一个发送最后一条助手消息为预填充内容的请求，都会返回 400 `invalid_request_error`：

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "This model does not support assistant message prefill. The conversation must end with a user message."
  }
}
```

请改用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)（在支持它的模型上）、系统提示指令或 [`output_config.format`](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs#usage)。

### 思考块无法修改

如果请求中的思考块与 API 返回的内容不一致，请求可能会收到 400 `invalid_request_error`。错误消息以有问题的块的位置开头（例如 `messages.1.content.0`），并包含：

```text wrap
`thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified. These blocks must remain as they were in the original response.
```

在工具使用中，请将助手轮次中的每个 `thinking` 和 `redacted_thinking` 块按收到时的原样传回，包括 `thinking` 字段为空的块。如果您的应用程序在重新发送之前按类型过滤内容块，请同时包含 `thinking` 和 `redacted_thinking`。这与[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#prefix-check)导致的失败不同，前缀检查的错误会指出某个块绑定到了其他对话。设置 `prefix_mismatch_behavior` 可能无法消除此错误。请参阅思考功能故障排查中的[已修改思考块的修复方法](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#error-thinking-blocks-modified)。

### 不支持扩展思考

Claude 4.7 及更高版本的模型不支持扩展思考。向这些模型中的任何一个发送 `thinking: {"type": "enabled"}` 会返回 400 `invalid_request_error`：

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

请改用 [adaptive thinking](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/adaptive)（自适应思考）。有关参数映射，请参阅[扩展思考迁移](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/migration)。要根据症状修复此错误，请参阅扩展思考故障排查中的[不支持扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking/troubleshooting#extended-thinking-not-supported)。

### 不支持自适应思考

仅支持扩展思考的模型（Claude 4.5 及更早版本的模型）会以 400 `invalid_request_error` 拒绝 `thinking: {"type": "adaptive"}`：

```text wrap
adaptive thinking is not supported on this model
```

在这些模型上，请使用 `thinking: {"type": "enabled", "budget_tokens": N}`；有关配置，请参阅[扩展思考](https://platform.claude.com/docs/zh-CN/build-with-claude/extended-thinking)，另请参阅思考功能故障排查中的[自适应思考错误的按症状修复方法](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#error-thinking-type-adaptive)。

### 无法禁用思考

向[思考始终开启的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)发送 `thinking: {"type": "disabled"}` 会返回 400 `invalid_request_error`：

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

省略 `thinking` (csharp, go: `Thinking`) 字段即可使用自适应思考。要降低成本或延迟，请降低 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort)（努力程度）级别。如果您的目标是隐藏思考文本，思考始终开启的模型已经[默认省略它](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#display-defaults-by-model)。

在 [Claude Mythos Preview](https://anthropic.com/glasswing)（唯一接受扩展思考的思考始终开启模型）上，修复方法相同，但消息内容为：

```text wrap
"thinking.type.disabled" is not supported for this model. Thinking defaults to adaptive mode when not specified; use "thinking.type.enabled" with "budget_tokens" for extended thinking.
```

Claude Sonnet 5.5 也会拒绝 `"disabled"`，消息如下：

```text wrap
To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.
```

要在 Claude Sonnet 5.5 上关闭前置思考，请在 `high` 或更低的 effort 下发送 `thinking: {"type": "between_tools"}`。

### 思考关闭时不支持该 effort 级别

当您使用 `"disabled"` 或 `"between_tools"` 关闭思考时，[某些模型会限制 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting#effort-too-high)。此时将 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 设置为 `xhigh` 或 `max` 会返回 400 `invalid_request_error`：

```text wrap
output_config.effort 'xhigh' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.
```

在这些模型上，在思考关闭的情况下[在对话中途更改 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting#effort-changed-during-the-conversation) 也会返回 400 错误。错误会指出设置新级别的消息的位置：

```text wrap
messages.N: output_config.effort 'low' differs from the 'high' in effect before it; effort cannot change when thinking is disabled on this model. Use effort 'high', or enable thinking.
```

这两种错误的修复方法相同：

* **要保持思考关闭：** 保持在同一个 effort 级别，即 `high` 或更低。
* **要使用更高的 effort 或在轮次之间更改它：** 省略 `thinking` (csharp, go: `Thinking`) 字段或发送 `thinking: {"type": "adaptive"}`。不要发送 `"enabled"`，这些模型会拒绝它。

### 不支持 `between_tools`

向 Claude Sonnet 5.5 以外的任何模型发送 `thinking: {"type": "between_tools"}` 都会返回 400 `invalid_request_error`，其消息开头为：

```text wrap
"thinking.type.between_tools" is not supported for this model.
```

省略 `thinking` (csharp, go: `Thinking`) 字段，或发送[您的模型接受的值](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/reference/configuration#thinking-types-by-model)。要在思考始终开启的模型上尽量减少思考，请将 [effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort) 设置为 `low`。如果您正在迁移到 Claude Sonnet 5.6，请参阅关闭思考故障排查中的 [`between_tools` 错误](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking/turn-off/troubleshooting#between-tools-not-supported)。

### 不支持强制工具使用

[不支持强制工具使用的模型](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use)会拒绝 `tool_choice: {"type": "any"}` 和 `tool_choice: {"type": "tool", "name": "..."}`，包括在[令牌计数端点](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting)上。请求会返回 400 `invalid_request_error`：

```text wrap
tool_choice: type "tool" and "any" are not supported for this model.
```

这些模型接受 `auto`（默认值）和 `none`。要替代强制调用，请将 `auto` 与适合您目标的方法结合使用：

* **要引导 Claude 使用某个工具：** 在 `user` 消息中要求使用该工具，并检查 Claude 是否调用了它。
* **要保持工具输入符合 schema：** 使用[严格工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/strict-tool-use)。
* **要让响应本身采用固定的 JSON 结构：** 使用[结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)。

### 不支持的计算机使用工具版本

发送模型不接受的[计算机使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool)工具版本会返回 400 错误，即使附带该版本的 beta 标头也是如此。例如，在 Claude API 上使用 Claude Opus 5.5 时，`invalid_request_error` 消息开头为：

```text wrap
'claude-opus-5-5' does not support tool types: computer_20251124.
```

请发送您的模型接受的版本：

* **计算机使用工具集：** 在[支持它的模型](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool#feature-availability)上，将 `computer_20251124` 或 `computer_20250124` 替换为 `computer_toolset_20260801`。然后，按照[从 `computer_20251124` 迁移](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool#migrate-from-computer-20251124)进行其他更改。
* **较早的版本：** 如果存在，请使用为您的模型和平台列出的[较早的工具版本](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool#earlier-tool-versions)。

对于模型不支持的任何 Anthropic 定义的工具类型，Claude API 都会返回相同的消息。该消息会在 `Did you mean one of` 之后列出接受的类型。

### 绑定到不同对话的思考块

此 400 `invalid_request_error` 表示您发回的某个思考块未通过[前缀检查](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#prefix-check)。请将 `system`、`tools` 以及该块之前的消息，与模型生成该块时您发送的内容进行比较。有关哪些更改会产生影响，请参阅[什么算作更改](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#what-counts-as-an-edit)。错误消息以第一个未通过前缀检查的块的位置开头：

```text wrap
messages.{i}.content.{j}: Invalid `signature` in `thinking` block. The block is bound to a different conversation. Remove the block, or set `thinking.block_binding.prefix_mismatch_behavior` to "drop_block".
```

重新发送相同的历史记录会以同样的方式失败。如果该编辑仍在此对话的历史记录中，修复进行了该编辑的代码对此对话没有帮助。要继续对话，请执行以下操作之一：

* 发送 `thinking-binding-controls-2026-08-01` beta 标头，并将 `thinking.block_binding.prefix_mismatch_behavior` 设置为 `"drop_block"`，在重试以及该对话之后的每个请求中都要这样做。在 Claude Sonnet 5.5 和 Claude Haiku 5.5 上，`block_binding` 仅适用于 `thinking: {"type": "adaptive"}`。
* 删除错误中指出的块及其之后的每个 `thinking` 和 `redacted_thinking` 块，包括该消息中以及之后每条消息中的此类块。然后重试，并在之后的请求中不再包含这些已删除的块。

为防止新对话失败，请[保持历史记录仅追加（append-only）](https://platform.claude.com/docs/zh-CN/build-with-claude/preserved-thinking/prefix-checks#what-to-check)。请参阅思考功能故障排查中的[无效思考块签名的修复方法](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting#error-thinking-block-signature)。

在不附带 `thinking-binding-controls-2026-08-01` [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers)的情况下发送 `thinking.block_binding`，会返回 400 `invalid_request_error`，其消息结尾为：

```text wrap
block_binding: Extra inputs are not permitted
```

请添加该标头、开启思考，或移除该字段。

### 需要数据保留

某些[模型需要 30 天数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。如果您的[旧版零数据保留（Legacy ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)安排不涵盖您调用的模型，Claude API 会返回 400 `invalid_request_error`：

```text wrap
In order to access this model, your organization or workspace must have data retention enabled.
```

对于 Claude Mythos 模型，该错误则为 404 `not_found_error`。404 也可能表示您无权访问该模型，因此在开启保留之前，请让您的客户团队确认您的访问权限。

要在数据保留的情况下使用该模型，请从[已启用 30 天保留的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)调用它。该设置涵盖该工作区对所有模型的请求。

要保持零数据保留，请执行以下操作之一：

* 如果您的组织符合条件，请使用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)。
* 对于 Claude Opus 5.6，请检查您的组织是否可以[在 Legacy ZDR 下获得资格](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#legacy-zdr-eligibility)。
* 使用不需要数据保留的模型，例如 Claude Opus 5.5。

### 出站 Web 身份联合已禁用（Claude Platform on AWS）

如果对 [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) 的每个请求都返回 `"Outbound web identity federation is disabled for your account"`，请为每个 AWS 账户运行一次 `aws iam enable-outbound-web-identity-federation`。有关详细信息，请参阅[启用出站 Web 身份联合](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#enable-outbound-web-identity-federation)。

## TLS 握手错误

`api.anthropic.com`、`platform.claude.com` 和 `claude.ai` 的证书正在更换为 P-384 密钥。大多数客户端无需任何更改。请立即检查您的客户端或代理是否支持 P-384，并移除所有针对叶证书或中间证书的证书固定（pin）配置。

### 测试 P-384 支持

使用您用于 Claude 的相同客户端、代理和 TLS 设置，请求使用 P-384 的 `https://code.claude.com/docs`。如果握手失败并出现 `wrong curve` 等错误，请启用 TLS 1.3（推荐）或 P-384 曲线（`secp384r1`）。Claude API 将来会要求使用 TLS 1.3。

在代理或网关上，请将任一修复方法应用于其出站连接。请保持现有的 TLS 版本和曲线处于启用状态，因为关闭它们可能会导致连接中断。

## 后续步骤

<CardGroup cols={3}>
  <Card title="思考功能故障排查" icon="wrench" href="https://platform.claude.com/docs/zh-CN/build-with-claude/thinking-troubleshooting">
    修复空的或缺失的思考块、被截断的回答、丢失的缓存命中，以及与思考块相关的错误。
  </Card>

  <Card title="速率限制" icon="gauge" href="https://platform.claude.com/docs/zh-CN/api/rate-limits">
    为了减少滥用并管理 API 上的容量，对组织可以使用 Claude API 的量设置了限制。
  </Card>

  <Card title="处理错误" icon="code" href="https://platform.claude.com/docs/zh-CN/api/handle-errors">
    使用 SDK 按错误代码、HTTP 状态或连接失败捕获 Claude API 错误，并处理在流中到达的错误。
  </Card>
</CardGroup>
