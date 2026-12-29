---
title: Amazon Bedrock 上的 Claude（bedrock-runtime）
url: https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy
description: 通过 InvokeModel 和 Converse API，在 Amazon Bedrock 的 bedrock-runtime 端点上使用 Claude 模型。
---

本页介绍 Amazon Bedrock 的 `bedrock-runtime` 端点：使用 AWS event-stream 编码的 `InvokeModel` 和 `Converse` API。有关 `bedrock-mantle` 端点上可用的模型，请参阅 [Amazon Bedrock 中的 Claude](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)，它在 `/anthropic/v1/messages` 使用 Messages API 并采用 SSE 流式传输。如需由 Anthropic 运营、通过 AWS Marketplace 计费且通常可在同日获得新功能的替代方案，请参阅 [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)。现有 Bedrock 用户可以参考[迁移指南](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#migrating-from-amazon-bedrock)。

<Warning>
  最新版本的 SDK 默认发送 API 版本 `2026-10-21`，包括通过 Amazon Bedrock 发送时。本页模型表中版本号为 4.6 或更低的模型在 Bedrock 上不支持 `2026-10-21`，向这些模型发送该版本的请求可能会返回 400 错误。如果您通过 SDK 调用这些模型，请将 SDK 保持在您当前使用的版本，并在安装 SDK 的位置固定该版本，以免之后的安装将其升级。如果您通过 Boto3 等 AWS SDK 调用 `InvokeModel`，则需要自行在请求体中设置 `anthropic_version`。Anthropic SDK 的新默认值不适用于这些请求。

  要为这些模型安装 SDK，请使用[安装用于访问 Bedrock 的 SDK](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#install-an-sdk-for-accessing-bedrock) 中的命令，这些命令会安装 API 版本 `2026-10-21` 之前的最后一个主版本。
</Warning>

通过 Bedrock 调用 Claude 与直接通过 Claude API 调用 Claude 的方式略有不同。本指南将引导您使用 Anthropic 的某个[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 完成对 Bedrock 上 Claude 的 API 调用。

请注意，本指南假设您已经注册了 [AWS 账户](https://portal.aws.amazon.com/billing/signup)并配置了编程访问。

## 安装和配置 AWS CLI

1. [安装 AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)，版本需为 `2.13.23` 或更高。
2. 使用 AWS configure 命令配置您的 AWS 凭证（请参阅[配置 AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)），或者在 AWS 控制面板中导航到 **Command line or programmatic access**，并按照弹出窗口中的说明查找您的凭证。
3. 验证您的凭证是否有效：

```bash AWS CLI
aws sts get-caller-identity
```

## 安装用于访问 Bedrock 的 SDK

Anthropic 的[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 支持 Bedrock。您也可以直接使用 AWS SDK，例如 `boto3`。

<Tabs>
  <Tab title="Python">
    ```bash
    pip install -U "anthropic[bedrock]<2"
    ```
  </Tab>

  <Tab title="TypeScript">
    ```bash
    npm install @anthropic-ai/bedrock-sdk@0
    ```

    [列出可用模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) 中的示例还需要 AWS 的 Bedrock 客户端。使用 `npm install @aws-sdk/client-bedrock` 安装它。
  </Tab>

  <Tab title="C#">
    ```bash
    dotnet add package Anthropic.Bedrock --version 0.14.1
    ```

    如果您的项目还引用了 `Anthropic` 包，请确保其版本低于 13。

    请设置 `AWS_REGION` 环境变量，因为此版本无法使用您 AWS 配置文件中的区域。

    [列出可用模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) 中的示例还需要 AWS 的 Bedrock 客户端。使用 `dotnet add package AWSSDK.Bedrock` 安装它。
  </Tab>

  <Tab title="Go">
    ```bash
    go get github.com/anthropics/anthropic-sdk-go/bedrock
    ```

    [列出可用模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) 中的示例还需要 AWS 的 Bedrock 客户端。使用 `go get github.com/aws/aws-sdk-go-v2/service/bedrock` 安装它。
  </Tab>

  <Tab title="Java">
    <CodeGroup exclude="shell, python, typescript, csharp, go, php, ruby">
      ```groovy Gradle
      implementation("com.anthropic:anthropic-java:2.+")
      implementation("com.anthropic:anthropic-java-bedrock:2.+")
      ```

      ```xml Maven
      <dependency>
          <groupId>com.anthropic</groupId>
          <artifactId>anthropic-java</artifactId>
          <version>[2.0.0,3.0.0)</version>
      </dependency>
      <dependency>
          <groupId>com.anthropic</groupId>
          <artifactId>anthropic-java-bedrock</artifactId>
          <version>[2.0.0,3.0.0)</version>
      </dependency>
      ```

      ```java Java
      import com.anthropic.client.AnthropicClient;
      import com.anthropic.client.okhttp.AnthropicOkHttpClient;
      import com.anthropic.bedrock.backends.BedrockBackend;
      import com.anthropic.models.messages.MessageCreateParams;
      import com.anthropic.models.messages.Message;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.builder()
              .backend(BedrockBackend.fromEnv())
              .build();

          MessageCreateParams params = MessageCreateParams.builder()
              .model("global.anthropic.claude-opus-4-6-v1")
              .maxTokens(1024L)
              .addUserMessage("What is the capital of France?")
              .build();

          Message response = client.messages().create(params);
          response.content().stream()
              .flatMap(block -> block.text().stream())
              .forEach(textBlock -> IO.println(textBlock.text()));
      }
      ```
    </CodeGroup>

    [列出可用模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) 中的示例还需要 AWS 的 Bedrock 客户端。将 `software.amazon.awssdk:bedrock` 添加到您的构建中。
  </Tab>

  <Tab title="PHP">
    ```bash
    composer require "anthropic-ai/sdk:<1.0" aws/aws-sdk-php
    ```
  </Tab>

  <Tab title="Ruby">
    ```bash
    # Gemfile
    gem "anthropic", "~> 1.0"
    gem "aws-sdk-bedrockruntime"
    ```

    [列出可用模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#list-available-models) 中的示例还需要 AWS 的 Bedrock 客户端。将 `gem "aws-sdk-bedrock"` 添加到您的 `Gemfile` 中。
  </Tab>

  <Tab title="Rust">
    ```bash
    cargo add anthropic --features bedrock
    cargo add tokio --features macros,rt-multi-thread
    ```

    Rust SDK 没有早于 API 版本 `2026-10-21` 的版本。要调用版本号为 4.6 或更低的模型，请将客户端的 `anthropic-version` 标头设置为 `bedrock-2023-05-31`。
  </Tab>

  <Tab title="Boto3 (Python)">
    ```bash
    pip install "boto3>=1.28.59"
    ```
  </Tab>
</Tabs>

## 访问 Bedrock

### 订阅 Anthropic 模型

前往 [AWS Console > Bedrock > 模型访问](https://console.aws.amazon.com/bedrock/home?region=us-west-2#/modelaccess)并申请访问 Anthropic 模型。请注意，Anthropic 模型的可用性因区域而异。有关最新信息，请参阅 [AWS 关于各区域模型可用性的文档](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html)。

### 数据保留

[受管控模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)（包括 Claude Opus 5.6）需要 30 天的"data retention"（数据保留），除非您有资格在"zero data retention"（零数据保留）条件下使用它们。如果您需要零数据保留，请咨询负责您账户的客户团队，确认您是否符合条件。

除非 Anthropic 或 AWS 已确认您的账户可以在 “zero data retention”（零数据保留）下使用 Claude Opus 5.6，否则该模型只能在会保留提示和响应的[数据保留模式](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)（例如 `aws_review`）下运行：

* 如果您的账户已启用数据保留（例如为了使用 Claude Fable），那么 Claude Opus 5.6 的提示和响应也会被保留。在您配置了该设置的每个区域中，它都适用于您的整个 AWS 账户。项目也可以有自己的设置。
* 如果数据保留已关闭，且您的账户未获得零数据保留确认，Amazon Bedrock 会拒绝对该模型的请求。要启用 30 天保留，请从 AWS 的 [Anthropic 模型卡片](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-anthropic.html)中打开该模型的卡片，并按照其中的说明操作。

如果您符合 [Amazon Bedrock 上的 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock) 的资格，您自己对该模型的使用可以符合零数据保留条件。这不需要 Amazon S3 存储桶。在依赖此项之前，请与 AWS 确认您的账户已启用零数据保留。如果您已连接存储桶，请询问 AWS 该存储桶是否会接收此模型的数据。[Cyber Verification Program 有其自身的要求](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/cyber-verification-program#amazon-bedrock)。

如果您需要零数据保留，请继续使用 Claude Opus 5.5，直到您的 AWS 或 Anthropic 客户团队确认您的账户。

在 AWS GovCloud (US) 中，Claude Opus 5.6 仅在零数据保留下提供，且仅面向符合 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview) 资格的客户。您无需设置 Enterprise Frontier Safeguards 即可获得此访问权限。请咨询您的 AWS 客户团队，了解您的账户能否在该区域使用此模型。

### API 模型 ID

要调用某个模型，请传入其推理配置文件（inference profile）ID：由前缀、一个句点和基础模型 ID 组成。例如，global.anthropic.claude-opus-5-6 调用 Claude Opus 5.6。前缀决定 AWS 通过[跨区域推理](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)（CRIS）将请求路由到何处。要了解前缀如何影响路由和定价，请参阅[全局端点与区域端点](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#global-vs-regional-endpoints)。

您也可以传入推理配置文件的完整 ARN 来代替推理配置文件 ID：`arn:aws:bedrock:{region}:{account-id}:inference-profile/{inference-profile-id}`。

下表列出了每个模型的基础 ID 及其可用的前缀：

| Model | Base Bedrock model ID | `global` | `us` | `eu` | `jp` | `au` |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| Claude Fable 5.2 | `anthropic.claude-fable-5-2` | Yes | Yes | No | No | No |
| Claude Mythos 5.2 ([limited availability](https://support.claude.com/articles/14604842)) | `anthropic.claude-mythos-5-2` | Yes | Yes | No | No | No |
| Claude Fable 5.1 | `anthropic.claude-fable-5-1` | Yes | Yes | No | No | No |
| Claude Mythos 5.1 ([limited availability](https://support.claude.com/articles/14604842)) | `anthropic.claude-mythos-5-1` | Yes | Yes | No | No | No |
| Claude Fable 5 | `anthropic.claude-fable-5` | Yes | Yes | No | No | No |
| Claude Opus 5.6 | `anthropic.claude-opus-5-6` | Yes | Yes | No | No | No |
| Claude Opus 5.5 | `anthropic.claude-opus-5-5` | Yes | Yes | Yes | Yes | Yes |
| Claude Opus 5 | `anthropic.claude-opus-5` | Yes | Yes | Yes | No | Yes |
| Claude Opus 4.8 | `anthropic.claude-opus-4-8` | Yes | Yes | Yes | Yes | Yes |
| Claude Opus 4.7 | `anthropic.claude-opus-4-7` | Yes | Yes | Yes | Yes | Yes |
| Claude Opus 4.6 | `anthropic.claude-opus-4-6-v1` | Yes | Yes | Yes | No | Yes |
| Claude Opus 4.5 ([deprecated](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)) | `anthropic.claude-opus-4-5-20251101-v1:0` | Yes | Yes | Yes | No | No |
| Claude Opus 4.1 ([deprecated](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)) | `anthropic.claude-opus-4-1-20250805-v1:0` | No | Yes | No | No | No |
| Claude Sonnet 5.6 | `anthropic.claude-sonnet-5-6` | Yes | Yes | No | No | No |
| Claude Sonnet 5.5 | `anthropic.claude-sonnet-5-5` | Yes | Yes | Yes | Yes | Yes |
| Claude Sonnet 5 | `anthropic.claude-sonnet-5` | Yes | Yes | Yes | No | Yes |
| Claude Sonnet 4.6 | `anthropic.claude-sonnet-4-6` | Yes | Yes | Yes | Yes | Yes |
| Claude Sonnet 4.5 ([deprecated](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)) | `anthropic.claude-sonnet-4-5-20250929-v1:0` | Yes | Yes | Yes | Yes | Yes |
| Claude Haiku 5.5 | `anthropic.claude-haiku-5-5` | Yes | Yes | Yes | Yes | Yes |
| Claude Haiku 4.5 | `anthropic.claude-haiku-4-5-20251001-v1:0` | Yes | Yes | Yes | Yes | Yes |

在大多数 AWS 区域中，传入不带前缀的基础模型 ID 的请求会失败，并返回如下 HTTP 400 错误：

```text wrap
Invocation of model ID anthropic.claude-opus-5 with on-demand throughput isn’t supported. Retry your request with the ID or ARN of an inference profile that contains this model.
```

AWS 会在模型的生命周期内陆续添加前缀，因此该表可能与 AWS 的 [Anthropic 模型卡片](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-anthropic.html)有所不同。这些卡片列出了推理配置文件 ID 以及每个 ID 可用的区域。卡片还可能显示基础模型 ID 本身即可使用的区域。

表中的 Claude Mythos 模型仅向通过 Anthropic 验证计划（例如 [Cyber Verification Program](https://support.claude.com/en/articles/14604842)）验证的组织提供。

生命周期术语（Deprecated（已弃用）、Retired（已退役））的定义请参阅[模型弃用](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)。合作伙伴运营平台上的生命周期日期由合作伙伴设定，可能与 Claude API 的时间表不同。有关 Amazon Bedrock 上任何模型的当前退役日期，请参阅 [Amazon Bedrock 的模型生命周期页面](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html)。

### 列出可用模型

要打印您可从某个区域调用的推理配置文件 ID，请运行 `aws bedrock list-inference-profiles --region us-west-2`。将 `us-west-2` 替换为您的区域。

以下示例打印通过 Bedrock 可用的所有 Claude 模型的基础模型 ID：

<CodeGroup exclude="shell">
  ```bash AWS CLI
  aws bedrock list-foundation-models --region=us-west-2 --by-provider anthropic --query "modelSummaries[*].modelId"
  ```

  ```python Boto3 (Python)
  import boto3

  bedrock = boto3.client(service_name="bedrock")
  response = bedrock.list_foundation_models(byProvider="anthropic")

  for summary in response["modelSummaries"]:
      print(summary["modelId"])
  ```

  ```typescript TypeScript
  import { BedrockClient, ListFoundationModelsCommand } from "@aws-sdk/client-bedrock";

  const client = new BedrockClient({ region: "us-west-2" });

  const command = new ListFoundationModelsCommand({ byProvider: "anthropic" });
  const response = await client.send(command);

  if (response.modelSummaries) {
    for (const summary of response.modelSummaries) {
      console.log(summary.modelId);
    }
  }
  ```

  ```csharp C#
  using Amazon;
  using Amazon.Bedrock;
  using Amazon.Bedrock.Model;

  var client = new AmazonBedrockClient(RegionEndpoint.USWest2);

  var request = new ListFoundationModelsRequest
  {
      ByProvider = "anthropic"
  };

  var response = await client.ListFoundationModelsAsync(request);

  foreach (var summary in response.ModelSummaries)
  {
      Console.WriteLine(summary.ModelId);
  }
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/aws/aws-sdk-go-v2/config"
  	"github.com/aws/aws-sdk-go-v2/service/bedrock"
  )
  // ...
  	cfg, err := config.LoadDefaultConfig(context.TODO(), config.WithRegion("us-west-2"))
  	if err != nil {
  		log.Fatal(err)
  	}

  	client := bedrock.NewFromConfig(cfg)

  	byProvider := "anthropic"
  	response, err := client.ListFoundationModels(context.TODO(), &bedrock.ListFoundationModelsInput{
  		ByProvider: &byProvider,
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	for _, summary := range response.ModelSummaries {
  		fmt.Println(*summary.ModelId)
  	}
  ```

  ```java Java
  import software.amazon.awssdk.regions.Region;
  import software.amazon.awssdk.services.bedrock.BedrockClient;
  import software.amazon.awssdk.services.bedrock.model.ListFoundationModelsRequest;
  import software.amazon.awssdk.services.bedrock.model.ListFoundationModelsResponse;
  import software.amazon.awssdk.services.bedrock.model.FoundationModelSummary;

  void main() {
      BedrockClient client = BedrockClient.builder()
          .region(Region.US_WEST_2)
          .build();

      ListFoundationModelsRequest request = ListFoundationModelsRequest.builder()
          .byProvider("anthropic")
          .build();

      ListFoundationModelsResponse response = client.listFoundationModels(request);

      for (FoundationModelSummary summary : response.modelSummaries()) {
          IO.println(summary.modelId());
      }

      client.close();
  }
  ```

  ```php PHP
  <?php

  use Aws\Bedrock\BedrockClient;

  $client = new BedrockClient([
      'region' => 'us-west-2',
      'version' => 'latest'
  ]);

  $result = $client->listFoundationModels([
      'byProvider' => 'anthropic'
  ]);

  foreach ($result['modelSummaries'] as $summary) {
      echo $summary['modelId'] . PHP_EOL;
  }
  ```

  ```ruby Ruby
  require "aws-sdk-bedrock"

  client = Aws::Bedrock::Client.new(region: "us-west-2")

  response = client.list_foundation_models({
    by_provider: "anthropic"
  })

  response.model_summaries.each do |summary|
    puts summary.model_id
  end
  ```
</CodeGroup>

### 发送请求

在调用 Claude Opus 5.6 等 [Covered Model](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)（受管控模型）之前，请确保您满足其[数据保留要求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention)。

以下示例展示如何在 Bedrock 上使用 Claude 生成文本：

<Tabs>
  <Tab title="cURL">
    cURL 使用环境变量中的 AWS 凭证对请求进行签名。对于包含冒号的模型 ID，请使用 cURL 8.9.0 或更高版本，这些版本能正确签名该路径。

    ```bash
    # 根据您的 AWS CLI 配置设置这些变量
    eval "$(aws configure export-credentials --format env)"

    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/global.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": "Hello, world"}]
      }'
    ```
  </Tab>

  <Tab title="CLI">
    当您设置 `ANTHROPIC_BEDROCK_REGION` 或传入 `--bedrock-region` 时，[最新版本的 `ant`](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation) 会将此请求发送到 `bedrock-runtime`。除非设置了 `AWS_BEARER_TOKEN_BEDROCK`，否则它会使用默认 AWS 凭证链中的凭证对该请求进行签名。

    以下设置的优先级高于区域设置，可能会将请求发送到其他位置，因此请不要设置它们：

    * `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN`
    * 通过 `--profile` 或 `ANTHROPIC_PROFILE` 设置的 `ant` 配置文件
    * [工作负载身份联合](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation)变量
    * 其他云平台的设置

    要进行检查，请使用相同的区域设置运行 `ant auth status`，并确认 `Bedrock` 行标记为 `(active)`。

    ```bash
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant messages create \
      --model global.anthropic.claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello, world"}'
    ```

    默认情况下，CLI 发送 [API 版本 `2026-10-21`](https://platform.claude.com/docs/zh-CN/api/versioning)，[模型表](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids)中版本号为 4.6 或更低的模型在 Amazon Bedrock 上不支持该版本。要调用这些模型，请在[通过 stdin 传入的请求体](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/using#stdin)中将 `anthropic_version` 设置为 `bedrock-2023-05-31`，如[通过 InvokeModel 发送 beta](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#send-a-beta-through-invoke-model) 中所示。
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(
        # 可通过提供以下密钥进行身份验证，或使用默认的 AWS 凭证提供程序，例如
        # 使用 ~/.aws/credentials 或 "AWS_SECRET_ACCESS_KEY" 和 "AWS_ACCESS_KEY_ID" 环境变量。
        aws_access_key="<access key>",
        aws_secret_key="<secret key>",
        # 可通过 aws_session_token 使用临时凭证。
        # 详情请参阅 https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html。
        aws_session_token="<session_token>",
        # aws_region 用于更改请求发送到的 AWS 区域。如未提供，SDK 会读取
        # AWS_REGION / AWS_DEFAULT_REGION，然后读取您的 boto3 会话或 AWS 配置文件中配置的区域
        # （包括 ~/.aws/config），如果无法解析出任何区域，则抛出 ValueError。
        aws_region="us-west-2",
    )

    message = client.messages.create(
        model="global.anthropic.claude-opus-4-6-v1",
        max_tokens=256,
        messages=[{"role": "user", "content": "Hello, world"}],
    )
    print(message.content)
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      // 可通过提供以下密钥进行身份验证，或使用
      // 默认的 AWS 凭证提供程序，例如
      // ~/.aws/credentials 或 "AWS_SECRET_ACCESS_KEY" 和
      // "AWS_ACCESS_KEY_ID" 环境变量。
      awsAccessKey: "<access key>",
      awsSecretKey: "<secret key>",

      // 可通过 awsSessionToken 使用临时凭证。
      // 详情请参阅 https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html。
      awsSessionToken: "<session_token>",

      // awsRegion 用于更改请求发送到的
      // AWS 区域。默认情况下，SDK 读取 AWS_REGION，如果
      // 未设置，则默认为 us-east-1。请注意，
      // SDK 不会从 ~/.aws/config 读取区域。
      awsRegion: "us-west-2"
    });

    const message = await client.messages.create({
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{ role: "user", content: "Hello, world" }]
    });
    console.log(message);
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    AnthropicBedrockClient client = new(
        await AnthropicBedrockCredentialsHelper.FromEnv()
        ?? throw new InvalidOperationException("AWS credentials not configured.")
    );

    var response = await client.Messages.Create(new MessageCreateParams
    {
        Model = "global.anthropic.claude-opus-4-6-v1",
        MaxTokens = 256,
        Messages = [new() { Role = Role.User, Content = "Hello, world" }],
    });

    Console.WriteLine(
        string.Join("", response.Content
            .Select(block => block.Value)
            .OfType<TextBlock>()
            .Select(textBlock => textBlock.Text)));
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"
    	"fmt"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    )
    // ...
    	// 使用默认的 AWS 凭证提供程序链
    	client := anthropic.NewClient(
    		bedrock.WithLoadDefaultConfig(context.Background()),
    	)

    	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    		Model:     "global.anthropic.claude-opus-4-6-v1",
    		MaxTokens: 256,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, world")),
    		},
    	})
    	if err != nil {
    		panic(err)
    	}
    	fmt.Println(message.Content)
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.Message;
    import com.anthropic.models.messages.MessageCreateParams;

    void main() {
        // 使用默认的 AWS 凭证提供程序链
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        Message message = client
            .messages()
            .create(
                MessageCreateParams.builder()
                    .model("global.anthropic.claude-opus-4-6-v1")
                    .maxTokens(256)
                    .addUserMessage("Hello, world")
                    .build()
            );

        IO.println(message.content());
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::withCredentials(
        accessKeyId: getenv('AWS_ACCESS_KEY_ID'),
        secretAccessKey: getenv('AWS_SECRET_ACCESS_KEY'),
        region: 'us-west-2',
        securityToken: getenv('AWS_SESSION_TOKEN'),
    );

    $message = $client->messages->create(
        maxTokens: 256,
        messages: [
            ['role' => 'user', 'content' => 'Hello, world']
        ],
        model: 'global.anthropic.claude-opus-4-6-v1',
    );
    echo $message->content[0]->text;
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    client = Anthropic::BedrockClient.new

    message = client.messages.create(
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{role: "user", content: "Hello, world"}]
    )

    puts message.content.first.text
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        // 使用默认的 AWS 凭证提供程序，例如 ~/.aws/credentials 或
        // AWS_ACCESS_KEY_ID 和 AWS_SECRET_ACCESS_KEY 环境变量。
        let client = bedrock::ClientBuilder::from_env()
            .region("us-west-2")
            // 编号为 4.6 或更低的模型必需
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        let model = "global.anthropic.claude-opus-4-6-v1";
        let question = MessageParam::user("Hello, world");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(256)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        println!("{}", message.text());
        Ok(())
    }
    ```
  </Tab>

  <Tab title="Boto3 (Python)">
    ```python
    import boto3
    import json

    bedrock = boto3.client(service_name="bedrock-runtime")
    body = json.dumps(
        {
            "max_tokens": 256,
            "messages": [{"role": "user", "content": "Hello, world"}],
            "anthropic_version": "bedrock-2023-05-31",
        }
    )

    response = bedrock.invoke_model(
        body=body, modelId="global.anthropic.claude-opus-5-6"
    )

    response_body = json.loads(response.get("body").read())
    print(response_body.get("content"))
    ```
  </Tab>
</Tabs>

更多详情请参阅 [SDK、CLI 和库](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview)以及 [Amazon Bedrock 文档](https://docs.aws.amazon.com/bedrock/)。

### 通过 InvokeModel 发送 beta

SDK 和 `ant` CLI 会调用此端点上的 InvokeModel API。InvokeModel 从请求体的 `anthropic_beta` 数组中读取 beta，而不是从标头中读取。

如果您使用 SDK，请按照[安装用于访问 Bedrock 的 SDK](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#install-an-sdk-for-accessing-bedrock) 中指定的版本进行安装。

此请求发送 `compact-2026-09-04` beta，以通过 [Bedrock 上的按需压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#compaction-on-demand-on-bedrock)总结对话：

<CodeGroup>
  <CodeGroupItem>
    ```bash cURL
    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/global.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "anthropic_beta": ["compact-2026-09-04"],
        "max_tokens": 16000,
        "messages": [
          {"role": "user", "content": "Name the main entities for a recipe app."},
          {"role": "assistant", "content": "Recipe, Ingredient, and Step."},
          {"role": "user", "content": "Now suggest field names for Recipe."}
        ],
        "compaction": {"type": "summarize"}
      }'
    ```

    要设置凭证变量，请参阅[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests)。
  </CodeGroupItem>

  <CodeGroupItem>
    ```bash CLI
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant beta:messages create \
      --beta compact-2026-09-04 <<'YAML'
    anthropic_version: bedrock-2023-05-31
    model: global.anthropic.claude-opus-5-6
    max_tokens: 16000
    messages:
      - role: user
        content: Name the main entities for a recipe app.
      - role: assistant
        content: Recipe, Ingredient, and Step.
      - role: user
        content: Now suggest field names for Recipe.
    compaction:
      type: summarize
    YAML
    ```

    CLI 会将 beta 放入请求体中。有关 API 版本以及需要保持未设置的设置，请参阅[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests)。
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicBedrock

  client = AnthropicBedrock(aws_region="us-west-2")

  response = client.beta.messages.create(
      model="global.anthropic.claude-opus-4-6-v1",
      max_tokens=16000,
      # SDK 会将此项放入请求体中
      betas=["compact-2026-09-04"],
      messages=[
          {"role": "user", "content": "Name the main entities for a recipe app."},
          {"role": "assistant", "content": "Recipe, Ingredient, and Step."},
          {"role": "user", "content": "Now suggest field names for Recipe."},
      ],
      compaction={"type": "summarize"},
  )
  print(f"Stop reason: {response.stop_reason}")
  ```

  ```typescript TypeScript
  import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

  const client = new AnthropicBedrock({ awsRegion: "us-west-2" });

  const response = await client.beta.messages.create({
    model: "global.anthropic.claude-opus-4-6-v1",
    max_tokens: 16000,
    // SDK 会将此项放入请求体中
    betas: ["compact-2026-09-04"],
    messages: [
      { role: "user", content: "Name the main entities for a recipe app." },
      { role: "assistant", content: "Recipe, Ingredient, and Step." },
      { role: "user", content: "Now suggest field names for Recipe." }
    ],
    compaction: { type: "summarize" }
  });
  console.log(`Stop reason: ${response.stop_reason}`);
  ```

  ```csharp C#
  using Anthropic.Bedrock;
  using Anthropic.Models.Beta;
  using Anthropic.Models.Beta.Messages;

  AnthropicBedrockClient client = new(
      await AnthropicBedrockCredentialsHelper.FromEnv()
      ?? throw new InvalidOperationException("AWS credentials not configured.")
  );

  var response = await client.Beta.Messages.Create(new MessageCreateParams
  {
      Model = "global.anthropic.claude-opus-4-6-v1",
      MaxTokens = 16000,
      // SDK 会将此项放入请求体中
      Betas = [AnthropicBeta.Compact2026_09_04],
      Messages =
      [
          new() { Role = Role.User, Content = "Name the main entities for a recipe app." },
          new() { Role = Role.Assistant, Content = "Recipe, Ingredient, and Step." },
          new() { Role = Role.User, Content = "Now suggest field names for Recipe." },
      ],
      Compaction = new BetaCompactionConfig(), // type defaults to "summarize"
  });

  Console.WriteLine($"Stop reason: {response.StopReason?.Raw()}");
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go"
  	"github.com/anthropics/anthropic-sdk-go/bedrock"
  )
  // ...
  	ctx := context.Background()
  	client := anthropic.NewClient(bedrock.WithLoadDefaultConfig(ctx))

  	response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
  		Model:     "global.anthropic.claude-opus-4-6-v1",
  		MaxTokens: 16000,
  		// SDK 会将此项放入请求体中
  		Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaCompact2026_09_04},
  		Messages: []anthropic.BetaMessageParam{
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock("Name the main entities for a recipe app."),
  			),
  			{
  				Role: anthropic.BetaMessageParamRoleAssistant,
  				Content: []anthropic.BetaContentBlockParamUnion{
  					anthropic.NewBetaTextBlock("Recipe, Ingredient, and Step."),
  				},
  			},
  			anthropic.NewBetaUserMessage(
  				anthropic.NewBetaTextBlock("Now suggest field names for Recipe."),
  			),
  		},
  		Compaction: anthropic.BetaCompactionConfigUnionParam{
  			OfSummarize: &anthropic.BetaSummarizeCompactionParam{},
  		},
  	})
  	if err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println("Stop reason:", response.StopReason)
  ```

  ```java Java
  import com.anthropic.bedrock.backends.BedrockBackend;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.beta.AnthropicBeta;
  import com.anthropic.models.beta.messages.BetaCompactionConfig;
  import com.anthropic.models.beta.messages.MessageCreateParams;

  void main() {
      var client = AnthropicOkHttpClient.builder()
          .backend(BedrockBackend.fromEnv())
          .build();

      var params = MessageCreateParams.builder()
          .model("global.anthropic.claude-opus-4-6-v1")
          .maxTokens(16000)
          // SDK 会将此项放入请求体中
          .addBeta(AnthropicBeta.COMPACT_2026_09_04)
          .addUserMessage("Name the main entities for a recipe app.")
          .addAssistantMessage("Recipe, Ingredient, and Step.")
          .addUserMessage("Now suggest field names for Recipe.")
          .compaction(BetaCompactionConfig.builder().build()) // type defaults to "summarize"
          .build();

      var response = client.beta().messages().create(params);
      response.stopReason().ifPresent(reason -> IO.println("Stop reason: " + reason));
  }
  ```

  ```php PHP
  use Anthropic\Bedrock\Client;
  use Anthropic\Beta\AnthropicBeta;
  use Anthropic\Beta\Messages\BetaCompactionConfig;

  $client = Client::fromEnvironment(region: 'us-west-2');

  $response = $client->beta->messages->create(
      model: 'global.anthropic.claude-opus-4-6-v1',
      maxTokens: 16000,
      // SDK 会将此项放入请求体中
      betas: [AnthropicBeta::COMPACT_2026_09_04],
      messages: [
          ['role' => 'user', 'content' => 'Name the main entities for a recipe app.'],
          ['role' => 'assistant', 'content' => 'Recipe, Ingredient, and Step.'],
          ['role' => 'user', 'content' => 'Now suggest field names for Recipe.'],
      ],
      compaction: BetaCompactionConfig::with(), // type defaults to 'summarize'
  );

  echo "Stop reason: {$response->stopReason}", PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::BedrockClient.new(aws_region: "us-west-2")

  response = client.beta.messages.create(
    model: "global.anthropic.claude-opus-4-6-v1",
    max_tokens: 16000,
    messages: [
      { role: "user", content: "Name the main entities for a recipe app." },
      { role: "assistant", content: "Recipe, Ingredient, and Step." },
      { role: "user", content: "Now suggest field names for Recipe." }
    ],
    compaction: { type: "summarize" },
    # 此 SDK 版本以标头形式发送 betas，因此请改为设置请求体字段
    request_options: { extra_body: { anthropic_beta: ["compact-2026-09-04"] } }
  )
  puts "Stop reason: #{response.stop_reason}"
  ```

  ```rust Rust
  use anthropic::{
      platforms::bedrock,
      types::beta::{
          AnthropicBeta,
          messages::{BetaCompactionConfig, BetaMessageParam, MessageCreateParams},
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = bedrock::ClientBuilder::from_env()
          .region("us-west-2")
          // 编号为 4.6 或更低的模型必需
          .default_header("anthropic-version", "bedrock-2023-05-31")
          .build()?;

      let params = MessageCreateParams::builder()
          .model("global.anthropic.claude-opus-4-6-v1")
          .max_tokens(16_000)
          // SDK 会将此项放入请求体中
          .add_beta(AnthropicBeta::Compact2026_09_04)
          .messages([
              BetaMessageParam::user("Name the main entities for a recipe app."),
              BetaMessageParam::assistant("Recipe, Ingredient, and Step."),
              BetaMessageParam::user("Now suggest field names for Recipe."),
          ])
          .compaction(BetaCompactionConfig::summarize())
          .build();
      let response = client.beta().messages().create(params).await?;
      if let Some(stop_reason) = response.stop_reason {
          println!("Stop reason: {stop_reason}");
      }
      Ok(())
  }
  ```

  ```python Boto3 (Python)
  import json

  import boto3

  bedrock = boto3.client(service_name="bedrock-runtime", region_name="us-west-2")

  body = {
      "anthropic_version": "bedrock-2023-05-31",
      "anthropic_beta": ["compact-2026-09-04"],
      "max_tokens": 16000,
      "messages": [
          {"role": "user", "content": "Name the main entities for a recipe app."},
          {"role": "assistant", "content": "Recipe, Ingredient, and Step."},
          {"role": "user", "content": "Now suggest field names for Recipe."},
      ],
      "compaction": {"type": "summarize"},
  }

  response = bedrock.invoke_model(
      modelId="global.anthropic.claude-opus-5-6", body=json.dumps(body)
  )
  message = json.loads(response["body"].read())
  print(f"Stop reason: {message['stop_reason']}")
  ```
</CodeGroup>

要发送其他 beta，请将压缩 beta 的名称和参数替换为您的 beta 对应的名称和参数。

### Bearer 令牌身份验证

您可以使用 bearer token（Bearer 令牌）而非 AWS 凭证向 Bedrock 进行身份验证。这在企业环境中非常有用，因为团队需要访问 Bedrock，但无需管理 AWS 凭证、IAM 角色或账户级权限。

将 `AWS_BEARER_TOKEN_BEDROCK` 环境变量设置为您的令牌。SDK 在从环境中解析凭证时会读取该变量。

您也可以将令牌传递给 SDK 客户端。以下示例使用 Bearer 令牌发送请求：

<Tabs>
  <Tab title="cURL">
    本节展示如何在 SDK 客户端中配置 Bearer 令牌，SDK 客户端也会从 `AWS_BEARER_TOKEN_BEDROCK` 环境变量中读取令牌。如需使用 Bearer 令牌直接发送 HTTP 请求，请参阅 [Amazon Bedrock 文档](https://docs.aws.amazon.com/bedrock/)。
  </Tab>

  <Tab title="CLI">
    `ant` CLI 会从 `AWS_BEARER_TOKEN_BEDROCK` 环境变量中读取令牌。有关需要保持未设置的设置以及需要使用较早 API 版本的模型，请参阅[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests)。

    ```bash
    AWS_BEARER_TOKEN_BEDROCK="your-bearer-token" \
      ANTHROPIC_BEDROCK_REGION=us-west-2 \
      ant messages create \
        --model us.anthropic.claude-opus-5-6 \
        --max-tokens 1024 \
        --message '{role: user, content: "Hello!"}'
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(
        api_key="your-bearer-token",
        aws_region="us-west-2",
    )

    message = client.messages.create(
        model="us.anthropic.claude-opus-4-6-v1",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hello!"}],
    )
    print(message.content)
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      apiKey: "your-bearer-token",
      awsRegion: "us-west-2"
    });

    const message = await client.messages.create({
      model: "us.anthropic.claude-opus-4-6-v1",
      max_tokens: 1024,
      messages: [{ role: "user", content: "Hello!" }]
    });
    console.log(message);
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    var client = new AnthropicBedrockClient(
        new AnthropicBedrockApiTokenCredentials
        {
            BearerToken = "your-bearer-token",
            Region = "us-west-2",
        }
    );

    var response = await client.Messages.Create(new MessageCreateParams
    {
        Model = "us.anthropic.claude-opus-4-6-v1",
        MaxTokens = 1024,
        Messages = [new() { Role = Role.User, Content = "Hello!" }],
    });
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"
    	"fmt"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    	"github.com/aws/aws-sdk-go-v2/aws"
    )
    // ...
    	cfg := aws.Config{
    		Region:                  "us-west-2",
    		BearerAuthTokenProvider: bedrock.NewStaticBearerTokenProvider("your-bearer-token"),
    	}
    	client := anthropic.NewClient(
    		bedrock.WithConfig(cfg),
    	)

    	message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    		Model:     "us.anthropic.claude-opus-4-6-v1",
    		MaxTokens: 1024,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
    		},
    	})
    	if err != nil {
    		panic(err)
    	}
    	fmt.Println(message.Content[0].Text)
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.MessageCreateParams;
    import software.amazon.awssdk.regions.Region;

    void main() {
        // 选项 1：设置 AWS_BEARER_TOKEN_BEDROCK 环境变量并使用 fromEnv()
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        // 选项 2：以编程方式提供令牌
        client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.builder()
                .apiKey("your-bearer-token")
                .region(Region.US_WEST_2)
                .build())
            .build();

        MessageCreateParams params = MessageCreateParams.builder()
            .model("us.anthropic.claude-opus-4-6-v1")
            .maxTokens(1024)
            .addUserMessage("Hello!")
            .build();

        client.messages().create(params).content().stream()
            .flatMap(block -> block.text().stream())
            .forEach(textBlock -> IO.println(textBlock.text()));
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::withApiKey('your-bearer-token', 'us-west-2');

    $message = $client->messages->create(
        maxTokens: 1024,
        messages: [
            ['role' => 'user', 'content' => 'Hello!']
        ],
        model: 'us.anthropic.claude-opus-4-6-v1',
    );
    echo $message->content[0]->text;
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    client = Anthropic::BedrockClient.new(
      api_key: "your-bearer-token",
      aws_region: "us-west-2"
    )

    message = client.messages.create(
      model: "us.anthropic.claude-opus-4-6-v1",
      max_tokens: 1024,
      messages: [{role: "user", content: "Hello!"}]
    )
    puts message.content.first.text
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = bedrock::ClientBuilder::from_env()
            .auth(bedrock::Auth::ApiKey("your-bearer-token".into()))
            .region("us-west-2")
            // 编号为 4.6 或更低的模型必需
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        let model = "us.anthropic.claude-opus-4-6-v1";
        let question = MessageParam::user("Hello!");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(1024)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        println!("{}", message.text());
        Ok(())
    }
    ```
  </Tab>
</Tabs>

## 活动日志记录

Bedrock 提供[调用日志记录服务](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)，允许您记录与您的使用相关的提示和补全内容。

Anthropic 建议您至少以 30 天滚动周期记录您的活动，以便了解您的活动并调查任何潜在的滥用行为。

<Note>
  启用此服务不会让 AWS 或 Anthropic 获得对您内容的任何访问权限。
</Note>

## 功能支持

要查看此处未列出的功能，请在[功能概览](https://platform.claude.com/docs/zh-CN/build-with-claude/overview)中找到该功能，并阅读其页面上的"可用性"部分。该部分将此端点称为 Amazon Bedrock（`bedrock-runtime`）。

### 支持的主要功能

* [Messages API](https://platform.claude.com/docs/zh-CN/api/messages/create)
* [提示缓存](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching)
* 在[部分模型](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting#feature-availability)上通过 AWS SDK 使用 Amazon Bedrock 的 [`CountTokens` API](https://docs.aws.amazon.com/bedrock/latest/userguide/count-tokens.html) 进行[令牌计数](https://platform.claude.com/docs/zh-CN/build-with-claude/token-counting)
* [思考](https://platform.claude.com/docs/zh-CN/build-with-claude/thinking)
* [工具使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/overview)，包括 [Bash 工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/bash-tool)、[计算机使用工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool)、[记忆工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/memory-tool)和[文本编辑器工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/text-editor-tool)
* [引用](https://platform.claude.com/docs/zh-CN/build-with-claude/citations)
* [Bedrock 上的按需压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#compaction-on-demand-on-bedrock)，在[支持的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand#feature-availability)上通过 InvokeModel API 使用，处于 beta 阶段
* [结构化输出](https://platform.claude.com/docs/zh-CN/build-with-claude/structured-outputs)
* [Resumable Messages](https://platform.claude.com/docs/zh-CN/build-with-claude/resumption)，处于 beta 阶段，通过 InvokeModel API 使用
* [用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)，在[接受用户配置文件 ID 的模型](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#amazon-bedrock-models)上使用（需将 ID 放在[请求体](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#send-the-id-on-amazon-bedrock)中发送，而不是放在标头中）

### 不支持的功能

* 输入源（图像和文档的 URL 源、Files API）
* 服务器端工具（代码执行、网页搜索、网页获取、advisor）
* Agent 基础设施（Agent Skills、MCP 连接器、programmatic tool calling（程序化工具调用））
* API 端点（Message Batches、Models、Admin、Compliance、用量和成本）
* Claude Managed Agents
* 服务器端回退（[`fallbacks` 参数](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)；请改用[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)模式）
* 自动提示缓存（[顶层 `cache_control` 字段](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#automatic-caching)；请改用[显式缓存断点](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching#explicit-cache-breakpoints)）

### Bedrock 上的计算机使用和浏览器使用工具集

[计算机使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/computer-use-tool)和[浏览器使用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/browser-use-tool)工具集可通过 InvokeModel API 在部分模型上使用。这两个工具集适用于相同的模型。有关模型列表，请参阅[浏览器使用工具的可用性](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/browser-use-tool#feature-availability)中 Amazon Bedrock（`bedrock-runtime`）的条目。

要使用其中之一，请向 `tools` 数组添加一个类型为 `computer_toolset_20260801` 或 `browser_toolset_20260801` 的条目。

### Bedrock 上的 PDF 支持

[PDF 支持](https://platform.claude.com/docs/zh-CN/build-with-claude/pdf-support)可通过 Converse API 和 InvokeModel API 在 Bedrock 上使用。

### Bedrock 上的对话中系统消息

[对话中途系统消息](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages)可通过 InvokeModel API 在部分模型上使用。有关模型列表，请参阅[对话中途系统消息的可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/mid-conversation-system-messages#feature-availability)中 Amazon Bedrock（`bedrock-runtime`）的条目。此功能在 Claude Sonnet 5 上不可用。如果您的模型不支持此功能，请[迁移到受支持的模型](https://platform.claude.com/docs/zh-CN/about-claude/models/migration-guide)，或改用顶层 `system` 字段。

**对于 Converse API 用户：** Converse API 通过其顶层 [`system` 参数](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html)接受系统指令。如需在对话中添加系统指令，请使用 InvokeModel API。

#### 按消息设置 effort

在 InvokeModel 请求中，`role: "system"` 消息可以设置 `output_config.effort` 以[在对话中更改 effort](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message)。按消息设置 effort 处于 beta 阶段，请求需要同时满足以下两项：

* `mid-conversation-output-config-2026-07-01` beta，按[通过 InvokeModel 发送 beta](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#send-a-beta-through-invoke-model) 中所示的方式发送
* 使用[按消息设置 effort 的可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/effort-per-message#feature-availability)中为 Amazon Bedrock（`bedrock-runtime`）列出的模型

如果缺少任一项，请求可能会返回 400 错误 `messages.N.output_config: Extra inputs are not permitted`。`N` 是该 `system` 消息在 `messages` 中的索引。

### Bedrock 上的按需压缩

[按需压缩](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand)处于 beta 阶段。要使用它，请调用 InvokeModel API，而不是 Converse API。有关支持的模型，请参阅[按需压缩的可用性](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand#feature-availability)中 Amazon Bedrock（`bedrock-runtime`）的条目。

[通过 InvokeModel 发送 beta](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#send-a-beta-through-invoke-model) 中的请求会请求一份摘要，响应中包含一个 `compaction` 内容块。在之后每个包含该块的请求中，都以相同的方式发送 `compact-2026-09-04` beta。有关响应以及该块接下来应放置的位置，请参阅按需压缩页面上的[请求摘要](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand#request-a-summary)和[从摘要继续](https://platform.claude.com/docs/zh-CN/build-with-claude/compaction-on-demand#continue-from-the-summary)。

### 上下文窗口

在 `bedrock-runtime` 上，Claude 4.6 及更高版本的模型拥有 [1M 令牌的上下文窗口](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows)。Claude Opus 4.5、Claude Opus 4.1、Claude Sonnet 4.5 和 Claude Haiku 4.5 拥有 200k 令牌的上下文窗口。

Bedrock 将请求负载限制为 20 MB。在发送大型文档或大量图像时，您可能会在达到令牌限制之前就达到此限制。

## 全局端点与区域端点

Bedrock 提供两种端点类型：

* **全局端点：** 动态路由以实现最大可用性
* **区域端点：** 保证数据通过特定地理区域路由

[API 模型 ID](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids) 中的表格显示了每个模型提供哪些端点类型。`global` 前缀表示全局端点。其他前缀为区域端点，各自以其地理区域命名，例如 `au` 表示澳大利亚，`jp` 表示日本。

### 何时使用各选项

**全局端点（推荐）：**

* 提供最大的可用性和正常运行时间
* 将请求动态路由到有可用容量的区域
* 无价格溢价
* 最适合数据驻留要求灵活的应用程序

**区域端点（CRIS）：**

* 通过特定地理区域路由流量
* 满足数据驻留和合规要求时必须使用
* 在 AWS GovCloud 之外，对于 Claude 4.5 及更高版本的模型，比全局端点有 10% 的[价格溢价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#cloud-platform-pricing)

### 实现

**使用全局端点：**

要使用全局端点，请在基础模型 ID 前添加 `global.` 前缀：

<Tabs>
  <Tab title="cURL">
    要设置凭证变量，请参阅[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests)。

    ```bash
    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/global.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": "Hello, world"}]
      }'
    ```
  </Tab>

  <Tab title="CLI">
    有关需要保持未设置的设置以及需要使用较早 API 版本的模型，请参阅[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests)。

    ```bash
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant messages create \
      --model global.anthropic.claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello, world"}'
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(aws_region="us-west-2")

    message = client.messages.create(
        model="global.anthropic.claude-opus-4-6-v1",
        max_tokens=256,
        messages=[{"role": "user", "content": "Hello, world"}],
    )
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      awsRegion: "us-west-2"
    });

    const message = await client.messages.create({
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{ role: "user", content: "Hello, world" }]
    });
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    // C# Bedrock 客户端使用带区域前缀的模型 ID 进行全局路由
    AnthropicBedrockClient client = new(
        await AnthropicBedrockCredentialsHelper.FromEnv()
        ?? throw new InvalidOperationException("AWS credentials not configured.")
    );

    var response = await client.Messages.Create(new MessageCreateParams
    {
        // 使用 "global." 前缀进行全局跨区域推理
        Model = "global.anthropic.claude-opus-4-6-v1",
        MaxTokens = 256,
        Messages = [new() { Role = Role.User, Content = "Hello, world" }],
    });
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    )
    // ...
    	// 使用默认的 AWS 凭证提供程序链
    	client := anthropic.NewClient(
    		bedrock.WithLoadDefaultConfig(context.Background()),
    	)

    	message, _ := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    		Model:     "global.anthropic.claude-opus-4-6-v1",
    		MaxTokens: 256,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, world")),
    		},
    	})
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.MessageCreateParams;

    void main() {
        // 使用默认的 AWS 凭证提供程序链
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        var message = client
            .messages()
            .create(
                MessageCreateParams.builder()
                    .model("global.anthropic.claude-opus-4-6-v1")
                    .maxTokens(256)
                    .addUserMessage("Hello, world")
                    .build()
            );
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::fromEnvironment();

    $message = $client->messages->create(
        maxTokens: 256,
        messages: [
            ['role' => 'user', 'content' => 'Hello, world']
        ],
        model: 'global.anthropic.claude-opus-4-6-v1',
    );
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    # 默认凭证从 AWS_REGION 环境变量解析区域
    client = Anthropic::BedrockClient.new

    message = client.messages.create(
      # 使用 "global." 前缀进行全局跨区域推理
      model: "global.anthropic.claude-opus-4-6-v1",
      max_tokens: 256,
      messages: [{role: "user", content: "Hello, world"}]
    )
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = bedrock::ClientBuilder::from_env()
            .region("us-west-2")
            // 编号为 4.6 或更低的模型必需
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        let model = "global.anthropic.claude-opus-4-6-v1";
        let question = MessageParam::user("Hello, world");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(256)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        Ok(())
    }
    ```
  </Tab>
</Tabs>

**使用区域端点（CRIS）：**

要使用区域端点，请将 `global.` 前缀替换为[您的模型支持的区域前缀](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#api-model-ids)，例如 `us.`。将请求发送到该前缀覆盖的 AWS 区域，例如 `us.` 对应 `us-west-2`，`au.` 对应 `ap-southeast-2`：

<Tabs>
  <Tab title="cURL">
    要设置凭证变量，请参阅[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests)。

    ```bash
    curl https://bedrock-runtime.us-west-2.amazonaws.com/model/us.anthropic.claude-opus-5-6/invoke \
      --aws-sigv4 "aws:amz:us-west-2:bedrock" \
      -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
      -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
      -H "content-type: application/json" \
      -d '{
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": "Hello, world"}]
      }'
    ```
  </Tab>

  <Tab title="CLI">
    有关需要保持未设置的设置以及需要使用较早 API 版本的模型，请参阅[发送请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#making-requests)。

    ```bash
    ANTHROPIC_BEDROCK_REGION=us-west-2 ant messages create \
      --model us.anthropic.claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello, world"}'
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock(aws_region="us-west-2")

    # 使用美国区域端点（CRIS）
    message = client.messages.create(
        model="us.anthropic.claude-opus-4-6-v1",  # Regional prefix
        max_tokens=256,
        messages=[{"role": "user", "content": "Hello, world"}],
    )
    ```
  </Tab>

  <Tab title="TypeScript">
    ```typescript
    import AnthropicBedrock from "@anthropic-ai/bedrock-sdk";

    const client = new AnthropicBedrock({
      awsRegion: "us-west-2"
    });

    // 使用美国区域端点（CRIS）
    const message = await client.messages.create({
      model: "us.anthropic.claude-opus-4-6-v1", // Regional prefix
      max_tokens: 256,
      messages: [{ role: "user", content: "Hello, world" }]
    });
    ```
  </Tab>

  <Tab title="C#">
    ```csharp
    using Anthropic.Bedrock;
    using Anthropic.Models.Messages;

    // 默认凭证从 AWS_REGION 环境变量解析区域
    AnthropicBedrockClient client = new(
        await AnthropicBedrockCredentialsHelper.FromEnv()
        ?? throw new InvalidOperationException("AWS credentials not configured.")
    );

    // 使用美国区域端点（CRIS）
    var response = await client.Messages.Create(new MessageCreateParams
    {
        Model = "us.anthropic.claude-opus-4-6-v1", // Regional prefix
        MaxTokens = 256,
        Messages = [new() { Role = Role.User, Content = "Hello, world" }],
    });
    ```
  </Tab>

  <Tab title="Go">
    ```go
    import (
    	"context"

    	"github.com/anthropics/anthropic-sdk-go"
    	"github.com/anthropics/anthropic-sdk-go/bedrock"
    )
    // ...
    	// 使用默认的 AWS 凭证提供程序链
    	client := anthropic.NewClient(
    		bedrock.WithLoadDefaultConfig(context.Background()),
    	)

    	// 使用美国区域端点（CRIS）
    	message, _ := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    		Model:     "us.anthropic.claude-opus-4-6-v1", // Regional prefix
    		MaxTokens: 256,
    		Messages: []anthropic.MessageParam{
    			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, world")),
    		},
    	})
    ```
  </Tab>

  <Tab title="Java">
    ```java
    import com.anthropic.bedrock.backends.BedrockBackend;
    import com.anthropic.client.AnthropicClient;
    import com.anthropic.client.okhttp.AnthropicOkHttpClient;
    import com.anthropic.models.messages.MessageCreateParams;

    void main() {
        // 使用默认的 AWS 凭证提供程序链
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .backend(BedrockBackend.fromEnv())
            .build();

        // 使用美国区域端点（CRIS）
        var message = client
            .messages()
            .create(
                MessageCreateParams.builder()
                    .model("us.anthropic.claude-opus-4-6-v1") // Regional prefix
                    .maxTokens(256)
                    .addUserMessage("Hello, world")
                    .build()
            );
    }
    ```
  </Tab>

  <Tab title="PHP">
    ```php
    <?php

    use Anthropic\Bedrock;

    $client = Bedrock\Client::fromEnvironment();

    $message = $client->messages->create(
        maxTokens: 256,
        messages: [
            ['role' => 'user', 'content' => 'Hello, world']
        ],
        model: 'us.anthropic.claude-opus-4-6-v1',
    );
    ```
  </Tab>

  <Tab title="Ruby">
    ```ruby
    require "anthropic"

    # 使用美国区域端点 (CRIS)
    client = Anthropic::BedrockClient.new(aws_region: "us-west-2")

    message = client.messages.create(
      model: "us.anthropic.claude-opus-4-6-v1", # Regional prefix
      max_tokens: 256,
      messages: [{role: "user", content: "Hello, world"}]
    )
    ```
  </Tab>

  <Tab title="Rust">
    ```rust
    use anthropic::{
        platforms::bedrock,
        types::messages::{MessageCreateParams, MessageParam},
    };

    #[tokio::main]
    async fn main() -> anthropic::Result<()> {
        let client = bedrock::ClientBuilder::from_env()
            .region("us-west-2")
            // 编号为 4.6 或更低的模型必需
            .default_header("anthropic-version", "bedrock-2023-05-31")
            .build()?;

        // 使用美国区域端点（CRIS）
        let model = "us.anthropic.claude-opus-4-6-v1"; // Regional prefix
        let question = MessageParam::user("Hello, world");
        let params = MessageCreateParams::builder()
            .model(model)
            .max_tokens(256)
            .messages([question])
            .build();
        let message = client.messages().create(params).await?;
        Ok(())
    }
    ```
  </Tab>
</Tabs>

## 其他资源

* **Bedrock 定价：** [Amazon Bedrock 定价页面](https://aws.amazon.com/bedrock/pricing/)
* **AWS 定价文档：** [Bedrock 定价指南](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-pricing.html)
* **AWS 博客文章：** [在 Amazon Bedrock 中推出 Claude Sonnet 4.5](https://aws.amazon.com/blogs/aws/introducing-claude-sonnet-4-5-in-amazon-bedrock-anthropics-most-intelligent-model-best-for-coding-and-complex-agents/)
* **Anthropic 定价详情：** [云平台定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#cloud-platform-pricing)
