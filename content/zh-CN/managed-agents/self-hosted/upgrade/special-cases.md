---
title: 自托管升级的特殊情况
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases
description: 查阅自托管 Claude Managed Agents 在特定 Kubernetes、Docker Compose、数据库、登录和网络设置下所需的额外升级工作。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

当您[升级自托管 Claude Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade) 时，某些设置需要额外的工作。除非某一节另有说明，否则请在旧版本仍在运行时完成这些工作，并且只在新版本的文件中更改设置。

## Kubernetes 和 Docker Compose

### 自定义部署

以下每项自定义都会为每次升级增加一个步骤：

* **用于迁移的独立数据库角色：** 您的服务器需要新表的权限才能启动。将服务器 values 文件（Kubernetes）中的 `migrate.grantTo` 或 `compose.config.yaml`（Docker Compose）中的 `store.migrate_grant_to` 设置为您的服务器所使用的角色。
* **Kubernetes 上的出口网关：** 使用与新版本其他镜像相同的标签构建并推送[出口网关的镜像](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#turn-on-the-gateway-on-kubernetes)。
* **Kubernetes 上您自己的沙箱镜像：** 将您的 Dockerfile 与新归档中的 `kubernetes/sandbox/Dockerfile` 进行比较。然后，重新构建并推送[您自己的沙箱镜像](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#what-an-image-of-your-own-needs)。如果镜像过时，会话可能缺少功能或无法启动。
* **Kubernetes 上的 Files API：** 如果您[将文件复制到沙箱中或从沙箱中复制出来](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#copy-on-kubernetes)，请从新归档构建并推送 `cma-filesync` 镜像。没有该镜像，沙箱 pod 将无法启动。
* **Docker Compose 上的智能体身份：** 将 `agent-identity` 目录（其中保存用于签署智能体令牌的密钥）复制到新的 Compose 目录。使用 `cp -a`，如果该目录归 root 所有，请添加 `sudo`。然后，在新的 `docker-compose.yml` 中重复您对 `volumes:` 的编辑。

### 自动扩缩的服务器

**适用情况：** 您在 Kubernetes 上对服务器进行自动扩缩，并且在升级、回滚或恢复时停止了它们。

服务器常用的 `helm upgrade` 命令会使它们保持零副本。要启动它们，请连续运行该命令两次：

1. 添加 `--set server.autoscaling.enabled=false --set server.replicas=2` 后运行该命令。如果失败，重试时请保留这些选项。
2. 当服务器就绪后，不带这些选项再次运行该命令，以重新开启自动扩缩。服务器数量会短暂降至一个。

如果 Helm 报告冲突，请按照[`.spec.replicas` 冲突的修复方法](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#replicas-conflict)进行操作。

### 已删除会话的卷

**适用情况：** 您在 Kubernetes 上从 0.16.0 或更早版本升级。

升级可能会永久删除那些已被删除或在恢复中丢失的会话的 `/workspace` 卷。要保留其文件，请在旧版本仍在运行时复制它们：

1. 在 dispatcher（负责管理环境沙箱的组件）的日志中查找这些会话。针对每个环境运行此命令，并用其命名空间替换 `cma`：

   ```bash
   kubectl -n cma logs deployment/cma-dispatcher --since=6m \
     | grep "could not check the claim's session" | grep "403 Forbidden"
   ```

   每一行都会在 `session_id` 之后列出一个会话。dispatcher 每 5 分钟写入这些行，因此如果缺少某个会话，请稍候再运行该命令。

2. 使用您自己的 Kubernetes 工具，从这些会话的卷中复制您需要的文件。

### 早期的对象和命令名称

**适用情况：** 您最初安装的是 0.15.0 或更早版本，这些版本使用 `cma-onprem` 这一名称，而之后的版本使用 `cma-server`。

#### Kubernetes 对象名称

在服务器 values 文件中设置 `earlierNames: true` 后，您的对象在每次升级中都会保留其早期名称。当本文档中的命令提到以下对象之一时，请使用您的名称：

| 对象 | 本文档中的名称 | 您的名称 |
| ----- | ----- | ----- |
| 服务器的 Deployment 和 Service | `cma-server` | `cma-onprem` |
| 迁移 Job | `cma-server-migrate` | `cma-onprem-migrate` |
| 每个环境的 Job | `cma-server-environment-<name>` | `cma-onprem-environment-<name>` |
| 数据库密码的 Secret | `cma-server-db` | `cma-onprem-db` |
| 推理提供商凭据的 Secret | `cma-server-upstream` | `cma-onprem-upstream` |
| 服务器 API 密钥和加密密钥的 Secret | `cma-server-keys` | `cma-onprem-server` |

该设置不影响 `cma-server` 命名空间或 `cma-server-image` 镜像。

#### 出口网关的 Service 名称

每个设置了 `egress.mode: gateway` 的沙箱 values 文件都必须指明服务器的两个 Service，否则 `helm upgrade` 会失败。在 `earlierNames: true` 的情况下，请添加以下值：

```yaml
egress:
  gateway:
    serverService: cma-onprem
    serverEgressService: cma-onprem-egress
```

在 `earlierNames: false` 的情况下，请改用 `cma-server` 和 `cma-server-egress`。

#### 回滚中的命令名称

回滚时，请在命令中使用旧版本的名称：

* **0.15.0 或更早版本：** `cma-server` Compose 服务名为 `cma-onprem`。
* **0.14.0 或更早版本：** `cma-server-admin` 命令名为 `cma-onprem-admin`。

### 早期的 Compose 路径

**适用情况：** 您在 Docker Compose 上从 0.15.0 或更早版本升级，并且添加了您自己的 Compose 文件或挂载。

新版本将其 Compose 文件放在下一级的 `compose` 目录中，并在容器内使用不同的路径。请在新的 `.env`、`compose.config.yaml` 和 Compose 文件中进行以下更改，否则服务器将找不到您的文件：

| 要更改的内容 | 原值 | 新值 |
| ----- | ----- | ----- |
| 您自己的 Compose 文件中的相对路径 | 例如 `./bin` | `../bin` |
| 您自己的 Compose 文件中的服务器服务 | `cma-onprem` | `cma-server` |
| `/etc` 下的容器路径 | `/etc/cma-onprem/` | `/etc/cma-server/` |
| `/run` 下的容器路径 | `/run/cma-onprem/` | `/run/cma-server/` |

在 `volumes:` 行中，容器路径位于第一个冒号之后。不要重命名冒号之前的主机路径，否则 Docker 会挂载一个空目录。

## 数据库

### 事务模式下的 PgBouncer

**适用情况：** 您的服务器通过事务模式下的 PgBouncer（包括 Azure 内置的 PgBouncer）连接数据库。

在事务模式下，0.20.0 版本需要 PgBouncer 1.26 或更高版本，否则智能体的会话可能会永久结束。然而，旧版本通过 PgBouncer 1.26 或更高版本连接时可能会停滞，因此请在升级前退出事务模式。切换期间请求可能会失败，因此请选择一个空闲时段。

在数据库和任何连接池中，Docker Compose 上的每台服务器需预留 29 个连接，Kubernetes 上为 58 个。然后，切换到以下任一方式：

* **直接连接：** 将服务器的连接字符串（Kubernetes 上为 `database.url`）指向数据库本身。请同时更改两个版本的文件，以便回滚时也能直接连接。然后，仅将更改应用到当前正在运行的版本。
* **会话模式：** 保留 PgBouncer 并更改其模式。

如果 PgBouncer 在未重启的情况下更改模式，部分 API 请求会失败，并且除非您重启服务器，否则会话可能会停止响应数分钟。要切换到会话模式，请按照以下步骤操作：

<Steps>
  <Step title="设置模式">
    在 `pgbouncer.ini` 或您的提供商设置中将 `pool_mode` 设置为 `session`，包括针对您的数据库或用户的任何覆盖设置。
  </Step>

  <Step title="重新连接您的服务器">
    如果您自行运行 PgBouncer，请使用其 `SHUTDOWN` 命令停止它，然后重新启动。

    如果您改为重新加载 PgBouncer，或者由您的提供商管理它，请在更改后立即重启您的服务器：

    * **Kubernetes：** 运行 `kubectl -n cma-server rollout restart deployment -l anthropic.com/role=server`。
    * **Docker Compose：** 在正在运行的堆栈所在目录中，运行 `docker compose restart cma-server`（0.15.0 或更早版本上为 `cma-onprem`）。
  </Step>
</Steps>

无论采用哪种切换方式，都请等待所有重启完成。然后，[启动会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#start-a-session)以检查您的服务器是否正常工作。

当您确定会保留 0.20.0 时，可以在 PgBouncer 1.26 或更高版本上恢复事务模式。

### 连接字符串

检查您[数据库设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#database)中的每个连接字符串。

无论您从哪个版本升级，只有当您的字符串遵循以下规则时，服务器才会启动：

* **主机：** 在字符串、其 PostgreSQL 服务文件或 `PGHOST` 中指明主机。
* **端口：** 提供单个端口，或为每个主机各提供一个端口。
* **用户名：** 不要在其中使用 `:`。
* **密码：** 只将其放在 URL 中的用户名之后、`password` 键中或 `PGPASSWORD` 中。不要将 `password=` 放在其他值中。
* **`key=value` 字符串中的引号：** 如果 `password` 或 `sslpassword` 后面还有其他键，请将密码放在单引号中。使用反斜杠转义其中的任何引号或反斜杠。
* **URL 中的重复值：** 查询部分（`?` 之后的部分）指定的用户、密码、主机、端口或数据库不得与 URL 的其余部分不同。如果不同，请保留查询中的值并删除另一个。
* **TLS：** 使用 `sslmode` 参数代替 `ssl`。
* **通道绑定：** 如果登录使用令牌或除 SCRAM 密码以外的任何其他方式，请删除 `channel_binding=require`。

如果您从 0.17.0 或更早版本升级，迁移或服务器在以下情况下也会失败：

* **迁移通过事务模式下的连接池进行连接：** 在服务器 values 文件（Kubernetes）的 `migrate.database.url` 或 `store.migrate_database_url`（Docker Compose）中为其提供直接连接。
* **字符串连接到不同的数据库：** 如果您设置了 `store.control_database_url` 或 `store.listen_database_url`，请将其指向与 `store.database_url` 相同的数据库。

## 登录和访问

### 您自己的授权服务

**适用情况：** 由您自己的授权服务（也称为策略引擎）代替内置角色来控制访问。

0.20.0 版本重命名了您的规则所允许或拒绝的部分操作，并将另一些操作拆分为更细粒度的操作。

<Warning>
  针对旧操作名称编写的规则可能会在不知不觉中授予超出您预期的访问权限。拒绝旧名称的规则不会拒绝新名称。
</Warning>

为保持访问权限不变，请在升级服务器之前更新您的服务：

1. 将新的操作名称添加到您的规则和授权中。要查看名称对照表，请在[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)中搜索 `authorizer@v1`。
2. 审查每条按模式匹配操作的规则。例如，在 0.20.0 中，允许所有 `list` 操作会让用户读取彼此的记忆。
3. 在新版本的设置（Kubernetes 上为 `server.config`）中，将 `auth.server/authorizer@v1` 更改为 `auth.server/authorizer@v2`。0.20.0 版本使用 `@v1` 时无法启动，而旧版本只接受 `@v1`。
4. 如果您的服务或其代理会检查 `X-Cma-Extension-Interface` 标头，请让它接受两个版本。

只要您可能需要回滚，就请在规则中保留旧的操作名称，因为旧版本仍在使用它们。

### 与其他组织共享的颁发者

**适用情况：** 您从 0.17.0 或更早版本升级，并且您的身份提供商为其所有客户使用同一个 `issuer_url`。Google 和 GitHub Actions 就是例子。

您组织之外的人可以从此类提供商获取有效令牌，因此只有您的 `roles` 条目能将他们拒之门外。新版本在存在某些不安全条目时会拒绝启动，但并不能检测出所有此类条目。

更改该提供商的[颁发者条目](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#issuer-entries)，使其遵循[与其他组织共享的提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#shared-issuer)中的规则。

### 未使用 HTTPS 的颁发者

**适用情况：** 您从 0.17.0 或更早版本升级，并且某个 `issuer_url` 以 `http://` 开头。快速入门中的[模拟登录提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/quickstart#try-the-console-on-your-server)不受此限制。

在您的[身份提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#single-sign-on)使用 HTTPS 之前，新版本不会启动。您的服务器通过颁发者条目的 `name` 和调用者的主体（即 `subject_claim` 所选择的 ID）来记录资源的所有者。

<Warning>
  请保持相同的提供商、条目 `name` 和主体。否则，调用者可能会失去对自己资源的访问权限，或接管他人的资源。
</Warning>

要将颁发者迁移到 HTTPS，请按照以下步骤操作：

1. 检查每个调用者在 HTTPS 地址下是否具有相同的主体。如果不是，请停止操作并按照[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)进行处理。

2. 在您的其他服务中，将 HTTPS URL 添加到每条匹配颁发者 URL 的规则中。如果遗漏了某条拒绝规则，它会在不知不觉中失效。请检查以下位置：

   * 您自己的授权服务的规则和授权
   * 针对[智能体令牌](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#agent-identity)的 `actor_iss` 声明的规则
   * 针对您用 `from: creator_issuer` 填充的标头的规则
   * 针对[短期令牌](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider#short-lived-tokens)回调请求中 `principal.issuer` 的规则

3. 同时更改提供商的 `iss` 声明和正在运行的版本的 `issuer_url`。在两者不一致期间，您的服务器会拒绝该提供商的所有令牌。

4. 在新版本的设置中设置相同的 `issuer_url`。

### 智能体令牌声明

**适用情况：** 您从 0.17.0 或更早版本升级，并且您的某个服务会[验证智能体令牌](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#agent-identity)。

`sub` 声明在新版本中采用了不同的格式，因此针对旧格式的拒绝规则会在不知不觉中失效。请改为基于 `agent_id` 进行匹配。如果您的服务信任多个颁发者，也请基于 `iss` 进行匹配。

如果某条规则必须使用 `sub`，请让它同时匹配当前值和新格式。新格式以 `/issuers/<tenant>/agent/<agent-id>` 结尾，其中 `<tenant>` 通常为 `default`。

新版本还添加了 `nbf` 声明，其值设置为 `iat` 之前 15 秒。如果您的服务会限制令牌的有效期，请从 `iat` 开始计算。在您仍可能回滚期间，不要要求 `nbf`，因为旧版本不会发送它。

## 密钥和机密

### 早期版本可能泄露的机密

早期版本泄露的机密在您替换之前始终有效。您可以在升级之前修复以下情况：

* **您向 `cma-server-admin` 提供了环境密钥而非 ID：** 该密钥可能出现在服务器日志中。在日志中搜索环境密钥（`sk-ant-oat01-...`），并[替换您找到的每个环境密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#replace-an-environment-key-for-your-own-workers)。
* **您自己的 worker 在环境变量中包含服务器 API 密钥：** 智能体可以读取该密钥。首先将其从 worker 中移除。然后，按照替换[示例服务器 API 密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#placeholder-key)的方式替换它，并替换您的环境密钥。
* **您自己的 worker 使用 `srt` 沙箱脚本：** 沙箱代码可能读取环境密钥。请按照[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)重新设置该脚本及其策略。然后，替换环境密钥。

如果您因加密密钥可能已泄露而轮换了它，任何持有早期密钥和旧备份的人仍然可以签署 worker 的令牌。请在升级期间、紧接在您[备份数据库](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#back-up-the-database)之后替换签名密钥：

1. 确保所有服务器都已停止。在 Docker Compose 上，请留在旧的 Compose 目录中并运行 `docker compose stop cma-server`（0.15.0 或更早版本上为 `cma-onprem`）。

2. 在数据库中运行 `DELETE FROM store_config WHERE key = 'worker_token_key';`。新版本在启动时会创建另一个密钥。在 Docker Compose 上，请使用以下命令：

   ```bash
   echo "DELETE FROM store_config WHERE key = 'worker_token_key';" \
     | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
   ```

如果您已经完成升级，请先[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)。然后，按照上述两个步骤操作，并再次[启动新发布版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#start-the-new-release)。在 Docker Compose 上，请始终使用正在运行的堆栈所在的目录。

如果您使用出口网关，还请查找值中包含 `%25` 或以 `%2` 结尾的 `environment_variable` 凭据。沙箱代码可能读取这些值。请在升级所有出口网关之后再替换它们，以免替换后的值也被泄露。

[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)介绍了泄露后还需检查的其他内容。

### 示例服务器 API 密钥

**适用情况：** 您从 0.17.0 或更早版本升级，并且您的服务器 API 密钥是示例值 `<pick-a-strong-server-api-key>`。

该值是公开已知的，新版本在使用它时不会启动。请在没有会话运行时，在正在运行的版本上替换它。重启服务器后，仍发送示例密钥的客户端会收到 `401` 错误。

<Tabs>
  <Tab title="Kubernetes">
    如果您的部署由 Argo CD 等工具管理，请关闭其自动同步，否则它可能会撤销您的更改，并重新启动您停止的内容。请保持关闭状态，直到所有内容重新运行，并且该工具的源与您部署的内容一致。

    然后，替换密钥：

    1. 按照[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)中的步骤 1 和 2，停止您的客户端以及您自己的任何 worker。等待比 `sandbox.idleTimeout` 多 1 分钟的时间，以便沙箱保存其记忆存储文件。默认情况下，需要等待 6 分钟（0.15.0 或更早版本上为 31 分钟）。
    2. 使用 `openssl rand -hex 32` 生成密钥。
    3. 在 `cma-server-keys` Secret 中将其设置为 `CMA_SERVER__API_KEY`。只更改该值，因为该 Secret 还保存着您的加密密钥。如果您的对象使用[早期名称](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#object-names)，则该 Secret 为 `cma-onprem-server`。
    4. 运行 `kubectl -n cma-server logs -l anthropic.com/role=server --prefix --tail=-1 > incident.log`。重启会清除日志，而您需要这些日志来检查是否存在滥用。
    5. 将服务器的 Deployment 缩容至零。当其 pod 全部消失后，再将其扩容回来。
    6. 将密钥提供给您的客户端。然后，重新启动客户端和您自己的 worker。
  </Tab>

  <Tab title="Docker Compose">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    然后，替换密钥：

    1. 按照[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)中的步骤 1 和 2，停止您的客户端以及您自己的任何 worker。等待比正在运行的版本的 `.env` 中的 `CMA_SANDBOX_MAX_IDLE` 多 1 分钟的时间，以便沙箱保存其记忆存储文件。默认情况下，需要等待 2 分钟。
    2. 使用 `openssl rand -hex 32` 生成密钥。
    3. 在旧的和新的 `.env` 中都将其设置为 `CMA_SERVER__API_KEY`。
    4. 在您运行 Compose 命令的终端中，进入正在运行的版本的 Compose 目录。升级之后，该目录即为新目录。运行 `docker compose logs --no-color > incident.log`。重启会清除日志，而您需要这些日志来检查是否存在滥用。
    5. 运行 `docker compose up -d` 以重启服务器。
    6. 将密钥提供给您的客户端。然后，重新启动客户端和您自己的 worker。
  </Tab>
</Tabs>

以防有人使用过示例密钥，请[撤销任何您无法识别的环境密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#replace-an-environment-key-for-your-own-workers)。同时检查您的智能体和 vault 凭据是否有更改。[新归档中的文档](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#where-to-start)提供了针对密钥泄露的更多检查项。

## 网络

### 代理、防火墙和模型网关

**适用情况：** 您从 0.16.0 或更早版本升级，并且进出服务器的流量会经过代理、防火墙或模型网关。

#### 发往服务器的流量

<Warning>
  在 Kubernetes 上，如果您在管理沙箱的 dispatcher 运行期间更改其代理或 `ANTHROPIC_BASE_URL`，它可能会删除会话的文件。
</Warning>

要在 Kubernetes 上更改 dispatcher 的代理或地址，请按照以下步骤操作：

1. 按照[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)执行到步骤 3，该步骤会停止 dispatcher 及其沙箱。保持您的服务器运行。
2. 设置新的代理或地址，并通过它读取一个会话。只有当该请求返回 `200` 时才能继续。
3. 将所有 dispatcher 设置添加到两个版本的沙箱 values 文件中。使用正在运行的版本的 chart 应用这些设置，并[解决任何 `.spec.replicas` 冲突](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#replicas-conflict)。应用后，使用 `kubectl -n cma scale deployment cma-dispatcher --replicas=1` 启动每个环境的 dispatcher，只需更改命名空间。
4. 重新启动您自己的 worker 和客户端。

在以下情况下，发往新版本的请求可能会失败：

* **您的代理或防火墙有针对 `/cma-onprem/` 路径的规则：** 为新版本调用的 `/cma-server/` 添加相同的规则。同时保留旧规则，因为旧沙箱和服务器上的控制台仍在使用它们。
* **Kubernetes dispatcher 的 `ANTHROPIC_BASE_URL` 返回重定向：** 将其设置为服务器的最终地址，因为新的 dispatcher 不会跟随重定向。

#### 发往推理提供商的流量

在以下情况下，新版本发出的模型调用可能会失败：

* **代理向模型调用添加 `cache_control`：** 关闭该行为。
* **代理过滤发往 Claude API 的请求：** 允许 `anthropic-beta` 标头和 `thinking.block_binding` 字段。如果无法做到，请[关闭早期思考](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#earlier-thinking)。
* **`anthropic-messages` 模型网关拒绝 “streaming”（流式传输）：** 将 `inference.gateway.streaming` 设置为 `false`。
* **`anthropic-messages` 模型网关拒绝 Web 工具：** 删除所有 `web_tools` 设置。之后，您的服务器会拒绝指定了 Web 工具并保持该工具开启的智能体。其他智能体会失去这些工具，且不会报错。

### 自定义标头和遥测

0.20.0 版本对以下设置的处理方式与 0.18.0 不同：

* **自定义标头：** 服务器会将 `inference.headers` 名称中的下划线视为连字符，并且在存在保留名称或重复名称时不会启动。例如，删除 `x_api_key`，因为它会变成保留的 `x-api-key`。如果两个名称仅在 `_` 和 `-` 上有所不同，请保留其中一个。
* **跟踪导出：** 如果您导出跟踪数据，服务器会将调用者的 `tracestate` 标头与 `traceparent` 一起转发。请在任何拒绝未知标头的 MCP 服务器或模型网关上允许 `tracestate`。
* **日志导出：** 除非您想导出服务器日志，否则请取消设置 `OTEL_LOGS_EXPORTER`（0.18.0 会忽略它）。设置为 `otlp` 时，日志会发送到您的 OpenTelemetry 收集器，其中的行可能会识别出个人身份。设置为 `otlp`、`console` 或 `none` 以外的值时，服务器不会启动。

## 后续步骤

<CardGroup cols={2}>
  <Card title="升级自托管 Claude Managed Agents" icon="arrows-clockwise" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade">
    返回升级步骤。
  </Card>

  <Card title="自托管 Claude Managed Agents 故障排除" icon="tool" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting">
    修复卡住或失败的升级。
  </Card>
</CardGroup>
