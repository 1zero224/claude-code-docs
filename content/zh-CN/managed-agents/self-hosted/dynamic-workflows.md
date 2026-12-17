---
title: 自托管 Claude Managed Agents 的动态工作流
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows
description: 了解工作流脚本在您服务器上的运行位置，限制一次运行的花费，结束一次运行，或关闭动态工作流。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

借助[动态工作流](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#dynamic-workflows)，智能体通过编写一个脚本来承担大型任务，该脚本会启动许多智能体并合并它们的结果。您的自托管 Claude Managed Agents 服务器会在后台将该脚本作为一次工作流运行（workflow run）来执行。动态工作流目前处于 beta 阶段。

## 何时调整动态工作流

在以下情况下，请调整动态工作流：

* 需要限制单个任务在模型请求上的花费
* 有需要停止的后台工作
* 不允许智能体编写的代码在沙箱之外运行

动态工作流默认处于开启状态。如果您的组织接受在沙箱之外运行智能体编写的代码，请保持开启。

多智能体类型为 `multiagent_20261001` 的智能体拥有工作流功能，除非其定义将其关闭。它可以在未被要求的情况下启动一次运行。

<Warning>
  在第一次工作流运行之后（即使该运行失败），早于动态工作流的版本将无法在您的数据库上启动。要[回滚](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back#choose-how-to-roll-back)到此类版本，您必须恢复该次运行之前的备份，并丢失之后的更改。要阻止第一次运行，请[关闭动态工作流](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows#turn-off)。
</Warning>

## 工作流如何在您的服务器上运行

为了审阅数百份文档，智能体可能会编写一个脚本，为每份文档启动一个智能体。该脚本及其智能体拥有不同的访问权限：

* **脚本在您服务器的进程内运行：** 它是唯一以这种方式运行的智能体编写的代码。解释器会阻止它访问文件、网络、其他程序、环境变量、凭据以及其他会话。解释器外部没有沙箱。
* **智能体作为同一会话的线程运行：** 脚本定义的智能体拥有该会话智能体的工具、凭据和权限策略。

## 限制一次运行的花费

默认情况下，一次运行可以启动 1,000 个智能体，并且一次运行可持续约一天。要限制成本，请让您的客户端为每个其智能体拥有工作流功能的会话设置[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets)。

当会话达到其预算时，每个正在运行的智能体都会完成其当前的模型请求，因此一次运行的花费可能是较小预算的数倍。

要进一步限制花费，请在[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)中调低以下[动态工作流设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#dynamic-workflows-on-your-server)并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)：

* **减少超支：** 让更少的智能体同时工作。调低适用于每次新运行的 `workflows.max_live_threads_per_run`，以及适用于一个会话中所有运行的 `workflows.max_live_threads`。
* **缩小运行规模：** 调低 `workflows.max_agents_per_run`，即每次新运行可以启动的智能体数量。

## 结束一次运行

您结束的运行无法恢复。首先，列出打开的运行以找到会话 ID 和运行 ID：

<Tabs>
  <Tab title="Kubernetes">
    ```bash
    kubectl -n cma-server exec deployment/cma-server -- /usr/local/bin/cma-server sched -config /etc/cma-server/config.yaml runs
    ```

    如果您的服务器 values 文件设置了 `earlierNames: true`，请在此命令中使用[早期对象名称](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#object-names)。
  </Tab>

  <Tab title="Docker Compose">
    在包含 `docker-compose.yml` 的目录中运行此命令：

    ```bash
    docker compose exec cma-server sh -ec '
      case "$(uname -m)" in x86_64) plat=linux_amd64 ;; aarch64) plat=linux_arm64 ;; esac
      exec "/opt/cma-server/bin/$plat/cma-server" sched -config /etc/cma-server/config.yaml runs'
    ```
  </Tab>
</Tabs>

然后，再次运行该命令，并用以下其中一项替换 `runs`：

* **结束一次运行：** `end-run <session-id> <run-id>`
* **结束某个会话的所有运行：** `end-run <session-id> --all`

该会话的智能体仍可以启动另一次运行。要阻止这种情况，请保存您需要的所有文件，然后[归档该会话](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#archiving-a-session)。

## 关闭动态工作流

在动态工作流关闭期间，您无法使用仍拥有工作流功能的智能体启动会话。要关闭动态工作流并让这些智能体继续工作，请按以下步骤操作：

1. 列出您的智能体，找到多智能体类型为 `multiagent_20261001` 的智能体。让其所有者在[智能体的工作流设置](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#turn-on-dynamic-workflows)中关闭工作流。

2. 如果某个[计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments)或客户端使用了这些智能体之一的早期版本，请让其创建者切换到新版本。

3. 将此设置添加到[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)（而不是 `.env`）中，并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)：

   ```yaml
   workflows:
     enabled: false
   ```

4. 要检查结果，请尝试使用以下多智能体配置创建一个智能体：

   ```json
   { "type": "multiagent_20261001", "workflows": { "type": "enabled" } }
   ```

   您的服务器会返回一个包含 `this server runs no workflows` 的 `400` 错误。

已经打开的运行会继续进行，直到完成或您[结束每次运行](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows#end-a-run)。

## 注意事项

在默认的 `scheduler.max_concurrent_turns` 下，每台服务器在其 128 个其他轮次之外，最多可同时运行 128 个工作流智能体。如果您的运行经常接近这一数量，请为每台服务器分配 4 个 vCPU 和 8 GiB 内存；如果您使用 Files API，则再增加 1 GiB。在 Kubernetes 上，请在服务器 values 文件中的 `server.resources` 下设置 `requests.cpu` 和 `limits.memory`。在 Docker Compose 上，请相应调整主机规格。

## 后续步骤

<CardGroup cols={2}>
  <Card title="工作流运行" icon="play" href="https://platform.claude.com/docs/zh-CN/managed-agents/workflow-runs">
    从您的客户端跟踪一次运行的状态和事件。
  </Card>
</CardGroup>
