---
title: Claude Tag 凭据字段和规则
url: https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules
description: Bundle 凭据的端点、字段和类型，以及相关限制和关于主机、路径、更新和只读凭据的规则。
featureMetadata:
  status: beta
  betaHeader: experimental-claude-tag-2026-10-21
---

> **Beta:** Claude Tag API 仅适用于 Claude Enterprise 组织。

当您[管理 Claude Tag Bundle 的凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials)时，适用这些字段和规则。有关每个错误代码及其修复方法，请参阅 [Claude Tag API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/troubleshooting#credential-errors)。

## 凭据端点

每个 URL 都以 `https://api.anthropic.com/v1/organizations/claude_tag/bundles/{bundle_id}` 开头。请发送 [Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#scopes)和 [Claude Tag API 标头](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#clients-and-headers)。

| 请求 | 作用 |
| ----- | ----- |
| `POST /credentials` | 添加一个凭据并返回该凭据 |
| `GET /credentials` | 以[分页列表](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/rules-and-limits#pagination)形式返回 Bundle 的凭据 |
| `GET /credentials/{credential_id}` | 返回一个凭据 |
| `POST /credentials/{credential_id}` | 更新一个凭据并返回该凭据 |
| `DELETE /credentials/{credential_id}` | 删除一个凭据，并在 `bundle_credential_id` (java: `bundleCredentialId`; php: `bundleCredentialID`; csharp, go: `BundleCredentialID`) 中返回其 ID |

## 凭据字段

添加凭据的请求接受以下字段。如果 API 拒绝任何字段，则不会存储任何内容。

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `display_name` (java, php: `displayName`; csharp, go: `DisplayName`) | 字符串 | 必填。单行名称。不能为空或仅含空白字符，也不能包含 `sk-ant-`。 |
| `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) | 字符串列表 | 必填。[会收到该凭据的主机](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#hosts-and-paths)。 |
| `path_prefixes` (java, php: `pathPrefixes`; csharp, go: `PathPrefixes`) | 字符串列表 | 可选。会收到该凭据的路径。默认为所有路径。 |
| `auth` (csharp, go: `Auth`) | 对象 | 必填。某一种[凭据类型](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#types)的机密和设置。 |

响应中的凭据包含相同的字段，但其 `auth` (csharp, go: `Auth`) 会省略本页标记为机密的每个字段。它还包含以下字段：

| 字段 | 类型 | 描述 |
| ----- | ----- | ----- |
| `type` (csharp, go: `Type`; java: `_type()`) | 字符串 | 始终为 `bundle_credential`。 |
| `id` (csharp, go: `ID`) | 字符串 | 凭据的 ID，以 `apc_` 开头。 |
| `bundle_id` (java: `bundleId`; php: `bundleID`; csharp, go: `BundleID`) | 字符串 | Bundle 的 ID。 |
| `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) | 布尔值 | 对于[只读凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#read-only)为 `true`。 |
| `last_used_at` (java, php: `lastUsedAt`; csharp, go: `LastUsedAt`) | RFC 3339 时间戳 | 凭据最后一次使用的时间。首次使用之前为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`; go: `time.Time{}`)。此后，该时间可能滞后于最近一次使用。 |
| `created_at` (java, php: `createdAt`; csharp, go: `CreatedAt`)、`updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`) | RFC 3339 时间戳 | 凭据添加的时间和最后一次更改的时间。 |

## 凭据类型

API 可以添加、更新和删除四种类型的凭据。将 `auth.type` 设置为类型名称，并将该类型的字段放在 `auth` (csharp, go: `Auth`) 中与其并列。

当 Claude 的请求匹配其中某个凭据时，Claude Tag 会移除 Claude 发送的任何 `Authorization` 标头，即使该凭据使用的是其他标头。

### `bearer`

`bearer` 凭据会向 Claude 的请求添加 HTTP 标头，并替换任何同名的标头。其 `headers` (csharp, go: `Headers`) 字段是一个包含以下字段的对象列表：

| 字段 | 描述 |
| ----- | ----- |
| `name` (csharp, go: `Name`) | 必填。标头的名称，例如 `Authorization`。 |
| `value` (csharp, go: `Value`) | 必填，机密。标头的完整值，包括任何方案，例如 `Bearer YOUR_TOKEN`。不能以空格开头或结尾。 |

API 对名称不区分大小写，且一个凭据不能重复使用同一名称。它也不能设置以下标头：

* `Connection`
* `Content-Length`
* `Host`
* `Keep-Alive`
* `TE`
* `Trailer`
* `Transfer-Encoding`
* `Upgrade`
* 任何以 `Proxy-` 开头的标头

有关示例，请参阅[添加凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credentials#add)。

### `basic`

`basic` 凭据通过 HTTP Basic 身份验证发送用户名和密码。

| 字段 | 描述 |
| ----- | ----- |
| `username` (csharp, go: `Username`) | 必填，机密。某些服务在此处接受其 API 密钥。 |
| `password` (csharp, go: `Password`) | 必填，机密。可以是空字符串。 |

### `gcp_service_account_key`

使用 `gcp_service_account_key` 凭据时，Claude Tag 会从 Google 获取访问令牌并将其添加到 Claude 的请求中。在 `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) 中，列出 Claude 调用的 Google API 的主机。您无需列出 Google 的令牌主机。

| 字段 | 描述 |
| ----- | ----- |
| `key` (csharp, go: `Key`) | 必填，机密。Google Cloud 服务账号的 JSON 密钥文件文本，以字符串形式提供。 |
| `scope` (csharp, go: `Scope`) | 必填。一个或多个 OAuth 范围，以空格分隔。 |
| `subject` (csharp, go: `Subject`) | 可选。Claude 要以其身份操作的 Google Workspace 用户的电子邮件地址。如果不提供，Claude 将以服务账号身份操作。 |

要使用 `subject` (csharp, go: `Subject`)，服务账号需要全网域委派，这需要由 Google Workspace 管理员授予。

以下请求从文件 `service-account-key.json` 添加一个服务账号密钥：

<CodeGroup>
  ```bash cURL
  # 需要 jq，用于将密钥文件转换为 JSON 字符串
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "display_name": "Cloud Storage reports",
    "allowed_hosts": ["storage.googleapis.com"],
    "auth": {
      "type": "gcp_service_account_key",
      "key": $(jq -Rs . service-account-key.json),
      "scope": "https://www.googleapis.com/auth/devstorage.read_only"
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq <<'YAML'
  display_name: Cloud Storage reports
  allowed_hosts: [storage.googleapis.com]
  auth:
    type: gcp_service_account_key
    key: "@./service-account-key.json"
    scope: https://www.googleapis.com/auth/devstorage.read_only
  YAML
  ```

  ```python Python
  from pathlib import Path
  # ...

  client = anthropic.Anthropic()

  credential = client.beta.organization.claude_tag.bundles.credentials.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      display_name="Cloud Storage reports",
      allowed_hosts=["storage.googleapis.com"],
      auth={
          "type": "gcp_service_account_key",
          "key": Path("service-account-key.json").read_text(),
          "scope": "https://www.googleapis.com/auth/devstorage.read_only",
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  import { readFile } from "node:fs/promises";

  const client = new Anthropic();

  const credential = await client.beta.organization.claudeTag.bundles.credentials.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      display_name: "Cloud Storage reports",
      allowed_hosts: ["storage.googleapis.com"],
      auth: {
        type: "gcp_service_account_key",
        key: await readFile("service-account-key.json", "utf8"),
        scope: "https://www.googleapis.com/auth/devstorage.read_only"
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          DisplayName = "Cloud Storage reports",
          AllowedHosts = ["storage.googleapis.com"],
          Auth = new BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam
          {
              Key = await File.ReadAllTextAsync("service-account-key.json"),
              Scope = "https://www.googleapis.com/auth/devstorage.read_only",
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  key, err := os.ReadFile("service-account-key.json")
  if err != nil {
  	log.Fatal(err)
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialNewParams{
  		DisplayName:  "Cloud Storage reports",
  		AllowedHosts: []string{"storage.googleapis.com"},
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthParamUnion{
  			OfGCPServiceAccountKey: &anthropic.BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthParam{
  				Key:   string(key),
  				Scope: "https://www.googleapis.com/auth/devstorage.read_only",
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
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialCreateParams;

  void main() throws IOException {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var auth = BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam.builder()
          .key(Files.readString(Path.of("service-account-key.json")))
          .scope("https://www.googleapis.com/auth/devstorage.read_only")
          .build();
      var params = CredentialCreateParams.builder()
          .displayName("Cloud Storage reports")
          .addAllowedHost("storage.googleapis.com")
          .auth(auth)
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $key = file_get_contents('service-account-key.json')
      ?: throw new \RuntimeException('Could not read the key file');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      displayName: 'Cloud Storage reports',
      allowedHosts: ['storage.googleapis.com'],
      auth: [
          'type' => 'gcp_service_account_key',
          'key' => $key,
          'scope' => 'https://www.googleapis.com/auth/devstorage.read_only',
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential = client.beta.organization.claude_tag.bundles.credentials.create(
    bundle_id,
    display_name: "Cloud Storage reports",
    allowed_hosts: ["storage.googleapis.com"],
    auth: {
      type: :gcp_service_account_key,
      key: File.read("service-account-key.json"),
      scope: "https://www.googleapis.com/auth/devstorage.read_only"
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam, CredentialCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      // cargo add anthropic --features admin
      let client = Client::from_env()?;

      let key = tokio::fs::read_to_string("service-account-key.json").await?;
      let auth = BetaClaudeTagBundleCredentialGcpServiceAccountKeyAuthParam::builder()
          .key(key)
          .scope("https://www.googleapis.com/auth/devstorage.read_only")
          .build();
      let params = CredentialCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .display_name("Cloud Storage reports")
          .allowed_hosts(["storage.googleapis.com"])
          .auth(auth)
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

### `oauth2_jwt_bearer`

使用 `oauth2_jwt_bearer` 凭据时，Claude Tag 会使用 RS256 对 JSON Web 令牌（JWT）进行签名，并按照 [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523) 的描述将其交换为访问令牌。它会将该令牌添加到 `Authorization` 标头中。

| 字段 | 描述 |
| ----- | ----- |
| `private_key` (java, php: `privateKey`; csharp, go: `PrivateKey`) | 必填，机密。PEM 格式的未加密 RSA 私钥。 |
| `token_endpoint` (java, php: `tokenEndpoint`; csharp, go: `TokenEndpoint`) | 必填。用于交换 JWT 的 HTTPS URL。不能包含 IP 地址、用户名、查询或片段。 |
| `issuer` (csharp, go: `Issuer`) | 必填。JWT 的 `iss` 声明。 |
| `audience` (csharp, go: `Audience`) | 必填。JWT 的 `aud` 声明。 |
| `subject` (csharp, go: `Subject`) | 可选。JWT 的 `sub` 声明。 |
| `scope` (csharp, go: `Scope`) | 可选。JWT 的 `scope` 声明。 |
| `jwt_lifetime_seconds` (java, php: `jwtLifetimeSeconds`; csharp: `JwtLifetimeSeconds`; go: `JWTLifetimeSeconds`) | 可选。JWT 的有效时长，以整数表示。默认为 300。 |

以下规则适用于交换过程：

* **主机：** `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) 无需包含令牌端点的主机，因为该请求由 Claude Tag 发送，而不是由 Claude 发送。
* **范围：** `scope` (csharp, go: `Scope`) 仅在 JWT 中发送。如果服务不从 JWT 中读取它，访问令牌的访问权限可能会多于或少于您所请求的。
* **实例 URL：** 如果令牌响应包含 `instance_url`（例如 Salesforce 的响应），访问令牌只会发送到该 URL 的主机。请在 `allowed_hosts` (java, php: `allowedHosts`; csharp, go: `AllowedHosts`) 中列出该主机，否则没有请求会获得该令牌。

以下请求使用文件 `private-key.pem` 中的密钥添加一个 JWT bearer 凭据：

<CodeGroup>
  ```bash cURL
  # 需要 jq，用于将密钥文件转换为 JSON 字符串
  curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/credentials" \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
    -d @- <<EOF
  {
    "display_name": "Customer records",
    "allowed_hosts": ["crm.example.com"],
    "auth": {
      "type": "oauth2_jwt_bearer",
      "private_key": $(jq -Rs . private-key.pem),
      "token_endpoint": "https://login.example.com/oauth2/token",
      "issuer": "crm-client",
      "audience": "https://login.example.com"
    }
  }
  EOF
  ```

  ```bash CLI
  ant beta:organization:claude-tag:bundles:credentials create \
    --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq <<'YAML'
  display_name: Customer records
  allowed_hosts: [crm.example.com]
  auth:
    type: oauth2_jwt_bearer
    private_key: "@./private-key.pem"
    token_endpoint: https://login.example.com/oauth2/token
    issuer: crm-client
    audience: https://login.example.com
  YAML
  ```

  ```python Python
  from pathlib import Path
  # ...

  client = anthropic.Anthropic()

  credential = client.beta.organization.claude_tag.bundles.credentials.create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      display_name="Customer records",
      allowed_hosts=["crm.example.com"],
      auth={
          "type": "oauth2_jwt_bearer",
          "private_key": Path("private-key.pem").read_text(),
          "token_endpoint": "https://login.example.com/oauth2/token",
          "issuer": "crm-client",
          "audience": "https://login.example.com",
      },
  )

  print(credential.id)
  ```

  ```typescript TypeScript
  import { readFile } from "node:fs/promises";

  const client = new Anthropic();

  const credential = await client.beta.organization.claudeTag.bundles.credentials.create(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    {
      display_name: "Customer records",
      allowed_hosts: ["crm.example.com"],
      auth: {
        type: "oauth2_jwt_bearer",
        private_key: await readFile("private-key.pem", "utf8"),
        token_endpoint: "https://login.example.com/oauth2/token",
        issuer: "crm-client",
        audience: "https://login.example.com"
      }
    }
  );

  console.log(credential.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ClaudeTag.Bundles.Credentials;

  AnthropicClient client = new();

  var credential = await client.Beta.Organization.ClaudeTag.Bundles.Credentials.Create(
      "capp_011CZkZjLP1cWxj5EtMmdgbq",
      new()
      {
          DisplayName = "Customer records",
          AllowedHosts = ["crm.example.com"],
          Auth = new BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam
          {
              PrivateKey = await File.ReadAllTextAsync("private-key.pem"),
              TokenEndpoint = "https://login.example.com/oauth2/token",
              Issuer = "crm-client",
              Audience = "https://login.example.com",
          },
      }
  );

  Console.WriteLine(credential.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  privateKey, err := os.ReadFile("private-key.pem")
  if err != nil {
  	log.Fatal(err)
  }

  credential, err := client.Beta.Organization.ClaudeTag.Bundles.Credentials.New(
  	context.Background(),
  	"capp_011CZkZjLP1cWxj5EtMmdgbq",
  	anthropic.BetaOrganizationClaudeTagBundleCredentialNewParams{
  		DisplayName:  "Customer records",
  		AllowedHosts: []string{"crm.example.com"},
  		Auth: anthropic.BetaClaudeTagBundleCredentialAuthParamUnion{
  			OfOAuth2JWTBearer: &anthropic.BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthParam{
  				PrivateKey:    string(privateKey),
  				TokenEndpoint: "https://login.example.com/oauth2/token",
  				Issuer:        "crm-client",
  				Audience:      "https://login.example.com",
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
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam;
  import com.anthropic.models.beta.organization.claudetag.bundles.credentials.CredentialCreateParams;

  void main() throws IOException {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var auth = BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam.builder()
          .privateKey(Files.readString(Path.of("private-key.pem")))
          .tokenEndpoint("https://login.example.com/oauth2/token")
          .issuer("crm-client")
          .audience("https://login.example.com")
          .build();
      var params = CredentialCreateParams.builder()
          .displayName("Customer records")
          .addAllowedHost("crm.example.com")
          .auth(auth)
          .build();
      var credential = client.beta().organization().claudeTag().bundles().credentials()
          .create("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

      IO.println(credential.id());
  }
  ```

  ```php PHP
  $client = new Client();

  $privateKey = file_get_contents('private-key.pem')
      ?: throw new \RuntimeException('Could not read the key file');

  $credential = $client->beta->organization->claudeTag->bundles->credentials->create(
      bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
      displayName: 'Customer records',
      allowedHosts: ['crm.example.com'],
      auth: [
          'type' => 'oauth2_jwt_bearer',
          'privateKey' => $privateKey,
          'tokenEndpoint' => 'https://login.example.com/oauth2/token',
          'issuer' => 'crm-client',
          'audience' => 'https://login.example.com',
      ],
  );

  echo "{$credential->id}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
  credential = client.beta.organization.claude_tag.bundles.credentials.create(
    bundle_id,
    display_name: "Customer records",
    allowed_hosts: ["crm.example.com"],
    auth: {
      type: :oauth2_jwt_bearer,
      private_key: File.read("private-key.pem"),
      token_endpoint: "https://login.example.com/oauth2/token",
      issuer: "crm-client",
      audience: "https://login.example.com"
    }
  )

  puts credential.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::organization::claude_tag::bundles::credentials::{
          BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam, CredentialCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let private_key = tokio::fs::read_to_string("private-key.pem").await?;
      let auth = BetaClaudeTagBundleCredentialOAuth2JwtBearerAuthParam::builder()
          .private_key(private_key)
          .token_endpoint("https://login.example.com/oauth2/token")
          .issuer("crm-client")
          .audience("https://login.example.com")
          .build();
      let params = CredentialCreateParams::builder()
          .bundle_id("capp_011CZkZjLP1cWxj5EtMmdgbq")
          .display_name("Customer records")
          .allowed_hosts(["crm.example.com"])
          .auth(auth)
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

## 凭据主机和路径

当 Claude 的请求同时匹配您添加的凭据的主机和路径前缀时，该凭据即生效。请求必须在端口 443 上使用 HTTPS，可以使用任何方法。

| 字段 | 示例条目 | 匹配内容 |
| ----- | ----- | ----- |
| `allowed_hosts` | `api.example.com` | 仅该主机 |
| `allowed_hosts` | `*.example.com` | `example.com` 下任意层级的所有主机，但不包括 `example.com` 本身 |
| `path_prefixes` | `/v1/data` | 以该文本开头的所有路径，包括 `/v1/data-2` |
| `path_prefixes` | `/v1/data/` | `/v1/data/` 下的路径，但不包括 `/v1/data` 本身 |

空的 `path_prefixes` (java, php: `pathPrefixes`; csharp, go: `PathPrefixes`) 列表匹配所有路径。发送 JSON `null` 会存储一个空列表。

API 会拒绝以下条目：

* IP 地址、不含点的名称、带有方案或端口的主机，或单独的 `*`
* 涵盖不相关所有者主机的 `*.` 条目，例如 `*.com` 或 `*.github.io`
* 任何凭据都无法访问的主机，例如 Anthropic 自己的主机
* 与您任何 Bundle 中端口 443 的[阻止条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains#block)重叠的主机或通配符，即使仅针对部分方法或路径
* 单独为 `/` 或不以 `/` 开头的路径前缀

路径前缀不会取代服务自身的权限，因此也请在服务端限制该机密。

凭据不适用于[域名条目不涵盖的请求](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#not-covered)，即使 API 接受其主机。在[由 Anthropic 托管的环境](https://claude.com/docs/claude-tag/concepts/glossary#environment)中，这些请求包括发往 GitHub 的请求以及来自 Claude 的 fetch 工具的请求。

### 重叠的凭据

如果添加或更新凭据会在 Bundle 内造成以下重叠之一，则会返回 `409`：

* 该凭据与另一个非只读凭据具有完全相同的主机和路径前缀（顺序不限）。
* 该凭据涵盖了某个只读凭据所涵盖的主机，无论它们的路径如何。

API 接受其他重叠，对于 Claude 的请求会产生以下结果：

* **多个凭据匹配：** Claude Tag 会发送在[优先级顺序](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#order)中排在最前面的凭据。如果它们处于同一层级，您无法选择使用哪一个。
* **一个凭据和一个[允许条目](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domains#allow)同时匹配：** 在某些频道中，[请求可能会丢失其凭据](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/domain-rules#allow-side-effects)，因此不要为相同的请求添加允许条目。

## 凭据更新

更新会保留您未发送的每个字段。您发送的字段会产生以下结果：

| 字段 | 结果 |
| ----- | ----- |
| `display_name` | 替换名称 |
| `allowed_hosts`、`path_prefixes` | 替换整个列表 |
| `bearer` 或 `basic` 的 `auth` | 替换整个对象 |
| `gcp_service_account_key` 或 `oauth2_jwt_bearer` 的 `auth` | 仅更改您在其中发送的字段，`null` 会重置可选字段 |

如果您发送 `auth` (csharp, go: `Auth`)，它必须包含凭据的 `type`，且该值不能更改。要使用其他类型，请删除该凭据并添加一个新凭据。

执行以下任一操作的更新必须发送机密，否则会返回 `400` 和 `credential_auth_required`：

* 使凭据匹配之前不匹配的请求，例如添加或替换主机
* 更改 `auth` (csharp, go: `Auth`) 中的设置，例如 `scope` (csharp, go: `Scope`) 或 `token_endpoint` (java, php: `tokenEndpoint`; csharp, go: `TokenEndpoint`)

您发送的机密会替换已存储的机密：

| 类型 | 在 `auth` 中发送的机密 |
| ----- | ----- |
| `bearer` | 包含每个标头及其值的 `headers` |
| `basic` | `username` 和 `password` |
| `gcp_service_account_key` | `key` |
| `oauth2_jwt_bearer` | `private_key` |

## 只读凭据

API 可以读取 `read_only` (java, php: `readOnly`; csharp, go: `ReadOnly`) 为 `true` 的凭据，但更新或删除操作会返回 `400` 和 `credential_read_only`。用户需在 claude.ai 中更改和删除此类凭据。只读描述的是此 API 可以更改的内容，而不是 Claude 可以执行的操作。

在以下情况下，凭据为只读：

* 其 `auth.type` 不属于 API 可以添加的四种[凭据类型](https://platform.claude.com/docs/zh-CN/manage-claude/claude-tag-api/credential-rules#types)之一。例如 `aws_sigv4` 和 `oauth2_authorization_code`。
* 它具有此 API 不支持的设置，例如对 HTTP 方法的限制、其他端口或额外的 JWT 声明。
* Claude 无法使用它，因为它正在等待批准或未在 claude.ai 中启用。

在 claude.ai 中进行的更改可能会使您添加的凭据变为只读。此后 API 将无法轮换其机密。

API 不会显示只读凭据匹配哪些路径。其 `path_prefixes` (java, php: `pathPrefixes`; csharp, go: `PathPrefixes`) 始终为 `null` (python, rust: `None`; ruby, go: `nil`; java: `Optional.empty()`)，因此请在 claude.ai 中查看其路径。

## 凭据限制

您可以持续添加凭据，直到一个 Bundle 包含 100 个凭据（包括用户添加的凭据）。达到上限后，添加凭据会返回 `400` 和 `credential_limit_exceeded`。

超出以下任一限制的请求会返回 `400`，且不带错误代码：

| 字段 | 限制 |
| ----- | ----- |
| `display_name` | 255 个字符 |
| `allowed_hosts` | 1–100 个条目 |
| `path_prefixes` | 8 个条目，每个最多 128 字节 |
| `headers` | 1–16 个条目 |
| 标头的 `name` | 128 字节 |
| 标头的 `value` | 8,192 字节 |
| `username` | 1–512 字节 |
| `password` | 8,192 字节 |
| `key`、`private_key` | 65,536 字节 |
| `jwt_lifetime_seconds` | 1–3,600 |
| `token_endpoint`、`issuer`、`audience`、`subject`、`scope` | 每个 4,096 字节 |
