---
title: 为异步工具构建客户端
url: https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-tutorial
description: 编写一个完整的程序，在后台运行一个缓慢的自定义工具，并在该工具运行期间向智能体发送消息。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
---

假设您让发布智能体执行部署，随后又想起发布说明也该交了。您希望现在就拿到草稿，而不是等部署结束之后。

在本教程中，您将构建一个客户端，通过一个使用 [“async tools”（异步工具）](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)的会话同时获得这两项结果。您将学习如何在后台运行自定义工具、在其运行期间发送消息，以及如何判断轮次何时结束。整个过程大约需要 10 分钟。

## 开始之前

您需要以下内容：

* [最新版本的 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#latest-versions)
* SDK 能够找到的凭据，例如您的 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)
* 一个[智能体环境](https://platform.claude.com/docs/zh-CN/managed-agents/environments)

## 创建智能体

创建一个带有一个[自定义工具](https://platform.claude.com/docs/zh-CN/managed-agents/tools#custom-tools) `deploy` 的智能体。异步工具不需要更改工具的定义：

<CodeGroup defaultLanguage="CLI">
  <CodeGroupItem>
    此请求发送的是来自您的 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)的访问令牌。工作负载（例如 CI 作业）则使用来自[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)的令牌。如果您有开发者 API 密钥，请[发送该密钥来代替令牌](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#run-the-docs-samples-with-a-key)。

    ```bash cURL
    curl -fsSL https://api.anthropic.com/v1/agents \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: managed-agents-2026-04-01" \
      -H "content-type: application/json" \
      -d '{
        "name": "Release Agent",
        "model": "claude-opus-5-6",
        "tools": [
          {
            "type": "custom",
            "name": "deploy",
            "description": "Deploy a Git branch to staging",
            "input_schema": {
              "type": "object",
              "properties": {
                "branch": {"type": "string", "description": "Branch name"}
              },
              "required": ["branch"]
            }
          }
        ]
      }'
    ```
  </CodeGroupItem>

  <CodeGroupItem>
    ```bash CLI
    ant apply agent.md
    ```

    <File filename="agent.md">
      ```markdown
      ---
      name: Release Agent
      model: claude-opus-5-6
      tools:
        - type: custom
          name: deploy
          description: Deploy a Git branch to staging
          input_schema:
            type: object
            properties:
              branch:
                type: string
                description: Branch name
            required:
              - branch
      ---
      ```
    </File>

    智能体的 ID 位于 `claude-lock.json` 中。
  </CodeGroupItem>

  ```python Python
  from anthropic import Anthropic

  client = Anthropic()

  agent = client.beta.agents.create(
      name="Release Agent",
      model="claude-opus-5-6",
      tools=[
          {
              "type": "custom",
              "name": "deploy",
              "description": "Deploy a Git branch to staging",
              "input_schema": {
                  "type": "object",
                  "properties": {
                      "branch": {"type": "string", "description": "Branch name"},
                  },
                  "required": ["branch"],
              },
          },
      ],
  )
  print(agent.id)
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  const client = new Anthropic();

  const agent = await client.beta.agents.create({
    name: "Release Agent",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "custom",
        name: "deploy",
        description: "Deploy a Git branch to staging",
        input_schema: {
          type: "object",
          properties: { branch: { type: "string", description: "Branch name" } },
          required: ["branch"]
        }
      }
    ]
  });
  console.log(agent.id);
  ```

  ```csharp C#
  using System.Text.Json;
  using Anthropic;
  using Anthropic.Models.Beta.Agents;

  var client = new AnthropicClient();

  var agent = await client.Beta.Agents.Create(new()
  {
      Name = "Release Agent",
      Model = BetaManagedAgentsModel.ClaudeOpus5_6,
      Tools =
      [
          new BetaManagedAgentsCustomToolParams
          {
              Name = "deploy",
              Description = "Deploy a Git branch to staging",
              InputSchema = new()
              {
                  Properties = new Dictionary<string, JsonElement>
                  {
                      ["branch"] = JsonSerializer.SerializeToElement(
                          new { type = "string", description = "Branch name" }
                      ),
                  },
                  Required = ["branch"],
              },
          },
      ],
  });
  Console.WriteLine(agent.ID);
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  func main() {
  	client := anthropic.NewClient()
  	ctx := context.Background()

  	agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
  		Name: "Release Agent",
  		Model: anthropic.BetaManagedAgentsModelConfigParams{
  			ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
  		},
  		Tools: []anthropic.BetaAgentNewParamsToolUnion{{
  			OfCustom: &anthropic.BetaManagedAgentsCustomToolParams{
  				Name:        "deploy",
  				Description: "Deploy a Git branch to staging",
  				InputSchema: anthropic.BetaManagedAgentsCustomToolInputSchemaParam{
  					Properties: map[string]any{
  						"branch": map[string]any{
  							"type":        "string",
  							"description": "Branch name",
  						},
  					},
  					Required: []string{"branch"},
  				},
  			},
  		}},
  	})
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(agent.ID)
  }
  ```

  ```java Java
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.agents.*;
  import java.util.Map;

  void main() {
      var client = AnthropicOkHttpClient.fromEnv();

      var agent = client.beta().agents().create(AgentCreateParams.builder()
          .name("Release Agent")
          .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
          .addTool(BetaManagedAgentsCustomToolParams.builder()
              .name("deploy")
              .description("Deploy a Git branch to staging")
              .inputSchema(BetaManagedAgentsCustomToolInputSchema.builder()
                  .properties(BetaManagedAgentsCustomToolInputSchema.Properties.builder()
                      .putAdditionalProperty("branch", JsonValue.from(Map.of(
                          "type", "string",
                          "description", "Branch name")))
                      .build())
                  .addRequired("branch")
                  .build())
              .build())
          .build());
      IO.println(agent.id());
  }
  ```

  ```php PHP
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolInputSchema;
  use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolParams;
  use Anthropic\Beta\Agents\BetaManagedAgentsModel;
  use Anthropic\Client;

  require_once __DIR__ . '/vendor/autoload.php';

  $client = new Client();

  $agent = $client->beta->agents->create(
      name: 'Release Agent',
      model: BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
      tools: [
          BetaManagedAgentsCustomToolParams::with(
              name: 'deploy',
              description: 'Deploy a Git branch to staging',
              inputSchema: BetaManagedAgentsCustomToolInputSchema::with(
                  properties: ['branch' => ['type' => 'string', 'description' => 'Branch name']],
                  required: ['branch'],
              ),
          ),
      ],
  );
  echo $agent->id, PHP_EOL;
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::Client.new

  agent = client.beta.agents.create(
    name: "Release Agent",
    model: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
    tools: [
      {
        type: :custom,
        name: "deploy",
        description: "Deploy a Git branch to staging",
        input_schema: {
          type: :object,
          properties: { branch: { type: "string", description: "Branch name" } },
          required: ["branch"]
        }
      }
    ]
  )
  puts agent.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::agents::{
          AgentCreateParams, BetaManagedAgentsCustomToolInputSchema,
          BetaManagedAgentsCustomToolParams, BetaManagedAgentsModel,
      },
  };
  use serde_json::json;

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let schema = BetaManagedAgentsCustomToolInputSchema::try_from(json!({
          "type": "object",
          "properties": {
              "branch": { "type": "string", "description": "Branch name" },
          },
          "required": ["branch"],
      }))?;
      let deploy = BetaManagedAgentsCustomToolParams::builder()
          .name("deploy")
          .description("Deploy a Git branch to staging")
          .input_schema(schema)
          .build();
      let params = AgentCreateParams::builder()
          .name("Release Agent")
          .model(BetaManagedAgentsModel::ClaudeOpus5_6)
          .add_tool(deploy)
          .build();
      let agent = client.beta().agents().create(params).await?;
      println!("{}", agent.id);
      Ok(())
  }
  ```
</CodeGroup>

保存智能体的 ID，它以 `agent_` 开头。

## 创建会话

按照[启用异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run#turn-on-async-tools)中所示，为该智能体创建一个会话。保存会话的 ID，它以 `sesn_` 开头。如果请求返回 400 错误，请参阅[创建会话时的错误](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-errors#while-you-create-a-session)。

## 设置程序

本节及接下来的两节各自添加同一个程序的一部分。请将适用于您所用语言的各部分按顺序放入一个新文件中。在您添加最后一部分之前，程序不会打印任何内容。

第一部分创建客户端，并定义一个代替您部署代码的替身函数，它会休眠 2 秒。将 `sesn_...` 替换为您的会话 ID：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    此工作流所需的逻辑超出了单个 shell 命令的能力。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    此工作流所需的逻辑超出了单个 shell 命令的能力。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  ```python Python
  import threading
  import time

  from anthropic import Anthropic

  client = Anthropic()

  session_id = "sesn_..."


  def run_deploy(tool_input: dict[str, object]) -> str:
      time.sleep(2)
      if "branch" not in tool_input:
          raise ValueError("branch is required")
      return "Deployed to staging."
  ```

  ```typescript TypeScript
  import Anthropic from "@anthropic-ai/sdk";

  const client = new Anthropic();

  const sessionId = "sesn_...";

  async function runDeploy(input: Record<string, unknown>): Promise<string> {
    await new Promise((resolve) => setTimeout(resolve, 2000));
    if (!("branch" in input)) {
      throw new Error("branch is required");
    }
    return "Deployed to staging.";
  }
  ```

  ```csharp C#
  using System.Text.Json;
  using Anthropic;
  using Anthropic.Models.Beta.Sessions.Events;

  var client = new AnthropicClient();

  var sessionId = "sesn_...";

  static async Task<string> RunDeploy(IReadOnlyDictionary<string, JsonElement> input)
  {
      await Task.Delay(TimeSpan.FromSeconds(2));
      return input.ContainsKey("branch")
          ? "Deployed to staging."
          : throw new ArgumentException("branch is required");
  }
  ```

  ```go Go
  package main

  import (
  	"context"
  	"errors"
  	"fmt"
  	"log"
  	"sync"
  	"time"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  )

  func runDeploy(input map[string]any) (string, error) {
  	time.Sleep(2 * time.Second)
  	if _, ok := input["branch"]; !ok {
  		return "", errors.New("branch is required")
  	}
  	return "Deployed to staging.", nil
  }

  func main() {
  	ctx := context.Background()
  	client := anthropic.NewClient()

  	sessionID := "sesn_..."
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsAgentCustomToolUseEvent;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserCustomToolResultEventParams;
  import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserMessageEventParams;
  import com.anthropic.models.beta.sessions.events.EventSendParams;

  final AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  final String sessionId = "sesn_...";

  String runDeploy(BetaManagedAgentsAgentCustomToolUseEvent.Input input) throws InterruptedException {
      Thread.sleep(Duration.ofSeconds(2));
      if (!input._additionalProperties().containsKey("branch")) {
          throw new IllegalArgumentException("branch is required");
      }
      return "Deployed to staging.";
  }
  ```

  ```php PHP
  // 在文件开头写入 PHP 起始标签
  use Anthropic\Beta\Sessions\Events\ManagedAgentsTextBlock;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsUserCustomToolResultEventParams;
  use Anthropic\Beta\Sessions\Events\ManagedAgentsUserMessageEventParams;
  use Anthropic\Client;

  require_once __DIR__ . '/vendor/autoload.php';

  $client = new Client();

  $sessionId = 'sesn_...';

  $runDeploy = function (mixed $input): string {
      sleep(2);
      if (!is_array($input) || !array_key_exists('branch', $input)) {
          throw new \InvalidArgumentException('branch is required');
      }
      return 'Deployed to staging.';
  };
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::Client.new

  session_id = "sesn_..."

  run_deploy = lambda do |input|
    sleep 2
    raise ArgumentError, "branch is required" unless input.key?(:branch)
    "Deployed to staging."
  end
  ```

  ```rust Rust
  use std::time::Duration;

  use anthropic::{
      Client,
      types::beta::sessions::events::{
          BetaManagedAgentsAgentCustomToolUseEvent,
          BetaManagedAgentsAgentMessageContentBlock as Block, BetaManagedAgentsEventParams,
          BetaManagedAgentsSessionStatusIdleEventStopReason as StopReason,
          BetaManagedAgentsStreamSessionEvents as Event,
          BetaManagedAgentsUserCustomToolResultEventParams, EventSendParams,
      },
  };
  use serde_json::Value;

  const SESSION_ID: &str = "sesn_...";

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = Client::from_env()?;
      serve(&client).await
  }

  async fn run_deploy(input: &Value) -> anyhow::Result<&'static str> {
      tokio::time::sleep(Duration::from_secs(2)).await;
      anyhow::ensure!(input.get("branch").is_some(), "branch is required");
      Ok("Deployed to staging.")
  }
  ```
</CodeGroup>

## 运行工具并发送其结果

接下来，添加发送消息的代码和运行工具的代码。如果部署失败，程序会发送一个错误结果，因为调用在获得结果之前会一直处于打开状态：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    此工作流所需的逻辑超出了单个 shell 命令的能力。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    此工作流所需的逻辑超出了单个 shell 命令的能力。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  ```python Python
  def send_message(text: str) -> None:
      client.beta.sessions.events.send(
          session_id,
          events=[{"type": "user.message", "content": [{"type": "text", "text": text}]}],
      )


  def deploy(call_id: str, tool_input: dict[str, object]) -> None:
      try:
          text, is_error = run_deploy(tool_input), False  # Your own code
      except Exception as error:
          text, is_error = f"Deploy failed: {error}", True
      client.beta.sessions.events.send(
          session_id,
          events=[
              {
                  "type": "user.custom_tool_result",
                  "custom_tool_use_id": call_id,
                  "content": [{"type": "text", "text": text}],
                  "is_error": is_error,
              },
          ],
      )
  ```

  ```typescript TypeScript
  async function sendMessage(text: string): Promise<void> {
    await client.beta.sessions.events.send(sessionId, {
      events: [{ type: "user.message", content: [{ type: "text", text }] }]
    });
  }

  async function deploy(callId: string, input: Record<string, unknown>): Promise<void> {
    let text: string;
    let isError = false;
    try {
      text = await runDeploy(input); // Your own code
    } catch (error) {
      text = `Deploy failed: ${error instanceof Error ? error.message : error}`;
      isError = true;
    }
    await client.beta.sessions.events.send(sessionId, {
      events: [
        {
          type: "user.custom_tool_result",
          custom_tool_use_id: callId,
          content: [{ type: "text", text }],
          is_error: isError
        }
      ]
    });
  }
  ```

  ```csharp C#
  Task SendMessage(string text) => client.Beta.Sessions.Events.Send(sessionId, new()
  {
      Events =
      [
          new BetaManagedAgentsUserMessageEventParams
          {
              Content = [new BetaManagedAgentsTextBlock { Text = text }],
          },
      ],
  });

  async Task Deploy(string callId, IReadOnlyDictionary<string, JsonElement> input)
  {
      var (text, isError) = ("", false);
      try
      {
          text = await RunDeploy(input);  // Your own code
      }
      catch (Exception error)
      {
          (text, isError) = ($"Deploy failed: {error.Message}", true);
      }
      try
      {
          await client.Beta.Sessions.Events.Send(sessionId, new()
          {
              Events =
              [
                  new BetaManagedAgentsUserCustomToolResultEventParams
                  {
                      CustomToolUseID = callId,
                      Content = [new BetaManagedAgentsTextBlock { Text = text }],
                      IsError = isError,
                  },
              ],
          });
      }
      catch (Exception error)
      {
          Console.Error.WriteLine(error);
      }
  }
  ```

  ```go Go
  send := func(event anthropic.BetaManagedAgentsEventParamsUnion) error {
  	_, err := client.Beta.Sessions.Events.Send(ctx, sessionID, anthropic.BetaSessionEventSendParams{
  		Events: []anthropic.BetaManagedAgentsEventParamsUnion{event},
  	})
  	return err
  }
  sendMessage := func(text string) {
  	if err := send(anthropic.BetaManagedAgentsEventParamsUnion{
  		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
  			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
  				OfText: &anthropic.BetaManagedAgentsTextBlockParam{Text: text},
  			}},
  		},
  	}); err != nil {
  		panic(err)
  	}
  }
  deploy := func(callID string, input map[string]any) {
  	text, deployErr := runDeploy(input) // Your own code
  	if deployErr != nil {
  		text = "Deploy failed: " + deployErr.Error()
  	}
  	if err := send(anthropic.BetaManagedAgentsEventParamsUnion{
  		OfUserCustomToolResult: &anthropic.BetaManagedAgentsUserCustomToolResultEventParams{
  			CustomToolUseID: callID,
  			Content: []anthropic.BetaManagedAgentsUserCustomToolResultEventParamsContentUnion{{
  				OfText: &anthropic.BetaManagedAgentsTextBlockParam{Text: text},
  			}},
  			IsError: anthropic.Bool(deployErr != nil),
  		},
  	}); err != nil {
  		log.Print(err)
  	}
  }
  ```

  ```java Java
  void sendMessage(String text) {
      client.beta().sessions().events().send(
          sessionId,
          EventSendParams.builder()
              .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
                  .addTextContent(text)
                  .build())
              .build());
  }

  void deploy(String callId, BetaManagedAgentsAgentCustomToolUseEvent.Input input) {
      var result = BetaManagedAgentsUserCustomToolResultEventParams.builder()
          .customToolUseId(callId);
      try {
          var output = runDeploy(input);  // Your own code
          result.addTextContent(output)
              .isError(false);
      } catch (Exception error) {
          result.addTextContent("Deploy failed: " + error.getMessage())
              .isError(true);
      }
      client.beta().sessions().events().send(
          sessionId,
          EventSendParams.builder()
              .addEvent(result.build())
              .build());
  }
  ```

  ```php PHP
  // PHP 没有内置线程，因此每次调用都会重新运行此命令行脚本
  // 在其独立进程中运行。请将此代码块放在任何创建 API 资源的代码之前。
  if (isset($argv[3])) {
      [, $sessionId, $callId, $input] = $argv;
      try {
          [$text, $isError] = [$runDeploy(json_decode($input, true)), false]; // Your own code
      } catch (\Throwable $error) {
          [$text, $isError] = ["Deploy failed: {$error->getMessage()}", true];
      }
      $client->beta->sessions->events->send($sessionId, events: [
          ManagedAgentsUserCustomToolResultEventParams::with(
              customToolUseID: $callId,
              content: [ManagedAgentsTextBlock::with(text: $text)],
              isError: $isError,
          ),
      ]);
      exit;
  }

  $sendMessage = fn (string $text) => $client->beta->sessions->events->send($sessionId, events: [
      ManagedAgentsUserMessageEventParams::with(content: [ManagedAgentsTextBlock::with(text: $text)]),
  ]);
  ```

  ```ruby Ruby
  send_message = lambda do |text|
    client.beta.sessions.events.send_(
      session_id,
      events: [{ type: "user.message", content: [{ type: "text", text: text }] }]
    )
  end

  deploy = lambda do |call_id, input|
    text, is_error = begin
      [run_deploy.call(input), false] # Your own code
    rescue => error
      ["Deploy failed: #{error.message}", true]
    end
    client.beta.sessions.events.send_(
      session_id,
      events: [{
        type: "user.custom_tool_result",
        custom_tool_use_id: call_id,
        content: [{ type: "text", text: text }],
        is_error: is_error
      }]
    )
  end
  ```

  ```rust Rust
  async fn send(client: &Client, event: BetaManagedAgentsEventParams) -> anyhow::Result<()> {
      let params = EventSendParams::builder()
          .session_id(SESSION_ID)
          .events([event])
          .build();
      client.beta().sessions().events().send(params).await?;
      Ok(())
  }

  async fn send_message(client: &Client, text: &str) -> anyhow::Result<()> {
      send(client, BetaManagedAgentsEventParams::user_message(text)).await
  }

  async fn deploy(
      client: Client,
      call: BetaManagedAgentsAgentCustomToolUseEvent,
  ) -> anyhow::Result<()> {
      let result = BetaManagedAgentsUserCustomToolResultEventParams::new(call.id);
      // 您自己的代码
      let result = match run_deploy(&call.input).await {
          Ok(text) => result.content(text),
          Err(error) => result
              .content(format!("Deploy failed: {error}"))
              .is_error(true),
      };
      send(&client, result.into()).await
  }
  ```
</CodeGroup>

## 读取事件流

最后一部分打开事件流并请求执行部署。当调用的事件到达时，程序会在后台启动 `deploy`，并请求编写发布说明。它在 `requires_action` 时会继续读取，因为只要有调用[等待您处理](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools#terms)，轮次就没有结束。

该程序不会检查每个调用的[权限结果](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies#act-on-the-outcome-of-each-call)，因此请仅将其用于设置为 `always_allow` 的工具。对于您通过 API 创建的自定义工具，这是默认设置。

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    此工作流所需的逻辑超出了单个 shell 命令的能力。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    此工作流所需的逻辑超出了单个 shell 命令的能力。请使用 [Anthropic SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 来运行它。
  </CodeGroupItem>

  ```python Python
  # 先打开流，再发送用户消息
  with client.beta.sessions.events.stream(session_id) as stream:
      send_message("Deploy main to staging.")
      for event in stream:
          match event.type:
              case "agent.custom_tool_use" if event.name == "deploy":
                  # 在后台运行该工具
                  threading.Thread(target=deploy, args=(event.id, event.input)).start()
                  send_message("While that runs, draft the release note.")
              case "agent.message":
                  for block in event.content:
                      if block.type == "text":
                          print(block.text)
              case "session.status_idle":
                  # 处于 requires_action 时，有调用在等待您处理，因此继续读取
                  if event.stop_reason.type != "requires_action":
                      print(f"Session idle: {event.stop_reason.type}")
                      break
              case "session.status_terminated":
                  break
  ```

  ```typescript TypeScript
  // 先打开流，再发送用户消息
  const stream = await client.beta.sessions.events.stream(sessionId);
  await sendMessage("Deploy main to staging.");

  events: for await (const event of stream) {
    switch (event.type) {
      case "agent.custom_tool_use":
        if (event.name === "deploy") {
          // 在后台运行该工具
          deploy(event.id, event.input).catch(console.error);
          await sendMessage("While that runs, draft the release note.");
        }
        break;
      case "agent.message":
        for (const block of event.content) {
          if (block.type === "text") {
            console.log(block.text);
          }
        }
        break;
      case "session.status_idle":
        // 在 requires_action 状态下，有调用在等待您处理，因此请继续读取
        if (event.stop_reason.type !== "requires_action") {
          console.log(`Session idle: ${event.stop_reason.type}`);
          break events;
        }
        break;
      case "session.status_terminated":
        break events;
    }
  }
  ```

  ```csharp C#
  var deploys = new List<Task>();

  // 先打开流，再发送用户消息。raw-response 调用
  // 会立即打开流；普通调用则会等到第一次读取时才打开。
  using var stream = await client.Beta.Sessions.Events.WithRawResponse.StreamStreaming(sessionId);
  await SendMessage("Deploy main to staging.");

  await foreach (var streamEvent in stream.Enumerate())
  {
      if (streamEvent.Value is BetaManagedAgentsAgentCustomToolUseEvent { Name: "deploy" } call)
      {
          // 在后台运行工具
          deploys.Add(Task.Run(() => Deploy(call.ID, call.Input)));
          await SendMessage("While that runs, draft the release note.");
      }
      else if (streamEvent.Value is BetaManagedAgentsAgentMessageEvent message)
      {
          foreach (var block in message.Content)
          {
              if (block.Value is BetaManagedAgentsTextBlock textBlock)
              {
                  Console.WriteLine(textBlock.Text);
              }
          }
      }
      else if (streamEvent.Value is BetaManagedAgentsSessionStatusIdleEvent idle)
      {
          // 处于 requires_action 时，有调用在等待您处理，因此请继续读取
          if (idle.StopReason.Value is not BetaManagedAgentsSessionRequiresAction)
          {
              Console.WriteLine($"Session idle: {idle.StopReason.Type.Raw()}");
              break;
          }
      }
      else if (streamEvent.Value is BetaManagedAgentsSessionStatusTerminatedEvent)
      {
          break;
      }
  }
  await Task.WhenAll(deploys);
  ```

  ```go Go
  	var deploys sync.WaitGroup
  	defer deploys.Wait()

  	// 先打开流，再发送用户消息
  	stream := client.Beta.Sessions.Events.StreamEvents(ctx, sessionID, anthropic.BetaSessionEventStreamParams{})
  	defer stream.Close()
  	if err := stream.Err(); err != nil {
  		panic(err)
  	}
  	sendMessage("Deploy main to staging.")

  events:
  	for stream.Next() {
  		switch event := stream.Current().AsAny().(type) {
  		case anthropic.BetaManagedAgentsAgentCustomToolUseEvent:
  			if event.Name == "deploy" {
  				// 在后台运行工具
  				deploys.Go(func() { deploy(event.ID, event.Input) })
  				sendMessage("While that runs, draft the release note.")
  			}
  		case anthropic.BetaManagedAgentsAgentMessageEvent:
  			for _, block := range event.Content {
  				if block.Type == "text" {
  					fmt.Println(block.Text)
  				}
  			}
  		case anthropic.BetaManagedAgentsSessionStatusIdleEvent:
  			// 处于 requires_action 时，有调用在等待您处理，因此请继续读取
  			if event.StopReason.Type != "requires_action" {
  				fmt.Printf("Session idle: %s\n", event.StopReason.Type)
  				break events
  			}
  		case anthropic.BetaManagedAgentsSessionStatusTerminatedEvent:
  			break events
  		}
  	}
  	if err := stream.Err(); err != nil {
  		panic(err)
  	}
  }
  ```

  ```java Java
  void main() {
      // 先打开流，再发送用户消息
      try (var deploys = Executors.newVirtualThreadPerTaskExecutor();
          var stream = client.beta().sessions().events().streamStreaming(sessionId)) {
          sendMessage("Deploy main to staging.");

          events:
          for (var event : stream) {
              switch (event.type().value()) {
                  case AGENT_CUSTOM_TOOL_USE -> {
                      var call = event.asAgentCustomToolUse();
                      if (call.name().equals("deploy")) {
                          // 在后台运行该工具
                          deploys.execute(() -> deploy(call.id(), call.input()));
                          sendMessage("While that runs, draft the release note.");
                      }
                  }
                  case AGENT_MESSAGE -> event.asAgentMessage().content().forEach(block ->
                      block.text().ifPresent(textBlock -> IO.println(textBlock.text())));
                  case SESSION_STATUS_IDLE -> {
                      // 处于 requires_action 时有调用在等待您处理，因此请继续读取
                      var stopReason = event.asSessionStatusIdle().stopReason();
                      if (!stopReason.isRequiresAction()) {
                          IO.println("Session idle: " + stopReason.type().asString());
                          break events;
                      }
                  }
                  case SESSION_STATUS_TERMINATED -> {
                      break events;
                  }
                  default -> {}
              }
          }
      }
  }
  ```

  ```php PHP
  $deploys = [];

  // 先打开流，再发送用户消息
  $stream = $client->beta->sessions->events->streamStream($sessionId);
  $sendMessage('Deploy main to staging.');

  foreach ($stream as $event) {
      switch (true) {
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsAgentCustomToolUseEvent:
              if ($event->name === 'deploy') {
                  // 在后台运行该工具
                  $input = json_encode($event->input, JSON_THROW_ON_ERROR);
                  $command = [PHP_BINARY, __FILE__, $sessionId, $event->id, $input];
                  $deploys[] = proc_open($command, [], $pipes)
                      ?: throw new \RuntimeException('Could not start the deploy process');
                  $sendMessage('While that runs, draft the release note.');
              }
              break;
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsAgentMessageEvent:
              foreach ($event->content as $block) {
                  if ($block instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsTextBlock) {
                      echo $block->text, PHP_EOL;
                  }
              }
              break;
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionStatusIdleEvent:
              // 处于 requires_action 时，有调用在等待您处理，因此请继续读取
              if (!$event->stopReason instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionRequiresAction) {
                  echo "Session idle: {$event->stopReason->type}", PHP_EOL;
                  break 2; // Break foreach loop
              }
              break;
          case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionStatusTerminatedEvent:
              break 2; // Break foreach loop
      }
  }
  $stream->close();
  array_map(proc_close(...), $deploys);
  ```

  ```ruby Ruby
  deploys = []

  # 先打开流，再发送用户消息
  stream = client.beta.sessions.events.stream_events(session_id)
  send_message.call("Deploy main to staging.")

  stream.each do |event|
    case event
    when Anthropic::Beta::Sessions::BetaManagedAgentsAgentCustomToolUseEvent
      next unless event.name == "deploy"
      # 在后台运行该工具
      deploys << Thread.new { deploy.call(event.id, event.input) }
      send_message.call("While that runs, draft the release note.")
    when Anthropic::Beta::Sessions::BetaManagedAgentsAgentMessageEvent
      event.content.each do |block|
        puts block.text if block.is_a?(Anthropic::Beta::Sessions::BetaManagedAgentsTextBlock)
      end
    when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusIdleEvent
      # 处于 requires_action 时，有调用在等待您处理，因此请继续读取
      stop_reason = event.stop_reason
      next if stop_reason.is_a?(Anthropic::Beta::Sessions::BetaManagedAgentsSessionRequiresAction)
      puts "Session idle: #{stop_reason.type}"
      break
    when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusTerminatedEvent
      break
    end
  end
  deploys.each(&:join)
  ```

  ```rust Rust
  async fn serve(client: &Client) -> anyhow::Result<()> {
      // 先打开流，再发送用户消息
      let events = client.beta().sessions().events();
      let mut stream = events.stream(SESSION_ID).await?;
      send_message(client, "Deploy main to staging.").await?;

      let mut deploys = tokio::task::JoinSet::new();
      while let Some(event) = stream.try_next().await? {
          match event {
              Event::AgentCustomToolUse(call) if call.name == "deploy" => {
                  // 在后台运行该工具
                  let deploy = deploy(client.clone(), call);
                  deploys.spawn(async move {
                      if let Err(error) = deploy.await {
                          eprintln!("{error}");
                      }
                  });
                  send_message(client, "While that runs, draft the release note.").await?;
              }
              Event::AgentMessage(message) => {
                  for block in message.content {
                      if let Block::Text(block) = block {
                          println!("{}", block.text);
                      }
                  }
              }
              // 处于 requires_action 时，有调用在等待您处理，因此请继续读取
              Event::SessionStatusIdle(idle) => match idle.stop_reason {
                  StopReason::RequiresAction(_) => {}
                  reason => {
                      println!("Session idle: {}", reason.kind());
                      break;
                  }
              },
              Event::SessionStatusTerminated(_) => break,
              _ => {}
          }
      }
      deploys.join_all().await;
      Ok(())
  }
  ```
</CodeGroup>

## 运行程序

运行该程序。它会打印智能体的消息，这些消息通常包含草稿和部署的结果。其措辞和顺序每次运行都会有所不同。最后一行表明轮次已经结束：

```text Output wrap
Session idle: end_turn
```

替身函数可能会在智能体写出草稿之前完成。为了让草稿有时间先到达，请让替身函数休眠 60 秒，然后使用一个新会话再次运行该程序。

如果最后一行显示的是其他停止原因，请参阅[停止后线程如何进入空闲状态](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-rules#how-a-thread-goes-idle-after-a-stop)。

## 您构建了什么

您构建了一个客户端，它会在调用事件到达时启动工具，在此期间向智能体发送消息，并在结果就绪时发送结果。

该程序假设只有一个 `deploy` 调用、没有预算，并且没有其他等待您处理的调用。要在您自己的应用程序中使用它，请将替身函数替换为您自己的代码，并[处理失败情况](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-run#handle-failures)，例如提前结束的事件流。

## 后续步骤

<CardGroup cols={2}>
  <Card title="安全使用异步工具" icon="lock" href="https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety">
    防止有风险的步骤在获得审批之前运行。
  </Card>

  <Card title="管理使用异步工具的会话" icon="settings" href="https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-manage">
    发送消息、提前结束工作或重新连接。
  </Card>
</CardGroup>
