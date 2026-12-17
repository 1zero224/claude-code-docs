---
title: 在您的服务器上停止沙箱
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox
description: 了解当暂停无法停止沙箱时，如何在自托管的 Claude Managed Agents 服务器上手动停止沙箱。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

被入侵的代码可以冻结其 worker 并继续运行，同时保有沙箱的网络访问权限。如果您怀疑某个沙箱已被入侵，或者其会话在一分钟后仍处于 `pausing` 状态，请自行停止该沙箱。

## 开始之前

您需要一个管理员凭据和一个终端，其设置方式与[暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#before-you-begin)相同。

## 停止沙箱

首先，[暂停会话自身的智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#pause-the-agent)，该智能体可能是协调者。否则，新的沙箱可能会重复该工具调用。如果会话已结束，停止其沙箱可能会删除其文件，因此请先决定是否要[复制会话的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#files-in-workspace)。在您复制期间，其代码仍在运行。这些步骤会丢失 worker 尚未上传的记忆编辑。

<Steps>
  <Step title="停止沙箱">
    在命令中使用您的会话 ID 停止沙箱。如果没有匹配项，请检查 ID 以及 Docker 主机或命名空间。在 Kubernetes 上，还要针对该会话[停止处于 `Terminating` 状态的 Pod](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-terminating-pod)。

    <Tabs>
      <Tab title="Docker Compose">
        ```bash
        docker kill $(docker ps -q \
          --filter label=cma-server.session=sesn_local_011CZkZAtmR3yMPDzynEDxu7)
        ```
      </Tab>

      <Tab title="GKE">
        仅删除 Pod，因为 `/workspace` 卷会随 `sandbox` 对象一起消失。当 Pod 名称与沙箱名称不同时，第二条命令会找到 Pod 的名称：

        ```bash
        SANDBOX=$(kubectl -n cma get sandboxes \
          -l anthropic.com/session-id=sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
          -o jsonpath='{.items[*].metadata.name}')
        POD=$(kubectl -n cma get sandbox "${SANDBOX:?}" \
          -o jsonpath='{.metadata.annotations.agents\.x-k8s\.io/pod-name}')
        kubectl -n cma delete pod "${POD:-${SANDBOX:?}}" --grace-period=1
        ```
      </Tab>

      <Tab title="其他 Kubernetes">
        仅删除 Pod，因为 `/workspace` 卷会随 `sandboxclaim` 和 `sandbox` 对象一起消失。当 Pod 名称与沙箱名称不同时，第二条命令会找到 Pod 的名称：

        ```bash
        SANDBOX=$(kubectl -n cma get sandboxclaims \
          -l anthropic.com/session-id=sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
          -o jsonpath='{.items[*].status.sandbox.name}')
        POD=$(kubectl -n cma get sandbox "${SANDBOX:?}" \
          -o jsonpath='{.metadata.annotations.agents\.x-k8s\.io/pod-name}')
        kubectl -n cma delete pod "${POD:-${SANDBOX:?}}" --grace-period=1
        ```
      </Tab>

      <Tab title="您的 worker">
        停止运行该会话工具的容器或虚拟机。
      </Tab>
    </Tabs>

    在 Kubernetes 上，可能会启动一个替代 Pod。`kubectl` 在 Pod 停止之前就会打印 `deleted`，因此旧 Pod 可能一直运行到命令返回为止。不要添加 `--force`，它只会隐藏 Pod 而不会停止它。如果命令在打印 `deleted` 后挂起，请按 Ctrl+C，删除操作仍然有效。然后，从[停止处于 `Terminating` 状态的 Pod](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-terminating-pod) 的第 3 步开始，以 `${POD:-$SANDBOX}` 作为 Pod 名称。
  </Step>

  <Step title="强制停止工作项">
    以管理员身份强制停止会话的工作项，即它在环境队列中的条目。这会使 worker 针对该会话的令牌失效。已删除的会话会收到 `404` 错误。使用会话及其环境的 ID，并检查工作项是否为 `stopped`：

    <CodeGroup>
      <CodeGroupItem>
        如果使用令牌，请按照[暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#pause-the-agent)中的说明更改标头：

        ```bash cURL
        curl "$ANTHROPIC_BASE_URL/v1/environments/env_local_01595EKxaaTTGwwY3kyXdtbs/work/sesn_local_011CZkZAtmR3yMPDzynEDxu7/stop" \
          -sS \
          --fail-with-body \
          -H "x-api-key: $ANTHROPIC_API_KEY" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: managed-agents-2026-04-01" \
          -H "content-type: application/json" \
          -d '{"force": true}'
        ```
      </CodeGroupItem>

      ```bash CLI
      ant beta:environments:work stop \
        --environment-id env_local_01595EKxaaTTGwwY3kyXdtbs \
        --work-id sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
        --force
      ```

      ```python Python
      client = Anthropic()

      work = client.beta.environments.work.stop(
          "sesn_local_011CZkZAtmR3yMPDzynEDxu7",
          environment_id="env_local_01595EKxaaTTGwwY3kyXdtbs",
          force=True,
      )
      print(work.state)
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const work = await client.beta.environments.work.stop("sesn_local_011CZkZAtmR3yMPDzynEDxu7", {
        environment_id: "env_local_01595EKxaaTTGwwY3kyXdtbs",
        force: true
      });
      console.log(work.state);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var work = await client.Beta.Environments.Work.Stop(
          "sesn_local_011CZkZAtmR3yMPDzynEDxu7",
          new() { EnvironmentID = "env_local_01595EKxaaTTGwwY3kyXdtbs", Force = true }
      );
      Console.WriteLine(work.State);
      ```

      ```go Go
      client := anthropic.NewClient()

      work, err := client.Beta.Environments.Work.Stop(
      	context.Background(),
      	"sesn_local_011CZkZAtmR3yMPDzynEDxu7",
      	anthropic.BetaEnvironmentWorkStopParams{
      		EnvironmentID: "env_local_01595EKxaaTTGwwY3kyXdtbs",
      		BetaSelfHostedWorkStopRequest: anthropic.BetaSelfHostedWorkStopRequestParam{
      			Force: anthropic.Bool(true),
      		},
      	},
      )
      if err != nil {
      	panic(err)
      }
      fmt.Println(work.State)
      ```

      ```java Java
      import com.anthropic.models.beta.environments.work.BetaSelfHostedWorkStopRequest;
      import com.anthropic.models.beta.environments.work.WorkStopParams;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();

          var work = client.beta().environments().work().stop(
              WorkStopParams.builder()
                  .environmentId("env_local_01595EKxaaTTGwwY3kyXdtbs")
                  .workId("sesn_local_011CZkZAtmR3yMPDzynEDxu7")
                  .betaSelfHostedWorkStopRequest(
                      BetaSelfHostedWorkStopRequest.builder().force(true).build()
                  )
                  .build()
          );
          IO.println(work.state());
      }
      ```

      ```php PHP
      $client = new Client();

      $work = $client->beta->environments->work->stop(
          'sesn_local_011CZkZAtmR3yMPDzynEDxu7',
          environmentID: 'env_local_01595EKxaaTTGwwY3kyXdtbs',
          force: true,
      );
      echo $work->state . "\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      work = client.beta.environments.work.stop(
        "sesn_local_011CZkZAtmR3yMPDzynEDxu7",
        environment_id: "env_local_01595EKxaaTTGwwY3kyXdtbs",
        force: true
      )
      puts work.state
      ```

      ```rust Rust
      let client = anthropic::Client::from_env()?;

      let params = WorkStopParams::builder()
          .environment_id("env_local_01595EKxaaTTGwwY3kyXdtbs")
          .work_id("sesn_local_011CZkZAtmR3yMPDzynEDxu7")
          .force(true)
          .build();
      let work = client.beta().environments().work().stop(params).await?;
      println!("{}", work.state);
      ```
    </CodeGroup>
  </Step>

  <Step title="撤销并替换凭据">
    撤销并替换沙箱可能读取到的每个凭据，例如轮询工作的 worker 的环境密钥。持有服务器 API 密钥的代码可以取消暂停智能体。重启会清空没有数据库的服务器。但是，由泄露的密钥或 worker 令牌打开的事件流可能会一直保持打开状态，直到您重启服务器。由单点登录令牌打开的流会在该令牌过期一分钟后结束。
  </Step>
</Steps>

## 停止处于 `Terminating` 状态的 Pod

会话结束几分钟后，dispatcher（在 Kubernetes 上负责启动沙箱的组件）会删除该会话的沙箱，因此[停止沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox)的第 1 步找不到任何内容。当 Pod 显示为 `Terminating` 时，其代码在 `Ready` 节点上最多可继续运行 6 分钟。再次删除并不总能让它更早结束，而 `--force` 只会隐藏它。

`/workspace` 可能随 Pod 一起消失，因此请先决定是否[复制会话的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#files-in-workspace)。

<Steps>
  <Step title="列出 Pod">
    列出沙箱 Pod 及其节点：

    ```bash
    kubectl -n cma get pods -l anthropic.com/role=sandbox -o wide
    ```
  </Step>

  <Step title="找到每个 Pod 的会话">
    在命令中使用 Pod 名称，打印每个处于 `Terminating` 状态的 Pod 的会话 ID。如果没有输出，请在 `fetch` 后添加 `--previous`。将仍然没有显示 ID 的 Pod 视为您会话的 Pod：

    ```bash
    kubectl -n cma logs cma-sandbox-x7k2p -c fetch \
      | grep "assigned session"
    ```
  </Step>

  <Step title="结束进程">
    结束您会话的每个 Pod 中的进程。如果在其他会话的 Pod 中运行，此命令会结束该会话的工作：

    ```bash
    kubectl -n cma exec cma-sandbox-x7k2p -c worker -- \
      /bin/sh -c 'kill -KILL -1'
    ```
  </Step>

  <Step title="检查 Pod">
    重复第 1 步，检查该 Pod 是否不再显示 `Terminating`。新的 Pod 可能具有相同的名称。
  </Step>

  <Step title="强制停止工作项">
    按照[停止沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox)的第 2 步强制停止工作项。
  </Step>

  <Step title="决定是否关闭节点电源">
    如果 Pod 仍显示 `Terminating`，其代码仍可能运行；如果其节点不是 `Ready`，则没有时间限制。关闭节点所在机器的电源可以停止它，但也会结束该节点上的其他 Pod。它们的命令可能会再次运行，并且该节点上的所有会话都会等待，直到节点被修复或删除。如果您无法等待，请关闭机器电源，并且只在此之后再删除节点。
  </Step>

  <Step title="撤销并替换凭据">
    按照[停止沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox)的第 3 步撤销并替换凭据。
  </Step>
</Steps>

完成第 7 步后，跳过[停止沙箱](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox)的第 2 步和第 3 步。
