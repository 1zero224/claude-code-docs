---
title: CLI 身份验证选项
url: https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication
description: 使用交互式登录、API 密钥、命名配置文件和工作负载身份联合对 ant CLI 进行身份验证。
---

`ant` CLI 支持多种凭据来源。[CLI 快速入门](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#authentication)介绍了一条命令即可完成的登录方式（`ant auth login`）。本页完整介绍每一种选项。

## 交互式登录

`ant auth login` 让您无需创建或管理 API 密钥即可调用 API。它会针对 Claude Console 打开一个基于浏览器的 OAuth 流程，并将生成的凭据存储在 `$ANTHROPIC_CONFIG_DIR` 下（有关特定操作系统的默认值，请参阅[配置目录](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#configuration-directory)）。在远程主机上或任何没有本地浏览器的环境中，传递 `--no-browser` 以打印授权 URL，并将返回的代码粘贴回终端。

```bash CLI
ant auth login

# 在没有浏览器的远程主机上：
ant auth login --no-browser

# 选择特定工作区并跳过浏览器选择器：
ant auth login --workspace-id wrkspc_01...

# 如果您通过 --profile 指定的配置文件不存在，
# 登录时会自动创建该配置文件。
ant auth login --profile work
```

CLI 将每次登录存储在一个配置文件下。首次在某个配置文件下登录时，您需要在浏览器中选择一个[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)。如果您属于多个 Claude Console 组织，则需要先选择组织。颁发的令牌[限定于该工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#api-keys-and-resource-scoping)，因此 CLI 只能看到属于该工作区的资源。传递 `--workspace-id` 可直接选择某个工作区并跳过工作区选择器。

该配置文件会在后续登录中保留该组织和工作区。要在其他组织或工作区中工作，请在新的配置文件下登录（请参阅[在工作区之间切换](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#switch-between-workspaces)）。您也可以更改该配置文件的组织或工作区，然后再次登录（请参阅[管理配置文件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#manage-profiles)）。

交互式登录适用于您自己机器上的本地开发和脚本编写。对于 CI、服务器和容器等非交互式工作负载，请改用[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)。

登录会将凭据写入 `credentials/<profile>.json`。配置文件的首次登录还会创建 `configs/<profile>.json`。

通过 `--profile` 或 `ANTHROPIC_PROFILE` 指定配置文件的登录会使该配置文件成为[活动配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#active-profile)。任何未指定配置文件的命令（包括登录）都会使用活动配置文件。在您将其他配置文件设为活动状态之前，活动配置文件为 `default`。

要删除活动配置文件存储的凭据，请运行 `ant auth logout`。该配置文件会保留其组织和工作区。要清除每个配置文件（包括这些设置），请运行 `ant auth logout --all`。

## 管理员访问

要管理您的组织（例如使用 [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) 的组织命令），您需要最新版本的 `ant`。要安装 `ant`，请参阅 CLI 快速入门中的[安装](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)。要使用 `org:admin` 作用域登录，您需要具有管理员角色（请参阅 Admin API 页面的[组织角色和权限](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#organization-roles-and-permissions)部分）。

与只在一个工作区中生效的普通登录不同，管理员登录可以在整个组织范围内进行更改。

以下命令会更改环境变量，因此请在您专门用于管理的 shell 中运行它们。这些命令会列出您的配置文件、取消设置 `ANTHROPIC_API_KEY`、以具有 `org:admin` 作用域的单独配置文件登录，并导出令牌。`ant auth login` 命令中的 `--admin` 标志会将 `org:admin` 作用域添加到登录原本已请求的作用域中。

登录还会使 `admin` 配置文件成为 CLI 的活动配置文件。您的其他 shell 也会使用它。在您切换回去之前，这些 shell 中使用活动配置文件的客户端（例如 `ant` CLI）可以以管理员身份运行。

```bash CLI
# 列出您的配置文件。星号标记的是当前活动的配置文件。
# 记下它，以便稍后切换回来：
ant profile list

# 取消设置 API 密钥变量。
# 设置该变量期间，SDK 和 CLI 会使用该密钥而非令牌：
unset ANTHROPIC_API_KEY

ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```

在此 shell 中，无论哪个配置文件处于活动状态，SDK 和 `ant` CLI 都会在每次调用时发送导出的令牌。

对于组织 webhook，请按照[为组织 webhook 登录](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#sign-in-for-organization-webhooks)部分所述，以另一种方式登录。

在此 shell 中运行组织命令。例如，`ant organization:users list` 会列出您组织的成员。

`ANTHROPIC_AUTH_TOKEN` 中的令牌有效期较短，并且不会在其中自动续期。当请求开始返回 401 时，请按照以下步骤操作：

1. 重新运行 `export` 命令，如果旧令牌已过期，该命令会获取新令牌。
2. 如果请求仍然返回 401，请使用您之前使用的同一 `ant auth login` 命令重新登录，然后重新运行 `export` 命令。

完成管理工作后，请撤销登录命令所做的更改。针对活动配置文件（profile）需要运行的命令，取决于除登录时所用的配置文件之外，您是否还有其他配置文件：

* **您有其他配置文件：** 切换回登录前处于活动状态的配置文件。如果该配置文件是 `default`，请运行 `ant profile activate default`。
* **您没有其他配置文件：** `ant auth logout --all` 会在服务器上撤销令牌，并删除所有配置文件和凭据。请运行该命令，以免您登录时所用的配置文件继续保持为活动配置文件。

如果您已切换回原配置文件，登录时所用的配置文件会将其凭据保留在磁盘上。如果您下一次管理会话不需要该凭据，请运行 `ant auth logout --profile` 并附上该配置文件的名称，例如 `admin`。这会在服务器上撤销其令牌并删除该凭据。

`unset` 和 `export` 命令仅更改了您运行它们的 shell 中的环境变量。要撤销这些更改，请执行以下任一操作：

* 关闭该 shell。
* 如果要继续使用该 shell，请取消设置 `ANTHROPIC_AUTH_TOKEN`，并在您使用 `ANTHROPIC_API_KEY` 的情况下重新设置它。

## API 密钥

CLI 也会从 `ANTHROPIC_API_KEY` 环境变量中读取您的 API 密钥。请从 [Claude Console](https://platform.claude.com/keys/api-keys) 获取密钥。

<Tabs>
  <Tab title="zsh">
    ```bash
    echo 'export ANTHROPIC_API_KEY=sk-ant-api03-...' >> ~/.zshrc
    source ~/.zshrc
    ```
  </Tab>

  <Tab title="bash">
    ```bash
    echo 'export ANTHROPIC_API_KEY=sk-ant-api03-...' >> ~/.bashrc
    source ~/.bashrc
    ```
  </Tab>

  <Tab title="Windows">
    ```powershell
    setx ANTHROPIC_API_KEY "sk-ant-api03-..."
    ```

    打开一个新终端以使更改生效。
  </Tab>
</Tabs>

要为单次运行覆盖密钥，请传入 [`--api-key-stdin`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#global-flags) 并将密钥通过管道传给命令。要指向不同的 API 主机，请设置 `ANTHROPIC_BASE_URL` 或传入 `--base-url`。

如果您使用的是限定于组织的[个人或服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)，请[指定运行命令所在的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)。设置 CLI 会自动读取的 `ANTHROPIC_WORKSPACE_ID` 环境变量，或使用 [`--workspace-id` 标志](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#global-flags)。该值必须是 `wrkspc_...` ID。

```bash CLI
ant messages create \
  --workspace-id wrkspc_01... \
  --model claude-opus-5-5 \
  --max-tokens 1024 \
  --message '{role: user, content: "Hello, Claude"}'
```

## Claude Models on Google Cloud (Anthropic managed)

要调用 [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)，CLI 会使用 Google Application Default Credentials，而不是 `ant auth login` 或 API 密钥。要设置 CLI，请按照以下步骤操作：

1. **设置凭据：** 请参阅 [Claude Models on Google Cloud (Anthropic managed) 上的身份验证](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication)。
2. **设置您的项目 ID 和工作区 ID：** 传递 `--google-cloud-project` 和 `--google-cloud-workspace-id`，或设置 `ANTHROPIC_GOOGLE_CLOUD_PROJECT` 和 `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID`。有关其他设置及其默认值，请参阅[项目、位置和工作区解析](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#project-location-and-workspace-resolution)。
3. **保持冲突设置未设置：** API 密钥、身份验证令牌、配置文件或 Anthropic 的联合身份验证变量可能优先于这些设置。在运行命令之前，请查看[哪些设置需要保持未设置状态](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#credential-precedence)。
4. **确认 CLI 使用了这些设置：** 运行 `ant auth status` 并检查 `Google Cloud` 行是否标记为 `(active)`。如果您是通过标志设置的，请将相同的标志传递给 `ant auth status`。

## 检查身份验证状态

`ant auth status` 会打印 CLI 选择的凭据来源（API 密钥环境变量、OAuth 登录、联合身份验证、Google Cloud 或配置文件）、活动配置文件、活动令牌绑定的工作区以及配置目录路径。使用它来诊断工作负载为何选择了错误的凭据或工作区。

```bash CLI
ant auth status
```

```text
Active profile:  default
Config dir:      ~/.config/anthropic
Profile config:  ~/.config/anthropic/configs/default.json
Credentials:     ~/.config/anthropic/credentials/default.json

Credentials
  (active) * Profile (user_oauth) [via active_config]       sk-ant-oat01-EXA...
...

Workspace
  (active) * Workspace                                      wrkspc_01... (Engineering)
```

阅读 `(active)` 行以查看哪个凭据来源和工作区胜出。该命令报告状态而不是执行健康检查，因此不要针对退出状态编写脚本。有关凭据来源的完整排序，请参阅[凭据优先级](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#credential-precedence)。

## 在工作区之间切换

交互式登录令牌最多限定于一个工作区。要针对多个工作区使用 CLI，请在各自的命名配置文件下登录每个工作区，然后在它们之间切换：

```bash CLI
# 1. 创建配置文件（交互式；在浏览器中选择另一个工作区，
#    或传入 --workspace-id 以跳过选择器）：
# ant auth login --profile other-ws

# 2. 登录操作已将 other-ws 设为活动配置文件。切换回您日常使用的
#    配置文件，例如 default：
ant profile activate default

# 3. 仅对一条命令使用 other-ws；后续命令仍使用 default：
ant --profile other-ws models list
ANTHROPIC_PROFILE=other-ws ant models list
```

运行 [`ant auth status`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#check-authentication-status) 以确认哪个配置文件和工作区处于活动状态。

<Note>
  环境中的 `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN` 优先于活动配置文件以及由 `ANTHROPIC_PROFILE` 指定的配置文件（请参阅[凭据优先级](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#credential-precedence)）。此时 API 请求会使用该凭据，并且 `ant` 会向 stderr 打印一条说明此情况的消息。
</Note>

使用[最新版本的 `ant`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation) 时，除非您将密钥或令牌通过管道传给命令，否则 API 请求遵循以下规则：

* **`--profile` 与凭据：** 请求会忽略 `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN`，因此在设置了其中任一变量时，请传递 `--profile` 以使用某个配置文件。请求还会丢弃 `ANTHROPIC_CUSTOM_HEADERS` 中的任何 `Authorization` 或 `X-Api-Key` 行。请参阅使用 CLI 中的[自定义标头](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#custom-headers)。
* **`--profile` 与基础 URL：** 请求会忽略 `ANTHROPIC_BASE_URL`。如果您传递了 `--base-url`，请求会发送到该地址。否则，请求会发送到该配置文件的 `base_url`。如果配置文件没有设置该值，请求会发送到 `https://api.anthropic.com`。
* **已退出登录的配置文件：** 如果您通过 `--profile` 传递该配置文件，且它不包含联合身份验证设置，则请求会失败。
* **不存在的配置文件：** 如果由 `--profile` 指定该配置文件，请求会失败。如果由 `ANTHROPIC_PROFILE` 指定该配置文件，则除非设置了 `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN`，否则请求会失败。

## 管理配置文件

`ant profile` 子命令可直接检查和编辑配置文件状态：

```bash CLI
ant profile list
ant profile get --profile other-ws
ant profile set workspace_id wrkspc_01... --profile other-ws
```

`ant profile set` 的可写键为 `workspace_id`、`base_url`、`organization_id`、`scope`、`client_id` 和 `console_url`。设置 `workspace_id` 会在配置文件配置中记录目标工作区，但不会重新绑定已颁发的凭据；请在该配置文件下再次运行 `ant auth login` 以为新工作区铸造令牌。

有关配置文件的文件架构和联合身份验证块，请参阅[配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#profile-configuration-file)。有关工作负载身份联合，请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)和 [WIF 参考](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference)。

## 后续步骤

<CardGroup cols={3}>
  <Card title="使用 CLI" icon="terminal" href="https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using">
    命令结构、输出格式、GJSON 转换和请求正文
  </Card>

  <Card title="CLI 脚本编写和自动化" icon="code" href="https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/scripting">
    API 资源的版本控制、脚本编写模式以及在 Claude Code 中的使用
  </Card>

  <Card title="工作负载身份联合" icon="cloud" href="https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation">
    用于 CI、服务器和容器的非交互式身份验证
  </Card>
</CardGroup>
