---
title: Microsoft Foundry 中的 Claude
url: https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry
description: 通过 Microsoft Foundry 使用 Azure 原生端点和身份验证访问 Claude 模型。
---

本指南介绍如何在 Microsoft Foundry 中设置 Claude 并对其进行 API 调用。您可以使用 Anthropic 的客户端 SDK 之一或直接 HTTP 请求。当您在 Microsoft Foundry 中访问 Claude 时，您将通过 Azure Marketplace 支付 Claude 的使用费用。[API 模型 ID 和部署](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments)中列出了可用的模型。[1M 令牌的 context window（上下文窗口）](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows)等功能也可供使用。您通过 Azure 订阅管理成本。

Claude 在 Foundry 资源中以 Global Standard 和 US Data Zone Standard 部署类型提供，通过 Azure Marketplace 以 Claude Consumption Units 计费。详情请访问 [Microsoft Foundry 中的 Claude 定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#claude-in-microsoft-foundry-pricing)。

## 托管选项

Microsoft Foundry 中的 Claude 模型提供两种托管选项。您在配置部署时选择托管选项。

|  | 托管在 Azure 上 | 托管在 Anthropic 上 |
| ----- | ----- | ----- |
| 推理运行位置 | 在 Azure 基础设施上运行的由 Anthropic 运营的服务 | 在 Anthropic 基础设施上运行的由 Anthropic 运营的服务 |
| 模型可用性 | [部分 Opus、Sonnet 和 Haiku 模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments) | [Microsoft Foundry 上提供的所有 Claude 模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments) |
| 部署类型 | Global Standard、US Data Zone Standard | Global Standard |
| 推荐用于 | 大多数工作负载 | 需要[仅托管在 Anthropic 上的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments)或[仅在托管于 Anthropic 时可用的功能](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#additional-features-not-supported-when-hosted-on-azure)的工作负载 |

对于托管在 Azure 上的部署，Anthropic 在 Azure 基础设施上处理提示和补全内容，并将保留的内容存储在那里。保留的内容包括被 Anthropic 安全系统标记、供 Anthropic 审查的内容。不包含提示或补全内容的运营数据存储在 Anthropic 位于 Azure 之外的系统上。示例包括安全分类器分数、标识符以及使用和计费数据。

<Note>
  Anthropic 担任 Microsoft 的独立处理方。通过 Microsoft Foundry 使用 Claude 的客户须遵守 Anthropic 的[数据使用条款](https://www.anthropic.com/legal)。Anthropic 提供其安全和数据承诺。
</Note>

如果您有数据保留或 HIPAA 要求，请在发送数据之前参阅 [Microsoft Foundry 中 Claude 的数据处理](https://platform.claude.com/docs/zh-CN/manage-claude/microsoft-foundry-data-handling)。

## 前提条件

开始之前，请确保您具备：

* 一个有效的 Azure 订阅
* 对 [Foundry 门户](https://ai.azure.com/)的访问权限
* 针对您在[预配](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#provisioning)中创建的 Foundry 资源的 Azure “role-based access control”（基于角色的访问控制），即 RBAC 角色，例如 **Foundry User** 或 **Cognitive Services User**
* 可选：[Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)，用于通过 `az account get-access-token` 获取 [Microsoft Entra ID](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#microsoft-entra-authentication) 令牌

## 安装 SDK

Anthropic 的[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview) 通过特定于平台的包或客户端类支持 Foundry。本页面上的示例还展示了使用 cURL 和 `ant` CLI 发送的请求。要设置 CLI，请参阅 [CLI 快速入门](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart)。

<Tabs>
  <Tab title="Python">
    ```bash
    pip install -U "anthropic"

    # 如需使用 Entra ID 身份验证，还需安装 Azure Identity 库
    pip install azure-identity
    ```
  </Tab>

  <Tab title="TypeScript">
    ```bash
    npm install @anthropic-ai/foundry-sdk

    # 如需使用 Entra ID 身份验证，还需安装 Azure Identity 库
    npm install @azure/identity
    ```
  </Tab>

  <Tab title="C#">
    ```bash
    dotnet add package Anthropic.Foundry
    ```
  </Tab>

  <Tab title="Go">
    ```bash
    go get github.com/anthropics/anthropic-sdk-go/v2/foundry

    # 如需使用 Entra ID 身份验证，还需安装 Azure Identity 库
    go get github.com/Azure/azure-sdk-for-go/sdk/azidentity
    ```
  </Tab>

  <Tab title="Java">
    <Tabs>
      <Tab title="Gradle">
        ```kotlin
        implementation("com.anthropic:anthropic-java:3.27.0")
        implementation("com.anthropic:anthropic-java-foundry:3.27.0")
        ```
      </Tab>

      <Tab title="Maven">
        ```xml
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java</artifactId>
            <version>3.27.0</version>
        </dependency>
        <dependency>
            <groupId>com.anthropic</groupId>
            <artifactId>anthropic-java-foundry</artifactId>
            <version>3.27.0</version>
        </dependency>
        ```
      </Tab>
    </Tabs>

    如需使用 Entra ID 身份验证，还需将 Azure Identity 库（`com.azure:azure-identity`）添加到您的构建中，并使用 [Maven Central](https://central.sonatype.com/artifact/com.azure/azure-identity) 上的最新版本。
  </Tab>

  <Tab title="PHP">
    ```bash
    composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
    ```
  </Tab>

  <Tab title="Ruby">
    ```bash
    bundle add anthropic
    ```

    如需使用 Entra ID 身份验证，您需要向客户端传入一个令牌提供程序。[Microsoft Entra 身份验证](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#microsoft-entra-authentication)中的提供程序从 [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) 获取令牌，因此请安装 Azure CLI 以使用该提供程序。
  </Tab>

  <Tab title="Rust">
    ```bash
    cargo add anthropic --features foundry
    cargo add tokio --features macros,rt-multi-thread

    # 如需使用 Entra ID 身份验证，还需安装 Azure Identity 库和 anyhow
    cargo add anyhow azure_core azure_identity
    ```
  </Tab>
</Tabs>

## 预配

Foundry 使用两级层次结构：**资源**包含您的安全和计费配置，而**部署**是您通过 API 调用的模型实例。您首先需要创建一个 Foundry 资源，然后在其中创建一个或多个 Claude 部署。

### 预配 Foundry 资源

要预配您的资源：

1. 导航到 [Foundry 门户](https://ai.azure.com/)。
2. 在[您的模型可用的 Azure 区域](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude)中创建或选择 Foundry 资源。您可以按照 Microsoft 的[创建 Foundry 资源的说明](https://learn.microsoft.com/en-us/azure/ai-services/multi-service-resource?pivots=azportal)操作，或者[创建 Foundry 项目](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects)，这会为您创建一个资源。
3. 记下您的资源名称，即 API 端点（例如 `https://{resource}.services.ai.azure.com/anthropic/v1/*`）中的 `{resource}`。

要限制网络访问，您可以[将资源添加到专用网络](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link)（Azure Virtual Network）。

### 创建 Foundry 部署

创建资源后，部署 Claude 模型以使其可用于 API 调用。

在部署 Claude Opus 5.6 之前，请查看其[数据保留要求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#models-that-require-data-retention)。该模型仅[托管在 Anthropic 上](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)。如果您需要 Azure 托管或 US Data Zone 部署，请选择[托管在 Azure 上的模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments)。

要在新版 Foundry 门户（**New Foundry** 开关处于开启状态）中部署模型，请按照以下步骤操作：

1. 登录 Foundry 门户。在门户主页上，选择右上方导航中的 **Discover**，然后选择左侧窗格中的 **Models** 以打开模型目录。

2. 搜索并选择一个 Claude 模型（例如 `claude-opus-5-6`）。无论模型支持多少种托管选项，每个模型在目录中只出现一次。

3. 在模型卡片上，选择 **Deploy**，然后选择 **Custom settings** 以打开部署设置窗格。如果您改为选择 **Default settings**，对于同时提供两种托管选项的模型，部署将自动配置为托管于 Azure。

4. 在您的第一个 Claude 部署中，查看 Azure Marketplace 条款，选择一个行业，然后选择 **Agree and Proceed** 以接受条款并订阅 Azure Marketplace 产品。

5. 配置部署：

   * **Deployment name：** 默认为模型 ID，但您可以自定义（例如 `my-claude-deployment`）。部署名称在创建后无法更改。
   * **Model version：** 此设置决定[托管选项](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#hosting-options)。展开 **Model version settings**，打开 **Model version** 下拉菜单，然后选择标有您所需托管选项的版本。
   * **Region scope：** 选择 **Global**；如果部署托管在 Azure 上，也可以选择 **Data Zone**。**Data Zone** 会创建 US Data Zone Standard 部署，将推理保留在美国境内。有关定价，请参阅[推理地理位置](https://platform.claude.com/docs/zh-CN/about-claude/pricing#foundry-inference-geography)。

6. 选择 **Deploy** 并等待预配完成。

7. 部署完成后，选择右上方导航中的 **Build**，然后选择左侧窗格中的 **Models**，并打开您的部署。**Details** 选项卡会显示 **Target URI**（您的端点 URL）和 **Key**（您的 API 密钥）。

如果 **New Foundry** 开关处于关闭状态，则您使用的是经典门户布局。在该布局中，打开左侧窗格中的 **Model catalog** 以查找和部署模型，并打开 **Models + endpoints**（位于 **My assets** 下）以查看您的部署及其端点详细信息。

<Note>
  您选择的部署名称将成为您在 API 请求的 `model` 参数中传递的值。您可以使用不同名称创建同一模型的多个部署，以管理不同的配置或 rate limit（速率限制）。
</Note>

## 身份验证

Microsoft Foundry 中的 Claude 支持两种身份验证方法：API 密钥和 Entra ID 令牌。两种方法都使用格式为 `https://{resource}.services.ai.azure.com/anthropic/v1/*` 的端点。对于 [Claude Mythos 模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments)，请使用 [Entra ID 令牌](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#microsoft-entra-authentication)。

### API 密钥身份验证

预配 Foundry Claude 资源后，您可以从 Foundry 门户获取 API 密钥：

1. 在 Foundry 门户中，选择右上方导航中的 **Build**，然后选择左侧窗格中的 **Models**。
2. 打开您的 Claude 部署并选择 **Details** 选项卡。
3. 复制 **Key** 值（并记下端点的 **Target URI**）。
4. 在请求中使用 `api-key` 或 `x-api-key` 标头，或将其提供给 SDK。

SDK 的 Foundry 客户端需要 API 密钥以及资源名称或基础 URL，如果定义了以下环境变量，它会自动读取这些变量：

* `ANTHROPIC_FOUNDRY_API_KEY` - 您的 API 密钥
* `ANTHROPIC_FOUNDRY_RESOURCE` - 您的资源名称（例如 `example-resource`）
* `ANTHROPIC_FOUNDRY_BASE_URL` - 资源名称的替代项，适用于除 C# 之外的所有 SDK：完整的基础 URL（例如 `https://example-resource.services.ai.azure.com/anthropic/`）

<Note>
  `resource` 和 `base_url` 参数是互斥的。请提供资源名称（SDK 使用它将 URL 构造为 `https://{resource}.services.ai.azure.com/anthropic/`）或直接提供完整的基础 URL。
</Note>

以下示例使用 API 密钥进行身份验证。请将所有 `{resource}` 或 `example-resource` 替换为您的资源名称。如果您选择了自定义部署名称，请使用该名称代替模型 ID。

<CodeGroup>
  ```bash cURL
  curl https://{resource}.services.ai.azure.com/anthropic/v1/messages \
    -H "content-type: application/json" \
    -H "api-key: YOUR_AZURE_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello!"}
      ]
    }'
  ```

  ```bash CLI
  # ant 会读取 ANTHROPIC_API_KEY
  export ANTHROPIC_API_KEY="YOUR_AZURE_API_KEY"

  ant messages create \
    --base-url https://example-resource.services.ai.azure.com/anthropic \
    --model claude-opus-5-6 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello!"}'
  ```

  ```python Python
  import os
  from anthropic import AnthropicFoundry

  client = AnthropicFoundry(
      api_key=os.environ.get("ANTHROPIC_FOUNDRY_API_KEY"),
      resource="example-resource",  # your resource name
  )

  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello!"}],
  )
  print(message.content)
  ```

  ```typescript TypeScript
  import AnthropicFoundry from "@anthropic-ai/foundry-sdk";

  const client = new AnthropicFoundry({
    apiKey: process.env.ANTHROPIC_FOUNDRY_API_KEY,
    resource: "example-resource" // your resource name
  });

  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  });
  console.log(message.content);
  ```

  ```csharp C#
  using Anthropic.Foundry;
  using Anthropic.Models.Messages;

  // C# 客户端始终根据资源名称构建基础 URL。
  // 它不会读取 ANTHROPIC_FOUNDRY_BASE_URL。
  var client = new AnthropicFoundryClient(
      new AnthropicFoundryApiKeyCredentials(
          Environment.GetEnvironmentVariable("ANTHROPIC_FOUNDRY_API_KEY")!,
          "example-resource"
      )
  );

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = "claude-opus-5-6",
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello!" }],
  });

  Console.WriteLine(
      string.Join("", response.Content
          .Select(block => block.Value)
          .OfType<TextBlock>()
          .Select(textBlock => textBlock.Text)));
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"
  	"os"

  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/foundry"
  )

  func main() {
  	client, err := foundry.NewClient(foundry.ClientConfig{
  		APIKey:   os.Getenv("ANTHROPIC_FOUNDRY_API_KEY"),
  		Resource: "example-resource", // your resource name
  	})
  	if err != nil {
  		panic(err)
  	}

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     "claude-opus-5-6",
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
  		},
  	})
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(message.Content)
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.foundry.backends.FoundryBackend;
  import com.anthropic.models.messages.MessageCreateParams;

  void main() {
      // 需要环境变量：ANTHROPIC_FOUNDRY_API_KEY、ANTHROPIC_FOUNDRY_RESOURCE
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(FoundryBackend.fromEnv())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model("claude-opus-5-6")
          .maxTokens(1024)
          .addUserMessage("Hello!")
          .build();

      client.messages().create(params).content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Foundry;

  $client = Foundry\Client::withCredentials(
      apiKey: getenv('ANTHROPIC_FOUNDRY_API_KEY'),
      baseUrl: 'https://example-resource.services.ai.azure.com/anthropic',
  );

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'Hello!']
      ],
      model: 'claude-opus-5-6',
  );
  echo array_find($message->content, fn ($block) => $block->type === 'text')->text;
  ```

  ```ruby Ruby
  require "anthropic"

  client = Anthropic::FoundryClient.new(
    api_key: ENV.fetch("ANTHROPIC_FOUNDRY_API_KEY"),
    resource: "example-resource" # your resource name
  )

  message = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello!"}]
  )

  message.content.grep(Anthropic::Models::TextBlock).each { |block| puts block.text }
  ```

  ```rust Rust
  use anthropic::{
      platforms::foundry,
      types::messages::{MessageCreateParams, MessageParam},
  };

  // 从 ANTHROPIC_FOUNDRY_API_KEY 读取 API 密钥
  let client = foundry::ClientBuilder::from_env()
      .resource("example-resource") // your resource name
      .build()?;

  let question = MessageParam::user("Hello!");
  let params = MessageCreateParams::new("claude-opus-5-6", [question], 1024);
  let message = client.messages().create(params).await?;
  println!("{}", message.text());
  ```
</CodeGroup>

<Warning>
  请妥善保管您的 API 密钥。切勿将其提交到版本控制系统或公开分享。任何能够访问您 API 密钥的人都可以通过您的 Foundry 资源向 Claude 发出请求。
</Warning>

### Microsoft Entra 身份验证

Entra ID 身份验证让您可以使用 Azure RBAC 管理访问权限、与组织的身份管理集成，并避免手动处理 API 密钥。要使用 Entra ID 令牌：

1. 为您的 Foundry 资源启用 [Microsoft Entra ID 身份验证](https://learn.microsoft.com/en-us/azure/ai-foundry/model-inference/how-to/configure-entra-id)。
2. 从 Entra ID 获取访问令牌。
3. 在 `Authorization: Bearer {TOKEN}` 标头中使用该令牌。

以下示例使用 Entra ID 令牌进行身份验证。请将所有 `{resource}` 或 `example-resource` 替换为您的资源名称。如果您选择了自定义部署名称，请使用该名称代替模型 ID。

<CodeGroup>
  ```bash cURL
  # 使用 Microsoft Entra ID 令牌发起请求。将 {resource} 替换为您的资源名称
  curl https://{resource}.services.ai.azure.com/anthropic/v1/messages \
    -H "content-type: application/json" \
    -H "Authorization: Bearer $(az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv)" \
    -H "anthropic-version: 2026-10-21" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {"role": "user", "content": "Hello!"}
      ]
    }'
  ```

  ```bash CLI
  # 使用 Microsoft Entra ID 令牌发出请求。请将 {resource} 替换为您的资源名称
  # env -u 会取消设置 ANTHROPIC_API_KEY，否则 CLI 会发送该变量而不是令牌
  env -u ANTHROPIC_API_KEY \
    ANTHROPIC_AUTH_TOKEN="$(az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv)" \
    ant messages create \
      --base-url https://{resource}.services.ai.azure.com/anthropic \
      --model claude-opus-5-6 \
      --max-tokens 1024 \
      --message '{role: user, content: "Hello!"}'
  ```

  ```python Python
  from anthropic import AnthropicFoundry
  from azure.identity import DefaultAzureCredential, get_bearer_token_provider

  # 使用令牌提供程序模式获取 Microsoft Entra ID 令牌
  token_provider = get_bearer_token_provider(
      DefaultAzureCredential(), "https://ai.azure.com/.default"
  )

  # 使用 Entra ID 身份验证创建客户端
  client = AnthropicFoundry(
      resource="example-resource",  # your resource name
      azure_ad_token_provider=token_provider,  # Use token provider for Entra ID auth
  )

  # 发送请求
  message = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[{"role": "user", "content": "Hello!"}],
  )
  print(message.content)
  ```

  ```typescript TypeScript
  import AnthropicFoundry from "@anthropic-ai/foundry-sdk";
  import { DefaultAzureCredential, getBearerTokenProvider } from "@azure/identity";

  // 使用令牌提供程序模式获取 Entra ID 令牌
  const credential = new DefaultAzureCredential();
  const tokenProvider = getBearerTokenProvider(credential, "https://ai.azure.com/.default");

  // 创建使用 Entra ID 身份验证的客户端
  const client = new AnthropicFoundry({
    resource: "example-resource", // your resource name
    azureADTokenProvider: tokenProvider // Use token provider for Entra ID auth
  });

  // 发送请求
  const message = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Hello!" }]
  });
  console.log(message.content);
  ```

  ```csharp C#
  using Anthropic.Foundry;
  using Anthropic.Models.Messages;
  using Azure.Identity;

  var client = new AnthropicFoundryClient(
      new AnthropicFoundryIdentityTokenCredentials(
          new DefaultAzureCredential(),
          "example-resource"
      )
  );

  var response = await client.Messages.Create(new MessageCreateParams
  {
      Model = "claude-opus-5-6",
      MaxTokens = 1024,
      Messages = [new UserMessageParam { Content = "Hello!" }],
  });

  Console.WriteLine(
      string.Join("", response.Content
          .Select(block => block.Value)
          .OfType<TextBlock>()
          .Select(textBlock => textBlock.Text)));
  ```

  ```go Go
  package main

  import (
  	"context"
  	"fmt"

  	"github.com/Azure/azure-sdk-for-go/sdk/azcore/policy"
  	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
  	"github.com/anthropics/anthropic-sdk-go/v2"
  	"github.com/anthropics/anthropic-sdk-go/v2/foundry"
  )

  func main() {
  	credential, err := azidentity.NewDefaultAzureCredential(nil)
  	if err != nil {
  		panic(err)
  	}

  	tokenProvider := func(ctx context.Context) (string, error) {
  		token, err := credential.GetToken(ctx, policy.TokenRequestOptions{
  			Scopes: []string{foundry.EntraIDScope},
  		})
  		return token.Token, err
  	}

  	client, err := foundry.NewClient(foundry.ClientConfig{
  		Resource:             "example-resource", // your resource name
  		AzureADTokenProvider: tokenProvider,
  	})
  	if err != nil {
  		panic(err)
  	}

  	message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
  		Model:     "claude-opus-5-6",
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(anthropic.NewTextBlock("Hello!")),
  		},
  	})
  	if err != nil {
  		panic(err)
  	}
  	fmt.Println(message.Content)
  }
  ```

  ```java Java
  import com.anthropic.client.AnthropicClient;
  import com.anthropic.client.okhttp.AnthropicOkHttpClient;
  import com.anthropic.foundry.backends.FoundryBackend;
  import com.anthropic.models.messages.MessageCreateParams;
  import com.azure.identity.AuthenticationUtil;
  import com.azure.identity.DefaultAzureCredentialBuilder;
  import java.util.function.Supplier;

  void main() {
      Supplier<String> bearerTokenSupplier = AuthenticationUtil.getBearerTokenSupplier(
          new DefaultAzureCredentialBuilder().build(),
          "https://ai.azure.com/.default"
      );

      AnthropicClient client = AnthropicOkHttpClient.builder()
          .backend(FoundryBackend.builder()
              .bearerTokenSupplier(bearerTokenSupplier)
              .resource("example-resource")
              .build())
          .build();

      MessageCreateParams params = MessageCreateParams.builder()
          .model("claude-opus-5-6")
          .maxTokens(1024)
          .addUserMessage("Hello!")
          .build();

      client.messages().create(params).content().stream()
          .flatMap(block -> block.text().stream())
          .forEach(textBlock -> IO.println(textBlock.text()));
  }
  ```

  ```php PHP
  use Anthropic\Foundry;

  // 获取 Entra ID 访问令牌，例如使用 Azure CLI：
  //   az account get-access-token --resource https://ai.azure.com \
  //     --query accessToken -o tsv
  $token = getenv('AZURE_ACCESS_TOKEN');

  $client = Foundry\Client::withCredentials(
      authToken: $token,
      baseUrl: 'https://example-resource.services.ai.azure.com/anthropic',
  );

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          ['role' => 'user', 'content' => 'Hello!']
      ],
      model: 'claude-opus-5-6',
  );
  echo array_find($message->content, fn ($block) => $block->type === 'text')->text;
  ```

  ```ruby Ruby
  require "anthropic"

  # 从 Azure CLI 获取 Microsoft Entra ID 令牌。客户端在每次请求和重试时
  # 都会调用此 lambda，因此在生产环境中，请缓存该令牌，
  # 直到其接近过期时再刷新。
  token_provider = lambda do
    `az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv`
  end

  client = Anthropic::FoundryClient.new(
    resource: "example-resource", # your resource name
    azure_ad_token_provider: token_provider
  )

  message = client.messages.create(
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [{role: "user", content: "Hello!"}]
  )

  message.content.grep(Anthropic::Models::TextBlock).each { |block| puts block.text }
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      use anthropic::{
          platforms::foundry::{self, Auth, ENTRA_ID_SCOPE},
          types::messages::{MessageCreateParams, MessageParam},
      };
      use azure_core::credentials::TokenCredential;
      use azure_identity::DeveloperToolsCredential;

      // 从 Azure CLI 获取 Microsoft Entra ID 令牌。客户端会在每次请求和重试时调用此
      // 提供程序，因此在生产环境中，请使用会缓存令牌的凭据，
      // 例如 ManagedIdentityCredential。
      let credential = DeveloperToolsCredential::new(None)?;
      let token_provider = Auth::token_provider(|| async move {
          let result = credential.get_token(&[ENTRA_ID_SCOPE], None).await;
          result.map(|access| access.token.secret().to_owned())
      });

      let client = foundry::Client::builder()
          .resource("example-resource") // your resource name
          .auth(token_provider)
          .build()?;

      let question = MessageParam::user("Hello!");
      let params = MessageCreateParams::new("claude-opus-5-6", [question], 1024);
      let message = client.messages().create(params).await?;
      println!("{}", message.text());
      Ok(())
  }
  ```
</CodeGroup>

## 关联请求 ID

Foundry 在 HTTP 响应标头中包含请求标识符，用于调试和跟踪。联系支持时，请同时提供 `request-id` 和 `apim-request-id`（Azure API Management）值，以帮助团队在 Anthropic 和 Azure 系统中快速定位和调查您的请求。

## 功能支持

Microsoft Foundry 中的 Claude 支持大多数 Claude 功能。[功能概述](https://platform.claude.com/docs/zh-CN/build-with-claude/overview)列出了 Claude 的功能，而功能页面的**可用性**部分会显示 Foundry 是否支持该功能以及在哪种托管选项下支持。

### 上下文窗口

在 Microsoft Foundry 上，除以下列表中的模型外，所有[可用模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#api-model-ids-and-deployments)都具有 [1M 令牌的上下文窗口](https://platform.claude.com/docs/zh-CN/build-with-claude/context-windows)。这些模型具有 200k 令牌的上下文窗口：

* Claude Opus 4.5（已弃用）
* Claude Haiku 4.5

### Microsoft Foundry 中的 Claude 不支持的 Claude 功能

* Admin API
* Advisor tool（顾问工具）
* Claude Managed Agents
* Compliance API
* Models API
* Message Batches API
* 服务器端回退（[`fallbacks` 参数](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/server-side-fallback)；请改用[客户端回退](https://platform.claude.com/docs/zh-CN/build-with-claude/refusals-and-fallback/client-side-fallback)模式）
* [使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude)（请改为在第一方 Claude API 上的组织中创建您的应用）
* User profile（用户配置文件）端点（`/v1/user_profiles`；请改为[在 Claude API 上创建配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles#before-you-begin)）

### 托管在 Azure 上时不支持的其他功能

以下功能可用于托管在 Anthropic 上的部署，但不支持托管在 Azure 上的部署：

* [代码执行](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool)
* 晚于 `web_search_20250305` 和 `web_fetch_20250910` 的[网络搜索](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/web-search-tool)和[网络获取](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/web-fetch-tool)工具版本。托管在 Azure 上的部署仅支持这些基础版本，因此动态过滤、响应包含和缓存绕过不可用。
* [Agent Skills](https://platform.claude.com/docs/zh-CN/agents-and-tools/agent-skills/overview)
* [程序化工具调用](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/programmatic-tool-calling)
* [Files API](https://platform.claude.com/docs/zh-CN/build-with-claude/files)

针对托管在 Azure 上的部署使用这些功能的请求按设计返回 `400 Bad Request` 错误。Claude Code 会检测托管在 Azure 上的部署并自动调整其功能集。

托管在 Azure 上的部署还会将[来自 MCP 工具的图像](https://platform.claude.com/docs/zh-CN/agents-and-tools/mcp-connector#mcp-tool-images)替换为文本，且不会返回错误。

## 旧版零数据保留和 HIPAA 就绪

您可以申请两种数据处理安排：

* **[旧版零数据保留（Legacy ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention)：** 面向符合条件的客户提供，需提出申请并经 Anthropic 批准。
* **[HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/microsoft-foundry-data-handling#hipaa-readiness)：** 如果您的组织处理受保护的健康信息（PHI），请使用此安排。如果您满足相关要求，Microsoft Foundry 中的 Claude 是符合条件的服务。

有关要求以及应向谁咨询，请参阅 [Microsoft Foundry 中 Claude 的数据处理](https://platform.claude.com/docs/zh-CN/manage-claude/microsoft-foundry-data-handling)。

### 需要数据保留的模型

[受管控模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)（包括 Claude Opus 5.6）需要 30 天的"data retention"（数据保留），除非您有资格在"zero data retention"（零数据保留）条件下使用它们。如果您需要零数据保留，请咨询负责您账户的客户团队，确认您是否符合条件。

要从具有旧版 ZDR 的 Azure 订阅使用这些模型，请参阅 [Foundry 上的旧版零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention)。

## API 响应

来自 Microsoft Foundry 中的 Claude 的 API 响应遵循标准的 [Claude API 响应格式](https://platform.claude.com/docs/zh-CN/api/messages/create)，包括 `usage` 对象。

有关特定于 Foundry 的响应标头的详细信息，请参阅[关联请求 ID](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#correlation-request-ids)。

## API 模型 ID 和部署

生命周期术语（已弃用、已停用）在[模型弃用](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)中定义。Microsoft Foundry 遵循 Claude API 生命周期计划。

以下 Claude 模型可通过 Foundry 使用：

| Model | Default deployment name | Hosted on Azure | Hosted on Anthropic |
| :---- | :---- | :---: | :---: |
| Claude Fable 5.2 | `claude-fable-5-2` |  | ✓ |
| Claude Mythos 5.2 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5-2` |  | ✓ |
| Claude Fable 5.1 | `claude-fable-5-1` |  | ✓ |
| Claude Mythos 5.1 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5-1` |  | ✓ |
| Claude Fable 5 | `claude-fable-5` |  | ✓ |
| Claude Mythos 5 ([limited availability](https://support.claude.com/articles/14604842)) | `claude-mythos-5` |  | ✓ |
| Claude Opus 5.6 | `claude-opus-5-6` |  | ✓ |
| Claude Opus 5.5 | `claude-opus-5-5` | ✓ | ✓ |
| Claude Opus 5 | `claude-opus-5` | ✓ | ✓ |
| Claude Opus 4.8 | `claude-opus-4-8` | ✓ | ✓ |
| Claude Opus 4.7 | `claude-opus-4-7` |  | ✓ |
| Claude Opus 4.6 | `claude-opus-4-6` |  | ✓ |
| Claude Opus 4.5 ([deprecated](https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations)) | `claude-opus-4-5` |  | ✓ |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | ✓ | ✓ |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | ✓ | ✓ |
| Claude Sonnet 5 | `claude-sonnet-5` | ✓ | ✓ |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` |  | ✓ |
| Claude Haiku 5.5 | `claude-haiku-5-5` | ✓ | ✓ |
| Claude Haiku 4.5 | `claude-haiku-4-5` | ✓ | ✓ |

默认情况下，部署名称与上表中显示的模型 ID 匹配。但是，您可以在 Foundry 门户中使用不同的名称创建自定义部署，以管理不同的配置、版本或速率限制。在您的 API 请求中使用部署名称（不一定是模型 ID）。

<Info>
  [Claude Mythos Preview](https://anthropic.com/glasswing) 是一个研究预览版，可供 Microsoft Foundry 上受邀的客户使用。
</Info>

让 Claude Code 将您的代码迁移到更新的模型

```text
/claude-api migrate 将此项目迁移到最新的 Claude Opus 模型
```

## 计费

Microsoft Foundry 中的 Claude 通过 [Azure Marketplace](https://azuremarketplace.microsoft.com/) 计费。使用量以 Claude Consumption Units (CCU) 计量，按小时计量，并在您的 Azure 账单上按月后付费开具发票。CCU 不是预付费积分。没有 CCU 余额或承诺。

有关 CCU 价格、转换机制和每个模型的令牌费率，请参阅 [Microsoft Foundry 中的 Claude 定价](https://platform.claude.com/docs/zh-CN/about-claude/pricing#claude-in-microsoft-foundry-pricing)。

## 在托管选项之间迁移

要将现有部署从一个托管选项移动到另一个：

1. 创建模型另一个托管版本（托管在 Azure 上或托管在 Anthropic 上）的新部署。这可以在同一个 Foundry 资源中，也可以在新的资源中。
2. 更新您的应用程序以在 `model` 参数中传递新的部署名称。
3. 流量迁移后删除旧部署。

如果新部署在同一个 Foundry 资源中，则您的端点 URL 和身份验证保持不变。如果您创建了新资源，请更新应用程序的端点和凭据以指向它。

## 监控和日志记录

Azure 通过标准 Azure 模式为您的 Claude 使用提供监控和日志记录：

* **Azure Monitor：** 跟踪 API 使用情况、延迟和错误率
* **Azure Log Analytics：** 查询和分析请求/响应日志
* **Cost Management：** 监控和预测与 Claude 使用相关的成本

Anthropic 建议至少以 30 天滚动周期记录您的活动，以了解使用模式并调查任何潜在问题。

<Note>
  Azure 的日志记录服务在您的 Azure 订阅中配置。启用日志记录不会让 Microsoft 或 Anthropic 访问超出计费和服务运营所需范围的您的内容。
</Note>

## 故障排除

### 身份验证错误

**错误：** `401 Unauthorized` 或 `Invalid API key`

* **解决方案：** 验证您的 API 密钥是否正确。您可以在 Foundry 门户中您部署的 **Details** 选项卡（在 **Build** > **Models** 下）找到它。
* **解决方案：** 如果使用 Microsoft Entra ID，请确保您的访问令牌有效且未过期。令牌通常在 1 小时后过期。

**错误：** `403 Forbidden`

**原因：** 您的 Azure 账户可能缺少必要的权限。

* **解决方案：** 确保已为您分配适当的 Azure RBAC 角色（例如 **Foundry User** 或 **Cognitive Services User**）。

### 速率限制

**错误：** `429 Too Many Requests`

* **解决方案：** 您已超出速率限制。在您的应用程序中实现指数退避和重试逻辑。
* **解决方案：** 考虑通过 Azure 门户或 Azure 支持请求提高速率限制。

#### 速率限制标头

Foundry 在响应中不包含 Anthropic 的标准速率限制标头（`anthropic-ratelimit-tokens-limit`、`anthropic-ratelimit-tokens-remaining`、`anthropic-ratelimit-tokens-reset`、`anthropic-ratelimit-input-tokens-limit`、`anthropic-ratelimit-input-tokens-remaining`、`anthropic-ratelimit-input-tokens-reset`、`anthropic-ratelimit-output-tokens-limit`、`anthropic-ratelimit-output-tokens-remaining` 和 `anthropic-ratelimit-output-tokens-reset`）。请改为通过 Azure 的监控工具管理速率限制。

### 模型和部署错误

**错误：** `Model not found` 或 `Deployment not found`

* **解决方案：** 检查您是否已[部署该模型](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry#creating-foundry-deployments)，以及 `model` (csharp, go: `Model`) 是否为您的部署名称。默认名称为模型 ID（例如 `claude-opus-5-6`）。
* **解决方案：** 检查该模型或部署在您的 Azure 区域中是否可用。

**错误：** `Invalid model parameter`

* **解决方案：** 将 `model` (csharp, go: `Model`) 设置为您的部署名称。在 Foundry 门户中，检查该部署是否存在且配置正确。

## 后续步骤

<CardGroup cols={2}>
  <Card title="功能概述" icon="stack" href="https://platform.claude.com/docs/zh-CN/build-with-claude/overview">
    探索 Claude 的高级功能和能力。
  </Card>

  <Card title="定价" icon="chart" href="https://platform.claude.com/docs/zh-CN/about-claude/pricing#claude-in-microsoft-foundry-pricing">
    了解 Anthropic 针对模型和功能的定价结构。
  </Card>

  <Card title="模型弃用" icon="arrow-clockwise" href="https://platform.claude.com/docs/zh-CN/about-claude/model-deprecations">
    随着更安全、更强大的模型推出，Anthropic 会定期停用较旧的模型。查看所有 API 弃用以及推荐的替代方案。
  </Card>
</CardGroup>

## 其他资源

<CardGroup cols={2}>
  <Card title="Foundry 模型目录" icon="grid" href="https://ai.azure.com/catalog/publishers/anthropic">
    在 Foundry 目录中浏览 Anthropic 模型。
  </Card>

  <Card title="Microsoft Foundry 定价" icon="calculator" href="https://azure.microsoft.com/en-us/pricing/details/ai-foundry/#pricing">
    查看 Microsoft 针对 Microsoft Foundry 的定价详情。
  </Card>

  <Card title="模型定价" icon="table" href="https://platform.claude.com/docs/zh-CN/about-claude/pricing#model-pricing">
    查看 Anthropic 的每个模型定价详情。
  </Card>

  <Card title="Azure 门户" icon="cloud" href="https://portal.azure.com/">
    管理您的 Azure 资源。
  </Card>
</CardGroup>
