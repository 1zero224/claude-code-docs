---
title: Claude Tag Bundle 规则与限制
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits
description: Bundle 的附加、指令、仓库和插件的规则与限制，以及 API 拒绝更改的 Bundle 和组织。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

当您读取或更改 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 时，适用这些规则。有关每个错误代码及其修复方法，请参阅 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#errors)。

对于凭据和域名条目，本页仅涵盖 [API 无法更改的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) 和[更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)。其余内容请参阅 [Claude Tag 凭据字段和规则](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules)和 [Claude Tag 域名字段和规则](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules)。

## Bundle 对象

Bundle 对象保存 Bundle 的名称、描述和指令。它不保存该 Bundle 授予的访问权限。

(See `beta_claude_tag_bundle` on `beta/organization/claude_tag/bundles` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles#beta_claude_tag_bundle).)

## Bundle 附加

Bundle target（Bundle 目标）记录一个附加到某个 Slack 频道或 Slack 工作区的 Bundle。

(See `beta_claude_tag_bundle_target` on `beta/organization/claude_tag/bundles/targets` in [the API reference](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/targets#beta_claude_tag_bundle_target).)

当您[附加 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#attach) 或[分离 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#detach) 时，适用以下规则：

* **目标 ID：** 它是不透明的，并且从来不是频道或工作区自身的 ID。相同的 Bundle 与频道或工作区始终具有相同的目标 ID，即使在您分离后再次附加也是如此。
* **Bundle ID：** Bundle 目标不保存其 Bundle 的 ID，针对该目标的请求需要同时提供这两个 ID。
* **再次附加：** 一个 Bundle 最多附加到一个频道或工作区一次。重复附加会返回 `200` 以及现有的 Bundle 目标。
* **再次分离：** 重复分离会返回 `404`。
* **设置：** 这两种请求都不会更改频道或工作区的设置。
* **值班设置：** 对于[值班 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#on-call-bundle) 以及由[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)管理的频道或工作区，这两种请求都会返回 `400`。

以下请求通过 ID 及其 Bundle 的 ID 读取一个 Bundle 目标：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/targets/btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:targets retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --target-id btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH
  ```

  ```python Python
  client = anthropic.Anthropic()

  target = client.beta.organization.claude_tag.bundles.targets.retrieve(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(target.type)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const target = await client.beta.organization.claudeTag.bundles.targets.retrieve(
    "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(target.type);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var target = await client.Beta.Organization.ClaudeTag.Bundles.Targets.Retrieve(
      "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(target.Type.Raw());
  ```

  ```go Go
  client := anthropic.NewClient()

  target, err := client.Beta.Organization.ClaudeTag.Bundles.Targets.Get(
  	context.Background(),
  	"btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
  	anthropic.BetaOrganizationClaudeTagBundleTargetGetParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(target.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.targets.TargetRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = TargetRetrieveParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var target = client.beta().organization().claudeTag().bundles().targets()
          .retrieve("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH", params);

      IO.println(target.type().asString());
  }
  ```

  ```php PHP
  $client = new Client();

  $target = $client->beta->organization->claudeTag->bundles->targets->retrieve(
      targetID: 'btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$target->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  target_id = "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH"
  target = client.beta.organization.claude_tag.bundles.targets.retrieve(
    target_id,
    bundle_id: bundle_id
  )

  puts target.type
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let client = Client::from_env()?;

  let params = TargetRetrieveParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .target_id("btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH")
      .build();
  let target = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .targets()
      .retrieve(params)
      .await?;

  println!("{}", target.kind());
  ```
</CodeGroup>

## Bundle 指令

要更改 Bundle 的指令，请向 [更新 Bundle](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/update) 发送 `instructions` (csharp, go: `Instructions`)：

| JSON 正文中的值 | 结果 |
| ----- | ----- |
| 文本 | 替换指令，不做修剪 |
| 空字符串或 `null` | 清除指令 |
| 省略 | 不做任何更改 |

要清除指令，请发送空字符串，因为某些客户端会在请求中省略值为 `null` 的字段。

如果文本符合以下情况，更新会返回 `400`：

* 长度超过 10,000 字节（而非字符）的 UTF-8
* 非空但没有可见字符，例如仅包含空白的文本
* 包含隐藏字符，例如控制字符、方向格式字符或连续的不可见字符

制表符、换行符和回车符不算作隐藏字符。

当文本与已存储的指令完全相同时，API 会跳过对可见字符和隐藏字符的检查。

[正在运行的会话](https://claude.com/docs/claude-tag/concepts/glossary#session)会保留其启动时的指令。

Bundle 的指令永远不会出现在频道或工作区的设置中，即使您[读取频道中适用的设置](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/audit#read-what-applies)时也是如此。

频道或工作区的指令具有不同的[可接受值](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/setting-values#accepted-values)。例如，没有可见字符的文本会清除这些指令。

## 仓库条目

Bundle 的写入权限列表位于 `repositories` (csharp, go: `Repositories`) 中，只读列表位于 `read_only_repositories` (java, php: `readOnlyRepositories`; csharp, go: `ReadOnlyRepositories`) 中。

### 已连接的 GitHub 组织

什么算作已连接的 GitHub 组织取决于其主机：

* **github.com：** 该 GitHub 组织已安装 Claude 的 GitHub App，并已在 claude.ai 中连接。
* **已在 claude.ai 中设置的 GitHub Enterprise 主机：** 该 GitHub 组织已安装该主机的 GitHub App。

个人账户或已暂停的安装不算在内。在任一主机上，GitHub App 都能访问其安装所覆盖的仓库。

### 仓库条目格式

| 格式 | 所指代的内容 | 接受该格式的列表 |
| ----- | ----- | ----- |
| `owner/repo` | github.com 上的一个仓库 | 两者 |
| `owner/*` | GitHub App 在 `owner` 中能访问的每个仓库 | 写入权限 |
| `host/owner/repo`、`host/owner/*` | 与 `owner/repo` 或 `owner/*` 相同，但位于 GitHub Enterprise 主机上 | 写入权限 |

在这些格式中，`owner` 是一个 GitHub 组织，`host` 永远不是 `github.com`。`owner/*` 条目还涵盖 GitHub App 以后在该 GitHub 组织中能访问的仓库。

### 读取仓库

[获取 Bundle 仓库](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/repositories/retrieve) 返回两个列表，不分页。这些列表遵循以下规则：

* 具有写入权限的仓库仅出现在写入权限列表中。
* 条目使用请求时 GitHub 上的名称，因此当仓库或 GitHub 组织被重命名时，条目也会随之改变。
* 每个列表按 Unicode 码位排序，不区分大小写。

### 更新仓库

[更新 Bundle 仓库](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/repositories/update) 接受一个列表或两个列表。它会移除您发送的列表中省略的每个条目，包括在 claude.ai 中添加的条目。如果您保留了自己的列表副本，请先读取当前列表，并合并需要保留的条目。

| JSON 正文中的值 | 结果 |
| ----- | ----- |
| 条目列表 | 替换列表，忽略顺序、字母大小写和重复项 |
| 空列表或 `null` | 清除列表 |
| 省略 | 不更改该列表中的任何内容 |

要清除列表，请发送您客户端的空列表：

* **写入权限列表：** `[]` (go: `[]string{}`; java: `List.of()`; cli: `--repository '[]'`)
* **只读列表：** `[]` (go: `[]string{}`; java: `List.of()`; cli: `--read-only-repository '[]'`)

清除列表不会终止[移除后仍保留的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#access-that-a-removal-leaves)。更新也会影响正在运行的会话，但不会立即生效。

新增条目是指当前读取未在同一列表中返回的条目。将 `acme/*` 缩小为 `acme/api` 会新增一个条目。发送仅由较早读取返回的名称同样如此。

如果 API 拒绝任何条目，则不会存储任何内容。条目必须遵循以下规则：

* 每个新增条目都必须位于已连接的 GitHub 组织中。如果它指定的是一个仓库，则 GitHub App 必须能访问该仓库。
* 写入权限列表不能同时包含 `owner/*` 和同一所有者的某个仓库。
* 只读列表不能指定在同一请求中已被写入权限列表覆盖的仓库。
* 如果您只发送一个列表，新增条目不能覆盖该 Bundle 在另一个列表中保存的仓库。要移动仓库，请同时发送两个列表。

### 移除后仍保留的访问权限

从列表中移除仓库后，Claude 可能通过以下方式保留访问权限：

* **两种访问权限：** 用户可以在 claude.ai 中为一个仓库同时授予写入和只读访问权限。如果您仅从写入权限列表中移除它，它会出现在只读列表中。要移除两种访问权限，请发送两个都不包含它的列表。
* **其他 Bundle：** 如果会话的任一 Bundle 授予了写入权限，该会话就可以写入仓库，即使另一个 Bundle 仅授予只读访问权限也是如此。这包括 [Claude Tag 管理的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed)，例如频道自身的 Bundle。
* **正在运行的会话：** 会话会保留其已从仓库复制的内容。
* **未列出的访问权限：** Bundle 会保留所有[列表中未包含的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#unlisted-access)。

### 列表中未包含的访问权限

读取 Bundle 的仓库时，不会包含以下类型的访问权限：

| 访问权限 | 为何重要 |
| ----- | ----- |
| 对个人账户仓库的访问 | 可能是写入权限 |
| 通过使用 443 以外端口或设置了两次的 GitHub Enterprise 主机的访问 | 可能是写入权限 |
| 对已断开连接的 GitHub 组织的访问 | 如果连接恢复，可以重新生效并再次列出 |
| 对 GitHub App 不再能访问的仓库的访问 | 如果仓库恢复，可以重新生效并再次列出 |

即使您清除了两个列表，这些访问权限仍保留在 Bundle 中，因此请在 claude.ai 中更改它们。唯一的例外是，添加 `owner/*` 会移除对该 GitHub 组织中 GitHub App 不再能访问的仓库的访问权限。

## 已重命名的仓库

您自己保存的列表副本可能包含在 GitHub 上已更改的名称。API 会拒绝这样的旧名称，但如果该名称已被其他对象占用，则存在例外情况。[当旧名称被接受时](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#old-name-not-refused)，它可能会授予对另一个仓库的访问权限。

错误取决于发生了什么变化：

* **仓库被重命名：** 请求返回 `400` 以及 `repository_renamed`。
* **仓库被转移到另一个已连接的 GitHub 组织：** 请求可能返回相同的错误。
* **GitHub 组织被重命名：** 其以前的 `owner/*` 条目返回 `repository_not_available`。

对于 `repository_renamed`，`error.details.current_names` 字段将每个旧名称映射到当前名称。请更新您的列表并再次发送。

### 已存储的名称

Bundle 会按包含该仓库的列表最后一次更改时的名称来存储每个仓库的名称。该存储的名称会影响[何时接受旧名称](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#old-name-not-refused)。以下请求不会更新已存储的名称：

* 不做任何更改的请求
* 仅移除条目的请求（如果您的组织在美国境外存储数据）
* 仅移除条目的请求（如果您的组织使用、可能使用或无法检查是否使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)，即 CMEK）

### 当另一个仓库占用该名称时

假设 Bundle 包含 `acme/api`。该仓库被重命名为 `acme/api-v1`，而另一个仓库占用了名称 `acme/api`。结果取决于您发送的写入权限列表：

| 您发送的列表 | 结果 |
| ----- | ----- |
| `["acme/api"]` | 返回 `repository_renamed`，其中 `acme/api` 映射到 `acme/api-v1` |
| `["acme/api-v1"]` | 不做任何更改 |
| `["acme/api", "acme/api-v1"]` | 授予对两个仓库的访问权限 |

要仅授予对占用该名称的仓库的访问权限，请在一个请求中发送两个条目。然后，在下一个请求中发送 `["acme/api"]`。

### 何时接受旧名称

假设另一个仓库或 GitHub 组织占用了某个旧名称，并且您被允许添加它。在以下情况下，API 会接受该名称：

* 您同时发送了被重命名仓库的当前名称。
* 包含该仓库的列表在重命名后发生了更改，因此 Bundle 存储了新名称。
* 该仓库被重命名了两次，期间其[已存储的名称](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#stored-names)未被更新，而您发送的是中间名称。
* 该仓库已被删除或转移。
* 条目为 `owner/*`，且另一个已连接的 GitHub 组织占用了该名称。

此时该请求会产生两个效果：

* 它授予对占用该名称的对象的访问权限。
* 它会移除您省略的已重命名仓库或 GitHub 组织。

## 插件条目

Bundle 的插件位于 `plugin_ids` (java: `pluginIds`; csharp: `PluginIds`; php: `pluginIDs`; go: `PluginIDs`) 中。

[插件 API](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api) 以分页列表的形式返回您组织的插件 ID。它不适用于启用了 HIPAA 就绪的组织。

### 读取插件

[获取 Bundle Plugin](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/plugins/retrieve) 返回 Bundle 包含的所有内容，不分页。它不显示插件是否会加载。该列表可能包含以下条目，您可以原样发送回去：

* 添加后对成员隐藏的插件
* 因被删除、被内容扫描扣留或随其市场一起隐藏而停止加载的插件
* 通过 claude.ai 存储的非插件 ID 条目

### 更新插件

[更新 Bundle Plugin](https://platform.claude.com/docs/zh-CN/api/beta/organization/claude_tag/bundles/plugins/update) 会移除您省略的每个插件，并且您并不总是能够重新添加[已移除的插件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#removed-plugins)。

如果您保留了自己的列表副本，请先读取当前列表，并合并自您上次请求以来添加的插件。例如，在以下情况下，列表可能会在您的请求之间发生变化：

* 有人在 claude.ai 中编辑了该列表，[只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)不会阻止此操作。
* 有人连接了凭据。对于某些服务，claude.ai 随后会添加 Anthropic 为该服务提供的插件。

请求正文仅接受 `plugin_ids` (java: `pluginIds`; csharp: `PluginIds`; php: `pluginIDs`; go: `PluginIDs`)，任何其他字段都会返回 `400`。

| JSON 正文中的值 | 结果 |
| ----- | ----- |
| ID 列表 | 替换列表，忽略重复项 |
| 空列表或 `null` | 清除列表 |
| 省略 | 不做任何更改 |

要清除列表，请发送 `[]` (go: `[]string{}`; java: `List.of()`; cli: `--plugin-id '[]'`)。

更新无法重新排序插件。您保留的插件保持其现有顺序，新增的插件按您发送的顺序排在它们之后。

更新后启动的会话使用新列表。持续运行的会话不会获得新增的插件，并且可能会保留已移除的插件。

### 添加插件的条件

新增插件是指 Bundle 尚未包含的插件。API 仅检查新增插件，如果拒绝其中任何一个，则不会存储任何内容。[更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)可能无法添加任何插件。

除非每个新增插件都满足以下所有条件，否则请求会返回 `400` 以及 `plugin_not_available`：

* **所有者：** 插件归您的组织所有，或由 Anthropic 发布。您不能添加成员自己的插件。
* **市场：** 如果插件来自 Anthropic 发布的市场，则您的组织未隐藏该市场。
* **批准：** 某些来自 Anthropic 市场的插件还需要先在 claude.ai 中添加该市场或批准该插件。
* **扫描：** [内容扫描](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#content-scanning)未扣留该插件。
* **组：** 没有任何成员组为该插件设置了自己的[安装设置](https://platform.claude.com/docs/zh-CN/manage-claude/plugins-api#installation-settings)。
* **插件设置：** 没有管理员将该插件设置为 `not_available`。
* **市场默认值：** 如果插件没有组织范围的设置，则没有管理员将其市场的默认值设置为 `not_available`。
* **技能：** 您的组织未在 claude.ai 中关闭技能。Anthropic 为 Claude Tag 发布的插件不受此限制。

插件的设置也可能因为没有人进行选择而显示为 `not_available`。这并不会阻止您添加该插件。

### 已移除的插件

只有当您的组织没有[更改限制](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)时，API 才能恢复已移除的插件。该插件还必须仍然满足[添加插件的条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#plugins-you-can-add)。

为满足这些条件，您可能需要清除该插件的 `not_available` 设置或组设置，这可能会使更多成员可以使用该插件。请在清除这些设置之前记录它们，并在插件重新回到每个 Bundle 之后恢复它们。

## Bundle 限制

这些限制涵盖仓库和插件。[Bundle 指令](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#instructions)的规则中包含大小限制。

### 仓库限制

这些限制仅适用于新增条目的[仓库更新](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#what-you-can-send)。超出任一限制的请求会返回 `400` 以及 `repository_limit_exceeded`。

| 限制 | 值 |
| ----- | ----- |
| 您添加到的列表中不同条目的数量 | 1,000 |
| Bundle 在其中拥有访问权限的 GitHub 组织和个人账户 | 32 |
| 在一个 GitHub 组织或个人账户中单独指定的具有写入权限的仓库 | 5,000 |
| 在一个 GitHub 组织或个人账户中的只读仓库 | 5,000 |

`owner/*` 条目在 1,000 的限制中只计一次。其他限制还会计入[列表中未包含的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#unlisted-access)。

在 claude.ai 中填充的 Bundle 的列表可以包含超过 1,000 个条目。您可以读取这样的列表、将其发送回去，以及从中移除条目。要添加条目，请在同一请求中将列表减少到 1,000 个。

### 插件限制

| 限制 | 值 | 达到限制时 |
| ----- | ----- | ----- |
| 添加插件的请求中不同 ID 的数量 | 200 | 超出的请求会返回 `400` 以及 `plugin_limit_exceeded`。 |
| 会话在其所有 Bundle 中加载的插件 | 200 | 会话不再加载更多插件。 |

您仍然可以将长度超过 200 的列表原样或缩短后发送回去。

## API 无法更改的 Bundle

Bundle 的内容包括其指令、仓库、插件、凭据和域名条目。某些 Bundle 的内容只能在 claude.ai 中更改，因此请联系[可以在 claude.ai 中更改 Bundle 的人员](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#who-can-change)。

### 值班 Bundle

值班 Bundle 是 claude.ai 作为[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)的一部分所附加的 Bundle。您可以列出和读取它。更改其内容会返回 `400` 以及 `bundle_on_call`。

### 具有不受支持附加的 Bundle

API 可以更改附加到频道、群组私信、工作区或您的 Slack 默认值（claude.ai 中 Claude Tag 的 **Slack** 页面）的 Bundle。按名称将 Bundle 应用于频道的[频道规则](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-a-bundle-to-channels-by-name)也不会阻止更改。

大多数其他附加都不受支持，例如附加到项目或整个 Enterprise Grid。您可以删除此类 Bundle 的凭据，但对其内容的任何其他更改都会返回 `400` 以及 `bundle_attachment_not_supported`。

大多数不受支持的附加没有 Bundle 目标，因此 Bundle 的目标列表可能不会显示它们。

### Claude Tag 管理的 Bundle

API 不会列出 Claude Tag 为自身管理的 Bundle，针对它们的请求会返回 `404`。一个例子是频道自身的 Bundle，它由 Claude Tag 为频道创建，并由用户在 claude.ai 中更改。

### 谁可以在 claude.ai 中更改 Bundle

组织所有者和 [Claude Tag 管理员](https://claude.com/docs/claude-tag/concepts/glossary#claude-tag-admin)可以创建、编辑和删除 Bundle。只有组织所有者才能删除由频道规则应用的 Bundle。[频道管理员](https://claude.com/docs/claude-tag/concepts/glossary#channel-manager)和值班成员可以对某些 Bundle 进行有限的更改。

## 更改受限的组织

某些 Claude 组织无法向 Bundle 添加仓库、插件、凭据或域名条目。它们可能无法重新添加已移除的内容。响应取决于您的组织和请求：

* **替换仓库或插件：** 根据请求是新增内容还是仅移除内容，使用下表中对应的列。
* **添加或更新凭据或域名条目：** 使用新增内容的请求所对应的列，即使该请求是缩小或阻止访问也是如此。
* **删除凭据或域名条目：** 这些限制不会阻止此操作，但使用 CMEK 的组织可能会收到 `403`。

如果有多行描述了您的 Claude 组织，则由其中第一行决定响应。

| 您的组织 | 包含添加操作的请求 | 仅包含移除操作的请求 |
| ----- | ----- | ----- |
| 具有受限的合规配置，例如零数据保留 | `403` `compliance_configuration_restricted` | 同样的 `403`，所有 `POST` 均是如此 |
| 使用[客户管理的加密密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek)（CMEK） | `403` `compliance_configuration_restricted`、`400` `cmek_operation_unsupported` 或 `400` `cmek_not_ruled_out` | 可能返回 `403` |
| 已获准使用 CMEK，或其设置使 Anthropic 无法排除使用此类密钥的可能 | `400` `cmek_not_ruled_out` | 允许 |
| 将数据存储在美国境外 | 每次尝试均返回 `503` | 允许 |
| 未启用在云端运行 Claude 会话 | 可能返回 `403` `remote_sessions_not_enabled` | 允许 |

同时包含添加和移除操作的请求会被整体拒绝。这些检查不适用于读取操作，但使用 CMEK 的组织在任何请求上都可能收到不带 `error_code` 的 `403`。要了解您的组织可以更改哪些内容，请咨询您的 Anthropic 客户团队。
