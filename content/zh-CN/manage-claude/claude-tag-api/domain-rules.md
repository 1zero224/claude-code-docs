---
title: Claude Tag 域名字段和规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules
description: Bundle 域名条目的端点和字段，包括优先级顺序以及条目不涵盖的请求。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

当您[管理 Claude Tag Bundle 的域名](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains)时，适用这些字段和规则。有关每个错误代码及其修复方法，请参阅 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#domain-errors)。

## 域名端点

每个 URL 都以 `https://api.anthropic.com/v1/organizations/claude_tag/bundles/{bundle_id}` 开头。请发送 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#scopes)和 [Claude Tag API 标头](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#clients-and-headers)。

| 请求 | 作用 |
| ----- | ----- |
| `POST /domains` | 添加一个域名条目并返回该条目 |
| `GET /domains` | 以[分页列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#pagination)形式返回 Bundle 的域名条目 |
| `GET /domains/{domain_id}` | 返回一个域名条目 |
| `POST /domains/{domain_id}` | 更新一个域名条目并返回该条目 |
| `DELETE /domains/{domain_id}` | 删除一个域名条目，并在 `bundle_domain_id` (java: `bundleDomainId`; php: `bundleDomainID`; csharp, go: `BundleDomainID`) 中返回其 ID |

## 域名条目字段

API 参考和错误消息将域名条目称为 Bundle Domain。添加域名条目的请求接受以下字段：

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `match` (csharp, go: `Match`; rust: `request_match`) | Object | 必填。用于选择请求的[匹配字段](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#match)。 |
| `action` (csharp, go: `Action`) | Object | 必填。允许条目使用 `{"type": "allow"}`，阻止条目使用 `{"type": "block"}`。 |

响应中的域名条目包含相同的字段以及以下字段：

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `type` (csharp, go: `Type`; java: `_type()`) | String | 始终为 `bundle_domain`。 |
| `id` (csharp, go: `ID`) | String | 条目的 ID，以 `apr_` 开头。 |
| `bundle_id` (java: `bundleId`; php: `bundleID`; csharp, go: `BundleID`) | String | Bundle 的 ID。 |
| `match.condition` (csharp, go: `Match.Condition`; rust: `request_match.condition`) | String | 以 “Common Expression Language”（通用表达式语言），即 CEL 编写的针对请求的附加条件。如果没有条件，则为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`; go: `""`)。API 无法设置此字段。 |
| `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) | Boolean | 对于[只读条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#read-only)为 `true`。 |
| `created_at` (java, php: `createdAt`; csharp, go: `CreatedAt`)、`updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) | RFC 3339 时间戳 | 条目的添加时间和最后更改时间。 |

## 匹配字段

您可以在 `match` (csharp, go: `Match`; rust: `request_match`) 中发送的字段都是列表。如果一个请求与每个列表中的至少一项相符，则域名条目与该请求匹配。添加条目时，您省略的字段将使用其默认值：

| 字段 | 列出的内容 | 允许条目的默认值 | 阻止条目的默认值 |
| ----- | ----- | ----- | ----- |
| `hosts` (csharp, go: `Hosts`) | [主机](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#hosts) | 必填 | 必填 |
| `ports` (csharp, go: `Ports`) | 1 到 65,535 之间的端口号 | `443` | 所有端口 |
| `methods` (csharp, go: `Methods`; ruby: `http_methods`) | [HTTP 方法](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#methods) | `GET`、`HEAD`、`OPTIONS` | 所有方法 |
| `path_patterns` (java, php: `pathPatterns`; csharp, go: `PathPatterns`) | [路径模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#path-patterns) | 所有路径 | 所有路径 |

要匹配所有方法或路径，请为该字段发送 `null`。要使阻止条目匹配所有端口，请将 `ports` (csharp, go: `Ports`) 设置为 `null`。允许条目的端口必须是列表。[域名条目更新](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#updates)中提供了示例。

在 [Anthropic 托管的环境](https://claude.com/docs/claude-tag/concepts/glossary#environment)中，允许条目无法让 Claude 访问以下内容：

* 443 以外端口上的 HTTPS
* 非 HTTP 协议，例如 SSH
* 私有网络地址

### 主机

主机不能包含协议方案、端口或路径。请使用以下形式之一编写：

| 形式 | 匹配内容 |
| ----- | ----- |
| `example.com` | 仅该主机 |
| `*.example.com` | `example.com` 下任意深度的所有主机，但不包括 `example.com` 本身 |
| `*` | 所有主机 |

您只能在没有其他主机的允许条目中使用 `*`。在使用之前，请阅读 Claude Tag 文档中的[允许所有主机](https://claude.com/docs/claude-tag/admins/add-connections#allow-all-hosts)。

API 会拒绝不含点的名称（例如 `localhost`），以及覆盖顶级域的通配符（例如 `*.com`）。

### HTTP 方法

`methods` (csharp, go: `Methods`; ruby: `http_methods`) 接受 `GET`、`HEAD`、`POST`、`PUT`、`PATCH`、`DELETE` 和 `OPTIONS`。

阻止条目仅阻止其列出的方法。即使列出了全部七种方法，也不会阻止其他方法，例如 `PROPFIND`。要阻止所有方法，请将 `methods` (csharp, go: `Methods`; ruby: `http_methods`) 设置为 `null`。

要仅放行某些方法，请在指定该主机的允许条目中列出这些方法。如果有凭据或其他允许条目与其他方法匹配，这些方法仍会被放行。

### 路径模式

每个路径模式都是一个 [RE2 正则表达式](https://github.com/google/re2/wiki/Syntax)，与请求解码后且不含查询字符串的路径进行比较。

模式可以匹配路径中的任意位置，因此请以 `^` 开头，以便从开头进行匹配：

| 模式 | 匹配内容 |
| ----- | ----- |
| `/docs` | `/docs`、`/docs-old` 和 `/private/docs/plan` |
| `^/docs/` | `/docs/` 下的路径，但不包括 `/docs` 本身 |

## 优先级顺序

在 Anthropic 托管的环境中，[Agent Proxy](https://claude.com/docs/claude-tag/concepts/glossary#agent-proxy) 会按顺序检查以下层级。它会在第一个具有与请求匹配的域名条目或 [Bundle 凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials)的层级停止：

1. 附加到 Slack 频道的 Bundle，包括通过 claude.ai 中在多个频道应用 Bundle 的规则附加的 Bundle。
2. 附加到该频道所在工作区的 Bundle。
3. 附加到您的 Slack 默认值的 Bundle，这些 Bundle 涵盖所有工作区。
4. 附加范围更广的 Bundle，例如附加到您的组织的 Bundle。

结果取决于在该层级匹配的内容：

* **阻止条目：**&#x8BF7;求会被拒绝，即使同一层级的允许条目或凭据也与之匹配。
* **仅允许条目或凭据：**&#x8BF7;求会被放行。

如果没有任何内容与请求匹配，结果取决于其主机：

* **被允许条目限制为某些方法或路径的主机：**&#x8BF7;求会被拒绝。该条目可以位于上述任一层级。针对 `*` 的条目或仅按端口限制的条目不计算在内。
* **任何其他主机：**&#x4EC5;当环境的网络访问设置允许时，请求才会被放行。

此顺序有以下例外：

* 被允许条目放行的请求[通常仍会从更广泛的层级获得匹配的凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#allow-side-effects)。
* [只读条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#read-only)可能具有 API 不显示的优先级。
* 具有[仅限频道访问](https://claude.com/docs/claude-tag/admins/restrict-access#how-channel-only-works)的频道无法使用来自其工作区或更广泛层级的凭据。

### 在所有位置阻止某个主机

假设某个工作区的 Bundle 阻止了 `api.example.com`。如果附加到某个频道的 Bundle 允许该主机，该频道仍然可以访问它。要找出所有例外，请检查以下内容：

* 每个 Bundle 的允许条目，包括针对 `*` 和 `*.example.com` 的条目
* 每个 Bundle 的凭据
* claude.ai 中每个[频道自己的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-tag-managed)，因为 API 无法读取它
* 每个频道的环境，它控制一些[域名条目不涵盖的请求](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#not-covered)

### 允许条目何时会取消访问权限

允许条目可能会对已经正常工作的请求产生以下影响：

* **仅由环境允许的请求可能会被拒绝：**&#x9ED8;认情况下，允许条目将其主机限制为 `GET`、`HEAD` 和 `OPTIONS`。此时，发往其中某个主机的 `POST` 请求会被拒绝，除非有其他允许条目或凭据与之匹配。
* **请求可能会失去其凭据：**&#x540C;时匹配允许条目和凭据的请求通常会获得该凭据。在某些频道中（例如具有仅限频道访问的频道），请求可能会在不带凭据的情况下发出。不要为已有凭据匹配的请求添加允许条目。
* **某些工具可能会失败：**&#x41;gent Proxy 会解密发往条目主机的请求，这会使客户端证书和证书固定无法正常工作。对于某些 Anthropic 和 GitHub 主机（例如 `ghcr.io`），它还会移除 Claude 自行设置的 `Authorization` 标头。

### 阻止主机的一部分

尽可能阻止整个主机。仅阻止某些方法或路径有两个缺点：

* **可靠性较低：**&#x670D;务可能通过其他方法或路径提供相同的操作。
* **某些工具可能会失败：**&#x41;gent Proxy 会解密发往该主机其余部分的请求，[就像对允许条目所做的那样](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#allow-side-effects)。

## 域名条目不涵盖的请求

域名条目仅适用于通过 [Agent Proxy](https://claude.com/docs/claude-tag/concepts/glossary#agent-proxy) 的请求。在 Anthropic 托管的环境中，它们不会允许或阻止以下这类请求：

| 请求 | 控制方式 |
| ----- | ----- |
| Claude 使用其 fetch 工具打开的页面 | 环境的网络访问设置 |
| 纯 HTTP 请求和某些软件包安装 | 环境的网络访问设置 |
| GitHub 上的 API 请求和 Git 操作 | [Claude 可以使用的仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories) |
| Web 搜索 | 无网络设置，因为它在 Anthropic 的服务器上运行 |

要防止 fetch 工具和纯 HTTP 请求访问被阻止的主机，您还必须使用[不允许该主机的环境](https://claude.com/docs/claude-tag/admins/add-connections#broad-web-access-through-the-environment)。

### 自托管环境

在您托管的环境中，仅当其会话通过 Agent Proxy 发送请求时，域名条目才适用。有关您自行运行的代理，请参阅 Claude Code 文档中的[自托管 Agent Proxy](https://code.claude.com/docs/zh-CN/self-hosted-agent-proxy)。

## 域名条目更新

更新接受 `match` (csharp, go: `Match`; rust: `request_match`)、`action` (csharp, go: `Action`) 或两者，并遵循以下规则：

* **您省略的字段：**&#x4FDD;留其原值，包括 `match` (csharp, go: `Match`; rust: `request_match`) 内的字段。
* **您发送的列表：**&#x6BCF;个列表都会替换已存储的列表。
* **在允许和阻止之间切换：**&#x5728;与新 `action` (csharp, go: `Action`) 相同的请求中发送 `ports` (csharp, go: `Ports`)、`methods` (csharp, go: `Methods`; ruby: `http_methods`) 和 `path_patterns` (java, php: `pathPatterns`; csharp, go: `PathPatterns`)。否则，请求将返回 `400` 且不带错误代码。
* **回传您读取的条目：**&#x4EC5;发送 `match` (csharp, go: `Match`; rust: `request_match`) 和 `action` (csharp, go: `Action`)，并省略 API 无法设置的 `match.condition` (csharp, go: `Match.Condition`; rust: `request_match.condition`)。

以下请求将允许条目转换为阻止条目，阻止发往其主机的所有请求：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "match": {"ports": null, "methods": null, "path_patterns": null},
      "action": {"type": "block"}
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e \
    --match '{ports: null, methods: null, path_patterns: null}' \
    --action '{type: block}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.update(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"ports": None, "methods": None, "path_patterns": None},
      action={"type": "block"},
  )

  print(domain.action.type)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.update(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    {
      bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match: { ports: null, methods: null, path_patterns: null },
      action: { type: "block" }
    }
  );

  console.log(domain.action.type);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Domains;

  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Update(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      new()
      {
          BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq",
          Match = new()
          {
              Ports = null,
              Methods = null,
              PathPatterns = null,
          },
          Action = new BetaClaudeTagBundleDomainBlock(),
      }
  );

  Console.WriteLine(domain.Action.Type);
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Update(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainUpdateParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  		Match: anthropic.BetaClaudeTagBundleDomainMatchUpdateParam{
  			Ports:        param.NullSlice[[]int64](),
  			Methods:      param.NullSlice[[]anthropic.BetaClaudeTagBundleDomainMethod](),
  			PathPatterns: param.NullSlice[[]string](),
  		},
  		Action: anthropic.BetaClaudeTagBundleDomainActionUnionParam{
  			OfBlock: &anthropic.BetaClaudeTagBundleDomainBlockParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.Action.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainBlock;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchUpdate;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchUpdate.builder()
          .ports(Optional.empty())
          .methods(Optional.empty())
          .pathPatterns(Optional.empty())
          .build();
      var params = DomainUpdateParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .match(match)
          .action(BetaClaudeTagBundleDomainBlock.builder().build())
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .update("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(domain.action().type());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->update(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['ports' => null, 'methods' => null, 'pathPatterns' => null],
      action: ['type' => 'block'],
  );

  echo "{$domain->action->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  domain = client.beta.organization.claude_tag.bundles.domains.update(
    domain_id,
    bundle_id: bundle_id,
    match: { ports: nil, http_methods: nil, path_patterns: nil },
    action: { type: :block }
  )

  puts domain.action.type
  ```

  ```rust Rust
  use anthropic::{
      Client, Nullable,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainAction, BetaClaudeTagBundleDomainMatchUpdate, DomainUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let every_request = BetaClaudeTagBundleDomainMatchUpdate::new()
          .ports(Nullable::Null)
          .methods(Nullable::Null)
          .path_patterns(Nullable::Null);
      let params = DomainUpdateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
          .request_match(every_request)
          .action(BetaClaudeTagBundleDomainAction::block())
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .update(params)
          .await?;

      println!("{}", domain.action.kind());
      Ok(())
  }
  ```
</CodeGroup>

## 只读条目

API 可以读取 `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) 为 `true` 的域名条目，但更新或删除操作会返回 `400` 并附带 [`domain_read_only`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#domain-read-only)。如果条目具有此 API 无法设置的设置，则该条目为只读，例如以下设置：

* 条件，显示在 `match.condition` (csharp, go: `Match.Condition`; rust: `request_match.condition`) 中
* 自身的优先级，它会改变条目在[优先级顺序](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#order)中的位置
* 审批要求

需要审批的条目会显示为阻止条目，并像阻止条目一样拒绝请求。没有任何字段能将其与其他只读阻止条目区分开来。

`read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) 与 [Claude Tag 只读模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/read-only-mode)以及 claude.ai 中的 **Read-only** 标签无关。该标签描述的是条目允许的方法。

## 域名限制

您可以添加域名条目，直到一个 Bundle 包含 500 个条目为止，其中包括人员添加的条目。再添加条目的请求将返回 `400` 并附带 `domain_limit_exceeded`。

超出以下任一限制的请求将返回 `400` 且不带错误代码：

| 字段 | 限制 |
| ----- | ----- |
| `match` 中的每个列表 | 1–100 项 |
| 每个路径模式 | 1–1,024 字节 |
