---
title: CLI 脚本编写与自动化
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/scripting
description: 使用 ant apply 将 API 资源作为文件进行版本控制，在脚本中串联 ant CLI 命令，从 Claude Code 操作资源，并使用 CLI 凭据对 curl 调用进行身份验证。
---

本页介绍基于 `ant` CLI 构建的面向任务的工作流。有关底层标志和输出选项，请参阅[使用 CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using)。

## 对 API 资源进行版本控制

要将智能体、环境和其他 Claude Managed Agents 资源作为文件保存在您的代码仓库中，请参阅[使用 ant apply 以代码形式管理资源](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/apply)。

### 从 shell 运行已应用的智能体

智能体和环境创建完成后，您可以从 shell 驱动会话：

<Steps>
  <Step title="启动会话">
    将智能体 ID 和环境 ID 传递给会话创建命令。运行 `ant apply` 后，从 `claude-lock.json` 中读取这些 ID。`resources` 下的每个条目都以其文件命名（例如 `./agents/summarizer.md`），并且都有一个 `id`。

    ```bash
    ant beta:sessions create \
      --agent agent_011CYm1BLqPXpQRk5khsSXrs \
      --environment-id env_01595EKxaaTTGwwY3kyXdtbs \
      --title "Summarization task"
    ```

    ```json Output
    {
      "id": "session_01JZCh78XvmxJjiXVy3oSi7K",
      "status": "running"
      /* ... */
    }
    ```
  </Step>

  <Step title="发送用户消息">
    将前面输出中的会话 `id` 复制到 `--session-id` 中：

    ```bash
    ant beta:sessions:events send \
      --session-id session_01JZCh78XvmxJjiXVy3oSi7K \
      --event '{type: user.message, content: [{type: text, text: "Summarize the benefits of type safety in one sentence."}]}'
    ```
  </Step>

  <Step title="读取对话">
    智能体回复后，列出该会话的消息。每个 `--type` 指定一种要列出的事件类型。`--transform` 会提取每条消息第一个块的文本，`--raw-output` 则以不带引号的形式打印该文本。`--format auto` 会覆盖列表命令在终端中默认打开的交互式浏览器：

    ```bash
    ant beta:sessions:events list \
      --session-id session_01JZCh78XvmxJjiXVy3oSi7K \
      --type user.message \
      --type agent.message \
      --transform 'content.0.text' \
      --raw-output \
      --format auto
    ```

    ```text Output wrap
    Summarize the benefits of type safety in one sentence.
    Type safety catches errors at compile time rather than runtime, reducing bugs, improving code clarity, enabling better tooling support, and making codebases easier to maintain and refactor with confidence.
    ```

    <Tip>
      要在会话运行时实时观察，请使用 `ant beta:sessions:events stream --session-id session_01JZCh78XvmxJjiXVy3oSi7K --format jsonl`，它会在每个事件到达时将其写入 stdout。
    </Tip>
  </Step>
</Steps>

## 脚本编写模式

CLI 的设计旨在与标准 shell 工具组合使用。

### 将列表输出串联到第二个命令

在列表端点上使用 `--transform id --raw-output` 会在每行输出一个纯 ID，因此 `head` 和 `xargs` 等标准工具可以直接使用。捕获第一个结果，然后将其传递给后续命令：

```bash
FIRST_AGENT=$(ant beta:agents list --transform id --raw-output | head -1)

ant beta:agents:versions list --agent-id "$FIRST_AGENT" --format jsonl
```

### 检查错误

当 API 返回错误时，CLI 会打印请求方法、URL 和响应状态，然后打印响应体。所有这些内容都输出到 stderr，并且命令以退出码 1 退出。

`--transform-error` 和 `--format-error` 标志的作用与 `--transform` 和 `--format` 类似，但作用于错误响应。在此示例中，`--transform-error` 将响应精简为其 `error.message` 字段，`--raw-output` 则以不带引号的形式打印该字段：

```bash
# 没有智能体使用此 ID，因此 API 会返回错误
ant beta:agents retrieve --agent-id agent_011CZZVDfwpymJkThABEftc3 \
  --transform-error error.message --raw-output
```

```text Output wrap
GET "https://api.anthropic.com/v1/agents/agent_011CZZVDfwpymJkThABEftc3": 404 Not Found
Agent not found.
```

如果 `--transform-error` 没有匹配到任何内容，CLI 会打印完整的响应体。

## 从 Claude Code 使用 CLI

[Claude Code](https://code.claude.com/docs/zh-CN/overview) 可以为您运行 `ant` CLI。在 CLI [已安装并完成身份验证](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart)后，您可以让 Claude Code 直接操作您的 API 资源。例如：

* “列出我最近的智能体会话，并总结哪些会话出错了。”
* “将 `./reports` 中的每个 PDF 上传到 Files API，并打印生成的 ID。”
* “拉取会话 `session_01...` 的事件，并告诉我智能体在哪里卡住了。”

Claude Code 会运行 `ant` 命令，解析结构化输出，并使用结果完成您的请求（无需编写自定义集成代码）。

## 使用 CLI 凭据对 curl 请求进行身份验证

要使用 `curl` 或其他 HTTP 客户端调用 API，请使用您通过 [`ant auth login`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#authentication) 获得的凭据，而不是[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)。OAuth 访问令牌作为 bearer 令牌放在 `Authorization` 标头中，`x-api-key` 标头仅用于 API 密钥。在 CI 中，请使用[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)（Workload Identity Federation）。

`ant auth print-credentials --access-token` 会打印活动配置文件的访问令牌，如果令牌已过期或即将过期，则会先刷新它：

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

运行 [`ant auth status`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#check-authentication-status) 以确认您登录的是哪个组织和工作区；当环境变量覆盖您的登录时，它会发出警告。有关凭据来源的完整优先顺序，请参阅[凭据优先级](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#credential-precedence)。
