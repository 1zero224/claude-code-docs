---
title: 回滚升级
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back
description: 将自托管的 Claude Managed Agents 部署恢复到升级前所运行的版本，可以恢复数据库备份，也可以不恢复。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

## 谁需要回滚

当自托管 Claude Managed Agents 的升级引发了您无法修复的问题时，请执行回滚。您将从新版本回到旧版本，即您之前运行的版本。如果升级本身失败，请先[排查升级问题](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#upgrades)，因为您可能能够完成升级。

如果您使用工作负载授权许可，请在继续之前阅读[许可的回滚规则](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants#if-you-roll-back-an-upgrade)。回滚可能会导致它们丢失凭据，或恢复您已移除的访问权限。

## 选择回滚方式

升级的迁移无法撤销，因此回滚方式取决于旧版本能否在已迁移的数据库上运行。

| 方法 | 适用情况 | 对数据库的影响 |
| ----- | ----- | ----- |
| **重新部署**旧版本 | 旧版本接受已迁移的数据库。 | 您保留所有记录。 |
| **恢复**备份 | 旧版本拒绝已迁移的数据库。 | 您会丢失自备份开始以来写入的所有内容。 |

如果不确定，请尝试重新部署。拒绝数据库的旧版本不会更改数据库，因此您仍然可以进行恢复。

<Warning>
  如果您重新部署 0.16.x 或更早版本，由新版本处理过的会话可能会[在回滚后失败或结束](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#sessions-fail-after-rollback)，并可能丢失其 `/workspace` 文件。
</Warning>

如果您的沙箱运行在 Google Kubernetes Engine（GKE）上，只有在集群仍为 GKE 1.35 时才能回退到 0.16.x 或更早版本。无论您使用哪种方法，这一点都适用。

在发生以下任一事件后，0.18.0 及更早版本会拒绝数据库：

* 某个智能体已启动过[动态工作流](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows)运行，即使运行失败也算。为防止首次运行，请立即[将 `workflows.enabled` 设置为 `false`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows#turn-off)。
* 您的所有服务器曾同时具有 `skills.store` 设置，即使您后来将其移除。

0.17.0 及更早版本可能会拒绝 `self-hosted-2026-12-01` beta。如果您回退到这些版本之一，请在客户端停止期间从客户端中移除该 beta。

请查看新归档中的 `CHANGELOG.md`，了解从每个版本回退所需的额外工作。将这些工作加入接下来的两个步骤中，这两个步骤是两种方法共用的。

## 准备旧版本的文件

如果您在升级后添加了设置，请在[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)中查找每项设置的回滚步骤。其中一些（例如出口网关的 TLS）必须在新版本仍在运行时撤销。请记录您撤销的内容。

旧服务器无法使用较新版本的设置启动，因此请回到升级前它所使用的文件：

<Tabs>
  <Tab title="Kubernetes">
    1. 保存新版本 values 文件的副本，因为重复升级会覆盖它们。
    2. 将旧的服务器 values 文件和每个旧的沙箱 values 文件放到旧版本归档的顶层目录中。
  </Tab>

  <Tab title="Docker Compose">
    1. 保存新 Compose 目录中 `.env` 和 `compose.config.yaml` 的副本。重复升级会覆盖它们，而且它们可能包含某个密钥的唯一副本。
    2. 打开旧 Compose 目录（升级前堆栈运行所在的目录）中的这两个文件。
  </Tab>
</Tabs>

旧文件可能会恢复您之后收回的访问权限，因此请在其中重复以下更改：

* **登录颁发者：**&#x5C06; `auth.issuers` 替换为其当前值。否则，某个人可能能够冒充另一个人。
* **已移除的访问权限：**&#x79FB;除新文件不允许的任何访问权限，例如某个组的角色或某个允许的主机。
* **已替换的凭据：**&#x66F4;新您在升级期间或之后替换的每个凭据。
* **出口网关：**&#x5982;果您在升级后启用了它，也请在此处启用。否则，沙箱会恢复其之前的网络访问权限。

超出旧版本限制的会话会在其下一个轮次永久结束，因此还请沿用以下限制：

* **服务器内存：**&#x6CBF;用您的服务器当前的任何内存限制。在 `server.resources.limits.memory`（Kubernetes）中或在旧 `docker-compose.yml` 中的服务器服务上（Docker Compose）进行设置。
* **会话大小：**&#x5982;果您提高过 `limits.max_event_read_bytes` 或 `limits.max_model_request_bytes`，请复制该值。对于 0.16.x 或更早版本请跳过此项，因为这些版本在设置了其中任一项时都无法启动。

0.18.0 及更早版本还可能需要在这些文件之外进行更改：

* **访问限制：**&#x8FD9;些版本会忽略环境自身的主机列表以及对角色权限的任何更改。请在您的防火墙或身份提供商中强制执行这些限制。
* **您自己的授权服务：**&#x8FD9;些版本只会询问整个资源（例如记忆存储），而从不询问其中的部分。如果您的规则仅拒绝某个部分，请在回滚之前拒绝整个资源。
* **PgBouncer：**&#x5728;事务模式下，它们可能会在 PgBouncer 1.26 或更高版本后面停滞，因此请[退出事务模式](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#pgbouncer)。

## 关闭空闲清理

空闲清理会在会话空闲达到设定时间后删除该会话的 `/workspace` 文件。在 0.17.x 或更早版本上以及任何恢复之后，它可能会删除您仍需要的文件。

每次回滚都要关闭它，因为重新部署最终可能需要恢复。请更改两个版本的文件，使无论启动哪个版本它都保持关闭。

<Tabs>
  <Tab title="Kubernetes">
    记下新沙箱 values 文件中的任何 `dispatcher.retentionDays` 值。然后，在每个设置了该值的新旧文件中将其改为 `0`。
  </Tab>

  <Tab title="Docker Compose">
    记下新 `.env` 中的任何 `CMA_SANDBOX_WORKSPACE_KEEP` 值。然后，在两个 `.env` 文件中都设置 `CMA_SANDBOX_WORKSPACE_KEEP=0`，这在没有空闲清理的版本上也是安全的。如果缺少该行，请添加它，因为默认限制为 7 天。
  </Tab>
</Tabs>

**如果您要进行恢复，请继续阅读[恢复数据库备份](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup)。**&#x5982;果您要重新部署，请继续下一步。

## 停止使用旧版本缺少的功能

如果您在 0.20.0 上使用过以下任何功能，请在该版本仍在运行时进行以下更改：

* **顾问：**&#x4ECE;每个具有[会话顾问](https://platform.claude.com/docs/zh-CN/managed-agents/multiagent-orchestration#give-the-session-an-advisor)的智能体中移除它。旧版本无法为这些智能体启动会话。
* **较长的 Claude Haiku 4.5 会话：**&#x5728;回退到 0.16.x 或更早版本之前，请先完成您需要这些会话执行的所有任务。在这些版本上，历史记录超过 200,000 个令牌的会话会在其下一个轮次永久结束。
* **`multiagent_20261001` 类型：**&#x5C06;智能体的 `multiagent` 类型更改为 `coordinator`，否则旧版本会拒绝其会话或丢弃其子智能体。如果智能体没有子智能体，请改为移除 `multiagent`。
* **异步工具：**&#x8BA9;每个使用异步工具的会话完成，然后将其归档。其轮次在旧版本上可能会失败。
* **Files API：**&#x505C;止为智能体分配工作，让会话完成，并[下载您需要的输出](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#download-outputs)，因为旧版本无法提供它们。然后，让客户端停止发送 `self-hosted-files-2026-12-09` beta，旧版本可能会拒绝它。

您可以保持[计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments)不变，但在您再次升级之前它们不会运行。

## 重新部署旧版本

请为停机做好计划。停止您的客户端，并尽可能让正在运行的会话完成。然后，停止您自己启动的所有 worker。

如果旧版本是 0.16.x 或更早版本，请立即[复制您需要的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)，因为它启动时会话可能会丢失这些文件。您[只能在 Docker Compose 上恢复这些文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back#files-missing)。

<Tabs>
  <Tab title="Kubernetes">
    首先，将旧服务器 values 文件中的 `server.resources.limits.memory` 设置为您当前运行的限制，除非您更改过，否则为 `6Gi`。在旧 chart 的 4 GiB 限制下，任一线程大于 512 MiB 的会话会永久结束。

    如果您的部署由 Argo CD 等工具管理，请关闭其自动同步，否则它可能会撤销您的更改，并重新启动您停止的内容。请保持关闭状态，直到所有内容重新运行，并且该工具的源与您部署的内容一致。

    将 `$server` 设置为您服务器的 Deployment 的名称：

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    如果输出为空，请检查 `kubectl` 是否指向正确的集群。

    然后，用旧版本替换新版本：

    1. 停止管理沙箱的 dispatcher，并结束沙箱 pod。对于每个环境，在 `-n` 之后使用其命名空间运行以下命令：

       ```bash
       kubectl -n cma scale deployment cma-dispatcher --replicas=0
       kubectl -n cma wait --for=delete pod -l anthropic.com/role=dispatcher \
         --field-selector=status.phase=Running --timeout=2m
       kubectl -n cma delete pod -l anthropic.com/role=sandbox
       ```

    2. 停止您的服务器：

       ```bash
       kubectl -n cma-server scale deployment/$server --replicas=0
       kubectl -n cma-server wait --for=delete pod -l anthropic.com/role=server --timeout=90s
       ```

    3. 在第二个终端中，从旧归档的顶层目录部署服务器 chart。

       如果您使用 autoscaling（自动扩缩），常规的 `helm upgrade` 不会启动已停止的服务器。要启动它们，请按照[自动扩缩的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#autoscaling)中的两个步骤操作。

       ```bash
       helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
       ```

    4. 在 Helm 等待期间，在第一个终端中读取迁移日志。失败的迁移日志会消失，因此如果您错过了，请重复步骤 3。

       ```bash
       kubectl -n cma-server logs job/$server-migrate
       ```

       正确的日志会在 `binary:` 之后显示旧版本的版本号。如果您看到的是新版本的版本号，请再次运行该命令。

       如果日志包含 `cannot downgrade`，请等待 Helm 失败。然后，跳过本页其余部分，并[恢复数据库备份](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup)。

    5. Helm 成功后，在第二个终端中部署沙箱 chart。对每个环境使用其自己的 Helm 发布名称、命名空间和沙箱 values 文件运行此命令：

       ```bash
       helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
       ```
  </Tab>

  <Tab title="Docker Compose">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    然后，用旧堆栈替换新堆栈：

    1. 运行 `unset CMA_SANDBOX_WORKSPACE_KEEP`，因为终端中的值会覆盖 `.env` 中的 `0`。

    2. 让空闲沙箱保存其记忆存储文件。等待比新 `.env` 中的 `CMA_SANDBOX_MAX_IDLE` 多 1 分钟的时间。默认情况下，等待时间为 2 分钟。

    3. 在新 Compose 目录中，先停止沙箱，然后停止堆栈的其余部分：

       ```bash
       docker compose stop sandbox
       docker compose down
       ```

    4. 在旧 Compose 目录中，启动堆栈。该命令会一直等待，直到服务器就绪。

       ```bash
       docker compose up --build -d
       ```

       如果失败，请运行 `docker compose logs`。如果日志包含 `cannot downgrade`，请在此停止并[恢复数据库备份](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup)。
  </Tab>
</Tabs>

## 检查结果

重新启动任何端口转发以及您停止的所有 worker。然后，[启动会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#start-a-session)并让智能体运行一条命令。如果命令成功运行，请重新启动您的客户端。如果此检查或之前的某个步骤失败，请[排查您的部署问题](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting)。

## 稍后重新开启空闲清理

在空闲清理关闭期间，空闲会话会保留其文件，因此请留意您的磁盘空间。只要以下任一情况成立，就保持关闭：

* **您运行的是 0.17.x 或更早版本：**&#x7B49;到您再次升级。
* **您最近恢复了备份：**&#x7B49;到自恢复以来已超过您通常的空闲限制（例如 7 天）。

<Warning>
  清理关闭期间的天数会计入空闲时间。在应用限制后的几分钟内，您可能会丢失每个超过该限制的会话的 `/workspace` 文件。
</Warning>

当两种情况都不成立时，请[复制您想要保留的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)。然后，恢复您的限制：

<Tabs>
  <Tab title="Kubernetes">
    在正在运行的版本的沙箱 values 文件中，将 `dispatcher.retentionDays` 设置为您记下的值。要应用这些值，请从该版本的归档中为每个环境运行沙箱 chart 的 `helm upgrade`。
  </Tab>

  <Tab title="Docker Compose">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    然后，更改限制并应用它：

    1. 在正在运行的版本的 `.env` 中，将 `CMA_SANDBOX_WORKSPACE_KEEP` 设置为您记下的值。如果该行是您添加的，请改为删除它。
    2. 等到没有会话在运行，因为下一条命令会停止正在运行的沙箱。
    3. 在该版本的 Compose 目录中，运行 `docker compose up --build -d`。
  </Tab>
</Tabs>

## 在 Docker Compose 上恢复文件

0.16.x 及更早版本不会挂载会话卷。之前的文件会从 `/workspace` 中消失，而新文件只会保留到沙箱停止为止。这些卷仍在磁盘上，因此您可以[复制这些文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)。

<Warning>
  在再次升级之前，请复制已归档、已删除或在恢复中丢失的会话的卷。即使空闲清理已关闭，升级也会删除这些卷。
</Warning>

对于其他会话，再次升级会将文件恢复到 `/workspace` 中，与回滚之前一样。

## 后续步骤

<CardGroup cols={2}>
  <Card title="恢复数据库备份" icon="stack" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup">
    当旧版本拒绝您的数据库时，完成回滚。
  </Card>

  <Card title="升级自托管 Claude Managed Agents" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade">
    修复问题后再次升级。
  </Card>
</CardGroup>
