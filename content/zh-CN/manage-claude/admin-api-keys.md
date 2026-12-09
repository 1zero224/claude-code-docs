---
title: Admin API 密钥和令牌
url: https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys
description: 获取程序用于管理您的 Claude Console 或 Claude Enterprise 组织的凭据：Admin API 密钥或具有 org:admin 作用域的令牌。
---

**这是您需要的密钥吗？** Admin API 密钥和令牌用于管理组织。如果您要调用 Claude（例如发送消息），请参阅[身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/authentication)。

持有 Admin API 密钥或令牌的程序可以管理您的组织。根据凭据的不同，它可以通过 [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) 管理成员、邀请和工作区，通过 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 读取活动记录，或通过[用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api) 报告用量和成本。本页帮助您选择并获取凭据。

您使用哪种凭据取决于您在何处管理您的组织：在 Claude Console（`platform.claude.com`）中，还是在 Claude Enterprise（`claude.ai`）中。

| 组织 | 使用 | 可访问范围 |
| ----- | ----- | ----- |
| Claude Console 组织 | Console Admin API 密钥或具有 `org:admin` 作用域的令牌 | 整个组织 |
| Claude Enterprise 组织 | Enterprise Admin API 密钥 | 其作用域所允许的范围 |

在 Claude Models on Google Cloud (Anthropic managed) 或 Claude Platform on AWS 上，请使用该平台的凭据，而不是 Admin API 密钥。有关您可以在这些平台上调用的 Admin API 端点，请参阅 Admin API 页面上的[云平台](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#cloud-platforms)。有关这些平台上的活动源，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。

API 密钥有两种，每种都以其主要用途命名：

| 密钥 | 适用范围 |
| ----- | ----- |
| **开发者 API 密钥** | 调用 Claude 的 API，例如 Messages、Files 和 Managed Agents |
| **Admin API 密钥** | 管理组织并生成组织报告的 API，例如 [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) 和 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) |

Admin API 密钥无法调用 Claude。Claude Console 将开发者 API 密钥称为"API 密钥"，并在其 **API 密钥** 页面上列出这些密钥。

## Claude Console 组织

