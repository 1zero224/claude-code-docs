---
title: 获取您的 Claude API 密钥
url: https://platform.claude.com/docs/zh-CN/get-api-key
description: 在 Claude Console 中为 Claude API 创建开发者 API 密钥，妥善保存，并在您的环境中进行设置。
---

“Developer API key”（开发者 API 密钥）是一种让您的代码能够调用 Claude 的秘密凭据。以下步骤将在 Claude Console 中创建一个密钥，并将其设置到 `ANTHROPIC_API_KEY` 环境变量中，SDK 和 CLI 会读取该变量。

**这是您需要的密钥吗？** “Developer API key”（开发者 API 密钥）用于调用 Claude，而 [Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys)用于管理组织。如需比较两者，请参阅[两种 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#api-keys)。

**您可能不需要密钥。** 要选择不使用密钥的方法，请参阅身份验证页面上的[选择您的方式](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#choose-your-path)。

## 开始之前

您的角色必须允许您创建密钥。要查看哪些角色可以创建密钥，请参阅开发者 API 密钥页面上的[谁可以创建哪种密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#who-can-create-which-key)。

## 创建开发者 API 密钥

<Steps>
  <Step title="登录 Claude Console">
    前往 [Claude Console](https://platform.claude.com/) 并登录，如果您还没有账号，请创建一个。
  </Step>

  <Step title="打开 API 密钥页面">
    在 Claude Console 中，打开 [API 密钥](https://platform.claude.com/keys/api-keys)页面（`platform.claude.com/keys/api-keys`）。
  </Step>

  <Step title="创建密钥">
    点击**创建密钥**。如果对话框首先提供了其他连接方式，请点击**其他位置**或**使用 API 密钥继续**。然后，为密钥命名并选择其设置：

    * **到期时间：**&#x5BC6;钥的有效期。之后无法更改（请参阅开发者 API 密钥页面上的[密钥过期](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-expiration)）。

    * **已关联账户：**&#x5BC6;钥以谁的身份执行操作（请参阅开发者 API 密钥页面上的[密钥类型](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)）：

      * 您的名字，标记&#x4E3A;**（您）**，用于个人密钥。
      * 某个服务账户，用于服务账户密钥。只有组织管理员可以选择服务账户。
      * **未链接**，用于旧版工作区密钥。请勿将其用于新的集成。

    * **范围：**&#x5BC6;钥可在其中使用的工作区。如果密钥需要用于多个工作区，请选择**组织**。选择该项后，每个 Claude API 请求都必须在 `anthropic-workspace-id` 标头中指定一个工作区（请参阅开发者 API 密钥页面上的[选择工作区](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#select-a-workspace)）。
  </Step>

  <Step title="复制并保存密钥">
    Console 仅显示一次完整密钥。请复制它并将其保存在安全的地方，例如密钥管理器中。如果您丢失了密钥，请创建一个新密钥。
  </Step>
</Steps>

如果**创建密钥**按钮缺失或被禁用，则可能是您的角色不允许此操作，或者组织管理员已关闭密钥创建功能。要了解原因及处理方法，请参阅开发者 API 密钥页面上的[谁可以创建哪种密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#who-can-create-which-key)。

这些步骤适用于 Claude API。如果您通过[云平台](https://platform.claude.com/docs/zh-CN/api/overview#claude-api-vs-cloud-platforms)使用 Claude，请改为按照该平台的身份验证步骤操作。

## 使用您的开发者 API 密钥

将密钥设置为当前 shell 会话的环境变量：

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

SDK 和 CLI 会自动读取 `ANTHROPIC_API_KEY`。要为每个新 shell 设置该变量，或在 Windows 上进行设置，请参阅 CLI 身份验证选项页面上的 [API 密钥](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#api-key)。

要使用您的密钥运行文档中的 cURL 示例，请参阅开发者 API 密钥页面上的[使用密钥运行文档中的示例](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#run-the-docs-samples-with-a-key)。

有关密钥类型、过期时间以及使用 Admin API 管理密钥的信息，请参阅[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)。

## 后续步骤

<CardGroup cols={2}>
  <Card title="开始使用 Claude" icon="code" href="https://platform.claude.com/docs/zh-CN/get-started">
    向 Claude 发出您的第一个请求。
  </Card>
</CardGroup>
