---
title: 使工具调用异步化
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async
description: 声明等待工具，使用运行中结果应答耗时较长的工具调用，并在工具结果就绪时发送它。
---

您的某个工具需要 5 分钟，而每次 Claude 调用它时，您的代理都会陷入沉默。借助[异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)，您的应用程序可以立即应答耗时较长的工具调用，并在工具结果就绪时再发送它。对于需要数分钟的自定义工具，请使用异步工具。本页介绍每个工具循环都需要进行的更改。要发送进度更新或提前结束调用，请参阅[管理异步工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls)。

[异步工具的工作原理](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#how-async-tools-work)展示了调用如何运行以及您的应用程序在此期间做什么。它还定义了[本页使用的术语](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#terms)。某些功能在与异步工具一起使用时有限制或不可用：请参阅[异步工具与其他功能](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features)。

## 开始之前

您需要一个[支持异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#availability-feature-support)的模型以及您自己的工具循环。要使用 SDK 或 CLI 发送请求，请使用[最新版本](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#latest-versions)。

## 声明等待工具

等待工具为 Claude 提供了一种等待结果的方式。没有它，Claude 只能一遍又一遍地检查工作，或者在无话可说的情况下结束其轮次。

在对话的第一个请求中将等待工具添加到 `tools`，并在之后每个发送 `tools` 的请求中保留它：

```json
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```

API 会将 `max_wait_seconds` 的值告知 Claude 但不强制执行，因此由您的应用程序实施该限制。[等待工具的字段](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#the-wait-tools-fields)介绍了每个字段。

如果请求的 `messages` 包含运行中结果或后续结果，则该请求必须包含等待工具的条目。即使所有调用都已结束，这一点依然适用。之后再添加该条目会改变 `tools`，这会影响[提示缓存](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching)和[保留的思考](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#preserved-thinking)。

当等待工具位于 `tools` 中时，即使没有调用正在运行，Claude 也可以在任何响应中调用 `wait`。您的应用程序必须[应答等待调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call)。等待工具算作请求的工具之一。因此，在允许[强制工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/define-tools#forcing-tool-use)的情况下，`any` 的 `tool_choice` 可以选择它，`tool` 的 `tool_choice` 可以指定它。

名为 `wait` 的自定义工具不算作等待工具，并且 `tools` 不能同时包含两者。请为此类工具另取一个名字。

## 使用运行中结果应答调用

在调用运行期间，Claude 可能会在审批或检查通过之前调用有风险的工具，例如部署或支付。[请在您自己的代码中强制执行任何此类审批或检查](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely#enforce-risky-steps-in-your-own-code)。

要使某个调用成为异步调用，请将运行中结果作为其首个结果发送：

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "content": "Started job 12. The tests are still running.",
  "status": "running"
}
```

与往常一样，在同一条消息中应答该响应的其他调用。只有对自定义工具的调用才能是异步的：请参阅[哪些调用可以是异步的](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#which-calls-can-be-async)。关于 `status` 还可以取哪些值，请参阅[`status` 的取值](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#the-values-of-status)。

在运行中结果的 `content` 中，说明工作仍在运行。包含用于标识该工作的信息，例如作业 ID。如果您的其他工具接受该 ID，Claude 就需要它。例如，某个工具可能使用它来取消工作。当多个调用同时运行时，请在每个后续结果中重复该 ID。这有助于 Claude 分辨输出属于哪个调用。

保持调用的首个运行中结果简短，因为读起来像最终结果的内容可能导致 Claude 将该调用视为已完成。请在[后续结果](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result)中发送工作的输出。不要在首个结果中包含[来自您无法控制的来源的文本](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely#treat-tool-output-as-untrusted)。

工具定义中没有任何内容将其标记为异步，因此您可以针对每个调用选择是否以这种方式应答。例如：

* 使用运行中结果应答某个慢速工具的每个调用。
* 仅当工具在几秒后仍未完成时才使用运行中结果应答。
* 通过您自己的工具输入（例如 `run_in_background`）让 Claude 来选择。

## 应答等待调用

Claude 调用等待工具的方式与调用任何由您的应用程序运行的工具相同。响应的 `stop_reason` 为 `tool_use`，并包含一个 `tool_use` 块：

```json
{ "type": "tool_use", "id": "toolu_02", "name": "wait", "input": { "timeout_seconds": 120 } }
```

`timeout_seconds` 是可选的。Claude 设置它来限制此次等待，API 不会据此执行任何操作。

您可以挂起等待调用，即暂时不应答它。首先，决定是否挂起它：

* 如果没有调用正在运行，则不要挂起：不会有结果到达。
* 如果该响应还调用了其他工具，则不要挂起。一条消息会应答一个响应中的所有调用，因此挂起会延迟该工具的首个结果。这包括没有结果的服务器工具调用或 MCP 连接器调用：请参阅[请求中包含服务器工具时](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request)。
* 否则，挂起它，直到某个运行中的调用有结果可发送、用户发送消息，或时间限制到期，以先发生者为准。

时间限制取 `timeout_seconds` 和 `max_wait_seconds` 中较小的一个。如果两者都未设置，则没有限制，因此请考虑设置您自己的限制。该限制针对单次等待，Claude 可以再次调用 `wait`。要放弃一个永远不会完成的调用，请[结束该调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#end-a-call-early)。超过缓存生命周期的等待会丢失缓存：请参阅[哪些因素会影响缓存](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#prompt-caching)。

然后，在下一条 `user` 消息中用普通的 `tool_result` 块应答等待调用，并将后续结果放在同一条消息中。该应答不能是运行中结果。

Anthropic 推荐在应答中使用以下措辞，以告知 Claude 等待是如何结束的。API 不会对其进行检查。

| 包含应答的消息 | `content` |
| ----- | ----- |
| 包含后续结果（运行中或最终） | `A result arrived.` |
| 不包含后续结果，且仍有调用在运行 | `No news. The wait ended after {seconds} seconds.` |
| 不包含后续结果，且没有调用在运行 | `No call is running.` |

`{seconds}` 是您挂起等待调用的整秒数。如果您没有挂起它，则为 `0`。

如果用户在您挂起等待调用时发送了消息，请停止挂起。应答它，并将用户自己的文本放在同一条消息的最后，位于任何后续结果之后。如果仍有调用在运行，Anthropic 建议您在应答的 `content` 末尾添加一个空格，然后添加以下文本：

```text wrap
If a message from the user follows that you have not answered and it needs a tool call, make that call now. Otherwise write your reply in a response with no call, even if you can only say that the work is still running. Do not call wait in that response.
```

用户的消息也可能在 Claude 调用其他工具时到达。由于没有需要应答的等待调用，这段文本无处可放，Claude 的回复往往也不会到达您这里。如果该消息可以等待，请保留它，直到 Claude 只调用 `wait` 或结束其轮次。

Claude 在 `wait` 调用之前的文本并不总是以 `text` 块的形式到达您这里：请参阅[向用户显示 Claude 的文本](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#show-claudes-text-to-the-user)。

## 发送后续结果

要发送后续结果，请在下一条 `user` 消息中添加一个 `tool_result` 块，其 `tool_use_id` 为先前调用的 ID。以下消息先应答等待调用，然后发送后续结果。最终结果不需要 `status`，因此这里没有：

```json
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived." },
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01",
      "content": "227 passed, 1 failed: test_login"
    }
  ]
}
```

发送后续结果时，请遵循以下规则：

* **等待 Claude 的响应。** 同一调用的两个结果之间需要有一次 Claude 的响应。如果在请求进行中时结果已就绪，请在该请求的响应之后的消息中发送它。API 会合并连续的 `user` 消息，因此第二条 `user` 消息并不能将两个结果分隔开。
* **每条消息中每个调用只发送一个结果。** 如果某个调用有多个后续输出要发送，请将它们合并为一个块，并使用最新输出的 `status`。合并文本时，在各输出之间添加换行符。不要将后续输出合并到调用的首个运行中结果中：请参阅[在您省略某个响应之后](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out)。
* **使用与任何工具结果相同的 `content`。** 运行中结果或后续结果遵循[任何 `tool_result` 块的规则](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-tool-calls#handling-results-from-client-tools)。只有一条规则不同：运行中结果或后续结果不能包含 [`tool_reference` 块](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation)。请在工具完成后，将这些块放在一个最终结果中，作为调用的首个结果发送。
* **将结果放在任何文本之前。** 与每条 `user` 消息一样，`tool_result` 块位于最前面。它们彼此之间可以按任意顺序排列。
* **在最终结果之后不再发送任何内容。** 丢弃之后到达的任何输出。
* **将调用保留在 `messages` 中。** 在调用运行期间，保留该调用及其所有结果。调用结束后，只要 `messages` 中包含该调用的更晚结果，就保留该调用及其首个结果。
* **保持工具已定义。** 即使调用已结束，也要在对话之后的每个请求中保留该工具的定义。否则，请求会返回 400 错误。要阻止 Claude 调用该工具，请参阅[对话中途的工具变更](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#mid-conversation-tool-changes)。

包含后续结果的消息中还包含什么取决于 Claude 的上一个响应：

* 在包含工具调用的响应之后，后续结果放入应答这些调用的消息中。
* 在结束轮次的响应之后，后续结果可以构成整条消息，除非[该响应为空](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#if-the-response-is-empty)。
* 在包含尚无结果的服务器工具调用或 MCP 连接器调用的响应之后，请参阅[请求中包含服务器工具时](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools-with-other-features#with-server-tools-in-the-request)。

即使后续结果重复了作业 ID，它也是工具输出，因此请[将后续结果视为不可信内容](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely#treat-tool-output-as-untrusted)。

## 在 Claude 结束其轮次后继续

Claude 可以在调用运行期间结束其轮次。例如，它可能会这样做来报告某个调用的情况（而另一个调用仍在运行），或者回答用户。结束轮次是对话的正常组成部分，而不是工作的结束。响应的 `stop_reason` 为 `end_turn`，且没有工具调用。在此处停止的循环永远不会发送该调用的结果，因此请持续进行，直到没有调用在运行：

1. 等待直到某个运行中的调用有结果可发送。这里没有需要应答的等待调用。
2. 发送包含后续结果的 `user` 消息。Claude 的响应可能会调用工具，也可能再次结束轮次。[不要将该消息视为用户对有风险调用的批准](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely#check-what-arrives-in-user-messages)。

请为等待时长设置您自己的限制，并使其长于您最慢的工具所需的时间。当限制到期时，[结束这些调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#end-a-call-early)。

在极少数情况下，Claude 会再次调用同一工具，而不使用后续结果。如果第二次运行会产生费用或更改某些内容，请确保重复调用是安全的。例如，返回已在运行的作业或其存储的结果，而不要重新开始该工作。

如果用户在您等待期间发送了消息，您发送的内容取决于结果：

* 如果没有结果就绪，照常发送用户的消息。调用保持运行状态。
* 如果有结果就绪，将其放在同一条消息中用户文本之前。

在 Claude Haiku 5.5 上，请在单独的请求中发送已就绪的结果，并在 Claude 响应之后再发送用户的文本。当用户的文本位于同一条消息中时，该模型更常忽略后续结果。

[构建异步工具循环](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-loop)提供了一个完整的程序，以及一张说明循环在每种响应之后如何处理的表格。[异步工具错误](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-errors)列出了各种错误。

### 如果响应为空

结束轮次的响应可能为空：其 `content` 不包含任何块。存储每个响应的循环需要对此进行检查。请将空响应排除在 `messages` 之外。当结果就绪时，请按照[在您省略某个响应之后](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-async-tool-calls#after-a-response-that-you-leave-out)进行操作。

API 接受 `messages` 中包含空响应并在其后跟随后续结果，但此时 Claude 可能会调用 `wait` 而不报告该结果。

## API 添加的文本

API 会向运行中结果和后续结果添加它自己的简短文本。这些文本计入输入令牌。在后续结果中，API 会为您输出的每一行添加一到两个令牌。当等待工具位于 `tools` 中时，它还可能向系统提示添加一个简短段落。该段落不计入输入令牌，但会占用一部分上下文窗口。您无需编写或解析任何这些文本。

API 添加到结果中的文本为每个异步调用提供一个简短的引用。只有 Claude 使用该引用：它不是调用的 `id`，您也无需发送或解析它。它仍可能出现在 Claude 的响应或思考中。任何能够读取这些内容的人（例如您的用户）都能看到它。它并不能证明某个结果是真实的。

## 技术细节和规则

### 等待工具的字段

等待工具的条目包含以下字段：

| 字段 | 描述 |
| ----- | ----- |
| `type` | 始终为 `wait_20261101`。 |
| `name` | 始终为 `wait`。 |
| `max_wait_seconds` | 可选。单次等待可持续的最长时间。以 `1` 到 `86400` 之间的整数秒数给出。 |
| `cache_control` | 可选，与任何工具上的相同。 |

### `status` 的取值

`status` 可以取以下三个值之一：

| 值 | 含义 |
| ----- | ----- |
| `running` | 调用仍在运行，并接受更多结果。 |
| `completed` | 调用已结束。既没有 `status` 也没有 `is_error` 的块具有相同含义。 |
| `failed` | 调用已因错误而结束。其含义与 `is_error: true` 相同。 |

无论取值如何，一个块都不能同时包含 `status` 和 `is_error`。与 `is_error: true` 一样，`failed` 结果的 `content` 必须是文本且不能为空。

无论其 `content` 写了什么，没有 `status` 的首个结果都是最终结果，因此该调用不接受后续结果。由您的应用程序运行的任何工具的首个结果都可以携带 `completed` 或 `failed`，此类调用不需要等待工具。

### 哪些调用可以是异步的

只有当调用的工具是请求所定义的自定义工具时，该调用才能是异步的。以下调用不能是异步的：

* 对[服务器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/server-tools)或 [MCP 连接器](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector)工具的调用
* 对 [Anthropic 模式客户端工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/how-tool-use-works#anthropic-schema-tools-client-executed)的调用，例如 bash、文本编辑器、内存或计算机使用工具
* 对等待工具的调用
* 由 Claude 的代码发起的调用（[编程式工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/programmatic-tool-calling)）
* 其工具已不再由请求定义的调用（请参阅[发送后续结果](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/make-tool-calls-async#send-a-late-result)中的"保持工具已定义"）
* 结果包含 [`tool_reference` 块](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/tool-search-tool#custom-tool-search-implementation)的调用

如果您的代理通过 Anthropic 模式客户端工具（例如 bash 工具）运行慢速命令，请为这些命令提供一个自定义工具。

### 在一个请求中包含整个对话

在此示例中，一个编码代理有一个耗时 4 分钟的 `run_tests` 工具。该对话需要三次请求：

| 请求 | 您的应用程序向 `messages` 添加的内容 | Claude 的响应方式 |
| ----- | ----- | ----- |
| 1 | 用户的任务 | 调用 `run_tests` |
| 2 | 立即添加一个 `status: "running"` 的 `run_tests` 结果 | 说明测试正在运行，然后调用 `wait` |
| 3 | 4 分钟后测试完成时，添加一个 `wait` 的结果，以及第二个包含测试结果的 `run_tests` 结果 | 报告哪个测试失败 |

在请求 2 和请求 3 之间，您的应用程序在测试完成之前不应答 `wait` 调用。

以下请求是请求 3，包含整个对话。您的循环会像[构建异步工具循环](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tool-loop)中那样，一次一个请求地构建此历史记录。

<CodeGroup>
  <CodeGroupItem>
    此请求发送来自您的 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)的访问令牌。工作负载（例如 CI 作业）则改用来自 [Workload Identity Federation](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload) 的令牌。如果您有开发者 API 密钥，请[发送该密钥来代替令牌](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#run-the-docs-samples-with-a-key)。[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)列出了其他凭据。

    ```bash cURL
    curl https://api.anthropic.com/v1/messages \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "content-type: application/json" \
      -d '{
        "model": "claude-opus-5-6",
        "max_tokens": 1024,
        "tools": [
          {
            "name": "run_tests",
            "description": "Run the test suite of one package. A run takes minutes.",
            "input_schema": {
              "type": "object",
              "properties": {"package": {"type": "string"}},
              "required": ["package"]
            }
          },
          {"type": "wait_20261101", "name": "wait"}
        ],
        "messages": [
          {"role": "user", "content": "Run the tests of the api package and tell me what failed."},
          {"role": "assistant", "content": [
            {"type": "tool_use", "id": "toolu_01", "name": "run_tests", "input": {"package": "api"}}
          ]},
          {"role": "user", "content": [
            {
              "type": "tool_result",
              "tool_use_id": "toolu_01",
              "content": "Started job 12. The tests are still running.",
              "status": "running"
            }
          ]},
          {"role": "assistant", "content": [
            {"type": "text", "text": "The tests are running."},
            {"type": "tool_use", "id": "toolu_02", "name": "wait", "input": {}}
          ]},
          {"role": "user", "content": [
            {"type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived."},
            {
              "type": "tool_result",
              "tool_use_id": "toolu_01",
              "content": "227 passed, 1 failed: test_login"
            }
          ]}
        ]
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant messages create <<'YAML'
  model: claude-opus-5-6
  max_tokens: 1024
  tools:
    - name: run_tests
      description: Run the test suite of one package. A run takes minutes.
      input_schema:
        type: object
        properties:
          package:
            type: string
        required:
          - package
    - type: wait_20261101
      name: wait
  messages:
    - role: user
      content: Run the tests of the api package and tell me what failed.
    - role: assistant
      content:
        - type: tool_use
          id: toolu_01
          name: run_tests
          input:
            package: api
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_01
          content: Started job 12. The tests are still running.
          status: running
    - role: assistant
      content:
        - type: text
          text: The tests are running.
        - type: tool_use
          id: toolu_02
          name: wait
          input: {}
    - role: user
      content:
        - type: tool_result
          tool_use_id: toolu_02
          content: A result arrived.
        - type: tool_result
          tool_use_id: toolu_01
          content: "227 passed, 1 failed: test_login"
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      tools=[
          {
              "name": "run_tests",
              "description": "Run the test suite of one package. A run takes minutes.",
              "input_schema": {
                  "type": "object",
                  "properties": {"package": {"type": "string"}},
                  "required": ["package"],
              },
          },
          {"type": "wait_20261101", "name": "wait"},
      ],
      messages=[
          {
              "role": "user",
              "content": "Run the tests of the api package and tell me what failed.",
          },
          {
              "role": "assistant",
              "content": [
                  {
                      "type": "tool_use",
                      "id": "toolu_01",
                      "name": "run_tests",
                      "input": {"package": "api"},
                  }
              ],
          },
          # 第一个结果，立即发送：调用正在运行
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": "toolu_01",
                      "content": "Started job 12. The tests are still running.",
                      "status": "running",
                  }
              ],
          },
          {
              "role": "assistant",
              "content": [
                  {"type": "text", "text": "The tests are running."},
                  {"type": "tool_use", "id": "toolu_02", "name": "wait", "input": {}},
              ],
          },
          # 测试完成时发送：对 wait 的应答及延迟结果
          {
              "role": "user",
              "content": [
                  {
                      "type": "tool_result",
                      "tool_use_id": "toolu_02",
                      "content": "A result arrived.",
                  },
                  {
                      "type": "tool_result",
                      "tool_use_id": "toolu_01",
                      "content": "227 passed, 1 failed: test_login",
                  },
              ],
          },
      ],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    tools: [
      {
        name: "run_tests",
        description: "Run the test suite of one package. A run takes minutes.",
        input_schema: {
          type: "object",
          properties: { package: { type: "string" } },
          required: ["package"]
        }
      },
      { type: "wait_20261101", name: "wait" }
    ],
    messages: [
      { role: "user", content: "Run the tests of the api package and tell me what failed." },
      {
        role: "assistant",
        content: [
          { type: "tool_use", id: "toolu_01", name: "run_tests", input: { package: "api" } }
        ]
      },
      // 第一个结果，立即发送：调用正在运行
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "Started job 12. The tests are still running.",
            status: "running"
          }
        ]
      },
      {
        role: "assistant",
        content: [
          { type: "text", text: "The tests are running." },
          { type: "tool_use", id: "toolu_02", name: "wait", input: {} }
        ]
      },
      // 测试完成时发送：对 wait 的响应以及延迟的结果
      {
        role: "user",
        content: [
          { type: "tool_result", tool_use_id: "toolu_02", content: "A result arrived." },
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "227 passed, 1 failed: test_login"
          }
        ]
      }
    ]
  });

  for (const block of response.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var response = await client.Messages.Create(
      new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Tools =
          [
              new Tool
              {
                  Name = "run_tests",
                  Description = "Run the test suite of one package. A run takes minutes.",
                  InputSchema = new()
                  {
                      Properties = new Dictionary<string, JsonElement>
                      {
                          ["package"] = JsonSerializer.SerializeToElement(new { type = "string" }),
                      },
                      Required = ["package"],
                  },
              },
              new WaitTool20261101(),
          ],
          Messages =
          [
              new UserMessageParam
              {
                  Content = "Run the tests of the api package and tell me what failed.",
              },
              new AssistantMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new ToolUseBlockParam
                      {
                          ID = "toolu_01",
                          Name = "run_tests",
                          Input = new Dictionary<string, JsonElement>
                          {
                              ["package"] = JsonSerializer.SerializeToElement("api"),
                          },
                      },
                  },
              },
              // 第一个结果，立即发送：调用正在运行
              new UserMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new ToolResultBlockParam("toolu_01")
                      {
                          Content = "Started job 12. The tests are still running.",
                          Status = ToolResultBlockParamStatus.Running,
                      },
                  },
              },
              new AssistantMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new TextBlockParam("The tests are running."),
                      new ToolUseBlockParam
                      {
                          ID = "toolu_02",
                          Name = "wait",
                          Input = new Dictionary<string, JsonElement>(),
                      },
                  },
              },
              // 测试完成时发送：对 wait 的响应以及延迟的结果
              new UserMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new ToolResultBlockParam("toolu_02") { Content = "A result arrived." },
                      new ToolResultBlockParam("toolu_01")
                      {
                          Content = "227 passed, 1 failed: test_login",
                      },
                  },
              },
          ],
      }
  );

  foreach (var block in response.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  response, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Tools: []anthropic.ToolUnionParam{
  		{OfTool: &anthropic.ToolParam{
  			Name:        "run_tests",
  			Description: anthropic.String("Run the test suite of one package. A run takes minutes."),
  			InputSchema: anthropic.ToolInputSchemaParam{
  				Properties: map[string]any{"package": map[string]any{"type": "string"}},
  				Required:   []string{"package"},
  			},
  		}},
  		{OfWaitTool20261101: &anthropic.WaitTool20261101Param{}},
  	},
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(
  			anthropic.NewTextBlock("Run the tests of the api package and tell me what failed."),
  		),
  		anthropic.NewAssistantMessage(
  			anthropic.NewToolUseBlock("toolu_01", map[string]any{"package": "api"}, "run_tests"),
  		),
  		// 第一个结果，立即发送：调用正在运行
  		anthropic.NewUserMessage(
  			anthropic.ContentBlockParamUnion{OfToolResult: &anthropic.ToolResultBlockParam{
  				ToolUseID: "toolu_01",
  				Content: []anthropic.ToolResultBlockParamContentUnion{
  					{OfText: &anthropic.TextBlockParam{Text: "Started job 12. The tests are still running."}},
  				},
  				Status: anthropic.ToolResultBlockParamStatusRunning,
  			}},
  		),
  		anthropic.NewAssistantMessage(
  			anthropic.NewTextBlock("The tests are running."),
  			anthropic.NewToolUseBlock("toolu_02", map[string]any{}, "wait"),
  		),
  		// 测试完成时发送：对 wait 的响应及延迟返回的结果
  		anthropic.NewUserMessage(
  			anthropic.ContentBlockParamUnion{OfToolResult: &anthropic.ToolResultBlockParam{
  				ToolUseID: "toolu_02",
  				Content: []anthropic.ToolResultBlockParamContentUnion{
  					{OfText: &anthropic.TextBlockParam{Text: "A result arrived."}},
  				},
  			}},
  			anthropic.ContentBlockParamUnion{OfToolResult: &anthropic.ToolResultBlockParam{
  				ToolUseID: "toolu_01",
  				Content: []anthropic.ToolResultBlockParamContentUnion{
  					{OfText: &anthropic.TextBlockParam{Text: "227 passed, 1 failed: test_login"}},
  				},
  			}},
  		),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  	}
  }
  ```

  ```java Java
  import com.anthropic.models.messages.ContentBlockParam;
  // ...
  import com.anthropic.models.messages.Tool;
  import com.anthropic.models.messages.ToolResultBlockParam;
  import com.anthropic.models.messages.ToolUseBlockParam;
  import com.anthropic.models.messages.WaitTool20261101;
  // ...

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      Message response = client.messages().create(MessageCreateParams.builder()
          .model(Model.CLAUDE_OPUS_5_6)
          .maxTokens(1024)
          .addTool(Tool.builder()
              .name("run_tests")
              .description("Run the test suite of one package. A run takes minutes.")
              .inputSchema(Tool.InputSchema.builder()
                  .properties(Tool.InputSchema.Properties.builder()
                      .putAdditionalProperty("package", JsonValue.from(Map.of("type", "string")))
                      .build())
                  .addRequired("package")
                  .build())
              .build())
          .addTool(WaitTool20261101.builder().build())
          .addUserMessage("Run the tests of the api package and tell me what failed.")
          .addAssistantMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofToolUse(ToolUseBlockParam.builder()
                  .id("toolu_01")
                  .name("run_tests")
                  .input(ToolUseBlockParam.Input.builder()
                      .putAdditionalProperty("package", JsonValue.from("api"))
                      .build())
                  .build())))
          // 第一个结果，立即发送：调用正在运行
          .addUserMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
                  .toolUseId("toolu_01")
                  .content("Started job 12. The tests are still running.")
                  .status(ToolResultBlockParam.Status.RUNNING)
                  .build())))
          .addAssistantMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofText("The tests are running."),
              ContentBlockParam.ofToolUse(ToolUseBlockParam.builder()
                  .id("toolu_02")
                  .name("wait")
                  .input(ToolUseBlockParam.Input.builder().build())
                  .build())))
          // 测试完成时发送：对 wait 的应答以及延迟的结果
          .addUserMessageOfContentBlockParams(List.of(
              ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
                  .toolUseId("toolu_02")
                  .content("A result arrived.")
                  .build()),
              ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
                  .toolUseId("toolu_01")
                  .content("227 passed, 1 failed: test_login")
                  .build())))
          .build());

      response.content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Messages\Model;
  use Anthropic\Messages\TextBlock;
  use Anthropic\Messages\TextBlockParam;
  use Anthropic\Messages\Tool;
  use Anthropic\Messages\ToolResultBlockParam;
  use Anthropic\Messages\ToolResultBlockParam\Status;
  use Anthropic\Messages\ToolUseBlockParam;
  use Anthropic\Messages\WaitTool20261101;

  $client = new Client();

  $response = $client->messages->create(
      model: Model::CLAUDE_OPUS_5_6,
      maxTokens: 1024,
      tools: [
          Tool::with(
              name: 'run_tests',
              description: 'Run the test suite of one package. A run takes minutes.',
              inputSchema: [
                  'type' => 'object',
                  'properties' => ['package' => ['type' => 'string']],
                  'required' => ['package'],
              ],
          ),
          WaitTool20261101::with(),
      ],
      messages: [
          ['role' => 'user', 'content' => 'Run the tests of the api package and tell me what failed.'],
          [
              'role' => 'assistant',
              'content' => [
                  ToolUseBlockParam::with(id: 'toolu_01', name: 'run_tests', input: ['package' => 'api']),
              ],
          ],
          // 第一个结果，立即发送：调用正在运行
          [
              'role' => 'user',
              'content' => [
                  ToolResultBlockParam::with(
                      toolUseID: 'toolu_01',
                      content: 'Started job 12. The tests are still running.',
                      status: Status::RUNNING,
                  ),
              ],
          ],
          [
              'role' => 'assistant',
              'content' => [
                  TextBlockParam::with(text: 'The tests are running.'),
                  ToolUseBlockParam::with(id: 'toolu_02', name: 'wait', input: []),
              ],
          ],
          // 测试完成时发送：对 wait 的响应及延迟到达的结果
          [
              'role' => 'user',
              'content' => [
                  ToolResultBlockParam::with(toolUseID: 'toolu_02', content: 'A result arrived.'),
                  ToolResultBlockParam::with(toolUseID: 'toolu_01', content: '227 passed, 1 failed: test_login'),
              ],
          ],
      ],
  );

  foreach ($response->content as $block) {
      if ($block instanceof TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    tools: [
      {
        name: "run_tests",
        description: "Run the test suite of one package. A run takes minutes.",
        input_schema: {
          type: "object",
          properties: {package: {type: "string"}},
          required: ["package"]
        }
      },
      {type: "wait_20261101", name: "wait"}
    ],
    messages: [
      {role: "user", content: "Run the tests of the api package and tell me what failed."},
      {
        role: "assistant",
        content: [
          {type: "tool_use", id: "toolu_01", name: "run_tests", input: {package: "api"}}
        ]
      },
      # 第一个结果，立即发送：调用正在运行
      {
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "Started job 12. The tests are still running.",
            status: "running"
          }
        ]
      },
      {
        role: "assistant",
        content: [
          {type: "text", text: "The tests are running."},
          {type: "tool_use", id: "toolu_02", name: "wait", input: {}}
        ]
      },
      # 测试完成时发送：对等待请求的应答以及延迟的结果
      {
        role: "user",
        content: [
          {type: "tool_result", tool_use_id: "toolu_02", content: "A result arrived."},
          {
            type: "tool_result",
            tool_use_id: "toolu_01",
            content: "227 passed, 1 failed: test_login"
          }
        ]
      }
    ]
  )

  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  // cargo add anthropic schemars --features anthropic/schemars
  #[derive(JsonSchema)]
  struct RunTests {
      package: String,
  }

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let run_tests = Tool::for_type::<RunTests>("run_tests")
          .description("Run the test suite of one package. A run takes minutes.");
      let tools: [ToolUnion; 2] = [run_tests.into(), WaitTool20261101::new().into()];

      let run_tests_call = ToolUseBlockParam::builder()
          .id("toolu_01")
          .name("run_tests")
          .input(json!({ "package": "api" }))
          .build();
      // 第一个结果，立即发送：调用正在运行
      let first_result = ToolResultBlockParam::new("toolu_01")
          .content("Started job 12. The tests are still running.")
          .status(ToolResultBlockParamStatus::Running);
      let wait_call = ToolUseBlockParam::builder()
          .id("toolu_02")
          .name("wait")
          .input(json!({}))
          .build();
      let wait_turn: [ContentBlockParam; 2] = [
          TextBlockParam::new("The tests are running.").into(),
          wait_call.into(),
      ];
      // 测试完成时发送：对 wait 的应答以及延迟的结果
      let late_results = [
          ToolResultBlockParam::new("toolu_02").content("A result arrived."),
          ToolResultBlockParam::new("toolu_01").content("227 passed, 1 failed: test_login"),
      ];

      let messages = [
          MessageParam::user("Run the tests of the api package and tell me what failed."),
          MessageParam::assistant([run_tests_call]),
          MessageParam::user([first_result]),
          MessageParam::assistant(wait_turn),
          MessageParam::user(late_results),
      ];
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages(messages)
          .tools(tools)
          .build();
      let response = client.messages().create(params).await?;

      println!("{}", response.text());
      Ok(())
  }
  ```
</CodeGroup>

Claude 的响应会报告哪个测试失败了。

## 后续步骤

<CardGroup cols={3}>
  <Card title="工具使用故障排除" icon="wrench" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/troubleshooting-tool-use">
    修复并非异步工具特有的工具使用错误。
  </Card>

  <Card title="并行工具使用" icon="grid" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/parallel-tool-use">
    处理 Claude 调用多个工具（其中一些可能是异步的）的响应。
  </Card>

  <Card title="管理工具上下文" icon="hammer" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/manage-tool-context">
    选择如何防止工具在长对话中占满上下文窗口。
  </Card>
</CardGroup>
