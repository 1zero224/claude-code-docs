---
title: 自托管 Claude Managed Agents 中的沙箱文件和时间限制
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/sandbox-files
description: 在会话中移入和移出文件，了解文件的保留时长，并为沙箱的 1 小时限制做好准备。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

智能体将其文件保存在其沙箱的工作目录中。在 Kubernetes 和 Docker Compose 上，该目录为 `/workspace`。

## 移入和移出数据

没有 API 提供对工作目录的访问，因此移动文件的方式取决于运行您沙箱的对象。

| 沙箱 | 移入文件 | 移出文件 |
| ----- | ----- | ----- |
| Kubernetes 或 Docker Compose | 将 [Git 仓库](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/git-repositories)附加到会话。 | 让智能体上传文件或运行 `git push`。 |
| 您启动的 worker | 在发送消息之前将文件放入工作目录。 | 之后从该目录读取文件。 |
| 您为每个会话启动的容器 | 将[会话的文件暂存](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-per-session#stage-files-for-a-session)到一个目录中，并将其挂载为工作目录。 | 在容器退出后收集文件。 |

在 Kubernetes 和 Docker Compose 上，您还可以[使用 Files API](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#what-works) 将文件附加到会话并下载其输出。

## 文件的保留时长

在 Kubernetes 和 Docker Compose 上，每个会话都有自己的 `/workspace` 卷。沙箱会在其会话空闲时停止，下一个沙箱会找到相同的文件。

<Tabs>
  <Tab title="Docker Compose">
    在以下情况下，该堆栈会删除卷及其中的所有文件：

    | 会话 | 卷删除时间 |
    | ----- | ----- |
    | 已归档 | 约 1 小时内 |
    | 已删除 | 约 2 小时内 |
    | 空闲且没有等待中的工具调用 | 最后一轮之后 7 天 |
    | 因故障而结束，即使您将其归档 | 最后一轮之后 7 天 |

    正在[等待您的客户端或 worker](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#send-a-message-and-read-the-reply) 响应工具调用的会话，在等待期间会一直保留其卷。

    在没有卷的情况下继续的会话会获得其仓库的新克隆，但不会获得其他任何文件。

    `.env` 中的两个变量控制空闲时间：

    * **`CMA_SANDBOX_WORKSPACE_KEEP`：** 设置空闲会话保留其卷的时长。使用天或小时，例如 `30d` 或 `12h`。
    * **`CMA_SANDBOX_MAX_IDLE`：** 设置沙箱在一轮之后保持运行的时长。默认值为 1 分钟。
  </Tab>

  <Tab title="Kubernetes">
    卷会一直保留，直到其会话结束或超过您设置的空闲限制。要删除卷或设置该限制，请按照[释放会话的卷](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#free-a-sessions-volume)操作。
  </Tab>
</Tabs>

删除会话会丢失其沙箱尚未保存的任何[对记忆存储的更改](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-memory#how-the-worker-handles-memory)。[先归档会话](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#archive-before-deleting)可以让沙箱有时间保存这些更改。

## Docker Compose 上的磁盘空间

会话卷与数据库共享磁盘且没有大小限制，因此它们可能会占满磁盘并导致数据库停止。请监控该磁盘，并[在空间不足时释放空间](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#low-disk-space)。`docker system df -v` 命令会显示每个卷的大小。

<Warning>
  切勿在 Docker 主机上运行 `docker volume prune --all`。它会删除仍在使用且正处于两个轮次之间的会话的文件。
</Warning>

## 1 小时限制

在 Kubernetes 和 Docker Compose 上，沙箱会在大约 1 小时后停止，即使正处于某一轮次中途。没有任何设置可以更改此限制。该轮次会在新的沙箱中继续，您的客户端不会收到关于此切换的事件。

在 Docker Compose 上，新沙箱通常在约 2 分钟内启动，在 Kubernetes 上则在约 6 分钟内启动。只有智能体的部分工作会被保留：

| 工作 | 在新沙箱中 |
| ----- | ----- |
| `/workspace` 中的文件 | 保留，包括被中断的工具调用留下的任何文件 |
| `/tmp` 中的文件 | 丢失 |
| 对记忆存储的未保存更改 | 丢失 |
| 后台命令 | 不会重新启动 |
| 被中断的工具调用 | 从头重新运行，或者如果您的客户端已批准它，则返回错误 |

在较长的轮次中，让智能体边工作边上传或推送其成果。避免使用运行两次会造成危害的命令。
