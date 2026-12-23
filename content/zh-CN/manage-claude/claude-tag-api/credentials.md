---
title: 管理 Claude Tag Bundle 的凭据
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials
description: 添加、读取、更新和删除 Claude 通过 Bundle 调用外部服务时使用的凭据。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

[Claude Tag Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles) 可以保存外部服务（例如您的计费 API）的 “credentials”（凭据），以便 Claude 能够在 Slack 中使用这些服务。借助 Claude Tag API，您自己的系统可以添加这些凭据并轮换其 “secret”（机密）。

## 何时使用 Bundle 凭据

在以下情况下使用 Bundle 凭据：

* 希望 Claude 调用需要 API 密钥、密码或私钥的服务
* 通过流水线或密钥管理器轮换机密
* 必须审计某个 Bundle 持有哪些凭据
* 需要 Claude 停止使用某个凭据

如果服务使用其他方式，例如 OAuth 登录或客户端密钥，请[在 claude.ai 中向 Bundle 添加连接器](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle)。如果服务不需要凭据，请改为[允许其主机](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains#allow)。对于 GitHub，请[向 Bundle 添加仓库](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-bundle-repositories)。

## Bundle 凭据的工作原理

假设一个附加到您的支持频道的 Bundle 拥有 `billing.example.com` 的凭据。Claude 运行 `curl` 之类的命令，通过 HTTPS 调用该主机。Claude Tag 会放行该请求，并添加机密本身，或使用该机密获取的访问令牌。

Claude Tag 不会将机密提供给 Claude，此 API 的任何响应中也不包含机密。不过 Claude 会读取服务的响应，因此如果服务在响应中重复了机密，Claude 就会看到它。

## 开始之前

除了 [Claude Tag API 前提条件](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api#prerequisites)之外，您还需要以下内容：

* **作用域：** `ANTHROPIC_API_KEY` 中的 Enterprise Admin API 密钥需要 `read:claude_tag` 才能读取，需要 `write:claude_tag` 才能进行更改。
* **Bundle ID：** [查找 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#list-bundles) 以获取其 `capp_` ID。
* **附加：** 将 Bundle [附加](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundles#attach)到 Claude 应使用其凭据的每个 Slack 频道或工作区。

## 添加凭据

根据您拥有的机密选择凭据类型：

| 您拥有的内容 | 类型 |
| ----- | ----- |
| 要在 HTTP 标头中发送的 API 密钥或令牌 | [`bearer`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#bearer) |
| 用户名和密码 | [`basic`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#basic) |
| Google Cloud 服务账号的密钥文件 | [`gcp_service_account_key`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#service-account-key) |
| 用于 OAuth 2.0 JSON Web Token (JWT) bearer 流程的私钥 | [`oauth2_jwt_bearer`](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#jwt-bearer) |

发送名称、服务的主机，以及包含机密的 `auth` (csharp, go: `Auth`) 对象。Claude 可以在所有 HTTP 方法中使用该凭据。除非您发送[路径前缀](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#hosts-and-paths)，否则它适用于所有路径。

<Warning>
  任何能够在附加了该 Bundle 的地方与 Claude 协作的人，都可以让 Claude 使用该凭据。请只授予该机密 Claude 所需的访问权限。
</Warning>

此请求添加一个 `bearer` 凭据，其机密来自 `BILLING_API_KEY` 环境变量。请写出标头的完整值，包括 `Bearer` 等任何方案：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "display_name": "Billing API",
    "allowed_hosts": ["billing.example.com"],
    "auth": {
      "type": "bearer",
      "headers": [
        {"name": "Authorization", "value": "Bearer $BILLING_API_KEY"}
      ]
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq <<YAML
  display_name: Billing API
  allowed_hosts: [billing.example.com]
  auth:
    type: bearer
    headers:
      - name: Authorization
        value: "Bearer $BILLING_API_KEY"
  YAML
  ```

  ```python Python
  import os
  # ...

  client = anthropic.Anthropic()

  secret = os.environ["BILLING_API_KEY"]

  credential = client.beta.organization.claude_tag.bundles.credentials.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      display_name="Billing API",
      allowed_hosts=["billing.example.com"],
      auth={
          "type": "bearer",
          "headers": [{"name": "Authorization", "value": f"Bearer {secret}"}],
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const secret = process.env.BILLING_API_KEY;
  if (!secret) {
    throw new Error("BILLING_API_KEY is not set");
  }

  const credential = await client.beta.organization.claudeTag.bundles.credentials.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      display_name: "Billing API",
      allowed_hosts: ["billing.example.com"],
      auth: {
        type: "bearer",
        headers: [{ name: "Authorization", value: `Bearer ${secret}` }]
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var secret =
      Environment.GetEnvironmentVariable("BILLING_API_KEY")
      ?? throw new InvalidOperationException("Set BILLING_API_KEY.");

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          DisplayName = "Billing API",
          AllowedHosts = ["billing.example.com"],
          Auth = new BetaClaudeTagBundleCredentialBearerAuthParam
          {
              Headers = [new() { Name = "Authorization", Value = $"Bearer {secret}" }],
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  billingKey, ok := os.LookupEnv("BILLING_API_KEY")
  if !ok {
  	log.Fatal("BILLING_API_KEY is not set")
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialNewParams{
  		DisplayName:  "Billing API",
  		AllowedHosts: []string{"billing.example.com"},
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthParamUnion{
  			OfBearer: &anthropic.BetaClaudeTagBundleCredentialBearerAuthParam{
  				Headers: []anthropic.BetaClaudeTagBundleCredentialHeaderParam{
  					{Name: "Authorization", Value: "Bearer " + billingKey},
  				},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(credential.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialHeaderParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var billingApiKey = Objects.requireNonNull(System.getenv("BILLING_API_KEY"));
      var header = BetaClaudeTagBundleCredentialHeaderParam.builder()
          .name("Authorization")
          .value("Bearer " + billingApiKey)
          .build();
      var params = CredentialCreateParams.builder()
          .displayName("Billing API")
          .addAllowedHost("billing.example.com")
          .bearerAuth(List.of(header))
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $apiKey = getenv('BILLING_API_KEY')
      ?: throw new \RuntimeException('BILLING_API_KEY is not set');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      displayName: 'Billing API',
      allowedHosts: ['billing.example.com'],
      auth: [
          'type' => 'bearer',
          'headers' => [
              ['name' => 'Authorization', 'value' => "Bearer {$apiKey}"],
          ],
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential = client.beta.organization.claude_tag.bundles.credentials.create(
    bundle_id,
    display_name: "Billing API",
    allowed_hosts: ["billing.example.com"],
    auth: {
      type: :bearer,
      headers: [
        { name: "Authorization", value: "Bearer #{ENV.fetch("BILLING_API_KEY")}" }
      ]
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialAuthParam, BetaClaudeTagBundleCredentialHeaderParam,
          CredentialCreateParams,
      },
  };
  use anyhow::Context;

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let api_key = std::env::var("BILLING_API_KEY").context("BILLING_API_KEY is not set")?;
      let header = BetaClaudeTagBundleCredentialHeaderParam::builder()
          .name("Authorization")
          .value(format!("Bearer {api_key}"))
          .build();
      let params = CredentialCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .display_name("Billing API")
          .allowed_hosts(["billing.example.com"])
          .auth(BetaClaudeTagBundleCredentialAuthParam::bearer([header]))
          .build();
      let credential = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .credentials()
          .create(params)
          .await?;

      println!("{}", credential.id);
      Ok(())
  }
  ```
</CodeGroup>

响应是不含机密的凭据。后续请求需要使用其 ID：

```json Response
{
  "type": "bundle_credential",
  "id": "apc_01SvpyRQK3nN6eH9uhRA7n1q",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "display_name": "Billing API",
  "allowed_hosts": ["billing.example.com"],
  "path_prefixes": [],
  "auth": {
    "type": "bearer",
    "headers": [{ "name": "Authorization" }]
  },
  "read_only": false,
  "last_used_at": null,
  "created_at": "2026-12-10T09:30:12Z",
  "updated_at": "2026-12-10T09:30:12Z"
}
```

API 不会向服务验证该机密。要进行测试，请等待大约一分钟，然后在附加了该 Bundle 的频道中让 Claude 使用该服务。

如果 API 返回错误，请参阅 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#credential-errors)。

## 读取 Bundle 的凭据

列出 Bundle 的凭据以进行审计或查找 ID：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials list \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
  ```

  ```python Python
  client = anthropic.Anthropic()

  credentials = client.beta.organization.claude_tag.bundles.credentials.list(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  )

  # 根据需要自动获取更多页面。
  for credential in credentials:
      print(credential.id, credential.display_name)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const credentials = await client.beta.organization.claudeTag.bundles.credentials.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  for await (const credential of credentials) {
    console.log(credential.id, credential.display_name);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.List(
      "capp_011CZkZjLP1cWxj5EtMmdgbq"
  );

  await foreach (var credential in page.Paginate())
  {
      Console.WriteLine($"{credential.ID} {credential.DisplayName}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  credentials := client.Beta.Organization.ClaudeTag.Bundles.Credentials.ListAutoPaging(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialListParams{},
  )

  for credentials.Next() {
  	credential := credentials.Current()
  	fmt.Println(credential.ID, credential.DisplayName)
  }
  if err := credentials.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var credentials = client.beta().organization().claudeTag().bundles().credentials()
      .list("capp_011CZkZjLP1cWxj5EtMmdgbq");

  for (var credential : credentials.autoPager()) {
      IO.println(credential.id() + " " + credential.displayName());
  }
  ```

  ```php PHP
  $client = new Client();

  $credentials = $client->beta->organization->claudeTag->bundles->credentials->list(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  // 根据需要自动获取更多页面。
  foreach ($credentials->pagingEachItem() as $credential) {
      echo "{$credential->id} {$credential->displayName}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  page = client.beta.organization.claude_tag.bundles.credentials.list(bundle_id)

  page.auto_paging_each do |credential|
    puts "#{credential.id} #{credential.display_name}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = CredentialListParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq");
  let mut credentials = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .credentials()
      .list(params)
      .auto_pager();

  // 根据需要自动获取更多页面。
  while let Some(credential) = credentials.try_next().await? {
      println!("{} {}", credential.id, credential.display_name);
  }
  ```
</CodeGroup>

响应是一个[分页列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#pagination)，按从新到旧排序。其中包括用户在此 API 之外（例如在 claude.ai 中）添加的凭据。

API 无法更新或删除[只读凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#read-only)，例如 API 无法添加的类型的凭据。这些凭据的 `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) 为 `true`。

要读取单个凭据，请发送其 ID：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials/apc_01SvpyRQK3nN6eH9uhRA7n1q" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials retrieve \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --credential-id apc_01SvpyRQK3nN6eH9uhRA7n1q
  ```

  ```python Python
  client = anthropic.Anthropic()

  credential = client.beta.organization.claude_tag.bundles.credentials.retrieve(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(credential.display_name)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const credential = await client.beta.organization.claudeTag.bundles.credentials.retrieve(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(credential.display_name);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Retrieve(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(credential.DisplayName);
  ```

  ```go Go
  client := anthropic.NewClient()

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.Get(
  	context.Background(),
  	"apc_01SvpyRQK3nN6eH9uhRA7n1q",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialGetParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(credential.DisplayName)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialRetrieveParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CredentialRetrieveParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .retrieve("apc_01SvpyRQK3nN6eH9uhRA7n1q", params);

      IO.println(credential.displayName());
  }
  ```

  ```php PHP
  $client = new Client();

  $credential = $client->beta->organization->claudeTag->bundles->credentials->retrieve(
      credentialID: 'apc_01SvpyRQK3nN6eH9uhRA7n1q',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$credential->displayName}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential_id = "apc_01SvpyRQK3nN6eH9uhRA7n1q"
  credential = client.beta.organization.claude_tag.bundles.credentials.retrieve(
    credential_id,
    bundle_id: bundle_id
  )

  puts credential.display_name
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = CredentialRetrieveParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .credential_id("apc_01SvpyRQK3nN6eH9uhRA7n1q")
      .build();
  let credential = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .credentials()
      .retrieve(params)
      .await?;

  println!("{}", credential.display_name);
  ```
</CodeGroup>

## 更新凭据

更新凭据以轮换其机密，或更改其名称、主机或路径。您未发送的字段保持原值，而您发送的每个列表都会替换已存储的列表。某些[凭据更新](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#updates)（例如添加主机）还必须发送机密。

<Warning>
  在轮换之前，请读取凭据并检查其主机和设置，包括任何[令牌端点](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#jwt-bearer)。这些设置将应用于新机密，而且其他人可能已经更改过它们。
</Warning>

此请求轮换一个 `bearer` 机密。请发送该凭据所需的每个标头：

<CodeGroup>
  ```bash cURL
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials/apc_01SvpyRQK3nN6eH9uhRA7n1q" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "auth": {
      "type": "bearer",
      "headers": [
        {"name": "Authorization", "value": "Bearer $NEW_BILLING_API_KEY"}
      ]
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials update \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --credential-id apc_01SvpyRQK3nN6eH9uhRA7n1q <<YAML
  auth:
    type: bearer
    headers:
      - name: Authorization
        value: "Bearer $NEW_BILLING_API_KEY"
  YAML
  ```

  ```python Python
  import os
  # ...

  client = anthropic.Anthropic()

  secret = os.environ["NEW_BILLING_API_KEY"]

  credential = client.beta.organization.claude_tag.bundles.credentials.update(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
      auth={
          "type": "bearer",
          "headers": [{"name": "Authorization", "value": f"Bearer {secret}"}],
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const secret = process.env.NEW_BILLING_API_KEY;
  if (!secret) {
    throw new Error("NEW_BILLING_API_KEY is not set");
  }

  const credential = await client.beta.organization.claudeTag.bundles.credentials.update(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    {
      bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq",
      auth: {
        type: "bearer",
        headers: [{ name: "Authorization", value: `Bearer ${secret}` }]
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var secret =
      Environment.GetEnvironmentVariable("NEW_BILLING_API_KEY")
      ?? throw new InvalidOperationException("Set NEW_BILLING_API_KEY.");

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Update(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      new()
      {
          BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq",
          Auth = new BetaClaudeTagBundleCredentialBearerAuthParam
          {
              Headers = [new() { Name = "Authorization", Value = $"Bearer {secret}" }],
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  billingKey, ok := os.LookupEnv("NEW_BILLING_API_KEY")
  if !ok {
  	log.Fatal("NEW_BILLING_API_KEY is not set")
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.Update(
  	context.Background(),
  	"apc_01SvpyRQK3nN6eH9uhRA7n1q",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialUpdateParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthUpdateUnionParam{
  			OfBearer: &anthropic.BetaClaudeTagBundleCredentialBearerAuthParam{
  				Headers: []anthropic.BetaClaudeTagBundleCredentialHeaderParam{
  					{Name: "Authorization", Value: "Bearer " + billingKey},
  				},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(credential.ID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialHeaderParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var billingApiKey = Objects.requireNonNull(System.getenv("NEW_BILLING_API_KEY"));
      var header = BetaClaudeTagBundleCredentialHeaderParam.builder()
          .name("Authorization")
          .value("Bearer " + billingApiKey)
          .build();
      var params = CredentialUpdateParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .bearerAuth(List.of(header))
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .update("apc_01SvpyRQK3nN6eH9uhRA7n1q", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $apiKey = getenv('NEW_BILLING_API_KEY')
      ?: throw new \RuntimeException('NEW_BILLING_API_KEY is not set');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->update(
      credentialID: 'apc_01SvpyRQK3nN6eH9uhRA7n1q',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      auth: [
          'type' => 'bearer',
          'headers' => [
              ['name' => 'Authorization', 'value' => "Bearer {$apiKey}"],
          ],
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential_id = "apc_01SvpyRQK3nN6eH9uhRA7n1q"
  credential = client.beta.organization.claude_tag.bundles.credentials.update(
    credential_id,
    bundle_id: bundle_id,
    auth: {
      type: :bearer,
      headers: [
        { name: "Authorization", value: "Bearer #{ENV.fetch("NEW_BILLING_API_KEY")}" }
      ]
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialAuthUpdate, BetaClaudeTagBundleCredentialHeaderParam,
          CredentialUpdateParams,
      },
  };
  use anyhow::Context;

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = Client::from_env()?;

      let api_key = std::env::var("NEW_BILLING_API_KEY").context("NEW_BILLING_API_KEY is not set")?;
      let header = BetaClaudeTagBundleCredentialHeaderParam::builder()
          .name("Authorization")
          .value(format!("Bearer {api_key}"))
          .build();
      let params = CredentialUpdateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .credential_id("apc_01SvpyRQK3nN6eH9uhRA7n1q")
          .auth(BetaClaudeTagBundleCredentialAuthUpdate::bearer([header]))
          .build();
      let credential = client
          .beta()
          .organization()
          .claude_tag()
          .bundles()
          .credentials()
          .update(params)
          .await?;

      println!("{}", credential.id);
      Ok(())
  }
  ```
</CodeGroup>

通过 API 更新会保留凭据的 ID。Claude Tag 会在大约一分钟内开始使用新机密，包括正在进行中的工作。请等待几分钟后再在服务端吊销旧机密。

## 删除凭据

删除凭据后，它授予 Claude 的访问权限会在大约一分钟内终止。该机密在服务端仍然有效，因此如果机密已泄露，请同时在服务端将其吊销。

<Warning>
  删除凭据无法撤消。要再次添加它，您需要自己保留的机密副本。
</Warning>

请在 claude.ai 中删除只读凭据。对于其他凭据，请发送其 ID：

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials/apc_01SvpyRQK3nN6eH9uhRA7n1q" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21"
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials delete \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
    --credential-id apc_01SvpyRQK3nN6eH9uhRA7n1q
  ```

  ```python Python
  client = anthropic.Anthropic()

  deleted = client.beta.organization.claude_tag.bundles.credentials.delete(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      bundle_id="capp_011CZkZjLP1cWxj5EtMmdgbq",
  )

  print(deleted.bundle_credential_id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const deleted = await client.beta.organization.claudeTag.bundles.credentials.delete(
    "apc_01SvpyRQK3nN6eH9uhRA7n1q",
    { bundle_id: "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  console.log(deleted.bundle_credential_id);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var deleted = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Delete(
      "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      new() { BundleID = "capp_011CZkZjLP1cWxj5EtMmdgbq" }
  );

  Console.WriteLine(deleted.BundleCredentialID);
  ```

  ```go Go
  client := anthropic.NewClient()

  deleted, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.Delete(
  	context.Background(),
  	"apc_01SvpyRQK3nN6eH9uhRA7n1q",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialDeleteParams{
  		BundleID: "capp_011CZkZjLP1cWxj5EtMmdgbq",
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(deleted.BundleCredentialID)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialDeleteParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = CredentialDeleteParams.builder()
          .bundleId("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .build();
      var deleted = client.beta().organization().claudeTag().bundles().credentials()
          .delete("apc_01SvpyRQK3nN6eH9uhRA7n1q", params);

      IO.println(deleted.bundleCredentialId());
  }
  ```

  ```php PHP
  $client = new Client();

  $deleted = $client->beta->organization->claudeTag->bundles->credentials->delete(
      credentialID: 'apc_01SvpyRQK3nN6eH9uhRA7n1q',
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
  );

  echo "{$deleted->bundleCredentialID}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential_id = "apc_01SvpyRQK3nN6eH9uhRA7n1q"
  deleted = client.beta.organization.claude_tag.bundles.credentials.delete(
    credential_id,
    bundle_id: bundle_id
  )

  puts deleted.bundle_credential_id
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = CredentialDeleteParams::builder()
      .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
      .credential_id("apc_01SvpyRQK3nN6eH9uhRA7n1q")
      .build();
  let deleted = client
      .beta()
      .organization()
      .claude_tag()
      .bundles()
      .credentials()
      .delete(params)
      .await?;

  println!("{}", deleted.bundle_credential_id);
  ```
</CodeGroup>

响应在 `bundle_credential_id` (java: `bundleCredentialId`; php: `bundleCredentialID`; csharp, go: `BundleCredentialID`) 中包含已删除凭据的 ID。

## 注意事项

请为以下情况做好规划：

* **API 可以更改用户添加的凭据：** 任何具有 `write:claude_tag` 作用域的密钥都可以更新或删除这些凭据（只读凭据除外），因此请限制持有此类密钥的人员。
* **凭据的 ID 可能会变化：** 当有人在 claude.ai 中替换机密时，该凭据会获得新的 ID，旧 ID 将返回 `404`。请列出凭据以找到新 ID。
* **某些组织无法添加或更新凭据：** [更改受限的组织](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#restricted-organizations)包括在美国境外存储数据的组织。
* **某些 Bundle 只能在 claude.ai 中更改：** [API 无法更改的 Bundle](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/bundle-rules-and-limits#claude-ai-only) 包括由[值班设置](https://claude.com/docs/claude-tag/admins/setup-oncall)附加的 Bundle。

## 参考

<CardGroup cols={2}>
  <Card title="Claude Tag 凭据字段和规则" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules">
    查阅端点、字段、凭据类型和限制
  </Card>

  <Card title="Claude Tag 活动源事件" icon="clock" href="https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/activity-feed-events">
    查阅凭据更改所记录的事件
  </Card>
</CardGroup>
