---
title: 身份验证
url: https://platform.claude.com/docs/zh-CN/manage-claude/authentication
description: 选择您的代码如何进行身份验证以调用 Claude：CLI 登录、工作负载身份联合、App Attest 或开发者 API 密钥。
---

发往 Claude API 的每个请求都带有一个"credential"（凭据），用于向 API 表明调用者是谁，例如您本人，或您组织中的某个"service account"（服务账户）。本页帮助您选择代码调用 Claude（例如发送消息）时所使用的凭据。本页中的方法适用于 Claude Console（`platform.claude.com`）中的账户和组织。

如果您要管理组织（例如邀请成员或读取用量），请参阅 [Admin API 密钥和令牌](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys)。

## 选择您的方式

请根据代码的运行位置进行选择：

<CardGroup cols={2}>
  <Card title="CLI 登录" image="https://platform.claude.com/docs/images/authentication/cli-sign-in.svg" imageHeight={32} href="https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli">
    在您自己的计算机上工作时使用

    限定于一个工作区，以您本人的身份
  </Card>

  <Card title="工作负载身份联合" image="https://platform.claude.com/docs/images/authentication/workload-identity-federation.svg" imageHeight={32} href="https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation">
    在 CI 中，或在具有身份提供商的服务器或集群上

    限定于一个工作区，以服务账户的身份
  </Card>

  <Card title="App Attest" image="https://platform.claude.com/docs/images/authentication/app-attest.svg" imageHeight={32} href="https://platform.claude.com/docs/zh-CN/manage-claude/app-attest">
    在 iOS 或 macOS 应用中

    可在一个工作区中访问 Messages 和令牌计数
  </Card>

  <Card title="开发者 API 密钥" image="https://platform.claude.com/docs/images/authentication/developer-api-key.svg" imageHeight={32} href="https://platform.claude.com/docs/zh-CN/manage-claude/api-keys">
    在没有身份提供商的服务器上，或在要求提供密钥的工具中

    可访问一个或多个工作区
  </Card>
</CardGroup>

CLI 登录、工作负载身份联合和 App Attest 会为您的代码提供一个短期访问令牌，用于您组织中的一个工作区（请参阅[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)）。无需创建、复制或轮换任何密钥。