个人 Console 账户无法创建 Admin API 密钥。若要使用 Admin API，请按照 Admin API 页面的[可用性](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#availability)部分所述设置组织。在组织中，使用以下两种凭据之一来管理整个组织：

* **Console Admin API 密钥**适用于没有"identity provider"（[身份提供商](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#workload-identity-federation)）的自动化作业，或仅接受密钥的工具。该密钥是属于组织而非个人、需要存储的密钥。请参阅[为 Claude Console 组织创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization)。
* **具有 `org:admin` 作用域的令牌**适用于在终端操作的人员，或其平台具有身份提供商的自动化作业。该令牌有效期短，以个人或服务账户的身份执行操作。仅具有此作用域时，它无法调用 Claude。请参阅[获取具有 `org:admin` 作用域的访问令牌](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#get-a-token-with-the-org-admin-scope)。

两者在以下几个方面有所不同：

* 只有 Console Admin API 密钥（而非令牌）可以读取 Compliance API 的活动源。请参阅[查询活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)。
* 只有具有 `org:admin` 作用域的令牌可以管理服务账户和联合身份。

## 为 Claude Console 组织创建密钥

开始之前：

* 您需要在 Claude Console 组织中拥有管理员角色。请参阅 Admin API 页面的[组织角色和权限](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#organization-roles-and-permissions)部分。
* 如果该密钥需要读取活动源，请在创建密钥之前按照[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api) 所述启用 Compliance API。在此之前创建的密钥无法读取活动源，因此请用新密钥替换它。

<Steps>
  <Step title="打开管理员密钥设置">
    登录 Claude Console，前往[管理员密钥](https://platform.claude.com/keys/admin-keys)页面（`platform.claude.com/keys/admin-keys`）。
  </Step>

  <Step title="创建密钥">
    <Warning>
      在您的组织可以使用 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) 期间创建的密钥，还可以读取该组织被标记的消息并响应其 Safety Cases。您无法排除此访问权限，因此请限制可以创建和持有密钥的人员。
    </Warning>

    点击**创建管理密钥**，为密钥命名，选择[密钥过期](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-expiration)时间，然后点击**添加**。
  </Step>

  <Step title="复制并存储密钥">
    复制显示的密钥（以 `sk-ant-admin01-` 开头）并将其存储在您的密钥管理器中。完整密钥仅显示一次。
  </Step>
</Steps>

### Console Admin API 密钥适用于哪些 API

Console Admin API 密钥管理创建它的 Claude Console 组织。该密钥没有可选择的作用域，因此持有它的程序可以调用以下 API：

| API | 用途 |
| ----- | ----- |
| [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) | 管理成员、邀请、工作区和[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys) |
| [用量和成本分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api) | 报告令牌用量和成本 |
| [用量和成本 API](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-api)（旧版） | 报告用量和成本 |
| [速率限制 API](https://platform.claude.com/docs/zh-CN/manage-claude/rate-limits-api) | 读取组织的速率限制并设置工作区限制 |
| [Claude Code 分析 API](https://platform.claude.com/docs/zh-CN/manage-claude/claude-code-analytics-api) | 报告 Claude Code 生产力 |
| [Compliance API 活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed) | 读取组织范围的活动事件 |

Console Admin API 密钥还可以通过处于 beta 阶段的端点读取和替换 IP 允许列表。请参阅[使用 Admin API 管理 IP 允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api)。

在您的组织可以使用 [Safety Cases API](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access) 期间创建的密钥，也可以访问该 API。

## 获取具有 `org:admin` 作用域的访问令牌

获取令牌的方式取决于由谁发起调用：

* **在终端操作的人员：**&#x4F7F;用 `ant` CLI 并以 `org:admin` 作用域登录，如以下命令所示。
* **其平台具有身份提供商的自动化作业：**&#x4F7F;用[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)。管理员创建一条授予 `org:admin` 作用域的联合身份规则。请参阅"使用 Admin API 管理 WIF"页面的[引导工作负载以管理 WIF](https://platform.claude.com/docs/zh-CN/manage-claude/wif-admin-api#bootstrap-a-workload-to-manage-wif)部分。

个人需要拥有管理员角色才能以 `org:admin` 作用域登录。有关服务账户所需的角色，请参阅 WIF 参考页面上的[权限边界](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#permission-boundaries)。

您需要最新版本的 `ant` CLI。若要检查您的版本，请将 `ant --version` 的输出与 CLI 的 [GitHub releases 页面](https://github.com/anthropics/anthropic-cli/releases)上的最新版本进行比较。若要安装最新版本，请使用以下方法之一：

<Tabs noDeepLinks>
  <Tab title="Homebrew (macOS)">
    ```bash
    brew install anthropics/tap/ant
    ```
  </Tab>

  <Tab title="curl (Linux/WSL)">
    对于 Linux 环境，请直接下载发布版二进制文件。

    ```bash
    VERSION=2.17.0
    OS=$(uname -s | tr '[:upper:]' '[:lower:]')
    case $(uname -m) in
      x86_64) ARCH=amd64 ;;
      aarch64) ARCH=arm64 ;;
    esac
    curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/ant_${VERSION}_${OS}_${ARCH}.tar.gz" \
      | sudo tar -xz -C /usr/local/bin ant
    ```

    您可以在 [GitHub 发布页面](https://github.com/anthropics/anthropic-cli/releases)上找到所有发布版本。
  </Tab>

  <Tab title="go install">
    您也可以使用 `go install` 从源代码安装 CLI，这需要 Go 1.26.10 或更高版本。

    ```bash
    go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
    ```

    `go install` 会将二进制文件放置在 `$(go env GOPATH)/bin` 中。如果该目录尚未添加到您的 `PATH` 中，请将其添加进去：

    ```bash
    export PATH="$PATH:$(go env GOPATH)/bin"
    ```
  </Tab>
</Tabs>

在 Windows 上，您可以按照 Linux 步骤在 [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) 中安装 CLI。如果您在 WSL 中通过 CLI 登录，也请在 WSL 中运行您的代码，以便代码能够找到您的登录信息。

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

### 续订访问令牌并清理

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

### 为组织 webhook 登录

[组织 webhook](https://platform.claude.com/docs/zh-CN/manage-claude/organization-webhooks) 端点接受 `org:admin` 令牌。该令牌的作用范围必须是默认工作区或不限定于任何工作区。请参阅该页面的[开始之前](https://platform.claude.com/docs/zh-CN/manage-claude/organization-webhooks#before-you-begin)部分。若要获取不限定于工作区的令牌，请运行本页前面的登录命令，并做两处更改：

* 在 `ant auth login` 命令中，传递 `--scope "org:admin"` 代替 `--admin`。
* 在 `ant auth login` 和 `ant auth print-credentials` 命令中都使用另一个配置文件名称，例如 `webhooks`。

仅具有 `org:admin` 作用域时，该配置文件无法调用 Claude，也无法运行您的常用命令。

## Claude Enterprise 组织

在 Claude Enterprise 组织中，Admin API 和 Compliance API 使用 Enterprise Admin API 密钥。[Enterprise Admin API 密钥作用域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes)页面上列出的其他每个 API 也是如此。

## 为 Claude Enterprise 组织创建密钥

仅包含 Compliance API 作用域的密钥也称为 Compliance Access Key（合规访问密钥）。仅包含 `read:analytics` 的密钥也称为 Analytics API 密钥。

开始之前：

* 您需要在 Claude Enterprise 组织中拥有主要所有者或组织所有者角色。请参阅用户管理页面的[组织角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#organization-roles)部分。
* 主要所有者可以选择任意作用域。组织所有者只能选择 Compliance API 作用域，且仅限其自身组织的密钥。请参阅 Enterprise Admin API 密钥作用域页面上的[谁可以选择哪些作用域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes#who-can-select-which-scopes)。
* 如果该密钥需要 Compliance API 作用域，请先按照[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api) 所述启用 Compliance API。
* 如果该密钥需要 `read:analytics`，请先获取 Claude Enterprise Analytics API 的访问权限。请参阅[获取 Claude Enterprise Analytics API 的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/analytics-api#get-access-to-the-claude-enterprise-analytics-api)。

### 密钥访问权限

您在 claude.ai 中创建的密钥仅用于您的组织。若需要可在您的父组织下所有组织中使用的密钥，请参阅[Centralized Management 下的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#keys-under-centralized-management)。

### 在 claude.ai 中创建密钥

<Steps>
  <Step title="选择作用域">
    列出您的程序所需的每个作用域。有关每个作用域所允许的操作，请参阅 [Enterprise Admin API 密钥作用域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes)。您之后无法向密钥添加作用域。
  </Step>

  <Step title="打开 API 设置">
    登录 claude.ai，打开您组织的 [API 设置](https://claude.ai/admin-settings/api-access)，位于**组织设置** > **API**。找到**密钥**部分。
  </Step>

  <Step title="为密钥命名并选择其作用域">
    点击**创建密钥**，为密钥命名，并选择其作用域。
  </Step>

  <Step title="创建密钥">
    点击**创建**。如果密钥具有 `delete:compliance_user_data` 作用域，还需点击**确认并创建密钥**。
  </Step>

  <Step title="复制并存储密钥">
    复制显示的密钥（以 `sk-ant-api01-` 开头）并将其存储在您的密钥管理器中。完整密钥仅显示一次。
  </Step>
</Steps>

## Centralized Management 下的密钥

若要创建可在您的父组织下所有组织中使用的密钥，您的父组织必须已加入 [Centralized Management](https://support.claude.com/en/articles/18232924-get-started-with-centralized-management)，并且包含一个 Claude Enterprise 组织。否则，请在每个组织中分别创建密钥。来自 claude.ai 或 Claude Console 且可在所有组织中使用的现有密钥将保留该访问权限。

在 admin.claude.com 中**身份与访问**下的 [API 密钥页面](https://admin.claude.com/api-keys)上创建和删除这些密钥。您所需的角色取决于密钥的作用域：

* **Compliance API 作用域：**&#x7236;组织所有者
* **仅群组作用域：**&#x7236;组织所有者或管理员

如果该密钥用于替换具有 `read:org_audit` 作用域的密钥，请改为选择 `read:compliance_activities`、`read:compliance_user_data`、`read:compliance_org_data` 和 `read:rbac_groups`。若要读取成员、邀请或自定义角色，还需在每个组织中创建一个 `read:members` 密钥。

## 为父组织创建密钥

父组织级别的 `read:analytics` 密钥仅在使用 Centralized Management 时可用。父组织还需要至少有一个使用 Claude Enterprise 计划的组织。

父组织所有者或管理员在 admin.claude.com 中**身份与访问**下的 [API 密钥](https://admin.claude.com/api-keys) 页面上创建密钥。点击**创建密钥**，为密钥命名，并选择 `read:analytics` 作用域，以[跨父组织报告用量和成本](https://platform.claude.com/docs/zh-CN/manage-claude/usage-cost-analytics-api#report-across-a-parent-organization)。

## 使用密钥或访问令牌

在 `Authorization` 标头中以 `Bearer <credential>` 的形式发送密钥或令牌。密钥也可以在 `x-api-key` 标头中使用。各 API 的页面都有完整的请求示例。

如果密钥缺少端点所需的作用域，调用将以 `403 Forbidden` 失败。错误消息会列出该端点接受的作用域。

## 替换 Admin API 密钥

Enterprise Admin API 密钥不会过期。若要替换任一类型的密钥，请按照以下步骤操作：

1. **创建新密钥。**&#x6309;照本页中适用于您的组织类型的步骤操作。若要替换同时读取其他组织的密钥，请参阅[Centralized Management 下的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#keys-under-centralized-management)。

2. **将您的程序切换到新密钥。**&#x68C0;查其调用是否成功。

3. **删除旧密钥。**&#x5220;除位置取决于密钥类型：

   * **Console Admin API 密钥：**&#x5728; Claude Console 的[管理员密钥](https://platform.claude.com/keys/admin-keys)页面上删除。
   * **Enterprise Admin API 密钥：**&#x5728; claude.ai 中您组织的 [API 设置](https://claude.ai/admin-settings/api-access)（位于**组织设置** > **API**）中删除。
