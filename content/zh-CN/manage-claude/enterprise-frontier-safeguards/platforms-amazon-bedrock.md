---
title: 在 Amazon Bedrock 上提供 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock
description: 成为 Amazon Bedrock 上的 Enterprise Frontier Safeguards 平台，为每位终端客户完成接入，发送其请求，并审查 Safety Case。
---

[Enterprise Frontier Safeguards（EFS）](https://www.anthropic.com/news/enterprise-frontier-safeguards)将保留的提示和响应存储在客户控制的存储中。本指南面向平台：即通过 Amazon Bedrock 向其自身客户（"终端客户"）提供 Claude 的公司。这些步骤适用于 [EFS 涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)。有关背景信息，请参阅[向您的客户提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms) 以及 [Amazon Bedrock 上的不同之处](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#differences)。

每位使用 EFS 的终端客户都隔离在您 AWS 账户中其专属的 Bedrock 项目中。您将该项目关联到一个 “user profile”（用户配置文件），用于向 Anthropic 标识该终端客户。这样，Anthropic 就可以将某一位终端客户的问题与其他客户隔离开来。

<Frame>
  ![两位终端客户，每位都有自己的用户配置文件，并关联到您 AWS 账户中其专属的 Bedrock 项目](https://platform.claude.com/docs/zh-CN/images/efs-for-your-customers-amazon-bedrock.svg)

  终端客户 A 和 B 并列显示。每位终端客户在您的 Anthropic 组织中都有自己的用户配置文件，并关联到您 AWS 账户中其专属的 Bedrock 项目。Enterprise Frontier Safeguards (EFS) 为每个项目开启，为账户关闭。
</Frame>

## 前提条件

您需要满足以下条件：

* 一个用于承载您客户流量的 AWS 账户
* 一个权限包含 `sts:GetWebIdentityToken` 和 `sts:TagGetWebIdentityToken` 的 AWS 角色
* AWS CLI 2.42.0 或更高版本
* 一个 Anthropic 组织，且已以组织管理员身份[登录 `ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)
* 您的 Anthropic 和 AWS 客户团队授予的以平台身份申请的许可

请勿将 EFS 用于包含"protected health information"（受保护的健康信息），即 PHI 的流量，即使您已与您的云提供商签订了"Business Associate Agreement"（业务伙伴协议），即 BAA。如果您的公司已与 Anthropic 签订了 BAA，则您的组织目前无法在此平台上使用 EFS。

<Warning>
  请勿使用已为您自身流量启用 EFS 的 AWS 账户，也不要使用启用了零数据保留的账户。这些步骤会为该账户关闭 EFS 和 Enterprise Data Controls，这也可能导致其零数据保留终止。
</Warning>

## 1. 成为 EFS 平台

### 申请

在您的 AWS 账户中开启出站身份联合，这样 AWS 就可以向 Anthropic 确认该账户归您所有：

```bash
aws iam enable-outbound-web-identity-federation
```

然后，开始申请：

```bash
aws bedrock start-trusted-access-program-account-application \
  --program-identifier anthropic-efs-platform \
  --region us-east-1
```

请在一小时内使用响应中的 `applicationToken` 打开此链接。请将该链接视为机密。

```text wrap
https://portal.anthropic.com/partner-login/aws#applicationToken=<application token>
```

该链接会打开 Verification Portal。在该处将 AWS 账户关联到 Anthropic 组织后，您无法自行解除关联。

1. 登录将用于保存您的用户配置文件的 Anthropic 组织。
2. 关联您的 AWS 账户并申请成为平台。
3. 针对客户用途[接受 EFS 条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms)，然后返回此页面。

### 等待批准

Anthropic 会审核您的申请。当以下命令返回状态 `eligible` 时，表示您已获批准：

```bash
aws bedrock get-trusted-access-program \
  --program-identifier anthropic-efs-platform \
  --region us-east-1
```

### 为账户关闭 EFS 和 Enterprise Data Controls

EFS 应仅对符合条件的终端客户的项目开启。每位终端客户都必须隔离在自己的项目中，并且您需要分别声明每位客户符合条件。为整个账户或 AWS 组织开启 EFS 会破坏这种隔离，还可能导致未指定已关联项目的请求因 400 错误而失败。

同时关闭 EFS 和 [Enterprise Data Controls](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview#enterprise-data-controls)，这样即使您的 AWS 组织注册了它们，您的账户也不会继承：

```bash
aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-efs \
  --opt-in disabled \
  --region us-east-1

aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-edc \
  --opt-in disabled \
  --region us-east-1
```

### 注册为平台

将您的 AWS 账户注册到平台计划：

```bash
aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-efs-platform \
  --opt-in enabled \
  --region us-east-1
```

## 2. 设置存储桶和密钥

对于每位[符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#check-eligibility)，决定由谁持有 S3 存储桶和 KMS 密钥。持有者同时负责[审查 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#review-safety-cases)。

| 终端客户 | 其数据的存储位置 | 由谁审查 Safety Case |
| ----- | ----- | ----- |
| 符合条件，由您持有存储桶和密钥 | 您的存储桶 | 您 |
| 符合条件，由其持有存储桶和密钥 | 其存储桶 | 终端客户 |
| [不符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#without-efs) | Amazon 的存储 | Amazon |

### 创建存储桶和密钥

持有存储桶和密钥的一方按照 [AWS 的存储桶和密钥说明](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html#efs-edc-setup)进行操作，并使用以下设置：

* **账户：** 如果由您持有存储桶，请使用发出请求的 AWS 账户。如果使用其他任何账户，您的对话记录可能会省略您的系统提示和工具定义。
* **区域：** 使用您将创建终端客户项目的区域。
* **策略：** 在存储桶策略和密钥策略中，将 `aws:SourceAccount` 设置为您平台的 AWS 账户 ID，而不是终端客户的账户 ID。
* **通知：** 为 `review-cases/` 和 `review-notices/` 设置 S3 事件通知，确保不会遗漏任何 Safety Case。

不要设置以下任何一项。AWS 会接受这样的存储桶，但向其投递会失败。

* Object Lock 默认保留期
* 拒绝不带加密标头的上传的存储桶策略

### 如果由终端客户持有存储桶和密钥

终端客户需要为您的 AWS 角色授予以下访问权限，以便您可以[在其项目上保存存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#save-bucket-and-key)：

* `s3:GetObject` 和 `s3:PutObject`，仅限于 `amazon-bedrock-retention-storage-validation/*`
* 对该密钥的 `kms:GenerateDataKey` 和 `kms:Decrypt`

终端客户收到的对话记录会省略您的系统提示和工具定义。请不要将其用户的内容放在系统提示中，因为其审查人员将看不到这些内容。有关更多信息，请阅读[您的客户可以看到的内容](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#what-your-customer-can-see)。

## 3. 为终端客户完成接入

在为每位使用 EFS 的终端客户选择或[设置其存储桶和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#bucket-and-key)之后，对其重复此步骤。如果他们已有用户配置文件、从您这里购买 API 访问权限，或向其自身客户提供 Claude，请先阅读[其他类型的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#other-end-customers)。

### 检查其是否符合条件

[资格检查](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-eligibility)与 Claude Platform 上的相同。获取 Anthropic 最新资格列表的 ID，该 ID 以 `elst_` 开头：

<CodeGroup>
  <CodeGroupItem>
    调用 Claude API 的 cURL 示例通过 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)获取访问令牌。工作负载（例如服务器）则改为在 `Authorization` 标头中发送其[联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)。

    ```bash cURL
    curl "https://api.anthropic.com/v1/user_profiles/eligibility_lists?policy=efs_edc_20261119&limit=1" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: platform-efs-attestation-2026-11-05"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:user-profiles:eligibility-lists list \
    --policy efs_edc_20261119 \
    --limit 1 \
    --max-items 1
  ```

  ```python Python
  client = anthropic.Anthropic()

  page = client.beta.user_profiles.eligibility_lists.list(
      policy="efs_edc_20261119",
      limit=1,
  )

  for version in page.data:
      print(version.id, version.file.size_bytes, version.file.sha256)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const page = await client.beta.userProfiles.eligibilityLists.list({
    policy: "efs_edc_20261119",
    limit: 1
  });

  for (const version of page.data) {
    console.log(version.id, version.file.size_bytes, version.file.sha256);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.UserProfiles.EligibilityLists.List(
      new() { Policy = "efs_edc_20261119", Limit = 1 }
  );

  foreach (var version in page.Items)
  {
      Console.WriteLine($"{version.ID} {version.File.SizeBytes} {version.File.Sha256}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  page, err := client.Beta.UserProfiles.EligibilityLists.List(
  	context.Background(),
  	anthropic.BetaUserProfileEligibilityListListParams{
  		Policy: "efs_edc_20261119",
  		Limit:  anthropic.Int(1),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, version := range page.Data {
  	fmt.Println(version.ID, version.File.SizeBytes, version.File.Sha256)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.userprofiles.eligibilitylists.EligibilityListListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = EligibilityListListParams.builder()
          .policy("efs_edc_20261119")
          .limit(1)
          .build();
      var page = client.beta().userProfiles().eligibilityLists().list(params);

      for (var version : page.data()) {
          IO.println(version.id() + " " + version.file().sizeBytes() + " " + version.file().sha256());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $page = $client->beta->userProfiles->eligibilityLists->list(
      policy: 'efs_edc_20261119',
      limit: 1,
  );

  foreach ($page->getItems() as $version) {
      echo "{$version->id} {$version->file->sizeBytes} {$version->file->sha256}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.user_profiles.eligibility_lists.list(
    policy: "efs_edc_20261119",
    limit: 1
  )

  page.data.each do |version|
    puts "#{version.id} #{version.file.size_bytes} #{version.file.sha256}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = EligibilityListListParams::new("efs_edc_20261119").limit(1);
  let lists = client.beta().user_profiles().eligibility_lists();
  let page = lists.list(params).await?;

  for version in page.data {
      let file = version.file;
      println!("{} {} {}", version.id, file.size_bytes, file.sha256);
  }
  ```
</CodeGroup>

[下载该列表](https://platform.claude.com/docs/zh-CN/api/beta/user_profiles/eligibility_lists/download)到您自己的系统中，并[在其中查找该终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#match-your-end-customers)。您的 Anthropic 客户团队为此提供了一个脚本。如果该终端客户不在列表中，请咨询您的客户团队。

### 创建其用户配置文件

创建配置文件并声明该终端客户在列表中。使用上一步中的列表 ID：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -H "content-type: application/json" \
    -d '{
      "name": "Example Co",
      "policy_attestations": {
        "efs_edc_20261119": {
          "type": "list",
          "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2"
        }
      }
    }'
  ```

  ```bash CLI
  ant beta:user-profiles create \
    --name "Example Co" \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119:
      type: list
      eligibility_list_id: elst_011CZkZEw1jJdr7oATSiWoB2
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.create(
      name="Example Co",
      policy_attestations={
          "efs_edc_20261119": {
              "type": "list",
              "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
          },
      },
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.beta.userProfiles.create({
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: {
        type: "list",
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.UserProfiles;

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Create(
      new()
      {
          Name = "Example Co",
          PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
          {
              ["efs_edc_20261119"] = new BetaUserProfilePolicyAttestationListMatch(
                  "elst_011CZkZEw1jJdr7oATSiWoB2"
              ),
          },
          Betas = ["platform-efs-attestation-2026-11-05"],
      }
  );

  Console.WriteLine(profile.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.New(
  	context.Background(),
  	anthropic.BetaUserProfileNewParams{
  		Name: anthropic.String("Example Co"),
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": anthropic.BetaUserProfilePolicyAttestationParamsOfList(
  				"elst_011CZkZEw1jJdr7oATSiWoB2",
  			),
  		},
  		Betas: []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.ID)
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.userprofiles.UserProfileCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileCreateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonValue.from(Map.of(
              "type", "list",
              "eligibility_list_id", "elst_011CZkZEw1jJdr7oATSiWoB2")))
          .build();
      var params = UserProfileCreateParams.builder()
          .name("Example Co")
          .policyAttestations(attestations)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().create(params);

      IO.println(profile.id());
  }
  ```

  ```php PHP
  use Anthropic\Beta\UserProfiles\BetaUserProfilePolicyAttestationListMatch;

  $client = new Client();

  $profile = $client->beta->userProfiles->create(
      name: 'Example Co',
      policyAttestations: [
          'efs_edc_20261119' => BetaUserProfilePolicyAttestationListMatch::with(
              eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
          ),
      ],
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo $profile->id, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.beta.user_profiles.create(
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: {
        type: :list,
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  )

  puts profile.id
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::{
          AnthropicBeta,
          user_profiles::{BetaUserProfilePolicyAttestationParams, UserProfileCreateParams},
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let attestation = BetaUserProfilePolicyAttestationParams::list("elst_011CZkZEw1jJdr7oATSiWoB2");
      let params = UserProfileCreateParams::new()
          .name("Example Co")
          .policy_attestations([("efs_edc_20261119", attestation)])
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().create(params).await?;

      println!("{}", profile.id);
      Ok(())
  }
  ```
</CodeGroup>

将配置文件的 ID（以 `uprof_` 开头）存储为 `PROFILE_ID`。在继续之前，请[等待 Anthropic 批准该配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)。检索该配置文件，并检查 `programs.efs.status` (csharp, go: `Programs.Efs.Status`) 是否为 `active`：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant user-profiles retrieve --user-profile-id "$PROFILE_ID"
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.user_profiles.retrieve(profile_id)

  print(profile.programs)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.userProfiles.retrieve(profileId);

  console.log(profile.programs);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var profile = await client.UserProfiles.Retrieve(profileId);

  Console.WriteLine(profile.Programs);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.UserProfiles.Get(
  	context.Background(),
  	profileID,
  	anthropic.UserProfileGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.Programs.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var profile = client.userProfiles().retrieve(profileId);

  IO.println(profile.programs());
  ```

  ```php PHP
  $client = new Client();

  $profile = $client->userProfiles->retrieve($profileId);

  echo json_encode($profile->programs, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.user_profiles.retrieve(profile_id)

  puts profile.programs
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let profile = client.user_profiles().retrieve(&profile_id).await?;

  println!("{:#?}", profile.programs);
  ```
</CodeGroup>

### 创建其项目

为该终端客户单独创建一个 Bedrock 项目：

```bash
aws bedrock create-project \
  --name example-co \
  --data-retention mode=aws_review \
  --region us-east-1
```

保留响应中项目的 ID（`PROJECT_ID`）和 ARN。

切勿将项目或用户配置文件重复用于其他终端客户。

### 将项目关联到配置文件

为该项目获取新的申请令牌。该令牌的有效期约为一小时。

```bash
aws bedrock start-trusted-access-program-project-application \
  --program-identifier anthropic-efs \
  --project-identifier "$PROJECT_ID" \
  --region us-east-1
```

将响应中的 `applicationToken` 存储在 `APPLICATION_TOKEN` 环境变量中。

然后，使用属于组织管理员的凭据关联项目和配置文件。SDK 没有针对此端点的方法，因此请发送自定义请求。将配置文件的 ID 放在路径中，并将 `workspace_arn` 设置为项目的 ARN，与 AWS 返回的完全一致：

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID/providers/aws/bedrock_workspaces" \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: user-profiles-bedrock-workspaces-2026-10-21" \
    -H "content-type: application/json" \
    -d @- <<JSON
  {
    "workspace_arn": "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
    "application_token": "$APPLICATION_TOKEN"
  }
  JSON
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI 没有用于此请求的命令。请使用 cURL，它可以配合您的 CLI 登录使用。
  </CodeGroupItem>

  ```python Python
  client = anthropic.Anthropic()

  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  link = client.post(
      f"/v1/user_profiles/{profile_id}/providers/aws/bedrock_workspaces",
      cast_to=object,
      body={
          "workspace_arn": "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
          "application_token": os.environ["APPLICATION_TOKEN"],
      },
      options={
          "headers": {"anthropic-beta": "user-profiles-bedrock-workspaces-2026-10-21"},
      },
  )

  print(link)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

  const response = await client.post(
    `/v1/user_profiles/${profileId}/providers/aws/bedrock_workspaces`,
    {
      headers: { "anthropic-beta": "user-profiles-bedrock-workspaces-2026-10-21" },
      body: {
        workspace_arn: "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
        application_token: process.env.APPLICATION_TOKEN
      }
    }
  );

  console.log(response);
  ```

  ```csharp C#
  using System.Text;
  using System.Text.Json.Nodes;

  var profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";
  // 将 ANTHROPIC_AUTH_TOKEN 设置为 `ant auth print-credentials --access-token` 的输出
  var authToken = Environment.GetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN");

  using HttpClient http = new();
  http.DefaultRequestHeaders.Authorization = new("Bearer", authToken);
  http.DefaultRequestHeaders.Add("anthropic-version", "2026-10-21");
  http.DefaultRequestHeaders.Add("anthropic-beta", "user-profiles-bedrock-workspaces-2026-10-21");

  JsonObject body = new()
  {
      ["workspace_arn"] = "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
      ["application_token"] = Environment.GetEnvironmentVariable("APPLICATION_TOKEN"),
  };

  using var response = await http.PostAsync(
      $"https://api.anthropic.com/v1/user_profiles/{profileId}/providers/aws/bedrock_workspaces",
      new StringContent(body.ToJsonString(), Encoding.UTF8, "application/json")
  );

  Console.WriteLine(await response.Content.ReadAsStringAsync());
  ```

  ```go Go
  client := anthropic.NewClient()

  var response []byte
  err := client.Post(
  	context.Background(),
  	"/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9/providers/aws/bedrock_workspaces",
  	map[string]string{
  		"workspace_arn":     "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
  		"application_token": os.Getenv("APPLICATION_TOKEN"),
  	},
  	&response,
  	option.WithHeader("anthropic-beta", "user-profiles-bedrock-workspaces-2026-10-21"),
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(string(response))
  ```

  ```java Java
  import com.anthropic.core.http.HttpMethod;
  import com.anthropic.core.http.HttpRequest;
  import com.anthropic.core.http.HttpRequestBody;

  void main() throws IOException {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();
      var options = client.options();

      var request = HttpRequest.builder()
          .method(HttpMethod.POST)
          .baseUrl(options.baseUrl())
          .addPathSegments("v1", "user_profiles", "uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .addPathSegments("providers", "aws", "bedrock_workspaces")
          .headers(options.headers())
          .putHeader("anthropic-version", "2026-10-21")
          .putHeader("anthropic-beta", "user-profiles-bedrock-workspaces-2026-10-21")
          .body(HttpRequestBody.ofJson(Map.of(
              "workspace_arn", "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
              "application_token", System.getenv("APPLICATION_TOKEN"))))
          .build();

      try (var response = options.httpClient().execute(request)) {
          IO.println(new String(response.body().readAllBytes()));
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $response = $client->request(
      method: 'post',
      path: '/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9/providers/aws/bedrock_workspaces',
      headers: ['anthropic-beta' => 'user-profiles-bedrock-workspaces-2026-10-21'],
      body: [
          'workspace_arn' => 'arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456',
          'application_token' => getenv('APPLICATION_TOKEN'),
      ],
  );

  echo $response->getBody(), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new
  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  response = client.request(
    method: :post,
    path: "/v1/user_profiles/#{profile_id}/providers/aws/bedrock_workspaces",
    headers: { "anthropic-beta" => "user-profiles-bedrock-workspaces-2026-10-21" },
    body: {
      workspace_arn: "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
      application_token: ENV.fetch("APPLICATION_TOKEN")
    }
  )

  puts response
  ```

  ```rust Rust
  use anthropic::Client;
  use serde_json::{Value, json};

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9";
      let token = std::env::var("APPLICATION_TOKEN").expect("APPLICATION_TOKEN must be set");

      let path = format!("/v1/user_profiles/{profile_id}/providers/aws/bedrock_workspaces");
      let beta = "user-profiles-bedrock-workspaces-2026-10-21";
      let response: Value = client
          .post(path)
          .header("anthropic-beta", beta)
          .json_body(&json!({
              "workspace_arn": "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
              "application_token": token,
          }))
          .await?;

      println!("{response:#}");
      Ok(())
  }
  ```
</CodeGroup>

成功的响应包含一个以 `bewo_` 开头的 ID。

### 在项目上保存存储桶和密钥

将它们保存在每个项目上，而不是您的账户上。使用密钥的 ARN、存储桶的 ARN 以及拥有该存储桶的账户 ID：

```bash
aws bedrock put-project-data-retention-storage \
  --project-identifier "$PROJECT_ID" \
  --model-provider anthropic \
  --storage-destination customer_managed \
  --storage-configuration "kmsKeyArn=arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab,s3BucketArn=arn:aws:s3:::amzn-s3-demo-bucket,s3BucketOwner=111122223333" \
  --region us-east-1
```

如果 AWS 返回 `ConflictException`，说明 Anthropic 的批准尚未同步到 AWS。请几分钟后重试。

### 为项目开启 EFS

将项目注册到 EFS：

```bash
aws bedrock put-trusted-access-program-project-enrollment \
  --program-identifier anthropic-efs \
  --project-identifier "$PROJECT_ID" \
  --opt-in enabled \
  --region us-east-1
```

## 4. 发送请求

将每个 EFS 请求发送到项目所在区域的 `bedrock-runtime` 端点，并同时指定项目及其关联的用户配置文件。如果配置文件缺失或不一致，请求会因 400 错误而失败。未指定项目的请求可能会在没有 EFS 的情况下被处理，且不会报错。

如果使用 Anthropic SDK，请[安装最新版本及其 Bedrock 包](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#install-an-sdk)。其 `bedrock-runtime` 客户端调用 `InvokeModel`，因此请在 `X-Amzn-Bedrock-ProjectIdentifier` 标头中发送项目 ID。SDK 的工作区 ID 参数并不指定项目。

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://bedrock-runtime.us-east-1.amazonaws.com/anthropic/v1/messages \
    --aws-sigv4 "aws:amz:us-east-1:bedrock" \
    -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "content-type: application/json" \
    -H "anthropic-version: 2023-06-01" \
    -H "anthropic-workspace-id: proj_abc123def456" \
    -d '{
      "model": "us.anthropic.claude-fable-5-2",
      "max_tokens": 128,
      "messages": [{"role": "user", "content": "Hello"}],
      "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9"
    }'
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI 无法在此请求中指定 Bedrock 项目。请使用 cURL 或 SDK。
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicBedrock

  client = AnthropicBedrock(aws_region="us-east-1")

  message = client.messages.create(
      model="us.anthropic.claude-fable-5-2",
      max_tokens=128,
      messages=[{"role": "user", "content": "Hello"}],
      user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
      extra_headers={"X-Amzn-Bedrock-ProjectIdentifier": "proj_abc123def456"},
  )

  print(message.content)
  ```

  ```typescript TypeScript
  import { AnthropicBedrock } from "@anthropic-ai/bedrock-sdk";

  const client = new AnthropicBedrock({ awsRegion: "us-east-1" });

  const message = await client.messages.create(
    {
      model: "us.anthropic.claude-fable-5-2",
      max_tokens: 128,
      messages: [{ role: "user", content: "Hello" }],
      user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9"
    },
    { headers: { "X-Amzn-Bedrock-ProjectIdentifier": "proj_abc123def456" } }
  );

  console.log(message);
  ```

  ```csharp C#
  using Anthropic.Bedrock;
  using Anthropic.Models.Messages;

  // 将 AWS_REGION 设置为 us-east-1
  AnthropicBedrockClient client = new(
      await AnthropicBedrockCredentialsHelper.FromEnv()
          ?? throw new InvalidOperationException("AWS credentials not configured.")
  );

  var message = await client
      .WithOptions(options =>
          options with
          {
              ExtraHeaders = new Dictionary<string, string>
              {
                  ["X-Amzn-Bedrock-ProjectIdentifier"] = "proj_abc123def456",
              },
          }
      )
      .Messages.Create(
          new()
          {
              Model = "us.anthropic.claude-fable-5-2",
              MaxTokens = 128,
              Messages = [new UserMessageParam { Content = "Hello" }],
              UserProfileID = "uprof_011CZkZCu8hGbp5mYRQgUmz9",
          }
      );

  Console.WriteLine(message);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/bedrock"
  	"github.com/anthropics/anthropic-sdk-go/v2/option"
  	"github.com/aws/aws-sdk-go-v2/config"
  )

  func main() {
  	ctx := context.Background()
  	client := anthropic.NewClient(
  		bedrock.WithLoadDefaultConfig(ctx, config.WithRegion("us-east-1")),
  	)

  	message, err := client.Messages.New(
  		ctx,
  		anthropic.MessageNewParams{
  			Model:     "us.anthropic.claude-fable-5-2",
  			MaxTokens: 128,
  			Messages: []anthropic.MessageParam{
  				anthropic.NewUserMessage(anthropic.NewTextBlock("Hello")),
  			},
  			UserProfileID: anthropic.String("uprof_011CZkZCu8hGbp5mYRQgUmz9"),
  		},
  		option.WithHeader("X-Amzn-Bedrock-ProjectIdentifier", "proj_abc123def456"),
  	)
  	if err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(message.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.bedrock.backends.BedrockBackend;
  import com.anthropic.models.messages.MessageCreateParams;
  import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider;
  import software.amazon.awssdk.regions.Region;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(BedrockBackend.builder()
              .awsCredentialsProvider(DefaultCredentialsProvider.builder().build())
              .region(Region.US_EAST_1)
              .build())
          .build();

      var params = MessageCreateParams.builder()
          .model("us.anthropic.claude-fable-5-2")
          .maxTokens(128L)
          .addUserMessage("Hello")
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .putAdditionalHeader("X-Amzn-Bedrock-ProjectIdentifier", "proj_abc123def456")
          .build();
      var message = client.messages().create(params);

      IO.println(message.content());
  }
  ```

  ```php PHP
  use Anthropic\Bedrock\Client as BedrockClient;

  $client = BedrockClient::fromEnvironment(region: 'us-east-1');

  $message = $client->messages->create(
      maxTokens: 128,
      messages: [['role' => 'user', 'content' => 'Hello']],
      model: 'us.anthropic.claude-fable-5-2',
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      requestOptions: [
          'extraHeaders' => [
              'X-Amzn-Bedrock-ProjectIdentifier' => 'proj_abc123def456',
          ],
      ],
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  # 需要 aws-sdk-bedrockruntime gem
  client = Anthropic::BedrockClient.new(aws_region: "us-east-1")

  message = client.messages.create(
    model: "us.anthropic.claude-fable-5-2",
    max_tokens: 128,
    messages: [{ role: "user", content: "Hello" }],
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    request_options: {
      extra_headers: { "X-Amzn-Bedrock-ProjectIdentifier" => "proj_abc123def456" }
    }
  )

  puts message
  ```

  ```rust Rust
  // cargo add anthropic --features bedrock
  use anthropic::{
      platforms::bedrock,
      types::messages::{MessageCreateParams, MessageParam},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = bedrock::ClientBuilder::from_env()
          .region("us-east-1")
          .build()?;

      let model = "us.anthropic.claude-fable-5-2";
      let params = MessageCreateParams::builder()
          .model(model)
          .max_tokens(128)
          .messages([MessageParam::user("Hello")])
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .build();
      let message = client
          .messages()
          .create(params)
          .header("X-Amzn-Bedrock-ProjectIdentifier", "proj_abc123def456")
          .await?;

      println!("{}", message.text());
      Ok(())
  }
  ```
</CodeGroup>

每个 API（包括其 “streaming”（流式传输）版本）接收这两个 ID 的方式各不相同：

| API | 项目 ID | `user_profile_id` |
| ----- | ----- | ----- |
| Messages | `anthropic-workspace-id` 标头 | 请求体 |
| `InvokeModel` | `X-Amzn-Bedrock-ProjectIdentifier` 标头 | 请求体 |
| `Converse` | 请求体中的 `projectIdentifier` | `additionalModelRequestFields` |

在 AWS SDK 中，将项目 ID 作为 `projectIdentifier` 传递。指定终端客户项目的请求不能使用应用推理配置文件。

## 审查 Safety Case

当自动审查发现可能的滥用行为时，存储桶的 `review-cases/` 下会出现一个 Safety Case 文件。该文件列出了被标记的对话记录。持有存储桶的一方应：

1. 阅读对话记录并[调查该 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#investigate)。
2. 在 Safety Case 到达后的 7 个日历日内，将响应保存为 `review-responses/CASE_ID.json`，其中 `CASE_ID` 为该 Safety Case 的 ID。仅使用以下字段，因为包含其他字段的响应会被丢弃。

```json
{
  "schema_version": 1,
  "case_id": "<id from the Case file>",
  "submitted_at": "2026-12-17T19:12:40Z",
  "determination": "no_violation",
  "policy_categories": [],
  "verdicts": []
}
```

对于违规情况，将 `determination` 设置为 `violation`，并复制该 Safety Case 的 `policy_categories` 中您已确认的类别，最多四个。如果没有合适的类别，请使用类别 `other`。

如果某位终端客户的 Safety Case 未获答复，且 Anthropic 无法联系到您，该终端客户可能会失去对 [EFS 涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)的访问权限。如需申请恢复访问，请联系您的 Anthropic 客户团队。

## 保持访问正常

[跟踪每位终端客户的批准状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes)，并为新的终端客户[使用最新的资格列表](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#check-for-new-versions)。

如果密钥或存储桶变得不可用，请在 24 小时内恢复访问。超过该时间后，使用该存储桶和密钥的终端客户可能会失去对 [EFS 涵盖的模型](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)的访问权限。

## 为终端客户关闭 EFS

没有 EFS 时，Amazon 会存储并审查终端客户被保留的请求。当终端客户退出 EFS 或失去批准时，请执行以下操作：

1. [在不指定项目的情况下发送其请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#without-efs)。
2. 使用 `--opt-in disabled` 重复执行[为项目开启 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#turn-on-efs)。

此后，仍指定该项目的请求可能会因 400 错误而失败。

## 其他类型的终端客户

某些终端客户需要对其用户配置文件进行更改：

| 终端客户 | 操作 |
| ----- | ----- |
| 已有用户配置文件并继续使用 | [将该配置文件标记为符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)，而不是新建一个。 |
| 需要使用其他用户配置文件 | 配置文件不应更改，但如果您需要更改，请勿在任意 30 天期间内更改超过一次。<br />已关联的项目无法转移到其他配置文件，因此请使用新的配置文件和新的项目重复执行[为终端客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#onboard)。 |
| 从您这里购买 API 访问权限 | 将[配置文件的访问类型](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile)设置为 `passthrough`。 |
| 向其自身客户提供 Claude | [使用两个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude)，因为只有其内部使用才能获得 EFS。 |

### 如果终端客户不使用 EFS

不使用 EFS 的终端客户不需要项目。在不附带该声明的情况下[创建其用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#send-the-create-request)，并仅发送其[用户配置文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#amazon-bedrock-models)。如果其请求被保留，将由 Amazon 存储并审查。

要为他们提供 Claude Fable 模型或 Claude Opus 5.6，请在您使用的每个区域中设置账户的保留模式：

```bash
aws bedrock put-account-data-retention --mode aws_review --region us-east-1
```

## Amazon Bedrock 上的不同之处

本页链接到的 EFS 页面描述的是 Claude Platform。阅读时请注意以下变化：

| 页面中描述的内容 | 在 Amazon Bedrock 上 |
| ----- | ----- |
| 开启了 EFS 的工作区 | 使用终端客户的项目。 |
| 未开启 EFS 的工作区 | [在不指定项目的情况下发送请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#without-efs)。 |
| 设置存储 | [通过 AWS 进行设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#bucket-and-key)。 |
| 获取 Safety Case | 它们[仅以文件形式](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#review-safety-cases)提供。 |
| 新 Safety Case 的警报 | 使用 [S3 事件通知](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock#create-bucket-and-key)。 |

## 关于为您的客户提供 EFS 的更多信息

<CardGroup cols={1}>
  <Card title="向您的客户提供 EFS" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms">
    工作原理，以及适合您的路径。
  </Card>
</CardGroup>
