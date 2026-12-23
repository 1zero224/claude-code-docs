---
title: 在云平台上使用用户配置文件
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms
description: 在提供 Claude 的各个云平台上，应在何处创建用户配置文件、需要先关联什么，以及如何发送用户配置文件 ID。
---

如果您通过云平台使用 Claude，用户配置文件的设置方式取决于该平台。平台决定了由哪个组织持有您的用户配置文件、您需要先将什么关联到该组织，以及每个请求在何处携带用户配置文件的 ID。要了解用户配置文件的作用以及您是否需要它们，请参阅[用户配置文件的工作原理](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/how-user-profiles-work)。要了解为谁创建用户配置文件以及如何创建用户配置文件，请参阅[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)。

要让 Claude Code 将用户配置文件添加到您的代码中，请参阅[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)中的 `/claude-api user-profiles` 子命令。它编写的代码会将每个用户配置文件 ID 放在本页所述的位置，但该子命令不会为您关联账户、项目或组织。

## 哪个组织持有您的用户配置文件

在 Amazon Bedrock、Claude Models on Google Cloud (Google managed) 和 Microsoft Foundry 上，您需要在另一个平台上的 Anthropic 组织中创建用户配置文件。该平台通常是 Claude API。该组织的凭据仅用于管理用户配置文件，您发送给 Claude 的请求仍使用您云平台的凭据。每个平台的章节都会说明哪些组织可用。

在这三个平台上，如果您还在 Claude API 上为终端客户提供服务，请在 Claude API 上为他们提供服务的组织中创建所有用户配置文件。不要为每个平台新建组织来创建用户配置文件。如果您有单独的用于您自己使用量的组织，也请勿在其中创建用户配置文件。这样，每个终端客户在 Claude API 和这些平台上都只有一个用户配置文件和一个 ID。

在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，两种[访问类型](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile)均可使用：`application` 或 `passthrough`。

