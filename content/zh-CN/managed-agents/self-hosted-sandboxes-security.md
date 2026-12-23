---
title: 安全模型
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-security
description: 自托管沙箱环境的责任共担模型。
featureMetadata:
  topic:
    title: Managed Agents
    url: https://platform.claude.com/docs/en/managed-agents/overview
  status: beta
  betaHeader: managed-agents-2026-04-01
  zdr:
    eligibility: not-eligible
    note: 不具备 ZDR 资格，但 Legacy ZDR 下的自托管 Managed Agents 除外。会话是有状态的资源；对话记录会一直保留，直到您将其删除。
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed):
      availability: beta
      note: 您需要自行编写 worker，由其调用 环境工作端点。
---

在所有环境中，Anthropic 负责保护由其运营的部分：会话和工作队列的完整性、多租户隔离以及智能体上下文最小化。当您自托管沙箱时，以下责任由您承担。

## 您负责的部分

* **沙箱镜像质量和运行时加固。** Anthropic 不会检查或验证您的沙箱镜像。请遵循最佳实践，例如移除不必要的 Linux capabilities（能力）、以非 root 用户运行，以及使用只读根文件系统。

* **网络出站控制。** 您的沙箱的网络访问由您的 VPC 和防火墙规则决定。如果没有出站限制，被攻陷的工具执行可以访问任意外部主机。请将出站流量限制为仅您的工具所需的端点。

* **服务密钥的存储和轮换。** 环境服务密钥（`ANTHROPIC_ENVIRONMENT_KEY`）授权轮询您环境的工作队列并将结果提交回会话。请将其存储在密钥管理器中，而不是环境文件或沙箱镜像中。如果您怀疑密钥已泄露，请立即轮换。

* **不受信任工作负载的隔离。** 环境服务密钥的作用范围限定于单个环境的工作队列。如果您在沙箱内运行不受信任的代码，请考虑为每个信任边界配置单独的工作区和环境。这样，每个密钥只能访问一个信任边界（例如一个用户）的会话，而不是共享环境中的所有会话。在云平台上，请参阅[云平台上的 worker 凭据](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-security#worker-credentials-on-cloud-platforms)。

* **每会话凭据。** 您的 worker 认领的每个工作项都可以携带一个每会话的 `secret` (csharp, go: `Secret`)，worker 会用它代替环境服务密钥。访问[记忆存储](https://platform.claude.com/docs/zh-CN/managed-agents/memory)需要使用 `secret` (csharp, go: `Secret`)：记忆存储端点会拒绝环境服务密钥（请参阅[转发工作项的机密](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-per-session#forward-the-work-items-secret)）。请仅将 `secret` (csharp, go: `Secret`) 传入为该会话提供服务的沙箱，不要将其放入镜像和共享卷中，并且切勿将其写入日志。

* **工具执行的影响范围。** 工具在您的沙箱内以您的进程所拥有的任何权限运行。请对进程用户应用最小权限原则，并仅挂载您的工具所需的目录。

* **日志保留和会话内容。** 对话内容和工具输出会经过您的 worker 并保留在您的环境中。您有责任根据您自己的策略保留、脱敏或删除这些数据。一旦会话内容交付，Anthropic 无法了解您的 worker 如何处理这些内容。

* **记忆存储内容。** [记忆存储](https://platform.claude.com/docs/zh-CN/managed-agents/memory)（包括其版本历史）由 Anthropic 托管。当会话挂载记忆存储时，worker 会在为该会话提供服务期间于您沙箱中的 `/mnt/memory/` 下保留一份工作副本，并将更改同步回去。worker 在处理完该会话时会删除该副本（请参阅 [worker 如何处理记忆](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-memory#how-the-worker-handles-memory)）。如果 worker 在未执行清理流程的情况下退出，副本就会被遗留下来。清理遗留副本、该路径的权限，以及共享文件系统的会话之间的隔离，均由您负责。

* **只读记忆存储。** 以 `read_only` 访问权限附加的存储受到的保护是防止上传，而不是防止本地修改。

  * **会被阻止的操作：** worker 的 `write` 和 `edit` 工具会拒绝在该存储的目录下写入。worker 不会从该目录上传任何内容。记忆存储端点会拒绝使用会话的 `secret` (csharp, go: `Secret`) 向该存储写入的请求。
  * **不会被阻止的操作：** 智能体通过 `bash` 工具运行的命令可以更改本地副本。您从沙箱提供的[自定义工具](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-custom-tools)或 MCP 服务器也可以，它们以 worker 的权限运行。
  * **被更改的文件会怎样：** 在 worker 为该会话提供服务期间，后续的工具调用都会读取被更改的文件。worker 不会自行恢复该文件。如果在此期间该文件在存储中有了新版本，worker 的下一次同步会用该版本覆盖本地文件。
  * **如何同时防止本地更改：** 为该智能体禁用 `bash` 工具，并且不要为其提供任何会写入沙箱文件系统的自定义工具或 MCP 服务器。

## Anthropic 无法为您做的事情

* **知道您的密钥已泄露。** Anthropic 可以检测异常的使用模式，但无法知道您的密钥已被泄露。如果您怀疑 `ANTHROPIC_ENVIRONMENT_KEY` 已泄露，请立即撤销它并生成替换密钥。撤销会在每次请求时进行验证，因此它会在 worker 的下一次调用时生效。
* **验证您的 worker 构建。** Anthropic 不会检查您的沙箱镜像或运行时。您镜像中的供应链攻陷无法从 Anthropic 一侧检测到。
* **隔离您沙箱内的工具。** Anthropic 的安全边界止于沙箱。在该边界内如何将各个工具执行相互隔离完全由您负责。
* **针对 worker 主机上的代码强制执行权限策略。** [权限策略](https://platform.claude.com/docs/zh-CN/managed-agents/permission-policies)决定模型对工具的调用是否运行。它无法阻止同一主机上的代码直接访问自定义工具的代码或凭据。这类代码包括智能体运行的 `bash` 命令。请从沙箱无法访问的进程中提供需要 `always_ask` 或 `auto` 的自定义工具。
* **在您的环境中强制执行数据保留。** 一旦会话内容到达您的 worker，它就超出了 Anthropic 的数据生命周期控制范围。

## 云平台上的 worker 凭据

如果您通过云平台使用 Managed Agents，您的 worker 将使用该平台的凭据进行身份验证，而不是使用环境服务密钥。请参阅[云平台上的工作进程身份验证](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes#worker-authentication-on-cloud-platforms)。

在每个云平台上，请在无法访问 worker 的云凭据或云元数据服务器的位置运行工具调用。

在 Claude Models on Google Cloud (Anthropic managed) 上，请将不受信任的工作负载彼此分开。worker 的 IAM 角色适用于该 Google Cloud 项目中的每个工作区。该项目中的单独工作区并不会限制 worker 可以访问的范围。请为每个不受信任的工作负载使用单独的项目。请参阅[在云平台上的访问](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#access-on-cloud-platforms)。