使用工作负载身份联合时，您的代码以服务账户的身份运行：服务账户是您组织中一个非个人的具名身份。有关详细信息，请参阅工作负载身份联合页面上的[服务账户](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#service-accounts)。

对于 Web 应用，请参阅本页的[基于浏览器的应用程序](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#browser-based-applications)。

在云平台上，请使用该平台的凭据：

* [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)
* [Claude Models on Google Cloud](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/overview)
* [Microsoft Foundry 中的 Claude](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)
* [Amazon Bedrock 中的 Claude（`bedrock-mantle`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)，用于 `/anthropic/v1/messages` 处的 Messages API
* [Amazon Bedrock 上的 Claude（`bedrock-runtime`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)，用于 `InvokeModel` 和 `Converse` API，以及 `AnthropicBedrock` 等 SDK 客户端

## 使用 CLI 登录

在您自己的计算机上，您可以使用 `ant` CLI 登录，而无需创建密钥。

<Steps>
  <Step title="安装 CLI">
    <Tabs noDeepLinks>
      <Tab title="Homebrew (macOS)">
        ```bash
        brew install anthropics/tap/ant
        ```
      </Tab>

      <Tab title="curl (Linux/WSL)">
        对于 Linux 环境，请直接下载发布版二进制文件。

        ```bash
        VERSION=2.21.0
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
        您也可以使用 `go install` 从源代码安装 CLI，这需要 Go 1.26.11 或更高版本。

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
  </Step>

  <Step title="登录">
    ```bash CLI
    ant auth login
    ```

    您的浏览器随即打开。首次登录时，请先选择一个组织（如果您属于多个组织），然后选择一个工作区。
  </Step>
</Steps>

随后，CLI 会在您的计算机上为您所选的工作区存储一个访问令牌。您的代码如何发送该令牌取决于所用工具：

* **SDK 和 CLI：**&#x5B83;们会自行找到该令牌。不带参数创建的客户端会使用它（在 Java 中，使用 `fromEnv()`）。
* **cURL：**&#x5728;每个请求中添加 `-H "Authorization: Bearer $(ant auth print-credentials --access-token)"`。每次运行时，如果令牌已过期或即将过期，`ant auth print-credentials` 会先续订令牌。有关示例，请参阅 CLI 脚本编写和自动化页面上的[使用 CLI 凭据对 curl 请求进行身份验证](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/scripting#authenticate-curl-requests-with-cli-credentials)。

如果 `ant auth print-credentials` 警告无法续订令牌，请再次运行 `ant auth login`。

如果还设置了其他凭据，请参阅[使用哪个凭据](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#which-credential-is-used)。

要切换工作区或组织，请参阅 [CLI 身份验证选项](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)。该页面还介绍了如何在没有浏览器的计算机上登录。

## 工作负载身份联合

“Workload Identity Federation”（工作负载身份联合），即 WIF，让在 CI 中、服务器上或集群中运行的代码无需存储密钥即可调用 API。WIF 需要一个"identity provider"（身份提供商）：一种为您的工作负载提供已签名令牌以表明其身份的服务。GitHub Actions、AWS、Google Cloud 和 Kubernetes 都能做到这一点，许多平台将这类令牌称为 OIDC 令牌。有关 WIF 如何使用这些令牌，请参阅[工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)页面。

如果您的主机无法为代码提供此类令牌，请使用[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)。

WIF 由组织管理员在 Claude Console 中设置。要进行设置，请按照适用于您的身份提供商的指南操作，例如[在 GitHub Actions 中使用 WIF](https://platform.claude.com/docs/zh-CN/manage-claude/wif-providers/github-actions)。对于其他提供商，请参阅[身份提供商](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#identity-providers)。要了解设置的每个部分的作用，请参阅[设置联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#set-up-federation)。

## App Attest

App Attest 让 iOS 或 macOS 应用能够直接从设备调用 Claude，而应用内无需包含任何密钥。

要注册您的应用并了解 App Attest 的工作原理，请参阅[适用于 iOS 和 macOS 应用的 App Attest](https://platform.claude.com/docs/zh-CN/manage-claude/app-attest)。

## API 密钥

API 密钥是您创建并随每个请求发送的机密凭据。

API 密钥有两种，每种都以其主要用途命名：

| 密钥 | 适用范围 |
| ----- | ----- |
| **开发者 API 密钥** | 调用 Claude 的 API，例如 Messages、Files 和 Managed Agents |
| **Admin API 密钥** | 管理组织并生成组织报告的 API，例如 [Admin API](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api) 和 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) |

Admin API 密钥无法调用 Claude。Claude Console 将开发者 API 密钥称为"API 密钥"，并在其 **API 密钥** 页面上列出这些密钥。

要创建开发者 API 密钥，请参阅[获取您的 Claude API 密钥](https://platform.claude.com/docs/zh-CN/get-api-key)。有关开发者 API 密钥的类型（例如个人密钥和服务账户密钥）以及如何发送密钥，请参阅[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)。

## 使用哪个凭据

如果设置了 `ANTHROPIC_API_KEY`，SDK 和 CLI 会使用它，而不会查找 CLI 登录或工作负载身份联合凭据。您的代码传递给 SDK 的凭据优先于该变量。

要停止使用密钥，请按照以下步骤操作：

1. 在代码运行的所有位置取消设置 `ANTHROPIC_API_KEY`。
2. 要检查 CLI 现在使用哪个凭据，请运行 `ant auth status`（请参阅 CLI 身份验证选项页面上的[检查身份验证状态](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#check-authentication-status)）。

有关所有凭据的优先顺序（包括 `ANTHROPIC_AUTH_TOKEN` 和在代码中传递的凭据），请参阅 WIF 参考页面上的[凭据优先级](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#credential-precedence)。

## 基于浏览器的应用程序

请从您自己的后端调用 Claude API，而不是从在用户浏览器中运行的代码调用。任何使用网页的人都可以读取该页面代码中的凭据。通常，您的 Web 前端会调用您的后端，由后端持有凭据并调用 Claude API。

### 从浏览器发送的请求

直接从浏览器发送的请求是跨源（CORS）请求。只有当这些请求包含 `anthropic-dangerous-direct-browser-access: true` 标头时，API 才会接受它们。当您将 `dangerouslyAllowBrowser` 设置为 `true` 时，TypeScript SDK 会发送该标头。对于以这种方式暴露密钥可以接受的情况，请参阅 TypeScript SDK 指南中的[运行时支持](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/sdks/typescript#runtime-support)。

某些组织和工作区设置会阻止浏览器请求，即使带有该标头也不行。这些设置包括：

* [“Legacy zero data retention”（旧版零数据保留，即 Legacy ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)
* [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)

没有任何 Claude Console 设置可以覆盖此阻止。对于被阻止的请求，即使凭据有效，API 也会返回 401 `authentication_error`。错误消息以 `CORS requests are not allowed for this Organization` 开头。

`anthropic-dangerous-direct-browser-access` 标头规则和此阻止都仅适用于包含 `Origin` 标头的请求。浏览器会添加此标头，而服务器端 HTTP 客户端通常不会。

如果您的后端转发从浏览器发起的请求，请让后端创建一个新的请求发送到 Claude API。原样转发的请求会保留浏览器的 `Origin` 标头，因此 API 会将其视为来自浏览器的请求。
