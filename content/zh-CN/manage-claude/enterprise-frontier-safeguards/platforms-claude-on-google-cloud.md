---
title: 在 Claude Models on Google Cloud (Google managed) 上提供 Enterprise Frontier Safeguards
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud
description: 将您的 Google Cloud 项目设置为 Enterprise Frontier Safeguards 平台，为每个终端客户完成接入，并发送他们的请求。
---

本指南面向平台：即通过 Google Cloud 项目向自己的客户（"终端客户"）提供 Claude 的公司。借助 [Enterprise Frontier Safeguards (EFS)](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)，保留的提示和响应会存储在您自己项目中的 Cloud Storage 存储桶里。EFS 目前处于 beta 阶段，Google Cloud 将该阶段称为 Preview。有关背景信息，请参阅[向您的客户提供 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)。

每个终端客户都有自己的[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)，您在代表他们发出的每个请求中都要发送其 ID。这样，某个终端客户出现的问题就可以与其他客户隔离开来。

<Frame>
  ![两个终端客户，各自拥有自己的用户配置文件，他们的请求都经过您的 Google Cloud 项目](https://platform.claude.com/docs/zh-CN/images/efs-for-your-customers-claude-on-google-cloud.svg)

  终端客户 A 和 B 并列。每个客户在您的 Anthropic 组织中都有自己的用户配置文件。两者的请求都经过您的 Google Cloud 项目，该项目已启用 Enterprise Frontier Safeguards (EFS)，并将保留的数据存储在您的存储桶中。
</Frame>

步骤 1 到 3 只需执行一次，步骤 4 需要为每个终端客户执行。

## 前提条件

您需要以下四项：

* **Anthropic 组织：** 在 [Claude Console](https://platform.claude.com) 上以公司身份创建的组织，而不是通过 Google Cloud Marketplace 创建的。
* **Google Cloud 项目：** 一个没有生产流量、仅面向使用 EFS 的终端客户的项目，并且您在其中拥有 Owner 角色。
* **角色：** 该 Anthropic 组织中的组织管理员。
* **工具：** gcloud CLI（已使用 `gcloud auth login` 登录）、[`ant` CLI](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)、`jq`，以及 Terraform 1.9 或更高版本。

如果您使用[网域限制共享或 VPC Service Controls](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#google-cloud-restrictions)，请先与您的 Anthropic 客户团队沟通。

请勿将 EFS 用于包含"protected health information"（受保护的健康信息），即 PHI 的流量，即使您已与您的云提供商签订了"Business Associate Agreement"（业务伙伴协议），即 BAA。如果您的公司已与 Anthropic 签订了 BAA，则您的组织目前无法在此平台上使用 EFS。

## 1. 获取访问权限

先关联您的项目，然后申请 Anthropic 的批准。

### 关联您的 Google Cloud 项目

<Warning>
  您无法自行取消关联项目，因此请在 Verification Portal 上确认您登录的是哪个 Anthropic 组织。
</Warning>

不要使用已经承载生产流量的项目，因为在设置过程中其请求可能会被拒绝。如果您的另一个 Anthropic 组织正在使用该项目，请先询问负责您账户的客户团队。

您的存储桶和加密密钥可以位于调用 Claude 的项目中，也可以位于其他项目中。关联您将使用的每个项目：

1. 在 [Verification Portal](https://portal.anthropic.com) 中，打开 **Linked accounts** 并点击 **Link account**。
2. 选择 **Google Cloud** 并输入您的项目 ID。
3. 运行门户显示的 gcloud 命令，然后点击 **I’ve granted access**。
4. 选择 **Customer use** 并点击 **Verify**。

### 获得批准

请您的 Anthropic 客户团队批准您的组织成为 EFS 平台。告诉他们您组织的名称、是否会使用自己的加密密钥，以及每个将通过 EFS 调用 Claude 的项目的编号：

```bash
gcloud projects describe PROJECT_ID --format='value(projectNumber)'
```

当他们提出要求时，请针对客户用途[接受 EFS 条款](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#sign-the-terms)。

获得批准后，他们会向您发送用于创建存储桶的 Terraform 模块。将其解压，并按照 `module/cms-setup/README.md` 中的说明检查文件：

```bash
mkdir module && tar -xf download.tar -C module
```

## 2. 设置存储

您在 Google Cloud 中创建存储桶和可选的密钥，然后告知 Anthropic 使用它们。

### 选择您的区域

区域是一组端点。您使用的每个区域都需要在所示位置拥有自己的存储桶：

| 区域 | 涵盖的端点 | 存储桶位置 |
| ----- | ----- | ----- |
| `us` | 美国多区域 | `us-west3` |
| `eu` | 欧盟多区域 | `europe-west4` |
| `global` | 全局 | `us-east4` |

如需使用区域端点，请先询问负责您账户的客户团队。EFS 不涵盖批量预测，并且[其他 EFS 限制](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform)同样适用。Google 列出了 [EFS 涵盖的模型](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards)。

### 创建您的存储桶

<Note>
  存储桶名称必须全局唯一，并且之后无法更改其名称或位置。
</Note>

在每个将存放存储桶或密钥的项目中启用以下服务：

```bash
gcloud services enable \
  storage.googleapis.com cloudkms.googleapis.com iam.googleapis.com \
  --project=BUCKET_PROJECT_ID
```

将以下内容保存为 `main.tf`，放在 `module` 文件夹旁边，并为[您选择的每个区域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#choose-regions)配置一个存储桶。您的组织 ID 位于 Console 的[组织设置](https://platform.claude.com/settings/organization)中。

<File filename="main.tf">
  ```hcl
  module "anthropic_cms" {
    source           = "./module/cms-setup"
    project_id       = "BUCKET_PROJECT_ID"
    anthropic_org_id = "YOUR_ANTHROPIC_ORGANIZATION_ID"
    contents         = "records_transcripts_cases"

    buckets = {
      us = {
        name           = "YOUR_BUCKET_US"
        location       = "us-west3"
        endpoint_group = "us"
      }
    }
  }

  output "anthropic_enrollment" { value = module.anthropic_cms.enrollment }
  ```
</File>

保留 `contents` 这一行，以便您能够[审查可能的滥用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#review-safety-cases)。这样，您的存储桶将保存记录（提示和响应的加密副本）、Safety Case，以及被标记的提示和响应的可读文本副本。

创建存储桶：

```bash
gcloud auth application-default login
terraform init
terraform plan -out=efs.plan
terraform apply efs.plan
```

### 设置存储桶通知

在每个存储桶上设置 [Pub/Sub 通知](https://cloud.google.com/storage/docs/pubsub-notifications)，以免错过[需要审查的 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#review-safety-cases) 或 [Safety Notice](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#notice)：

```bash
gcloud services enable pubsub.googleapis.com --project=BUCKET_PROJECT_ID

gcloud storage buckets notifications create gs://YOUR_BUCKET \
  --topic=efs-cases --event-types=OBJECT_FINALIZE \
  --object-prefix=review-cases/ --project=BUCKET_PROJECT_ID

gcloud storage buckets notifications create gs://YOUR_BUCKET \
  --topic=efs-cases --event-types=OBJECT_FINALIZE \
  --object-prefix=review-notices/ --project=BUCKET_PROJECT_ID
```

现在，每个新建或更新的文件都会向 `efs-cases` 主题发送一条消息。如需接收提醒，请为您的工单或值班工具[创建订阅](https://cloud.google.com/pubsub/docs/create-subscription)。

### 以管理员身份登录

此步骤的其余部分会调用 Admin API。Console Admin API 密钥无法保存存储桶或密钥，因此请使用[管理员访问权限](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#admin-access)登录：

```bash
unset ANTHROPIC_API_KEY
ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```

该令牌的有效期很短。如果调用返回 401 错误，请再次运行 `export` 命令。

### 可选：创建您自己的加密密钥

使用您自己的密钥，您可以通过禁用密钥来切断对加密记录的访问，这也会[停止终端客户的请求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#keep-access-working)。该密钥不保护可读文本副本和 Safety Case，它们使用存储桶自身的加密。

一个密钥可以服务多个区域。在符合您数据驻留规则的 `LOCATION` 中创建密钥环和密钥：

```bash
gcloud kms keyrings create KEY_RING \
  --project=KEY_PROJECT_ID --location=LOCATION

gcloud kms keys create KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --purpose=encryption --protection-level=hsm
```

授予 EFS 密钥服务对该密钥的访问权限。针对使用该密钥的每个区域运行以下命令，并在地址中使用 `ar-us`、`ar-eu` 或 `ar-global`：

```bash
gcloud kms keys add-iam-policy-binding KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --member=serviceAccount:cmek-service@pinnacle-antfort-ar-us.iam.gserviceaccount.com \
  --role=roles/cloudkms.cryptoKeyEncrypterDecrypter

gcloud kms keys add-iam-policy-binding KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --member=serviceAccount:cmek-service@pinnacle-antfort-ar-us.iam.gserviceaccount.com \
  --role=roles/cloudkms.viewer
```

然后，注册该密钥并保存响应中以 `ekey_` 开头的 ID：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/organizations/external_keys \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "display_name": "efs-google-cloud-us",
      "provider_config": {
        "type": "gcp",
        "key_name": "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY"
      }
    }'
  ```

  ```bash CLI
  ant organization:external-keys create <<'YAML'
  display_name: efs-google-cloud-us
  provider_config:
    type: gcp
    key_name: projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  external_key = client.organization.external_keys.create(
      display_name="efs-google-cloud-us",
      provider_config={
          "type": "gcp",
          "key_name": "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY",
      },
  )

  print(external_key.id)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const externalKey = await client.organization.externalKeys.create({
    display_name: "efs-google-cloud-us",
    provider_config: {
      type: "gcp",
      key_name: "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY"
    }
  });

  console.log(externalKey.id);
  ```

  ```csharp C#
  using Anthropic.Models.Organization.ExternalKeys;

  AnthropicClient client = new();

  var externalKey = await client.Organization.ExternalKeys.Create(new()
  {
      DisplayName = "efs-google-cloud-us",
      ProviderConfig = new GcpExternalKeyConfig
      {
          KeyName = "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY",
      },
  });

  Console.WriteLine(externalKey.ID);
  ```

  ```go Go
  client := anthropic.NewClient()

  externalKey, err := client.Organization.ExternalKeys.New(
  	context.Background(),
  	anthropic.OrganizationExternalKeyNewParams{
  		DisplayName: anthropic.String("efs-google-cloud-us"),
  		ProviderConfig: anthropic.OrganizationExternalKeyNewParamsProviderConfigUnion{
  			OfGCP: &anthropic.GCPExternalKeyConfigParam{
  				KeyName: "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY",
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(externalKey.ID)
  ```

  ```java Java
  import com.anthropic.models.organization.externalkeys.ExternalKeyCreateParams;
  import com.anthropic.models.organization.externalkeys.GcpExternalKeyConfig;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ExternalKeyCreateParams.builder()
          .displayName("efs-google-cloud-us")
          .providerConfig(GcpExternalKeyConfig.builder()
              .keyName("projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY")
              .build())
          .build();
      var externalKey = client.organization().externalKeys().create(params);

      IO.println(externalKey.id());
  }
  ```

  ```php PHP
  use Anthropic\Organization\ExternalKeys\GCPExternalKeyConfig;

  $client = new Client();

  $externalKey = $client->organization->externalKeys->create(
      displayName: 'efs-google-cloud-us',
      providerConfig: GCPExternalKeyConfig::with(
          keyName: 'projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY',
      ),
  );

  echo $externalKey->id, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  external_key = client.organization.external_keys.create(
    display_name: "efs-google-cloud-us",
    provider_config: {
      type: :gcp,
      key_name: "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY"
    }
  )

  puts external_key.id
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      Client,
      types::organization::external_keys::{ExternalKeyCreateParams, GcpExternalKeyConfig},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let key_name = "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY";
      let params = ExternalKeyCreateParams::new(GcpExternalKeyConfig::new(key_name))
          .display_name("efs-google-cloud-us");
      let external_key = client.organization().external_keys().create(params).await?;

      println!("{}", external_key.id);
      Ok(())
  }
  ```
</CodeGroup>

### 保存您的存储桶和密钥

通过[数据控制 API](https://platform.claude.com/docs/zh-CN/api/beta/organization/providers/google/projects/data_controls) 告知 Anthropic 要使用哪些存储桶和密钥。该调用需要三项信息：

* **项目：** 调用 Claude 的项目的编号。
* **存储桶：** 每个区域的存储桶名称和项目编号，来自 Terraform 的输出。
* **密钥：** 每个区域对应的密钥 ID。如果您没有创建密钥，请省略客户管理的加密密钥（CMEK）设置。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/providers/google/projects/123456789012/data_controls" \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: google-managed-data-controls-2026-09-01" \
    -H "content-type: application/json" \
    -d '{
      "cmek": {
        "type": "enabled",
        "external_key_ids": {"us": "ekey_011CZkZFr7KpXc4nMgSvQh3w"}
      },
      "storage": {
        "type": "enabled",
        "buckets": {
          "us": {
            "project_number": "BUCKET_PROJECT_NUMBER",
            "bucket_name": "YOUR_BUCKET_US"
          }
        }
      }
    }'
  ```

  ```bash CLI
  ant beta:organization:providers:google:projects:data-controls update \
    --project-number 123456789012 <<YAML
  cmek:
    type: enabled
    external_key_ids:
      us: ekey_011CZkZFr7KpXc4nMgSvQh3w
  storage:
    type: enabled
    buckets:
      us:
        project_number: "BUCKET_PROJECT_NUMBER"
        bucket_name: YOUR_BUCKET_US
  YAML
  ```

  ```python Python
  project_number = "123456789012"

  client = anthropic.Anthropic()

  controls = client.beta.organization.providers.google.projects.data_controls.update(
      project_number,
      cmek={
          "type": "enabled",
          "external_key_ids": {"us": "ekey_011CZkZFr7KpXc4nMgSvQh3w"},
      },
      storage={
          "type": "enabled",
          "buckets": {
              "us": {
                  "project_number": "BUCKET_PROJECT_NUMBER",
                  "bucket_name": "YOUR_BUCKET_US",
              },
          },
      },
  )

  print(controls)
  ```

  ```typescript TypeScript
  const projectNumber = "123456789012";

  const client = new Anthropic();

  const controls = await client.beta.organization.providers.google.projects.dataControls.update(
    projectNumber,
    {
      cmek: { type: "enabled", external_key_ids: { us: "ekey_011CZkZFr7KpXc4nMgSvQh3w" } },
      storage: {
        type: "enabled",
        buckets: {
          us: { project_number: "BUCKET_PROJECT_NUMBER", bucket_name: "YOUR_BUCKET_US" }
        }
      }
    }
  );

  console.log(JSON.stringify(controls, null, 2));
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Organization.Providers.Google.Projects.DataControls;

  var projectNumber = "123456789012";

  AnthropicClient client = new();

  var controls = await client.Beta.Organization.Providers.Google.Projects.DataControls.Update(
      projectNumber,
      new()
      {
          Cmek = new BetaGoogleManagedProjectCmekEnabledParams
          {
              ExternalKeyIds = new Dictionary<string, string?> { ["us"] = "ekey_011CZkZFr7KpXc4nMgSvQh3w" },
          },
          Storage = new BetaGoogleManagedProjectStorageEnabledParams
          {
              Buckets = new Dictionary<string, BetaGoogleManagedProjectBucketReference?>
              {
                  ["us"] = new()
                  {
                      ProjectNumber = "BUCKET_PROJECT_NUMBER",
                      BucketName = "YOUR_BUCKET_US",
                  },
              },
          },
      }
  );

  Console.WriteLine(controls);
  ```

  ```go Go
  projectNumber := "123456789012"

  client := anthropic.NewClient()

  controls, err := client.Beta.Organization.Providers.Google.Projects.DataControls.Update(
  	context.Background(),
  	projectNumber,
  	anthropic.BetaOrganizationProviderGoogleProjectDataControlUpdateParams{
  		CMEK: anthropic.BetaGoogleManagedProjectCMEKControlParamsUnion{
  			OfEnabled: &anthropic.BetaGoogleManagedProjectCMEKEnabledParams{
  				ExternalKeyIDs: map[string]string{"us": "ekey_011CZkZFr7KpXc4nMgSvQh3w"},
  			},
  		},
  		Storage: anthropic.BetaGoogleManagedProjectStorageControlParamsUnion{
  			OfEnabled: &anthropic.BetaGoogleManagedProjectStorageEnabledParams{
  				Buckets: map[string]anthropic.BetaGoogleManagedProjectBucketReferenceParam{
  					"us": {ProjectNumber: "BUCKET_PROJECT_NUMBER", BucketName: "YOUR_BUCKET_US"},
  				},
  			},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(controls.RawJSON())
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.organization.providers.google.projects.datacontrols.BetaGoogleManagedProjectCmekEnabledParams;
  import com.anthropic.models.beta.organization.providers.google.projects.datacontrols.BetaGoogleManagedProjectStorageEnabledParams;
  import com.anthropic.models.beta.organization.providers.google.projects.datacontrols.DataControlUpdateParams;

  void main() {
      var projectNumber = "123456789012";

      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var keys = BetaGoogleManagedProjectCmekEnabledParams.ExternalKeyIds.builder()
          .putAdditionalProperty("us", JsonValue.from("ekey_011CZkZFr7KpXc4nMgSvQh3w"))
          .build();
      var buckets = BetaGoogleManagedProjectStorageEnabledParams.Buckets.builder()
          .putAdditionalProperty("us", JsonValue.from(Map.of(
              "project_number", "BUCKET_PROJECT_NUMBER",
              "bucket_name", "YOUR_BUCKET_US")))
          .build();
      var params = DataControlUpdateParams.builder()
          .cmek(BetaGoogleManagedProjectCmekEnabledParams.builder()
              .externalKeyIds(keys)
              .build())
          .storage(BetaGoogleManagedProjectStorageEnabledParams.builder()
              .buckets(buckets)
              .build())
          .build();
      var controls = client.beta().organization().providers().google().projects()
          .dataControls().update(projectNumber, params);

      IO.println(controls);
  }
  ```

  ```php PHP
  use Anthropic\Beta\Organization\Providers\Google\Projects\DataControls\BetaGoogleManagedProjectBucketReference;
  use Anthropic\Beta\Organization\Providers\Google\Projects\DataControls\BetaGoogleManagedProjectCMEKEnabledParams;
  use Anthropic\Beta\Organization\Providers\Google\Projects\DataControls\BetaGoogleManagedProjectStorageEnabledParams;

  $projectNumber = '123456789012';

  $client = new Client();

  $controls = $client->beta->organization->providers->google->projects->dataControls->update(
      $projectNumber,
      cmek: BetaGoogleManagedProjectCMEKEnabledParams::with(
          externalKeyIDs: ['us' => 'ekey_011CZkZFr7KpXc4nMgSvQh3w'],
      ),
      storage: BetaGoogleManagedProjectStorageEnabledParams::with(
          buckets: [
              'us' => BetaGoogleManagedProjectBucketReference::with(
                  projectNumber: 'BUCKET_PROJECT_NUMBER',
                  bucketName: 'YOUR_BUCKET_US',
              ),
          ],
      ),
  );

  echo json_encode($controls, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  project_number = "123456789012"

  client = Anthropic::Client.new

  controls = client.beta.organization.providers.google.projects.data_controls.update(
    project_number,
    cmek: { type: :enabled, external_key_ids: { us: "ekey_011CZkZFr7KpXc4nMgSvQh3w" } },
    storage: {
      type: :enabled,
      buckets: {
        us: { project_number: "BUCKET_PROJECT_NUMBER", bucket_name: "YOUR_BUCKET_US" }
      }
    }
  )

  puts controls
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      Client,
      types::beta::organization::providers::google::projects::data_controls::{
          BetaGoogleManagedProjectBucketReference, BetaGoogleManagedProjectCmekEnabledParams,
          BetaGoogleManagedProjectStorageEnabledParams, DataControlUpdateParams,
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let project_number = "123456789012";

      let client = Client::from_env()?;

      let cmek = BetaGoogleManagedProjectCmekEnabledParams::new()
          .external_key_ids([("us", "ekey_011CZkZFr7KpXc4nMgSvQh3w")]);
      let bucket = BetaGoogleManagedProjectBucketReference::builder()
          .project_number("BUCKET_PROJECT_NUMBER")
          .bucket_name("YOUR_BUCKET_US")
          .build();
      let storage = BetaGoogleManagedProjectStorageEnabledParams::new().buckets([("us", bucket)]);
      let params = DataControlUpdateParams::new(project_number)
          .cmek(cmek)
          .storage(storage);

      let projects = client.beta().organization().providers().google().projects();
      let controls = projects.data_controls().update(params).await?;

      println!("{controls:#?}");
      Ok(())
  }
  ```
</CodeGroup>

随后，Anthropic 会检查每个存储桶和密钥，这通常需要大约半小时。反复获取设置，直到每项的状态都为 `active`。如果检查失败，请修复响应中指出的问题，然后再次保存设置。

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/organizations/providers/google/projects/123456789012/data_controls" \
    -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: google-managed-data-controls-2026-09-01"
  ```

  ```bash CLI
  ant beta:organization:providers:google:projects:data-controls retrieve \
    --project-number 123456789012
  ```

  ```python Python
  project_number = "123456789012"

  client = anthropic.Anthropic()

  controls = client.beta.organization.providers.google.projects.data_controls.retrieve(
      project_number
  )

  print(controls)
  ```

  ```typescript TypeScript
  const projectNumber = "123456789012";

  const client = new Anthropic();

  const controls =
    await client.beta.organization.providers.google.projects.dataControls.retrieve(
      projectNumber
    );

  console.log(JSON.stringify(controls, null, 2));
  ```

  ```csharp C#
  var projectNumber = "123456789012";

  AnthropicClient client = new();

  var controls = await client.Beta.Organization.Providers.Google.Projects.DataControls.Retrieve(
      projectNumber
  );

  Console.WriteLine(controls);
  ```

  ```go Go
  projectNumber := "123456789012"

  client := anthropic.NewClient()

  controls, err := client.Beta.Organization.Providers.Google.Projects.DataControls.Get(
  	context.Background(),
  	projectNumber,
  	anthropic.BetaOrganizationProviderGoogleProjectDataControlGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(controls.RawJSON())
  ```

  ```java Java
  void main() {
      var projectNumber = "123456789012";

      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var controls = client.beta().organization().providers().google().projects()
          .dataControls().retrieve(projectNumber);

      IO.println(controls);
  }
  ```

  ```php PHP
  $projectNumber = '123456789012';

  $client = new Client();

  $controls = $client->beta->organization->providers->google->projects->dataControls->retrieve(
      $projectNumber,
  );

  echo json_encode($controls, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  project_number = "123456789012"

  client = Anthropic::Client.new

  controls = client.beta.organization.providers.google.projects.data_controls.retrieve(
    project_number
  )

  puts controls
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  let project_number = "123456789012";

  let client = Client::from_env()?;

  let projects = client.beta().organization().providers().google().projects();
  let controls = projects.data_controls().retrieve(project_number).await?;

  println!("{controls:#?}");
  ```
</CodeGroup>

## 3. 开启 EFS

存储激活后，检查两项 Google 设置并注册项目。

### 关闭 Google 的数据保留和共享设置

<Warning>
  在您关联的每个项目中，必须针对 Claude 模型关闭 Google 的数据保留和数据共享设置。否则，Anthropic 可能会在您的存储桶之外保留该项目的请求。
</Warning>

如果您的项目是新建的，请跳过本节，因为这两项设置默认都是关闭的。

如果您使用 [Cyber Verification Program](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#agent-platform)，请在更改任一设置之前询问负责您账户的客户团队。

以下命令会针对一个模型关闭这两项设置。对于任一设置处于开启状态的每个项目、模型和端点，使用该端点的 `HOST` 和 `LOCATION`（例如 `aiplatform.us.rep.googleapis.com` 和 `us`）运行此命令：

```bash
curl "https://HOST/v1beta1/projects/PROJECT_ID/locations/LOCATION/publishers/anthropic/models/MODEL:setPublisherModelConfig" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "content-type: application/json" \
  -d '{
    "publisherModelConfig": {
      "claudeFeatureConfig": {"advancedAiEnabled": false},
      "dataSharingEnabledProvider": "MODEL_PROVIDER_UNSPECIFIED"
    },
    "updateMask": "claudeFeatureConfig.advancedAiEnabled,dataSharingEnabledProvider"
  }'
```

### 注册您的项目

对于调用 Claude 的项目，先在 Anthropic 处开启 EFS，然后在 Google 处开启：

1. 在 Verification Portal 中，打开 **Programs** 下的 **Enterprise Frontier Safeguards**。在 **Google Cloud projects** 下，开启您的项目。如果项目未列出，请询问负责您账户的客户团队。
2. 请您的 Anthropic 客户团队让 Google 将您的项目注册到 EFS。
3. 该团队确认后，启用 `aiplatform.googleapis.com` 服务，并在 Model Garden 中启用您将使用的模型。
4. 等待 15 分钟后再发送请求。

## 4. 为终端客户完成接入

以下步骤适用于使用您的产品和您的存储桶的新终端客户。对于其他情况，请先阅读[特殊情况](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#special-cases)。

在为第一个终端客户操作之前，取消设置 `ANTHROPIC_AUTH_TOKEN` 并[退出管理员配置文件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#admin-access)。然后，[使用 CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)到您的默认工作区，或使用其他[用于接入调用的凭据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials)。

### 检查其资格

[下载 Anthropic 的资格列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)，并[将终端客户与该列表进行匹配](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#match-your-end-customers)。保留该列表以 `elst_` 开头的 ID。如果客户不在列表中，请询问负责您账户的客户团队。

大多数链接页面是针对 Claude Platform 编写的，在那里由工作区将 EFS 流量与其他流量分开。而在这里，由您的 Google Cloud 项目将它们分开。

### 创建其用户配置文件

以下调用会创建配置文件并将其标记为符合条件，如[创建并标记用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#mark-eligible)中所述。传入列表的 ID 和您的[默认工作区的 ID](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#how-workspaces-work)。

<CodeGroup>
  <CodeGroupItem>
    此示例通过 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)获取访问令牌。工作负载则改为发送其[联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)。

    ```bash cURL
    curl https://api.anthropic.com/v1/user_profiles \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
      -H "anthropic-workspace-id: wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ" \
      -H "content-type: application/json" \
      -d '{
        "name": "Example Co",
        "policy_attestations": {
          "efs_edc_20261119": {"type": "list", "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2"}
        }
      }'
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:user-profiles create \
    --name "Example Co" \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119:
      type: list
      eligibility_list_id: elst_011CZkZEw1jJdr7oATSiWoB2
  YAML
  ```

  ```python Python
  workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"

  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.create(
      name="Example Co",
      policy_attestations={
          "efs_edc_20261119": {
              "type": "list",
              "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
          },
      },
      workspace_id=workspace_id,
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.id)
  ```

  ```typescript TypeScript
  const workspaceId = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

  const client = new Anthropic();

  const profile = await client.beta.userProfiles.create({
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: { type: "list", eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2" }
    },
    workspace_id: workspaceId,
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.id);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.UserProfiles;

  var workspaceId = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Create(new()
  {
      Name = "Example Co",
      PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
      {
          ["efs_edc_20261119"] = new BetaUserProfilePolicyAttestationListMatch("elst_011CZkZEw1jJdr7oATSiWoB2"),
      },
      WorkspaceID = workspaceId,
      Betas = ["platform-efs-attestation-2026-11-05"],
  });

  Console.WriteLine(profile.ID);
  ```

  ```go Go
  workspaceID := "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"

  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.New(
  	context.Background(),
  	anthropic.BetaUserProfileNewParams{
  		Name: anthropic.String("Example Co"),
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": anthropic.BetaUserProfilePolicyAttestationParamsOfList("elst_011CZkZEw1jJdr7oATSiWoB2"),
  		},
  		WorkspaceID: anthropic.String(workspaceID),
  		Betas:       []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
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
      var workspaceId = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileCreateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonValue.from(Map.of(
              "type", "list",
              "eligibility_list_id", "elst_011CZkZEw1jJdr7oATSiWoB2")))
          .build();
      var params = UserProfileCreateParams.builder()
          .name("Example Co")
          .policyAttestations(attestations)
          .workspaceId(workspaceId)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().create(params);

      IO.println(profile.id());
  }
  ```

  ```php PHP
  use Anthropic\Beta\UserProfiles\BetaUserProfilePolicyAttestationListMatch;

  $workspaceId = 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ';

  $client = new Client();

  $profile = $client->beta->userProfiles->create(
      name: 'Example Co',
      policyAttestations: [
          'efs_edc_20261119' => BetaUserProfilePolicyAttestationListMatch::with(
              eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
          ),
      ],
      workspaceID: $workspaceId,
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo $profile->id, PHP_EOL;
  ```

  ```ruby Ruby
  workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"

  client = Anthropic::Client.new

  profile = client.beta.user_profiles.create(
    name: "Example Co",
    policy_attestations: {
      efs_edc_20261119: { type: :list, eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2" }
    },
    workspace_id: workspace_id,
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
      let workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ";

      let client = Client::from_env()?;

      let attestation = BetaUserProfilePolicyAttestationParams::list("elst_011CZkZEw1jJdr7oATSiWoB2");
      let params = UserProfileCreateParams::new()
          .name("Example Co")
          .policy_attestations([("efs_edc_20261119", attestation)])
          .workspace_id(workspace_id)
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().create(params).await?;

      println!("{}", profile.id);
      Ok(())
  }
  ```
</CodeGroup>

### 检查其状态

将配置文件以 `uprof_` 开头的 ID 存储为 `PROFILE_ID`。在发送请求之前，获取该配置文件并检查 `programs.efs.status` (csharp, go: `Programs.Efs.Status`) 是否为 `active`：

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

如果状态为 `pending`，请稍后再检查。如果状态为 `rejected`，则该终端客户无法使用 EFS。有关每种状态的说明，请参阅[等待 Anthropic 的批准](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)。

### 发送其请求

在 `anthropic-user-profile-id` 标头中发送配置文件的 ID，SDK 会根据参数设置该标头。如果您转发终端客户的标头，请覆盖此标头。

如果您使用 SDK，请先[安装其 Google Cloud 支持](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed#install-an-sdk-for-accessing-vertex-ai)。使用您的项目 ID，以及您已为其保存存储桶设置的区域中的端点，例如 `us`。将第一个请求作为测试，并在发送真实流量之前[检查它是否到达您的存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#verify)。

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl "https://aiplatform.us.rep.googleapis.com/v1/projects/my-project/locations/us/publishers/anthropic/models/claude-fable-5-2:rawPredict" \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "anthropic-user-profile-id: uprof_011CZkZCu8hGbp5mYRQgUmz9" \
    -H "content-type: application/json" \
    -d '{
      "anthropic_version": "2026-10-21",
      "max_tokens": 256,
      "messages": [{"role": "user", "content": "Hello"}]
    }'
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI 不支持 Claude Models on Google Cloud (Google managed)。
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicVertex

  project_id = "my-project"
  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  client = AnthropicVertex(project_id=project_id, region="us")

  message = client.messages.create(
      model="claude-fable-5-2",
      max_tokens=256,
      messages=[{"role": "user", "content": "Hello"}],
      user_profile_id=profile_id,
  )

  print(message)
  ```

  ```typescript TypeScript
  import { AnthropicVertex } from "@anthropic-ai/vertex-sdk";

  const projectId = "my-project";
  const profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

  const client = new AnthropicVertex({ projectId, region: "us" });

  const message = await client.messages.create({
    model: "claude-fable-5-2",
    max_tokens: 256,
    messages: [{ role: "user", content: "Hello" }],
    user_profile_id: profileId
  });

  console.log(message);
  ```

  ```csharp C#
  using Anthropic.Models.Messages;
  using Anthropic.Vertex;

  var projectId = "my-project";
  var profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

  AnthropicVertexClient client = new(new AnthropicVertexCredentials("us", projectId));

  var message = await client.Messages.Create(new()
  {
      Model = Model.ClaudeFable5_2,
      MaxTokens = 256,
      Messages = [new UserMessageParam { Content = "Hello" }],
      UserProfileID = profileId,
  });

  Console.WriteLine(message);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/vertex"
  )

  func main() {
  	projectID := "my-project"
  	profileID := "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  	client := anthropic.NewClient(
  		vertex.WithGoogleAuth(context.Background(), "us", projectID),
  	)

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeFable5_2,
  		MaxTokens: 256,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello")),
  		},
  		UserProfileID: anthropic.String(profileID),
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(message.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.models.messages.MessageCreateParams;
  import com.anthropic.models.messages.Model;
  import com.anthropic.vertex.backends.VertexBackend;
  import com.google.auth.oauth2.GoogleCredentials;

  void main() throws IOException {
      var projectId = "my-project";
      var profileId = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(VertexBackend.builder()
              .googleCredentials(GoogleCredentials.getApplicationDefault()
                  .createScoped("https://www.googleapis.com/auth/cloud-platform"))
              .region("us")
              .project(projectId)
              .build())
          .build();

      var params = MessageCreateParams.builder()
          .model(Model.CLAUDE_FABLE_5_2)
          .maxTokens(256)
          .addUserMessage("Hello")
          .userProfileId(profileId)
          .build();
      var message = client.messages().create(params);

      IO.println(message);
  }
  ```

  ```php PHP
  use Anthropic\Messages\Model;
  use Anthropic\Vertex\Client;

  $projectId = 'my-project';
  $profileId = 'uprof_011CZkZCu8hGbp5mYRQgUmz9';

  $client = Client::fromEnvironment(region: 'us', projectId: $projectId);

  $message = $client->messages->create(
      model: Model::CLAUDE_FABLE_5_2,
      maxTokens: 256,
      messages: [['role' => 'user', 'content' => 'Hello']],
      userProfileID: $profileId,
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  project_id = "my-project"
  profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

  client = Anthropic::VertexClient.new(region: "us", project_id: project_id)

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_FABLE_5_2,
    max_tokens: 256,
    messages: [{ role: :user, content: "Hello" }],
    user_profile_id: profile_id
  )

  puts message
  ```

  ```rust Rust
  // cargo add anthropic --features vertex
  use anthropic::{
      platforms::vertex,
      types::messages::{MessageCreateParams, MessageParam, Model},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let project_id = "my-project";
      let profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9";

      let client = vertex::ClientBuilder::from_env()
          .region("us")
          .project(project_id)
          .build()?;

      let messages = [MessageParam::user("Hello")];
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeFable5_2)
          .max_tokens(256)
          .messages(messages)
          .user_profile_id(profile_id)
          .build();
      let message = client.messages().create(params).await?;

      println!("{message:#?}");
      Ok(())
  }
  ```
</CodeGroup>

## 验证

在您发送测试请求后的几分钟内，您的存储桶中应该会出现一个新文件：

```bash
gcloud storage ls --long --recursive gs://YOUR_BUCKET_US/slab/
```

### 如果请求失败

检查错误：

* **`storage_bucket_required`：** 检查该区域的存储桶是否处于活动状态，以及您是否已[为项目开启 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#turn-on-efs)。
* **`storage_not_approved`：** 检查请求是否指定了处于活动状态的配置文件。新配置文件可能需要一分钟或更长时间才能同步到 Google Cloud。

## 审查 Safety Case

当自动审查发现可能的滥用时，[Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases) 会出现在 `gs://YOUR_BUCKET/review-cases/` 中。请在 7 个日历日内作出响应，否则 [Anthropic 可能会采取行动](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#enforcement)。作出响应的方法：

1. [调查 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#investigate)。
2. 在同一存储桶中的 `gs://YOUR_BUCKET/review-responses/CASE_ID.json` 处保存一个[响应文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#response-file)，其中 `CASE_ID` 是该 Safety Case 的 `id`。

Claude Models on Google Cloud (Google managed) 与链接页面有三点不同：

* 路径为此处所示的路径，不含组织 ID。
* Safety Case 的 ID 是一个 UUID，不以 `rvc_` 开头。
* Safety Cases API 不可用。

## 保持访问正常

项目中的所有终端客户在每个区域共享该项目的存储桶和密钥。如果其中任何一个不可用，会影响使用它的每个终端客户，但不会影响其他人。

* **存储桶不可用：** 恢复访问并立即告知负责您账户的客户团队。在最长 24 小时的宽限期之后，这些终端客户对 [EFS 涵盖的模型](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards)的请求将被拒绝。72 小时内无法写入的记录将会丢失。
* **密钥不可用：** 在大约一小时内，这些终端客户对任何 Claude 模型的请求都可能开始被拒绝，直到密钥恢复正常。

### 替换存储桶或密钥

<Warning>
  替换密钥或存储桶后，请[保持旧密钥或存储桶可用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform#keep-an-old-key-or-bucket-working)，直到其过期。Anthropic 仍需要它来处理已存储的数据。
</Warning>

替换存储桶的方法：

1. 响应其未结的 Safety Case，并等待它们关闭。
2. 在 `main.tf` 中以新名称添加第二个模块块和输出，然后[再次运行 Terraform 命令](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#create-buckets)。
3. [设置新存储桶的通知](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#set-up-notifications)。
4. [以管理员身份登录](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#sign-in)并[保存新存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#save-buckets-and-keys)。

要替换密钥，请[创建另一个密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#create-key)，并以相同方式保存。

## 特殊情况

在以下情况下，接入流程会有所不同：

| 情况 | 操作方法 |
| ----- | ----- |
| 终端客户已有用户配置文件 | [将其标记为符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)，而不是新建一个。 |
| 他们[从您这里购买 API 访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile) | 创建其配置文件时将 `access_type` (java, php: `accessType`; csharp, go: `AccessType`) 设置为 `passthrough`。 |
| 他们向自己的客户提供 Claude | 遵循[客户资格规则](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules)。 |
| 他们需要自己的存储桶 | 遵循[如果终端客户持有密钥和存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#end-customer-keys-and-buckets)。 |
| 使用您产品的人无法向模型发出提示 | 遵循[适用于此类产品的规则](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model)。 |

### 如果您使用网域限制共享或 VPC Service Controls

网域限制共享和 VPC Service Controls 可能会阻止设置。如果您使用其中任何一项，请先与您的 Anthropic 客户团队沟通。您的 Google Cloud 客户团队也可以提供帮助。

VPC Service Controls 边界必须允许 EFS 服务账号。这些账号列在 [Terraform 模块](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#get-approved)的 `cms-setup/accounts.tf` 中，以及用于[关联项目](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#link-projects)和[授予密钥访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud#create-key)的命令中。

### 如果请求不应使用 EFS

对于 [EFS 涵盖的模型](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards)，您的 EFS 项目会拒绝没有活动配置文件的请求。请为您自己的流量以及不使用 EFS 的终端客户使用其他项目。

### 如果终端客户持有密钥和存储桶

请先向负责您账户的客户团队索取完整步骤。您需要通过数据控制 API（目前处于 beta 阶段）在终端客户的用户配置文件上设置密钥和存储桶。他们的 Safety Case 会发送到他们的存储桶。

当终端客户持有自己的密钥和存储桶时，适用以下规则：

* **设置密钥或存储桶之前：** 终端客户需证明其拥有存放该密钥或存储桶的 Google Cloud 项目，并且 Anthropic 批准该终端客户。在此之前，设置操作会返回 400 错误。
* **发送请求的项目：** 不要使用您已为其保存自己的存储桶设置的项目。请让负责您账户的客户团队设置用于发送该终端客户 Messages API 请求的项目。这些项目不得设置任何 EFS 存储桶，且其他组织不能将其用于 EFS。否则，请求可能会失败，或者终端客户的数据可能永远无法到达其存储桶。
* **存放存储桶的项目：** 一个项目只能为一个组织存放 EFS 存储桶，而您在配置文件上设置的存储桶算作您的。如果在过去 33 天内另一个组织曾在该项目中拥有 EFS 存储桶，请让终端客户使用单独的项目。该组织可能是终端客户自己的组织，也可能是另一个平台的组织。

<Warning>
  通过此 API 替换、移除或关闭密钥或存储桶后，其持有者必须在 Google Cloud 中保持其可用。Anthropic 仍需要它来处理已存储的数据。[保持旧密钥或存储桶可用](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform#keep-an-old-key-or-bucket-working)说明了需要保持多长时间。
</Warning>

要更新设置，请使用在您的 Anthropic 组织中拥有管理员角色的用户或服务账户的凭据。[API 参考](https://platform.claude.com/docs/zh-CN/api/beta/user_profiles/providers/google/data_controls)中列出了相关调用。如果调用返回 404 错误，请询问负责您账户的客户团队。

## 关于为您的客户提供 EFS 的更多信息

<CardGroup cols={2}>
  <Card title="向您的客户提供 EFS" icon="shield" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms">
    面向您客户的 EFS 的工作原理。
  </Card>

  <Card title="跟踪批准状态" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#respond-to-status-changes">
    了解终端客户的批准状态何时发生变化。
  </Card>

  <Card title="使用最新的资格列表" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#check-for-new-versions">
    新版本对您的终端客户意味着什么。
  </Card>

  <Card title="为客户终止 EFS" icon="lock" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard#remove-a-mark">
    迁移其流量并移除资格标记。
  </Card>
</CardGroup>
