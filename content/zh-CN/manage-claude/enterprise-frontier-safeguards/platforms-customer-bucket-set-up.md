---
title: 设置客户自己的存储桶和密钥
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up
description: 连接由您的客户持有的存储桶和密钥，并将已开启 Enterprise Frontier Safeguards 的工作区关联到该客户。
---

如果客户在使用 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)时持有自己的存储桶，由您注册其 <Where bucket="s3" label="Amazon S3">Amazon S3</Where> <Where bucket="gcs" label="Google Cloud Storage">Google Cloud Storage</Where> 存储桶，由客户创建该存储桶和密钥（如有）。然后，您将一个工作区关联到该客户。

## 前提条件

您需要：

* **平台：** Claude Platform。对于其他平台，请从 [EFS 可用性](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#availability)开始。
* **已获批准的用户配置文件：** 您已[为客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard)，并且 Anthropic 已批准客户的用户配置文件。
* **访问权限：** 您已[检查您的组织对 EFS 的访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#anthropic-setup)；如果您要注册客户的密钥，还需检查对客户管理密钥的访问权限。
* **角色：** 组织管理员。
* **存储桶详细信息：** 来自您客户的新存储桶名称、其区域，以及客户的 <Where bucket="s3" label="Amazon S3">AWS 账户 ID</Where> <Where bucket="gcs" label="Google Cloud Storage">Google Cloud 项目编号和项目 ID</Where>。

<Where bucket="s3" label="Amazon S3">

在您的客户选择区域之前，请向其发送[支持的 AWS 区域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#create-the-bucket)，以及针对[阻止 Anthropic 的 AWS 组织政策](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#if-an-aws-organization-policy-blocks-anthropic)的检查说明。

</Where>

<Where bucket="gcs" label="Google Cloud Storage">

在您的客户选择区域之前，请向其发送[支持的 Cloud Storage 区域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#supported-regions)，以及[需要检查的组织政策](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#check-your-policies)。

</Where>

<Where method="api" label="Admin API">

所需调用即[客户自有存储的 Admin API 步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api)中的调用，并使用本页面上的设置。请使用<Where bucket="s3" label="Amazon S3">[对您的请求进行身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-authenticate)</Where> <Where bucket="gcs" label="Google Cloud Storage">[对您的 Cloud Storage 请求进行身份验证](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-authenticate)</Where>中的凭据，而不是用于[接入调用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials)的凭据。Console Admin API 密钥可以注册存储桶，但无法附加存储，也无法创建已附加存储的工作区。

</Where>

## 1. 连接客户的存储桶

<Warning>
  请在连接存储桶时设置客户的用户配置文件。您之后无法再添加它；如果没有设置，其他客户的数据可能会进入该存储桶。
</Warning>

在连接存储桶之前，请阅读[您的客户可以看到的内容](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket#what-your-customer-can-see)。在 beta 期间，请在附加客户的存储桶或注册其密钥之前与您的 Anthropic 客户团队沟通。附加该存储桶可能会影响对话记录和 Safety Case 是否会到达您组织的存储桶（包括您自己的存储桶）。

<Where method="console" label="Claude Console">

在 Claude Console 的[数据保留](https://platform.claude.com/data-controls/retention)页面顶部选择 **组织** 后，按照 **存储目标位置** 下的 **连接存储** 进行操作。对于客户的存储桶，该对话框还需要另外两项：

* 选择 **将此存储目标专用于您的某一位客户** 以及该客户的用户配置文件。如果该复选框未出现，请取消并[使用 Admin API 注册存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#api-register)。
* 在 <Where bucket="s3" label="Amazon S3">**在 AWS 中创建**</Where> <Where bucket="gcs" label="Google Cloud Storage">**在 Google Cloud 中创建**</Where> 处，将该步骤显示的内容提供给您的客户。

</Where>

<Where method="api" label="Admin API">

调用 `POST /v1/organizations/external_storage`，并将 `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) 设置为客户的用户配置文件 ID。<Where bucket="gcs" label="Google Cloud Storage">发送此示例中的请求，但将其中的 `provider_config` (java, php: `providerConfig`; csharp, go: `ProviderConfig`) 替换为[注册您的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-register)中的 `gcp` 配置。</Where>

<CodeGroup>
  <CodeGroupItem>
    此请求发送来自 `$ANTHROPIC_ADMIN_KEY` 的 Console Admin API 密钥。

    ```bash cURL
    curl https://api.anthropic.com/v1/organizations/external_storage \
      -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: efs-2026-10-01" \
      -H "content-type: application/json" \
      -d '{
        "display_name": "Example Co retention",
        "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
        "provider_config": {
          "type": "aws",
          "account_id": "444455556666",
          "bucket_name": "exampleco-claude-retention",
          "region": "us-east-1"
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:organization:external-storage create \
    --display-name "Example Co retention" \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --provider-config '{type: aws, account_id: "444455556666", bucket_name: exampleco-claude-retention, region: us-east-1}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  storage = client.beta.organization.external_storage.create(
      display_name="Example Co retention",
      user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
      provider_config={
          "type": "aws",
          "account_id": "444455556666",
          "bucket_name": "exampleco-claude-retention",
          "region": "us-east-1",
      },
  )

  print(f"id: {storage.id}")
  print(f"status: {storage.status.type}")
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const storage = await client.beta.organization.externalStorage.create({
    display_name: "Example Co retention",
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    provider_config: {
      type: "aws",
      account_id: "444455556666",
      bucket_name: "exampleco-claude-retention",
      region: "us-east-1"
    }
  });

  console.log(`id: ${storage.id}`);
  console.log(`status: ${storage.status.type}`);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.ExternalStorage;

  AnthropicClient client = new();

  var storage = await client.Beta.Organization.ExternalStorage.Create(new()
  {
      DisplayName = "Example Co retention",
      UserProfileID = "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      ProviderConfig = new BetaAwsExternalStorageConfigParam
      {
          AccountID = "444455556666",
          BucketName = "exampleco-claude-retention",
          Region = "us-east-1",
      },
  });

  Console.WriteLine($"id: {storage.ID}");
  Console.WriteLine($"status: {storage.Status.Type.Raw()}");
  ```

  ```go Go
  client := anthropic.NewClient()

  storage, err := client.Beta.Organization.ExternalStorage.New(
  	context.Background(),
  	anthropic.BetaOrganizationExternalStorageNewParams{
  		DisplayName:   anthropic.String("Example Co retention"),
  		UserProfileID: anthropic.String("uprof_011CZkZCu8hGbp5mYRQgUmz9"),
  		ProviderConfig: anthropic.BetaOrganizationExternalStorageNewParamsProviderConfigUnion{
  			OfAWS: &anthropic.BetaAWSExternalStorageConfigParam{
  				AccountID:  "444455556666",
  				BucketName: "exampleco-claude-retention",
  				Region:     "us-east-1",
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Printf("id: %s\n", storage.ID)
  fmt.Printf("status: %s\n", storage.Status.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.organization.externalstorage.BetaAwsExternalStorageConfigParam;
  import com.anthropic.models.beta.organization.externalstorage.ExternalStorageCreateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ExternalStorageCreateParams.builder()
          .displayName("Example Co retention")
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .providerConfig(BetaAwsExternalStorageConfigParam.builder()
              .accountId("444455556666")
              .bucketName("exampleco-claude-retention")
              .region("us-east-1")
              .build())
          .build();
      var storage = client.beta().organization().externalStorage().create(params);

      IO.println("id: " + storage.id());
      IO.println("status: " + storage.status().type());
  }
  ```

  ```php PHP
  $client = new Client();

  $storage = $client->beta->organization->externalStorage->create(
      displayName: 'Example Co retention',
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      providerConfig: [
          'type' => 'aws',
          'accountID' => '444455556666',
          'bucketName' => 'exampleco-claude-retention',
          'region' => 'us-east-1',
      ],
  );

  echo "id: {$storage->id}\n";
  echo "status: {$storage->status->type}\n";
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  storage = client.beta.organization.external_storage.create(
    display_name: "Example Co retention",
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    provider_config: {
      type: :aws,
      account_id: "444455556666",
      bucket_name: "exampleco-claude-retention",
      region: "us-east-1"
    }
  )

  puts "id: #{storage.id}"
  puts "status: #{storage.status.type}"
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      Client,
      types::beta::organization::external_storage::{
          BetaAwsExternalStorageConfigParam, ExternalStorageCreateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let provider_config = BetaAwsExternalStorageConfigParam::builder()
          .account_id("444455556666")
          .bucket_name("exampleco-claude-retention")
          .region("us-east-1")
          .build();
      let params = ExternalStorageCreateParams::new(provider_config)
          .display_name("Example Co retention")
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9");
      let external_storage = client.beta().organization().external_storage();
      let storage = external_storage.create(params).await?;

      println!("id: {}", storage.id);
      println!("status: {}", storage.status.kind());
      Ok(())
  }
  ```
</CodeGroup>

然后，从 Claude Console <Where bucket="s3" label="Amazon S3">[获取设置文件及其命令](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#get-the-setup-file)</Where> <Where bucket="gcs" label="Google Cloud Storage">[获取 Terraform 文件和命令](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-get-the-setup-file)</Where>，供您的客户运行。

</Where>

<Where bucket="gcs" label="Google Cloud Storage">

向您的客户提供 [Cloud Storage 设置步骤](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs)、Terraform 文件，以及 Console 中的两条 `terraform` 命令（其中包含客户的用户配置文件 ID）。请告诉他们两件事：

* 他们只需使用您提供的文件和命令完成 Google Cloud 步骤。该页面的其余部分由您负责，遇到故障时他们应联系您。
* 他们的文件夹位于 `<organization ID>/<user profile ID>/` 下，而不是其他 EFS 页面所示的 `<organization ID>/`。这适用于他们授予审查人员的访问权限、`safeguards-data/slab/` 以及 `review-responses/`（Anthropic 在此读取他们对 Safety Case 的响应）。

</Where>

<Where method="console" label="Claude Console">

<Where bucket="s3" label="Amazon S3">如需先审查该文件，请阅读 [Amazon S3 设置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#review-only)。</Where>在您的客户确认已运行设置后，<Where bucket="gcs" label="Google Cloud Storage">等待 10 分钟让授权生效，然后</Where>点击**测试设置**。如果您已关闭对话框，请先点击存储桶旁边的**完成设置**。在测试通过之前，您无法为工作区选择该存储桶。

</Where>

<Where method="api" label="Admin API">

<Where bucket="s3" label="Amazon S3">如需先审查该文件，请阅读 [Amazon S3 设置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#review-only)。</Where>在您的客户确认已运行设置后，<Where bucket="gcs" label="Google Cloud Storage">等待 10 分钟让授权生效，然后</Where>像激活您自己的存储桶一样<Where bucket="s3" label="Amazon S3">[激活该存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-activate)</Where> <Where bucket="gcs" label="Google Cloud Storage">[激活客户的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-activate)</Where>。

</Where>

## 2. 可选：发送密钥设置说明

客户的密钥[独立于存储桶的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-managed-keys#if-you-use-your-own-bucket)，并且只保护在[密钥生效](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-how-it-works#when-your-key-takes-effect)之后写入的数据。

复制或下载 `customer-key-setup.md`：

<File filename="customer-key-setup.md" size="sm">
  ````markdown
  # Set up your own encryption key for Claude

  Create a key in your own cloud account, and send its details to the company that
  gave you these instructions. That company registers the key with Anthropic, and
  Anthropic uses it to encrypt certain data at rest. To learn what the key
  protects and what happens if you disable or delete it, see this page:
  https://platform.claude.com/docs/en/manage-claude/cmek

  Use these two IDs, which tie the key to your account with that company:

  - Organization ID: <ORGANIZATION_UUID>
  - User profile ID: <USER_PROFILE_ID>

  Create a new key with the guide for your cloud. Skip the parts headed "In
  Claude" and anything about the Claude Console, because that company handles
  those. Wherever the guide asks for your Anthropic organization ID, use the
  organization ID above, even if your company has its own. If the guide says to
  contact Anthropic, contact that company.

  ## AWS KMS

  1. Follow this guide, with two changes:
     https://platform.claude.com/docs/en/manage-claude/cmek-aws-kms
     - Don't limit the key to specific workspaces.
     - In the key policy, replace the `StringEquals` block with this one:

       ```json
       "StringEquals": {
         "kms:EncryptionContext:anthropic:org_uuid": ["<ORGANIZATION_UUID>"],
         "kms:EncryptionContext:anthropic:user_profile_id": ["<USER_PROFILE_ID>"]
       }
       ```

  2. Send back the key's ARN.

  ## Google Cloud KMS

  1. Follow this guide:
     https://platform.claude.com/docs/en/manage-claude/cmek-google-cloud-kms
     Where the guide adds the organization label, also add the label
     `anthropic-efs-user-profile`, set to the user profile ID in lowercase.
  2. Send back the key's full resource name.

  ## Azure Key Vault

  1. Follow this guide:
     https://platform.claude.com/docs/en/manage-claude/cmek-azure-key-vault
     Where the guide adds the organization tag, also add the tag
     `anthropic-efs-user-profile`, set to the user profile ID with its capitals
     kept.
  2. Send back the vault URI, key name, and tenant ID.
  ````
</File>

在将其发送给您的客户之前，请修改三处：

* 将每个 `<ORGANIZATION_UUID>` 替换为承载您客户流量的组织的 ID，而不是您的[内部组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization)的 ID。它是[组织设置](https://platform.claude.com/settings/organization)页面上的 UUID，不带 `org_` 前缀。
* 将每个 `<USER_PROFILE_ID>` 替换为客户的用户配置文件 ID。
* 添加详细信息的发送地址。

## 3. 可选：检查并添加客户的密钥

<Where method="api" label="Admin API">

<Warning>
  对于客户发回的密钥值，只接受英文字母、数字、`:`、`/`、`.`、`-` 和 `_`。`ant` CLI 会将 `@.env` 之类的值视为文件名，并发送该文件的内容。
</Warning>

</Where>

Anthropic 不会检查密钥的所有者，而密钥的所有者控制着您客户数据的加密。首先，请确认客户发回的值中的 AWS 账户、Google Cloud 项目或 Azure 租户属于该客户。请使用您自己的记录或您已信任的联系人进行确认。

<Where method="console" label="Claude Console">

在[数据保留](https://platform.claude.com/data-controls/retention)页面上按照 **加密密钥** 下的 **添加密钥** 进行操作，并选择 **将此密钥专用于您的某个客户**。如果该复选框未出现，请关闭对话框并[使用 Admin API 添加密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#api-key)。

</Where>

<Where method="api" label="Admin API">

[创建并验证外部密钥](https://platform.claude.com/docs/zh-CN/manage-claude/cmek-admin-api#create-validate-attach)，同时设置 `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`)。在附加步骤之前停止。

</Where>

## 4. 创建已关联的工作区

在创建工作区之前，请阅读[EFS 带来的变化以及禁止受保护的健康信息的规则](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket)。其中一项变化是，该工作区的[访问透明度](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#when-it-turns-on)会永久开启。另外还需注意三点：

* 您无法更改或移除工作区的客户。切勿将该工作区及其用户配置文件复用于其他客户，否则新客户的安全数据将归入第一个客户的存储桶和密钥。
* 该存储桶自首次成功附加起<Where bucket="s3" label="Amazon S3">[即与您的 Anthropic 组织绑定](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#before-you-begin)</Where> <Where bucket="gcs" label="Google Cloud Storage">[即与您的组织绑定](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#gcs-use-your-bucket-in-a-workspace)</Where>。
* 附加密钥是永久性的。即使您归档了工作区并删除了用户配置文件，也无法删除 Anthropic 对该密钥的记录。

如果客户已有已关联的工作区，请按照[已关联到客户的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files#existing-linked-workspace)中的说明操作。否则，请创建一个新工作区，并将任何现有流量迁移到该工作区。

### 创建工作区

<Where method="console" label="Claude Console">

在[工作区](https://platform.claude.com/settings/workspaces)页面上按照 **创建工作区** 进行操作。选择 **将此工作区专用于您的某一位客户**、**Enterprise Frontier Safeguards**、用于[两个存储设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/customer-owned-storage#the-two-storage-settings)的客户存储桶，以及密钥（如有）。

</Where>

<Where method="api" label="Admin API">

使用可以附加存储的凭据<Where bucket="s3" label="Amazon S3">[创建工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&method=api#api-create-workspace-attached)</Where> <Where bucket="gcs" label="Google Cloud Storage">[创建工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs\&method=api#gcs-api-create-workspace-attached)</Where>，并设置以下字段：

| 字段 | 值 |
| ----- | ----- |
| `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) | 客户的用户配置文件 ID，用于[关联工作区](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-profile-attached) |
| `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`)<br />`transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) | 您注册的存储桶，两处均填写 |
| `external_key_id` (java: `externalKeyId`; php: `externalKeyID`; csharp, go: `ExternalKeyID`) | 密钥（如果您注册了密钥） |

如果请求返回 `baa_confirmation_required`，请改为[在 Claude Console 中创建工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#console-workspace)。

</Where>

## 5. 告知您的客户预期情况

请告诉您的客户四件事：

* Anthropic 不会就 Safety Case 通知他们，您也无法代表他们进行响应。他们需要设置[新文件警报](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#alerts)，并通过[响应文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#response-file)进行答复<Where bucket="gcs" label="Google Cloud Storage">，这些文件位于[客户自己的文件夹](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#gcs-folders)中</Where>。
* 新对象<Where bucket="s3" label="Amazon S3">[可能需要一段时间才会出现](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take)</Where> <Where bucket="gcs" label="Google Cloud Storage">[可能需要一些时间才会出现](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#confirm-that-objects-arrive)</Where>在他们的存储桶中。
* 如果他们需要更多时间处理某个 Safety Case，需在其 7 天响应期结束前告知您，详见[寻求帮助](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#get-help)。
* 在 Claude Platform 上，他们的对话记录不包含您的系统提示、工具定义、MCP 服务器定义和输出 schema。

## 验证

在发送真实流量之前，通过已关联的工作区发送带有客户用户配置文件 ID 的测试请求，以<Where bucket="s3" label="Amazon S3">[确认附加已生效](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take)</Where> <Where bucket="gcs" label="Google Cloud Storage">[确认对象已到达](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#confirm-that-objects-arrive)</Where>。您的客户在其存储桶中检查新对象<Where bucket="gcs" label="Google Cloud Storage">，它们位于[客户自己的文件夹](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#gcs-folders)中</Where>。

然后，通过已关联的工作区发送他们的请求，并[在每个请求中附带用户配置文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer)。未关联的工作区也会接受他们的请求，但会对其数据应用该工作区自己的密钥、存储桶和保留设置。

## 参考

<CardGroup cols={2}>
  <Card title="存储桶查找和设置文件" icon="file" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-setup-files">
    查找存储桶、复用已关联的工作区并审查文件。
  </Card>

  <Card title="工作区和平台规则" icon="sitemap" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    凭据、访问透明度和其他平台。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={2}>
  <Card title="使用客户自己的存储桶和密钥" icon="database" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket">
    适用场景，以及您的客户可以看到的内容。
  </Card>

  <Card title="管理客户" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    批准、Safety Case 和故障。
  </Card>
</CardGroup>
