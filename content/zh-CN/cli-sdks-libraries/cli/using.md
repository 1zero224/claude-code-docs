---
title: 使用 CLI
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using
description: ant CLI 的命令结构、输出格式、GJSON 转换、请求体和调试。
---

本页介绍 `ant` CLI 适用于所有端点的输入和输出机制。要安装和进行身份验证，请参阅 [CLI 快速入门](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart)。要串联命令并对资源进行版本控制，请参阅 [CLI 脚本编写与自动化](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/scripting)。

## 命令结构

命令遵循 `resource action` 模式。嵌套资源使用冒号：

```text wrap
ant <resource>[:<subresource>] <action> [flags]
```

运行 `ant --help` 查看完整的资源列表，或在任意子命令后追加 `--help` 查看其标志。

处于 beta 阶段的资源（包括 agents、sessions、deployments 和 environments）位于 `beta:` 前缀下。此命名空间中的命令会自动为相应资源发送合适的 `anthropic-beta` 标头，因此您无需自行传递。仅在需要覆盖默认值时（例如，选择使用不同的 schema 版本）才使用 `--beta <header>`。

```bash
ant models list
ant messages create --model claude-opus-5-5 --max-tokens 1024 ...
ant beta:agents retrieve --agent-id agent_01...
ant beta:sessions:events list --session-id session_01...
```

### 全局标志

| 标志 | 描述 |
| ----- | ----- |
| `--profile` | 此命令使用的命名配置文件。使用[最新版本的 `ant`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation) 时，它优先于 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN`。请参阅 CLI 身份验证选项中的[在工作区之间切换](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#switch-between-workspaces)。 |
| `--api-key-stdin` | 从标准输入读取 API 密钥。该标志会读取全部标准输入，因此请通过[标志](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#flags)传递请求体。 |
| `--auth-token-stdin` | 从标准输入读取 bearer 令牌。该标志会读取全部标准输入，因此请通过[标志](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#flags)传递请求体。 |
| `--format` | 输出格式：`auto`、`json`、`jsonl`、`yaml`、`pretty`、`raw`、`explore` |
| `--transform` | 使用 GJSON 路径过滤或重塑响应。请参阅[使用 GJSON 转换输出](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#transform-output-with-gjson)。 |
| `-r`, `--raw-output` | 打印字符串结果时不带外围引号，类似 `jq -r` |
| `--base-url` | 覆盖 API 基础 URL |
| `--workspace-id` | 作为 `anthropic-workspace-id` 标头发送的工作区 ID（`wrkspc_...`），适用于[限定到组织的 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)。等同于设置 `ANTHROPIC_WORKSPACE_ID`。[Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) 命令有其自己的 `--workspace-id`，用于指定它们所管理的工作区。 |
| `--debug` | 将完整的 HTTP 请求和响应打印到 stderr |
| `--color`, `--no-color` | 开启或关闭彩色输出。默认情况下，仅当标准输出指向终端时才使用彩色。任一标志都会覆盖 `NO_COLOR` 环境变量，但不会覆盖 `FORCE_COLOR`。 |
| `--format-error`, `--transform-error` | 与 `--format` 和 `--transform` 相同，但应用于[错误响应](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/scripting#inspect-errors) |
| `--google-cloud-*` | 用于 [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) 的设置。请使用它们代替 `--workspace-id` 和 `--base-url`。这些标志包括 `--google-cloud-project`、`--google-cloud-workspace-id`、`--google-cloud-location` 和 `--google-cloud-base-url`。有关默认值和环境变量，请参阅该页面的[项目、位置和工作区解析](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution)部分。 |

## 输出格式

`auto` 和 `json` 会打印带缩进的 JSON。`pretty` 会在响应周围绘制一个方框以便于人工阅读，其输出不是 JSON。

创建或修改资源的命令默认使用 `auto`。列出和检索命令在输出到终端时默认使用[交互式浏览器](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#interactive-explorer)，在通过管道传输时默认使用带缩进的 JSON。使用 `--format` 可覆盖任一默认值：

```bash
ant models retrieve --model-id claude-opus-5-5 --format yaml
```

```yaml Output
type: model
id: claude-opus-5-5
...
```

列表端点会自动分页。要在脚本中解析列表输出，请使用 `--format jsonl`。每个条目为一行 JSON，因此 `head` 和 `grep` 会返回完整的条目。使用 `--format yaml` 时，列表的条目或流的事件会构成一个可由 YAML 解析器读取的 YAML 列表。使用 `--format yaml --raw-output` 时，`--transform` 选中的字符串会改为以纯文本行的形式打印。

### 交互式浏览器

浏览器是一个支持折叠和搜索的 TUI，用于浏览大型响应。方向键用于展开和折叠节点，`/` 用于搜索，`q` 用于退出。列表和检索命令在连接到终端时默认打开它。传递 `--format explore` 可显式打开它：

```bash
ant models list --format explore
```

## 使用 GJSON 转换输出

使用 `--transform` 在打印前重塑响应。表达式是一个 [GJSON 路径](https://github.com/tidwall/gjson/blob/master/SYNTAX.md)。对于列表端点，转换会分别针对每个条目运行，而不是针对外层封装：

```bash
ant beta:agents list --transform "{id,name,model}" --format jsonl
```

```jsonl Output
{"id": "agent_011CYm1BLqPX...", "name": "Docs CLI Test Agent", "model": "claude-opus-5-5"}
{"id": "agent_011CYkVwfaEt...", "name": "Coffee Making Assistant", "model": "claude-opus-5-5"}
{"id": "agent_011CYixHhtUP...", "name": "Coding Assistant", "model": "claude-opus-5-5"}
```

当表达式没有匹配到任何内容时，结果取决于它所作用的对象：

* **响应体：** 命令失败。它会将错误和响应体打印到 stderr，不向 stdout 打印任何内容，并以退出码 1 退出。CLI 已经发送了请求，因此创建或更改资源的命令仍会执行该操作。这种情况包括返回单个资源的命令，以及使用 `--format raw` 的列表命令。
* **列表或流的每个条目：** 该条目会完整打印，且命令不会失败。

### 提取标量值

要将单个字段捕获为不带引号的字符串（例如新创建资源的 ID），请将 `--transform` 与 `--raw-output` 搭配使用。结果打印时不带 JSON 引号，可直接赋值给 shell 变量：

```bash
AGENT_ID=$(ant beta:agents create \
  --name "My Agent" \
  --model '{id: claude-opus-5-5}' \
  --transform id --raw-output)
