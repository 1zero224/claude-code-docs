---
title: 升级自托管 Claude Managed Agents
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade
description: 将 Kubernetes 或 Docker Compose 上的自托管 Claude Managed Agents 部署从任何较早的发布版本升级到当前发布版本。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

## 谁需要升级

如果您运行的自托管 Claude Managed Agents 发布版本早于 0.20.0，请进行升级。您的发布版本号位于您安装时所用归档的名称中。您无需安装中间的发布版本。

请规划一个 “maintenance window”（维护窗口），因为在切换发布版本期间，您的服务器将不可用。

升级包括一次 “migration”（迁移），即对数据库 schema 的一项无法撤销的更改。要[回滚升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back)，您可能需要恢复备份，这会丢失该备份之后写入的所有内容。

补丁发布版本（仅第三位数字变化）不包含迁移。您可以跳过"从……升级"各部分和备份。在 Kubernetes 上，您还可以让服务器保持运行。

## 开始之前

在运行升级的机器上，您需要以下各项：

* **新发布版本的归档：** 每个发布版本都以 `.tar.gz` 文件形式提供。
* **`age`：** 备份命令使用 [`age` 加密工具](https://age-encryption.org)。请使用 1.4.0 或更高版本。
* **`pg_dump`（如果您在 Kubernetes 上部署）：** 请使用与您的数据库服务器相同的主版本（16 或更高版本），否则恢复可能会失败。检查它能否连接到您的数据库。默认安装将密码保存在 `cma-server-db` Secret 中。

## 准备新发布版本

在维护窗口之前，解压新发布版本，并为其提供一份您的设置副本。保留旧的归档、镜像和设置，以备回滚。

<Tabs>
  <Tab title="Kubernetes">
    1. 解压新归档。
    2. 从新归档[构建并推送镜像](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#build-and-push-the-images)。使用其发布版本号为镜像打标签。将旧的沙箱镜像保留在您的镜像仓库中，因为某些现有会话会继续使用它。
    3. 将您的服务器 values 文件（`cma-server-values.yaml`）和每个沙箱 values 文件（例如 `cma-values.yaml`）复制到新归档的顶层目录。
    4. 在每个副本的顶层设置 `release: 0.20.0`。否则，`helm upgrade` 会失败。
    5. 如果某个副本设置了 `image.tag`、`image.reference` 或 `image.references`，请将其指向新镜像。否则，即使 Helm 报告成功，旧镜像仍会继续运行。
    6. 如果您使用出口网关、您自己的沙箱镜像、Files API 或用于迁移的单独数据库角色，请按照[自定义部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#customized-deployments)操作。
  </Tab>

  <Tab title="Docker Compose">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    然后，准备文件：

    1. 将新归档放在一个永久目录中，因为新堆栈将从该目录运行。

    2. 如果您的 umask 比 `022` 更严格，请运行 `umask 022`。否则，新堆栈不会启动。

    3. 在旧堆栈运行期间，进入其 Compose 目录，即存放其 `docker-compose.yml` 的目录。

    4. 解压归档并将您的设置复制到新的 Compose 目录。将 `<directory>` 替换为第 1 步中的完整路径，将 `<archive>` 替换为不含 `.tar.gz` 的归档文件名：

       ```bash
       releases="<directory>"
       tar -xzf "$releases/<archive>.tar.gz" -C "$releases" &&
       sh "$releases/<archive>/compose/keep-names.sh" && cp .env compose.config.yaml "$releases/<archive>/compose/"
       ```

       `keep-names.sh` 脚本会在 `.env` 中记录您的数据库和卷名称，以便新堆栈找到您的数据。如果某条命令失败，请在编辑新文件之前[解决该错误](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#prepare-fails)。

    5. 如果您使用智能体身份或用于迁移的单独数据库角色，请按照[自定义部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#customized-deployments)操作。

    6. 将您添加到旧 Compose 目录中的任何其他文件复制过去。在您自己的 Compose 文件中，检查相对路径是否仍然有效。

    7. 如果您编辑过旧归档中的其他文件，请在新文件中重复这些编辑。复制旧文件会丢弃新发布版本的更改。
  </Tab>
</Tabs>

## 针对您的发布版本进行更改

从第一个"从……升级"部分开始，到您的发布版本对应的部分之后停止。除非某项另有说明，否则请在维护窗口之前操作，并且只编辑新发布版本的文件。旧发布版本在存在其不支持的设置时不会启动。

[服务器设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)位于服务器 values 文件中的 `server.config` 下（Kubernetes），或位于 `compose.config.yaml` 中（Docker Compose）。标有 Kubernetes 的项指的是 chart 值，这些值位于 `server.config` 之外。

对于不太常见的更改，请阅读新归档 `CHANGELOG.md` 中每个较新发布版本的条目。留意需要替换密钥的安全修复。请使用本页面的升级流程，而不是更新日志中的流程。

### 从 0.18.0 升级

<Warning>
  [动态工作流](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows)在 0.20.0 中默认开启。首次工作流运行后，您只能通过恢复备份来回滚，这会丢失之后的写入。在确定会保留 0.20.0 之前，请将 `workflows.enabled` 设为 `false`。
</Warning>

某些在 0.18.0 中有效的请求在 0.20.0 中会失败：

* **`web_fetch` 会拒绝某些 URL：** 它[仅获取来自特定来源的 URL](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools#considerations)。如果某个 URL 来自其他地方（例如系统提示），请在用户消息中发送它。

* **技能名称必须唯一：** 如果某个智能体及其子智能体具有两个 `name` 相同的不同技能，您将无法创建会话。请移除或重命名其中一个。

* **一个请求最多可以发送 50 个事件：** 更大的批次会返回 `400` 错误，因此请将其拆分。

* **从会话中移除 MCP 服务器需要两项更改：** 在同一次更新中移除 MCP 服务器及其工具集。否则，该更新会返回 `400` 错误，并且智能体会保留其访问权限。

* **`/cma-server/` 下的四个路由需要额外的 beta：** 将 `self-hosted-2026-12-01` 添加到每个此类请求的 `anthropic-beta` 标头中，而不是添加到客户端的默认设置中。如果您运行的是 0.17.0 或更早版本，请在升级之后添加。如果没有它，这些读取请求会返回 `400` 错误：

  * `sessions/{id}/sandbox`
  * `sessions/{id}/egress`
  * `environments/{id}/sandbox_options`
  * `admin/model_requests/{message_id}`

* **旧管理 CLI 的 `find-message` 命令会失败：** 请使用新归档中的 `cma-server-admin`。

回答工具调用的客户端可能需要更改：

* **重复的回答可能不会收到空闲事件：** 对于已关闭的调用，在您批准、拒绝或发送结果之后，不要等待 `session.status_idle`。

智能体的花费也可能更多：

* **获取的成本更高：** 每次 `web_fetch` 调用都会额外发起一次模型请求，由您的推理提供商计费。
* **MCP 工具的成本可能更高：** 每次模型请求最多可额外携带 256 KiB 的 MCP 工具输入 schema。超出上下文窗口的请求会结束会话，因此请[仅启用智能体所需的 MCP 工具](https://platform.claude.com/docs/zh-CN/managed-agents/mcp-connector#configure-which-mcp-tools-are-available)。
* **一次工作流运行最多可启动 1,000 个智能体：** `multiagent` 类型为 `multiagent_20261001` 的智能体可以在未被要求的情况下启动运行。如果您保持工作流开启，请[限制运行的花费](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows#limit-spend)。
* **轮次可以无限制地运行：** 调用沙箱工具或自定义工具的轮次不会在 500 次模型回复时停止。请为每个无人值守的会话设置[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets)。

检查以下安全风险：

* **冒充的主机可能收集您的数据库密码：** 检查每个使用密码的连接字符串是否包含 `sslmode=verify-full` 或 `require_auth=scram-sha-256`。后者仅在您的数据库和任何连接池程序都支持 SCRAM 身份验证时才有效。Compose 堆栈自身的字符串无需更改。
* **较早的发布版本可能暴露了机密：** [检查需要替换哪些机密](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#exposed-secrets)。
* **在 Kubernetes 上，沙箱可能能够通过 ping 向外发送数据：** 某些网络插件允许 ping 绕过网络策略，因此请[检查 ping 是否被阻止](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#check-pings)。

其余更改取决于您的设置：

| 如果您有 | 处理方法 |
| ----- | ----- |
| 事务模式下的 PgBouncer，包括 Azure 的内置 PgBouncer | 升级之前[更改服务器的连接方式](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#pgbouncer)，否则会话可能会永久结束。 |
| 您自己编写的数据库连接字符串 | [检查您的连接字符串](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#database-connections)中是否有会导致服务器无法启动的形式。 |
| 您自己的授权服务 | [更新其规则和您的设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#authorization-service)。否则，您的服务器不会启动，或者这些规则放行的范围会超出您的预期。 |
| 信任标头或智能体令牌中会话元数据的服务 | 只为您信任的人保留 `developer` 角色。在 0.20.0 中，`developer` 可以设置这些元数据来冒充他人。 |
| 您在 0.20.0 之前归档的 vault 或凭据 | 在升级之前或之后删除它们，否则其机密可能会留在您的数据库或密钥管理器中。 |
| 使用 [Git 仓库](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/git-repositories)的会话 | 检查谁可以提交，因为 0.20.0 会让智能体遵循仓库 `.claude/skills` 中的技能。 |
| 使用出口网关的沙箱代码 | 以小写形式书写主机名，否则其请求可能会被拒绝。 |
| `inference.headers`、导出的追踪或 `OTEL_LOGS_EXPORTER` | [检查您的标头和遥测](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#headers-and-telemetry)。否则，您的服务器可能不会启动、可能会导出其日志，或者其 MCP 和模型调用可能会被拒绝。 |
| 计划使用 `skills.store` 将技能保存在存储桶中 | 等到您确定会保留 0.20.0 之后再这样做。服务器使用该设置运行后，0.18.0 及更早版本无法在您的数据库上启动。 |
| 使用证书颁发机构非自签名的出口网关的 Kubernetes | 如果 cert-manager 之类的工具会写入该证书，请将该证书从该工具中永久移除。在[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)的第 3 步之后，[续订证书](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#renew-the-certificate)，这会创建一个自签名的颁发机构。否则，出口网关不会启动。 |
| 具有限制内存的配额或策略的 Kubernetes | 为每台服务器预留 6 GiB，否则它不会启动。如果要改为保留旧的内存和会话大小限制，请将 `server.resources.limits.memory` 设为 `4Gi`。 |
| [仍使用 `v1alpha1`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#choose-your-path) 的 Google Kubernetes Engine (GKE) 集群或沙箱 chart | [暂停集群升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#hold-upgrades)（集群升级可能会破坏沙箱），并针对您的 GKE 版本演练相关步骤。在 1.36.3-gke.1767000 或更高版本上，您将在[启动新发布版本](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#start-the-new-release)的第 3 步中运行这些步骤。在更早的版本上，请参阅[何时迁移到 `v1beta1`](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#move-to-v1beta1)。 |
| GKE 1.36.3-gke.1767000 或更高版本 | 使用 Helm 3 或 Helm 4.1.1 及更高版本。沙箱 chart 可能会拒绝 Helm 4.0.0 至 4.1.0。 |

如果您运行的是 0.18.0 或任何更高版本，请跳至[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)。

### 从 0.17.0 升级

<Warning>
  在 Kubernetes 上，如果 `dispatcher.retentionDays` 大于 `0`，0.17.0 及更早版本可能会删除会话仍需要的文件。升级之前，请将其设为 `0`，并将此更改应用到旧发布版本（如果您使用 Argo CD 或类似工具，请通过该工具应用）。
</Warning>

如果您在 Kubernetes 上暂停了某个智能体，请将 `dispatcher.retentionDays` 保持为 `0`，直到该智能体的会话再次运行。

0.17.0 之后的发布版本会改变您的智能体和客户端能做的事情：

* **自定义工具名称不能以 `ant__` 开头：** 具有此类工具的智能体无法启动会话。请在新的智能体版本中重命名该工具，并将协调者和客户端指向它。让客户端在现有会话结束之前同时处理两个名称。
* **技能版本必须一致：** 如果协调者及其子智能体对同一技能版本的写法不同，会话不会启动。即使是 `latest` 也不同于最新的版本号。请使用同一个值，并将协调者指向已更新的子智能体。
* **单点登录令牌过期 1 分钟后，事件流会关闭：** 轮次会继续，客户端不会收到错误。让客户端使用新令牌重新连接，并[列出过去的事件](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#list-past-events)以填补空缺。

存在以下任一设置时，新发布版本都不会启动：

| 如果您有 | 处理方法 |
| ----- | ----- |
| 通过 `default_role` 或 `*` 之类的组模式为所有人设置 `admin` | 只将 `admin` 授予指定的组。具有[较低角色](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#what-each-role-can-do)的调用方只能看到他们自己创建的内容。 |
| 以 `http://` 开头的 `issuer_url` | 按照[将颁发者迁移到 HTTPS 的步骤](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#issuer-https)操作。 |
| 以 `http://` 开头的密钥管理器地址 | 使用 `https://`，包括在 `AWS_ENDPOINT_URL` 之类的变量中。 |
| 示例服务器 API 密钥 `<pick-a-strong-server-api-key>` | [替换该示例密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#placeholder-key)，因为它是公开已知的。 |

其余更改取决于您的设置：

| 如果您有 | 处理方法 |
| ----- | ----- |
| 其他组织共用的颁发者，例如 Google 或 GitHub Actions | [限制谁能获得角色](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#shared-issuer)。否则，您的服务器可能不会启动，或者陌生人可能能够登录。 |
| 验证智能体令牌的服务 | [针对新声明更新其规则](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#agent-token-claims)。否则，基于 `sub` 的拒绝规则会放行令牌。 |
| 连接池程序或您自己编写的连接字符串 | [检查您的连接字符串](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#database-connections)中是否有会导致迁移或服务器停止的形式。 |
| 拒绝压缩请求的模型网关、代理或推理提供商 | 在 `compaction.summary_triggers` 下列出每个模型 ID，并为其设置相当于其上下文窗口 60% 的令牌数。否则，长会话会失败。 |
| 设置了 `egress.gateway.internalCIDRs` 的 Kubernetes | 删除 IPv6 条目，chart 会拒绝这些条目。检查出口网关在没有该列表的情况下能否访问 Kubernetes API、DNS 和您的服务器。 |
| 使用出口网关的 Kubernetes | 如果您传入 `--reuse-values`，或者您的沙箱 values 文件设置了更低的限制，请将 `egress.gateway.resources.limits.memory` 设为 `1Gi`。内存更少时，出口网关可能会耗尽内存并切断您的沙箱的网络连接。 |
| 在 `issuer_url`、vault 凭据或现有会话使用的 URL 中使用不含点的主机名（例如 `proxy`）的 Docker Compose | 该名称将无法解析。请保留它，因为令牌和凭据依赖于它。在 `docker-compose.yml` 中，在 `cma-server` 的 `extra_hosts` 下将其映射到对应地址。对任何 `cma-egress` 服务执行相同操作。 |
| 对外部主机使用任何其他不含点名称的 Docker Compose | 使用完全限定名称。 |

如果您运行的是 0.17.0，请跳至[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)。

### 从 0.16.0 升级

<Warning>
  在 Kubernetes 上，升级可能会永久删除已删除的会话或在恢复中丢失的会话的 `/workspace` 卷。在旧发布版本仍在运行时，请[复制您需要的任何文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#deleted-sessions-volumes)。
</Warning>

0.16.0 之后的发布版本需要在您的客户端中进行以下更改：

* **结果（outcomes）不可用：** `user.define_outcome` 事件会返回 `400` 错误，因此请在 `user.message` 中发送任务。请在升级之前让未完成的结果执行完毕，否则它们不会得到裁定。
* **10 分钟内没有事件时，事件流会关闭：** 客户端不会收到错误，而轮次可能仍在运行。让客户端重新连接并列出过去的事件。在它们做到之前，请调高 `limits.event_stream_idle_timeout`。
* **记忆存储 `access` 的数字含义互换：** 发送数字的客户端会在没有错误的情况下获得另一种权限。请改为发送 `read_only` 或 `read_write`。

其余更改取决于您的设置：

| 如果您有 | 处理方法 |
| ----- | ----- |
| 事件达数百兆字节的会话（10,000 个轮次约占 140 MB） | 将 `limits.max_event_read_bytes` 调高到超过该大小，并增加服务器内存，否则会话可能会永久结束。 |
| 使用 MCP 服务器的智能体 | 将 `mcp.max_result_bytes` 设为 `102400`，以保留对已存储结果的旧 100 KiB 限制。回滚后，更大的结果可能会永久结束其会话。当您确定会保留 0.20.0，并且服务器有足够内存处理最大 8 MiB 的结果时，再移除该设置。 |
| 在 Claude Opus 4.8 上使用快速模式，或在 Amazon Bedrock、Microsoft Foundry 或 `bedrock-invoke` 模型网关上对任何模型使用快速模式的智能体 | 更新它们以满足[快速模式的要求](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider/feature-support#fast-mode)。否则，现有智能体会在没有任何错误的情况下以标准速度运行，并且您无法保存使用快速模式的智能体，也无法使用快速模式覆盖会话的模型。 |
| 代理、带有路径规则的防火墙或模型网关 | 在升级或更改代理之前，按照[代理、防火墙和模型网关](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#proxies)操作。否则，请求可能会失败，会话可能会丢失文件。 |
| 服务器的 `ANTHROPIC_BASE_URL`、AWS 端点或凭据配置文件的 `base_url` 中主机之后有 `@` | 将其写为 `%40`，否则您的服务器不会启动。 |
| `issuer_url` 中主机之后有 `@` | 从您的身份提供商获取一个不含 `@` 的地址，否则您的服务器不会启动。 |
| 通过模型网关或 Amazon Bedrock 使用 `claude-opus-4-6` 或 `claude-opus-4-7` | 如果 128,000 个输出令牌的请求在那里被拒绝或限流，请在 `models.settings` 下为这些模型设置 `max_tokens: 64000`。 |
| 将 `egress.mode` 设为 `closed` 或 `gateway` 的 Kubernetes | [自行运行启动检查](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#test-an-address)，并关闭任何开放的路由。如果沙箱能够通过 IPv6 访问互联网，或能够访问节点级 DNS（例如 NodeLocal DNSCache），则不会启动。 |
| 在节点上预加载了镜像的 Kubernetes | 在每个沙箱 values 文件中将 `image.pullPolicy` 设为 `IfNotPresent`，否则沙箱不会启动。 |
| Docker Compose | 为每个会话的 `/workspace` 预留磁盘空间，它在空闲状态下通常会保留 7 天。要缩短该时间，请在 `.env` 中将 `CMA_SANDBOX_WORKSPACE_KEEP` 设为 `3d` 之类的值。 |

如果您运行的是 0.16.0，请跳至[停止正在运行的工作](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#run-the-upgrade)。

### 从 0.15.0 或更早版本升级

0.15.0 之后的发布版本使用不同的名称和默认值：

* **`cma-onprem` 变为 `cma-server`：** 更新引用某条命令或某个 SDK 辅助包的脚本、导入和告警。
* **在 Kubernetes 上，`helm upgrade` 需要 `earlierNames`：** 在服务器 values 文件中，如果服务器的 Deployment 名为 `cma-onprem`，请将其设为 `true`；如果名为 `cma-server`，请设为 `false`。在以后的升级中保留该设置。设为 `true` 时，请在命令中使用[较早的对象名称](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#object-names)。

其他更改取决于您的设置：

| 如果您有 | 处理方法 |
| ----- | ----- |
| `inference.attribution` 或 `CMA_INFERENCE__ATTRIBUTION` | 将其删除，否则您的服务器不会启动。对 Claude API 的每次模型调用都会[包含会话、智能体和环境 ID](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-data-and-access#what-the-server-sends-to-its-inference-provider)。 |
| 设置了 `egress.mode: gateway` 的 Kubernetes | 在沙箱 values 文件中[指明服务器的 Service](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#gateway-services)，否则 `helm upgrade` 会失败。 |
| 智能体会留下进程运行的 Kubernetes | 在每个沙箱 values 文件中将 `sandbox.idleTimeout` 设为旧默认值 `30m`。否则，空闲沙箱及其进程会在约 5 分钟后结束。 |
| 使用您自己的 Compose 文件或挂载文件的 Docker Compose | 更新[早期的 Compose 路径](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#compose-paths)，否则新堆栈找不到您的文件。 |

如果您运行的是 0.14.0 或更早版本，以下更改同样适用：

* **您的服务器需要加密密钥才能启动：** 设置 `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY`，它是[数据库设置](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#database)之一。如果您之前没有加密密钥，则在升级后运行 `cma-server reseal` 之前，已存储的凭据无法使用。
* **Web 工具默认关闭：** 如果智能体使用 `web_search` 或 `web_fetch`，请[开启 Web 工具](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools#turn-on-web-tools)。否则，指定了其中任一工具并保持该工具开启的智能体无法启动会话。其他智能体则会在没有任何错误的情况下失去这些工具。
* **在 0.14.0 中单独暂停的会话可能会再次运行：** 要使某个会话保持停止，请在升级之前[暂停其智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent)。这会停止该智能体的所有会话。
* **在 Kubernetes 上，`helm upgrade` 需要 `egress.mode`：** 在每个沙箱 values 文件中设置它。要保留旧的默认值，请将 `publicInternet` 与 `egress.clusterCIDRs` 和 `egress.cmaServer` 一起使用，如[在 Kubernetes 上部署](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#install-the-stack)中所示。
* **在 Docker Compose 上，端口 8400 仅在 `127.0.0.1` 上监听：** 要为远程客户端提供服务，请在 Docker 主机上放置一个 TLS 代理。

如果您的发布版本早于 0.13.0，还请遵循 0.13.0 归档中的 `CHANGELOG.md`。

## 停止正在运行的工作

您的维护窗口从此处开始。请在服务器仍在运行时停止沙箱，否则沙箱会丢失尚未保存的任何[记忆存储](https://platform.claude.com/docs/zh-CN/managed-agents/memory)文件。

<Tabs>
  <Tab title="Kubernetes">
    如果您的部署由 Argo CD 等工具管理，请关闭其自动同步，否则它可能会撤销您的更改，并重新启动您停止的内容。请保持关闭状态，直到所有内容重新运行，并且该工具的源与您部署的内容一致。

    将 `$server` 设置为您服务器的 Deployment 的名称：

    ```bash
    server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
    echo "$server"
    ```

    如果输出为空，请检查 `kubectl` 是否指向正确的集群。

    然后，让会话完成并停止旧发布版本：

    1. 停止客户端发送消息。在[指向您服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)的第二个终端中运行 `ant beta:sessions list --status running`，直到没有会话在运行。如果某个会话未完成，请[中断智能体](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#interrupt-the-agent)。

    2. 如果您在沙箱 chart 之外运行 worker，请[正常停止它们的每个会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-operations#stop-a-session-gracefully)。将这些请求发送到您的服务器，而不是 `api.anthropic.com`。等待直到没有工作项处于 `stopping` 状态。

    3. 在第一个终端中，停止负责管理沙箱的 dispatcher，并结束沙箱 pod。对每个环境重复此操作，仅更改 `-n` 之后的命名空间：

       ```bash
       kubectl -n cma scale deployment cma-dispatcher --replicas=0
       kubectl -n cma wait --for=delete pod -l anthropic.com/role=dispatcher \
         --field-selector=status.phase=Running --timeout=2m
       kubectl -n cma delete pod -l anthropic.com/role=sandbox
       ```

    4. 停止您的服务器：

       ```bash
       kubectl -n cma-server scale deployment/$server --replicas=0
       kubectl -n cma-server wait --for=delete pod -l anthropic.com/role=server --timeout=90s
       ```
  </Tab>

  <Tab title="Docker Compose">
    设置您运行 Compose 命令的终端：

    * 运行 `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`。否则，Compose 会将它们的值传递给您的服务器，而服务器会使用这些值进行模型调用。
    * 如果您的堆栈使用了额外的 Compose 文件，请在 `COMPOSE_FILE` 中列出每个文件，包括 `docker-compose.yml` 以及任何 `docker-compose.override.yml`。例如，运行 `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`。
    * 如果您的堆栈有自定义项目名称，请将其导出为 `COMPOSE_PROJECT_NAME`。

    然后，让会话完成并停止沙箱：

    1. 停止客户端发送消息。在[指向您服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#point-your-client-at-your-server)的第二个终端中运行 `ant beta:sessions list --status running`，直到没有会话在运行。如果某个会话未完成，请[中断智能体](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming#interrupt-the-agent)。

    2. 如果您在堆栈之外运行 worker，请[正常停止它们的每个会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-operations#stop-a-session-gracefully)。将这些请求发送到您的服务器，而不是 `api.anthropic.com`。等待直到没有工作项处于 `stopping` 状态。

    3. 让空闲的沙箱保存其记忆存储文件。等待比旧 `.env` 中的 `CMA_SANDBOX_MAX_IDLE` 多 1 分钟的时间。默认情况下，需要等待 2 分钟。

    4. 在第一个终端中，进入旧的 Compose 目录并运行 `docker compose stop sandbox`。如果您使用出口网关，请在该命令中添加 `cma-egress`。

    让堆栈的其余部分保持运行，因为备份需要其数据库。
  </Tab>
</Tabs>

## 备份数据库

数据库转储以明文形式保存所有会话历史记录，因此您需要使用备份密钥对其进行加密。如果您还没有备份密钥，请创建一个：

```bash
age-keygen -o cma-backup.agekey
age-keygen -y cma-backup.agekey > cma-backup.agepub
```

将私钥 `cma-backup.agekey` 与备份分开存放。没有它就无法恢复。将公钥 `cma-backup.agepub` 保存在当前目录中。

然后，使用一个未被占用的文件名进行备份，因为 `age` 会覆盖现有文件。

<Tabs>
  <Tab title="Kubernetes">
    从服务器 values 文件中的 `migrate.database.url` 获取连接字符串。如果未设置该项，请使用 `database.url`。省略任何密码，因为该命令会提示输入密码。将任何证书路径指向本机上的副本。

    将 `<old-version>` 替换为旧发布版本号，然后运行以下命令：

    ```bash
    set -o pipefail
    PGSSLMODE=require pg_dump -d '<connection-string>' -Fc \
      | age -r "$(cat cma-backup.agepub)" -o cma_server-<old-version>.dump.age
    ```
  </Tab>

  <Tab title="Docker Compose">
    在旧的 Compose 目录中运行以下命令。将 `<old-version>` 替换为旧发布版本号，并保持其中的变量不变：

    ```bash
    set -o pipefail
    docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
      | age -r "$(cat cma-backup.agepub)" -o cma_server-<old-version>.dump.age
    ```
  </Tab>
</Tabs>

如果出现任何错误，则该备份不可用。请修复原因并重新进行备份，然后再继续。要确认备份能够加载，您可以[测试备份](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/restore-a-backup#test-a-backup)。

如果您曾因加密密钥可能已泄露而轮换过它，请现在[替换签名密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#exposed-secrets)。

## 启动新发布版本

新发布版本会迁移数据库，然后启动您的服务器。

<Tabs>
  <Tab title="Kubernetes">
    1. 在您的数据库中，检查 `pg_stat_activity` 是否没有显示长时间运行的查询或事务。两者中的任何一个都可能阻塞迁移。

    2. 在新归档的顶层目录中升级服务器 chart。如果您的数据库大于几 GB，请添加 `--timeout 30m`，以便 Helm 等待迁移完成。

       如果您使用 autoscaling（自动扩缩），常规的 `helm upgrade` 不会启动已停止的服务器。要启动它们，请按照[自动扩缩的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade/special-cases#autoscaling)中的两个步骤操作。

       ```bash
       helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
       ```

    3. 该命令成功后，升级沙箱 chart，这会重新启动 dispatcher。

       在沙箱使用 `v1alpha1` API 的 GKE 1.36.3-gke.1767000 或更高版本上，请按照[适用于您 GKE 版本的步骤](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#choose-your-path)操作。在任何其他集群上，请对每个环境使用其 Helm release 名称、命名空间和沙箱 values 文件运行以下命令：

       ```bash
       helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
       ```

    4. 如果您通过 `kubectl port-forward` 访问服务器，请重新启动该命令。
  </Tab>

  <Tab title="Docker Compose">
    <Warning>
      不要向 `docker compose down` 添加 `-v`。该选项会删除您的数据库。
    </Warning>

    要切换堆栈，请将 `<new-directory>` 替换为新归档 `compose` 目录的完整路径，然后运行以下命令：

    1. 在旧的 Compose 目录中，检查新的 `.env` 是否存在，并停止旧堆栈：

       ```bash
       ls "<new-directory>/.env" && docker compose down
       ```

    2. 构建并启动新堆栈。该命令会等待直到您的服务器处于健康状态：

       ```bash
       cd "<new-directory>" && docker compose up --build -d
       ```
  </Tab>
</Tabs>

## 检查结果

[启动会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#start-a-session)并让智能体运行一条命令。如果该命令成功运行，您的客户端就可以再次发送消息。然后，完成所有需要等到升级后才能进行的更改，例如替换已暴露的机密。

在 Docker Compose 上，旧目录和新目录控制的是同一个堆栈，因此在其中任一目录中运行 `docker compose down -v` 都会删除您的数据库。

如果新发布版本未启动或该命令未运行，请[排查升级问题](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#upgrades)。如果您无法修复原因，请[回滚升级](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/roll-back)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="与托管服务之间的差异" icon="arrows-left-right" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/differences">
    了解哪些功能在您的服务器上以不同方式运行。
  </Card>
</CardGroup>
