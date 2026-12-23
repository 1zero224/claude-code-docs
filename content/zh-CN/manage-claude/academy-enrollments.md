---
title: 使用 Admin API 读取 Claude Academy 注册记录
url: https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments
description: 列出您的 Claude Enterprise 组织中哪些成员参加了哪些 Claude Academy 课程。读取自上次运行以来发生的变化。
---

[Claude Academy](https://academy.claude.com) 是 Anthropic 提供 Claude 使用课程的网站。“Enrollment”（注册记录）是一名成员在一门课程中的记录。Admin API 会列出您组织的注册记录，以便您自己的系统能够显示谁参加了哪门课程以及谁完成了课程。

## 何时使用注册记录端点

在以下情况下使用注册记录端点：

* 希望您的学习管理系统显示成员已完成的 Claude Academy 课程
* 希望将已完成的课程与您自己的团队或部门列表进行匹配
* 希望对获得徽章的成员给予认可

如需在不编写代码的情况下查看您组织的报告，请[在 Claude Academy 中找到 **组织报告**](https://academy.claude.com/help/faq#org-reports-access)。

注册记录端点仅适用于 Claude Enterprise 组织。启用了 HIPAA 就绪的组织无法使用该端点。

## 开始之前

您需要：

* **一个 Enterprise Admin API 密钥**，具有 [`read:academy` 作用域](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes#admin-api-claude-academy-enrollments)。请让您组织的[主所有者](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#organization-roles)[在 claude.ai 中创建一个](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。您无法向现有密钥添加该作用域，并且该密钥只能读取创建它的组织。
* **最新版本的 SDK 或 `ant` CLI**（如果您使用的话）。请参阅[客户端 SDK](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/overview#client-sdks) 或 [CLI 安装](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/quickstart#installation)。

任何拥有该密钥的人都可以读取您成员的电子邮件地址和课程记录，因此请将其存储在密钥管理器中。示例从 `ANTHROPIC_API_KEY` 环境变量中读取密钥。

## 列出注册记录

此请求列出注册记录，从最早发生变化的那一条开始。按此顺序，您下次运行时可以从您读取的最后一条注册记录开始，并[仅读取发生变化的内容](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments#read-changes)：

<CodeGroup>
  ```bash cURL
  # 返回一页结果。如需获取下一页，请发送相同的请求，并将 `page` 设为响应中的 `next_page`。在最后一页，`next_page` 为 `null`。
  curl --fail-with-body -sS -G \
    "https://api.anthropic.com/v1/organizations/academy/enrollments" \
    -d "order_by=updated_at" \
    -d "order=asc" \
    -d "limit=1000" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # 会根据需要自动获取更多页面，因此 `--limit` 设置的是每页大小，而非总数。
  ant organization:academy:enrollments list \
    --order-by updated_at \
    --order asc \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  enrollments = client.organization.academy.enrollments.list(
      order_by="updated_at", order="asc", limit=1000
  )

  # 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  for enrollment in enrollments:
      if enrollment.actor.type == "user_actor":
          print(
              f"{enrollment.actor.user_id}: {enrollment.course_id} "
              f"({enrollment.status.type}, {enrollment.updated_at.isoformat()})"
          )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const enrollments = await client.organization.academy.enrollments.list({
    order_by: "updated_at",
    order: "asc",
    limit: 1000
  });

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  for await (const enrollment of enrollments) {
    if (enrollment.actor.type === "user_actor") {
      console.log(
        `${enrollment.actor.user_id}: ${enrollment.course_id} (${enrollment.status.type}, ${enrollment.updated_at})`
      );
    }
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Academy.Enrollments;

  AnthropicClient client = new();

  var page = await client.Organization.Academy.Enrollments.List(new()
  {
      OrderBy = AcademyEnrollmentListOrderBy.UpdatedAt,
      Order = AcademyEnrollmentListOrder.Asc,
      Limit = 1000,
  });

  // 会根据需要自动获取更多页，因此 `Limit` 设置的是每页大小，而非总数。
  await foreach (var enrollment in page.Paginate())
  {
      if (enrollment.Actor.TryPickUser(out var user))
      {
          Console.WriteLine($"{user.UserID}: {enrollment.CourseID} ({enrollment.Status.Type.Raw()}, {enrollment.UpdatedAt:O})");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  enrollments := client.Organization.Academy.Enrollments.ListAutoPaging(
  	context.Background(),
  	anthropic.OrganizationAcademyEnrollmentListParams{
  		OrderBy: anthropic.OrganizationAcademyEnrollmentListParamsOrderByUpdatedAt,
  		Order:   anthropic.OrganizationAcademyEnrollmentListParamsOrderAsc,
  		Limit:   anthropic.Int(1000),
  	},
  )

  // 会根据需要自动获取更多页，因此 `Limit` 设置的是每页大小，而非总数。
  for enrollments.Next() {
  	enrollment := enrollments.Current()
  	if enrollment.Actor.Type == "user_actor" {
  		fmt.Printf("%s: %s (%s, %s)\n", enrollment.Actor.UserID, enrollment.CourseID, enrollment.Status.Type, enrollment.UpdatedAt.Format(time.RFC3339Nano))
  	}
  }
  if err := enrollments.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.academy.enrollments.EnrollmentListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = EnrollmentListParams.builder()
          .orderBy(EnrollmentListParams.OrderBy.UPDATED_AT)
          .order(EnrollmentListParams.Order.ASC)
          .limit(1000)
          .build();
      var enrollments = client.organization().academy().enrollments().list(params);

      // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
      for (var enrollment : enrollments.autoPager()) {
          enrollment.actor().user().ifPresent(user ->
              IO.println(user.userId() + ": " + enrollment.courseId() + " (" + enrollment.status().type().asString() + ", " + enrollment.updatedAt() + ")")
          );
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $enrollments = $client->organization->academy->enrollments->list(
      orderBy: 'updated_at',
      order: 'asc',
      limit: 1000,
  );

  // 会根据需要自动获取更多页，因此 `limit` 设置的是每页大小，而非总数。
  foreach ($enrollments->pagingEachItem() as $enrollment) {
      if ($enrollment->actor->type === 'user_actor') {
          echo "{$enrollment->actor->userID}: {$enrollment->courseID} ({$enrollment->status->type}, {$enrollment->updatedAt->format(\DateTimeInterface::RFC3339_EXTENDED)})\n";
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  enrollments = client.organization.academy.enrollments.list(
    order_by: :updated_at,
    order: :asc,
    limit: 1000
  )

  # 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  enrollments.auto_paging_each do |enrollment|
    if enrollment.actor.type == :user_actor
      puts "#{enrollment.actor.user_id}: #{enrollment.course_id} (#{enrollment.status.type}, #{enrollment.updated_at.iso8601(3)})"
    end
  end
  ```

  ```rust Rust
  use anthropic::types::organization::academy::enrollments::{
      AcademyEnrollmentActor, EnrollmentListOrder, EnrollmentListOrderBy, EnrollmentListParams,
  };

  // cargo add anthropic --features admin
  let client = anthropic::Client::from_env()?;

  let params = EnrollmentListParams::new()
      .order_by(EnrollmentListOrderBy::UpdatedAt)
      .order(EnrollmentListOrder::Asc)
      .limit(1000);
  let mut enrollments = client
      .organization()
      .academy()
      .enrollments()
      .list(params)
      .auto_pager();

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  while let Some(enrollment) = enrollments.try_next().await? {
      if let AcademyEnrollmentActor::User(user) = &enrollment.actor {
          println!(
              "{}: {} ({}, {})",
              user.user_id,
              enrollment.course_id,
              enrollment.status.kind(),
              enrollment.updated_at
          );
      }
  }
  ```
</CodeGroup>

```json Response
{
  "data": [
    {
      "type": "academy_enrollment",
      "id": "acen_01HXYZABCDEFGH",
      "actor": {
        "type": "user_actor",
        "user_id": "user_01J3K4L5M6N7P8",
        "email_address": "sam@example.com"
      },
      "course_id": "acco_tk9do23ky8ac",
      "course_title": "Claude Code 101",
      "status": {
        "type": "completed",
        "completed_at": "2026-10-08T18:04:00Z"
      },
      "created_at": "2026-10-03T16:20:00Z",
      "updated_at": "2026-10-08T18:04:10.250000Z",
      "badge_issued_at": "2026-10-08T18:04:10Z"
    }
  ],
  "next_page": null
}
```

有关每个字段包含的内容，请参阅[注册记录字段](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments/fields-and-rules#fields)。Anthropic 可能会添加新的 actor 类型，因此在读取 actor 的其他字段之前，请检查 `actor.type` 是否为 `user_actor`。

如果 `data` 为空，则表示没有[计入您组织](https://platform.claude.com/docs/zh-CN/manage-claude/academy-enrollments/fields-and-rules#listed-enrollments)的注册记录。

## 检查完成情况和徽章

在每条注册记录中，检查您想了解的内容：

* **成员是否已完成课程：** 检查 `status.type` 是否为 `completed`。不要改为检查徽章，因为有些课程没有徽章，而且徽章可能会被删除或撤销。
* **成员是否以及何时获得了该课程的徽章：** 读取 `badge_issued_at` (csharp, go: `BadgeIssuedAt`; java: `badgeIssuedAt()`; php: `badgeIssuedAt`)。

## 仅读取发生变化的内容

之后每次运行时，按您目前已读取的最大 `updated_at` (csharp, go: `UpdatedAt`; java: `updatedAt()`; php: `updatedAt`) 进行过滤。此请求列出自那以后发生变化的注册记录：

<CodeGroup>
  ```bash cURL
  # 返回一页结果。如需获取下一页，请发送相同请求，并将 `page` 设置为响应中的 `next_page`。在最后一页，`next_page` 为 `null`。
  curl --fail-with-body -sS -G \
    "https://api.anthropic.com/v1/organizations/academy/enrollments" \
    -d "updated_at[gte]=2026-10-08T18:04:10.250000Z" \
    -d "order_by=updated_at" \
    -d "order=asc" \
    -d "limit=1000" \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21"
  ```

  ```bash CLI
  # 会根据需要自动获取更多页，因此 `--limit` 设置的是每页大小，而非总数。
  ant organization:academy:enrollments list \
    --updated-at-gte 2026-10-08T18:04:10.250000Z \
    --order-by updated_at \
    --order asc \
    --limit 1000
  ```

  ```python Python
  client = anthropic.Anthropic()

  last_updated_at = "2026-10-08T18:04:10.250000Z"

  enrollments = client.organization.academy.enrollments.list(
      updated_at_gte=last_updated_at,
      order_by="updated_at",
      order="asc",
      limit=1000,
  )

  # 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  for enrollment in enrollments:
      if enrollment.actor.type == "user_actor":
          print(
              f"{enrollment.actor.user_id}: {enrollment.course_id} "
              f"({enrollment.status.type}, {enrollment.updated_at.isoformat()})"
          )
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const lastUpdatedAt = "2026-10-08T18:04:10.250000Z";

  const enrollments = await client.organization.academy.enrollments.list({
    "updated_at[gte]": lastUpdatedAt,
    order_by: "updated_at",
    order: "asc",
    limit: 1000
  });

  // 会根据需要自动获取更多页，因此 `limit` 设置的是每页大小，而非总数。
  for await (const enrollment of enrollments) {
    if (enrollment.actor.type === "user_actor") {
      console.log(
        `${enrollment.actor.user_id}: ${enrollment.course_id} (${enrollment.status.type}, ${enrollment.updated_at})`
      );
    }
  }
  ```

  ```csharp C#
  using Anthropic.Models.Organization.Academy.Enrollments;

  AnthropicClient client = new();

  var lastUpdatedAt = DateTimeOffset.Parse("2026-10-08T18:04:10.250000Z");

  var page = await client.Organization.Academy.Enrollments.List(new()
  {
      UpdatedAtGte = lastUpdatedAt,
      OrderBy = AcademyEnrollmentListOrderBy.UpdatedAt,
      Order = AcademyEnrollmentListOrder.Asc,
      Limit = 1000,
  });

  // 会按需自动获取更多页，因此 `Limit` 设置的是每页大小，而非总数。
  await foreach (var enrollment in page.Paginate())
  {
      if (enrollment.Actor.TryPickUser(out var user))
      {
          Console.WriteLine($"{user.UserID}: {enrollment.CourseID} ({enrollment.Status.Type.Raw()}, {enrollment.UpdatedAt:O})");
      }
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  lastUpdatedAt := time.Date(2026, 10, 8, 18, 4, 10, 250_000_000, time.UTC)

  enrollments := client.Organization.Academy.Enrollments.ListAutoPaging(
  	context.Background(),
  	anthropic.OrganizationAcademyEnrollmentListParams{
  		UpdatedAtGte: anthropic.Time(lastUpdatedAt),
  		OrderBy:      anthropic.OrganizationAcademyEnrollmentListParamsOrderByUpdatedAt,
  		Order:        anthropic.OrganizationAcademyEnrollmentListParamsOrderAsc,
  		Limit:        anthropic.Int(1000),
  	},
  )

  // 会按需自动获取更多页，因此 `Limit` 设置的是每页大小，而非总数。
  for enrollments.Next() {
  	enrollment := enrollments.Current()
  	if enrollment.Actor.Type == "user_actor" {
  		fmt.Printf("%s: %s (%s, %s)\n", enrollment.Actor.UserID, enrollment.CourseID, enrollment.Status.Type, enrollment.UpdatedAt.Format(time.RFC3339Nano))
  	}
  }
  if err := enrollments.Err(); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  import com.anthropic.models.organization.academy.enrollments.EnrollmentListParams;
  import java.time.OffsetDateTime;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var lastUpdatedAt = OffsetDateTime.parse("2026-10-08T18:04:10.250000Z");

      var params = EnrollmentListParams.builder()
          .updatedAtGte(lastUpdatedAt)
          .orderBy(EnrollmentListParams.OrderBy.UPDATED_AT)
          .order(EnrollmentListParams.Order.ASC)
          .limit(1000)
          .build();
      var enrollments = client.organization().academy().enrollments().list(params);

      // 会根据需要自动获取更多页，因此 `limit` 设置的是每页大小，而非总数。
      for (var enrollment : enrollments.autoPager()) {
          enrollment.actor().user().ifPresent(user ->
              IO.println(user.userId() + ": " + enrollment.courseId() + " (" + enrollment.status().type().asString() + ", " + enrollment.updatedAt() + ")")
          );
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $lastUpdatedAt = new \DateTimeImmutable('2026-10-08T18:04:10.250000Z');

  $enrollments = $client->organization->academy->enrollments->list(
      updatedAtGte: $lastUpdatedAt,
      orderBy: 'updated_at',
      order: 'asc',
      limit: 1000,
  );

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  foreach ($enrollments->pagingEachItem() as $enrollment) {
      if ($enrollment->actor->type === 'user_actor') {
          echo "{$enrollment->actor->userID}: {$enrollment->courseID} ({$enrollment->status->type}, {$enrollment->updatedAt->format(\DateTimeInterface::RFC3339_EXTENDED)})\n";
      }
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  last_updated_at = Time.iso8601("2026-10-08T18:04:10.250000Z")

  enrollments = client.organization.academy.enrollments.list(
    updated_at_gte: last_updated_at,
    order_by: :updated_at,
    order: :asc,
    limit: 1000
  )

  # 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  enrollments.auto_paging_each do |enrollment|
    if enrollment.actor.type == :user_actor
      puts "#{enrollment.actor.user_id}: #{enrollment.course_id} (#{enrollment.status.type}, #{enrollment.updated_at.iso8601(3)})"
    end
  end
  ```

  ```rust Rust
  use anthropic::{
      Timestamp,
      types::organization::academy::enrollments::{
          AcademyEnrollmentActor, EnrollmentListOrder, EnrollmentListOrderBy,
          EnrollmentListParams,
      },
  };

  // cargo add anthropic --features admin
  let client = anthropic::Client::from_env()?;

  let last_updated_at = Timestamp::try_from("2026-10-08T18:04:10.250000Z")?;

  let params = EnrollmentListParams::new()
      .updated_at_gte(last_updated_at)
      .order_by(EnrollmentListOrderBy::UpdatedAt)
      .order(EnrollmentListOrder::Asc)
      .limit(1000);
  let mut enrollments = client
      .organization()
      .academy()
      .enrollments()
      .list(params)
      .auto_pager();

  // 会根据需要自动获取更多页面，因此 `limit` 设置的是每页大小，而非总数。
  while let Some(enrollment) = enrollments.try_next().await? {
      if let AcademyEnrollmentActor::User(user) = &enrollment.actor {
          println!(
              "{}: {} ({}, {})",
              user.user_id,
              enrollment.course_id,
              enrollment.status.kind(),
              enrollment.updated_at
          );
      }
  }
  ```
</CodeGroup>

注册记录发生变化时会保留其 `id` (csharp, go: `ID`; java: `id()`)，因此您可以将其与之前读取的内容进行匹配。

该过滤器有以下限制：

* 它也可能返回未发生变化的注册记录。
* 它不会报告离开列表的注册记录，例如成员离开您的组织或删除其 Claude Academy 数据时。
* 当成员重新加入您的组织，或者电子邮件地址或课程标题发生变化时，它可能不会返回相应的注册记录。
