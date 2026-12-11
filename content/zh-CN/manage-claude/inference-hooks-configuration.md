---
title: 配置推理钩子
url: https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration
description: 连接您的 AI 安全服务器，控制强制执行和逐步发布，并在 beta 阶段检查上传的文件及其 Microsoft Purview 敏感度标签（MIP 标签）。
---

<Note>
  “Inference hooks”（推理钩子）仅面向 Claude Enterprise 组织提供。配置推理钩子需要 `organization:manage` 权限，只有所有者和主要所有者角色拥有该权限。
</Note>

推理钩子会将您选择检查的内容发送到您选择的 AI 安全服务器，并在 Claude 处理每个内容之前将其挂起，等待允许或拒绝的裁决（verdict）。默认情况下，检查的是提示和工具调用。本页将逐步介绍如何开启该功能、连接您的服务器、选择要检查的内容以及控制强制执行。要了解推理钩子是什么以及何时使用它们，请参阅[推理钩子概述](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks)。要构建 AI 安全服务器本身，请参阅[开发推理钩子集成](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint)。

## 开始之前

您需要：

* claude.ai 中的 `organization:manage` 权限，只有**所有者**和**主要所有者**角色拥有该权限。**管理员**角色不具备该权限。
* 一个接受裁决请求的 AI 安全服务器 HTTPS 端点：使用 443 端口的 `https://` URL，位于可公开路由的主机上，且无需重定向即可访问。不支持反向隧道主机（ngrok 及类似的隧道服务）：Anthropic 的网络策略会阻止它们。请勿通过隧道进行测试；请将您的服务器托管在您控制的域名上。有关完整的[托管要求](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#receive-a-request)，以及如何构建服务器和验证签名请求，请参阅[开发推理钩子集成](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint)。

## 设置推理钩子

强制执行有三种状态：

* **关闭：** 当**强制执行裁定**关闭时，永远不会联系您的 AI 安全服务器，也不会检查任何内容。
* **影子模式：** 当**强制执行裁定**开启且**模式**设置为**影子模式**时，您的 AI 安全服务器会接收您选择检查的内容并返回裁决，但拒绝裁决不会阻止任何内容。
* **强制执行：** 当**强制执行裁定**开启且**模式**设置为**允许请求**或**阻止该请求**时，拒绝裁决会阻止请求。

以下步骤将一个新配置从关闭状态变为强制执行状态。

<Steps>
  <Step title="为您的组织允许推理钩子">
    在 claude.ai 中，打开**组织设置**下的**数据与隐私**页面，找到**推理钩子**部分。开启**在您的组织中允许**。

    开启此选项会解锁推理钩子设置页面，并始终强制将**强制执行裁定**置于关闭状态，因此允许该功能本身永远不会启动检查：即使是之前已开启强制执行的配置，在您于最后一步重新开启**强制执行裁定**之前也会保持不检查状态。
  </Step>

  <Step title="打开推理钩子设置页面">
    仍在**数据与隐私**中，打开**推理钩子**部分以进入推理钩子设置页面。该页面位于**数据与隐私**之下，而不是在设置导航中作为独立条目，因此其面包屑导航显示为**数据与隐私 / 推理钩子**。在您保存端点之前，页面会警告提示尚未被检查，并且**强制执行裁定**保持关闭，并带有**需要端点**标记。
  </Step>

  <Step title="配置您的端点">
    点击**配置**打开**设置端点**对话框，并输入**终端节点 URL**：即接收裁决请求的 `https://` URL。仅接受 `https://` URL。

    此时对话框不会要求填写其他内容：自定义请求标头在第 5 步中设置，故障处理在第 6 步中设置。点击**下一步**保存。保存端点后，该按钮将显示为**编辑**。
  </Step>

  <Step title="存储您的签名密钥">
    首次保存会生成您的 webhook 签名密钥，并仅显示一次。在点击**下一步**之前，请复制并安全地存储该密钥：该密钥之后无法再次获取，只能[轮换](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#rotate-your-signing-secret)。

    您的 AI 安全服务器使用此密钥来验证其收到的每个请求上的签名，包括下一步中的连接测试。有关验证流程，请参阅[验证签名](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#verify-the-signature)。
  </Step>

  <Step title="添加请求头并测试连接">
    在签名密钥对话框上点击**下一步**会重新打开端点对话框，此时多了两个控件：

    * **自定义请求标头：** 最多 16 个静态请求头，随每个裁决请求一起发送，以便您的 AI 安全服务器对调用方进行身份验证。请求头的值以加密方式存储，且不会再次显示；保存后，仅显示请求头名称。由于这些值是只写的，保存对请求头的任何更改都需要重新输入每个值。更改端点 URL 会清除所有已存储的请求头值，以确保您的凭据永远不会被发送到新的目标地址；更改 URL 后请重新输入这些值。请求头名称必须使用标准 HTTP 令牌字符，并使用 `-` 而非 `_`，且不得与保留名称冲突（请求帧相关的请求头，例如 `Content-*` 和 `Host`；代理和 cookie 请求头；客户端地址请求头，例如 `X-Forwarded-*`；`webhook-*` 签名请求头；以及 `X-Anthropic-*` 前缀）。值必须是可打印的 ASCII 字符。
    * **测试连接：** Claude 会将一个合成的测试提示发送到表单中当前填写的 URL 和请求头，而不是已保存的值，因此在测试之前请重新输入所有已存储的请求头值。测试成功时，结果会报告您的 AI 安全服务器针对该测试提示返回的是允许还是拒绝裁决，这样可以在您开始强制执行之前发现"默认拒绝一切"的情况。结果还会显示 Anthropic 为这一次测试请求测得的往返时间，该时间是在新连接上测得的，包含连接握手。该测试不会发送文件帧。裁决仅表明您的服务器作出了响应，并不表明它会检查文件帧或接受较大的请求体；请参阅**开启文件检查（beta）** 步骤。

    点击**保存**以存储您输入的所有请求头。

    常见的失败结果：

    | 结果 | 检查内容 |
    | ----- | ----- |
    | URL 被拒绝 | URL 未通过结构检查。请使用 443 端口上的 `https://` URL。 |
    | 私有或内部 IP | URL 的主机是私有或内部 IP 地址、IPv6 地址或 `localhost`。请使用可公开路由的主机。 |
    | 超时 | AI 安全服务器未在超时时间内返回裁决。 |
    | 传输错误 | DNS 解析、TLS 握手或连接失败，或者主机名解析为私有地址。 |
    | 非 200 状态 | AI 安全服务器返回了 200 以外的状态码。裁决必须以 HTTP 200 返回；重定向不会被跟随，并计为失败。 |
    | 无法解析的响应 | AI 安全服务器已响应，但响应体不是有效的裁决。 |
    | 需要签名密钥 | 您的组织没有签名密钥，因此测试请求将以未签名的方式发送。请点击**请求签名**下的**生成密钥**，然后再次测试。 |
  </Step>

  <Step title="选择故障处理和超时">
    在**失败处理**下，设置**模式**以选择当 AI 安全服务器无法访问或裁决超时时的处理方式：

    * **阻止该请求：** 当您的 AI 安全服务器无法提供裁决时停止推理（故障关闭）。
    * **允许请求：** 让请求在未经检查的情况下继续发送到模型（故障开放）。

    对于文件，**阻止该请求**会拒绝该文件，而**允许请求**会让该文件继续。在某些故障情况下，文件可能在任一设置下被拒绝，即使文件检查处于关闭状态。如果 Anthropic 无法读取您的组织是否可以使用推理钩子，文件会在**阻止该请求**下未经检查而继续，并且您的大小限制不适用。

    下拉菜单的第三个选项**影子模式**是一种逐步推出工具，而不是故障策略；请参阅[影子模式](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#shadow-mode)。

    然后在**Check prompts and tool calls**开关下设置**提示词裁定超时（毫秒）**：1 到 10,000 毫秒，默认为 5,000 毫秒。如果页面未显示该开关，则超时设置位于**失败处理**下。该预算涵盖整个交换过程，较慢的裁决会被视为服务器无法访问，因此请设置您的服务器能够可靠满足的最低值。即使**Check prompts and tool calls**处于关闭状态，您也可以更改它，因为**测试连接**和断路器的恢复检查也会使用它。文件检查有其自己的超时；请参阅[选择要检查的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#choose-what-to-check)。

    **模式**会在您选择选项时保存。要保存新的超时值，请点击**保存更改**。首次保存端点时，默认值为**允许请求**和 5,000 毫秒。
  </Step>

  <Step title="开启文件检查（beta）">
    <Warning>
      尚未针对文件帧进行更新的服务器通常会对文件帧回答 `allow`，因为协议要求它允许无法识别的帧类型。无论您的**失败处理**设置如何，这样的服务器都会允许所有文件；请参阅[向前兼容性](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#forward-compatibility)。
    </Warning>

    首先，为[文件帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-file-frame)添加您的规则。即使您的服务器只处理文件，也请让它对提示返回裁决：**测试连接**只发送一个测试提示，而在[断路器](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#circuit-breaker)跳闸后，恢复检查只会发送一个提示。如果您的服务器不响应该提示，断路器将保持跳闸状态，直到您重新开启**强制执行裁定**。

    若要先试用您的规则，请记下您的**模式**，然后使用[影子模式](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#shadow-mode)。没有仅针对文件的影子模式，因此它也会停止阻止提示和工具调用。若要继续对这些内容强制执行，请对每个文件帧返回 `allow`，并记录您本应返回的裁决。这样，失败的文件帧会计入断路器，并且一次跳闸也会停止提示检查。

    然后，开启**Check files**并确认。如有需要，请更改**Largest file size (MB)** 或**File verdict timeout (ms)**，并点击**保存更改**；请参阅[选择要检查的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#choose-what-to-check)。仅当您的服务器需要文件的字节内容时，才开启**Send file content**。服务器还必须能够接受[最大 64 MiB 的请求体](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#request-size)，否则请降低**Largest file size (MB)** 以使文件帧符合要求。
  </Step>

  <Step title="选择逐步发布百分比">
    在**发布**下，设置**已检查请求（%）**，以便在您启动 AI 安全服务器期间对一定百分比的请求运行检查。该值范围为 0 到 100：100 表示检查所有请求，0 表示关闭检查。

    每个请求针对其整个对话轮次只抽样一次，因此单个对话可能在不同轮次之间被部分检查。抽样百分比之外的请求和文件会在未经检查的情况下继续进行，即使故障处理设置为**阻止该请求**也是如此。
  </Step>

  <Step title="开启“强制执行裁定”">
    若要先针对实时流量评估裁决而不阻止任何人，请在开启强制执行之前将**模式**设置为**影子模式**（第 6 步）；请参阅[影子模式](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#shadow-mode)。

    开启**强制执行裁定**，使 Claude 对您开启的每项检查都以您的 AI 安全服务器的裁决为准，然后在对话框中确认，该对话框会重申您选择的故障处理方式。更改需要大约一分钟才能传达到每个 Anthropic 服务器；已在处理中的请求将按照旧设置完成。关闭它会停止所有检查，同样在大约一分钟内生效；您的配置会被保留。

    **Validate tool calls（验证工具调用）** 会将 Claude 每个响应中的工具调用发送到您的 AI 安全服务器，并在这些工具调用运行之前等待其裁决；请参阅[工具调用帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-tool-call-frame)。在新配置中，该选项默认开启。当**强制执行裁定**关闭时，它不起作用。当**Check prompts and tool calls**关闭时，它显示为关闭状态，且您无法更改它。与**强制执行裁定**一样，对它的更改传播到每台 Anthropic 服务器大约需要一分钟。

    如果您开启了文件检查，并且您服务器的记录看起来正确，请将**模式**恢复为您记下的模式；或者，如果您保持了原来的**模式**，请返回您的真实裁决。开始强制执行后，请等待大约一分钟。然后，在 claude.ai 的聊天中上传一个被您的规则拒绝的文件，并确认它被拒绝。请勿使用纯文本文件或代码文件，因为它可能不会受到文件检查。检查您服务器的记录是否显示了该拒绝。如果文件通过了，请查看**近期错误**、您的规则、**强制执行裁定**、**模式**、**已检查请求（%）** 以及 **Who is inspected**。
  </Step>
</Steps>

## 选择要检查的内容

在推理钩子设置页面上，选择要发送到您的 AI 安全服务器的内容。**强制执行裁定**是主控件，因此当它关闭时，这些开关都不会发送任何内容。

* **Check prompts and tool calls：** 将每个提示发送到您的服务器。该选项默认开启。
* **Validate tool calls：** 还会发送每个工具调用。该选项默认开启，并且仅在**Check prompts and tool calls**开启时才起作用。
* **Check files：** 为文件检查覆盖的每个文件发送一个文件帧，并等待裁决。该选项默认关闭。
* **Send file content：** 在上传路径可以发送完整文件的情况下，将整个文件添加到文件帧中。整个文件可能包含应用不会显示的部分。该选项默认关闭，并且只有在**Check files**开启时才能开启。请参阅[文件帧中的文件内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#file-frame-content)。

每个开关都会要求您确认，然后自行保存。

在开启**Check files**之前，请先更新您的服务器：允许未知帧的服务器会允许所有文件。[设置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#set-up-inference-hooks)中的**开启文件检查（beta）** 步骤介绍了具体做法。文件检查并不覆盖每一次上传；请参阅[文件检查覆盖的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-covers)。使用支持 HIPAA 的 Enterprise 计划的组织以及其他少数类型的组织无法使用文件设置（这些设置不会对其显示），也无法关闭**Check prompts and tool calls**。转到该计划的组织会失去其文件检查，且设置页面上不会有任何提示。

您可以在**Check files**下设置以下值，即使该开关处于关闭状态：

* **File verdict timeout (ms)：** 1 到 10,000 毫秒，默认为 10,000 毫秒。它涵盖整个交换过程（包括发送帧），较慢的裁决会被视为服务器无法访问。
* **Largest file size (MB)：** 1 到 30 之间的整数，默认为 30。您可以降低该限制，但不能将其提高到 30 以上。超过您限制的受覆盖文件会被拒绝，但[文件检查不覆盖的内容](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover)下列出的情况除外。此处 1 MB 指 1,048,576 字节。

要保存对其中任一项的更改，请点击**保存更改**或按 Enter。**放弃**会丢弃您的编辑。

同样在**Check files**下，**Files over the limit**（超出限制的文件）会立即保存您的选择，并设置超过您大小限制的受覆盖文件的处理方式：

* **Block (default)：** 拒绝该文件，但在影子模式下或逐步发布百分比之外的情况除外。
* **Allow with no check：** 在不发送文件帧的情况下让文件通过，因此成员可以通过使文件大于限制来跳过检查。

关闭**Check files**也会关闭**Send file content**，并且您的文件大小限制将不再适用。如果您重新开启它，**Send file content**会保持关闭，直到您再次开启它。

此处对开关或值的更改传播到每台 Anthropic 服务器大约需要一分钟。

### 在不发送文件内容的情况下检查 Microsoft Purview 敏感度标签（MIP 标签）

您的 AI 安全服务器可以仅根据文件的 “sensitivity labels”（敏感度标签）对文件作出裁决。当**Send file content**关闭时（这是默认设置），文件帧不包含文件的任何字节或文本。

这仅适用于文件帧。当**Check prompts and tool calls**开启时（这是默认设置），Anthropic 还会向您的服务器发送提示帧，而提示帧可能包含从您允许的文件中提取的文本。

如果关闭该开关，您的服务器将不会获得该文本。它也不会获得任何成员的提示、任何工具调用，或任何[应用放入消息中的文本](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover)，因此您的服务器不会检查其中任何一项。

请按照[设置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#set-up-inference-hooks)中的**开启文件检查（beta）** 步骤操作。在添加您的规则时，再添加一条规则，读取每个[文件帧](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#the-file-frame)中的 `file.sensitivity_labels.type`。Anthropic 会从 Word、Excel、PowerPoint 和 PDF 文件中读取 Microsoft Purview 信息保护标签。无论**Send file content**是开启还是关闭，它都会从文件自身的字节中读取这些标签。该帧会在 `sensitivity_labels.type` 中给出四种答案之一。您的规则如何处理每种答案由您的策略决定，并且策略必须说明如何处理 `not_checked` 和 `unreadable`。请将您不认识的值视为 `not_checked`。

| 答案 | 含义 | 需要考虑的事项 |
| ----- | ----- | ----- |
| `found` | `labels` 列出 Anthropic 找到的标签，最多 16 个。 | 将每个 `label_id` 与您的规则所阻止的标签的 GUID 进行比较，匹配时拒绝。文件仅注明所应用的标签，因此请同时列出每个子标签。Microsoft 的[创建和配置敏感度标签及其策略](https://learn.microsoft.com/purview/create-sensitivity-labels)介绍了如何列出它们。该列表可能为空或不完整，因此没有匹配并不表明该文件不带有您的任何标签。如果 `labels` 为空，请应用您针对无标签文件的策略。 |
| `unreadable` | 该文件可以带有标签，但 Anthropic 无法读取。 | 如果您的规则拒绝此答案，它会阻止没有标签的旧版 Office 文件。它还会阻止需要密码或密钥的加密新版 Office 文件和 PDF 文件（如果它们没有可读取的标签），以及因任何其他 `unreadable` 原因（例如文件损坏）而返回此答案的文件。如果允许此答案，文件就能绕过标签规则，因为人为操作可以导致此答案，例如对文件进行加密。 |
| `not_applicable` | Anthropic 不会从此类文件中读取标签，例如图像或文本文件。 | 标签无法提供关于它的任何信息。人为操作可以导致此答案，例如将带标签的文件放入 ZIP 文件中。请根据帧的其他字段（以及您发送的内容，如有）选择允许或拒绝。 |
| `not_checked` | Anthropic 未读取标签，或读取未完成。标签读取属于 beta 的一部分，在 Anthropic 暂停标签读取期间，可以带有标签的文件会返回此答案。 | 如果您的规则拒绝此答案，它有时会阻止无害的文件，因为 Anthropic 可能跳过读取，而读取也可能较慢或失败。如果允许此答案，每当读取被跳过或失败时（例如在暂停期间），带标签的文件都会通过。文件也可能被刻意构造以使读取失败。 |

拒绝 `unreadable` 的规则并不会阻止所有加密文件：无需密码即可打开的 PDF 文件通常返回 `found`，而加密的 ZIP 文件通常返回 `not_applicable`。有关每种答案、原因和字段，请参阅[文件帧中的敏感度标签](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#file-frame-sensitivity-labels)。

在依赖您的规则之前，请使用您组织已加标签的文件进行测试。

标签只是文件中的文本。任何能够编辑文件的人都可以更改或移除其标签。因此，标签规则能够发现失误，但无法防范有意绕过它的成员。请勿仅因未找到标签就允许文件。

## 影子模式

Shadow mode（影子模式）会针对实时流量运行您的钩子，以便您查看其裁决。您的 AI 安全服务器接收您选择检查的内容并返回裁决，与强制执行时完全相同，但拒绝裁决不会阻止任何内容：请求会继续发送到模型，即使您的服务器拒绝了它或无法访问。在开始强制执行之前，可以使用它根据您组织的真实流量调整策略。开启 **Validate tool calls** 后，您的服务器在影子模式下也会接收工具调用帧，且不会阻止任何工具调用。

开启**Check files**后，在影子模式下少数文件仍会被拒绝，例如当 Anthropic 无法读取您组织的设置时。

要使用影子模式，请在**失败处理**下将**模式**设置为**影子模式**，然后开启**强制执行裁定**，以便提示流向您的 AI 安全服务器。当它处于活动状态时，设置页面会显示**影子模式——不拦截**徽章。要退出影子模式，请将**模式**设置回**允许请求**或**阻止该请求**；一旦强制执行开启，裁决将再次被强制执行。

## 排除项

在 **Who is inspected（检查对象）** 下，开启 **Limit by role（按角色限制）** 后，选择要从推理钩子中排除的角色。被分配了被排除角色的成员，只有在该成员设置为**自定义角色**时才会被排除在检查之外。开启**Check files**后，被排除在外的成员也不会受到文件检查，且您的[大小限制](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks#what-a-file-check-doesnt-cover)不适用于该成员。只有您组织创建的自定义角色可以被排除；内置角色不在可选范围内。在角色选择器中选择这些角色（其占位文本为**选择要排除的角色**），并在角色管理页面（**管理角色**）中管理每个角色的持有者；更改排除项需要身份管理权限。该列表默认为空，在没有排除任何角色的情况下，每个受管控的请求都会被检查，除非 **Inspect（检查）** 设置为 **Only selected roles（仅限选定角色）**。

排除项适用于用户的交互式会话。对排除列表的更改会作为角色权限更改（`rbac_role_permission_added` 和 `rbac_role_permission_removed`）记录在您组织的[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中。

### 仅检查选定的角色

**Who is inspected** 部分中的所有内容都受一个开关 **Limit by role** 控制。当您开启该开关时，**Inspect** 的初始值为 **Everyone except excluded roles（除被排除角色外的所有人）**，并按上述方式在其下方选择要排除的角色。

若要先在组织的一部分中试用推理钩子，请开启 **Limit by role**，将 **Inspect** 设置为 **Only selected roles**，并在打开的对话框中选择角色。此后，只有设置为**自定义角色**且被分配了选定角色的成员才会被检查。设置为任何其他角色（例如**用户**或**所有者**）的成员不会被检查，即使他们被分配了选定角色。如果您被设置为**所有者**或**主要所有者**，这也包括您本人。在切换之前请移除所有排除的角色：一个组织只能使用排除项或选定角色之一，不能同时使用两者。切换后，请在 **Inspect** 下的角色选择器中添加或移除角色。若要恢复检查所有人，请关闭 **Limit by role**：确认后，这将移除所有排除的角色并关闭 **Only selected roles**。

当设置为 **Only selected roles** 时：

* **功能访问权限**为**所有功能**或**全部已正式发布**的自定义角色，与其他任何角色一样，只有在您选择它时才会计入。
* 如果没有任何设置为**自定义角色**的成员被分配了选定角色，则不会检查任何成员。
* 背后没有成员的请求不会被检查，例如使用 API 密钥发出的请求，以及 Slack 中的 Claude Tag 对话。

对 **Inspect** 的更改以及对受检查角色的更改会记录在您组织的[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中。

## 自定义提示词拦截消息

在**自定义提示词拦截消息**下，设置最多 500 个字符的自定义文本，当您的 AI 安全服务器拒绝请求或文件时，该文本会附加到最终用户看到的错误之后（通常是联系谁或在哪里申请例外）。最终消息由您的 AI 安全服务器针对每个请求的 `deny_reason`（如果存在）、一个空行，然后是此文本组成。在未配置自定义文本的情况下，内置默认消息会引导用户联系其管理员；您也可以完全关闭附加消息，使用户只看到 `deny_reason`。

## 监控您的 AI 安全服务器

推理钩子设置页面的端点健康区域显示：

* **端点状态：** 正常、已熔断、未强制执行，或在保存端点之前显示未配置。
* **每分钟失败次数：** 过去 2 分钟内 webhook 失败次数的平均值。
* **拦截率：** 拒绝裁决在您的 AI 安全服务器裁决中所占的比例，在逐步发布百分比低于 100 时显示。
* **熔断器已触发：** 断路器上次跳闸的时间（如果曾跳闸）。
* **近期错误：** 每个条目显示失败发生的时间、错误类型和类别。对于您的端点或与端点连接的问题，类别为 `webhook_error`；对于 Anthropic 系统内部的故障，类别为 `relay_error`。`DlpWebhookStatusError` 条目还可以显示您的 AI 安全服务器返回的 HTTP 状态以及 Anthropic 发送的请求体大小，例如 `HTTP 413` · `1.3 MB`。条目永远不会包含请求内容或您的端点 URL。该列表保留最近的 10 次失败，并在最后一次失败一小时后清除。

**近期错误**中的错误类型含义如下：

| 显示的错误 | 含义 | 是否计入断路器 |
| ----- | ----- | ----- |
| `DlpWebhookTimeoutError` · `webhook_error` | 您的 AI 安全服务器未在您设置的超时时间内返回裁决。 | 是 |
| `DlpWebhookStatusError` · `webhook_error` | 您的 AI 安全服务器返回了 200 以外的 HTTP 状态，例如重定向。 | 是 |
| `DlpWebhookResponseError` · `webhook_error` | 您的 AI 安全服务器返回了 200，但响应体不是有效的裁决，或大于 64 KiB。 | 是 |
| `DlpWebhookTransportError` · `webhook_error` | 在收到完整响应之前连接失败或中断：例如，主机名无法解析或解析为私有地址、连接被拒绝或重置，或 TLS 握手失败。Anthropic 一侧的网络问题也可能以这种方式显示。 | 否 |
| `DlpWebhookDisallowedAddressError` · `webhook_error` | 端点 URL 的主机是私有或内部 IP 地址、IPv6 地址或 `localhost`。解析为此类地址的主机名则会显示为传输错误。 | 是 |
| `DlpWebhookBlockedError` · `webhook_error` | 端点 URL 不是 443 端口上的 `https://` URL，或无法解析，因此未发送任何请求。 | 否 |
| `DlpWebhookRelayError` · `relay_error` | 故障发生在 Anthropic 系统内部，通常未联系您的 AI 安全服务器。 | 否 |

在影子模式下，任何错误都不会计入断路器。

该面板是尽力而为的：如果 Anthropic 无法读取计数器，它会显示零失败和无错误，而不是显示其自身的错误，因此看起来健康的面板本身并不能证明您的 AI 安全服务器是健康的。**每分钟失败次数**统计每一次失败，包括永远不会触发断路器的网络和 DNS 错误，因此它可能很高而**熔断器已触发**仍为空。

## 断路器

可归因于您的 AI 安全服务器的持续 webhook 失败会触发 circuit breaker（断路器）跳闸，从而停止强制执行：不再联系您的服务器，并且您的**失败处理**选择将应用于每个被检查的请求。如果选择了**阻止该请求**，您组织中的用户将被阻止，直到断路器重置。当断路器跳闸时，管理员也会在 claude.ai 通知中心收到通知。

失败的文件检查与失败的提示和工具调用检查计入同一个断路器，并且一次跳闸会停止所有类型的检查。来自您服务器的 HTTP `413` 属于失败。因此，如果**Send file content**已开启，而您的服务器拒绝较大的请求体，那么重复上传大文件可能会使断路器跳闸。此后，提示和文件将根据您的**失败处理**设置而失败或未经检查。请让您的服务器[接受完整请求大小](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#request-size)。如果做不到，请降低**Largest file size (MB)**，使文件帧保持在服务器可接受的范围内。

每次触发还会作为 `inference_hooks_circuit_breaker_tripped` 活动记录在您组织的[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中，以便您的安全团队或供应商可以通过他们已有的监控（例如接入该动态的 SIEM）针对触发事件发出警报。每次触发只记录一条活动，而不是每个受影响的请求各记录一条。记录功能要求为您的组织启用 Compliance API；请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)。

要恢复，请修复服务器，然后重新开启**强制执行裁定**以重置断路器。

熔断器也可以自行重置。从触发后 3 分钟开始，Anthropic 会检查您的服务器是否已恢复。它会在后台向您的服务器发送测试请求，频率最多约为每分钟一次。此过程不涉及任何用户请求。如果您的服务器返回有效的裁决（允许或拒绝均可），熔断器将重置，强制执行将恢复。否则，熔断器保持触发状态，检查将继续进行。该请求是一个提示，因此只处理文件的服务器也必须对其作出响应；请参阅[设置推理钩子](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-configuration#set-up-inference-hooks)中的**开启文件检查（beta）** 步骤。

只有在触发后您的推理钩子设置未发生更改的情况下，自动恢复才会运行。如果您在触发后更改了任何推理钩子设置（包括轮换签名密钥），检查将停止，熔断器将不再自行重置；请在服务器修复后重新开启**强制执行裁定**。自动恢复仅适用于触发情况：如果您自己关闭了**强制执行裁定**，强制执行将保持关闭状态，直到您重新开启它。

## 轮换您的签名密钥

点击**请求签名**下的**轮换密钥**以替换您的签名密钥。如果您的组织尚无密钥，该按钮会显示为**生成密钥**，并创建第一个密钥。轮换是即时切换的：新密钥会被生成并仅显示一次，旧密钥将无法再被获取，并且任何请求都不会同时使用两个密钥签名，因此不存在可依赖的重叠期。

使用先前密钥签名的请求在轮换后仍可能短暂到达；[验证签名](https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint#verify-the-signature)介绍了您的 AI 安全服务器应如何处理切换。

## 审计跟踪

推理钩子活动会记录在您组织的[活动源](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)中：配置更改、拒绝、断路器跳闸，以及因无法获得裁决而在未经检查的情况下继续处理的请求。最后一类仅在**强制执行裁定**开启且**模式**为**允许请求**时记录。其原因为 `endpoint_timeout`、调用您的 AI 安全服务器时出现任何其他问题时的 `endpoint_error`，或 Anthropic 一侧故障时的 `internal_error`。在**阻止该请求**或**影子模式**下，失败的请求不会被单独记录。断路器的自动恢复在任何模式下都不会被记录。断路器处于跳闸状态期间，不会记录任何按请求的推理钩子活动；跳闸活动即是活动源对该时间段的记录。拒绝记录带有标识符，可让您将每次拒绝与您自己系统中的对应记录关联起来。文件检查会为被拒绝的文件以及因无法获得裁决而继续处理的文件添加相同的记录。此类记录会注明其涉及的是文件，但不包含任何其他文件数据。因大小而被拒绝的文件，或在没有裁决的情况下被拒绝的文件，不会添加记录。因 Anthropic 无法读取您的组织是否可以使用推理钩子而继续处理的文件，也不会添加记录。

## 关闭推理钩子

关闭有两个级别：

* 在推理钩子设置页面上关闭**强制执行裁定**：在大约一分钟内，所有检查都会停止，不再有任何内容发送到您的 AI 安全服务器；已在处理中的请求将按照旧设置完成。设置页面仍然可用，因此您可以在处理 AI 安全服务器期间使用此方式暂停强制执行。
* 在**数据与隐私**设置中关闭**在您的组织中允许**：所有检查都会停止，并且推理钩子设置将变为不可用，直到您重新开启它。无论哪种方式，您的端点配置、自定义标头和签名密钥都会被保留；重新开启它会强制将**强制执行裁定**置于关闭状态并清除已跳闸的断路器，因此请在准备就绪时再次开启强制执行。

## 后续步骤

<CardGroup cols={2}>
  <Card title="文件检查（beta）" href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-file-checks">
    文件检查覆盖的内容。
  </Card>

  <Card title="开发推理钩子集成" href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks-endpoint">
    构建 AI 安全服务器：请求和裁决模式、签名验证以及操作语义。
  </Card>

  <Card title="推理钩子概述" href="https://platform.claude.com/docs/zh-CN/manage-claude/inference-hooks">
    推理钩子是什么、裁决往返如何工作，以及哪些内容会被发送到您的 AI 安全服务器。
  </Card>
</CardGroup>