```

<Note>
  `--raw-output` 与 `--format raw` 不同。`--raw-output` 会去除字符串结果的 JSON 引号，类似 `jq -r`。`--format raw` 会打印响应体的原始 JSON 字节且不自动分页；在列表端点上，它会将 `--transform` 应用于分页封装，而不是每个条目。
</Note>

## 传递请求体

合适的输入机制取决于数据的形态：对标量字段和简短的结构化值使用**标志**，对嵌套或多行的请求体通过管道传入 **stdin** 文档，并使用 **`@file` 引用**将文件内容拉入任意字符串或二进制字段。

### 标志

标量字段直接映射到标志。结构化字段接受宽松的类 YAML 语法（键不加引号，字符串引号可选）或严格的 JSON：

```bash
ant beta:sessions create \
  --agent '{type: agent, id: agent_011CYm1BLqPXpQRk5khsSXrs, version: 1}' \
  --environment-id env_01595EKxaaTTGwwY3kyXdtbs \
  --title "CLI docs test session"
```

可重复的标志用于构建数组。每个 `--tool` 或 `--event` 追加一个元素：

```bash
ant beta:agents create \
  --name "Research Agent" \
  --model '{id: claude-opus-5-5}' \
  --tool '{type: agent_toolset_20260401}' \
  --tool '{type: custom, name: search_docs, description: Search the documentation, input_schema: {type: object, properties: {query: {type: string}}}}'
```

### Stdin

通过管道将 JSON 或 YAML 文档传入 stdin 以提供完整的请求体。CLI 会发送文档中的每个字段，包括没有标志与之匹配的嵌套字段。它会将文档的字段与您的标志合并，标志优先。在此示例中，`version` 是之前的 `retrieve` 返回的乐观锁令牌：

```bash
echo '{"description": "Updated test agent.", "version": 1}' | \
  ant beta:agents update --agent-id agent_011CYm1BLqPXpQRk5khsSXrs
```

Heredoc 的工作方式相同，便于编写多行 YAML。为分隔符加上引号（如 `<<'YAML'`）可禁用正文中的变量展开。

```bash
ant beta:agents create <<'YAML'
name: Research Agent
model: claude-opus-5-5
system: |
  You are a research assistant. Cite sources for every claim.
tools:
  - type: agent_toolset_20260401
