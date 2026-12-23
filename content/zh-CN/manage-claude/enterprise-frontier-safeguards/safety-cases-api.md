---
title: Safety Cases API
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api
description: 使用 Compliance API 通过 HTTP 列出、读取和响应 Safety Case。
featureMetadata:
  status: beta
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
    Claude API: beta
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
---

假设 Anthropic 向您发送了一个 Safety Case，您的团队有 7 个日历日来注意到它、进行调查并作出响应。借助 Safety Cases API，您自己的工具可以找到每个新的 Safety Case、读取其被标记的消息，并发送您团队的响应。

该 API 处于测试阶段，是 [Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api) 的一部分。要了解您会收到哪些 Safety Case 以及您的团队如何审查它们，请参阅[审查 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases)。

<Warning>
  Enterprise Frontier Safeguards 处于测试阶段。它依据您与 Anthropic 之间的协议提供，例如“仅限内部使用”条款、[商业服务条款](https://www.anthropic.com/legal/commercial-terms)和[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)。
</Warning>

## 获取访问权限

要获取 Safety Cases API 的访问权限：

<Where cloud="claude" label="Claude Platform">

1. **开启 Compliance API。** 如果未开启，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。
2. **创建 Console Admin API 密钥。** 在 Safety Cases API 对您的组织可用期间，您创建的每个此类密钥都会获得对它的访问权限。因此，请限制可以创建和持有此类密钥的人员。以组织管理员身份，按照[为 Claude Console 组织创建密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization)进行操作。无需选择任何权限范围。

只有在该 API 对您的组织可用期间创建的密钥才能获得此访问权限。之前创建的密钥永远不会获得此访问权限。

要测试该密钥，请将 `ANTHROPIC_ADMIN_KEY` 设置为该密钥，然后[列出您的 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll)：

| 响应 | 含义及操作 |
| ----- | ----- |
| 200（即使列表为空） | 您的密钥可以列出 Safety Case。 |
| 401、403 或 404 | 您的密钥无法列出 Safety Case。请检查您是否发送了完整的密钥，然后创建另一个 Console Admin API 密钥并重试。 |
| 新密钥返回 403 或 404 | 该 API 对您的组织不可用。 |
| 您的组织加入父组织后返回 403 | 您在此之前创建的密钥会失去访问权限。请创建另一个 Console Admin API 密钥。 |

请删除您不需要的所有 Console Admin API 密钥。

该密钥只能访问其所属组织的 Safety Case，即使在父组织下也是如此。它还可以执行 [Console Admin API 密钥可以执行的所有其他操作](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#what-a-console-admin-api-key-works-with)，例如管理成员。它会自动获得以下权限范围：

| 权限范围 | 允许的操作 |
| ----- | ----- |
| `read:compliance_review_cases` | 列出和读取 Safety Case 和 Safety Notice，其中从不包含消息的提示或响应。 |
| `write:compliance_review_cases` | 响应 Safety Case。 |

要[读取被标记的消息](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)，请获取访问令牌。

其他一些密钥可以读取 Safety Case、Safety Notice 或被标记的消息：

* **Safety Case 和 Safety Notice：** 在该 API 可用的情况下，具有 [`read:org_audit`](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes#across-several-apis) 的密钥只能读取其自身组织的 Safety Case 和 Safety Notice。仅当该组织有父组织时，它们才能这样做。
* **被标记的消息：** 在某些组织中，具有 `read:org_audit` 的密钥还可以读取被标记的消息，具有 `read:compliance_user_data` 的密钥也可以。其中一些密钥可以访问其父组织下每个组织的被标记消息。

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

1. **开启 Compliance API。** 如果未开启，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。
2. **允许 IAM 操作。** 调用方 IAM 主体需要 [Safety Case 的 IAM 操作](https://platform.claude.com/docs/zh-CN/api/claude-platform-on-aws-iam-actions#safety-cases)以及每个调用方都需要的[两个 AWS STS 操作](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#iam-policies)。Safety Case 操作涵盖每个工作区，因此请限制获得这些操作的人员。
3. **选择基础 URL。** 使用任意区域的[基础 URL](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#making-requests)，因为每个基础 URL 都会返回所有区域的 Safety Case。
4. **使用您的 [AWS 凭据](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#authentication)进行身份验证。** 您不需要 `anthropic-workspace-id` 标头。
5. **调整示例。** 本页的示例将 Claude API 凭据发送到 `https://api.anthropic.com`。请在每个示例中使用您自己的凭据和基础 URL，就像[在 Claude Platform on AWS 上发出请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#making-requests)中的示例那样。

要测试您的访问权限，请[列出您的 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll)。200 响应表示您可以列出它们，即使列表为空。

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

1. **开启 Compliance API。** 如果未开启，请参阅[设置 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access#set-up-the-compliance-api)。
2. **授予 IAM 权限。** 调用方需要 [Safety Case 的权限](https://platform.claude.com/docs/zh-CN/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions#compliance)，`roles/claude.admin` 包含这些权限。这些权限涵盖每个工作区，因此请限制获得这些权限的人员。
3. **使用[不含工作区的基础 URL](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests)。** 将 API 的路径附加到其后，例如 `/v1/compliance/review/cases`。
4. **使用您的 [Google Cloud 凭据](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#authentication)进行身份验证。**
5. **调整示例。** 本页的示例将 Claude API 凭据发送到 `https://api.anthropic.com`。请在每个示例中使用您自己的凭据和基础 URL，就像[在 Claude Models on Google Cloud (Anthropic managed) 上发出请求](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#making-requests)中的示例那样。

要测试您的访问权限，请[列出您的 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#poll)。200 响应表示您可以列出它们，即使列表为空。

</Where>

请在每个请求中发送 [`anthropic-version`](https://platform.claude.com/docs/zh-CN/api/versioning) 标头。如果请求失败，请参阅 [Safety Cases API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting)。

## 轮询 Safety Case

请定期检查 Safety Cases API 中是否有新的 Safety Case，以便您能够及时响应。

首次运行时，请省略 `updated_at[gte]`。然后，存储您已读取的最大 `updated_at`，并在下次运行时将其作为 `updated_at[gte]` 发送：

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS -G \
    "https://api.anthropic.com/v1/compliance/review/cases" \
    --data-urlencode "updated_at[gte]=2026-11-23T18:15:34Z" \
    -d "order_by=updated_at" \
    -d "order=asc" \
    -d "limit=100" \
    -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # 会根据需要获取更多页面，因此 `--limit` 设置的是每页大小，而非总数。
  ANTHROPIC_API_KEY="$ANTHROPIC_ADMIN_KEY" ant beta:compliance:review:cases list \
    --updated-at-gte 2026-11-23T18:15:34Z \
    --order-by updated_at \
    --order asc \
    --limit 100
  ```

  ```python Python
  client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_ADMIN_KEY"])

  cases = client.beta.compliance.review.cases.list(
      updated_at_gte="2026-11-23T18:15:34Z",
      order_by="updated_at",
      order="asc",
      limit=100,
  )

  # 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  for case in cases:
      print(case.id, case.status.type, case.updated_at)
  ```

  ```typescript TypeScript
  const client = new Anthropic({ apiKey: process.env.ANTHROPIC_ADMIN_KEY });

  const cases = await client.beta.compliance.review.cases.list({
    "updated_at[gte]": "2026-11-23T18:15:34Z",
    order_by: "updated_at",
    order: "asc",
    limit: 100
  });

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  for await (const reviewCase of cases) {
    console.log(reviewCase.id, reviewCase.status.type, reviewCase.updated_at);
  }
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Compliance.Review;
  using Anthropic.Models.Beta.Compliance.Review.Cases;

  AnthropicClient client = new() { ApiKey = Environment.GetEnvironmentVariable("ANTHROPIC_ADMIN_KEY") };

  var page = await client.Beta.Compliance.Review.Cases.List(
      new()
      {
          UpdatedAtGte = DateTimeOffset.Parse("2026-11-23T18:15:34Z"),
          OrderBy = BetaComplianceReviewCaseOrderBy.UpdatedAt,
          Order = BetaComplianceReviewOrder.Asc,
          Limit = 100,
      }
  );

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  await foreach (var reviewCase in page.Paginate())
  {
      Console.WriteLine($"{reviewCase.ID} {reviewCase.Status.Type.Raw()} {reviewCase.UpdatedAt}");
  }
  ```

  ```go Go
  client := anthropic.NewClient(option.WithAPIKey(os.Getenv("ANTHROPIC_ADMIN_KEY")))

  cases := client.Beta.Compliance.Review.Cases.ListAutoPaging(
  	context.Background(),
  	anthropic.BetaComplianceReviewCaseListParams{
  		UpdatedAtGte: anthropic.Time(time.Date(2026, time.November, 23, 18, 15, 34, 0, time.UTC)),
  		OrderBy:      anthropic.BetaComplianceReviewCaseOrderByUpdatedAt,
  		Order:        anthropic.BetaComplianceReviewOrderAsc,
  		Limit:        anthropic.Int(100),
  	},
  )

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  for cases.Next() {
  	reviewCase := cases.Current()
  	fmt.Println(reviewCase.ID, reviewCase.Status.Type, reviewCase.UpdatedAt)
  }
  if err := cases.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.compliance.review.BetaComplianceReviewOrder;
  import com.anthropic.models.beta.compliance.review.cases.BetaComplianceReviewCaseOrderBy;
  import com.anthropic.models.beta.compliance.review.cases.CaseListParams;
  import java.time.OffsetDateTime;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .apiKey(System.getenv("ANTHROPIC_ADMIN_KEY"))
          .build();

      var params = CaseListParams.builder()
          .updatedAtGte(OffsetDateTime.parse("2026-11-23T18:15:34Z"))
          .orderBy(BetaComplianceReviewCaseOrderBy.UPDATED_AT)
          .order(BetaComplianceReviewOrder.ASC)
          .limit(100)
          .build();
      var cases = client.beta().compliance().review().cases().list(params);

      // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
      for (var reviewCase : cases.autoPager()) {
          IO.println(reviewCase.id() + " " + reviewCase.status().type() + " " + reviewCase.updatedAt());
      }
  }
  ```

  ```php PHP
  $client = new Client(apiKey: getenv('ANTHROPIC_ADMIN_KEY') ?: null);

  $cases = $client->beta->compliance->review->cases->list(
      updatedAtGte: new \DateTimeImmutable('2026-11-23T18:15:34Z'),
      orderBy: 'updated_at',
      order: 'asc',
      limit: 100,
  );

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  foreach ($cases->pagingEachItem() as $case) {
      echo $case->id, ' ', $case->status->type, ' ', $case->updatedAt->format(\DateTimeInterface::ATOM), PHP_EOL;
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(api_key: ENV.fetch("ANTHROPIC_ADMIN_KEY"))

  cases = client.beta.compliance.review.cases.list(
    updated_at_gte: Time.utc(2026, 11, 23, 18, 15, 34),
    order_by: :updated_at,
    order: :asc,
    limit: 100
  )

  # 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  cases.auto_paging_each do |review_case|
    puts "#{review_case.id} #{review_case.status.type} #{review_case.updated_at}"
  end
  ```

  ```rust Rust
  // cargo add anthropic --features admin
  use anthropic::{
      ClientBuilder, Timestamp,
      types::beta::compliance::review::{
          BetaComplianceReviewOrder,
          cases::{BetaComplianceReviewCaseOrderBy, CaseListParams},
      },
  };

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let admin_key = std::env::var("ANTHROPIC_ADMIN_KEY")?;
      let client = ClientBuilder::from_env().api_key(admin_key).build()?;

      let review = client.beta().compliance().review();
      let params = CaseListParams::new()
          .updated_at_gte("2026-11-23T18:15:34Z".parse::<Timestamp>()?)
          .order_by(BetaComplianceReviewCaseOrderBy::UpdatedAt)
          .order(BetaComplianceReviewOrder::Asc)
          .limit(100);

      // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
      let mut cases = review.cases().list(params).auto_pager();
      while let Some(case) = cases.try_next().await? {
          println!("{} {} {}", case.id, case.status.kind(), case.updated_at);
      }
      Ok(())
  }
  ```
</CodeGroup>

```json Response
{
  "data": [
    {
      "type": "compliance_review_case",
      "id": "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
      "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
      "status": { "type": "open" },
      "created_at": "2026-11-23T18:42:07.106255Z",
      "updated_at": "2026-11-23T18:42:07.106255Z",
      "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
      "policy_categories": ["cyber"],
      "enforcement_action": null,
      "transcripts": [
        {
          "item_id": "msg_01XFDUDYJgAACzvnptvVoYEL",
          "user_profile_id": null
        }
      ]
    }
  ],
  "next_page": null
}
```

此请求会返回自该时间以来开启、关闭或收到 Safety Notice 的 Safety Case。要读取单个 Safety Case，请发送 `GET /v1/compliance/review/cases/{case_id}`。

构建轮询作业时，请遵循以下建议：

* **读取每一页。** 要读取下一页，请将 `next_page` 作为 `page` 发送，直到请求返回的 `next_page` 为 `null`。即使设置了 `next_page`，页面也可能条目很少或为空。
* **不要在多次运行之间保留 `next_page`。** 它仅在一次列表结果内有效，如果筛选条件或排序不同，API 会以 400 错误拒绝它。
* **按 `id` 更新您的每个 Safety Case 副本。** API 还会返回比您发送的时间稍早的 Safety Case，并且在 Safety Case 关闭或收到 Safety Notice 时会再次返回它。
* **按 `updated_at` 而不是 `created_at` 进行筛选。** 按 `created_at` 筛选会遗漏在您首次读取后关闭或收到 Safety Notice 的 Safety Case，并且可能会遗漏新的 Safety Case。

已关闭的 Safety Case 的 `status.type` 设置为 `closed`，`status.reason.type` 说明关闭原因：

| `status.reason.type` | 含义 |
| ----- | ----- |
| `responded` | Anthropic 已收到您的响应。 |
| `window_ended` | Anthropic 在 `created_at` 之后的 7 个日历日内未收到有效响应。 |
| `ended_by_anthropic` | Anthropic 在此之前结束了该 Safety Case。 |

Anthropic 可能会新增字段、`policy_categories` 值、`enforcement_action` 类型和关闭原因，因此请接受您不认识的字段和值。

### 轮询 Safety Notice

Safety Notice 是 Anthropic 发送的关于您的一个或多个 Safety Case 或关于您整个组织的消息。它可能要求在指定时间之前作答。其 `kind.type` 说明了 Safety Notice 的类型：

| `kind.type` | 含义 |
| ----- | ----- |
| `response_requested` | 要求您响应的请求。要答复，请[响应 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#respond)。 |
| `warning` | 警告。 |
| `question` | 问题。要答复，请联系您的 Anthropic 客户团队。 |

Anthropic 可能会新增其他类型，因此请接受您不认识的值。不要依赖 Safety Notice 来提醒您处于开启状态的 Safety Case：在您的 Case 存储桶中没有文件的 Safety Case 不会收到自动提醒。

要读取 Safety Notice，请轮询 `GET /v1/compliance/review/notices`：

* **发送 `created_at[gte]` 和 `order=asc`，** 并存储您已读取的最大 `created_at`。Safety Notice 没有 `updated_at` 或 `order_by`，并且永远不会更改。
* **读取每一页，** 就像读取 Safety Case 一样。
* **按 `id` 匹配 Safety Notice，** 因为结果可能会重复。

Safety Notice 列表如下所示：

```json Response
{
  "data": [
    {
      "type": "compliance_review_notice",
      "id": "rvn_01Jt5Yw2MnQx8VbK4zRcHd6F",
      "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
      "case_ids": ["rvc_01Hq3Zt8KpWv5NcR2yLbXs7D"],
      "kind": { "type": "response_requested" },
      "created_at": "2026-11-27T18:00:00Z",
      "message": "Anthropic has found no valid response to the Case in case_ids. Review the Case and write your response file before the time in respond_by. If you wrote a valid response file in the last hour, ignore this notice.",
      "respond_by": "2026-11-30T18:42:07Z"
    }
  ],
  "next_page": null
}
```

如果 Safety Notice 没有截止时间，`respond_by` 为 `null`。[Safety Notice 文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#notice)具有相同的字段，但不包含 `type` 和 `organization_id`，并包含 `schema_version`。

### 字段与文件的区别

Anthropic 还可以将 Safety Case 以 [Safety Case 文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files)的形式写入您自己云账户中的存储桶。这些文件是读取和响应 Safety Case 的另一种方式。文件使用 API 的字段名称，但存在以下区别：

| 在 API 中 | 在 [Safety Case 文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#safety-case-file)中 |
| ----- | ----- |
| `type`、`organization_id` | 不在文件中 |
| 如果没有，或者消息已超过 28 天，`transcripts[].user_profile_id` 为 `null` | 如果没有，则省略该键 |
| 不在 API 中 | `schema_version`、`transcripts[].object_key`、`derived_data_object_keys` |
| 已关闭的 Safety Case 始终具有 `status.reason` | `status.reason` 可以为 `null` |
| 当 Safety Notice 提及该 Safety Case 时，`updated_at` 也会更改 | 仅当 Anthropic 写入文件时，`updated_at` 才会更改 |
| 时间精确到秒的小数部分 | 时间精确到整秒。`created_at` 可能稍早。 |

## 读取消息

要调查 Safety Case，请读取其在 `transcripts` 中列出的被标记消息。

消息会过期，因此请在 Safety Case 送达后立即读取并保存每条消息。读取会在 `content_expires_at` 中返回消息的过期时间。该时间最多为消息自身的 `created_at` 之后的 28 天，并且处于开启状态的 Safety Case 不会延长该时间。消息可能在该时间之前就无法读取。

<Where cloud="claude" label="Claude Platform">

要读取消息，请获取具有 `flagged_messages:read` 权限范围的访问令牌。您需要在 Claude Console 组织中拥有[管理员角色](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#organization-roles-and-permissions)。通过以下方式之一获取令牌：

* **在您自己的计算机上进行 CLI 登录：** 登录会使 `flagged-messages` 成为您计算机上每个客户端的[活动配置文件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#interactive-login)。其令牌只能读取被标记的消息，因此使用它的其他请求会失败。要登录，请运行 `ant auth login --profile flagged-messages --scope flagged_messages:read`。
* **为工作负载使用 “Workload Identity Federation”（工作负载身份联合）：** 在 Claude Console 中，使用该权限范围[创建联合规则](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#set-up-federation)。将该规则匹配到一个确切的工作负载身份。该规则的服务账户也需要管理员角色。

该令牌涵盖其组织中的每个工作区，即使您是为一个工作区获取的它。

CLI 和 SDK 会从您的登录或联合设置中获取令牌。请取消设置 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` 以及任何其他[会覆盖该令牌](https://platform.claude.com/docs/zh-CN/manage-claude/wif-reference#credential-precedence)的变量。

</Where>

要读取消息，请发送其 `item_id`：

<CodeGroup>
  <CodeGroupItem>
    在 Claude API 上，此请求发送来自 [CLI 登录](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#read-a-message)的令牌。工作负载则改为在 `Bearer` 之后发送其[联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)。在云平台上，请发送该平台的凭据。

    ```bash cURL
    curl --fail-with-body -sS \
      "https://api.anthropic.com/v1/compliance/review/items/msg_01XFDUDYJgAACzvnptvVoYEL" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:compliance:review:items retrieve --item-id msg_01XFDUDYJgAACzvnptvVoYEL
  ```

  ```python Python
  client = anthropic.Anthropic()

  item = client.beta.compliance.review.items.retrieve("msg_01XFDUDYJgAACzvnptvVoYEL")

  print(item.to_json())
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const item = await client.beta.compliance.review.items.retrieve(
    "msg_01XFDUDYJgAACzvnptvVoYEL"
  );

  console.log(JSON.stringify(item, null, 2));
  ```

  ```csharp C#
  AnthropicClient client = new();

  var item = await client.Beta.Compliance.Review.Items.Retrieve("msg_01XFDUDYJgAACzvnptvVoYEL");

  Console.WriteLine(item);
  ```

  ```go Go
  client := anthropic.NewClient()

  item, err := client.Beta.Compliance.Review.Items.Get(
  	context.Background(),
  	"msg_01XFDUDYJgAACzvnptvVoYEL",
  	anthropic.BetaComplianceReviewItemGetParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(item.RawJSON())
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  var item = client.beta().compliance().review().items().retrieve("msg_01XFDUDYJgAACzvnptvVoYEL");

  IO.println(item);
  ```

  ```php PHP
  $client = new Client();

  $item = $client->beta->compliance->review->items->retrieve('msg_01XFDUDYJgAACzvnptvVoYEL');

  echo json_encode($item, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  item = client.beta.compliance.review.items.retrieve("msg_01XFDUDYJgAACzvnptvVoYEL")

  puts item.to_json
  ```

  ```rust Rust
  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let client = Client::from_env()?;

      let items = client.beta().compliance().review().items();
      let item = items.retrieve("msg_01XFDUDYJgAACzvnptvVoYEL").await?;

      println!("{}", serde_json::to_string_pretty(&item)?);
      Ok(())
  }
  ```
</CodeGroup>

响应包含该消息以及 Anthropic 记录的发送者：

```json Response
{
  "type": "compliance_review_item",
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
  "created_at": "2026-11-23T17:58:12.482913Z",
  "content_expires_at": "2026-12-21T17:58:12.482913Z",
  "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
  "actor": {
    "type": "user_actor",
    "user_id": "user_01JkWm4Rt7YpXc2NvBq9sZdH",
    "email_address": "user@example.com"
  },
  "user_profile_id": null,
  "read_reason": { "type": "safeguards_review" },
  "details": {
    "type": "message",
    "message_id": "msg_01XFDUDYJgAACzvnptvVoYEL",
    "model": "claude-opus-5-6",
    "content": {
      "type": "create_message",
      "request": {
        "model": "claude-opus-5-6",
        "max_tokens": 1024,
        "messages": [{ "role": "user", "content": "Hello, Claude" }]
      },
      "response": {
        "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
        "type": "message",
        "role": "assistant",
        "content": [{ "type": "text", "text": "Hello! How can I help you today?" }]
      }
    },
    "content_unavailable_reason": null
  }
}
```

`details.content` 包含存储的请求和响应。如果未存储任何响应，其 `response` 为 `null`。该内容不是完全一致的副本，因为 Anthropic 会进行以下更改：

* 将部分 URL 截断为其主机名
* 遮盖 MCP 服务器令牌
* 移除思考块
* 可能将图像或文档替换为调整大小后的图像或占位符

Anthropic 可能会新增其他 `actor`、`read_reason` 和 `content_unavailable_reason` 类型，因此请接受您不认识的类型。如果读取返回错误或没有内容，请参阅 [Safety Cases API 故障排除](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting)。

<Where cloud="claude" label="Claude Platform">

使用完 CLI 登录后，请运行 `ant auth logout --profile flagged-messages` 并[切换回您之前的 CLI 配置文件](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication#switch-between-workspaces)。如果您没有其他配置文件，请改为运行 `ant auth logout --all`。

</Where>

### 识别发送者

Anthropic 在 `actor` 中为每条消息最多记录一个发送者。如果 Anthropic 未记录任何发送者，`actor` 为 `null`。

<Where cloud="claude" label="Claude Platform">

`actor` 的类型取决于发送者：

| 发送者 | `actor` |
| ----- | ----- |
| [个人密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)或用户登录 | `user_actor`，包含该账户的 `user_id` 和 `email_address` |
| 工作区密钥 | `api_actor`，包含该密钥的 `api_key_id` |
| 服务账户 | `service_account_actor`，包含其 `service_account_id` |

`user_actor` 标识该账户，而不是编写提示的人员。在没有父组织的组织中，`email_address` 始终为 `null`，在其他组织中可能为 `null`。

</Where>

<Where cloud="aws" label="Claude Platform on AWS">

发送者是 `federated_actor`，它指明了 AWS 调用方：

| 字段 | 包含的内容 |
| ----- | ----- |
| `provider.signed_principal` | IAM 主体的 ARN，由 AWS 签名。 |
| `subject` | 调用方的标识符。如果它是角色会话的 ARN，则会话名称可能是由调用方选择的。 |

</Where>

<Where cloud="gcp" label="Claude Models on Google Cloud (Anthropic managed)">

发送者是 `federated_actor`，它指明了 Google Cloud 调用方：

| 字段 | 包含的内容 |
| ----- | ----- |
| `subject` | 调用方的标识符 |
| `provider.project_number` | 项目编号 |

</Where>

要找到编写提示的人员，请使用您自己的日志（请参阅[记录消息 ID](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#log-message-ids)）。

### 消息读取的限制

<Where cloud="claude" label="Claude Platform">

访问令牌只能读取您的某个 Safety Case 所列出的消息。

您能否读取使用[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)发送的消息取决于凭据：

* **访问令牌**无法读取此类消息。该请求会返回 404 错误。如果该工作区有 Case 存储桶，Anthropic 会将该消息的[对话记录文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript)写入该工作区的 [Case 存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/faq#glossary)。
* **某些 Enterprise Admin API 密钥**在某些组织中可以读取此类消息（请参阅[获取访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-cases-api#get-access)）。

使用可以读取此类消息的密钥时，您在 `anthropic-user-profile-id` 标头中发送的内容取决于消息：

* **带有用户配置文件的消息：** 发送该用户配置文件的 ID。缺失的 ID 或其他用户配置文件的 ID 会返回 404 错误。
* **任何其他消息：** 省略该标头。发送 ID 的读取会返回 404 错误。

</Where>

<Where cloud="aws gcp" label="Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed)">

以下限制适用于每次读取：

* **列出的消息：** 仅当您的某个 Safety Case 列出了某条消息时，您才能读取该消息。
* **用户配置文件：** 您无法读取使用用户配置文件发送的消息。如果该工作区有 Case 存储桶，请使用该存储桶中该消息的[对话记录文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/safety-case-files#transcript)。
* **速率限制：** 您的组织每分钟可以发送 40 次消息读取。超出该限制的读取会返回 429 错误。

请在每次消息读取中省略 `anthropic-user-profile-id` 标头，因为发送该标头的读取会失败。

</Where>

## 响应 Safety Case

调查 Safety Case 后，请进行响应以告知 Anthropic 您的调查结果。[响应 Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#respond-to-a-case) 说明了响应所确认的内容，[如果您不响应](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/flagged-cases#if-you-dont-respond) 说明了未响应时会发生的情况。

<Warning>
  响应会关闭 Safety Case，因此您之后无法更改您的响应。
</Warning>

请在 Safety Case 的 `created_at` 之后的 7 个日历日内发送一个请求：

<CodeGroup>
  ```bash cURL
  curl --fail-with-body -sS \
    "https://api.anthropic.com/v1/compliance/review/cases/rvc_01Hq3Zt8KpWv5NcR2yLbXs7D/respond" \
    -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{
      "determination": "violation",
      "policy_categories": ["cyber"]
    }'
  ```

  ```bash CLI
  ANTHROPIC_API_KEY="$ANTHROPIC_ADMIN_KEY" ant beta:compliance:review:cases respond \
    --case-id rvc_01Hq3Zt8KpWv5NcR2yLbXs7D \
    --determination violation \
    --policy-category cyber
  ```

  ```python Python
  client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_ADMIN_KEY"])

  case = client.beta.compliance.review.cases.respond(
      "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
      determination="violation",
      policy_categories=["cyber"],
  )

  print(case.status.type)
  ```

  ```typescript TypeScript
  const client = new Anthropic({ apiKey: process.env.ANTHROPIC_ADMIN_KEY });

  const reviewCase = await client.beta.compliance.review.cases.respond(
    "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
    { determination: "violation", policy_categories: ["cyber"] }
  );

  console.log(reviewCase.status.type);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.Compliance.Review.Cases;

  AnthropicClient client = new() { ApiKey = Environment.GetEnvironmentVariable("ANTHROPIC_ADMIN_KEY") };

  var reviewCase = await client.Beta.Compliance.Review.Cases.Respond(
      "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
      new()
      {
          Determination = BetaComplianceReviewDetermination.Violation,
          PolicyCategories = [BetaComplianceReviewViolatedPolicyCategory.Cyber],
      }
  );

  Console.WriteLine(reviewCase.Status.Type.Raw());
  ```

  ```go Go
  client := anthropic.NewClient(option.WithAPIKey(os.Getenv("ANTHROPIC_ADMIN_KEY")))

  reviewCase, err := client.Beta.Compliance.Review.Cases.Respond(
  	context.Background(),
  	"rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
  	anthropic.BetaComplianceReviewCaseRespondParams{
  		Determination: anthropic.BetaComplianceReviewDeterminationViolation,
  		PolicyCategories: []anthropic.BetaComplianceReviewViolatedPolicyCategory{
  			anthropic.BetaComplianceReviewViolatedPolicyCategoryCyber,
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(reviewCase.Status.Type)
  ```

  ```java Java
  import com.anthropic.models.beta.compliance.review.cases.BetaComplianceReviewDetermination;
  import com.anthropic.models.beta.compliance.review.cases.BetaComplianceReviewViolatedPolicyCategory;
  import com.anthropic.models.beta.compliance.review.cases.CaseRespondParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.builder()
          .apiKey(System.getenv("ANTHROPIC_ADMIN_KEY"))
          .build();

      var params = CaseRespondParams.builder()
          .caseId("rvc_01Hq3Zt8KpWv5NcR2yLbXs7D")
          .determination(BetaComplianceReviewDetermination.VIOLATION)
          .addPolicyCategory(BetaComplianceReviewViolatedPolicyCategory.CYBER)
          .build();
      var reviewCase = client.beta().compliance().review().cases().respond(params);

      IO.println(reviewCase.status().type());
  }
  ```

  ```php PHP
  $client = new Client(apiKey: getenv('ANTHROPIC_ADMIN_KEY') ?: null);

  $case = $client->beta->compliance->review->cases->respond(
      'rvc_01Hq3Zt8KpWv5NcR2yLbXs7D',
      determination: 'violation',
      policyCategories: ['cyber'],
  );

  echo $case->status->type, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new(api_key: ENV.fetch("ANTHROPIC_ADMIN_KEY"))

  review_case = client.beta.compliance.review.cases.respond(
    "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
    determination: :violation,
    policy_categories: [:cyber]
  )

  puts review_case.status.type
  ```

  ```rust Rust
  use anthropic::{
      ClientBuilder,
      types::beta::compliance::review::cases::{
          BetaComplianceReviewDetermination, BetaComplianceReviewViolatedPolicyCategory,
          CaseRespondParams,
      },
  };

  #[tokio::main]
  async fn main() -> anyhow::Result<()> {
      let admin_key = std::env::var("ANTHROPIC_ADMIN_KEY")?;
      let client = ClientBuilder::from_env().api_key(admin_key).build()?;

      let review = client.beta().compliance().review();
      let params = CaseRespondParams::builder()
          .case_id("rvc_01Hq3Zt8KpWv5NcR2yLbXs7D")
          .determination(BetaComplianceReviewDetermination::Violation)
          .policy_categories([BetaComplianceReviewViolatedPolicyCategory::Cyber])
          .build();
      let case = review.cases().respond(params).await?;

      println!("{}", case.status.kind());
      Ok(())
  }
  ```
</CodeGroup>

`determination` 为必填项，使用 `violation` 时 `policy_categories` 也为必填项，`verdicts` 为可选项：

| 字段 | 发送的内容 |
| ----- | ----- |
| `determination` | 针对整个 Safety Case 的 `violation` 或 `no_violation` |
| `policy_categories` | 使用 `violation` 时，提供您确认的一到四个类别，例如 `cyber`，如果没有合适的类别则使用 `other`。`benign` 和 `undetermined` 会返回 400 错误。使用 `no_violation` 时，请省略该字段或发送空列表。 |
| `verdicts` | 若要分别判定各条消息，请提供一个列表，其中每项包含 `item_id`、`determination` 和 `policy_category`（一个类别或 `null`，使用 `no_violation` 时始终为 `null`）。 |

200 响应会返回已关闭的 Safety Case，其 `status.reason.type` 设置为 `responded`。这表示 Anthropic 已收到您的响应。

Anthropic 以第一个响应为准，无论它是通过 API 还是以文件形式送达：

| 您接下来发送的内容 | API 返回的内容 |
| ----- | ----- |
| 再次发送相同的响应 | 200 响应。不会更改任何内容，因此可以安全地重试。 |
| 对已关闭的 Safety Case 发送任何其他有效响应 | 400 错误，其 `error.details.error_code` 设置为 `case_closed`。 |

## 可用性

Safety Cases API在所有模型上处于 beta 阶段。

### API 支持

#### Claude API、[Claude Platform on AWS](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws)、[Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed)

| API | 状态 | 模型 |
| ----- | ----- | ----- |
| [Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) | Beta | [所有模型](https://platform.claude.com/docs/zh-CN/models/overview) |
