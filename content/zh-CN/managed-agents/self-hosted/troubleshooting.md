---
title: 自托管 Claude Managed Agents 故障排除
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting
description: 修复自托管 Claude Managed Agents 中失败的升级和回滚、停滞的会话以及缺失的工具。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

除非您正处于升级或回滚过程中，否则请首先确保您[运行的是自托管 Claude Managed Agents 的最新版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade)。如果您仍在进行设置，请从[快速入门故障排除](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/quickstart#troubleshooting)或[登录失败的修复方法](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#if-sign-in-fails)开始。

## 查看日志

迁移日志涵盖在服务器启动之前运行的数据库架构变更。服务器日志涵盖之后发生的事情。

<Tabs>
  <Tab title="Kubernetes">
    将 `$server` 设置为您服务器的 Deployment 的名称：

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    如果输出为空，请检查 `kubectl` 是否指向正确的集群。

    在同一终端中，打印迁移日志以及每个服务器日志的末尾部分：

    ```bash
    kubectl -n cma-server logs job/$server-migrate
    kubectl -n cma-server logs -l anthropic.com/role=server --prefix --tail=20
    ```

    要搜索完整的服务器日志，请改用 `--tail=-1`。

    在升级或回滚期间，请在 `helm upgrade` 仍在等待时查看迁移日志。当迁移的 Job 停止重试时，该日志可能会消失。
  </Tab>

  <Tab title="Docker Compose">
    在 `docker-compose.yml` 所在的 Compose 目录中，打印这两份日志：

    ```bash
    docker compose logs migrate cma-server
    ```
  </Tab>
</Tabs>

## 升级

当升级失败时，请[查看日志](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#read-the-logs)，修复原因，然后再次[启动新发布版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#start-the-new-release)。迁移可以安全地重复执行。如果在 Kubernetes 上其日志已消失，请重新运行 `helm upgrade`，并在 Helm 等待时查看日志。

### `helm upgrade` 挂起或超时

在再次运行 `helm upgrade` 之前，请先检查迁移情况。在 Helm 超时后，其 Job 仍会继续运行，而再次尝试会重新开始任何未完成的索引构建。

[查看日志](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#read-the-logs)，然后在同一终端中使用 `kubectl -n cma-server get job $server-migrate` 检查 Job 的状态。如果日志未显示任何问题，则大型数据库可能只是需要更多时间。请等待 Job 完成，然后再次运行 `helm upgrade`。

如果迁移日志重复出现 `a migration still waits for {lock}` 或 `the database ended a migration's wait for {lock}`，则说明有另一个事务正在阻塞迁移。如果可以，请让该事务完成，因为结束它会丢弃其未提交的工作。

要结束它，请使用日志行中的 `pid` 运行 `SELECT pg_terminate_backend(<pid>);`。如果该日志行中没有 `pid`，请在 `pg_stat_activity` 中等待中的迁移所在的行上，通过 `pg_blocking_pids(pid)` 获取它。在 Job 完成或失败后，再次运行 `helm upgrade`。

### 日志显示 `servers of another release are still running`

从[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)开始重复升级，并确保每个服务器都已停止。如果某个服务器未正常关闭，请等待 20 秒，因为在此之前它仍被视为正在运行。被拒绝的迁移未对您的数据库做任何更改。

### 日志显示 `has invalid keys`

删除消息中指出的设置，然后再次运行相同的命令。诸如 `'server' has invalid keys: {setting}` 之类的消息表示您正在启动的版本中没有该设置。在 Kubernetes 上，设置位于服务器 values 文件中的 `server.config` 下。

### Helm 报告 `.spec.replicas` 冲突

如果 `.spec.replicas` 是唯一冲突的字段，请使用 `--force-conflicts` 再次运行相同的命令。该冲突表示最后更改副本数量的是 Helm 以外的某个组件。

### `tar` 或 `keep-names.sh` 报告错误

在 Docker Compose 上[准备新发布版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#before-you-upgrade)的命令每次都会覆盖新的 `.env` 和 `compose.config.yaml`。请另行保存您对这些文件所做的任何编辑，然后在同一终端中重试。需要重新运行的内容取决于哪个命令失败：

* **`tar`：** 修复原因并重新运行所有命令。
* **`keep-names.sh` 或 `cp`：** 按照错误提示操作，并且仅在其要求时才将数据库或卷名称添加到旧的 `.env` 中。然后，在旧的 Compose 目录中仅重新运行这两个命令。再次解压发布归档会清除对新 `docker-compose.yml` 所做的任何修复。

### Compose 提示缺少 `CMA_PG_USER`

再次运行 `keep-names.sh`，将您的数据库和卷名称记录到 `.env` 中。如果没有这些名称，Compose 将停止并提示 `required variable CMA_PG_USER is missing a value`。

<Warning>
  在升级期间，除非[脚本的错误](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#prepare-fails)要求，否则请勿手动添加 `CMA_PG_USER` 或其他名称。如果只设置了该变量，或者卷名称有误，堆栈将以空数据库启动。
</Warning>

要记录这些名称，请使用按照[准备新发布版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#before-you-upgrade)中所述设置好的终端：

1. 进入旧的 Compose 目录并运行 `docker compose up -d`，因为该脚本会读取旧容器。

2. 运行脚本并用结果覆盖新的 `.env`。将 `<new-directory>` 替换为新 Compose 目录的完整路径：

   ```bash
   sh "<new-directory>/keep-names.sh" && cp .env "<new-directory>/"
   ```

3. 如果第一次运行时脚本失败或未运行，还需运行 `cp compose.config.yaml "<new-directory>/"`。如果没有您的设置文件，服务器将使用默认设置启动，且不会发出任何警告。

4. 在您覆盖的每个文件中，重新进行针对新版本的编辑。

5. 在旧的 Compose 目录中，继续执行[启动新发布版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#start-the-new-release)，该步骤会首先停止旧堆栈。

## 回滚和恢复

### 日志显示 `sealed under a different encryption key`

为旧服务器提供您在加密密钥轮换中使用的密钥，然后再次启动它。在 `cma-server-keys` Secret（Kubernetes）或旧的 `.env`（Docker Compose）中设置以下变量：

* **`CMA_STORE__CREDENTIALS_ENCRYPTION_KEY`：** 使用您最新的加密密钥。
* **`CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING`：** 对于重新部署，如果新版本有该值，请使用新版本的值。对于恢复，请使用您进行备份时服务器所使用的加密密钥。

### Compose 日志显示 `no encryption key is configured`

为旧版本提供您在升级期间添加的加密密钥。配置了密钥的服务器无法使用未加密的 secret，因此以下步骤还会加密所有剩余的 secret：

1. 将新 `.env` 中的 `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY` 行复制到旧 `.env` 中。

2. 在旧的 Compose 目录中，运行 `docker compose down`。

3. 在新的 Compose 目录中，启动服务器并加密 secret：

   ```bash
   docker compose up --build -d cma-server
   docker compose exec cma-server sh -ec '
     case "$(uname -m)" in x86_64) plat=linux_amd64 ;; aarch64) plat=linux_arm64 ;; esac
     exec "/opt/cma-server/bin/$plat/cma-server" reseal -config /etc/cma-server/config.yaml'
   ```

4. [重新部署旧版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back#deploy-the-old-release-again)。

### 服务器已就绪但 `helm upgrade` 失败

检查您是否需要替换某个环境密钥。服务器启动后，一个 Job 会将每个环境的密钥与数据库进行核对。在备份之后创建的密钥不在恢复的数据库中，因此该 Job 会失败。

要确认原因并替换密钥，请按照以下步骤操作：

1. 在第二个终端中，按照[查看日志](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#read-the-logs)中的方式设置 `$server`。
2. 再次运行服务器的 `helm upgrade`。在其等待期间，在第二个终端中运行 `kubectl -n cma-server logs job/$server-environment-<environment-name>`。名称取自服务器 values 文件中的 `environments`。
3. 如果日志显示 `Secret {namespace}/{name} records key {key}`，请使用 `kubectl -n <namespace> delete secret <name>` 删除该 Secret。如果日志显示其他错误，请保留该 Secret 并改为修复该错误。
4. 再运行一次服务器的 `helm upgrade`。它会使用新的环境密钥重新创建被删除的 Secret。

### 回滚到 0.16.x 或更早版本后现有会话失败

请启动一个新会话，因为这些版本并不总是能够继续由新版本服务过的会话。能否找回之前的会话取决于其错误：

* **每一轮都出现 `model_request_failed_error`：** 该会话可以在您下次升级后继续。在 Claude API 上，错误显示为 `The block is bound to a different conversation`；在其他提供商上，显示为 `the model request failed with status 400`。
* **`unknown_error`：** 该会话已结束，无法继续。

## 会话和工具

### 会话在工具调用处停滞

检查是否有 worker（即运行 `bash` 等工具的进程）正在轮询该会话的环境。如果没有 worker，Claude 仍会回复，但会话会在第一个需要 worker 的调用处等待，且不报任何错误。当有 worker 执行该调用时，会话将继续。

当会话的[记忆存储无法挂载](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-operations#memory-stores-fail-to-mount)时，会话也会停滞。

### 某一轮以 `tool_use_limit_reached_error` 结束

发送一条 `user.message` 以继续。如果您的客户端会自动执行此操作，请设置[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets)，否则会话的花费可能不受限制。

该错误有两个原因：

* **连续太多回复调用了工具：** 主线程连续产生了 500 个此类回复，其间没有来自 worker 或客户端的任何应答，例如当智能体只调用 MCP 工具时。您无法更改此限制。
* **回复在工具调用期间达到了长度上限：** 错误消息以 `This turn stopped because 5 model responses` 开头。请将工作拆分成更小的部分来请求。

### `bash` 调用在没有提示的情况下被拒绝

让智能体将命令中的任何不可见字符或控制字符写成转义序列。其中一些字符可能会隐藏文本，因此在 `always_ask` 权限策略下，您的服务器都会拒绝该调用。Windows 换行符和粘贴进来的不间断空格是常见原因。

### 智能体的 MCP 工具缺失

重新连接 MCP 服务器，因为如果会话无法访问某个 MCP 服务器，它会在没有该服务器工具的情况下继续运行：

1. 修正[连接或身份验证失败](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#handle-connection-and-authentication-failures)。对于您网络内的 MCP 服务器，请检查您的服务器是否被允许[访问私有地址](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers#private-addresses)。
2. 向会话发送一条消息。您的服务器会在每一轮中重试大多数失败的连接。
3. 如果工具仍然缺失，请启动一个新会话，因为对于某些失败，您的服务器永远不会重试。在出现 `401` 错误后，请为新会话提供一个包含该 MCP 服务器凭据的 vault。

### 沙箱中缺少某个代码仓库

在会话中查找 `session.error` 事件，并修复其指出的原因。克隆失败会产生该事件。

如果没有错误，并且您[构建了自己的沙箱镜像](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#build-your-own-sandbox-image)，请检查它是否在 worker 之前运行 `cma-with-repositories`。该脚本会克隆会话的代码仓库。

### 使用 Web 工具的智能体被拒绝

修改智能体以符合您服务器的 `web_tools` 设置，或者修改这些设置。在二者一致之前，保存该智能体或使用它启动会话都会返回 `400` 错误。消息末尾会显示原因：

* **Web 工具已关闭：** 消息以诸如 `web_search is turned off` 之类的短语结尾。您可以[开启 Web 工具](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools#turn-on-web-tools)，或者在智能体中该工具的条目里设置 `"enabled": false`。
* **智能体超出了您的限制：** 消息会指出一个不被允许的域名或最大内容大小。请更新智能体，使其保持在您[对智能体可读取内容的限制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools#limit-web-tools)之内。

### `web_fetch` 拒绝某个 URL

如果该工具的错误为 `url_not_in_prior_context`，请让您的客户端在用户消息中发送该 URL。该工具仅获取[来自特定来源的 URL](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools#considerations)。

如果获取仍然失败，请检查页面是否重定向到另一个站点。如果是，请改为发送最终的 URL。

### 计划部署停止启动会话

[检查计划部署的运行记录](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments#check-runs)中是否有错误。修复方法取决于计划部署的状态：

* **已暂停：** 让其创建者修复错误并取消暂停。当计划部署所使用的某项资源（例如环境或 vault）被归档或缺失时，您的服务器会暂停该计划部署。被屏蔽的 MCP 服务器主机也会产生相同的效果。
* **已归档：** 使用一个处于活动状态的智能体创建另一个计划部署。如果计划部署的智能体被归档，您的服务器会归档该计划部署。
* **活动：** 修复运行记录报告的错误。调度会继续，但在您修复之前，每次运行都会失败。

如果没有错误，请检查以下原因：

* **您的服务器曾繁忙或宕机：** 这会导致[延迟和跳过的运行](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments#late-and-skipped-runs)。
* **您使用了自己的授权服务：** 在这样的服务器上，调度不会运行。

### 已删除会话的最后记忆更改丢失

您无法恢复沙箱尚未保存的更改。为了给它留出保存的时间，每当您删除使用记忆存储的会话时，请按照以下步骤操作：

1. [将您的客户端指向您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)。在 cURL 示例中，请将 `https://api.anthropic.com` 替换为 `$ANTHROPIC_BASE_URL`，否则您会将凭据发送给 Anthropic。
2. 等待会话不再处于 `running` 状态，否则您的服务器可能会拒绝归档它。
3. [复制您需要的任何 `/workspace` 文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)，因为归档会删除该卷。
4. [归档会话](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#archiving-a-session)。
5. 等待 2 分钟，然后[删除会话](https://platform.claude.com/docs/zh-CN/managed-agents/session-operations#deleting-a-session)。

### Docker Compose 上磁盘空间不足

如果磁盘已满，请[从磁盘已满的状态中恢复](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#full-disk)。否则，请按照以下步骤删除会话卷，这会永久删除其中的文件。请勿改为清理（prune）卷，因为这可能会[删除仍在使用的会话的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/sandbox-files#disk-space)。

1. 从您不再使用的会话或已超过[空闲限制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/sandbox-files#how-long-files-last)的会话中[复制您需要的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)。

2. 在您的 API 客户端中，归档您不再使用的会话。

3. 如果您的堆栈使用了自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

4. 在包含 `docker-compose.yml` 的目录中，删除已归档或已超过空闲限制的会话的卷：

   ```bash
   docker compose exec sandbox cma-clean-workspaces now
   ```

### Docker Compose 上请求返回 `529` 错误

如果失败的请求会写入数据，请立即检查 Docker 的磁盘是否已满，例如在 Linux 上使用 `df -h`。会话卷与数据库共享该磁盘。如果磁盘仍有空间，请重试请求，因为您的服务器可能正处于高负载状态。

在磁盘已满时，PostgreSQL 可能会在几分钟内停止，之后读取也会失败。要释放空间并重新启动它，请按照以下步骤操作：

<Steps>
  <Step title="选择要删除的卷">
    从 `docker system df -v` 中，选择一个您不再需要的会话的卷。其名称为 `<project>-ws-<session-id>`。
  </Step>

  <Step title="停止容器">
    使用 `docker ps --filter label=cma-server.session=<session-id>` 找到该会话的容器，并使用 `docker stop` 停止它，这也会将其删除。对任何正在占满磁盘的会话执行相同操作。
  </Step>

  <Step title="复制其文件（可选）">
    在磁盘已满时，通过容器复制会失败。在 Linux 上，请将文件直接复制到另一个磁盘：

    ```bash
    (umask 077 && sudo tar \
      -C "$(docker volume inspect -f '{{.Mountpoint}}' <volume-name>)" \
      -cf - . > <file-on-another-disk>)
    ```

    按照[复制您需要的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)中的方法检查并解压副本。
  </Step>

  <Step title="删除卷">
    <Warning>
      此步骤会永久删除该卷的文件。
    </Warning>

    运行 `docker volume rm <volume-name>`。
  </Step>

  <Step title="重新启动数据库">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    在 Compose 目录中，重新启动 PostgreSQL 并启动堆栈：

    ```bash
    docker compose restart postgres
    docker compose up -d
    ```
  </Step>

  <Step title="防止磁盘再次被占满">
    如果是智能体的命令占满了磁盘，它可能会再次运行，因此请立即[中断其会话](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#interrupt-the-agent)。然后，[释放更多磁盘空间](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#low-disk-space)。
  </Step>
</Steps>

## 模型网关

### 每一轮都失败

检查模型网关的地址和凭据。如果其日志显示它拒绝了请求的某一部分，请使其满足[模型网关要求](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider#model-gateway)。

如果您的模型网关拒绝流式调用，那么在开启流式传输时每一轮都会失败。如果您无法让它接受这些调用，请关闭流式传输：

1. 将模型网关及其代理的读取超时提高到与 `limits.model_call_timeout`（默认为 20 分钟）一致。
2. 如果您使用的是其他提供商，请删除任何 [`gateway` 不接受的设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#inference-provider)，例如 `inference.model_fallback`，否则您的服务器将无法启动。然后，[切换到 `gateway` 提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider#model-gateway)。
3. 将 `inference.gateway.streaming` 设置为 `false` 并[应用更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。

### 只有较长的回复失败

除非您使用 `gateway` 提供商并关闭其 [`streaming` 设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#model-gateway)，否则回复会以流式传输方式返回。对于 `bedrock-invoke` 和 `vertex-raw-predict` 格式，该设置默认关闭。修复方法取决于您的回复是否以流式传输返回：

* **使用流式传输：** 关闭模型网关中的缓冲；如果无法关闭，请[关闭流式传输](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#every-turn-fails)。当缓冲使回复的等待时间超过 `limits.stream_idle_timeout`（默认为 5 分钟）时，您的服务器会不断重试，直到该轮失败。每次尝试都可能产生费用。
* **不使用流式传输：** 将模型网关及其代理的读取超时提高到与 `limits.model_call_timeout`（默认为 20 分钟）一致。

## 后续步骤

<CardGroup cols={2}>
  <Card title="回滚升级" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back">
    如果无法修复新版本，请返回旧版本。
  </Card>

  <Card title="与托管服务之间的差异" icon="arrows-left-right" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/differences">
    检查某项功能在您的服务器上是否以不同方式工作。
  </Card>
</CardGroup>
