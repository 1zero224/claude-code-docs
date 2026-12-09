---
title: 在数据库恢复过程中保持暂停
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/keep-a-pause-through-a-database-restore
description: 了解在恢复自托管 Claude Managed Agents 服务器的数据库时，如何让智能体保持暂停状态。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

恢复会撤销备份之后的每一次暂停、强制停止、归档和删除。在您重复这些操作之前，请阻止沙箱启动。

本页涵盖的版本与[在您的服务器上暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#pause-the-agent)相同。

## 开始之前

您需要管理员凭据和一个终端，其设置方式与[暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#before-you-begin)相同。

## 保持暂停状态

以下步骤会恢复您的备份，并在任何沙箱启动之前再次暂停智能体：

<Steps>
  <Step title="停止启动工作的组件，并列出已暂停的智能体">
    在恢复之前，停止您自己的 worker、调用服务器的应用程序以及启动沙箱的组件。在 Docker Compose 上，停止 `sandbox` 服务。在 Kubernetes 上，将每个 `cma-dispatcher` Deployment 缩容到 0。Pod 会继续运行，因此请[停止每个](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox)您怀疑的沙箱。

    最后，以管理员身份在您的服务器上读取 [`GET /v1/agents?include_archived=true`](https://platform.claude.com/docs/zh-CN/api/beta/agents/list) 的每一页，并记下每个带有 `status` 的智能体。如果没有服务器在运行，请先按第 4 步启动新版本的服务器。如果它们无法启动，请等到第 5 步再读取列表。
  </Step>

  <Step title="撤销不能等待的凭据">
    如果智能体即使在几分钟内也不得使用某个 vault 凭据，请在颁发该凭据的服务处将其撤销。[未完成的轮次](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#end-unfinished-turns)可能会在服务器启动后立即重新开始，并发起其模型和 MCP 调用。
  </Step>

  <Step title="恢复备份">
    按照[在 Kubernetes 上恢复备份](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#restore-the-backup-on-kubernetes)或[在 Docker Compose 上恢复备份](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#restore-the-backup-on-docker-compose)操作，直到到达启动旧版本的步骤。在 Kubernetes 上，请在即将停止服务器时再读取一次智能体列表。

    请阅读启动旧版本的步骤，但暂时不要运行其命令，因为它们也会启动沙箱。本页的第 4 步和第 8 步说明了要启动哪些组件。
  </Step>

  <Step title="仅启动服务器">
    恢复之后，仅启动服务器：

    * **Docker Compose：** 如果您替换了服务器 API 密钥，请先在您要启动的版本的 `.env` 文件中将 `CMA_SERVER__API_KEY` 设置为新密钥。否则，旧密钥会再次生效。然后，启动 `cma-server` 服务，而不是整个栈。Compose 会将 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` 和 `ANTHROPIC_BASE_URL` 传递给该服务，因此请使用未设置这些变量的终端。如果您为该栈导出了 `COMPOSE_FILE`，也请在那里导出它。如果您使用 `docker-compose.scale.yml`，还要启动其负载均衡器 `lb`。
    * **Kubernetes：** 仅对服务器 chart 运行 `helm upgrade`。跳过针对沙箱 chart 的第二条命令，即使升级页面中的某个步骤或[如果密钥检查失败](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#if-the-key-check-fails)要求运行它。
  </Step>

  <Step title="再次暂停智能体">
    以管理员身份[再次暂停智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#pause-the-agent)。

    * **您在第 1 步读取了列表：** 暂停您记下的每个智能体。
    * **您无法读取列表：** 现在读取它，并记下每个带有 `status` 的智能体。该列表缺少备份之后的暂停，因此请暂停每个智能体，包括已归档的智能体。之后，只有在您确定某个未记下的智能体在恢复之前没有被暂停时，才[取消暂停该智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#unpause-the-agent)。

    然后，在这两种情况下，都要[重复每一次强制停止](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/stop-a-sandbox#stop-a-sandbox)，并[再次撤销密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/upgrade#after-a-restore)。归档在备份之后结束的每个会话，并再次删除您已删除的每个会话。

    `running` 会话会拒绝这两种操作，而带有排队消息的 `idle` 会话可能会拒绝归档。请暂停其智能体，并在智能体处于 `paused` 状态时重试。如果您改为中断该会话，智能体可能会再次回复排队的消息。如果您在第 1 步读取了列表，且既没有记下也没有归档该智能体，请在最后一次归档和删除之后[取消暂停该智能体](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#unpause-the-agent)。

    在第 8 步之前，不要启动应用程序或 worker。
  </Step>

  <Step title="复制文件">
    [复制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#files-in-workspace)您刚刚归档的会话以及比备份更新的会话的 `/workspace` 文件。沙箱启动后，它们会丢失这些文件。
  </Step>

  <Step title="保护卷">
    如果您设置过，请记下 `.env` 中 `CMA_SANDBOX_WORKSPACE_KEEP` 的常用值，或每个沙箱 values 文件中 `dispatcher.retentionDays` 的常用值。以下情况会改变您要记下的内容：

    * 如果您正在回滚，旧版本的文件可能缺少该设置，或包含较旧的值。因此，请在较新版本的 `.env` 中读取它，或对沙箱 chart 的每个 release 运行 `helm get values <release> --namespace <namespace>`。
    * 如果您读到的是临时的 `0`（例如用于暂停、回滚或恢复的值），请记下在此之前的值。
    * 如果找不到该值，请记下 `0`，除非您确定没有人设置过该值。

    然后，在您要启动的版本的文件中将该值设置为 `0`，即使这些文件中没有该行。否则，空闲会话可能在启动时丢失 `/workspace`。

    如果您在终端中导出了该变量，它会优先于 `.env`，因此请改为记下该值，并在第 4 步的终端中取消设置它。
  </Step>

  <Step title="启动其余所有组件">
    重新启动您的应用程序和 worker，并以应用该值的方式启动沙箱：

    * **Docker Compose：** 在第 4 步的终端中运行 `docker compose up --build -d`。`docker compose start` 会保留旧值。
    * **Kubernetes：** 对沙箱 chart 的每个 release 运行 `helm upgrade`，这会启动其 dispatcher。如果该命令仅因 `.spec.replicas` 上的冲突而停止，请添加 `--force-conflicts` 重新运行。不要先扩容 dispatcher，也不要使用 `helm rollback`，它可能会再次提高该值。
  </Step>

  <Step title="完成恢复">
    返回恢复步骤，并从“删除您搁置的数据库”继续。
  </Step>

  <Step title="稍后将该值改回">
    仅在自恢复以来已经过了[您的常用限制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#files-in-workspace)之后，才将该值改回。在 0.17.x 或更早版本上，还需等到您升级之后。空闲时间更长的会话随后会丢失 `/workspace`，因此请先为您取消暂停的会话[重置空闲时间](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent#files-in-workspace)。

    然后，在届时运行的版本的文件中，设置您在第 7 步记下的每个值。如果您没有记下任何值，请从 `.env` 中删除该设置，以便应用默认值。在 Kubernetes 上，`0` 是默认值，因此保持不变即可。

    应用更改：

    * **Docker Compose：** 应用该值会停止正在运行的沙箱。请在该版本的 Compose 目录中、在未设置 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_BASE_URL` 和 `CMA_SANDBOX_WORKSPACE_KEEP` 的终端中操作。如果您为该栈导出了 `COMPOSE_FILE`，也请在那里导出它。然后，运行 `docker compose up --build -d`。
    * **Kubernetes：** 在该版本归档的顶层目录中，使用该版本的 values 文件为沙箱 chart 运行 `helm upgrade`，如第 8 步所示。
  </Step>
</Steps>
