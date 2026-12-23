---
title: Files API
url: https://platform.claude.com/docs/zh-CN/build-with-claude/files
description: 上传文件一次，即可在 Messages 请求中通过 file_id 引用它们，并下载由 skills 或代码执行工具创建的输出。
featureMetadata:
  status: stable
  zdr:
    eligibility: not-eligible
    note: 文件会一直保留，直到被显式删除或达到其配置的过期时间。
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-mythos-preview
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-haiku-4-5-20251001
    - claude-opus-4-8
    - claude-opus-4-7
    - claude-opus-4-6
    - claude-sonnet-4-6
    - claude-opus-4-5-20251101
  supportedPlatforms:
    Claude API: stable
    Claude Platform on AWS: stable
    Claude Models on Google Cloud (Anthropic managed): stable
    Microsoft Foundry (hosted on Anthropic): stable
---

**API 支持**：用法因产品而异。

* **Messages API**：在 `document`、`image` 或 `container_upload` 块中通过 `file_id` 引用已上传的文件。
* **Managed Agents**：将文件挂载到会话的沙箱中，或在 `user.message` 事件中引用 `file_id`。

Files API 让您可以上传和管理文件以便与 Claude API 一起使用，而无需在每次请求时重新上传内容。这在使用[代码执行工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool)提供输入（例如数据集和文档）然后下载输出（例如图表）时特别有用。除本指南外，您还可以[直接浏览 API 参考](https://platform.claude.com/docs/zh-CN/api/files/upload)。

## 文件类型支持

所有支持相应文件类型的模型都支持在 Messages 请求中引用 `file_id`。所有当前的 Claude 模型都支持[图像](https://platform.claude.com/docs/zh-CN/build-with-claude/vision)。关于 [PDF](https://platform.claude.com/docs/zh-CN/build-with-claude/pdf-support) 和[代码执行工具支持的其他文件类型](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#availability-feature-support)，请参阅链接页面了解模型支持情况。

## Files API 的工作原理

Files API 提供了一种"创建一次、多次使用"的文件处理方式：

* **上传文件**到 Anthropic 的安全存储并获得唯一的 `file_id`
* **下载文件**，这些文件由 skills 或代码执行工具创建
* **引用文件**，在 [Messages](https://platform.claude.com/docs/zh-CN/api/messages/create) 请求中使用 `file_id` 而不是重新上传内容
* **管理您的文件**，通过列出、检索和删除操作

<Warning id="workspace-scoped-access" title="上传的文件可供您的整个工作区访问">
  文件的作用范围不限定于某个最终用户、对话或会话。任何有权访问某个工作区的 API 密钥都可以访问上传到该工作区的任何文件。每个服务账户，以及组织角色允许 API 访问的每个用户，除了可以使用您将其添加到的任何工作区之外，还可以使用默认工作区（Default Workspace），因此请将必须保持隔离的文件放在其专属的工作区中，并且仅使用[作用范围限定于该工作区的密钥](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#api-keys-and-resource-scoping)来访问它们。切勿接受来自最终用户或其他不受信任来源的 `file_id` 值：用户提供的文件 ID 会让您应用程序的某个用户读取另一个用户上传的内容。请将文件 ID 视为服务器端引用，并在您的应用程序中维护用户与其文件之间的映射关系。
</Warning>

如果您要基于 Files API 构建多租户应用程序，请为每个租户创建一个单独的[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)。工作区是文件的隔离边界，因此为每个租户设置一个工作区，可以让该租户的数据与其他所有租户实现硬隔离。默认情况下，每个组织最多可以拥有 1,000 个工作区。如果您需要更多，请联系您的客户团队。

在以下平台上，由您的云提供商的 IAM 控制对工作区的访问：

* **Claude Platform on AWS：** IAM 策略可以指定某个工作区，以授予或拒绝对其的访问。
* **Claude Models on Google Cloud (Anthropic managed)：** IAM 角色适用于 Google Cloud 项目中的每个工作区。同一项目中的工作区并不会限制谁可以读取、使用或管理其资源。

在这些平台上依赖工作区来隔离租户之前，请先阅读[在云平台上的访问](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#access-on-cloud-platforms)。

## 如何使用 Files API

### 上传文件

上传文件以便在之后的 API 调用中引用：

<CodeGroup>
  ```bash cURL
  curl -X POST https://api.anthropic.com/v1/files \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -F "file=@/path/to/document.pdf"
  ```

  ```bash CLI
  ant files upload --file /path/to/document.pdf
  ```

  ```python Python
  uploaded = client.files.upload(
      file=("document.pdf", open("/path/to/document.pdf", "rb"), "application/pdf"),
  )
  file_id = uploaded.id
  print(file_id)
  ```

  ```typescript TypeScript
  const uploaded = await client.files.upload({
    file: await toFile(createReadStream("/path/to/document.pdf"), undefined, {
      type: "application/pdf"
    })
  });
  console.log(uploaded.id);
  ```

  ```csharp C#
  var uploaded = await client.Files.Upload(
      new FileUploadParams
      {
          File = new BinaryContent
          {
              Stream = File.OpenRead("/path/to/document.pdf"),
              FileName = "document.pdf",
              ContentType = new("application/pdf")
          }
      });

  var fileId = uploaded.ID;
  Console.WriteLine(fileId);
  ```

  ```go Go
  f, err := os.Open("/path/to/document.pdf")
  if err != nil {
  	log.Fatal(err)
  }
  defer f.Close()

  response, err := client.Files.Upload(context.Background(),
  	anthropic.FileUploadParams{
  		File: anthropic.File(f, "document.pdf", "application/pdf"),
  	})
  if err != nil {
  	log.Fatal(err)
  }

  fileID := response.ID
  fmt.Println(fileID)
  ```

  ```java Java
  FileMetadata file = client.files().upload(
      FileUploadParams.builder()
          .file(MultipartField.<InputStream>builder()
              .value(Files.newInputStream(Path.of("/path/to/document.pdf")))
              .filename("document.pdf")
              .contentType("application/pdf")
              .build())
          .build()
  );

  String fileId = file.id();
  IO.println(fileId);
  ```

  ```php PHP
  $document = fopen('/path/to/document.pdf', 'rb')
      ?: throw new \RuntimeException('Could not open /path/to/document.pdf.');

  $file = $client->files->upload(
      file: FileParam::fromResource($document, contentType: 'application/pdf'),
  );

  $fileId = $file->id;
  echo $fileId;
  ```

  ```ruby Ruby
  file = client.files.upload(
    file: Anthropic::FilePart.new(
      Pathname("/path/to/document.pdf"),
      content_type: "application/pdf"
    )
  )

  file_id = file.id
  puts file_id
  ```

  ```rust Rust
  let upload = Upload::from_path("/path/to/document.pdf")
      .await?
      .content_type("application/pdf");
  let uploaded = client.files().upload(upload).await?;
  let file_id = uploaded.id;
  println!("{file_id}");
  ```
</CodeGroup>

上传文件的响应包括：

```json Response
{
  "id": "file_011CNha8iCJcU1wXNR6q4V8w",
  "type": "file",
  "filename": "document.pdf",
  "mime_type": "application/pdf",
  "size_bytes": 1024000,
  "created_at": "2025-01-01T00:00:00Z",
  "downloadable": false,
  "expires_at": null
}
```

对于您上传的文件，[`downloadable`](https://platform.claude.com/docs/zh-CN/api/files#file_metadata.downloadable) 为 `false`。只有由[技能](https://platform.claude.com/docs/zh-CN/build-with-claude/skills-guide)或[代码执行工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool)创建的文件才能被下载。请参阅[下载文件](https://platform.claude.com/docs/zh-CN/build-with-claude/files#downloading-a-file)。

API 参考描述了文件对象的每个字段。

(See `file_metadata` on `files` in [the API reference](https://platform.claude.com/docs/zh-CN/api/files#file_metadata).)

### 在消息中使用文件

上传后，通过将上传响应中的 `id` 作为 `file_id` 传递来引用该文件：

<CodeGroup>
  ```bash cURL
  curl -X POST https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "model": "claude-opus-5-6",
      "max_tokens": 1024,
      "messages": [
        {
          "role": "user",
          "content": [
            {
              "type": "text",
              "text": "Please summarize this document for me."
            },
            {
              "type": "document",
              "source": {
                "type": "file",
                "file_id": "'"$FILE_ID"'"
              }
            }
          ]
        }
      ]
    }'
  ```

  ```bash CLI
  ant messages create <<YAML
  model: claude-opus-5-6
  max_tokens: 1024
  messages:
    - role: user
      content:
        - type: text
          text: Please summarize this document for me.
        - type: document
          source:
            type: file
            file_id: $FILE_ID
  YAML
  ```

  ```python Python
  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": [
                  {"type": "text", "text": "Please summarize this document for me."},
                  {
                      "type": "document",
                      "source": {
                          "type": "file",
                          "file_id": file_id,
                      },
                  },
              ],
          }
      ],
  )
  print(response)
  ```

  ```typescript TypeScript
  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "text",
            text: "Please summarize this document for me."
          },
          {
            type: "document",
            source: {
              type: "file",
              file_id: uploaded.id
            }
          }
        ]
      }
    ]
  });

  console.log(response);
  ```

  ```csharp C#
  var response = await client.Messages.Create(
      new MessageCreateParams
      {
          Model = Model.ClaudeOpus5_6,
          MaxTokens = 1024,
          Messages =
          [
              new UserMessageParam
              {
                  Content = new List<ContentBlockParam>
                  {
                      new TextBlockParam { Text = "Please summarize this document for me." },
                      new DocumentBlockParam
                      {
                          Source = new FileDocumentSource { FileID = fileId }
                      }
                  }
              }
          ]
      });

  Console.WriteLine(response);
  ```

  ```go Go
  msg, err := client.Messages.New(context.Background(),
  	anthropic.MessageNewParams{
  		Model:     anthropic.ModelClaudeOpus5_6,
  		MaxTokens: 1024,
  		Messages: []anthropic.MessageParam{
  			anthropic.NewUserMessage(
  				anthropic.NewTextBlock("Please summarize this document for me."),
  				anthropic.NewDocumentBlock(anthropic.FileDocumentSourceParam{
  					FileID: fileID,
  				}),
  			),
  		},
  	})
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(msg)
  ```

  ```java Java
  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024)
      .addUserMessageOfContentBlockParams(List.of(
          ContentBlockParam.ofText(TextBlockParam.builder()
              .text("Please summarize this document for me.")
              .build()),
          ContentBlockParam.ofDocument(DocumentBlockParam.builder()
              .fileSource(fileId)
              .build())
      ))
      .build();

  Message message = client.messages().create(params);
  IO.println(message);
  ```

  ```php PHP
  $response = $client->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => [
                  ['type' => 'text', 'text' => 'Please summarize this document for me.'],
                  [
                      'type' => 'document',
                      'source' => [
                          'type' => 'file',
                          'fileID' => $fileId,
                      ],
                  ],
              ],
          ],
      ],
      model: Model::CLAUDE_OPUS_5_6,
  );

  echo $response;
  ```

  ```ruby Ruby
  response = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          { type: "text", text: "Please summarize this document for me." },
          {
            type: "document",
            source: {
              type: "file",
              file_id: file_id
            }
          }
        ]
      }
    ]
  )

  puts response
  ```

  ```rust Rust
  let question = MessageParam::user([
      ContentBlockParam::text("Please summarize this document for me."),
      DocumentBlockParam::from_file_id(&file_id).into(),
  ]);
  let params = MessageCreateParams::builder()
      .model(Model::ClaudeOpus5_6)
      .max_tokens(1024)
      .messages([question])
      .build();
  let response = client.messages().create(params).await?;
  println!("{response:#?}");
  ```
</CodeGroup>

### 文件类型和内容块

Files API 支持不同的文件类型，它们对应不同的内容块类型：

| 文件类型 | MIME 类型 | 内容块类型 | 用例 |
| ----- | ----- | ----- | ----- |
| PDF | `application/pdf` | `document` | 文本分析、文档处理 |
| 纯文本 | `text/plain` | `document` | 文本分析、处理 |
| 图像 | `image/jpeg`, `image/png`, `image/gif`, `image/webp` | `image` | 图像分析、视觉任务 |
| 数据集及其他（请参阅[上传并分析您自己的文件](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#upload-and-analyze-your-own-files)） | 各不相同 | `container_upload` | 数据分析、可视化 |

#### 文档块

对于 PDF 和文本文件，使用 `document` 内容块：

```json
{
  "type": "document",
  "source": {
    "type": "file",
    "file_id": "file_011CNha8iCJcU1wXNR6q4V8w"
  },
  "title": "Document Title", // Optional
  "context": "Context about the document", // Optional
  "citations": { "enabled": true } // Optional, enables citations
}
```

#### 图像块

对于图像，使用 `image` 内容块：

```json
{
  "type": "image",
  "source": {
    "type": "file",
    "file_id": "file_011CPMxVD3fHLUhvTqtsQA5w"
  }
}
```

#### 容器上传块

要[将文件发送给代码执行工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#upload-and-analyze-your-own-files)，请使用 `container_upload` 内容块：

```json
{
  "type": "container_upload",
  "file_id": "file_011CNha8iCJcU1wXNR6q4V8w"
}
```

### 处理其他文件格式

对于 `document` 块不支持的文件类型（例如 .docx 和 .xlsx），请将文件转换为纯文本，并将内容直接包含在您的消息中。本身已是纯文本的文件（例如 .csv 和 .md 文件）既可以按这种方式读取，也可以通过 Files API 以显式的 `text/plain` 内容类型上传。如果要分析数据集而不是将其作为文本读取，请使用 `container_upload` 块将其上传给代码执行工具（请参阅[上传并分析您自己的文件](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#upload-and-analyze-your-own-files)）。

以下示例读取一个文本文件并将其内容作为纯文本发送：

<CodeGroup>
  ```bash cURL
  # 将文件文本编码为 JSON 字符串，以确保引号和换行符可安全处理
  TEXT_JSON=$(jq -Rs . document.txt)

  curl https://api.anthropic.com/v1/messages \
    -H "content-type: application/json" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -d @- <<EOF
  {
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {
        "role": "user",
        "content": [
          {"type": "text", "text": "Here's the document content:"},
          {"type": "text", "text": ${TEXT_JSON}},
          {"type": "text", "text": "Please summarize this document."}
        ]
      }
    ]
  }
  EOF
  ```

  ```bash CLI
  # "@./path" 引用会将文件内容直接内联到该字段中。
  ant messages create --model claude-opus-5-6 --max-tokens 1024 <<'YAML'
  messages:
    - role: user
      content:
        - type: text
          text: "Here's the document content:"
        - type: text
          text: "@./document.txt"
        - type: text
          text: "Please summarize this document."
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  # 读取文本文件
  with open("document.txt") as f:
      text_content = f.read()

  response = client.messages.create(
      model="claude-opus-5-6",
      max_tokens=1024,
      messages=[
          {
              "role": "user",
              "content": [
                  {
                      "type": "text",
                      "text": f"""Here's the document content:

  {text_content}

  Please summarize this document.""",
                  }
              ],
          }
      ],
  )

  for block in response.content:
      if block.type == "text":
          print(block.text)
  ```

  ```typescript TypeScript
  import fs from "node:fs/promises";
  // ...
  const client = new Anthropic();

  // 读取文本文件
  const textContent = await fs.readFile("document.txt", "utf-8");

  const response = await client.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "text",
            text: `Here's the document content:

  ${textContent}

  Please summarize this document.`
          }
        ]
      }
    ]
  });

  const textBlock = response.content.find((block) => block.type === "text");
  console.log(textBlock?.text);
  ```

  ```csharp C#
  AnthropicClient client = new();

  // 读取文本文件
  string textContent = await File.ReadAllTextAsync("document.txt");

  var parameters = new MessageCreateParams
  {
      Model = Model.ClaudeOpus5_6,
      MaxTokens = 1024,
      Messages = [new UserMessageParam
      {
          Content = $"""
              Here's the document content:

              {textContent}

              Please summarize this document.
              """
      }]
  };

  var message = await client.Messages.Create(parameters);
  foreach (var block in message.Content)
  {
      if (block.TryPickText(out var textBlock))
      {
          Console.WriteLine(textBlock.Text);
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  // 读取文本文件
  textContent, err := os.ReadFile("document.txt")
  if err != nil {
  	log.Fatal(err)
  }

  response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
  	Model:     anthropic.ModelClaudeOpus5_6,
  	MaxTokens: 1024,
  	Messages: []anthropic.MessageParam{
  		anthropic.NewUserMessage(anthropic.NewTextBlock(
  			fmt.Sprintf("Here's the document content:\n\n%s\n\nPlease summarize this document.", string(textContent)),
  		)),
  	},
  })
  if err != nil {
  	log.Fatal(err)
  }

  for _, block := range response.Content {
  	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
  		fmt.Println(textBlock.Text)
  	}
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  // 读取文本文件
  String textContent = Files.readString(Path.of("document.txt"));

  MessageCreateParams params = MessageCreateParams.builder()
      .model(Model.CLAUDE_OPUS_5_6)
      .maxTokens(1024L)
      .addUserMessage(
          """
          Here's the document content:

          %s

          Please summarize this document.""".formatted(textContent)
      )
      .build();

  Message response = client.messages().create(params);
  response.content().stream()
      .flatMap(block -> block.text().stream())
      .forEach(textBlock -> IO.println(textBlock.text()));
  ```

  ```php PHP
  $client = new Client();

  // 读取文本文件
  $textContent = file_get_contents('document.txt')
      ?: throw new \RuntimeException('Could not read document.txt.');

  $message = $client->messages->create(
      maxTokens: 1024,
      messages: [
          [
              'role' => 'user',
              'content' => [
                  [
                      'type' => 'text',
                      'text' => <<<TEXT
                          Here's the document content:

                          {$textContent}

                          Please summarize this document.
                          TEXT
                  ]
              ]
          ]
      ],
      model: Model::CLAUDE_OPUS_5_6,
  );

  foreach ($message->content as $block) {
      if ($block instanceof \Anthropic\Messages\TextBlock) {
          echo $block->text, PHP_EOL;
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  # 读取文本文件
  text_content = File.read("document.txt")

  message = client.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "text",
            text: <<~TEXT.chomp
              Here's the document content:

              #{text_content}

              Please summarize this document.
            TEXT
          }
        ]
      }
    ]
  )

  message.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      // ...
      let client = Client::from_env()?;

      // 读取文本文件
      let text_content = tokio::fs::read_to_string("document.txt").await?;

      let question = MessageParam::user(format!(
          "\
  Here's the document content:

  {text_content}

  Please summarize this document."
      ));
      let params = MessageCreateParams::builder()
          .model(Model::ClaudeOpus5_6)
          .max_tokens(1024)
          .messages([question])
          .build();
      let response = client.messages().create(params).await?;
      println!("{}", response.text());
      Ok(())
  }
  ```
</CodeGroup>

<Note>
  对于包含图像的 .docx 文件，请先将其转换为 PDF 格式，然后使用 [PDF 支持](https://platform.claude.com/docs/zh-CN/build-with-claude/pdf-support)来利用内置的图像解析功能。这样可以使用来自 PDF 文档的引用。
</Note>

### 管理文件

#### 列出文件

检索您已上传文件的列表。该端点支持分页：每个请求最多返回 [`limit`](https://platform.claude.com/docs/zh-CN/api/files/list#list.limit) 个文件（默认为 20，最多为 1,000），将响应中的 [`next_page`](https://platform.claude.com/docs/zh-CN/api/files/list#list.response.next_page) 游标作为 [`page`](https://platform.claude.com/docs/zh-CN/api/files/list#list.page) 参数传回即可获取下一页。文件按从新到旧的顺序排列。请参阅[列出文件 API 参考](https://platform.claude.com/docs/zh-CN/api/files/list)。SDK 会返回第一页，并提供[自动分页](https://platform.claude.com/docs/zh-CN/api/overview#pagination)辅助工具。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/files \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # List 命令会自动分页，因此 --max-items 限制的是总数
  ant files list --max-items 10
  ```

  ```python Python
  client = anthropic.Anthropic()
  files = client.files.list()
  print(files)
  ```

  ```typescript TypeScript
  const client = new Anthropic();
  const files = await client.files.list();
  console.log(files);
  ```

  ```csharp C#
  AnthropicClient client = new();

  var files = await client.Files.List();
  Console.WriteLine(files);
  ```

  ```go Go
  client := anthropic.NewClient()

  files, err := client.Files.List(context.TODO(), anthropic.FileListParams{})
  if err != nil {
  	log.Fatal(err)
  }
  fmt.Println(files)
  ```

  ```java Java
  import com.anthropic.models.files.FileListPage;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      FileListPage files = client.files().list();
      IO.println(files);
  }
  ```

  ```php PHP
  $client = new Client();

  $files = $client->files->list();
  echo $files;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  files = client.files.list
  puts files
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let files = client.files().list(FileListParams::new()).await?;
  println!("{files:#?}");
  ```
</CodeGroup>

若要在一个请求中检查一组已知文件而不是分页，请将最多 100 个文件 ID 作为 `ids[]` 查询参数传递。`ids[]` 请求与分页列表有三点不同：

* `ids[]` 不能与 `page` 或 `limit` 组合使用。
* 响应始终为单个页面（`next_page` 为 `null`）。
* 如果某个 ID 无法解析为您工作区中的文件，API 会将该 ID 从 `data` 中省略，而不会返回错误。要找出 API 省略的 ID，请将返回的 ID 与请求的 ID 进行比较。

#### 获取文件元数据

检索特定文件的信息：

<CodeGroup>
  ```bash cURL
  curl "https://api.anthropic.com/v1/files/$FILE_ID" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant files retrieve-metadata --file-id "$FILE_ID"
  ```

  ```python Python
  file = client.files.retrieve_metadata(file_id)
  print(file)
  ```

  ```typescript TypeScript
  const file = await client.files.retrieveMetadata(uploaded.id);
  console.log(file);
  ```

  ```csharp C#
  var file = await client.Files.RetrieveMetadata(fileId);
  Console.WriteLine(file);
  ```

  ```go Go
  metadata, err := client.Files.GetMetadata(context.TODO(), fileID, anthropic.FileGetMetadataParams{})
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(metadata)
  ```

  ```java Java
  FileMetadata metadata = client.files().retrieveMetadata(fileId);

  IO.println(metadata);
  ```

  ```php PHP
  $file = $client->files->retrieveMetadata($fileId);
  echo $file;
  ```

  ```ruby Ruby
  file = client.files.retrieve_metadata(file_id)
  puts file
  ```

  ```rust Rust
  let file = client.files().retrieve_metadata(&file_id).await?;
  println!("{file:#?}");
  ```
</CodeGroup>

#### 删除文件

从您的工作区中删除文件：

<CodeGroup>
  ```bash cURL
  curl -X DELETE "https://api.anthropic.com/v1/files/$FILE_ID" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  ant files delete --file-id "$FILE_ID"
  ```

  ```python Python
  client.files.delete(file_id)
  ```

  ```typescript TypeScript
  await client.files.delete(uploaded.id);
  ```

  ```csharp C#
  await client.Files.Delete(fileId);
  ```

  ```go Go
  _, err = client.Files.Delete(context.TODO(), fileID, anthropic.FileDeleteParams{})
  if err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  client.files().delete(fileId);
  ```

  ```php PHP
  $client->files->delete($fileId);
  ```

  ```ruby Ruby
  client.files.delete(file_id)
  ```

  ```rust Rust
  client.files().delete(&file_id).await?;
  ```
</CodeGroup>

### 下载文件

下载由[技能](https://platform.claude.com/docs/zh-CN/build-with-claude/skills-guide)或[代码执行工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool)创建的文件。您上传的文件无法下载。生成文件的 `file_id` 出现在创建该文件的 Messages 响应的 [`bash_code_execution_tool_result` 内容块](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#retrieve-generated-files)中。在下载请求中使用该 `file_id`：

<CodeGroup>
  ```bash cURL
  curl -X GET "https://api.anthropic.com/v1/files/$FILE_ID/content" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -o downloaded_file.txt
  ```

  ```bash CLI
  ant files download --file-id "$FILE_ID" --output downloaded_file.txt
  ```

  ```python Python
  file_content = client.files.download(file_id)

  file_content.write_to_file("downloaded_file.txt")
  ```

  ```typescript TypeScript
  const content = await client.files.download(fileId);

  await writeFile("downloaded_file.txt", content.body!);
  ```

  ```csharp C#
  using var fileContent = await client.Files.Download(fileId);
  await using var source = await fileContent.ReadAsStream();
  await using var destination = File.Create("downloaded_file.txt");
  await source.CopyToAsync(destination);
  ```

  ```go Go
  func downloadFile(client anthropic.Client, fileID string) error {
  	resp, err := client.Files.Download(context.TODO(), fileID, anthropic.FileDownloadParams{})
  	if err != nil {
  		return err
  	}
  	defer resp.Body.Close()

  	out, err := os.Create("downloaded_file.txt")
  	if err != nil {
  		return err
  	}
  	defer out.Close()

  	_, err = io.Copy(out, resp.Body)
  	return err
  }
  ```

  ```java Java
  try (HttpResponse response = client.files().download(fileId)) {
      try (InputStream body = response.body()) {
          Files.copy(body, Path.of("downloaded_file.txt"),
              StandardCopyOption.REPLACE_EXISTING);
      }
  }
  ```

  ```php PHP
  $fileContent = $client->files->download($fileId);

  file_put_contents('downloaded_file.txt', $fileContent);
  ```

  ```ruby Ruby
  file_content = client.files.download(file_id)

  IO.copy_stream(file_content, "downloaded_file.txt")
  ```

  ```rust Rust
  let file_content = client.files().download(&file_id).await?;

  file_content.save_to("downloaded_file.txt").await?;
  ```
</CodeGroup>

<Note>
  只有当文件的元数据显示 `"downloadable": true` 时，该文件才可下载，由 skills 或代码执行工具创建的文件即属于这种情况。下载您上传的文件会返回 400 错误。
</Note>

在 Claude API 上，Claude 通过代码执行工具生成的受支持图像、视频和音频文件（包括由技能创建的文件）在您下载时会带有已签名的 C2PA 内容凭证（Content Credentials）。有关凭证包含的内容以及如何验证凭证，请参阅[生成文件上的内容凭证](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool#content-credentials-on-generated-files)。

## 文件存储和限制

### 存储限制

* **最大文件大小：** 每个文件 500 MB
* **总存储空间：** 每个组织 1 TB

### 文件生命周期

* 文件的作用范围限定于上传时所在的工作区。同一工作区中的任何请求都可以引用它们；切勿接受来自不受信任来源的文件 ID（请参阅[工作区访问警告](https://platform.claude.com/docs/zh-CN/build-with-claude/files#workspace-scoped-access)）。
* 文件上传后无法修改或重命名。要更改文件内容，请上传新文件并删除旧文件。
* 文件会一直保留，直到您使用 `DELETE /v1/files/{file_id}` 端点将其删除，或到达其 `expires_at` 时间。
* 已删除的文件无法恢复。
* 文件在删除后不久即无法通过 API 访问，但它们可能仍存在于进行中的 Messages API 调用及相关的工具使用中。
* 用户删除的文件将根据 Anthropic 的[数据保留政策](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data)进行删除。

### 文件过期

要让文件自动过期，请在上传时包含 [`expires_in_seconds`](https://platform.claude.com/docs/zh-CN/api/files/upload#upload.expires_in_seconds) 表单字段。该值为介于 3,600（1 小时）到 7,776,000（90 天）之间的整数秒数。生成的 [`expires_at`](https://platform.claude.com/docs/zh-CN/api/files#file_metadata.expires_at) 时间戳（RFC 3339）会出现在每个文件响应中，对于上传时未设置过期时间的文件，其值为 `null`。过期时间在上传时一次性设置，之后无法更改。

当文件到达其 `expires_at` 时：

* 下载其内容（`GET /v1/files/{file_id}/content`）会返回 404 错误。
* 引用该文件的 Messages 请求会在推理之前失败。
* 其元数据（`GET /v1/files/{file_id}`）在最多 30 天内仍可读取，此时 `expires_at` 为过去的时间。
* 在此期间，它会继续出现在列表响应中；请将 `expires_at` 与当前时间进行比较以过滤掉已过期的文件。

使用 `DELETE /v1/files/{file_id}` 删除已过期的文件会立即移除其元数据，而无需等待 30 天窗口期结束。

<Note>
  过期是一项生命周期功能，而非保证删除的控制机制。在 `expires_at` 之后，文件内容将无法再通过 API 检索，并会从您的存储配额中释放；底层内容在永久删除之前可能会在有限期限内保留以供安全审查，文件元数据在过期后最多 30 天内仍然可见。要在预定过期时间之前删除文件，请使用 `DELETE /v1/files/{file_id}`。
</Note>

### 审计日志

您审计 Files API 请求的位置取决于您发出这些请求的方式。

当您组织的 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 开启时，其[活动源（Activity Feed）](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed)会记录来自 Claude Console、[CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/authentication#sign-in-with-the-cli)或[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys)的以下操作：

| 操作 | 请求 | 活动类型 |
| ----- | ----- | ----- |
| 上传 | `POST /v1/files` | `platform_file_uploaded` |
| 内容下载 | `GET /v1/files/{file_id}/content` | `platform_file_content_downloaded` |
| 删除 | `DELETE /v1/files/{file_id}` | `platform_file_deleted` |

活动源不会记录列出文件或检索文件元数据的操作。它也不会记录在 Compliance API 关闭期间发生的操作，且您之后无法恢复这些记录。在依赖此审计记录之前，请开启 Compliance API。[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access) 中说明了谁可以执行此操作。

在以下平台上，请开启云提供商的日志以审计 Files API 请求：

* **[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#monitoring-and-logging)：** AWS CloudTrail 数据事件。
* **[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#monitoring-and-logging)：** Cloud Audit Logs 中的数据访问日志。这些日志可能会遗漏 Claude Console 中的操作。对于这些操作，请启用 Compliance API 并使用其活动源。

## 从 `files-api-2025-04-14` 迁移

Files API 已结束 beta 阶段，不再需要 beta 标头。从 `files-api-2025-04-14` 迁移是可选的：发送该标头的请求会继续正常工作并继续返回 beta 响应结构，因此现有集成在您更改之前会一直正常工作。移除该标头会将这些请求切换为本页所记录的结构：

|  | 使用 `files-api-2025-04-14` | 不使用该标头 |
| ----- | ----- | ----- |
| 列表响应 | `{ data, has_more, first_id, last_id }` | `{ data, next_page }`；将 `next_page` 作为 `page` 查询参数传回 |
| 列表游标 | `before_id`、`after_id` | `page`，或最多 100 个 `ids[]`（`before_id` 和 `after_id` 返回 400 错误） |
| 文件对象上的 `expires_at` | 不返回 | 始终存在；当文件没有过期时间时为 `null` |
| 上传文件部分的 `Content-Type` | 必需 | 可选；省略时会自动检测类型 |

迁移步骤：

1. **移除 beta 请求头。** 从您的请求中删除 `anthropic-beta: files-api-2025-04-14`。使用 SDK 时，请调用 `client.files` (csharp, go: `client.Files`; java, rust: `client.files()`; php: `$client->files`) 而不是 `client.beta.files` (csharp, go: `client.Beta.Files`; java, rust: `client.beta().files()`; php: `$client->beta->files`)；继续使用 `client.beta.files` (csharp, go: `client.Beta.Files`; java, rust: `client.beta().files()`; php: `$client->beta->files`) 仅在[不再发送该请求头的 SDK 版本](https://platform.claude.com/docs/zh-CN/build-with-claude/files#sdk-beta-namespace)上有效。较早的版本即使在您未传入任何 beta 名称时，也会从 `client.beta.files` (csharp, go: `client.Beta.Files`; java, rust: `client.beta().files()`; php: `$client->beta->files`) 发送该请求头。
2. **更新分页。** 将 `after_id`/`before_id` 循环替换为 `page`/`next_page` 游标，或使用[管理文件](https://platform.claude.com/docs/zh-CN/build-with-claude/files#managing-files)中展示的 SDK 自动分页辅助工具。
3. **读取 `expires_at`。** 该字段仅在不使用该标头时出现；`null` 表示文件没有过期时间（请参阅[文件过期](https://platform.claude.com/docs/zh-CN/build-with-claude/files#file-expiration)）。

### SDK beta 命名空间

SDK 在两个命名空间中提供 Files API。本页使用稳定命名空间，而处于 beta 阶段的 Files 功能使用 beta 命名空间。

从下表中您所用 SDK 的版本开始，beta 命名空间与较早版本中的 beta 命名空间有两点不同：

* 它不再发送 `files-api-2025-04-14`。
* 它返回与稳定命名空间相同的结构，但类型名称带有 `Beta` 前缀。

该表还给出了每个 SDK 的命名空间名称，以及 beta 命名空间在何处接收 beta：

| SDK | 稳定命名空间 | Beta 命名空间 | Beta 命名空间变更的版本 | Beta 的传递位置 |
| ----- | ----- | ----- | ----- | ----- |
| Python | `client.files` | `client.beta.files` | 1.2.0 | `betas` |
| TypeScript | `client.files` | `client.beta.files` | 0.122.0 | `betas` |
| C# | `client.Files` | `client.Beta.Files` | 12.44.0 | `Betas` |
| Go | `client.Files` | `client.Beta.Files` | 1.68.0 | `Betas` |
| Java | `client.files()` | `client.beta().files()` | 2.59.0 | `.addBeta()` |
| PHP | `$client->files` | `$client->beta->files`（类位于 `Anthropic\Beta` 中） | 0.45.0 | `betas` |
| Ruby | `client.files` | `client.beta.files` | 1.67.0 | `betas` |
| Rust | `client.files()` | `client.beta().files()` | 0.1.0，即首个版本 | `.add_beta()` |

对于处于 beta 阶段的 Files 功能，请使用 beta 命名空间，并按表中所示传递该功能的 beta。例如，在 Managed Agents beta 请求头下，`scope_id` 会将文件列表限制为某一个会话的文件。要使用 `scope_id`，请参阅[列出和下载会话文件](https://platform.claude.com/docs/zh-CN/managed-agents/files#listing-and-downloading-session-files)。

在表中您所用 SDK 的版本之前的版本中，beta 命名空间的类型与 `files-api-2025-04-14` 返回的结构相匹配。如果您依赖这些类型，请在迁移离开这些类型之前继续使用此类版本。

携带 `anthropic-beta: managed-agents-2026-04-01` 但不携带 `files-api-2025-04-14` 的请求会收到本页所述的结构，并在 `GET /v1/files` 上有一项兼容性便利：`before_id` 和 `after_id` 仍被接受（不能与 `page` 或 `ids[]` 组合使用），且列表响应除 `next_page` 外还包含 `has_more`、`first_id` 和 `last_id`。更高版本的 Managed Agents beta 会收到普通结构。

## 错误处理

使用 Files API 时的常见错误包括：

* **文件未找到（404）：** 指定的 `file_id` 不存在，或者您无权访问它。
* **无效的文件类型（400）：** 文件类型与内容块类型不匹配（例如，在文档块中使用图像文件）。
* **不可下载（400）：** 您上传的文件具有 `"downloadable": false`，无法下载。只有由 skills 或代码执行工具创建的文件才能被下载。
* **超出上下文窗口大小（400）：** 文件大于上下文窗口大小（例如，在 `/v1/messages` 请求中使用 500 MB 的纯文本文件）。
* **无效的文件名（400）：** 文件名不符合长度要求（1–255 个字符），或包含禁用字符（`<`、`>`、`:`、`"`、`|`、`?`、`*`、`\`、`/` 或 Unicode 字符 0–31）。
* **文件过大（413）：** 文件超过 500 MB 的限制。
* **超出存储限制（400）：** 您的组织已达到 1 TB 的存储限制。

```json Output
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "message": "File `file_011CNha8iCJcU1wXNR6q4V8w` not found."
  },
  "request_id": "req_011CQFYcrRp7mCHLDsAYT8Qt"
}
```

## 使用和计费

Files API 操作是免费的：

* 上传文件
* 下载文件
* 列出文件
* 获取文件元数据
* 删除文件

在 Messages 请求中使用的文件内容按输入令牌计费。

### 速率限制

与文件相关的 API 调用限制为每分钟约 500 个请求。如需申请更高的限制，请[联系销售](mailto:sales@anthropic.com)。

## 后续步骤

<CardGroup cols={3}>
  <Card title="PDF 支持" icon="file" href="https://platform.claude.com/docs/zh-CN/build-with-claude/pdf-support">
    使用 Claude 处理 PDF。从您的文档中提取文本、分析图表并理解视觉内容。
  </Card>

  <Card title="代码执行工具" icon="terminal" href="https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/code-execution-tool">
    在沙盒容器中运行 Python 和 Bash 代码，以分析数据、生成文件并迭代改进解决方案。
  </Card>

  <Card title="视觉" icon="image" href="https://platform.claude.com/docs/zh-CN/build-with-claude/vision">
    处理和分析视觉输入，并从图像生成文本和代码。
  </Card>
</CardGroup>

## 可用性

Files API在所有模型上可用。

### API 支持

* **[Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages)**：在 `document`、`image` 或 `container_upload` 块中通过 `file_id` 引用已上传的文件。
* **[Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview)**：将已上传的文件作为会话资源挂载到会话的沙箱中（只读，位于 `/mnt/session/uploads` 下），或在 `user.message` 事件的 `image` 或 `document` 块中引用 `file_id`。智能体写入 `/mnt/session/outputs/` 的文件可以通过 Files API 下载。

#### Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |
| [Managed Agents](https://platform.claude.com/docs/zh-CN/managed-agents/overview) | 可用 | 所有模型 |

#### [Microsoft Foundry (hosted on Anthropic)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-in-microsoft-foundry)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | 可用 | 所有模型 |

### 数据处理

[数据处理概览](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#feature-eligibility)

| 项目 | 零数据保留 | HIPAA |
| ----- | ----- | ----- |
| 状态 | 不具备资格 | 不具备资格 |
| 详细信息 | 文件会一直保留，直到被显式删除或达到其配置的过期时间。 [了解更多](https://platform.claude.com/docs/zh-CN/build-with-claude/files#data-retention) | — |

适用的端点：

* `/v1/files`
