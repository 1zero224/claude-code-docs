---
title: SDK 中间件
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware
description: 拦截并修改 SDK 的请求和响应。
featureMetadata:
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

Anthropic SDK 提供了一个中间件（也称拦截器）钩子。该钩子会在 HTTP 客户端发送请求之前以及 HTTP 客户端收到响应之后运行您的代码。可将中间件用于横切关注点，例如日志记录、自定义重试、请求注解，以及针对被拒绝请求的[回退模型](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware#built-in-middleware)。

```mermaid
sequenceDiagram
    accTitle: How a request and its response pass through middleware
    accDescr: Your code calls the SDK. On each attempt, including each automatic retry, the SDK passes the request to Middleware A. Middleware A forwards the request to Middleware B. Middleware B forwards the request to the HTTP client. The response returns from the HTTP client through Middleware B and then Middleware A to the SDK. After the last attempt, the SDK returns the result to your code.
    autonumber
    participant App as Your code
    participant SDK as SDK
    participant M1 as Middleware A
    participant M2 as Middleware B
    participant HTTP as HTTP client
    App->>SDK: API call
    loop Each attempt, including retries
        SDK->>M1: request
        M1->>M2: request
        M2->>HTTP: request
        HTTP-->>M2: response
        M2-->>M1: response
        M1-->>SDK: response
    end
    SDK-->>App: result
```

每个中间件都可以在请求发出时检查或替换请求，并在响应返回时检查或替换响应。

中间件会在每次尝试发送请求时运行，因此 SDK 的每一次自动重试都会再次经过每个中间件。这样一来，记录请求日志或为请求计时的中间件会在每次尝试时各执行一次。

## 注册中间件

您可以将每个中间件编写为一个函数。该函数的参数包括传出的请求和下一个处理程序。下一个处理程序就是下一个中间件。对于最后一个中间件，下一个处理程序使用 HTTP 客户端发送请求。

调用 `call_next(request)` (typescript: `next(request)`; csharp: `next(request, cancellationToken)`; go: `next(req)`; java: `nextClient.execute(request, requestOptions)`; php: `$next($request)`; ruby: `call_next.call(request)`; rust: `next.run(request)`) 将请求转发到下一个处理程序。返回该调用的响应，或返回替换它的响应。该调用之前的任何代码在请求发出时运行；该调用之后的任何代码在响应返回时运行。

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    中间件是 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 的一项功能。原始 HTTP 请求没有等效功能。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    中间件是 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 的一项功能。CLI 没有等效功能。
  </CodeGroupItem>

  ```python Python
  from typing import Any

  from anthropic import Anthropic, APIRequest, APIResponse, CallNext


  def logging_middleware(request: APIRequest, call_next: CallNext) -> APIResponse[Any]:
      # 请求之前
      print(f"-> {request.method} {request.url}")

      # 将请求转发给下一个处理程序
      response = call_next(request)

      # 请求之后
      print(f"<- {response.status_code}")

      return response


  # AsyncAnthropic 仅接受异步中间件。使用 async def 声明函数，
  # await call_next(request)，并使用 AsyncCallNext 和 AsyncAPIResponse 类型。
  client = Anthropic(middleware=[logging_middleware])
  ```

  ```typescript TypeScript
  import type { Middleware } from "@anthropic-ai/sdk";

  const loggingMiddleware: Middleware = async (request, next) => {
    // 请求之前
    console.log("->", request.method, request.url);

    // 将请求转发给下一个处理程序
    const response = await next(request);

    // 请求之后
    console.log("<-", response.status);

    return response;
  };

  const client = new Anthropic({ middleware: [loggingMiddleware] });
  ```

  ```csharp C#
  using Anthropic.Core;

  AnthropicClient client = new()
  {
      Handlers =
      [
          Handler.Create(async (request, next, cancellationToken) =>
          {
              // 请求之前
              Console.WriteLine($"Sending {request.Method} {request.RequestUri}");

              // 将请求转发给下一个处理程序
              var response = await next(request, cancellationToken);

              // 请求之后
              Console.WriteLine($"Received {(int)response.StatusCode}");

              return response;
          }),
      ],
  };
  ```

  ```go Go
  client := anthropic.NewClient(
  	// option.WithProfile()、option.WithConfig() 和 option.WithFederationTokenProvider()
  	// 在收到 401 响应后，可能会使用新的令牌重新发送请求。作为例外，
  	// 在该选项之前注册的中间件不会在该次尝试中运行。
  	option.WithMiddleware(func(req *http.Request, next option.MiddlewareNext) (*http.Response, error) {
  		// 请求之前
  		start := time.Now()
  		slog.Info("sending request", "method", req.Method, "url", req.URL)

  		// 将请求转发给下一个处理程序
  		res, err := next(req)
  		if err != nil {
  			return nil, err
  		}

  		// 请求之后
  		slog.Info("received response", "status", res.StatusCode, "duration", time.Since(start))

  		return res, nil
  	}),
  )
  ```

  ```java Java
  import com.anthropic.core.http.HttpResponse;
  import com.anthropic.core.http.Interceptor;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .fromEnv()
          // syncOnly() 拦截器会使异步调用（例如通过
          // client.async() 进行的调用）失败。asyncOnly() 拦截器会使同步调用失败。
          // 在 asyncOnly() 中，调用 nextClient.executeAsync(request, requestOptions)。
          .addInterceptor(Interceptor.syncOnly((nextClient, request, requestOptions) -> {
              // 请求之前
              IO.println(request.method() + " /" + String.join("/", request.pathSegments()));

              // 将请求转发给下一个处理程序
              HttpResponse response = nextClient.execute(request, requestOptions);

              // 请求之后
              IO.println(response.statusCode());

              return response;
          }))
          .build();
  }
  ```

  <CodeGroupItem>
    ```php PHP
    use Psr\Http\Message\RequestInterface;
    use Psr\Http\Message\ResponseInterface;

    $loggingMiddleware = function (RequestInterface $request, callable $next): ResponseInterface {
        // 请求之前
        error_log("-> {$request->getMethod()} {$request->getUri()}");

        // 将请求转发给下一个处理程序
        $response = $next($request);

        // 请求之后
        error_log("<- {$response->getStatusCode()}");

        return $response;
    };

    $client = new Client(requestOptions: ['middleware' => [$loggingMiddleware]]);
    ```

    有关中间件类、请求选项参数，以及中间件如何与重试、错误和请求签名交互，请参阅 [PHP SDK 中的中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/php#middleware)。
  </CodeGroupItem>

  ```ruby Ruby
  logging_middleware = lambda do |request, call_next|
    # 请求之前
    puts "-> #{request.method.upcase} #{request.url}"

    # 将请求转发给下一个处理程序
    response = call_next.call(request)

    # 请求之后
    puts "<- #{response.status}"

    response
  end

  client = Anthropic::Client.new(middleware: [logging_middleware])
  ```

  ```rust Rust
  use anthropic::{ClientBuilder, middleware};

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let logging = middleware::from_fn(async |request, next| {
          // 请求之前
          println!("-> {} {}", request.method(), request.uri());

          // 将请求转发给下一个处理程序
          let response = next.run(request).await?;

          // 请求之后
          println!("<- {}", response.status());

          Ok(response)
      });

      let client = ClientBuilder::from_env().middleware(logging).build()?;
      Ok(())
  }
  ```
</CodeGroup>

要注册多个中间件，请在创建客户端时传入所有中间件（例如 `middleware=[first, second]` (typescript, ruby: `middleware: [first, second]`; csharp: `Handlers = [first, second]`; go: `option.WithMiddleware(first, second)`; java: `.addInterceptor(first).addInterceptor(second)`; php: `'middleware' => [$first, $second]`; rust: `.middleware(first).middleware(second)`)）。

### 为单个请求添加中间件

您可以在不更改客户端的情况下为单个请求添加中间件。在此示例中，客户端有一个日志记录中间件。其中一个请求还会运行一个计时中间件，其他请求只运行日志记录中间件。

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    中间件是 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 的一项功能。原始 HTTP 请求没有等效功能。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    中间件是 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 的一项功能。CLI 没有等效功能。
  </CodeGroupItem>

  ```python Python
  client = Anthropic(middleware=[logging_middleware])

  # with_middleware() 返回客户端的副本。如需添加多个中间件，
  # 请将每个中间件作为单独的参数传入：with_middleware(first, second)。
  # 在副本中，客户端的中间件排在前面，添加的中间件排在末尾。
  # 副本共享客户端的 HTTP 客户端，因此请勿关闭副本。
  message = client.with_middleware(timing_middleware).messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
  )
  ```

  ```typescript TypeScript
  const client = new Anthropic({ middleware: [loggingMiddleware] });

  // 对于此请求，SDK 会将 timingMiddleware 添加到客户端的
  // 中间件列表末尾。SDK 不会替换客户端的中间件。
  const message = await client.messages.create(
    {
      model: "claude-opus-5-6",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello, Claude" }]
    },
    { middleware: [timingMiddleware] }
  );
  ```

  <CodeGroupItem>
    在 C# 中，要为单个请求添加处理程序，请在客户端的副本上设置一个新的处理程序列表。`WithOptions()` 返回该副本，在 `WithOptions()` 调用中设置 `Handlers` 会替换整个列表。处理程序按新列表中的顺序运行。

    ```csharp C#
    AnthropicClient client = new() { Handlers = [CreateLoggingHandler()] };

    var message = await client
        .WithOptions(options =>
            options with { Handlers = [CreateLoggingHandler(), CreateTimingHandler()] }
        )
        .Messages.Create(new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            Messages = [new UserMessageParam { Content = "Hello, Claude" }],
        });
    ```

    请为每个处理程序创建一个新实例。不要重用客户端的处理程序实例（例如 `[.. options.Handlers, extra]`）。重用实例会立即或在之后的请求中引发异常。

    副本共享客户端的 `HttpClient`，因此不要在副本上调用 `Dispose()`。
  </CodeGroupItem>

  <CodeGroupItem>
    ```go Go
    client := anthropic.NewClient(option.WithMiddleware(loggingMiddleware))

    // 对于此请求，SDK 会将 timingMiddleware 添加到客户端的
    // 中间件列表末尾。SDK 不会替换客户端的中间件。
    message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    	Model:     anthropic.ModelClaudeOpus5_6,
    	MaxTokens: 1024,
    	Messages: []anthropic.MessageParam{
    		anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
    	},
    }, option.WithMiddleware(timingMiddleware))
    if err != nil {
    	panic(err)
    }
    ```

    如果您使用 Go SDK 的 `bedrock`、`vertex` 或 `aws` 包，SDK 会在添加的中间件运行之前，针对该包的平台准备请求。添加的中间件看到的是准备好的请求，它可能与原始请求不同。`bedrock` 和 `vertex` 包可能会更改请求的 URL 和正文。`aws` 包不会更改 URL 或正文。本文档中的代码示例将 `aws` 包导入为 `anthropicaws`，以下段落使用该名称。

    `bedrock` 和 `anthropicaws` 包还会使用 AWS Signature Version 4 对请求签名。每个包都根据请求计算签名，因此不要更改已签名的请求。如果您使用 API 密钥进行身份验证，这些包不会对请求签名。

    要更改请求，请在客户端上注册该中间件。如果您向 `anthropic.NewClient()` 传入来自 `bedrock` 或 `vertex` 包的选项，请将 `option.WithMiddleware()` 放在该选项之前。`bedrock.NewMantleClient()` 和 `anthropicaws.NewClient()` 接受任意位置的 `option.WithMiddleware()`。

    [拒绝回退中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware#built-in-middleware)需要原始请求，因此请以相同方式在客户端上注册它。
  </CodeGroupItem>

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.builder()
      .fromEnv()
      .addInterceptor(loggingInterceptor)
      .build();

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .addUserMessage("Hello, Claude")
      .build();

  // withOptions() 返回客户端的副本，其中包含该客户端的拦截器。
  // 该副本共享该客户端的 HTTP 客户端，因此请勿关闭该副本。
  // addInterceptor() 将 timingInterceptor 放在该副本的拦截器列表的末尾。
  Message message = client
      .withOptions(options -> options.addInterceptor(timingInterceptor))
      .messages()
      .create(params);
  ```

  ```php PHP
  $client = new Client(requestOptions: ['middleware' => [$loggingMiddleware]]);

  // 对于此请求，SDK 会将 $timingMiddleware 添加到客户端的
  // 中间件列表末尾。SDK 不会替换客户端的中间件。
  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      model: Model::CLAUDE_OPUS_5_6,
      requestOptions: ['middleware' => [$timingMiddleware]],
  );
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(middleware: [logging_middleware])

  # 对于此请求，SDK 会将 timing_middleware 添加到客户端的
  # 中间件列表末尾。SDK 不会替换客户端的中间件。
  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    request_options: { middleware: [timing_middleware] }
  )
  ```

  ```rust Rust
  let client = ClientBuilder::from_env().middleware(logging).build()?;

  let question = MessageParam::user("Hello, Claude");
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .build();

  // 对于此请求，SDK 会将 `timing` 添加到客户端中间件
  // 列表的末尾。SDK 不会替换客户端的中间件。
  let message = client.messages().create(params).middleware(timing).await?;
  ```
</CodeGroup>

## 中间件顺序

中间件按您注册的顺序运行，每个中间件都包裹下一个中间件。第一个中间件的"前置"代码最先运行，该中间件的"后置"代码最后运行。

例如，先注册一个日志记录中间件，再注册一个计时中间件。日志记录中间件包裹计时中间件，代码按以下顺序运行：

1. 日志记录中间件的"前置"代码。
2. 计时中间件的"前置"代码。
3. 计时中间件的"后置"代码。
4. 日志记录中间件的"后置"代码。

当您为单个请求添加中间件时，除 C# SDK 外，每个 SDK 都会将添加的中间件放在客户端的中间件之后。因此，客户端的中间件包裹添加的中间件。在 C# SDK 中，您为该请求设置一个全新的处理程序列表。处理程序按该列表中的顺序运行。在[为单个请求添加中间件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/middleware#adding-middleware-for-one-request)下的示例中，日志记录中间件包裹计时中间件。代码按第 1 步到第 4 步的顺序运行。

## 替换 HTTP 客户端

除非您使用 Ruby SDK，否则可以在创建客户端时通过设置 `http_client` (typescript: `fetch`; csharp: `HttpClient`; go: `option.WithHTTPClient()`; java: `ClientOptions.builder().httpClient()`; php: `requestOptions: ['transporter' => $httpClient]`) 来替换 HTTP 客户端。在 Ruby SDK 中，`Anthropic::Client.new` 接受一个 `proxy` 选项。

[Python SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/python#configuring-the-http-client)、[TypeScript SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#customizing-the-fetch-client) 和 [Java SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/java#http-client-customization) 页面提供了这些 SDK 的详细信息。

自定义 HTTP 客户端不会绕过中间件。在所有中间件运行完其"前置"代码之后，请求才会到达 HTTP 客户端。

## 内置中间件

SDK 包含一个拒绝回退中间件。当 Claude 拒绝通过 `client.beta.messages` (csharp, go: `client.Beta.Messages`; java: `client.beta().messages()`; php: `$client->beta->messages`) 发送的请求（`stop_reason: "refusal"`）时，该中间件会自动将该请求再次发送到回退模型。第二次请求只会经过注册在拒绝回退中间件之后的中间件。对于流式传输请求，即使仍有回退模型，拒绝回退中间件也可能向您的代码返回拒绝，而不再次发送该请求。只有在您注册拒绝回退中间件后，它才会运行。

[拒绝与回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback)列出了其安全分类器可能拒绝请求的模型。[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)介绍了设置方法，并为每种语言提供了示例。

## 可用性

SDK 中间件可用或处于 beta 阶段，具体取决于API。

### API 支持

* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：在您的 SDK 客户端对 Managed Agents API 的调用上运行。它看不到智能体在其循环内发出的模型调用。

#### Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | Beta | 所有模型 |

#### [Amazon Bedrock](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)、[Amazon Bedrock (bedrock-runtime)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)、[Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed)、[Microsoft Foundry](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | 所有模型 |