在将任何内容关联到组织之前，请谨慎选择该组织，因为您无法自行取消关联账户或项目。有关关联的限制，请参阅[如果您需要迁移或添加关联](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#if-you-need-to-move-or-add-a-link)。

如果您为终端客户提供零数据保留（ZDR），请在关联任何内容之前，与您的 Anthropic 客户团队一起[规划如何分隔流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。

## 如果您使用 Amazon Bedrock

* **在何处创建用户配置文件：** 在 Claude API 上的组织中，除非您[改为在 Claude Platform on AWS 上创建它们](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#if-you-create-profiles-on-claude-platform-on-aws)。
* **需要先关联什么：** 每个向 Amazon Bedrock 发送用户配置文件 ID 的 AWS 账户。请将每个账户关联到您用于创建用户配置文件的组织。如果您希望为某个账户启用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview) 或 ZDR，请始终从 AWS 发起该账户的关联。请向您的 Anthropic 客户团队咨询具体方法。有关 ZDR，请参阅[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr)。对于其他任何账户，请[从 Verification Portal 关联该账户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project)。然后，告知您的客户团队您关联了哪些账户。
* **ID 放在哪里：** [放在请求体中](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#send-the-id-on-amazon-bedrock)，用于[可以携带该 ID 的请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#amazon-bedrock-models)。

### 可以携带用户配置文件 ID 的请求

用户配置文件适用于 [Amazon Bedrock 中的 Claude（`bedrock-mantle`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock)。在 [Amazon Bedrock 上的 Claude（`bedrock-runtime`）](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)上，用户配置文件适用于 Messages API、`InvokeModel` 和 `Converse`，包括流式传输。

除 Claude Opus 4.1 外，所有模型都接受用户配置文件 ID。对于该模型的请求，请不要包含该 ID，因为携带该 ID 的请求可能会以 `400` 失败。批量推理作业中也请不要包含该 ID。不带 ID 的请求不会归属到任何终端客户。

### 在请求体中发送 ID

Amazon Bedrock 不会读取 `anthropic-user-profile-id` 标头，因此仅在标头中携带 ID 的请求不会被归属。请勿依赖错误来发现这一问题。用于 Claude API 的 SDK 客户端会将 ID 放在标头中，因此请勿在此使用该客户端。

请在顶层 `user_profile_id` 字段中发送 ID。[最新的 `bedrock-mantle` SDK 客户端](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#install-an-sdk)会为您将其放在该位置：

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://bedrock-mantle.us-east-1.api.aws/anthropic/v1/messages \
    --aws-sigv4 "aws:amz:us-east-1:bedrock-mantle" \
    -u "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "content-type: application/json" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "anthropic.claude-opus-5-5",
      "max_tokens": 1024,
      "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      "messages": [{"role": "user", "content": "Hello, Claude"}]
    }'
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI 不会为 `bedrock-mantle` 端点的请求签名。请使用 cURL 或 SDK。
  </CodeGroupItem>

  ```python Python
  from anthropic import AnthropicBedrockMantle

  client = AnthropicBedrockMantle(aws_region="us-east-1")

  message = client.messages.create(
      model="anthropic.claude-opus-5-5",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello, Claude"}],
      user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
  )

  print(message)
  ```

  ```typescript TypeScript
  import { AnthropicBedrockMantle } from "@anthropic-ai/bedrock-sdk";

  const client = new AnthropicBedrockMantle({ awsRegion: "us-east-1" });

  const message = await client.messages.create({
    model: "anthropic.claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9"
  });

  console.log(message);
  ```

  ```csharp C#
  using Anthropic.Bedrock;
  using Anthropic.Models.Messages;

  var client = new AnthropicBedrockMantleClient(new() { AwsRegion = "us-east-1" });

  var message = await client.Messages.Create(new()
  {
      Model = "anthropic.claude-opus-5-5",
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello, Claude" }],
      UserProfileID = "uprof_011CZkZCu8hGbp5mYRQgUmz9",
  });

  Console.WriteLine(message);
  ```

  ```go Go
  import (
  	"context"
  	"fmt"
  	"log"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/bedrock"
  )

  func main() {
  	client, err := bedrock.NewMantleClient(
  		context.Background(),
  		bedrock.MantleClientConfig{AWSRegion: "us-east-1"},
  	)
  	if err != nil {
  		log.Fatal(err)
  	}

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     "anthropic.claude-opus-5-5",
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello, Claude")),
  		},
  		UserProfileID: anthropic.String("uprof_011CZkZCu8hGbp5mYRQgUmz9"),
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	fmt.Println(message.RawJSON())
  }
  ```

  ```java Java
  import com.anthropic.bedrock.backends.BedrockMantleBackend;
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.models.messages.MessageCreateParams;
  import software.amazon.awssdk.regions.Region;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(BedrockMantleBackend.builder()
              .region(Region.US_EAST_1)
              .fromEnv()
              .build())
          .build();

      var params = MessageCreateParams.builder()
          .model("anthropic.claude-opus-5-5")
          .maxTokens(1024L)
          .addUserMessage("Hello, Claude")
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .build();
      var message = client.messages().create(params);

      IO.println(message);
  }
  ```

  ```php PHP
  use Anthropic\Bedrock\MantleClient;

  $client = new MantleClient(awsRegion: 'us-east-1');

  $message = $client->messages->create(
      model: 'anthropic.claude-opus-5-5',
      maxTokens: 1024,
      messages: [['role' => 'user', 'content' => 'Hello, Claude']],
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
  );

  echo json_encode($message, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::BedrockMantleClient.new(aws_region: "us-east-1")

  message = client.messages.create(
    model: "anthropic.claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello, Claude" }],
    user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9"
  )

  puts message
  ```

  ```rust Rust
  use anthropic::{
      platforms::bedrock_mantle,
      types::messages::{MessageCreateParams, MessageParam},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = bedrock_mantle::ClientBuilder::from_env()
          .region("us-east-1")
          .build()?;

      let question = MessageParam::user("Hello, Claude");
      let params = MessageCreateParams::builder()
          .model("anthropic.claude-opus-5-5")
          .max_tokens(1024)
          .messages([question])
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .build();
      let message = client.messages().create(&params).await?;

      println!("{message:#?}");
      Ok(())
  }
  ```
</CodeGroup>

如果您以其他方式调用 Amazon Bedrock，请按如下方式发送 ID：

* **用于 `bedrock-runtime` 的 SDK 客户端：** 来自同一 [Amazon Bedrock SDK 包](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-amazon-bedrock#install-an-sdk)的最新版本 `AnthropicBedrock` (csharp: `AnthropicBedrockClient`; go: `bedrock.WithLoadDefaultConfig()`; java: `BedrockBackend`; php: `Bedrock\Client`; ruby: `Anthropic::BedrockClient`; rust: `bedrock::Client`) 以相同的方式接受 ID。在升级之前，请检查[哪些模型需要较早的 SDK 版本](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy)。除非您[自行添加 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#if-you-use-an-earlier-sdk-on-bedrock-runtime)，否则较早的版本会使请求无法被归属。
* **`InvokeModel`：** 将 `user_profile_id` 放在请求体的顶层。
* **`Converse`：** 将 `user_profile_id` 放在请求体的 `additionalModelRequestFields` 对象中。

## 如果您使用 Claude Platform on AWS

* **在何处创建用户配置文件：** 在您于 [Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws) 上的组织中，使用该平台的基础 URL 和身份验证方式。调用主体需要具有[用户配置文件 IAM 操作](https://platform.claude.com/docs/zh-CN/api/claude-platform-on-aws-iam-actions#user-profiles)权限。
* **需要先关联什么：** 如果您在此组织中创建用户配置文件，则无需关联任何内容。如果用户配置文件由其他组织创建，请参阅[如果请求返回 `400`](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400)。
* **ID 放在哪里：** 放在 `anthropic-user-profile-id` 标头中，该标头由 SDK 的[用户配置文件参数](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#attribute-each-request)设置。
* **限制和封禁：** 执行措施字段并非总会报告它们。有关这些字段显示什么内容，请参阅[在 Claude Platform on AWS 上管理用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#if-you-use-claude-platform-on-aws)。
* **面向终端客户的 ZDR：** 您需要在 Verification Portal 中接受 **Platform Zero Data Retention terms**（平台零数据保留条款）。请参阅[如何在您的平台上打开该门户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)。

## 如果您使用 Claude Models on Google Cloud (Anthropic managed)

* **在何处创建用户配置文件：** 在您于 [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed) 上的组织中。请使用 Google Cloud 凭据而不是 API 密钥进行身份验证。请使用[适用于 Claude Models on Google Cloud (Anthropic managed) 的 SDK 客户端](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#install-an-sdk)的最新版本或[组织级基础 URL](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests)。
* **需要先关联什么：** 如果您在此组织中创建用户配置文件，则无需关联任何内容。如果用户配置文件由其他组织创建，请参阅[如果请求返回 `400`](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400)。
* **ID 放在哪里：** 放在 `anthropic-user-profile-id` 标头中，该标头由 SDK 的[用户配置文件参数](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#attribute-each-request)设置。
* **面向终端客户的 ZDR：** 您需要在 Verification Portal 中接受 **Platform Zero Data Retention terms**（平台零数据保留条款）。请参阅[如何在您的平台上打开该门户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)。

## 如果您使用 Claude Models on Google Cloud (Google managed)

* **在何处创建用户配置文件：** 在 Claude API 上的组织中，除非您[改为在 Claude Platform on AWS 上创建它们](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#if-you-create-profiles-on-claude-platform-on-aws)。
* **需要先关联什么：** 每个向 Claude Models on Google Cloud (Google managed) 发送用户配置文件 ID 的 Google Cloud 项目。如果您提供 ZDR，请在为不符合条件的终端客户关联项目之前，参阅[将 Google Cloud 项目排除在 ZDR 之外](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project)。请将[每个项目关联](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project)到您用于创建用户配置文件的组织。然后，告知您的 Anthropic 客户团队您关联了哪些项目。
* **ID 放在哪里：** 放在 `anthropic-user-profile-id` 标头中，而不是请求体中。

使用 SDK 时，请使用[适用于 Claude Models on Google Cloud (Google managed) 的 SDK 客户端](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/google-managed#install-an-sdk-for-accessing-vertex-ai)的最新版本，您可以通过 `AnthropicVertex` (csharp: `AnthropicVertexClient`; go: `vertex.WithGoogleAuth()`; java: `VertexBackend`; php: `Anthropic\Vertex\Client`; ruby: `Anthropic::VertexClient`; rust: `vertex::Client`) 创建它。在其[用户配置文件参数](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#attribute-each-request)中传入 ID，客户端会发送该标头。

新的用户配置文件可能需要一分钟或更长时间才能同步到 Claude Models on Google Cloud (Google managed)，因此请在终端客户注册时创建它，而不是在其首次请求之前才创建。

## 如果您使用 Microsoft Foundry

以下详细信息适用于[托管在 Anthropic 上](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)的 [Microsoft Foundry 中的 Claude](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry) 部署。如果您的部署托管在 Azure 上，请在发送用户配置文件 ID 之前联系您的 Anthropic 客户团队。

* **在何处创建用户配置文件：** 在 Claude API 上的组织中。`/v1/user_profiles` 端点在 Microsoft Foundry 上不可用。
* **需要先关联什么：** 持有您 Foundry 资源的组织。如需关联该组织，请将您 Foundry 资源的 Azure 租户 ID 以及您用于创建用户配置文件的组织的 ID 发送给您的 Anthropic 客户团队。然后，等待他们确认关联。
* **ID 放在哪里：** 关联建立后，放在 `anthropic-user-profile-id` 标头中。在此之前，携带您 Claude API 组织中用户配置文件 ID 的请求会返回 `400`。

## 规则和特殊情况

### 如果您在 Claude Platform on AWS 上为其他平台创建用户配置文件

在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，您可以在 Claude Platform on AWS 上的组织中创建用户配置文件，而不是在 Claude API 上的组织中创建。但是，Claude Platform on AWS 上的用户配置文件[并非总会报告限制或封禁](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#claude-platform-on-aws)。

### 如果您在 `bedrock-runtime` 上使用较早的 SDK

如果您使用了[安装用于访问 Bedrock 的 SDK](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-on-amazon-bedrock-legacy#install-an-sdk-for-accessing-bedrock) 中的命令，您使用的可能是较早的版本。使用该版本时，请通过 `extra_body` (ruby: `request_options: {extra_body: {...}}`; typescript: `body`; php: `extraBodyParams`; java: `.putAdditionalBodyProperty()`; go: `option.WithJSONSet()`; csharp: `MessageCreateParams.FromRawUnchecked()`; rust: `.extra_field()`) 自行将 `user_profile_id` 添加到请求体中。请保持请求体的其余部分不变，因为 SDK 会根据请求体中的 `model` 以及（如果您使用流式传输）`stream: true` 构建 URL。在 TypeScript 和 C# SDK 中，该选项会替换整个请求体，因此请将请求的每个字段连同 `user_profile_id` 一起包含在内。

### 如果您需要迁移或添加关联

Verification Portal 会拒绝已关联到其他组织的账户或项目，并且会限制您可以关联的数量。如需迁移某个账户或项目，或关联更多账户或项目，请联系您的 Anthropic 客户团队。

### 各平台如何检查 ID

某些平台会对每个请求检查该 ID。有关是哪些平台以及它们返回什么，请参阅[如果请求返回 `400`](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#if-a-request-returns-a-400)。

Claude Models on Google Cloud (Google managed) 会以 `400` 拒绝格式错误的 ID。Amazon Bedrock 在[可以携带用户配置文件 ID 的请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#amazon-bedrock-models)上也是如此。对于存在未解除的[限制或封禁](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile)的用户配置文件，这两个平台都可能拒绝其请求。在这两个平台上，成功的响应并不能确认该 ID 与您的某个用户配置文件匹配。请仅发送您所创建的用户配置文件的 ID，并且仅从您已关联的账户和项目发送。
