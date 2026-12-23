---
title: 向终端客户发送 Verification Portal 链接
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal
description: 向终端客户发送 Verification Portal 链接，使其已获批准的计划（例如 Cyber Verification Program）能够通过您的平台生效。
---

Anthropic 运营着一些计划，为获得批准的组织提供更多访问权限。例如，[Cyber Verification Program](https://support.claude.com/en/articles/14604842) 允许经过验证的安全团队在网络安全防护措施放宽的情况下工作。如果终端客户自己的组织获得批准，他们就可以通过您的平台使用某个计划。由您为其用户配置文件创建一个注册链接，并将其提供给他们。然后，他们在 Verification Portal（验证门户）中将该用户配置文件关联到自己的 Anthropic 组织，组织也是在该门户中申请计划的。在某些云平台上，您还必须[关联您的云账户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project)。

[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles)使 Anthropic 能够将每位终端客户的流量与您自己的流量以及您其他终端客户的流量区分开来。这样，限制或封禁就可以只适用于某一个用户配置文件。您需要在为某个用户配置文件对应的终端客户发出的每个请求中发送该用户配置文件的 ID。必须先有用户配置文件，才能为其创建链接。要创建用户配置文件，请参阅[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)。

如果您的终端客户都不需要通过您的平台使用 Anthropic 计划，则可以跳过创建注册链接这一步。如果您的组织未启用创建注册链接的功能，也可以跳过这一步。

如果 Anthropic 告知您，您的终端客户需通过此链接申请零数据保留（ZDR），请从[让终端客户申请零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications)开始。ZDR 有其自己的条件和状态字段。

## 创建链接

要为某个用户配置文件创建注册链接，请调用 [`POST /v1/user_profiles/{id}/action_urls`](https://platform.claude.com/docs/zh-CN/api/user_profiles/action_urls/create)，并在路径中提供该用户配置文件的 ID。在请求正文中，将 `action.type` 设置为 `enroll_end_user`。

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9/action_urls \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2026-10-21" \
    -H "content-type: application/json" \
    -d '{"action": {"type": "enroll_end_user"}}'
  ```

  ```bash CLI
  ant user-profiles:action-urls create \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --action '{type: enroll_end_user}'
  ```

  ```python Python
  client = anthropic.Anthropic()

  action_url = client.user_profiles.action_urls.create(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      action={"type": "enroll_end_user"},
  )

  print(action_url.url)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const actionURL = await client.userProfiles.actionURLs.create(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    { action: { type: "enroll_end_user" } }
  );

  console.log(actionURL.url);
  ```

  ```csharp C#
  using Anthropic.Models.UserProfiles.ActionUrls;

  AnthropicClient client = new();

  var actionUrl = await client.UserProfiles.ActionUrls.Create(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      new() { Action = new UserProfileEnrollEndUserAction() }
  );

  Console.WriteLine(actionUrl.Url);
  ```

  ```go Go
  client := anthropic.NewClient()

  actionURL, err := client.UserProfiles.ActionURLs.New(
  	context.Background(),
  	"uprof_011CZkZCu8hGbp5mYRQgUmz9",
  	anthropic.UserProfileActionURLNewParams{
  		Action: anthropic.UserProfileActionUnionParam{
  			OfEnrollEndUser: &anthropic.UserProfileEnrollEndUserActionParam{},
  		},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(actionURL.URL)
  ```

  ```java Java
  import com.anthropic.models.userprofiles.actionurls.ActionUrlCreateParams;
  import com.anthropic.models.userprofiles.actionurls.UserProfileEnrollEndUserAction;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = ActionUrlCreateParams.builder()
          .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .action(UserProfileEnrollEndUserAction.builder().build())
          .build();
      var actionUrl = client.userProfiles().actionUrls().create(params);

      IO.println(actionUrl.url());
  }
  ```

  ```php PHP
  $client = new Client();

  $actionURL = $client->userProfiles->actionURLs->create(
      'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      action: ['type' => 'enroll_end_user'],
  );

  echo $actionURL->url, PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  action_url = client.user_profiles.action_urls.create(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    action: { type: :enroll_end_user }
  )

  puts action_url.url
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::user_profiles::action_urls::{ActionUrlCreateParams, UserProfileAction},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = ActionUrlCreateParams::builder()
          .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .action(UserProfileAction::enroll_end_user())
          .build();
      let action_url = client.user_profiles().action_urls().create(params).await?;

      println!("{}", action_url.url);
      Ok(())
  }
  ```
</CodeGroup>

响应中包含该链接及其失效时间：

```json
{
  "type": "user_profile_action_url",
  "url": "https://portal.anthropic.com/enroll?enrollment_token=...",
  "expires_at": "2026-03-15T11:00:00Z"
}
```

该链接在 `expires_at` 中的时间之前有效，大约为创建后一小时。请在终端客户索取链接时再创建，例如当他们点击您产品中的某个按钮时。不要提前创建链接并将其放在他们可能稍后才阅读的电子邮件中发送。在链接过期之前，他们可以多次打开该链接。如果链接已过期，请创建一个新链接：每次调用都会返回一个新的链接。创建新链接不会使之前的链接失效。

任何持有该链接的人都可以在其过期前使用它，因此请只将其提供给对应的终端客户。请将其发送给终端客户的 Anthropic 组织的管理员或所有者，因为只有管理员或所有者才能关联用户配置文件。不要解析该 URL，也不要自行构建 URL。其格式可能会发生变化。

如果您的组织未启用创建注册链接的功能，该调用会返回 `404`。这与找不到用户配置文件 ID 时返回的状态相同，因此请先检查 ID。

如果您使用的是 Claude Platform on AWS，请改用 `POST /v1/user_profiles/{id}/enrollment_url` 创建链接，并发送 `anthropic-beta: user-profiles-2026-08-18` 标头。该请求不需要请求体，响应包含相同的 `url` 和 `expires_at` 字段。在 SDK 和 CLI 中，该调用位于 beta 命名空间中：`client.beta.user_profiles.create_enrollment_url()` (typescript: `client.beta.userProfiles.createEnrollmentURL()`; csharp: `client.Beta.UserProfiles.CreateEnrollmentUrl()`; go: `client.Beta.UserProfiles.NewEnrollmentURL()`; java: `client.beta().userProfiles().createEnrollmentUrl()`; php: `$client->beta->userProfiles->createEnrollmentURL()`; cli: `ant beta:user-profiles create-enrollment-url`; rust: `client.beta().user_profiles().create_enrollment_url()`)。

如果您使用的是托管于 Anthropic 的 Microsoft Foundry 部署，请通过创建该用户配置文件的 Claude API 组织来创建链接。`POST /v1/user_profiles/{id}/action_urls` 在 Microsoft Foundry 上不可用。

## 终端客户看到的内容

该链接会打开 Anthropic 位于 `portal.anthropic.com` 的 Verification Portal。终端客户登录后，门户会向其显示您的 Anthropic 组织名称以及该用户配置文件的 ID。

<Steps>
  <Step title="登录">
    终端客户使用 Anthropic 账户登录。如果他们还没有用于 Claude Console 或 claude.ai 的账户，则在此步骤中创建一个。门户会保持自己独立的登录会话，与 Claude Console 和 claude.ai 分开。如果他们属于多个组织，则需要选择要关联的组织。

    <Frame caption="登录之前，终端客户会看到他们被引导到门户的原因。">
      ![标题为 Link your account to apply for trusted access 的 Verification Portal 卡片，带有 Continue to log in 按钮。](https://platform.claude.com/docs/images/user-profiles/portal-log-in.png)
    </Frame>
  </Step>

  <Step title="关联用户配置文件">
    门户会显示一张标题为 **Link your partner profile（关联您的合作伙伴配置文件）** 的卡片。卡片上列出您的平台、用户配置文件的 ID、终端客户的组织以及邀请的过期时间。终端客户选择 **Link profile（关联配置文件）** 表示接受，或选择 **Skip for now（暂时跳过）** 以在不关联的情况下继续进入门户。

    <Frame caption="终端客户确认用户配置文件要关联到哪个组织。">
      ![标题为 Link your partner profile 的 Verification Portal 卡片，显示合作伙伴、配置文件 ID、组织和过期时间。](https://platform.claude.com/docs/images/user-profiles/portal-link-profile.png)
    </Frame>

    只有组织的管理员或所有者才能关联用户配置文件。其他人会看到 **Admin access needed（需要管理员权限）**，并且无法关联该用户配置文件。他们可以切换到自己担任管理员或所有者的组织。否则，请告知终端客户，必须由其 Anthropic 组织的管理员或所有者打开该链接。
  </Step>

  <Step title="查看确认信息">
    门户会显示 **Profile linked（配置文件已关联）** 以确认关联成功。终端客户会留在门户中，可以在其中查看其组织可用的计划并进行申请。

    <Frame caption="关联完成后，终端客户会留在门户中。">
      ![标题为 Profile linked 的 Verification Portal 确认页面，带有 View programs 和 View linked accounts 按钮。](https://platform.claude.com/docs/images/user-profiles/portal-profile-linked.png)
    </Frame>
  </Step>
</Steps>

如果链接在管理员或所有者打开并登录之前已过期，门户会显示 **This invitation has expired（此邀请已过期）**。门户还会告知他们向您索取新链接。

一个用户配置文件只能关联到一个组织。如果它已关联到其他组织，门户会显示 **This partner profile is already linked to a different organization（此合作伙伴配置文件已关联到其他组织）**，并且不会进行关联。该用户配置文件所关联组织的管理员或所有者可以在门户的 **Linked accounts（已关联账户）** 下取消关联。之后，请创建一个新链接并发送给终端客户。

## 终端客户关联用户配置文件之后

门户不会将终端客户引导回您的产品，Anthropic 也不会告知您该用户配置文件已关联。请在您自己的界面中告知终端客户完成后返回。

关联本身不会批准任何内容。它将用户配置文件连接到终端客户的组织。随后，该组织已获批准的计划便会适用于携带该用户配置文件 ID 的请求。例外情况是 Cyber Verification Program 访问级别。终端客户在门户中该计划的页面上为每个已关联的用户配置文件单独开启这些访问级别。访问级别仅在 Anthropic 允许您的平台使用的情况下才会生效。用户配置文件中没有表明其已关联的字段。

要查看哪些计划适用于某个用户配置文件，请[检索该用户配置文件](https://platform.claude.com/docs/zh-CN/api/user_profiles/retrieve)并读取 `programs`。它为每个计划提供一个键，例如 `cyber`，并且每个用户配置文件都包含所有键。每个键的值为以下之一：

* `null`：Anthropic 没有可报告的该计划状态。如果 Anthropic 尚未为您的组织启用计划，则每个键都为 `null`。
* 一个对象：当该计划适用于该用户配置文件时，其 `status` 为 `active`，否则为 `pending` 或 `rejected`。

终端客户可以在门户的 **Linked accounts** 下看到已关联的用户配置文件。

## 关联 AWS 账户或 Google Cloud 项目

如果您向 Claude Models on Google Cloud (Google managed) 或 Amazon Bedrock 发送用户配置文件 ID，您也必须关联您的云账户。如果某个账户或项目未关联，Anthropic 就无法将来自该账户或项目的请求中的用户配置文件 ID 与您的用户配置文件对应起来。[适用于用户配置文件的计划](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#after-the-end-customer-links-the-profile)不会对这些请求生效。

关联每个发送带有用户配置文件 ID 的请求的账户或项目。请将您自己的使用量放在单独的账户或项目中，该账户或项目无需关联。

<Warning>
  您无法自行取消关联账户或项目，并且关联可能会改变其访问权限：

  * 关联可能终止 Anthropic 已授予该账户或项目的访问权限，例如数据保留豁免。
  * 在 Claude Models on Google Cloud (Google managed) 上，一旦您的公司接受 ZDR 条款，关联可能会使该项目中的每位终端客户都获得 ZDR：请参阅[将 Google Cloud 项目排除在 ZDR 之外](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project)。
</Warning>

请仅关联到用于创建您的用户配置文件的组织。如果该账户或项目本身已拥有访问权限，请在关联之前咨询您的 Anthropic 客户团队。如果您希望为某个 AWS 账户启用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview) 或 ZDR，请始终改为从 AWS 开始关联该账户，并向您的客户团队咨询具体方法。

关联账户或项目包括以下步骤：

<Steps>
  <Step title="开始关联">
    请让用于创建您的用户配置文件的组织的管理员或所有者前往 Anthropic 位于 `portal.anthropic.com` 的 Verification Portal 中的 **Linked accounts（已关联账户）**。然后，他们开始关联该账户或项目。

    如果该组织使用的是 Claude Platform on AWS，他们需改为从 Claude Console 打开门户。他们以 **Admin** 角色[从 AWS 登录](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#signing-in)，然后在[授权或计划](https://platform.claude.com/settings/grants)页面上点击**打开验证门户**。
  </Step>

  <Step title="按照门户的说明操作">
    请能够管理该 AWS 账户或 Google Cloud 项目中 IAM 的人员按照门户提供的说明进行操作。
  </Step>

  <Step title="完成验证">
    请开始关联的人员返回门户。门户可能会询问该账户或项目的用途。之后若要更改答案，可能需要联系 [Anthropic 支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。如果该账户或项目服务于终端客户，他们应选择 **Customer use（客户使用）**。
  </Step>

  <Step title="检查关联">
    当门户将该账户或项目显示为 **Linked（已关联）** 时，关联即告完成。
  </Step>
</Steps>

## 后续步骤

有关检索到的用户配置文件所包含的每个字段，请参阅[检索用户配置文件](https://platform.claude.com/docs/zh-CN/api/user_profiles/retrieve)参考文档。

要创建用户配置文件并在请求中发送其 ID，请参阅[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)。要保持其最新状态，请参阅[管理用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/manage-profiles)。在云平台上，请参阅[在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)。
