---
title: 让终端客户申请零数据保留
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications
description: 向终端客户发送链接，让他们向 Anthropic 申请零数据保留（ZDR），并在 Anthropic 批准后迁移他们的流量。
---

如果 Anthropic 告知您，您的客户（"终端客户"）需直接向 Anthropic 申请[受管控模型（Covered Models）](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)上的零数据保留（ZDR），请按照以下步骤操作。每个终端客户通过您发送的注册链接在 [Verification Portal](https://portal.anthropic.com) 中提交申请。Anthropic 会审核每份申请，这可能需要数周时间。

您的 Legacy ZDR 安排提供 ZDR，第 2 步中的条款会将其扩展到这些条款所涵盖的受管控模型。Anthropic 的批准决定了哪些终端客户可以在这些模型上使用 ZDR。

第 1 步和第 2 步只需执行一次，第 3–6 步需针对每个终端客户执行。

某些情况需要采用不同的流程：

* **您自行检查并标记终端客户：** 请改为按照[检查哪些终端客户符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility)操作。
* **您的终端用户无法引导模型或向模型发送提示：** 请先阅读[如果您的终端用户无法引导模型或向模型发送提示](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model)。
* **您使用云平台：** 请先阅读[如果您使用云平台](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications#cloud-platforms)。
* **终端客户还需要 Enterprise Frontier Safeguards：** 如需 ZDR，请按照本页面操作。如需 Enterprise Frontier Safeguards，请按照[为向 Anthropic 申请的客户完成接入](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-onboard#customers-who-apply)操作。

## 谁可以申请

仅推荐需要 ZDR 且可能符合条件的终端客户。

该申请适用于同时满足以下所有条件的终端客户：

* 它是一家 Anthropic 可以通过公开记录核实的成熟公司。
* 它与您签订了直接协议。
* 它将您的产品用于自身的内部业务用途。

从您这里购买 API 访问权限的公司（`passthrough` 用户配置文件）无法通过这种方式获得 ZDR。请参阅[确定为谁创建用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#decide-who-gets-a-profile)。

即使终端客户只需要 ZDR，也需在门户的**项目**下填写 Enterprise Frontier Safeguards 申请。

## 开始之前

您需要具备以下条件：

* **Legacy ZDR 安排：** 为终端客户提供服务的组织需要有 [Legacy ZDR 安排](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)。如果没有，请咨询您的客户团队。
* **您公司的批准：** Anthropic 必须批准您的公司使用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)。您无需对其进行设置，并且可以在获得批准之前接受第 2 步中的条款。如果您的公司尚未获得批准，请[申请 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply)。
* **一个用于创建用户配置文件和链接的组织：** 该组织位于 Claude API 上，并在门户中设置为 [**Customer use**](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps)。它通常是为终端客户提供服务的组织。如果没有，请咨询您的客户团队。
* **一位可以接受条款的管理员：** 了解[谁可以接受条款](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)以及如何打开 Verification Portal。

## 1. 分隔您的流量

您需要两个工作区：一个启用 ZDR，供已获批准的终端客户使用；另一个采用 30 天保留期，供所有其他客户使用。请按照[分隔符合条件的流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)中的步骤创建并测试它们。在此流程中，"符合条件"是指 Anthropic 已批准该终端客户。

在 Anthropic 批准某个终端客户之前，请将其发往您的条款所涵盖模型的所有请求都通过采用 30 天保留期的工作区发送。

如果 Anthropic 为某个特定模型给了您一个较晚的日期，请改为在该日期之前分隔该模型的流量。要在该日期之前在该模型上使用 ZDR，请接受第 2 步中的条款。如果您还使用条款涵盖的其他模型，请在接受条款之前分隔它们的流量。

## 2. 接受条款

<Warning>
  请先完成第 1 步，除非您仅使用具有较晚日期的模型。接受条款后，在每个未采用 30 天保留期的工作区（包括 Default Workspace）中，都会开启对条款所涵盖模型的 ZDR 访问。未获批准的终端客户将会在那里获得 ZDR。
</Warning>

请让管理员在 Verification Portal 中[接受 **Platform Zero Data Retention terms**](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)。Enterprise Frontier Safeguards 条款不会取代这些条款。如果未显示这些条款，请咨询您的客户团队。

然后，[检查访问权限是否已开启](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#check-access)。在第 6 步之前，不要迁移任何终端客户的流量。

## 3. 创建用户配置文件

[为每个终端客户创建用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#create-a-profile-for-each-end-customer)，并将 `access_type` (java, php: `accessType`; csharp, go: `AccessType`; cli: `--access-type`) 设置为默认值 `application`。然后，使用该用户配置文件的 ID 为该终端客户[归属每个请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#attribute-each-request)。

## 4. 发送注册链接

仅向[谁可以申请](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications#who-can-apply)中所述的终端客户发送链接。

首先，向终端客户发送[通过供应商的链接申请](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/apply-from-a-link)页面，以便他们准备申请所需的材料。

当他们准备就绪后，为其用户配置文件[创建注册链接](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#create-the-link)。只有其 Anthropic 组织的管理员才能提交申请。如果他们没有组织，可以通过该链接创建一个。已获 Anthropic 批准的终端客户只需关联该用户配置文件，无需再次申请。

如果创建链接时返回 `404`，而用户配置文件 ID 正确无误，请检查您是否已接受条款，以及该组织是否已设置为 **Customer use**。访问权限可能需要几分钟才能生效。如果错误仍然存在，请咨询您的客户团队。

## 5. 检查审批状态

不要发送名称以 `user-profiles-` 开头的 beta，因为其中一些会省略状态。请按 ID [检索每个用户配置文件](https://platform.claude.com/docs/zh-CN/api/user_profiles/retrieve)，因为列表调用不会返回状态：

<CodeGroup>
  <CodeGroupItem>
    此示例通过 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)获取访问令牌。工作负载则改为发送其[联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)，密钥持有者则在 `x-api-key` 标头中发送开发者 API 密钥。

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

在响应中，查看数据保留豁免的状态。对于已获批准的终端客户，它如下所示：

```json
{
  "programs": {
    "efs": {
      "features": {
        "data_retention_exemption": {
          "status": "active"
        }
      }
    }
  }
}
```

然后，根据状态采取相应操作：

* **`active`：** Anthropic 已批准该终端客户。请前往第 6 步。
* **其他任何值或没有状态：** 该用户配置文件未关联、申请正在审核中或已被拒绝，或者批准已不再适用，而响应不会说明是哪种情况。请将其请求保留在采用 30 天保留期的工作区中。请询问终端客户其申请的进展情况。

## 6. 迁移流量

当状态为 `active` 时，通过启用 ZDR 的工作区发送该终端客户的请求。如果该终端客户向其自己的客户提供 Claude，则只有其内部使用可获得 ZDR。请将其其他请求保留在采用 30 天保留期的工作区中。告知终端客户，只有在您迁移其流量之后，ZDR 才会生效。

## 持续检查审批状态

Anthropic 可以撤销批准，而通过错误工作区发送的请求不会返回错误。请定期检查每个状态。如果状态不再是 `active`，请将该终端客户的请求迁回采用 30 天保留期的工作区。

## 停止向终端客户提供 ZDR

请先告知终端客户。然后，将其请求迁移到采用 30 天保留期的工作区。

## 如果您使用云平台

请在第 2 步之前联系您的客户团队，因为他们可能需要先设置访问权限。您仍需从 Claude API 上的组织创建用户配置文件和链接。在 Claude Models on Google Cloud (Google managed) 上，请[将为未获批准的终端客户提供服务的项目排除在 ZDR 之外](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project)。

在 Claude Models on Google Cloud (Google managed) 和 Amazon Bedrock 上，您还需要关联的 Google Cloud 项目或 AWS 账户，并且您无法自行取消关联。请关联[在云平台上使用用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms)中指明的项目或账户。在 Microsoft Foundry 上，请让您的客户团队[关联您的 Foundry 组织](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/platforms#microsoft-foundry)。在这三个平台上，ZDR 可能涵盖整个账户、项目或订阅，因此请询问您的客户团队如何发送已获批准的流量。要在 Amazon Bedrock 上开启 ZDR，请参阅[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr)。
