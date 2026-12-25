---
title: 与托管服务之间的差异
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/differences
description: 了解哪些功能仅自托管 Claude Managed Agents 具备、哪些托管功能自托管 Claude Managed Agents 不具备、哪些功能的行为不同，以及哪些功能需要先进行服务器设置。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

自托管 Claude Managed Agents 服务器使用与[托管服务](https://platform.claude.com/docs/zh-CN/managed-agents/overview)相同的路由、事件流和错误格式，因此 SDK 可同时用于两者。在将应用程序迁移到您的服务器之前，请对照以下主要差异进行检查。

Web 工具和快速模式等功能还[取决于您的推理提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider/feature-support)。

## 不可用的功能

| 功能 | 在您的服务器上 | 替代做法 |
| ----- | ----- | ----- |
| [云环境](https://platform.claude.com/docs/zh-CN/managed-agents/environments) | 创建云环境会返回 `400` 错误。 | 创建一个 `self_hosted` 环境，并为其[部署 worker](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-workers)。 |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) 以及 Managed Agents 之外的其他 API | 请求会返回 `404` 错误。 | 使用第二个调用 Claude API 或您的推理提供商的 SDK 客户端。 |
| [Webhook 通知](https://platform.claude.com/docs/zh-CN/managed-agents/webhooks) | 不会发送任何 webhook。 | 通过[事件流](https://platform.claude.com/docs/zh-CN/managed-agents/events-and-streaming)跟踪会话，并让 worker 轮询工作。 |
| [会话结果](https://platform.claude.com/docs/zh-CN/managed-agents/define-outcomes) | 定义结果会返回 `400` 错误。 | 在 `user.message` 事件中描述任务。 |
| [预构建技能](https://platform.claude.com/docs/zh-CN/managed-agents/skills)（`docx`、`pdf`、`pptx` 和 `xlsx`） | 引用其中任一技能的智能体会被拒绝。 | 将[技能的源代码](https://github.com/anthropics/skills)作为[自定义技能](https://platform.claude.com/docs/zh-CN/managed-agents/skills#create-a-custom-skill)上传。 |
| 由 Anthropic 签署的[工作负载授权许可](https://platform.claude.com/docs/zh-CN/managed-agents/workload-authorization-grants) | 您的服务器是其自身的令牌颁发者。 | 让您的服务器[为每个智能体签署令牌](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#agent-identity)。 |
| [梦境](https://platform.claude.com/docs/zh-CN/managed-agents/dreams) | 请求会返回 `404` 错误。 | 从您的客户端中移除这些调用。 |

## 需要服务器设置的功能

安装服务器后，以下功能处于关闭状态。请在创建应用程序的智能体之前，设置应用程序所使用的功能。

| 功能 | 在您设置之前 |
| ----- | ----- |
| [MCP 服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers) | 您无法保存引用 MCP 服务器的智能体。 |
| [Git 仓库](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/git-repositories) | 您无法创建带有 `github_repository` 资源的会话。 |
| [Web 工具](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/web-tools) | 使用默认工具集的智能体会在没有 Web 工具的情况下运行，并且您不会收到任何错误。您无法保存引用某个 Web 工具并保持该工具开启的智能体。 |
| [环境变量凭据](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#environment-variable-credentials) | 您无法创建 `environment_variable` 凭据。 |
| [Files API](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files) | 您无法上传文件。即使完成设置后，客户端也无法下载已上传的文件，并且[您自行启动的 worker 不会获得文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#what-works)。在 Kubernetes 上，只有在您还[开启复制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/files#copy-on-kubernetes)之后，沙箱才会获得文件。 |

## 行为不同的功能

### 资源和 worker

您的服务器拥有自己的数据库和 worker：

* **您的服务器初始为空：** 您无法从托管服务导入资源或过去的会话。请重新创建您的智能体、技能、vault 凭据和记忆存储，并更新客户端中的 ID。
* **资源不会显示在 Claude Console 中：** 请在[您服务器上的控制台](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/console)中查看它们。
* **现有 worker 需要重新配置：** 如果您已经在托管服务上运行自托管沙箱，可以[将相同的 worker 指向您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api#move-workers-from-the-hosted-service)。
* **即使没有 worker，会话也会启动：** [会话会停滞](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#session-stalls)在第一个需要 worker 的调用处，且不会报错，因此请为每个环境保持一个 worker 进行轮询。MCP 和 Web 工具不需要 worker。

### 会话和事件

请检查发送事件和监控会话的代码是否存在以下差异：

* **每个工具确认都需要单独的请求：** 如果您将 `user.tool_confirmation` 事件与另一个确认、一条消息或一个工具结果一起发送，您的服务器会返回 `400` 错误。此限制不适用于带有异步工具的会话。
* **重试期间会话保持为 `running`：** `rescheduling` 状态永远不会出现，因此按该状态筛选不会返回任何结果。请改为关注 `retry_status` (java, php: `retryStatus`; csharp, go: `RetryStatus`) 类型为 `retrying` 的 `session.error` 事件。
* **智能体可能被暂停：** 当[智能体被暂停](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/pause-an-agent)时，其未结束会话的 `status` (csharp, go: `Status`) 是一个对象，而不是字符串。新会话、消息和工具确认会返回 `400` 错误。
* **列表请求在负载较高时可能超时：** 您的服务器会将请求保持最多 60 秒，然后返回 `529` 错误。请在 `retry-after-ms` 标头中指定的时间之后重试。要降低负载，请请求更小的分页，或减少同时发送的请求数量。
* **转发的会话元数据无法更改：** 如果您的服务器转发元数据键以获取[短期网关令牌](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#short-lived-gateway-tokens)，请在创建会话时设置这些键。添加、更改或删除其中任一键的更新会返回 `400` 错误。

### 会话预算

[会话预算](https://platform.claude.com/docs/zh-CN/managed-agents/budgets)使用您服务器的价格，默认为截至您所用版本发布时 Anthropic 的标价。要计算运行时间，或对您自己的模型 ID 使用预算，请[设置您自己的价格](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#prices)。

### 消息和工具结果

图像、文档和较长的工具结果在以下方面有所不同：

* **通过 URL 发送的图像和文档可能无法加载：** 如果您的服务器在不使用模型网关的情况下调用 Claude API，用户消息中的 `url` 来源会被加载。否则，模型只会得到该 URL。请使用 `base64` 来源，对于文档也可以使用 `text` 来源。
* **您服务器的 Web 和 MCP 设置不涵盖通过 URL 发送的图像和文档：** 即使 Web 工具处于关闭状态，Claude API 也可以从任何站点加载它们。URL 可以将数据携带到其所指向的站点。在将来自不受信任来源的消息发送到会话之前，请检查其中的 URL。组织管理员也可以在 Claude Console 中[关闭通过 URL 提供的图像和 PDF](https://platform.claude.com/docs/zh-CN/build-with-claude/vision#turn-off-images-and-pdfs-by-url)。请在您服务器的开发者 API 密钥所属的组织中执行此操作。该设置适用于该组织中的所有应用程序。
* **worker 无法通过 URL 返回图像或文档：** 对于带有 `url` 来源的 worker 工具结果，您的服务器会返回 `400` 错误。
* **自定义工具结果中的长文本会在没有警告的情况下被截断：** 仅返回智能体所需的内容。
* **大型文档和搜索结果可能导致会话结束：** 请使其足够小，以适应模型的 “context window”（上下文窗口）。
* **大型 MCP 工具结果会被拒绝：** 超过 [8 MiB 限制](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers#considerations)时，模型读取到的是错误而不是结果。

### Vault 凭据

在托管服务上，[归档 vault 或凭据](https://platform.claude.com/docs/zh-CN/managed-agents/vaults#other-operations)会清除其密钥。在您的服务器上，以下情况下密钥可能会保留：

* **您使用了[密钥管理器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#secret-manager)，但在其中删除失败：** 归档或删除请求仍会成功。请在服务器日志中查找带有该凭据 ID 的移除失败记录，并自行删除该密钥。
* **您的密钥管理器会保留已删除的密钥：** 在 AWS Secrets Manager 和 Azure Key Vault 中，您可以在恢复期结束之前恢复已删除的密钥。

### 智能体功能

请检查您的智能体所使用的每项功能的差异：

* **由您的 worker 同步记忆存储：** 按照[自托管沙箱中的记忆存储](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted-sandboxes-memory)的方式准备 worker。
* **某些失败的 MCP 连接不会重试：** 您可能需要一个新会话才能[恢复缺失的 MCP 工具](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/troubleshooting#mcp-tools-missing)。
* **OAuth 令牌刷新需要允许的主机：** [允许令牌端点的主机](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/mcp-servers#oauth)，否则智能体会在其令牌过期时失去访问权限。
* **动态工作流会在您的服务器内运行智能体的脚本：** 此 beta 功能默认开启，因此请决定是否[保持动态工作流开启](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/dynamic-workflows)。
* **计划部署有额外限制：** 请查看[计划部署可以使用的内容](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments#create)以及[运行何时会延迟或被跳过](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/scheduled-deployments#late-and-skipped-runs)。
* **智能体直接调用异步工具：** 在您的服务器上，带有[异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools)的智能体会自行执行每次调用，而不是编写脚本。使用模型网关或 AWS GovCloud 中的 Amazon Bedrock 时，请创建不带异步工具的会话。

## 仅您的服务器具备的功能

| 可选功能 | 您可以做什么 |
| ----- | ----- |
| [可选择推理提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/inference-provider) | 将模型调用发送到 Claude API、云提供商或您自己的模型网关。 |
| [单点登录](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#single-sign-on) | 接受来自您的 OpenID Connect 身份提供商的令牌，并按组分配角色。服务器 API 密钥仍然有效。 |
| [密钥管理器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#secret-manager) | 将新 vault 凭据的密钥存储在您自己的密钥管理器中，而不是数据库中。 |
| [智能体令牌](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/agent-identity#agent-identity) | 在智能体的 MCP 调用中随附一个经过签名的短期令牌，以便接收方验证是哪个智能体在调用。 |

## 后续步骤

<CardGroup cols={2}>
  <Card title="在自托管服务器上调用 API" icon="code-brackets" href="https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/call-the-api">
    将您的客户端指向您的服务器并启动会话。
  </Card>
</CardGroup>