YAML
```

CLI 会展开 stdin 文档中的[文件引用](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#file-references)（例如 `@./notes.txt`）：它会读取文档中指定的文件，并在请求中发送其内容。

<Warning>
  stdin 文档可以指定您有权读取的任何文件。仅当您对文档来源的信任程度与对您自己的命令行相同时，才使用此类文档。
</Warning>

### 文件引用

接受文件路径的标志（例如上传命令中的 `--file`）可直接接受路径：

```bash
ant files upload --file ./report.pdf
```

要将文件内容内联到 stdin 文档的字符串类型的字段中，请在路径前加上 `@` 前缀，并用引号包裹路径：

```bash
ant beta:agents create \
  --name "Researcher" --model '{id: claude-opus-5-5}' <<'YAML'
system: "@./prompts/researcher.txt"
YAML
```

结构化标志值的用法相同。要向 Messages API 发送 PDF：

```bash
ant messages create \
  --model claude-opus-5-5 \
  --max-tokens 1024 \
  --message '{role: user, content: [
    {type: document, source: {type: base64, media_type: application/pdf, data: "@./scan.pdf"}},
    {type: text, text: "Extract the text from this scanned document."}
  ]}'
```

CLI 会检测文件类型，并自动将二进制文件编码为 base64。要强制使用特定编码，纯文本请使用 `@file://`，base64 请使用 `@data://`。

在 stdin 文档或结构化标志值（例如 `--message` 的值）中，如需将开头的 `@` 作为文本发送，请对其进行转义。转义方式取决于 YAML 或 JSON 本身中的引号，而不是 shell 的引号：

* **使用双引号的 YAML 或 JSON：** `"\\@username"`
* **使用单引号或不使用引号的 YAML：** `\@username`

## 自定义标头

要向 CLI 的 API 请求添加您自己的 HTTP 标头，请设置 `ANTHROPIC_CUSTOM_HEADERS` 环境变量。例如，位于 CLI 和 API 之间的代理或网关可能需要某个标头。将每个标头写成 `Name: value` 的形式，每行一个标头。要使用此变量，请运行[最新版本的 `ant`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)。

```bash
ANTHROPIC_CUSTOM_HEADERS="X-Team: docs
X-Environment: staging" ant models list
```

要查看某个命令发送的标头，请使用 [`--debug` 标志](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#debugging)运行该命令。

CLI 在 [`Authorization` 标头](https://platform.claude.com/docs/zh-CN/api/migration-2026-10-21#sdk-authorization-bearer)中发送您的 API 密钥。如果代理或网关要求在 `X-Api-Key` 中提供密钥，请将 `X-Api-Key: <key>` 这一行添加到 `ANTHROPIC_CUSTOM_HEADERS` 中。然后，取消设置 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN`，以免 CLI 同时发送 `Authorization`。

使用 `--profile` 时，除非您通过管道向命令传入密钥或令牌，否则请求会忽略 `ANTHROPIC_BASE_URL` 以及 `ANTHROPIC_CUSTOM_HEADERS` 中的任何 `Authorization` 或 `X-Api-Key` 行。请使用 `--base-url` 或配置文件的 `base_url` 指定代理或网关。有关其他规则，请参阅 CLI 身份验证选项中的[在工作区之间切换](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#switch-between-workspaces)。

如果您导出 `ANTHROPIC_CUSTOM_HEADERS`，同一终端中读取该变量的其他程序也会发送这些标头。这些程序包括 Claude Code 和使用 SDK 的程序。

在 [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) 上，CLI 会忽略 `ANTHROPIC_CUSTOM_HEADERS`，因此无法使用自定义标头。

## 调试

在任意命令中添加 `--debug`，即可将确切的 HTTP 请求和响应（标头和正文）打印到 stderr。API 密钥会被隐去。

```bash
ant --debug beta:agents list
```

```text Output wrap
GET /v1/agents HTTP/1.1
Host: api.anthropic.com
Anthropic-Beta: managed-agents-2026-04-01
Anthropic-Version: 2026-10-21
Authorization: Bearer <REDACTED>
...
```

## 可用资源

CLI 公开的每个 API 资源都记录在 [API 参考](https://platform.claude.com/docs/zh-CN/api/cli/messages/create)中。要在本地查看列表，请运行 `ant --help`，并在任何子命令后附加 `--help` 查看其标志和参数。

## 后续步骤

<CardGroup cols={3}>
  <Card title="CLI 脚本编写与自动化" icon="code" href="https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/scripting">
    API 资源的版本控制、脚本编写模式以及在 Claude Code 中的使用
  </Card>

  <Card title="API 参考" icon="book" href="https://platform.claude.com/docs/zh-CN/api/cli/messages/create">
    特定端点的参数、请求字段和响应 schema
  </Card>

  <Card title="CLI 身份验证选项" icon="lock" href="https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication">
    API 密钥、无头主机、多个工作区和命名配置文件
  </Card>
</CardGroup>
