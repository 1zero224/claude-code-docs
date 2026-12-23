---
title: 管理 Claude Tag Bundle 的域名
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains
description: 允许或阻止 Claude 对某个主机的请求，并读取、更新或删除 Bundle 的域名条目。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

“Domain entry”（域名条目）用于允许或阻止 Claude 向其所列主机发出的网络请求。将条目添加到 [Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 中，以控制 Claude 可以访问哪些服务。

## 何时使用域名条目

在以下情况下使用域名条目：

* 希望 Claude 调用无需凭据的服务，例如状态 API
* 需要阻止 Claude 对某个主机的请求
* 必须审计某个 Bundle 允许或阻止了哪些主机

如果该服务需要密钥或密码，请改为[添加凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#add)。与凭据匹配的请求无需域名条目。

## 域名条目的工作原理

假设 Claude 在您的支持频道中运行 `curl` 来检查 `status.example.com`。该请求会经过 [Agent Proxy](https://claude.com/docs/claude-tag/concepts/glossary#agent-proxy)，即 Claude Tag 的网络层。与请求匹配的允许条目会放行该请求，而阻止条目会拒绝该请求。

如果有多个条目或凭据匹配，[优先级顺序](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#order)会将频道的 Bundle 置于其工作区的 Bundle 之前。在同一层级上，阻止条目优先。

如果没有任何匹配项，Agent Proxy 会遵循[频道环境](https://claude.com/docs/claude-tag/concepts/glossary#environment)（即 Claude 工作所在的沙箱）的网络访问设置。但如果某个条目指定了 `status.example.com` 并且只允许部分方法（默认情况）或路径，Agent Proxy 会拒绝对该主机的不匹配请求。

## 开始之前

除了 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)之外，您还需要以下内容：

* **作用域：** `ANTHROPIC_API_KEY` 中的 Enterprise Admin API 密钥需要 `read:claude_tag` 才能读取，需要 `write:claude_tag` 才能进行更改。
* **Bundle ID：** [查找 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles) 以获取其 `capp_` ID。
* **附加：** 将该 Bundle [附加](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#attach)到其条目应生效的每个频道或工作区。

## 允许主机

添加允许条目，让 Claude 能够访问某个主机。默认情况下，它只允许端口 443 上的 `GET`、`HEAD` 和 `OPTIONS` 请求。

<Warning>
  如果环境已经允许该主机，[允许条目可能会收回访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#allow-side-effects)，例如使客户端证书无法正常工作，或拒绝 `POST` 请求。若要保持某个方法或端口可用，请在[匹配字段](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#match)中列出它。
</Warning>

使用 `allow` 操作发送主机：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "match": {"hosts": ["status.example.com"]},
      "action": {"type": "allow"}
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --match '{hosts: [status.example.com]}' \
    --action '{type: allow}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"hosts": ["status.example.com"]},
      action={"type": "allow"},
  )

  print(domain.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      match: { hosts: ["status.example.com"] },
      action: { type: "allow" }
    }
  );

  console.log(domain.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Domains;

  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Match = new() { Hosts = ["status.example.com"] },
          Action = new BetaClaudeTagBundleDomainAllow(),
      }
  );

  Console.WriteLine(domain.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleDomainNewParams{
  		Match: anthropic.BetaClaudeTagBundleDomainMatchParam{
  			Hosts: []string{"status.example.com"},
  		},
  		Action: anthropic.BetaClaudeTagBundleDomainActionUnionParam{
  			OfAllow: &anthropic.BetaClaudeTagBundleDomainAllowParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainAllow;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchParam.builder()
          .addHost("status.example.com")
          .build();
      var params = DomainCreateParams.builder()
          .match(match)
          .action(BetaClaudeTagBundleDomainAllow.builder().build())
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(domain.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['hosts' => ['status.example.com']],
      action: ['type' => 'allow'],
  );

  echo "{$domain->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain = client.beta.organization.claude_tag.bundles.domains.create(
    bundle_id,
    match: { hosts: ["status.example.com"] },
    action: { type: :allow }
  )

  puts domain.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainAction, BetaClaudeTagBundleDomainMatchParam, DomainCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let params = DomainCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .request_match(BetaClaudeTagBundleDomainMatchParam::new([
              "status.example.com",
          ]))
          .action(BetaClaudeTagBundleDomainAction::allow())
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .create(params)
          .await?;

      println!("{}", domain.id);
      Ok(())
  }
  ```
</CodeGroup>

响应是该条目，其中包含其 ID 并填入了默认值：

```json Response
{
  "type": "bundle_domain",
  "id": "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "match": {
    "hosts": ["status.example.com"],
    "ports": [443],
    "methods": ["GET", "HEAD", "OPTIONS"],
    "path_patterns": null,
    "condition": null
  },
  "action": { "type": "allow" },
  "read_only": false,
  "created_at": "2026-12-16T10:12:45Z",
  "updated_at": "2026-12-16T10:12:45Z"
}
```

要匹配子域，请使用[通配符主机](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#hosts)。要只匹配部分路径，请添加[路径模式](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#path-patterns)。

如果请求失败，请参阅 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#domain-errors)。

## 阻止主机

添加阻止条目，以拒绝对 Claude 原本可以访问的主机的请求。默认情况下，它会匹配所有端口、方法和路径。

<Warning>
  阻止条目并不能阻止访问主机的所有方式，例如使用 Claude 的 fetch 工具打开页面。在依赖阻止条目之前，请查看[域名条目不涵盖的请求](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#not-covered)。
</Warning>

使用 `block` 操作发送主机：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{
      "match": {"hosts": ["uploads.example.com"]},
      "action": {"type": "block"}
    }'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --match '{hosts: [uploads.example.com]}' \
    --action '{type: block}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"hosts": ["uploads.example.com"]},
      action={"type": "block"},
  )

  print(domain.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      match: { hosts: ["uploads.example.com"] },
      action: { type: "block" }
    }
  );

  console.log(domain.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Domains;

  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          Match = new() { Hosts = ["uploads.example.com"] },
          Action = new BetaClaudeTagBundleDomainBlock(),
      }
  );

  Console.WriteLine(domain.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleDomainNewParams{
  		Match: anthropic.BetaClaudeTagBundleDomainMatchParam{
  			Hosts: []string{"uploads.example.com"},
  		},
  		Action: anthropic.BetaClaudeTagBundleDomainActionUnionParam{
  			OfBlock: &anthropic.BetaClaudeTagBundleDomainBlockParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainBlock;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchParam.builder()
          .addHost("uploads.example.com")
          .build();
      var params = DomainCreateParams.builder()
          .match(match)
          .action(BetaClaudeTagBundleDomainBlock.builder().build())
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(domain.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['hosts' => ['uploads.example.com']],
      action: ['type' => 'block'],
  );

  echo "{$domain->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain = client.beta.organization.claude_tag.bundles.domains.create(
    bundle_id,
    match: { hosts: ["uploads.example.com"] },
    action: { type: :block }
  )

  puts domain.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainAction, BetaClaudeTagBundleDomainMatchParam, DomainCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = DomainCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .request_match(BetaClaudeTagBundleDomainMatchParam::new([
              "uploads.example.com",
          ]))
          .action(BetaClaudeTagBundleDomainAction::block())
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .create(params)
          .await?;

      println!("{}", domain.id);
      Ok(())
  }
  ```
</CodeGroup>

频道的 Bundle 可以允许其工作区的 Bundle 所阻止的主机，因此请检查每个 Bundle，以[在所有位置保持主机被阻止](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#blocked-everywhere)。

[仅阻止主机的一部分](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#block-side-effects)可靠性较低，并且可能会导致某些工具无法正常工作。

## 读取 Bundle 的域名条目

列出条目以审计它们或查找 ID：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains list \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  domains = client.beta.organization.claude_tag.bundles.domains.list(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  # 根据需要自动获取更多页面。
  for domain in domains:
      print(domain.id, domain.match.hosts)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domains = await client.beta.organization.claudeTag.bundles.domains.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for await (const domain of domains) {
    console.log(domain.id, domain.match.hosts);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.Bundles.Domains.List(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  await foreach (var domain in page.Paginate())
  {
      Console.WriteLine($"{domain.ID} {string.Join(", ", domain.Match.Hosts)}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  domains := client.Beta.Organization.ClaudeTag.Bundles.Domains.ListAutoPaging(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleDomainListParams{},
  )

  for domains.Next() {
  	domain := domains.Current()
  	fmt.Println(domain.ID, domain.Match.Hosts)
  }
  if err := domains.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var domains = client.beta().organization().claudeTag().bundles().domains()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq");

  for (var domain : domains.autoPager()) {
      IO.println(domain.id() + " " + domain.match().hosts());
  }
  ```

  ```php PHP
  $client = new Client();

  $domains = $client->beta->organization->claudeTag->bundles->domains->list(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  // 根据需要自动获取更多页面。
  foreach ($domains->pagingEachItem() as $domain) {
      echo "{$domain->id} " . json_encode($domain->match->hosts) . "\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  page = client.beta.organization.claude_tag.bundles.domains.list(bundle_id)

  page.auto_paging_each do |domain|
    puts "#{domain.id} #{domain.match.hosts}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = DomainListParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq");
  let mut domains = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .domains()
      .list(params)
      .auto_pager();

  // 根据需要自动获取更多页面。
  while let Some(domain) = domains.try_next().await? {
      println!("{} {}", domain.id, domain.request_match.hosts.join(", "));
  }
  ```
</CodeGroup>

响应是一个[分页列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#pagination)，按从新到旧排列。其中包括在 claude.ai 中添加的条目。部分条目可能是[只读条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#read-only)，API 无法更新或删除它们。

该列表不包含凭据所允许的主机，因此还请[读取 Bundle 的凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#read)。

要读取单个条目，请发送其 ID：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.retrieve(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(domain.match.hosts)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.retrieve(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(domain.match.hosts);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var domain = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Retrieve(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(string.Join(", ", domain.Match.Hosts));
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Get(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainGetParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.Match.Hosts)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = DomainRetrieveParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .retrieve("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(domain.match().hosts());
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->retrieve(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo json_encode($domain->match->hosts) . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  domain = client.beta.organization.claude_tag.bundles.domains.retrieve(
    domain_id,
    bundle_id: bundle_id
  )

  puts domain.match.hosts
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = DomainRetrieveParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
      .build();
  let domain = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .domains()
      .retrieve(params)
      .await?;

  println!("{}", domain.request_match.hosts.join(", "));
  ```
</CodeGroup>

## 更新域名条目

更新条目以更改其匹配的请求。您省略的字段会保留原值，而您发送的每个列表都会替换已存储的列表。以下请求保留主机，并将 `POST` 添加到方法中：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d '{"match": {"methods": ["GET", "HEAD", "OPTIONS", "POST"]}}'
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e \
    --match '{methods: [GET, HEAD, OPTIONS, POST]}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  domain = client.beta.organization.claude_tag.bundles.domains.update(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
      match={"methods": ["GET", "HEAD", "OPTIONS", "POST"]},
  )

  print(domain.match.methods)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const domain = await client.beta.organization.claudeTag.bundles.domains.update(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    {
      bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq",
      match: { methods: ["GET", "HEAD", "OPTIONS", "POST"] }
    }
  );

  console.log(domain.match.methods);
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
              Methods =
              [
                  BetaClaudeTagBundleDomainMethod.Get,
                  BetaClaudeTagBundleDomainMethod.Head,
                  BetaClaudeTagBundleDomainMethod.Options,
                  BetaClaudeTagBundleDomainMethod.Post,
              ],
          },
      }
  );

  Console.WriteLine(string.Join(", ", domain.Match.Methods ?? []));
  ```

  ```go Go
  client := anthropic.NewClient()

  domain, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Update(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainUpdateParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  		Match: anthropic.BetaClaudeTagBundleDomainMatchUpdateParam{
  			Methods: []anthropic.BetaClaudeTagBundleDomainMethod{
  				anthropic.BetaClaudeTagBundleDomainMethodGet,
  				anthropic.BetaClaudeTagBundleDomainMethodHead,
  				anthropic.BetaClaudeTagBundleDomainMethodOptions,
  				anthropic.BetaClaudeTagBundleDomainMethodPost,
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(domain.Match.Methods)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMatchUpdate;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.BetaClaudeTagBundleDomainMethod;
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var match = BetaClaudeTagBundleDomainMatchUpdate.builder()
          .methods(List.of(
              BetaClaudeTagBundleDomainMethod.GET,
              BetaClaudeTagBundleDomainMethod.HEAD,
              BetaClaudeTagBundleDomainMethod.OPTIONS,
              BetaClaudeTagBundleDomainMethod.POST))
          .build();
      var params = DomainUpdateParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .match(match)
          .build();
      var domain = client.beta().organization().claudeTag().bundles().domains()
          .update("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(domain.match().methods().orElse(null));
  }
  ```

  ```php PHP
  $client = new Client();

  $domain = $client->beta->organization->claudeTag->bundles->domains->update(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      match: ['methods' => ['GET', 'HEAD', 'OPTIONS', 'POST']],
  );

  echo json_encode($domain->match->methods) . "\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  domain = client.beta.organization.claude_tag.bundles.domains.update(
    domain_id,
    bundle_id: bundle_id,
    match: { http_methods: [:GET, :HEAD, :OPTIONS, :POST] }
  )

  puts domain.match.http_methods
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::domains::{
          BetaClaudeTagBundleDomainMatchUpdate, BetaClaudeTagBundleDomainMethod, DomainUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let methods = [
          BetaClaudeTagBundleDomainMethod::Get,
          BetaClaudeTagBundleDomainMethod::Head,
          BetaClaudeTagBundleDomainMethod::Options,
          BetaClaudeTagBundleDomainMethod::Post,
      ];
      let params = DomainUpdateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
          .request_match(BetaClaudeTagBundleDomainMatchUpdate::new().methods(methods))
          .build();
      let domain = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .domains()
          .update(params)
          .await?;

      for method in domain.request_match.methods.iter().flatten() {
          println!("{method}");
      }
      Ok(())
  }
  ```
</CodeGroup>

条目会保留其 ID。[在允许和阻止之间切换](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#updates)需要更多字段。

## 删除域名条目

删除条目后，由其余的条目、凭据和环境决定 Claude 是否可以访问其主机。

<Warning>
  删除任一类型的条目都可能扩大 Claude 的访问范围，因为环境可能会允许该条目原先阻止的请求。
</Warning>

发送条目的 ID：

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/domains/apr_01Tk7mWb4XcQ9dF2yLs8Vn3e" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:domains delete \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --domain-id apr_01Tk7mWb4XcQ9dF2yLs8Vn3e
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted = client.beta.organization.claude_tag.bundles.domains.delete(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(deleted.bundle_domain_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deleted = await client.beta.organization.claudeTag.bundles.domains.delete(
    "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(deleted.bundle_domain_id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deleted = await client.Beta.Organization.ClaudeTag.Bundles.Domains.Delete(
      "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(deleted.BundleDomainID);
  ```

  ```go Go
  client := anthropic.NewClient()

  deleted, err := client.Beta.Organization.ClaudeTag.Bundles.Domains.Delete(
  	context.Background(),
  	"apr_01Tk7mWb4XcQ9dF2yLs8Vn3e",
  	anthropic.BetaOrganizationClaudeTagBundleDomainDeleteParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(deleted.BundleDomainID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.domains.DomainDeleteParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = DomainDeleteParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var deleted = client.beta().organization().claudeTag().bundles().domains()
          .delete("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e", params);

      IO.println(deleted.bundleDomainId());
  }
  ```

  ```php PHP
  $client = new Client();

  $deleted = $client->beta->organization->claudeTag->bundles->domains->delete(
      domainID: 'apr_01Tk7mWb4XcQ9dF2yLs8Vn3e',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$deleted->bundleDomainID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  domain_id = "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
  deleted = client.beta.organization.claude_tag.bundles.domains.delete(
    domain_id,
    bundle_id: bundle_id
  )

  puts deleted.bundle_domain_id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = DomainDeleteParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .domain_id("apr_01Tk7mWb4XcQ9dF2yLs8Vn3e")
      .build();
  let deleted = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .domains()
      .delete(params)
      .await?;

  println!("{}", deleted.bundle_domain_id);
  ```
</CodeGroup>

响应会确认删除：

```json Response
{
  "type": "bundle_domain_deleted",
  "bundle_domain_id": "apr_01Tk7mWb4XcQ9dF2yLs8Vn3e"
}
```

## 注意事项

请针对以下情况做好规划：

* **API 可以扩大 Claude 的网络访问范围：** 具有 `write:claude_tag` 作用域的 Enterprise Admin API 密钥可以允许主机，并删除非只读的阻止条目，无论这些条目是谁添加的。请限制持有此类密钥的人员。
* **阻止条目可能会阻止添加新凭据：** 如果您的任何 Bundle 在端口 443 上阻止了某个主机，为该主机添加凭据会返回 [`credential_host_restricted`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#credential-host-restricted)。现有凭据遵循优先级顺序。
* **条目依赖 Agent Proxy：** [自托管环境](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#self-hosted)可能会绕过它。
* **更改会影响正在进行的工作：** 更改会在大约一分钟内作用于现有和新的 Slack 线程。
* **某些组织无法添加或更新条目：** [更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)包括在美国境外存储数据的组织。
* **某些 Bundle 只能在 claude.ai 中更改：** [API 无法更改的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) 包括由[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)附加的 Bundle。

## 参考

<CardGroup cols={2}>
  <Card title="Claude Tag 域名字段和规则" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules">
    查阅端点、匹配字段、优先级顺序和限制
  </Card>

  <Card title="Claude Tag 活动源事件" icon="clock" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events">
    查阅域名更改所记录的事件
  </Card>
</CardGroup>
