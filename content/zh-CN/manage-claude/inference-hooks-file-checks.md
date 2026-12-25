---
title: 文件检查（beta）
url: https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks
description: 在成员于 claude.ai 上传的文件被存储之前，使用您的 AI 安全服务器对其进行检查。
---

文件检查会将成员在 claude.ai 上传的文件的详细信息发送到您的 AI 安全服务器。您的服务器可以在文件被存储或到达 Claude 之前允许或拒绝该上传。该请求称为文件帧，包含以下内容：

* 文件的元数据和敏感度标签，以及仅在 **Send file content** 开启时包含的文件内容
* 成员的 ID、电子邮件地址和[群组名称](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#user-groups)（均在可用时提供）
* 成员所使用的应用，以及应用发送的对话 ID（如有）

文件检查面向 Claude Enterprise 组织提供 beta 版，部分组织（例如使用支持 HIPAA 的 Enterprise 计划的组织）无法使用；请参阅[选择要检查的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#choose-what-to-check)。

安全团队无需检查完整文件即可检查 MIP 标签。请参阅[在不发送文件内容的情况下检查 Microsoft Purview 敏感度标签（MIP 标签）](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#check-labels-only)。

## 文件检查的工作原理

当**Check files**和**强制执行裁定**都开启时，在影子模式之外且在逐步发布百分比范围内，受覆盖的上传会经历以下步骤：

1. 成员在 claude.ai 上附加一个文件。
2. 如果文件超过您组织的[大小限制](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#choose-what-to-check)，Anthropic 默认会拒绝它。不会发送任何文件帧。
3. Anthropic 读取文件的[敏感度标签](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#check-labels-only)。
4. Anthropic 将一个[文件帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-file-frame)发送到您的 AI 安全服务器。仅当**Send file content**开启时，该帧才包含整个文件。上传会等待。
5. 您的服务器在您设置的**File verdict timeout (ms)** 内返回裁决。
6. 对于 `allow`，文件照常继续。对于 `deny`，该上传会被拒绝：Anthropic 不会存储该文件，也不会将该上传传递给 Claude。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 22
    wrappingWidth: 100
    padding: 10
---
flowchart LR
  accTitle: How a file check works
  accDescr: A member attaches a file. A file over the size limit gets no check and is refused by default. Otherwise, Anthropic reads its labels and sends a file frame to your server, which returns a verdict that allows or denies the upload.
  s1["1. A member attaches a file"] --> s2["2. Anthropic checks the size limit"]
  s2 --> s3["3. Anthropic reads the labels"]
  s3 --> s4["4. Anthropic sends a file frame, with content only if configured"]
  s4 --> s5["5. Your server returns a verdict"]
  s5 --> s6["6. Allow: proceeds. Deny: refused"]
  s2 --> refused["Over the limit: refused by default, no file frame sent"]
```

这些步骤展示的是您的服务器作出响应时的情况。如果服务器未响应，则由**失败处理**决定会发生什么；请参阅[设置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#set-up-inference-hooks)。文件检查与提示检查使用相同的端点、签名密钥和**失败处理**设置。[影子模式](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#shadow-mode)、逐步发布百分比和 **Limit by role** 同样适用于文件检查。

当文件被拒绝时，成员通常会看到一条消息，并且该文件不会被发送。他们可能需要先移除该文件，然后才能发送所输入的内容。拒绝后，消息通常是您服务器的 `deny_reason`，后跟您的[自定义提示词拦截消息](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#custom-blocked-prompt-message)。某些界面和旧版本的应用可能会改为显示一般性错误或不显示任何文本。

请告知您的成员：文件的详细信息会在他们附加文件时（而不是在发送消息时）发送到您的服务器。

## 文件检查覆盖的内容

文件检查覆盖以下上传（包括在 Claude Desktop 和移动应用中），但[文件检查不覆盖的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover)下列出的情况除外：

* 成员在聊天（包括[统一 Claude 体验](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization)中的聊天）或项目中附加的文件。应用自行读取的纯文本文件或代码文件是例外。关于新版项目，请参阅下一节。
* 成员从连接器附加并以文件形式存储的文件，例如图像。
* 成员保存的项目文档，或者成员计算机上的 Claude Code 或 Cowork 在使用该成员帐户登录时写入的项目文档。
* Claude 从其运行代码的环境保存到项目中的文件，例如电子表格。这不包括 Claude 在那里写入的项目文档。

本页未列出的上传可能不会被检查。零数据保留和客户管理的密钥不会改变文件检查的工作方式。

## 文件检查不覆盖的内容

文件检查覆盖 claude.ai 上的部分上传，但它并非严格的边界。它并不覆盖每个 Claude 产品，也不覆盖内容到达 Claude 的每一种方式。以下内容不会被检查，或不总是被检查：

* **聊天和项目以外的产品和界面。** Claude Code、Cowork、云端会话（包括以云端会话形式继续的聊天）、[新版项目](https://support.claude.com/en/articles/9517075)、Files API、Claude Tag 和 Claude in Chrome。
* **大文件。** 超过您大小限制的受覆盖文件不会产生文件帧，并且在影子模式下、逐步发布百分比之外或在[**Allow with no check**](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#choose-what-to-check)设置下，Anthropic 不会拒绝该文件。
* **并非由成员在 claude.ai 上传的内容。** Claude 通过连接器获取或发送的文件，或从已关联的计算机移动的文件。从已连接的来源（例如 Google Drive）同步的文本。来自 Slack、Microsoft Teams、Discord 或电子邮件的文件，以及会议内容。
* **应用以文本形式发送的文件。** 应用可以自行读取纯文本文件或代码文件，并将其文本随消息一起发送，在统一 Claude 体验中通常就是这样。粘贴的文本和语音文本也以同样方式发送。这些文本不会受到文件检查，并且可能在您的服务器作出响应之前就被存储。只有提示检查能够看到它，而对于较长的文本，提示检查可能只能看到一部分，或者什么也看不到，因此请保持**Check prompts and tool calls**开启。如果应用还上传了一份副本，拒绝该副本可能无法阻止该文本。

有意绕过检查的成员能够做到这一点。
