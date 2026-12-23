---
title: 恢复数据库备份
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup
description: 用备份替换自托管 Claude Managed Agents 部署的数据库，并启动该备份所对应的版本。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

## 谁需要恢复备份

当您对自托管 Claude Managed Agents [回滚升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back)且旧版本拒绝使用已迁移的数据库时，请恢复备份。

您也可以在不更换版本的情况下进行恢复。在这种情况下，这些步骤中的"旧"和"新"都指您当前运行的版本。

<Warning>
  恢复会丢弃客户端自备份开始以来写入的所有内容。
</Warning>

恢复会通过以下方式影响您的智能体的工作：

* **工作区文件：** 自备份以来创建的会话将丢失其 `/workspace` 文件，除非您[复制这些文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#copy-files)。
* **Files API 输出：** 备份之后写入的输出将会丢失，因此请在新版本仍在运行时[下载您需要的输出](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#download-outputs)。
* **未完成的轮次：** 它们会重新运行，因此其工具调用可能会重复执行。

恢复还会解除之后的智能体暂停，包括风险检测导致的暂停。除非您确定自备份以来没有智能体被暂停、也没有沙箱被强制停止，否则请按照[在数据库恢复过程中保持暂停](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/keep-a-pause-through-a-database-restore)进行操作。该页面会引导您返回此处执行恢复步骤。

如果您使用工作负载授权许可，恢复可能会移除其凭据。请先阅读[许可的回滚规则](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/workload-authorization-grants#if-you-roll-back-an-upgrade)。

## 开始之前

要恢复备份，您需要以下内容：

* **备份及其备份密钥：** 您在[备份数据库](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#back-up-the-database)时创建了这两者。在命令中，将 `cma_server-<old-version>.dump.age` 和 `cma-backup.agekey` 替换为它们的路径。
* **`age`：** 加载备份的命令会使用 [`age` 加密工具](https://age-encryption.org)对其进行解密。请使用 1.4.0 或更高版本。
* **旧版本的归档和设置：** 如果您尚未完成，请[准备旧版本的文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back#prepare-the-old-files)并[关闭空闲清理](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back#turn-off-idle-cleanup)。
* **可容纳两个数据库的磁盘空间：** 您当前的数据库会一直保留，直到您将其删除。
* **数据库管理员登录（如果您在 Kubernetes 上部署）：** 您将使用它来创建、重命名和删除数据库。

## 将备份加载到第二个数据库

停止您的客户端以及您自行启动的所有 worker。然后，将备份加载到一个独立的数据库中，这样即使加载失败也不会损害您当前的数据库。

任何 PostgreSQL 角色都可以连接到新数据库并读取其中的实时会话文本。如果您当前的数据库限制了 `CONNECT` 或设置了默认权限，请在创建第二个数据库后立即重复这些设置。

<Tabs>
  <Tab title="Kubernetes">
    1. 在服务器 values 文件的 `migrate.database.url` 中找到您的连接字符串，其中指定了 `<database>` 和 `<role>`。如果该项未设置，请使用 `database.url`。省略任何密码，因为命令会提示您输入密码。将所有证书路径指向本机上的副本。

    2. 以数据库管理员身份连接到 `postgres` 数据库，并创建第二个数据库：

       ```sql
       CREATE DATABASE <database>_restored OWNER <role>;
       ```

    3. 使用与您的数据库服务器主版本相同的 `pg_restore` 加载备份。在连接字符串中，将数据库更改为 `<database>_restored`。

       ```bash
       age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
         | PGSSLMODE=require pg_restore -d '<connection-string-for-restored-database>' --no-owner --exit-on-error
       ```

    如果出现错误，请修复其原因，运行 `DROP DATABASE <database>_restored;`，然后重复步骤 2 和 3。
  </Tab>

  <Tab title="Docker Compose">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    在恢复过程中，所有 `docker compose` 命令都使用此终端。要仅保留数据库运行，请按照以下步骤操作：

    1. 运行 `unset CMA_SANDBOX_WORKSPACE_KEEP`，因为终端中的该值可能会重新开启空闲清理。
    2. 在您上次启动该堆栈的 Compose 目录中运行 `docker compose down`。如果重新部署失败，那就是旧的目录。
    3. 进入旧的 Compose 目录，并在整个恢复过程中停留在该目录。
    4. 使用 `docker compose up -d --wait postgres` 启动数据库。

    创建第二个数据库并将备份加载到其中。请保持 `$POSTGRES_USER` 和 `$POSTGRES_DB` 不变，因为容器会设置它们。

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
        -c "DROP DATABASE IF EXISTS ${POSTGRES_DB}_restored" -c "CREATE DATABASE ${POSTGRES_DB}_restored"' \
      && age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
      | docker compose exec -T postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "${POSTGRES_DB}_restored" --no-owner --exit-on-error'
    ```

    加载成功时会输出 `DROP DATABASE` 和 `CREATE DATABASE`，且其后没有错误。如果出现错误，请修复其原因，然后再次运行该命令。

    在交换数据库之前，您仍可以返回新版本。在此处运行 `docker compose down`，然后在新的 Compose 目录中运行 `docker compose up --build -d`。
  </Tab>
</Tabs>

## 交换数据库

将恢复的数据库命名为当前数据库的名称，以便您的连接设置继续有效。当前数据库会保留在磁盘上，其名称会添加 `_upgraded` 后缀。

<Tabs>
  <Tab title="Kubernetes">
    如果您的部署由 Argo CD 等工具管理，请关闭其自动同步，否则它可能会撤销您的更改，并重新启动您停止的内容。请保持关闭状态，直到所有内容重新运行，并且该工具的源与您部署的内容一致。

    将 `$server` 设置为您服务器的 Deployment 的名称：

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    如果输出为空，请检查 `kubectl` 是否指向正确的集群。

    在交换之前停止所有内容，否则自备份以来创建的会话可能会在您复制文件之前丢失文件：

    1. 停止负责管理沙箱的 dispatcher，并结束沙箱 pod。对于每个环境，在 `-n` 后使用其命名空间运行以下命令：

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

    3. 以数据库管理员身份连接到 `postgres` 数据库，并重命名这两个数据库：

       ```sql
       ALTER DATABASE <database> RENAME TO <database>_upgraded;
       ALTER DATABASE <database>_restored RENAME TO <database>;
       ```

       如果某个数据库正在使用中，请关闭 `pg_stat_activity` 列出的连接，例如连接池的连接。然后，重新运行每条失败的语句。

    4. 以 `<role>` 身份连接到 `<database>` 并运行 `ANALYZE;`，以重建 PostgreSQL 用于规划查询的统计信息。您可以忽略有关系统表的警告。
  </Tab>

  <Tab title="Docker Compose">
    1. 重命名这两个数据库：

       ```bash
       docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
           -c "ALTER DATABASE $POSTGRES_DB RENAME TO ${POSTGRES_DB}_upgraded" \
           -c "ALTER DATABASE ${POSTGRES_DB}_restored RENAME TO $POSTGRES_DB"'
       ```

    2. 重建 PostgreSQL 用于规划查询的统计信息：

       ```bash
       docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c ANALYZE'
       ```
  </Tab>
</Tabs>

## 撤销过时的凭据

恢复的数据库保存着您进行备份时所拥有的密钥，您的服务器一启动就可以使用它们。如果您此后替换或移除了某个 vault 凭据，请在签发该凭据的服务处撤销旧凭据。

数据库还保存着用于签署 worker 令牌的密钥。如果您自备份以来替换了该密钥，请删除恢复的密钥，以便您的服务器在启动时创建新密钥：

<Tabs>
  <Tab title="Kubernetes">
    以 `<role>` 身份连接到 `<database>` 并运行以下语句：

    ```sql
    DELETE FROM store_config WHERE key = 'worker_token_key';
    ```
  </Tab>

  <Tab title="Docker Compose">
    在旧的 Compose 目录中运行以下命令：

    ```bash
    echo "DELETE FROM store_config WHERE key = 'worker_token_key';" \
      | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
    ```
  </Tab>
</Tabs>

## 停止计划和工作流

在 0.20.0 或更高版本上进行的备份可能包含一旦服务器启动就会重新开始的工作。如果您的备份来自更早的版本，请跳过此步骤。

### 暂停计划部署

[计划部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments)会按照备份中的计划运行，即使之后有人将其归档、暂停或编辑过。为防止这种情况，请将它们全部暂停：

<Tabs>
  <Tab title="Kubernetes">
    以 `<role>` 身份连接到 `<database>` 并运行以下语句：

    ```sql
    UPDATE deployments SET paused = TRUE, next_run_at = NULL
      WHERE archived_at IS NULL AND NOT paused RETURNING id;
    ```
  </Tab>

  <Tab title="Docker Compose">
    在旧的 Compose 目录中运行以下命令：

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
        -c "UPDATE deployments SET paused = TRUE, next_run_at = NULL WHERE archived_at IS NULL AND NOT paused RETURNING id"'
    ```
  </Tab>
</Tabs>

保存输出，其中列出了您已暂停的 ID。

### 结束工作流运行

您的服务器会恢复您进行备份时处于打开状态的每个[动态工作流](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows)运行，因此某个运行可能会重复其操作。请结束所有不得继续的运行。[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)介绍了如何在没有服务器运行时使用 `cma-server sched` 列出和结束运行。

## 启动旧服务器

如果您自备份以来轮换过加密密钥，则您的服务器需要在其 Secret 或 `.env` 中同时包含这两个密钥。将 `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY` 设置为最新密钥，并将 `CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING` 设置为您进行备份时服务器所使用的密钥。

在不启动沙箱的情况下启动服务器，以便您先更正恢复的记录。如果旧版本早于 0.16.0，请从此处开始使用其[早期的服务和命令名称](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#object-names)。

<Tabs>
  <Tab title="Kubernetes">
    如果您使用 autoscaling（自动扩缩），常规的 `helm upgrade` 不会启动已停止的服务器。要启动它们，请按照[自动扩缩的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#autoscaling)中的两个步骤操作。

    在旧归档的顶层目录中，仅部署服务器 chart：

    ```bash
    helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
    ```

    如果服务器已就绪但命令仍然失败，请[检查 dispatcher 的环境密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#if-the-key-check-fails)，它可能比备份更新。
  </Tab>

  <Tab title="Docker Compose">
    仅启动服务器的服务。如果您的堆栈使用 `docker-compose.scale.yml`，请在命令末尾添加 `lb` 以同时启动负载均衡器。

    ```bash
    docker compose up --build -d cma-server
    ```
  </Tab>
</Tabs>

## 重做之后的更改

您的智能体、环境、vault 凭据和会话已恢复为备份时的状态。worker 用于身份验证的环境密钥也是如此：您之后撤销的密钥会再次生效，而您之后创建的密钥则已不存在。

要将它们更新到最新状态，请先连接到您的服务器：

<Tabs>
  <Tab title="Kubernetes">
    转发服务器的端口，并保持该命令运行：

    ```bash
    kubectl -n cma-server port-forward --address 127.0.0.1 svc/$server 8400:8400
    ```

    在第二个终端中，[将您的客户端指向您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)。从此处开始使用该终端。
  </Tab>

  <Tab title="Docker Compose">
    在第二个终端中，[将您的客户端指向您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)。不要在该终端中运行 `docker compose`，因为它会将您客户端的变量传递给服务器。
  </Tab>
</Tabs>

然后，在第二个终端中更正记录：

1. 重复您在备份之后所做的更改。例如，如果您曾归档某个智能体，请再次归档它。

2. 在旧归档的顶层目录中，列出每个环境的密钥。将 `ant beta:environments list` 中的每个 ID 作为 `-env` 传入：

   ```bash
   echo "$ANTHROPIC_API_KEY" | ./cma-server-admin list-keys \
     -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
     -key-file - -all
   ```

3. 撤销您之前已撤销的每个密钥。将其 ID 作为 `-key-id` 传入：

   ```bash
   echo "$ANTHROPIC_API_KEY" | ./cma-server-admin revoke-key \
     -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
     -key-id etok_01AbCdEfGhIjKlMnOpQrStUv -key-file -
   ```

4. 如果您为自己的 worker 创建的某个密钥丢失了，请为它们提供一个新密钥：

   ```bash
   echo "$ANTHROPIC_API_KEY" | ./cma-server-admin mint-key \
     -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs -key-file -
   ```

## 复制您需要的文件

将您想要保留的 `/workspace` 文件按会话分别保存到一个 `.tar` 文件中。在恢复中，存在风险的会话是自备份以来创建的会话。在重新部署 0.16.x 或更早版本时，存在风险的是升级后运行过的所有会话，无论它们是何时创建的。

<Tabs>
  <Tab title="Kubernetes">
    1. 列出每个沙箱及其会话和创建时间。在 `-n` 后使用环境的命名空间。在 Google Kubernetes Engine (GKE) 上，请用 `sandboxes` 代替 `sandboxclaims`。

       ```bash
       kubectl -n cma get sandboxclaims -o 'custom-columns=NAME:.metadata.name,SESSION:.metadata.labels.anthropic\.com/session-id,SANDBOX:.status.sandbox.name,CREATED:.metadata.creationTimestamp'
       ```

    2. 将 `$SANDBOX` 设置为 `SANDBOX` 列（在 GKE 上为 `NAME`）中的名称，并复制其文件：

       ```bash
       SANDBOX=<sandbox-name>
       kubectl -n cma exec "$SANDBOX" -c worker -- tar -C /workspace -cf - . > "$SANDBOX.tar"
       ```

    3. 如果 `kubectl` 找不到 pod，请安装 `jq` 并通过临时 pod 复制文件：

       ```bash
       kubectl -n cma get sandbox "$SANDBOX" -o json | jq --arg volume "workspace-$SANDBOX" '{
         apiVersion: "v1", kind: "Pod", metadata: {name: ("copy-" + $volume)},
         spec: (.spec.podTemplate.spec | {
           runtimeClassName, nodeSelector, tolerations, imagePullSecrets, securityContext,
           automountServiceAccountToken: false, restartPolicy: "Never", terminationGracePeriodSeconds: 1,
           containers: [.containers[] | select(.name == "worker") | {
             name: "copy", image, resources, securityContext, command: ["sleep", "3600"],
             volumeMounts: [.volumeMounts[] | select(.mountPath == "/workspace") | .readOnly = true]}],
           volumes: [{name: "workspace", persistentVolumeClaim: {claimName: $volume, readOnly: true}}]})}' \
         | kubectl -n cma create -f - &&
         kubectl -n cma wait "pod/copy-workspace-$SANDBOX" --for=condition=Ready --timeout=5m &&
         kubectl -n cma exec "copy-workspace-$SANDBOX" -- tar -C /workspace -cf - . > "$SANDBOX.tar"
       kubectl -n cma delete pod "copy-workspace-$SANDBOX"
       ```
  </Tab>

  <Tab title="Docker Compose">
    1. 列出会话的卷。每个 `/workspace` 卷的名称格式为 `<project>-ws-<session-id>`。

       ```bash
       docker volume ls --filter label=cma-server.workspace=true
       ```

       要查看卷的创建时间，请运行 `docker volume inspect <name>`。

    2. 复制某个会话的文件。两个值都取自其卷的名称：

       ```bash
       project=<project>
       session=<session-id>
       docker volume inspect "$project-ws-$session" >/dev/null &&
       docker run --rm --pull never --user 0 --entrypoint tar \
         --mount "type=volume,source=$project-ws-$session,target=/workspace,readonly" \
         "$project-sandbox" -C /workspace -cf - . > "workspace-$session.tar"
       ```
  </Tab>
</Tabs>

检查 `tar -tf` 是否列出了您预期的文件。这些文件由智能体写入，因此请将它们视为不受信任的内容。请在空目录中解包，并且不要在该目录中运行 `git`，即使是通过编辑器或 shell 提示也不行。

如果您正在重新部署，请返回[重新部署旧版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back#deploy-the-old-release-again)。

## 启动沙箱

<Warning>
  此步骤会永久删除自备份以来创建的会话的 `/workspace` 文件，即使空闲清理已关闭也是如此。
</Warning>

启动您已停止的所有 worker。然后，启动沙箱：

<Tabs>
  <Tab title="Kubernetes">
    在旧归档的顶层目录中，部署沙箱 chart，这会重新启动 dispatcher。对每个环境使用其各自的 Helm 发布名称、命名空间和沙箱 values 文件运行以下命令：

    ```bash
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```
  </Tab>

  <Tab title="Docker Compose">
    在您的第一个终端中，启动堆栈的其余部分：

    ```bash
    docker compose up --build -d
    ```
  </Tab>
</Tabs>

## 检查结果并清理

测试部署并使其恢复服务：

1. [启动会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#start-a-session)并要求智能体运行一条命令。
2. 如果命令成功运行，请重新启动您的客户端。否则，请保持它们停止状态并[排查您的部署问题](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting)。
3. 确认何时可以安全地[重新开启空闲清理](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back#turn-idle-cleanup-back-on)。
4. 如果您暂停了计划部署，请让其创建者取消暂停他们仍需要的计划部署。
5. 如果恢复的部署使用 Files API，请列出内容已丢失的文件。按照[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)所示运行 `cma-server files audit`。

`_upgraded` 数据库仍保存着客户端在备份和恢复之间写入的内容。删除它是永久性的，因此请等到您确定不再需要这些记录后再删除。

<Tabs>
  <Tab title="Kubernetes">
    要删除它，请以数据库管理员身份连接到 `postgres` 数据库并运行以下语句：

    ```sql
    DROP DATABASE <database>_upgraded;
    ```
  </Tab>

  <Tab title="Docker Compose">
    要删除它，请在旧的 Compose 目录中运行以下命令：

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE ${POSTGRES_DB}_upgraded"'
    ```
  </Tab>
</Tabs>

## 测试备份

要在依赖某个备份之前对其进行检查，请将其加载到第二个数据库中，然后删除该数据库。您的部署会继续运行，如果备份加载时没有错误，则表示该备份通过检查。

<Warning>
  不要在第二个数据库上启动服务器。它会重新运行备份中未完成的轮次，并调用您的推理提供商和 MCP 服务器。如果您使用 [Files API](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files)，它还可能删除您存储的文件。
</Warning>

在命令中，将 `cma_server-<old-version>.dump.age` 和 `cma-backup.agekey` 替换为您的备份及其备份密钥的路径。

<Tabs>
  <Tab title="Kubernetes">
    1. 在服务器 values 文件的 `migrate.database.url` 中找到您的连接字符串，其中指定了 `<database>` 和 `<role>`。如果该项未设置，请使用 `database.url`。省略任何密码，因为命令会提示您输入密码。将所有证书路径指向本机上的副本。

    2. 以数据库管理员身份连接到 `postgres` 数据库，并创建第二个数据库：

       ```sql
       CREATE DATABASE <database>_restored OWNER <role>;
       ```

    3. 使用与您的数据库服务器主版本相同的 `pg_restore` 加载备份。在连接字符串中，将数据库更改为 `<database>_restored`。

       ```bash
       age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
         | PGSSLMODE=require pg_restore -d '<connection-string-for-restored-database>' --no-owner --exit-on-error
       ```

    如果出现错误，请修复其原因，运行 `DROP DATABASE <database>_restored;`，然后重复步骤 2 和 3。

    完成后，以数据库管理员身份删除第二个数据库：

    ```sql
    DROP DATABASE <database>_restored;
    ```
  </Tab>

  <Tab title="Docker Compose">
    保持堆栈运行，并进入其 Compose 目录。

    创建第二个数据库并将备份加载到其中。请保持 `$POSTGRES_USER` 和 `$POSTGRES_DB` 不变，因为容器会设置它们。

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
        -c "DROP DATABASE IF EXISTS ${POSTGRES_DB}_restored" -c "CREATE DATABASE ${POSTGRES_DB}_restored"' \
      && age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
      | docker compose exec -T postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "${POSTGRES_DB}_restored" --no-owner --exit-on-error'
    ```

    加载成功时会输出 `DROP DATABASE` 和 `CREATE DATABASE`，且其后没有错误。如果出现错误，请修复其原因，然后再次运行该命令。

    完成后，删除第二个数据库：

    ```bash
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE ${POSTGRES_DB}_restored"'
    ```
  </Tab>
</Tabs>

## 后续步骤

<CardGroup cols={2}>
  <Card title="升级自托管 Claude Managed Agents" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade">
    修复问题后再次升级。
  </Card>
</CardGroup>
