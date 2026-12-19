---
title: 在您的服务器上暂停智能体
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent
description: 了解如何在自托管的 Claude Managed Agents 服务器上暂停和取消暂停智能体，以及暂停无法阻止哪些操作。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

一个本应只更新依赖项的智能体开始删除文件并推送到其他分支，而且它的几个会话仍在运行。您需要立即停止它，即使您还不知道原因。

在您的自托管 Claude Managed Agents 服务器上，您可以暂停该智能体。暂停会中断该智能体正在运行的会话，并拒绝新的工作，直到您取消暂停该智能体。暂停无法停止已被入侵的沙箱，因此您可能还需要自行[停止沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox)。

SDK 和 `ant` CLI 没有暂停智能体的方法，因此暂停和取消暂停的示例都是 HTTP 请求。

## 开始之前

要发送本页中的请求，您需要以下内容：

* [管理员或智能体创建者](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#what-each-role-can-do)的单点登录令牌。如果您添加 `-print-env`，[终端登录](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#let-developers-log-in-from-a-terminal)命令会打印令牌。请为其提供服务器的 `https://` 地址或到 `127.0.0.1` 的端口转发。
* 如果您的服务器没有[单点登录](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure)，或者您无法获取令牌，请使用服务器 API 密钥代替令牌。您的[单点登录设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#single-sign-on)可能会拒绝该密钥。
* 一个[指向您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)的终端。如果您使用令牌，请在其中取消设置 `ANTHROPIC_API_KEY`，并将 `ANTHROPIC_AUTH_TOKEN` 设置为该令牌。

## 暂停智能体

<Warning>
  暂停会结束该智能体会话的沙箱（包括空闲会话的沙箱），以及该智能体正在其中运行命令的协调者会话的沙箱。取消暂停不会恢复它们的进程、日志或 `/workspace` 卷之外的文件。
</Warning>

如果您服务器上的控制台显示[风险检测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection)，对于既未归档也未暂停的智能体，您可以改用控制台。在 **Agents** 下，打开该智能体并检查 URL 中的智能体 ID。然后，点击 **Pause agent** 并确认。

使用您的智能体 ID 发送请求。示例中的 `x-api-key` 标头包含服务器 API 密钥，因为服务器默认没有单点登录。如果使用令牌，请在此处及后续请求中发送 `Authorization: Bearer $ANTHROPIC_AUTH_TOKEN`，而不是该标头：

```bash
curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs/pause" \
  -sS \
  --fail-with-body \
  -X POST \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

响应是带有 `status` 对象的智能体，此处为简化版本：

```json
{
  "id": "agent_local_011CYm1BLqPXpQRk5khsSXrs",
  "type": "agent",
  "status": {
    "type": "pausing",
    "paused_reason": {
      "type": "manual",
      "paused_by": { "type": "api_actor", "api_key_id": "server" },
      "paused_at": "2026-11-30T19:47:31.371070Z"
    }
  }
}
```

在暂停期间，您的客户端会看到如下变化：

* **请求：** 新会话、消息和工具确认会收到 `400` 错误，其 `error.details.error_code` 为 `agent_paused`。[将该智能体列为子智能体](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#predefined-and-inline-agents)的协调者的新会话也是如此。服务器仍接受工具结果，除非请求中还包含中断。
* **会话状态：** 对于每个尚未结束的会话，响应中的 `status` (csharp, go: `Status`) 字段是一个与智能体的状态类似的对象，而不是字符串。当您的代码读取它时，C#、Java、PHP、Ruby 和 Rust SDK 可能会抛出错误。下一个示例会安全地读取它。

服务器 API 密钥被视为管理员。使用内置角色时，只有管理员才能解除由管理员设置的暂停。如果管理员暂停了一个已被非管理员暂停的智能体，该暂停将归属于管理员。

### 检查结果

运行此示例，直到智能体的 `status.type` 为 `paused`，通常在 30 秒内。它还会列出智能体的会话，但只有管理员才能看到全部会话：

<CodeGroup>
  ```bash cURL
  curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs" \
    -sS \
    --fail-with-body \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01"

  # 将 next_page 作为 page 查询参数传回，以获取下一页。
  curl "$ANTHROPIC_BASE_URL/v1/sessions?agent_id=agent_local_011CYm1BLqPXpQRk5khsSXrs&include_archived=true" \
    -sS \
    --fail-with-body \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: managed-agents-2026-04-01"
  ```

  ```bash CLI
  ant beta:agents retrieve --agent-id agent_local_011CYm1BLqPXpQRk5khsSXrs

  ant beta:sessions list --agent-id agent_local_011CYm1BLqPXpQRk5khsSXrs --include-archived
  ```

  ```python Python
  client = Anthropic()

  agent = client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
  print(agent.to_dict().get("status"))

  for session in client.beta.sessions.list(agent_id=agent.id, include_archived=True):
      print(session.id, session.environment_id, session.status)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const agent = await client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
  console.log(agent);

  for await (const session of client.beta.sessions.list({
    agent_id: agent.id,
    include_archived: true
  })) {
    console.log(session.id, session.environment_id, session.status);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var agent = await client.Beta.Agents.Retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
  Console.WriteLine(agent.RawData.GetValueOrDefault("status"));

  var sessions = await client.Beta.Sessions.List(
      new() { AgentID = agent.ID, IncludeArchived = true }
  );
  await foreach (var session in sessions.Paginate())
  {
      Console.WriteLine($"{session.ID} {session.EnvironmentID} {session.RawData["status"]}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  agent, err := client.Beta.Agents.Get(
  	ctx,
  	"agent_local_011CYm1BLqPXpQRk5khsSXrs",
  	anthropic.BetaAgentGetParams{},
  )
  if err != nil {
  	panic(err)
  }
  fmt.Println(agent.RawJSON())

  sessions := client.Beta.Sessions.ListAutoPaging(ctx, anthropic.BetaSessionListParams{
  	AgentID:         anthropic.String(agent.ID),
  	IncludeArchived: anthropic.Bool(true),
  })
  for sessions.Next() {
  	session := sessions.Current()
  	fmt.Println(session.ID, session.EnvironmentID, session.JSON.Status.Raw())
  }
  if err := sessions.Err(); err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.sessions.SessionListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var agent = client.beta().agents().retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
      IO.println(agent);

      var params = SessionListParams.builder()
          .agentId(agent.id())
          .includeArchived(true)
          .build();
      for (var session : client.beta().sessions().list(params).autoPager()) {
          IO.println(session.id() + " " + session.environmentId() + " " + session._status());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $agent = $client->beta->agents->retrieve('agent_local_011CYm1BLqPXpQRk5khsSXrs');
  echo json_encode($agent) . "\n";

  $sessions = $client->beta->sessions->list(agentID: $agent->id, includeArchived: true);
  foreach ($sessions->pagingEachItem() as $session) {
      $status = json_encode($session->toProperties()['status']);
      echo "{$session->id} {$session->environmentID} {$status}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  agent = client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
  puts agent[:status].inspect

  sessions = client.beta.sessions.list(agent_id: agent.id, include_archived: true)
  sessions.auto_paging_each do |session|
    puts "#{session.id} #{session.environment_id} #{session[:status]}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let agents = client.beta().agents();
  let agent = agents
      .retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
      .await?;
  println!("{}", serde_json::to_value(&agent)?["status"]);

  let params = SessionListParams::new()
      .agent_id(&agent.id)
      .include_archived(true);
  let call = client.beta().sessions().list(params);
  // unvalidated() 会接受 status 不是字符串的会话。
  let mut sessions = call.unvalidated().auto_pager();
  while let Some(session) = sessions.try_next().await? {
      let status = serde_json::to_value(&session)?["status"].take();
      println!("{} {} {status}", session.id()?, session.environment_id()?);
  }
  ```
</CodeGroup>

即使服务器上的控制台将智能体标记为 **Pausing…** 或 **Paused**，它也可能将智能体的会话显示为 **Idle**。

`paused` 仅涵盖服务器记录的智能体自身会话的情况。[某些工作可能会继续](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#what-a-pause-doesnt-stop)，因此请检查哪些容器或 Pod 仍在运行。在以下情况下，沙箱可能在 `paused` 之后仍继续存在：

* 其会话已终止、归档或删除。
* 其 worker 与服务器失去联系。
* 有人[强制停止了其工作项](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox)，而沙箱中的代码可以做到这一点。

有关何时以及如何自行停止沙箱，请参阅[在您的服务器上停止沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox)。

## 取消暂停智能体

当您按照链接页面操作时，请将其中的请求发送到 `$ANTHROPIC_BASE_URL`，而不是 `https://api.anthropic.com`。否则，您会将令牌或服务器的密钥发送给 Anthropic。

请先检查以下几点：

* **状态：** 等待 `paused`。否则，worker 可能在没有客户端消息的情况下运行一个未完成的工具调用，或者智能体可能回复之前的消息。自定义工具调用和等待批准的调用在 `paused` 时可能仍保持未完成状态。
* **沙箱：** [停止每个](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox)您怀疑的沙箱。仍在运行的沙箱可能重新获得 Git 和网关访问权限。
* **重复调用：** 在下一条消息之后，被中断的调用可能会在具有相同 `/workspace` 的沙箱中再次运行。
* **工具：** 现有会话会保留其启动时使用的工具。如果您更改了智能体的工具，请在智能体处于 `paused` 状态时[更新每个会话的工具](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#updating-the-agent-configuration)，或[归档会话](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#archiving-a-session)。
* **归档：** 归档会话可以防止重复调用，但无法撤销，并且会话可能在栈的下一次检查时丢失 `/workspace`，而该检查可能立即发生。要进行归档，请按照[所有停止步骤](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox)操作，复制文件，然后[归档会话](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#archiving-a-session)。使用内置角色时，在管理员设置的暂停期间，只有管理员才能归档它。
* **未完成的轮次：** 如果会话的最后一次模型调用失败或返回为空，下一条消息可能会使服务器重复该调用。然后，智能体可能在读取该消息之前调用工具。延迟或重复的工具结果也可能重新启动失败的模型调用。归档会话可以同时防止这两种情况。否则，请暂缓您的应用程序和您自己的 worker，直到您[结束这些轮次](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#end-unfinished-turns)。
* **定时部署：** 取消暂停后，该智能体的[定时部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments)会再次启动会话。请暂停或归档任何您不希望运行的定时部署。
* **工作流运行：** 如果某次运行在您取消暂停后结束（例如达到其时间限制），智能体可能会在没有消息的情况下开始一个轮次。为防止这种情况，请[结束每个会话的运行](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows#end-a-run)，并等待它们从未完成运行的列表中消失。
* **文件：** 超过空闲限制的会话可能会在您取消暂停后不久丢失 `/workspace`。请先[重置其空闲时间](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#files-in-workspace)。
* **风险检测：** 只有管理员才能解除[自动暂停](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/risk-detection#pause-agents-automatically)，并且下一次检查可能会再次暂停该智能体。控制台将取消暂停称为 **Resume**。

然后，发送请求：

```bash
curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs/unpause" \
  -sS \
  --fail-with-body \
  -X POST \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

响应是 `status.type` 为 `active` 的智能体。除非会话的某个工作流运行结束，否则它自身的每个会话都会等待一条消息或一个未完成调用的答复。协调者的会话可能会立即运行该智能体的工作。

随智能体一起暂停的工作流运行会保持暂停状态，且这段时间会计入其时间限制。要继续某次运行，请向其会话发送一条消息，要求智能体恢复该运行。

### 结束未完成的轮次

取消暂停后，请以管理员身份对[智能体的每个](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#check-the-result)尚未结束的会话执行以下步骤。包括使用该智能体且未被暂停的协调者的会话。

<Steps>
  <Step title="中断会话">
    单独发送一个 [`user.interrupt` 事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#interrupt-the-agent)。它会关闭未完成的工具调用，但智能体随后可能会回复之前的消息并调用工具。
  </Step>

  <Step title="读取状态和事件">
    等待几秒钟，然后读取会话的状态。将 `order` (csharp, go: `Order`) 设置为 `desc` 来[列出其事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#list-past-events)，这样最新的事件会排在最前面。
  </Step>

  <Step title="根据需要重复">
    重复这些步骤，直到会话处于 `idle` 状态，并且没有比最后一次中断更新的 `session.thread_status_running` 事件。此外，如果会话处于 `idle` 状态，且其最新 `session.status_idle` 事件的 `stop_reason.type` 为 `budget_reached`，也请停止重复这些步骤。
  </Step>
</Steps>

当有人提高或移除预算时，达到预算的会话[可以继续其轮次](https://platform.claude.com/docs/zh-CN/managed-agents/budgets#resume-a-session-at-its-budget)。归档可以防止这种情况，且不需要新的暂停，但无法撤销，并且会话可能会丢失 `/workspace`。如果该轮次绝不能继续，请[复制会话的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#files-in-workspace)，然后[归档会话](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#archiving-a-session)。处理完最后一个会话后，重新启动您的应用程序和 worker。

## 暂停无法阻止的内容

在以下情况下，暂停后工作仍可能继续：

| 情况 | 可能继续的内容 | 应对措施 |
| ----- | ----- | ----- |
| 正在运行的命令 | 该版本的沙箱镜像通常会立即结束它们；如果 worker 仍有响应，则在约 30 秒内结束。其他 worker 可能会完成它们。 | [停止沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox)，并检查最后的工具调用是否已生效。 |
| 排队的命令和文件写入 | 当智能体处于 `pausing` 状态时，任何 worker 都可以启动排队的命令或文件写入，即使会话历史显示其已被中断。 | 停止沙箱，并检查最后的工具调用是否已生效。 |
| 后台进程 | 它们会一直运行到会话的容器或 Pod 结束。如果 worker 在容器或 Pod 之外运行，这些进程可能会在 worker 结束后继续运行。 | 停止沙箱。 |
| MCP 和自定义工具调用 | 已发送的调用可能会完成，即使会话历史显示其已被中断。即使在 `paused` 状态下，您的应用程序也可以启动自定义工具调用。 | 停止您的应用程序，并检查工具自身的记录。 |
| 工具列举和网络工具 | MCP 工具列举可能会重试。网络搜索和抓取可能在不出现在历史记录中的情况下运行。 | 检查工具自身的记录。 |
| Git 传输 | 通过服务器进行的传输会在约 10 秒内结束。 | 停止沙箱以更早地结束它们。 |
| [出口网关](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#environment-variable-credentials)流量 | 网关可能会持续发送凭据 1 分钟，并将连接保持 2 分钟。 | 停止沙箱以更早地结束其流量。 |
| 记忆存储写入 | worker 的令牌最多可在一小时内写入，即使处于 `paused` 状态。 | 执行[停止沙箱的所有步骤](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox)，并[审计记忆更改](https://platform.claude.com/docs/zh-CN/managed-agents/memory#audit-memory-changes)。 |
| 作为子智能体的工作 | 协调者的会话不会被暂停。其沙箱可能保留访问权限，子智能体的调用可能会启动或完成，即使处于 `paused` 状态。 | 暂停每个在 `agent.multiagent` (csharp, go: `Agent.Multiagent`) 中包含该智能体的会话所属的协调者。 |
| 数据库恢复 | 比备份更新的暂停请求或强制停止会丢失，因此智能体可能再次工作。 | 请参阅[在数据库恢复过程中保持暂停](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/keep-a-pause-through-a-database-restore)。 |

[智能体会话列表](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#check-the-result)不包含将该智能体用作子智能体的协调者的会话。

## `/workspace` 中的文件

如果会话没有 `/workspace` 卷，其文件会随沙箱一起消失。暂停不会保护已终止、已归档和已删除会话的卷，这些卷随时可能丢失。它也不会保护您未暂停的协调者。

从正在运行的容器或 Pod 中复制文件，或以只读方式挂载卷。在 Docker Compose 上，卷的名称为 `<project>-ws-<session-id>`；在 Kubernetes 上，卷的名称为 `workspace-<sandbox-name>`。请使用不跟随符号链接的工具，例如 `tar`。检查复制过程没有打印错误，并且 `tar -tf` 列出了您预期的文件。请在空文件夹中解包。

空闲时间在暂停期间可能会继续计算：

* **Docker Compose：** 取消暂停后的下一次检查（每小时一次或在重启时）可能会删除超过空闲限制的卷。`.env` 中的 `CMA_SANDBOX_WORKSPACE_KEEP` 用于设置该限制，默认值为 7 天。
* **Kubernetes：** 只有在 dispatcher 记录了暂停时，[`dispatcher.retentionDays`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#free-a-sessions-volume) 的天数才会从零重新开始计算。它每 5 分钟检查一次，并且只有在该设置大于 `0` 时才会记录暂停。如果您运行的不是最新版本，请检查[此设置是否会在暂停期间删除文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#from-0-17-0)。

要重置空闲时间，请以管理员身份向每个处于空闲或 `paused` 状态的会话发送不含任何更改的[更新会话请求](https://platform.claude.com/docs/zh-CN/api/beta/sessions/update)。对于已暂停的智能体，请等待 `paused`，并在即将取消暂停时发送这些请求：

<CodeGroup>
  <CodeGroupItem>
    为每个会话发送一次此请求：

    ```bash cURL
    curl "$ANTHROPIC_BASE_URL/v1/sessions/sesn_local_011CZkZAtmR3yMPDzynEDxu7" \
      -sS \
      --fail-with-body \
      -H "x-api-key: $ANTHROPIC_API_KEY" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: managed-agents-2026-04-01" \
      -H "content-type: application/json" \
      -d '{}'
    ```
  </CodeGroupItem>

  <CodeGroupItem>
    为每个会话发送一次此请求：

    ```bash CLI
    ant beta:sessions update --session-id sesn_local_011CZkZAtmR3yMPDzynEDxu7
    ```
  </CodeGroupItem>

  ```python Python
  client = Anthropic()

  for session in client.beta.sessions.list(
      agent_id="agent_local_011CYm1BLqPXpQRk5khsSXrs", statuses=["idle"]
  ):
      print(session.id, client.beta.sessions.update(session.id).updated_at)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  for await (const session of client.beta.sessions.list({
    agent_id: "agent_local_011CYm1BLqPXpQRk5khsSXrs",
    statuses: ["idle"]
  })) {
    const updated = await client.beta.sessions.update(session.id, {});
    console.log(updated.id, updated.updated_at);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Sessions;

  AnthropicClient client = new();

  var sessions = await client.Beta.Sessions.List(
      new() { AgentID = "agent_local_011CYm1BLqPXpQRk5khsSXrs", Statuses = [Status.Idle] }
  );
  await foreach (var session in sessions.Paginate())
  {
      var updated = await client.Beta.Sessions.Update(session.ID);
      Console.WriteLine($"{updated.ID} {updated.UpdatedAt:O}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()
  ctx := context.Background()

  sessions := client.Beta.Sessions.ListAutoPaging(ctx, anthropic.BetaSessionListParams{
  	AgentID:  anthropic.String("agent_local_011CYm1BLqPXpQRk5khsSXrs"),
  	Statuses: []string{"idle"},
  })
  for sessions.Next() {
  	updated, err := client.Beta.Sessions.Update(
  		ctx,
  		sessions.Current().ID,
  		anthropic.BetaSessionUpdateParams{},
  	)
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(updated.ID, updated.UpdatedAt)
  }
  if err := sessions.Err(); err != nil {
  	panic(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.sessions.SessionListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = SessionListParams.builder()
          .agentId("agent_local_011CYm1BLqPXpQRk5khsSXrs")
          .addStatus(SessionListParams.Status.IDLE)
          .build();
      for (var session : client.beta().sessions().list(params).autoPager()) {
          var updated = client.beta().sessions().update(session.id());
          IO.println(updated.id() + " " + updated.updatedAt());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $sessions = $client->beta->sessions->list(
      agentID: 'agent_local_011CYm1BLqPXpQRk5khsSXrs',
      statuses: ['idle'],
  );
  foreach ($sessions->pagingEachItem() as $session) {
      $updated = $client->beta->sessions->update($session->id);
      echo "{$updated->id} {$updated->updatedAt->format('c')}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  sessions = client.beta.sessions.list(
    agent_id: "agent_local_011CYm1BLqPXpQRk5khsSXrs",
    statuses: [:idle]
  )
  sessions.auto_paging_each do |session|
    updated = client.beta.sessions.update(session.id)
    puts "#{updated.id} #{updated.updated_at}"
  end
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::sessions::{BetaManagedAgentsSessionStatus, SessionListParams},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let sessions = client.beta().sessions();
      let params = SessionListParams::new()
          .agent_id("agent_local_011CYm1BLqPXpQRk5khsSXrs")
          .add_status(BetaManagedAgentsSessionStatus::Idle);
      // unvalidated() 会接受 status 不是字符串的会话。
      let mut idle = sessions.list(params).unvalidated().auto_pager();
      while let Some(session) = idle.try_next().await? {
          let updated = sessions.update(session.id()?).unvalidated().await?;
          println!("{} {}", updated.id()?, updated.updated_at()?);
      }
      Ok(())
  }
  ```
</CodeGroup>
