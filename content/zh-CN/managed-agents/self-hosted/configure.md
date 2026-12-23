---
title: 单点登录
url: https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure
description: 让用户和服务使用来自您的身份提供商的令牌调用您自托管的 Claude Managed Agents 服务器。
---

<Note>
  如需申请自托管 Claude Managed Agents 的访问权限，请联系您的 Anthropic 客户团队。如果您所属的 Claude Console 组织已获得访问权限，请[登录 Claude Console](https://platform.claude.com)并切换到该组织。然后重新加载此页面。
</Note>

默认情况下，您的服务器接受一个共享密钥，即[服务器 API 密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted#the-three-credentials)。使用 “single sign-on”（单点登录）时，每个用户或服务还可以使用来自您的 OpenID Connect (OIDC) 身份提供商的令牌调用服务器。服务器根据令牌中的组为调用方分配角色。服务器 API 密钥仍可作为管理员凭据使用。

本页面介绍如何添加您的身份提供商、各角色可执行的操作，以及如何让开发者从终端登录。

## 添加您的身份提供商

<Steps>
  <Step title="在您的身份提供商中注册服务器">
    将服务器注册为一个 API，并使用类似 `api://cma-server` 的标识符，然后让客户端为其请求令牌。
  </Step>

  <Step title="在设置文件中列出身份提供商">
    <Warning>
      某些提供商（例如 Google 和 GitHub Actions）会在同一个颁发者 URL 下为其所有客户签发令牌。对于这类提供商，外部人员可以获取针对您的受众的令牌，因此本步骤示例中的 `roles` 条目并不安全。如果您的提供商以这种方式工作，请在编写条目时遵循[与其他组织共享的提供商](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#shared-issuer)中的说明。
    </Warning>

    在[设置文件](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#where-settings-go)的 `auth.issuers` 下添加一个条目：

    ```yaml
    auth:
      issuers:
        - name: okta
          issuer_url: https://login.example.com/oauth2/default
          audiences: [api://cma-server]
          roles:
            - group: cma-admins
              role: admin
            - group: "eng-*"
              role: developer
    ```

    * `name` 用于在日志行中标识该颁发者，服务器还会将其记录为每个资源创建者的一部分。一旦有人创建了资源，就不要再更改它。
    * `issuer_url` 必须等于您令牌的 `iss` 声明。
    * `audiences` 列出令牌的 `aud` 声明可以携带的值，例如第一步中的标识符。
    * `roles` 将组映射到 `admin`、`developer` 或 `user`。匹配到的最高角色生效。

    有关其他字段，请参阅[颁发者条目](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#issuer-entries)。如果您的提供商是 Microsoft Entra ID，另请参阅 [Microsoft Entra ID](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#microsoft-entra-id)。
  </Step>

  <Step title="重启您的服务器并检查登录">
    [重启您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。调用方在任何接受服务器 API 密钥的路由上，以 `Authorization: Bearer <token>` 的形式发送令牌。

    对于每个经令牌验证的请求，服务器都会记录 `auth=oidc`、颁发者的 `name` 以及调用方的主体（`sub=`）。
  </Step>
</Steps>

### 如果登录失败

| 响应 | 原因 | 服务器日志行中包含 |
| ----- | ----- | ----- |
| `401` | 令牌未通过检查。日志行中有具体原因。 | `oidc token` |
| `403` | 令牌的组未匹配任何 `roles` 条目。 | `token holds no role` |

### Microsoft Entra ID

Entra ID 在两个方面与其他提供商不同。这两项设置都放在颁发者条目中：

* **用户身份：** Entra ID 会在每个客户端应用程序中为同一个人提供不同的 `sub`，因此使用默认值会将一个人记录为多个创建者。请设置 `subject_claim: oid`。
* **组：** 如果某人属于很多组，Entra ID 会在令牌中省略 `groups` 声明。这样该用户就不会匹配任何 `roles` 条目。为避免这种情况，请让 Entra ID 仅发出分配给该应用程序的组。或者在 Entra ID 中为用户分配应用角色，并设置 `groups_claim: roles`，让服务器读取应用角色来代替组。

### 与其他组织共享的提供商

如果您的提供商为其所有客户使用同一个 `issuer_url`，那么只有您的 `roles` 条目能将外部人员拒之门外。请在颁发者条目中遵循以下规则：

* 将 `groups_claim` 设置为一个其值仅由您自己的调用方持有的声明，例如 GitHub Actions 的 `repository_owner_id`。对于 Google，请使用 `sub`，因为 Google 的令牌不包含组。不要匹配 `email`，因为个人账户也可以使用公司地址。
* 将每个这样的值用引号括起来列为一个 `group`，不要使用 `*` 或 `?`。删除所有其他 `roles` 条目。
* 不要设置 `default_role`。

如果您自己的授权服务取代了内置角色，服务器将不会读取 `roles`，因此该服务必须拒绝外部人员。

## 各角色可执行的操作

| 角色 | 智能体、技能、会话、vault 和记忆存储 | 环境 |
| ----- | ----- | ----- |
| `admin` 以及服务器 API 密钥 | 查看和更改所有内容 | 创建、更改和删除环境，并创建其密钥 |
| `developer` 或 `user` | 仅查看和更改该调用方创建的内容 | 列出、读取环境，并在其中运行会话 |

`developer` 和 `user` 对这些资源拥有相同的访问权限。拥有这两种角色之一的调用方：

* **无法看到他人创建的资源。** 该资源不会出现在列表中，对其 ID 的请求所得到的响应与对未知 ID 的请求相同。这也包括在您启用单点登录之前使用服务器 API 密钥创建的所有内容。
* **无法与其他调用方或组共享资源。**

如果您的服务器在请求标头或智能体令牌中将会话元数据转发给其他服务，这两种角色就会有所不同。`developer` 可以将转发的键设置为任意值，而设置了其中某个键的 `user` 会收到 `403` 错误。这些服务可能依赖这些值，因此请仅将 `developer` 授予您信任其能选择这些值的人员。将 `user` 授予其他所有人。

请将 `admin` 映射到精确的组名。管理员还可以启动使用任何用户 vault 的会话。因此，请仅将该角色授予您信任其可接触每个用户 MCP 令牌的组。

## 让开发者从终端登录

开发者可以通过您的身份提供商登录，然后以自己的身份使用 `ant` CLI，而无需服务器 API 密钥。前两步由您完成，后两步由每位开发者完成。

<Steps>
  <Step title="在您的身份提供商中注册应用程序">
    注册一个具有以下特征的原生（“public”）应用程序：

    * 不设客户端密钥
    * 使用带 PKCE 的授权码授权方式
    * 重定向 URI 为 `http://127.0.0.1/callback`

    某些提供商需要使用[其他重定向 URI](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#other-redirect-uris) 之一。
  </Step>

  <Step title="将应用程序添加到颁发者条目">
    在颁发者条目中添加 `login_client_id` 和 `login_scopes`：

    ```yaml
    login_client_id: 0oa1b2c3d4e5f6g7h8i9
    login_scopes: [openid, cma-server.access]
    ```

    `login_scopes` 列出您的提供商签发 `aud` 声明位于颁发者条目 `audiences` 列表中的令牌所需的作用域。

    然后，[重启您的服务器](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)。
  </Step>

  <Step title="登录">
    每位开发者从解压后归档的顶层目录运行登录命令：

    ```bash
    ./cma-server-admin login https://cma.example.com
    ```

    服务器的 URL 必须使用 `https://`，或是指向 `localhost`、`127.0.0.1` 或 `::1` 的 `http://`。使用[其他重定向 URI](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#other-redirect-uris) 之一时，请在命令中添加相应的标志。

    该命令会在浏览器中打开提供商的登录页面，然后写入一个名为 `cma-server` 的 `ant` CLI 配置文件。
  </Step>

  <Step title="将 ant CLI 指向服务器">
    每位开发者为此服务器保留一个终端，并在其中将 `ANTHROPIC_BASE_URL` 设置为 `login` 所使用的 URL。新终端需要运行相同的命令：

    ```bash
    export ANTHROPIC_BASE_URL=https://cma.example.com
    ```

    如果不设置该变量，即使传入或激活了配置文件，`ant` 也可能将请求发送到 `api.anthropic.com` 而不是您的服务器。请求中的任何密钥、机密或其他数据也会一并发送到那里。例如，`ant beta:worker` 命令会忽略 `--profile`，而其他命令在执行 `ant auth logout` 后会停止使用活动配置文件。

    不要在该终端中运行 Claude Code 或 `docker compose`，因为它们会读取同一个变量。

    设置该变量后，`ant beta:worker` 命令会访问您的服务器。要在其他 `ant` 命令中使用该配置文件，请传入 `--profile cma-server`。如果您还使用 Claude Code，请确保默认配置文件是另一个配置文件。否则，Claude Code 可能会将您的令牌发送到 Claude API。
  </Step>
</Steps>

如果某位开发者的 worker 将其环境密钥发送到了 `api.anthropic.com`，请[替换该密钥](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/kubernetes#replace-an-environment-key-for-your-own-workers)。

令牌过期后，开发者需再次运行 `login`。要改为让 `ant` CLI 续期令牌，请将 `offline_access` 添加到 `login_scopes`。

### 其他重定向 URI

| 提供商 | 需注册的重定向 URI | 开发者需在 `login` 命令中添加的标志 |
| ----- | ----- | ----- |
| Microsoft Entra ID | `http://localhost/callback` | `-listen localhost:0` |
| 要求重定向 URI 中包含端口的提供商 | 使用固定端口的 URI，例如 `http://127.0.0.1:8123/callback` | `-listen 127.0.0.1:8123` |

要列出其他标志，请在 `login` 命令中添加 `-h`。

## 让用户登录您服务器上的控制台

您服务器上的控制台通过您为[终端登录](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/configure#let-developers-log-in-from-a-terminal)注册的应用程序让用户登录。要完成其设置，请参阅[设置登录](https://platform.claude.com/docs/zh-CN/managed-agents/self-hosted/console#set-up-sign-in)。
