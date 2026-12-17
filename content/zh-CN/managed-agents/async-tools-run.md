---
title: 运行使用异步工具的会话
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run
description: 在创建会话时启用异步工具，并在每个工具调用的事件到达时立即回答。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

假设每当您的智能体调用一个缓慢的工具时，它都会沉默数分钟。在工具返回之前，您的用户无法向它提出任何问题。

使用[异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)后，智能体可以在其工具调用运行期间继续工作并响应您的消息。它会从自己编写的简短脚本中发起这些调用。请在创建会话时启用异步工具，然后在每个工具调用的事件到达时回答它。

## 开始之前

要使用异步工具，您需要以下内容：

* 一个[已配置的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/agent-setup)，其模型[支持异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#availability-feature-support)
* 智能体为子智能体或工作流列出的每个[预定义智能体](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#predefined-and-inline-agents)都使用受支持的模型
* 一个[智能体环境](https://platform.claude.com/docs/zh-CN/managed-agents/environments)
* SDK 或 CLI 的[最新版本](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#latest-versions)

## 启用异步工具

在创建会话时，将 `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`) 设置为 `{"type": "enabled"}`。创建会话后，您无法更改此设置，并且它可能会增加[运行时间和令牌成本](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run#cost-and-budgets)。为了限制成本，请在同一请求中设置[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets)，因为之后无法再添加。以下示例未设置预算：

<CodeGroup>
  <CodeGroupItem>
    此请求发送的是来自您的 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)的访问令牌。工作负载（例如 CI 作业）则使用来自[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)的令牌。如果您有开发者 API 密钥，请[发送该密钥来代替令牌](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#run-the-docs-samples-with-a-key)。

    ```bash cURL
    curl -sS --fail-with-body https://api.anthropic.com/v1/sessions \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: managed-agents-2026-04-01" \
      -H "content-type: application/json" \
      -d '{
        "agent": "'"$AGENT_ID"'",
        "environment_id": "'"$ENVIRONMENT_ID"'",
        "async_tools": {"type": "enabled"}
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:sessions create \
    --agent "$AGENT_ID" \
    --environment-id "$ENVIRONMENT_ID" \
    --async-tools '{type: enabled}'
  ```

  ```python Python
  session = client.beta.sessions.create(
      agent=agent.id,
      environment_id=environment.id,
      async_tools={"type": "enabled"},
  )
  print(session.id, session.async_tools.type)  # sesn_01... enabled
  ```

  ```typescript TypeScript
  const session = await client.beta.sessions.create({
    agent: agent.id,
    environment_id: environment.id,
    async_tools: { type: "enabled" }
  });
  console.log(session.id, session.async_tools.type); // sesn_01... enabled
  ```

  ```csharp C#
  var session = await client.Beta.Sessions.Create(new()
  {
      Agent = agent.ID,
      EnvironmentID = environment.ID,
      AsyncTools = new BetaManagedAgentsSessionAsyncToolsEnabledParams(),
  });
  Console.WriteLine($"{session.ID} {session.AsyncTools.Type.Raw()}");  // sesn_01... enabled
  ```

  ```go Go
  session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
  	Agent: anthropic.BetaSessionNewParamsAgentUnion{
  		OfString: anthropic.String(agent.ID),
  	},
  	EnvironmentID: environment.ID,
  	AsyncTools: anthropic.BetaManagedAgentsSessionAsyncToolsParamsUnion{
  		OfEnabled: &anthropic.BetaManagedAgentsSessionAsyncToolsEnabledParams{},
  	},
  })
  if err != nil {
  	panic(err)
  }
  fmt.Println(session.ID, session.AsyncTools.Type) // sesn_01... enabled
  ```

  ```java Java
  var session = client.beta().sessions().create(SessionCreateParams.builder()
      .agent(agent.id())
      .environmentId(environment.id())
      .asyncTools(BetaManagedAgentsSessionAsyncToolsEnabledParams.builder().build())
      .build());
  IO.println(session.id() + " " + session.asyncTools().type().asString());  // sesn_01... enabled
  ```

  ```php PHP
  $session = $client->beta->sessions->create(
      agent: $agent->id,
      environmentID: $environment->id,
      asyncTools: ['type' => 'enabled'],
  );
  echo "{$session->id} {$session->asyncTools->type}\n"; // sesn_01... enabled
  ```

  ```ruby Ruby
  session = client.beta.sessions.create(
    agent: agent.id,
    environment_id: environment.id,
    async_tools: { type: :enabled }
  )
  puts "#{session.id} #{session.async_tools.type}" # sesn_01... enabled
  ```

  ```rust Rust
  let params = SessionCreateParams::builder()
      .agent(&agent.id)
      .environment_id(&environment.id)
      .async_tools(BetaManagedAgentsSessionAsyncToolsParams::enabled())
      .build();
  let session = client.beta().sessions().create(params).await?;
  let kind = session.async_tools.as_ref().map(|tools| tools.kind());
  println!("{} {}", session.id, kind.unwrap_or_default()); // sesn_01... enabled
  ```
</CodeGroup>

该设置涵盖[主线程和子智能体](https://platform.claude.com/docs/zh-CN/managed-agents/session-threads#primary-thread-and-session-threads)以及[工作流运行](https://platform.claude.com/docs/zh-CN/managed-agents/workflow-runs)的线程。

如果请求返回 400 错误，请参阅[创建会话时的错误](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors#while-you-create-a-session)。

## 在工具调用到达时立即回答

保持一个[事件流](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#stream-events)处于打开状态，并针对每个工具调用自己的事件采取行动。不要等待 `session.status_idle`。在其他工作继续进行期间，会话保持 `running` 状态，因此该调用的空闲事件或 webhook 可能永远不会到来。当空闲事件确实到来时，它可能会列出您已经启动的调用，因此请确保每个调用只运行一次。

| 事件 | 操作 |
| ----- | ----- |
| `agent.custom_tool_use` | 如果该[调用被允许](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#act-on-the-outcome-of-each-call)，启动该工具并继续读取事件流。工具完成后发送 [`user.custom_tool_result` 事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#return-a-custom-tool-result)。 |
| `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) 为 `ask` 的 `agent.tool_use`、`agent.mcp_tool_use` 或 `agent.custom_tool_use` | 审查该调用并继续读取事件流。发送包含您所做决定的 [`user.tool_confirmation` 事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#confirm-a-tool-call)。 |

您可以在会话处于 `running` 状态时发送这些回答，并且顺序不限。例外情况是需要确认的自定义工具调用：请在发送结果之前发送确认。否则，请求会收到 400 错误。服务器可能会暂缓某个调用，直到您回答其他调用，因此请回答每个调用，而不要等待更多调用。

<Warning>
  [等待您处理](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)的调用不会停止智能体的其他工作。如果您依赖审批来暂缓某个操作，请先阅读[审批只会暂缓一个调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety#approvals-hold-one-call)。
</Warning>

请处理智能体拥有的每个自定义工具，以及每个可能需要确认的调用。有关以这种方式回答自定义工具调用的完整程序，请参阅[为异步工具构建客户端](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-tutorial)。

## 检查结果

在某个调用处于打开状态时发送一条消息。智能体可能会在该调用的结果到达之前响应该消息。以下是在您请求部署后事件流上主要事件的一种可能顺序。其中两个 `user` 事件由您发送，`E1` 是该调用事件的 ID：

```text wrap
agent.custom_tool_use      E1, deploy
session.status_idle        requires_action, event_ids: [E1]
session.status_running
user.message               "While that runs, draft the release note."
agent.message              the draft
session.status_idle        requires_action, event_ids: [E1]
session.status_running
user.custom_tool_result    E1
agent.message              the outcome of the deploy
session.status_idle        end_turn
```

这里会话以 `requires_action` 进入空闲状态，是因为在您的工具工作期间没有其他内容在运行。您的客户端可以忽略这两个空闲事件，因为它已经启动了 `E1`。

其他顺序也是正确的，因此不要依赖响应在调用结果之前到来。

## 处理失败

您的客户端还必须处理以下情况：

* **发送失败的结果：** 如果请求因网络错误、429 或 5xx 状态而失败，请再次发送结果。调用会一直等待，直到获得结果，并且第二个结果对该调用没有影响。
* **提前结束的事件流：** 事件流可能会断开，服务器也可能在数分钟没有事件后无错误地结束它。请使用比您的客户端生命周期更长的存储，在启动每个调用之前记录其 ID，在发送结果之前记录其结果。然后，按照[重新连接到会话](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#reconnect-to-a-session)进行操作。
* **模型拒绝或错误：** 智能体可能会停止，而其[脚本保持打开状态](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)，这些脚本可能会使会话保持 `running`。请参阅[如果轮次在脚本打开期间停止](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open)。
* **服务器关闭的调用：** 服务器可能会在您的代码运行某个调用时[关闭该调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-the-server-closes-a-call)，例如在中断时。它会忽略您的结果，但您的代码会继续运行，因此请[留意服务器的错误结果](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors#a-call-has-an-error-result-that-you-didnt-send)。自托管 worker 也仍可能运行该调用。对于子智能体的调用，请参阅[其结果出现的位置](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#subagents-workflow-runs-and-advisors)。

## 更新现有客户端

对照每一行检查您为不使用异步工具的会话编写的客户端：

| 如果您的客户端 | 在使用异步工具的会话中 |
| ----- | ----- |
| 运行空闲事件列出的调用 | 针对每个调用的事件采取行动。多个空闲事件可能列出同一个调用，因此请确保每个调用只运行一次。 |
| 等待 webhook 来发现调用 | 保持事件流打开，或同样列出 `running` 会话的事件。 |
| 期望调用的结果事件紧跟在调用事件之后 | 按 ID 将每个结果与其调用进行匹配，因为它们之间可能出现其他事件。 |
| 将事件流上的每个 `user.custom_tool_result` 视为自己发送的 | 不要假设是您发送的。服务器在[关闭调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-the-server-closes-a-call)时也会写入此事件，并且[脚本也可以发送此事件](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety#put-an-approval-on-the-action-itself)。 |
| 假设在 `requires_action` 时，在每个调用都获得回答之前不会运行任何内容 | 预期线程在您只回答了部分调用后，或在您未提供任何输入的情况下，就会进入 `running`。请参阅[会话何时进入空闲状态](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#when-the-session-goes-idle)。 |
| 使用 `EnvironmentWorker` 或会话工具运行器处理调用 | 在使用异步工具之前更新到最新版本。要了解同时运行的调用数量，请参阅它们的 [`max_concurrent_calls` (typescript: `maxConcurrentCalls`; go: `MaxConcurrentCalls`) 选项](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-reference#environment-worker)。 |
| 在 `requires_action` 时延迟发送消息 | 直接发送消息。请参阅[在调用打开期间发送消息](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#send-a-message-while-calls-are-open)。 |
| 确认 `bash` 调用 | 预期在调用等待期间 shell 的状态会发生变化。请参阅[审批只会暂缓一个调用](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety#approvals-hold-one-call)。 |
| 从 `stop_reason` (java, php: `stopReason`; csharp, go: `StopReason`) 读取模型拒绝或轮次失败的信息 | 还要读取空闲事件上的 `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`)，并读取 `session.error` 事件。请参阅[停止后线程如何进入空闲状态](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop)。 |
| 期望智能体的所有文本都有 `agent.message` | 不要依赖该事件。请参阅[从智能体获取报告](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#get-a-report-from-the-agent)。 |
| 重新连接时跳过之前的事件 | 回答智能体在您的客户端离线期间发起的调用。请参阅[重新连接到会话](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage#reconnect-to-a-session)。 |

在发起调用的线程的事件流上，一个调用最多只有一个结果事件。如果某个自定义工具调用的结果在您发送结果之前出现，那么它不是您的。如果它在之后出现，调用 ID 也无法表明它由谁写入。

## 成本和预算

会话处于 `running` 状态时会累计[会话运行时间](https://platform.claude.com/docs/zh-CN/about-claude/pricing#session-runtime)。这包括智能体只是在等待脚本，或等待由服务器运行的调用的时间。一旦没有其他内容在运行且会话处于空闲状态，等待您处理的调用就不会累计运行时间。在模型拒绝或错误[导致智能体停止](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#if-a-turn-stops-while-scripts-are-open)之后，只要打开的脚本仍在工作，就会累计运行时间。在[服务器暂停脚本](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop)期间，也可能累计运行时间。

智能体使用服务器提供的两个工具，一个用于启动脚本，一个用于等待。它们的定义会计入每次模型请求的输入令牌。每当脚本产生输出时，智能体都可能在新的模型请求中读取它。

如果设置了[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets)，服务器会在每次模型请求之前以及脚本发起调用时检查预算。达到上限时，打开的工作可以继续，因此会话的[标价成本](https://platform.claude.com/docs/zh-CN/managed-agents/budgets#how-list-cost-is-measured)可能会超出预算。有关达到上限时的规则，请参阅[使用异步工具时的会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-features#session-budgets)。

## 规则

有关脚本如何运行以及线程何时进入空闲状态，请参阅[异步工具的脚本和线程规则](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules)。

### 面向智能体

* 当您的代码处理并非由其创建的会话时，请检查会话响应中的 `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`)，以选择回答调用的方式。
* 对 `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`) 中您的代码无法识别的 `type` (csharp, go: `Type`) 或字段保持容错。

## 后续步骤

<CardGroup cols={2}>
  <Card title="检查会话并跟踪用量" icon="book" href="https://platform.claude.com/docs/zh-CN/managed-agents/session-observability">
    查看会话做了什么以及使用了什么。
  </Card>

  <Card title="保护您的 Managed Agents 部署" icon="lock" href="https://platform.claude.com/docs/zh-CN/managed-agents/secure-deployment">
    限制您的智能体可以访问和执行的内容。
  </Card>
</CardGroup>
