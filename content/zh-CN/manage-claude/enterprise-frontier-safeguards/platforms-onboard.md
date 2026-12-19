---
title: 为客户完成 Enterprise Frontier Safeguards 接入
url: https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard
description: 检查客户是否符合条件，创建并标记其用户配置文件，等待批准，然后发送其请求。
---

接入流程会请求 Anthropic 为 [Enterprise Frontier Safeguards（EFS）](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms)批准客户的[用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms#how-it-works)。在获得该批准之前，Anthropic 可能会拒绝该客户在已开启 EFS 的工作区中的请求。

如果 Anthropic 告知您，您的客户直接申请，则您不需要资格列表或匹配脚本。请按照[为向 Anthropic 申请的客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply)进行操作，以代替步骤 1–3。

## 前提条件

您需要满足以下四项：

* **设置：** 您的组织已[设置为可提供 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up)。
* **资格列表：** [Anthropic 资格列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)的最新版本。每个版本只需下载一次，并存储其 ID。所用请求与零数据保留（ZDR）相同。获得批准并接受 EFS 条款后，您即可访问该列表。
* **匹配脚本：** 该脚本及其说明，由您的 Anthropic 客户团队提供。
* **凭据：** 来自承载您客户流量的组织的[用于接入调用的凭据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#credentials)，且具有[开发者角色或更高角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs)。

## 1. 检查客户是否符合条件

只有与您签订了直接协议的客户才可能符合条件。请将其他任何客户视为[不使用 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)。

如果您有 [Anthropic 书面批准的标准](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#approved-criteria)，请在使用列表之前先应用这些标准。

在您自己的系统上将客户与列表进行匹配。使用匹配脚本，或使用您自己的工具应用其说明中的规则。此检查不会向 Anthropic 发送您的客户列表或任何客户的名称。

对于签订了直接协议的客户，匹配有两种结果：

* **在列表中：** 该客户符合条件，因此您可以标记他们。他们[无需与 Anthropic 完成任何事项](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#verify-with-anthropic)。
* **不在列表中：** 请咨询您的 Anthropic 客户团队。在 Anthropic 批准他们之前，请将他们视为[不使用 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)。

根据您与 Anthropic 签订的协议，该列表属于机密：仅将其用于检查资格，并仅与您组织内为完成该工作而需要查看它的人员共享。

## 2. 创建并标记用户配置文件

为每个客户仅创建一个用户配置文件。将其标记为符合条件，因为在列表中并不等于获得 EFS 批准。如果该客户向自己的客户提供 Claude，请改为[使用两个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude)。

您的标记仅涵盖该客户，因此不要将该用户配置文件复用于其他客户。客户的用户配置文件不应更改。如果您需要更改，在任意 30 天期间内更改不得超过一次。

通过标记客户，您向 Anthropic 表明您已按照 EFS 条款的要求确定了其资格，并且您持有所需的记录。Anthropic 可能会审计这些记录。

对于[从您这里购买 API 访问权限](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile)的客户，请使用 API 创建用户配置文件，因为 Claude Console 无法设置 `access_type` (java, php: `accessType`; csharp, go: `AccessType`)。

<Tabs>
  <Tab title="Claude Console">
    以组织管理员身份，在[用户个人资料](https://platform.claude.com/user-profiles)页面上按照 **添加用户个人资料** 进行操作，或打开现有的用户配置文件并开启 **符合 EFS 条件**。如果您匹配的是较旧的列表版本，请在 **资格列表版本** 下选择该版本，因为默认预选的是最新版本。

    如果某个控件未显示，请按照[缺失控件的解决方法](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#missing-controls)进行操作。
  </Tab>

  <Tab title="API">
    如果客户还没有用户配置文件，请[创建一个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#send-the-create-request)。然后，使用与 ZDR 相同的请求[将该用户配置文件标记为符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)。

    您也可以[在一次请求中完成创建和标记](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#create-and-mark)。
  </Tab>
</Tabs>

将用户配置文件 ID 与您的客户记录一起存储。

## 3. 等待 Anthropic 的批准

Anthropic 通常会在几秒钟内做出决定，并且仍可能拒绝您已标记的客户。Console 会显示 **待处理** 或 **已拒绝**，但获得批准时不会显示任何内容。要查看批准情况，请使用 `GET /v1/user_profiles/{id}` 检索用户配置文件并读取 `programs.efs` (csharp, go: `Programs.Efs`)：

<CodeGroup>
  <CodeGroupItem>
    此示例从 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)获取访问令牌。工作负载（例如服务器）则改为在 `Authorization` 标头中发送其[联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)。

    ```bash cURL
    curl "https://api.anthropic.com/v1/user_profiles/$PROFILE_ID" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21"
    ```
  </CodeGroupItem>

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

然后，根据 `programs.efs.status` (csharp, go: `Programs.Efs.Status`) 采取行动：

| 状态 | 操作 |
| ----- | ----- |
| `pending` | 尚未决定。<br />不要将他们的请求发送到已开启 EFS 的工作区。<br />稍后再检查。如果一直为 `pending`，请参阅[针对根据 ZDR 条款所做标记的解决方法](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#feature-stays-inactive)。 |
| `active` | 已批准。<br />待 [`storage` 和 `human_review_exemption` 功能](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field)变为 `active` 后再继续。 |
| `rejected` | 已拒绝或已撤回。<br />将他们视为[不使用 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)。<br />再次标记不会改变此状态。 |

如果 `programs.efs` (csharp, go: `Programs.Efs`) 为 `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`)，或某项功能一直为 `inactive`，请按照[客户没有状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#no-status)或[功能一直为 inactive](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-troubleshooting#feature-stays-inactive) 的解决方法进行操作。

如果客户持有自己的密钥和存储桶，接下来请[设置客户的存储桶和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up)。

## 4. 将用户配置文件 ID 添加到每个请求中

切勿将[受保护的健康信息](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up#set-up-key-and-bucket)发送到已开启 EFS 的工作区。对于您的第一个客户，请在发送真实请求之前[验证设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#test-your-setup)。

通过[该请求所使用的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules#choose-the-workspace)，在 `anthropic-user-profile-id` 标头中[发送客户的用户配置文件 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#attribute-each-request)：

| 请求对象 | 发送途径 |
| ----- | ----- |
| 由您持有其存储桶的客户 | 已开启 EFS 的工作区 |
| 持有自己存储桶的客户 | 该客户的[已关联的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#link-a-workspace) |
| [获得 ZDR 而非 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr) | [用于 ZDR 流量的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic) |
| [既不使用 EFS 也不使用 ZDR 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs) | 不使用 EFS 的工作区 |
| 您自己的使用 | 您的[内部组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization)，不带用户配置文件 ID |

对于每个带有 `msg_...` 消息 ID 的响应，将该 ID 与用户配置文件 ID 一起记录到日志中。该日志可以帮助您将 [Safety Case](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#your-customers-safety-cases) 和[访问透明度记录](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers#access-transparency)追溯到客户。

## 验证

如果由您持有存储桶，请通过已开启 EFS 的工作区，使用客户的用户配置文件 ID 发送测试请求。Anthropic 会将这些请求归属于该客户，因此请使用无害的测试内容。

当新对象出现在您存储桶的 `slab/` 或 `safeguards-data/slab/` 下时，说明设置已生效。在出现第一个新对象后等待 10 分钟，再发送真实流量。如果没有出现任何对象，请按照针对 [Amazon S3 存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude#how-long-changes-take)或 [Cloud Storage 存储桶](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/external-storage?cloud=claude\&bucket=gcs#confirm-that-objects-arrive)的检查步骤进行操作。

有两种情况需要使用其他检查方法：

* **另一个工作区已在向您的存储桶发送数据：** 请按照 EFS 设置指南中的[检查您的设置](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#check-your-setup)部分进行操作。
* **客户持有自己的存储桶：** 请使用[针对已关联的工作区的检查](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up#check-the-result)。

## 为向 Anthropic 申请的客户完成接入

对于[向 Anthropic 申请的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-apply)，这些步骤将代替步骤 1–3。在您[设置您的组织](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-set-up)时，请接受 EFS 条款，即使您已接受 ZDR 条款。

对于 [non-promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings)，请在发送任何链接之前检查[您可以为哪些客户提供 EFS](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings/requirements#end-customers)。

在最后一步之前，请将该客户视为[不使用 EFS 的客户](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-without-efs)为其提供服务。以下步骤为一个客户完成接入：

1. 如果该客户还没有用户配置文件，请[创建一个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#send-the-create-request)，并将 `access_type` (java, php: `accessType`; csharp, go: `AccessType`; cli: `--access-type`) 设置为 `application`。如果该客户向自己的客户提供 Claude，请[使用两个用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-who-serve-claude)。
2. 将[通过供应商的链接申请](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link)发送给客户。除非客户告诉您他们已经关联了用于其内部使用的用户配置文件，否则请在他们准备就绪时为该用户配置文件[创建注册链接](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#create-the-link)。
3. 定期[检索该用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#check-status)，并检查其 `storage`、`cmek` 和 `human_review_exemption` [功能状态](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events#programs-field)。在 Anthropic 批准该客户且该客户在 Verification Portal 中接受 EFS 条款后，这三项都会变为 `active`。响应中可能不会显示拒绝结果，因此请询问客户其申请的进展情况。
4. [设置客户的存储桶和密钥](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up)。
5. 继续执行[将用户配置文件 ID 添加到每个请求中](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#name-the-customer)。

持续检查这三项功能。仅当它们保持为 `active` 时，才为该客户使用 EFS。要结束 EFS，请[迁移流量](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-offboard#move-off-efs)。

## 参考

<CardGroup cols={2}>
  <Card title="工作区和平台规则" icon="sitemap" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules">
    凭据、访问透明度和其他平台。
  </Card>

  <Card title="状态字段和事件" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events">
    状态值、功能和状态变化事件。
  </Card>
</CardGroup>

## 相关主题

<CardGroup cols={3}>
  <Card title="客户资格规则" icon="list" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules">
    已获批准的标准、标记和不使用 EFS 的客户。
  </Card>

  <Card title="管理客户" icon="sliders" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers">
    批准、Safety Case 和故障。
  </Card>

  <Card title="使用客户自己的存储桶和密钥" icon="database" href="https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket">
    适用场景，以及您的客户可以看到的内容。
  </Card>
</CardGroup>
