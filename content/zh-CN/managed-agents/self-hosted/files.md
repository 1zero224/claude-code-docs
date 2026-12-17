---
title: 自托管 Claude Managed Agents 的 Files API
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files
description: 为您的服务器提供文件存储，以便客户端可以将文件提供给智能体并下载智能体写入的文件。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

Files API 让您的客户端只需上传一次图像或文档，即可在任何消息中通过其 ID 将其展示给智能体。在自托管 Claude Managed Agents 服务器上，Files API 处于预览阶段，并且在您提供文件存储之前处于关闭状态。文件存储可以是一个存储桶，对于运行在单个主机上的服务器，也可以是一个目录。

## 何时使用 Files API

在以下情况下使用 Files API：

* 您有希望智能体读取的图像或文档
* 您希望智能体在其沙箱中处理文件并返回结果
* 您希望在多条消息或多个会话中重复使用某个文件，而无需再次上传

## 您的服务器支持哪些功能

客户端可以上传文件、列出文件、读取文件元数据以及删除文件，但无法下载已上传的文件。当消息在 `image` 或 `document` 块中使用某个文件时，您的服务器会将该文件包含在会话的模型请求中。

您的服务器还可以将文件复制到沙箱中或从沙箱中复制出来：

* **移入文件：** 您作为会话资源附加的文件会出现在 `/mnt/session/uploads` 下，并且是只读的。
* **移出文件：** 客户端可以[下载](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#download-outputs)智能体在 `/mnt/session/outputs` 下写入的文件。您的服务器会将该目录告知智能体。

在 Docker Compose 上，开启 Files API 后即开始复制。在 Kubernetes 上，您还需要[开启复制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#copy-on-kubernetes)。您自行启动的 worker 需要使用其他方式[移入和移出数据](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/sandbox-files#move-data)。

## 开启 Files API

文件存储保存着每个文件的内容。数据库备份不包含这些内容，您的服务器也不会对其加密。请自行备份并加密该存储。

仅允许此部署访问该存储。在您数据库副本上运行的服务器（例如用于预发布环境的服务器）可能会删除您的文件。

<Tabs>
  <Tab title="Kubernetes">
    要将文件存储在存储桶中，请按照以下步骤操作：

    1. 创建一个不存放其他任何内容的私有存储桶。不要为其设置删除、归档或锁定对象的规则。在 AWS 上，请在与您服务器身份相同的账户中创建它。

    2. 为您服务器的 [workload identity（工作负载身份）](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider#give-the-server-a-cloud-credential)授予对该存储桶的以下访问权限：

       * **Amazon S3：** 获取、放置、删除和列出对象的权限，以及中止分段上传的权限
       * **Google Cloud Storage：** Storage Object User 角色
       * **Azure Blob Storage：** Storage Blob Data Contributor 角色

    3. 在您服务器 values 文件的 `server` 块中，指定存储并增加 1 GiB 内存。此示例使用 Azure Blob Storage，并以 chart 的默认内存为基础：

       ```yaml
       server:
         resources:
           requests: {memory: 2560Mi}
           limits: {memory: 7Gi}
         config:
           files:
             store:
               backend: azure
               azure: {account: acmecmafiles, container: files}
       ```

       对于其他云，请替换 `store` 的值：

       * **Amazon S3：** `{backend: s3, s3: {bucket: <bucket>, region: <region>}}`
       * **Google Cloud Storage：** `{backend: gcs, gcs: {bucket: <bucket>}}`

    4. [应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。

    5. 打印每个服务器启动时运行的存储测试结果：

       ```bash
       kubectl -n cma-server logs -l anthropic.com/role=server --tail=-1 | grep 'file store'
       ```
  </Tab>

  <Tab title="Docker Compose">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    要将文件存储在堆栈的 `files` 卷中，请按照以下步骤操作：

    1. 确认主机有 1 GiB 的空闲内存。

    2. 将此设置添加到 `compose.config.yaml`：

       ```yaml
       files:
         store: {backend: directory, directory: {path: /srv/files}}
       ```

    3. 停止您的客户端。在另一个终端中，确认没有处于 `running` 状态的会话。然后，等待比 `CMA_SANDBOX_MAX_IDLE` 多 1 分钟的时间，以便空闲沙箱保存其记忆存储文件。如果您尚未设置该变量，请等待 2 分钟。

    4. 在您的 Compose 终端中，重启服务器和沙箱服务：

       ```bash
       docker compose stop sandbox
       docker compose up -d --force-recreate cma-server sandbox
       ```

    5. 打印您的服务器启动时运行的存储测试结果：

       ```bash
       docker compose logs cma-server | grep 'file store'
       ```

    6. 确认 `docker compose logs sandbox` 显示 `sessions get their files under /mnt/session`。

    两项检查都通过后，再次启动您的客户端。每当您更改 `files.store` 时，请重复步骤 3–6。运行 `docker compose down -v` 会删除 `files` 卷及其中的所有文件。
  </Tab>
</Tabs>

如果存储已就绪，日志会显示 `the file store works: the server wrote, read and deleted an object`。如果显示 `the file store failed its check`，该行的 `error` 字段会给出原因。如果两行都没有出现，请[查看日志](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#read-the-logs)以确认您的服务器已启动。

## 在 Kubernetes 上开启复制

如果您的沙箱运行在 Kubernetes 上，每个沙箱 pod 都需要一个额外的容器来移入和移出文件。该容器会为 pod 的限制增加 0.5 CPU 和 128 MiB 内存。

<Warning>
  在开启复制之前，请使用您发布版本归档中的脚本和 `ant` 版本构建每个沙箱镜像，包括您自己的镜像。如果使用较早的镜像，新的沙箱 pod 将无法运行任何会话。
</Warning>

要添加该容器，请在您正在运行的发布版本归档的顶层目录中按照以下步骤操作：

<Steps>
  <Step title="设置构建变量">
    像[构建其他镜像](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#build-and-push-the-images)时那样设置 `$REGISTRY`、`$TAG` 和 `$PLATFORM`。
  </Step>

  <Step title="构建镜像">
    构建并推送该容器的镜像：

    ```bash
    docker buildx build --platform "$PLATFORM" -f kubernetes/filesync/Dockerfile -t "$REGISTRY/cma-filesync:$TAG" --push .
    ```
  </Step>

  <Step title="在 values 文件中开启复制">
    在每个环境的沙箱 values 文件中，将 `sandbox.files.enabled` 设置为 `true`。将 `sandbox.workspace.size` 设置得足够大，以容纳会话的附加文件、输出和工作目录。
  </Step>

  <Step title="升级沙箱 chart">
    对于每个环境，使用其 Helm release 名称、命名空间、values 文件以及任何 `--set` 选项运行此命令：

    ```bash
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Step>
</Steps>

已经拥有沙箱的会话不会获得复制功能，因此请启动新会话来使用它。每次升级时，请从新归档重新构建该镜像，因为沙箱 pod 没有它就无法启动。

## 上传文件

客户端像在托管服务上一样[上传文件](https://platform.claude.com/docs/zh-CN/managed-agents/files#uploading-files)，并添加 `self-hosted-files-2026-12-09` beta。如果请求在没有该 beta 的情况下上传、列出、读取、下载或使用文件，您的服务器将返回 `400` 错误。

仅将该 beta 发送到您的服务器，因为托管服务会拒绝它。发送方式取决于客户端：

* **cURL：** 将其添加到 `anthropic-beta` 标头中。
* **SDK：** 在每次调用时传递它，而不是在客户端上设置一次。会话调用会为您添加 Managed Agents beta。
* **`ant` CLI：** 使用 `--beta` 传递它。在会话命令中，还需传递 `--beta managed-agents-2026-04-01`。

## 下载智能体的文件

<Note>
  `session.files_synced` 等文件事件处于预览阶段，可能会发生变化。它们需要在 `anthropic-beta` 标头中包含 `self-hosted-files-2026-12-09` beta。
</Note>

会话可能会在您的服务器存储其输出之前进入空闲状态，而删除会话会同时删除这些输出。要全部下载它们，请[将您的客户端指向您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)，并在智能体的轮次结束后按照以下步骤操作：

<Steps>
  <Step title="等待输出同步">
    当您的服务器完成复制某个轮次的输出时，会发送 `session.files_synced` 事件。重复此请求，直到它返回该事件而不是最后一个工具结果。请设置时间限制（例如 5 分钟），因为如果该轮次没有更改任何输出，该事件就不会到达。

    <CodeGroup>
      ```bash cURL
      # 重复执行，直到事件的 type 为 session.files_synced，最长 5 分钟
      curl -sS --fail-with-body -G "$ANTHROPIC_BASE_URL/v1/sessions/sesn_local_011CZkZAtmR3yMPDzynEDxu7/events" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-files-2026-12-09" \
        -d "types[]=user.tool_result" \
        -d "types[]=session.files_synced" \
        -d "order=desc" \
        -d "limit=1"
      ```

      ```bash CLI
      # 重复执行，直到事件的 type 为 session.files_synced，最长 5 分钟
      ant beta:sessions:events list --session-id sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
        --type user.tool_result --type session.files_synced \
        --order desc --max-items 1 \
        --beta managed-agents-2026-04-01 \
        --beta self-hosted-files-2026-12-09
      ```

      ```python Python
      client = Anthropic()
      session_id = os.environ["SESSION_ID"]
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]
      # SDK 没有为 session.files_synced 提供类型
      event_types: list = ["user.tool_result", "session.files_synced"]

      # 每 5 秒检查一次，最长持续 5 分钟
      for _ in range(60):
          events = client.beta.sessions.events.list(
              session_id, types=event_types, order="desc", limit=1, betas=betas
          )
          if events.data and events.data[0].type == "session.files_synced":
              print("Files synced")
              break
          time.sleep(5)
      ```

      ```typescript TypeScript
      const client = new Anthropic();
      const sessionId = process.env.SESSION_ID!;
      const betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];
      // SDK 没有为 session.files_synced 定义类型
      const filesSynced =
        "session.files_synced" as Anthropic.Beta.Sessions.BetaManagedAgentsSessionEventType;

      // 每 5 秒检查一次，最长持续 5 分钟
      for (let attempt = 0; attempt < 60; attempt++) {
        const events = await client.beta.sessions.events.list(sessionId, {
          types: ["user.tool_result", filesSynced],
          order: "desc",
          limit: 1,
          betas
        });
        if (events.data[0]?.type === filesSynced) {
          console.log("Files synced");
          break;
        }
        await new Promise((resolve) => setTimeout(resolve, 5000));
      }
      ```

      ```csharp C#
      AnthropicClient client = new();
      var sessionId = Environment.GetEnvironmentVariable("SESSION_ID")!;
      string[] betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      // 每 5 秒检查一次，最长持续 5 分钟
      for (var attempt = 0; attempt < 60; attempt++)
      {
          var events = await client.Beta.Sessions.Events.List(sessionId, new()
          {
              Types = ["user.tool_result", "session.files_synced"],
              Order = "desc",
              Limit = 1,
              Betas = [.. betas],
          });
          if (events.Items is [var latest] && latest.Type.Raw() == "session.files_synced")
          {
              Console.WriteLine("Files synced");
              break;
          }
          await Task.Delay(TimeSpan.FromSeconds(5));
      }
      ```

      ```go Go
      client := anthropic.NewClient()
      ctx := context.Background()
      sessionID := os.Getenv("SESSION_ID")
      betas := []anthropic.AnthropicBeta{"managed-agents-2026-04-01", "self-hosted-files-2026-12-09"}

      // 每 5 秒检查一次，最长持续 5 分钟
      for range 60 {
      	events, err := client.Beta.Sessions.Events.List(ctx, sessionID, anthropic.BetaSessionEventListParams{
      		Types: []anthropic.BetaManagedAgentsSessionEventType{"user.tool_result", "session.files_synced"},
      		Order: anthropic.BetaSessionEventListParamsOrderDesc,
      		Limit: anthropic.Int(1),
      		Betas: betas,
      	})
      	if err != nil {
      		panic(err)
      	}
      	if len(events.Data) > 0 && events.Data[0].Type == "session.files_synced" {
      		fmt.Println("Files synced")
      		break
      	}
      	time.Sleep(5 * time.Second)
      }
      ```

      ```java Java
      import com.anthropic.models.beta.AnthropicBeta;
      import com.anthropic.models.beta.sessions.events.BetaManagedAgentsSessionEventType;
      import com.anthropic.models.beta.sessions.events.EventListParams;

      void main() throws Exception {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();
          var sessionId = System.getenv("SESSION_ID");
          var betas = List.of(
              AnthropicBeta.of("managed-agents-2026-04-01"),
              AnthropicBeta.of("self-hosted-files-2026-12-09")
          );

          // 每 5 秒检查一次，最长持续 5 分钟
          for (var attempt = 0; attempt < 60; attempt++) {
              var events = client.beta().sessions().events().list(sessionId, EventListParams.builder()
                  .addType(BetaManagedAgentsSessionEventType.USER_TOOL_RESULT)
                  .addType(BetaManagedAgentsSessionEventType.of("session.files_synced"))
                  .order(EventListParams.Order.DESC)
                  .limit(1)
                  .betas(betas)
                  .build()).data();
              if (!events.isEmpty() && events.getFirst().type().asString().equals("session.files_synced")) {
                  IO.println("Files synced");
                  break;
              }
              Thread.sleep(Duration.ofSeconds(5));
          }
      }
      ```

      ```php PHP
      $client = new Client();
      $sessionId = (string) getenv('SESSION_ID');
      $betas = ['managed-agents-2026-04-01', 'self-hosted-files-2026-12-09'];

      // 每 5 秒检查一次，最长持续 5 分钟
      for ($attempt = 0; $attempt < 60; $attempt++) {
          $events = $client->beta->sessions->events->list(
              $sessionId,
              types: ['user.tool_result', 'session.files_synced'],
              order: 'desc',
              limit: 1,
              betas: $betas,
          )->getItems();
          if ($events && $events[0]->type === 'session.files_synced') {
              echo "Files synced\n";
              break;
          }
          sleep(5);
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new
      session_id = ENV.fetch("SESSION_ID")
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]

      # 每 5 秒检查一次，最长持续 5 分钟
      60.times do
        events = client.beta.sessions.events.list(
          session_id,
          types: ["user.tool_result", "session.files_synced"],
          order: :desc,
          limit: 1,
          betas:
        )
        # SDK 中没有 session.files_synced 的类型
        if events.data.first&.type.to_s == "session.files_synced"
          puts "Files synced"
          break
        end
        sleep 5
      end
      ```

      ```rust Rust
      use anthropic::types::beta::sessions::{
          BetaManagedAgentsListOrder,
          events::{BetaManagedAgentsSessionEventType, EventListParams},
      };

      let client = anthropic::Client::from_env()?;
      let session_id = std::env::var("SESSION_ID")?;
      let betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      // 每 5 秒检查一次，最长持续 5 分钟
      for _ in 0..60 {
          let params = EventListParams::new(&session_id)
              .types([
                  BetaManagedAgentsSessionEventType::UserToolResult,
                  BetaManagedAgentsSessionEventType::from_raw("session.files_synced"),
              ])
              .order(BetaManagedAgentsListOrder::Desc)
              .limit(1)
              .betas(betas);
          let events = client.beta().sessions().events().list(params).await?;
          if let Some(event) = events.data.first()
              && event.kind() == "session.files_synced"
          {
              println!("Files synced");
              break;
          }
          tokio::time::sleep(Duration::from_secs(5)).await;
      }
      ```
    </CodeGroup>
  </Step>

  <Step title="检查错误">
    使用相同的两个 beta 和类型 `session.error` [列出会话的事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#list-past-events)。这些事件会报告您的服务器无法存储的任何输出。
  </Step>

  <Step title="列出并下载文件">
    该列表还包括您自己上传的文件，这些文件无法下载。文件名可能重复，因此请按 ID 保存每个输出：

    <CodeGroup>
      ```bash cURL
      # 列出该会话的文件。如果 next_page 不为 null，则使用 &page=<next_page> 重复请求
      curl -sS --fail-with-body "$ANTHROPIC_BASE_URL/v1/files?scope_id=sesn_local_011CZkZAtmR3yMPDzynEDxu7" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-files-2026-12-09"

      # 对每个可下载文件，使用其 ID 重复执行
      curl -fsS "$ANTHROPIC_BASE_URL/v1/files/file_local_011CfRCGw1uK5pYh3mVb8TqD/content" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: managed-agents-2026-04-01,self-hosted-files-2026-12-09" \
        -o file_local_011CfRCGw1uK5pYh3mVb8TqD
      ```

      ```bash CLI
      # 列出会话的文件
      ant beta:files list --scope-id sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
        --beta managed-agents-2026-04-01 \
        --beta self-hosted-files-2026-12-09

      # 对每个可下载文件重复此操作，并附上其 ID
      ant beta:files download --file-id file_local_011CfRCGw1uK5pYh3mVb8TqD \
        --output file_local_011CfRCGw1uK5pYh3mVb8TqD \
        --beta managed-agents-2026-04-01 \
        --beta self-hosted-files-2026-12-09
      ```

      ```python Python
      client = Anthropic()
      session_id = os.environ["SESSION_ID"]
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]

      for file in client.beta.files.list(scope_id=session_id, betas=betas):
          if file.downloadable:
              with client.beta.files.with_streaming_response.download(
                  file.id, betas=betas
              ) as content:
                  content.stream_to_file(file.id)
              print(f"Saved {file.filename} as {file.id}")
      ```

      ```typescript TypeScript
      import { writeFile } from "node:fs/promises";

      const client = new Anthropic();
      const sessionId = process.env.SESSION_ID!;
      const betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      for await (const file of client.beta.files.list({ scope_id: sessionId, betas })) {
        if (file.downloadable) {
          const content = await client.beta.files.download(file.id, { betas });
          await writeFile(file.id, content.body!);
          console.log(`Saved ${file.filename} as ${file.id}`);
        }
      }
      ```

      ```csharp C#
      AnthropicClient client = new();
      var sessionId = Environment.GetEnvironmentVariable("SESSION_ID")!;
      string[] betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      var files = await client.Beta.Files.List(new() { ScopeID = sessionId, Betas = [.. betas] });
      await foreach (var file in files.Paginate())
      {
          if (file.Downloadable is true)
          {
              using var content = await client.Beta.Files.Download(file.ID, new() { Betas = [.. betas] });
              await using var output = File.Create(file.ID);
              await (await content.ReadAsStream()).CopyToAsync(output);
              Console.WriteLine($"Saved {file.Filename} as {file.ID}");
          }
      }
      ```

      ```go Go
      client := anthropic.NewClient()
      ctx := context.Background()
      sessionID := os.Getenv("SESSION_ID")
      betas := []anthropic.AnthropicBeta{"managed-agents-2026-04-01", "self-hosted-files-2026-12-09"}

      files := client.Beta.Files.ListAutoPaging(ctx, anthropic.BetaFileListParams{
      	ScopeID: anthropic.String(sessionID),
      	Betas:   betas,
      })
      for file := range files.All() {
      	if !file.Downloadable {
      		continue
      	}
      	resp, err := client.Beta.Files.Download(ctx, file.ID, anthropic.BetaFileDownloadParams{Betas: betas})
      	if err != nil {
      		panic(err)
      	}
      	out, err := os.Create(file.ID)
      	if err != nil {
      		panic(err)
      	}
      	if _, err := io.Copy(out, resp.Body); err != nil {
      		panic(err)
      	}
      	resp.Body.Close()
      	out.Close()
      	fmt.Printf("Saved %s as %s\n", file.Filename, file.ID)
      }
      if err := files.Err(); err != nil {
      	panic(err)
      }
      ```

      ```java Java
      import com.anthropic.models.beta.AnthropicBeta;
      import com.anthropic.models.beta.files.FileDownloadParams;
      import com.anthropic.models.beta.files.FileListParams;

      void main() throws Exception {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();
          var sessionId = System.getenv("SESSION_ID");
          var betas = List.of(
              AnthropicBeta.of("managed-agents-2026-04-01"),
              AnthropicBeta.of("self-hosted-files-2026-12-09")
          );

          var files = client.beta().files().list(FileListParams.builder()
              .scopeId(sessionId)
              .betas(betas)
              .build());
          for (var file : files.autoPager()) {
              if (file.downloadable().orElse(false)) {
                  var params = FileDownloadParams.builder()
                      .betas(betas)
                      .build();
                  try (var content = client.beta().files().download(file.id(), params)) {
                      Files.copy(content.body(), Path.of(file.id()), StandardCopyOption.REPLACE_EXISTING);
                  }
                  IO.println("Saved " + file.filename() + " as " + file.id());
              }
          }
      }
      ```

      ```php PHP
      $client = new Client();
      $sessionId = (string) getenv('SESSION_ID');
      $betas = ['managed-agents-2026-04-01', 'self-hosted-files-2026-12-09'];

      $files = $client->beta->files->list(scopeID: $sessionId, betas: $betas);
      foreach ($files->pagingEachItem() as $file) {
          if ($file->downloadable) {
              $content = $client->beta->files->download($file->id, betas: $betas);
              file_put_contents($file->id, $content);
              echo "Saved {$file->filename} as {$file->id}\n";
          }
      }
      ```

      ```ruby Ruby
      client = Anthropic::Client.new
      session_id = ENV.fetch("SESSION_ID")
      betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"]

      client.beta.files.list(scope_id: session_id, betas:).auto_paging_each do |file|
        if file.downloadable
          content = client.beta.files.download(file.id, betas:)
          IO.copy_stream(content, file.id)
          puts "Saved #{file.filename} as #{file.id}"
        end
      end
      ```

      ```rust Rust
      use anthropic::types::beta::files::{FileDownloadParams, FileListParams};

      let client = anthropic::Client::from_env()?;
      let session_id = std::env::var("SESSION_ID")?;
      let betas = ["managed-agents-2026-04-01", "self-hosted-files-2026-12-09"];

      let params = FileListParams::new().scope_id(&session_id).betas(betas);
      let mut files = client.beta().files().list(params).auto_pager();
      while let Some(file) = files.try_next().await? {
          if file.downloadable == Some(true) {
              let params = FileDownloadParams::new(&file.id).betas(betas);
              let content = client.beta().files().download(params).await?;
              content.save_to(&file.id).await?;
              println!("Saved {} as {}", file.filename, file.id);
          }
      }
      ```
    </CodeGroup>
  </Step>
</Steps>

如果等待达到了时间限制，您的服务器可能仍在复制输出。在删除会话之前，请确认您已获得所有文件。

## 注意事项

* **如果您在 Docker Compose 上使用存储桶，它需要自己的凭据：** [向服务器传递凭据](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack)，而不是使用主机的云角色。会话中的代码可能会获取该角色并访问所有文件。
* **访问权限取决于角色：** 管理员和服务器 API 密钥可以访问所有文件。具有 `developer` 或 `user` 角色的人员只能访问自己上传的文件以及他们可以读取的会话中的文件。如果您使用[您自己的授权服务](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#authorization-service)，它需要针对 `file:` 操作（例如 `file:get` 和 `file:attach`）的规则。
* **文件保留在其最初的存储中：** 如果您更换存储，请保留之前的存储。您的服务器仍然可以读取它有权访问的之前的存储桶。之前目录中的文件会返回 `500` 错误，直到您改回原来的存储。
* **代理必须允许大型、缓慢的上传：** 对于 `POST /v1/files`，请允许 500 MB 的请求体和 50 分钟的请求。关闭缓冲，并将空闲超时设置为超过 10 分钟。

## 后续步骤

<CardGroup cols={2}>
  <Card title="在自托管服务器上调用 API" icon="code" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api">
    启动会话并向其发送消息。
  </Card>
</CardGroup>
