---
title: 检查哪些终端客户符合条件
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility
description: 根据书面标准或资格列表，了解哪些终端客户满足 Anthropic 的零数据保留资格标准。
---

在您向客户（“终端客户”）[提供零数据保留（ZDR）](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention)之前，请检查其中哪些客户符合条件。如果终端客户与您有直接协议并满足 Anthropic 的资格标准，则该客户符合条件。此检查适用于[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。在此检查所涵盖的模型上，您必须对不符合条件的终端客户使用标准数据保留。

如果 Anthropic 告知您，您的终端客户需直接向 Anthropic 申请，请改为按照[让终端客户申请零数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications)进行操作。

首先，根据 Anthropic 的标准检查您的终端客户。一种方法是在您自己的系统上将其与 Anthropic 的资格列表进行匹配。然后，[将符合条件的流量与其他流量分隔开](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。在创建用户配置文件后，您还需要标记符合条件的终端客户。

在您以 ZDR 方式在这些模型上为终端客户提供服务之前，请完成本页中的步骤。如果 Anthropic 为特定模型给出了更晚的日期，请改为最迟在该日期针对该模型完成这些步骤。您可能需要在该日期之前接受条款。

## 开始之前

您需要以下内容：

* **[Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)（如果您按工作区分隔流量）：** 如果您没有或不确定，请参阅[如果您没有 Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#without-legacy-zdr)。
* **已接受的条款：** 只有在您的公司接受 **Platform Zero Data Retention terms**（平台零数据保留条款）后，您才能获取该列表。请参阅[接受条款](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#accept-the-terms)。
* **终端客户列表：** 包括每家公司的法定名称和主域名。
* **为您标记的每个终端客户提供一个用户配置文件：** 请参阅[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)。
* **凭据：** 在您自己的机器上，使用 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)。对于工作负载，使用具有 `workspace:developer` 范围的[工作负载身份联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#set-up-federation)。该凭据需要[开发者角色或更高角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs)。

要让 Claude Code 为此检查编写代码，请运行 `claude update`。然后，在用于构建您的请求的代码仓库中运行此提示。当 Claude Code 通过云平台或 [Claude apps gateway](https://code.claude.com/docs/zh-CN/claude-apps-gateway) 运行时，或者当 telemetry（遥测）处于关闭状态时，此操作不起作用。请勿将终端客户名称或列表粘贴到 Claude Code 中。

让 Claude Code 为资格检查编写代码

```text
/claude-api customer-zdr-eligibility
```

### 接受条款

过早接受 **Platform Zero Data Retention terms** 可能会让不符合条件的终端客户获得 ZDR。在接受之前，请阅读[分隔符合条件的流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。

由创建您的用户配置文件的组织的管理员在 Verification Portal 的**项目**下接受条款。打开该门户的方式取决于该组织所在的位置：

* **Claude API：** 登录 [Verification Portal](https://portal.anthropic.com/programs/platform-terms) 并选择该组织。如果您使用 Amazon Bedrock，请改为[从 AWS 开始](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr)。
* **Claude Platform on AWS：** 以 **Admin** 角色[从 AWS 登录 Claude Console](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-platform-on-aws#signing-in)。然后，在[授权或计划](https://platform.claude.com/settings/grants)页面上，点击**打开验证门户**。
* **Claude Models on Google Cloud (Anthropic managed)：** [从 Google Cloud 打开 Claude Console](https://platform.claude.com/docs/zh-CN/build-with-claude/claude-models-on-google-cloud/anthropic-managed#using-the-claude-console)。然后，在[授权或计划](https://platform.claude.com/settings/grants)页面上，点击**打开验证门户**。

如果您从多个组织提供 ZDR，请在接受条款之前在所有这些组织中分隔流量。在一个已关联的组织中接受条款也可能在其他组织中开启 ZDR。除非[您的组织已关联](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#linked-organizations)，否则请在每个组织中分别接受。

在以下情况下，请先咨询您的客户团队再继续：

* 您之前接受过 ZDR 条款，或者只有 [non-promptable 服务](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#if-your-end-users-cant-prompt-the-model)。您可能不需要这些条款。
* 门户未显示这些条款。在 Claude Models on Google Cloud (Google managed) 上，您可能需要先为 **Customer use** [关联一个项目](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project)。请询问应关联哪个项目，并参阅[将 Google Cloud 项目排除在 ZDR 之外](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#keep-zdr-off-a-google-cloud-project)。
* 门户提示将您的组织关联到另一个组织。您无法自行撤销关联。

## 对照标准进行检查

如果 Anthropic 已以书面形式批准您的资格标准，请将其应用于每个终端客户。否则，请[获取列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-the-list)。

记录标准、日期和结果。在[标记满足这些标准的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)时，请将类型设置为 `policy`。对于其他终端客户，也请[检查列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-the-list)。

如果列表上的终端客户与您有直接协议，则其符合条件。与您有该协议且满足 Anthropic 以书面形式批准的标准的其他终端客户也符合条件。请勿开始以 ZDR 方式为任何其他人提供服务。

## 获取列表

Anthropic 以一系列版本的形式发布该列表。每个版本都是一个完整的 CSV 文件，并有自己的 ID，以 `elst_` 开头。根据您与 Anthropic 签订的协议，该列表是保密的：仅将其用于检查资格，并仅与您组织内为完成此项工作而需要查看该列表的人员共享。

[使用 API 下载每个版本](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)。如果您无法使用 API，您的客户团队可以将列表以文件形式发送给您。还请向他们索取该版本的 ID。

### 使用 API 下载列表

列表请求仅适用于 Claude API。在云平台上，请从您在 Claude API 上的组织发送这些请求。

每个版本下载一次即可，无需为每个终端客户各下载一次。

获取列表需要两个请求。两个请求都需要 `platform-efs-attestation-2026-11-05` beta，SDK 和 CLI 会为您发送该 beta。

首先，为 `efs_edc_20261119` 策略[查找列表的最新版本](https://platform.claude.com/docs/zh-CN/api/beta/user_profiles/eligibility_lists/list)：

<CodeGroup>
  <CodeGroupItem>
    本页中的 cURL 示例从 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)获取访问令牌。工作负载（例如服务器）则在 `Authorization` 标头中发送其[联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)。

    ```bash cURL
    curl "https://api.anthropic.com/v1/user_profiles/eligibility_lists?policy=efs_edc_20261119&limit=1" \
      -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
      -H "anthropic-version: 2026-10-21" \
      -H "anthropic-beta: platform-efs-attestation-2026-11-05"
    ```
  </CodeGroupItem>

  ```bash CLI
  ant beta:user-profiles:eligibility-lists list \
    --policy efs_edc_20261119 \
    --limit 1 \
    --max-items 1
  ```

  ```python Python
  client = anthropic.Anthropic()

  page = client.beta.user_profiles.eligibility_lists.list(
      policy="efs_edc_20261119",
      limit=1,
  )

  for version in page.data:
      print(version.id, version.file.size_bytes, version.file.sha256)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const page = await client.beta.userProfiles.eligibilityLists.list({
    policy: "efs_edc_20261119",
    limit: 1
  });

  for (const version of page.data) {
    console.log(version.id, version.file.size_bytes, version.file.sha256);
  }
  ```

  ```csharp C#
  AnthropicClient client = new();

  var page = await client.Beta.UserProfiles.EligibilityLists.List(
      new() { Policy = "efs_edc_20261119", Limit = 1 }
  );

  foreach (var version in page.Items)
  {
      Console.WriteLine($"{version.ID} {version.File.SizeBytes} {version.File.Sha256}");
  }
  ```

  ```go Go
  client := anthropic.NewClient()

  page, err := client.Beta.UserProfiles.EligibilityLists.List(
  	context.Background(),
  	anthropic.BetaUserProfileEligibilityListListParams{
  		Policy: "efs_edc_20261119",
  		Limit:  anthropic.Int(1),
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  for _, version := range page.Data {
  	fmt.Println(version.ID, version.File.SizeBytes, version.File.Sha256)
  }
  ```

  ```java Java
  import com.anthropic.models.beta.userprofiles.eligibilitylists.EligibilityListListParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var params = EligibilityListListParams.builder()
          .policy("efs_edc_20261119")
          .limit(1)
          .build();
      var page = client.beta().userProfiles().eligibilityLists().list(params);

      for (var version : page.data()) {
          IO.println(version.id() + " " + version.file().sizeBytes() + " " + version.file().sha256());
      }
  }
  ```

  ```php PHP
  $client = new Client();

  $page = $client->beta->userProfiles->eligibilityLists->list(
      policy: 'efs_edc_20261119',
      limit: 1,
  );

  foreach ($page->getItems() as $version) {
      echo "{$version->id} {$version->file->sizeBytes} {$version->file->sha256}\n";
  }
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  page = client.beta.user_profiles.eligibility_lists.list(
    policy: "efs_edc_20261119",
    limit: 1
  )

  page.data.each do |version|
    puts "#{version.id} #{version.file.size_bytes} #{version.file.sha256}"
  end
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let params = EligibilityListListParams::new("efs_edc_20261119").limit(1);
  let lists = client.beta().user_profiles().eligibility_lists();
  let page = lists.list(params).await?;

  for version in page.data {
      let file = version.file;
      println!("{} {} {}", version.id, file.size_bytes, file.sha256);
  }
  ```
</CodeGroup>

响应包含最新版本：

```json
{
  "data": [
    {
      "type": "eligibility_list",
      "id": "elst_011CZkZEw1jJdr7oATSiWoB2",
      "policy": "efs_edc_20261119",
      "file": {
        "size_bytes": 8012345,
        "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
      },
      "created_at": "2026-12-01T17:00:00Z"
    }
  ],
  "next_page": null
}
```

如果此请求返回 404 错误，请检查您是否已接受条款。还要检查凭据是否属于为您的终端客户提供服务的组织。访问权限可能需要几分钟才能生效。如果错误持续存在，或者 `data` 列表为空，请咨询您的客户团队。

如果您的终端客户[直接向 Anthropic 申请](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/end-customer-applications)，您将无法获取该列表，因此出现 404 错误属于预期情况。

然后，使用响应中的 `id` [下载该版本的文件](https://platform.claude.com/docs/zh-CN/api/beta/user_profiles/eligibility_lists/download)：

<CodeGroup>
  ```bash cURL
  curl -fsS https://api.anthropic.com/v1/user_profiles/eligibility_lists/elst_011CZkZEw1jJdr7oATSiWoB2/content \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -o eligibility_list.csv
  ```

  ```bash CLI
  ant beta:user-profiles:eligibility-lists download \
    --eligibility-list-id elst_011CZkZEw1jJdr7oATSiWoB2 \
    --output eligibility_list.csv
  ```

  ```python Python
  client = anthropic.Anthropic()

  file = client.beta.user_profiles.eligibility_lists.download(
      "elst_011CZkZEw1jJdr7oATSiWoB2"
  )

  file.write_to_file("eligibility_list.csv")
  ```

  ```typescript TypeScript
  import { writeFile } from "node:fs/promises";

  const client = new Anthropic();

  const file = await client.beta.userProfiles.eligibilityLists.download(
    "elst_011CZkZEw1jJdr7oATSiWoB2"
  );

  await writeFile("eligibility_list.csv", file.body!);
  ```

  ```csharp C#
  AnthropicClient client = new();

  using var file = await client.Beta.UserProfiles.EligibilityLists.Download(
      "elst_011CZkZEw1jJdr7oATSiWoB2"
  );

  await using var source = await file.ReadAsStream();
  await using var destination = File.Create("eligibility_list.csv");
  await source.CopyToAsync(destination);
  ```

  ```go Go
  client := anthropic.NewClient()

  resp, err := client.Beta.UserProfiles.EligibilityLists.Download(
  	context.Background(),
  	"elst_011CZkZEw1jJdr7oATSiWoB2",
  	anthropic.BetaUserProfileEligibilityListDownloadParams{},
  )
  if err != nil {
  	log.Fatal(err)
  }
  defer resp.Body.Close()

  out, err := os.Create("eligibility_list.csv")
  if err != nil {
  	log.Fatal(err)
  }
  defer out.Close()

  if _, err := io.Copy(out, resp.Body); err != nil {
  	log.Fatal(err)
  }
  ```

  ```java Java
  AnthropicClient client = AnthropicOkHttpClient.fromEnv();

  try (var response = client.beta().userProfiles().eligibilityLists()
          .download("elst_011CZkZEw1jJdr7oATSiWoB2");
      var body = response.body()) {
      Files.copy(body, Path.of("eligibility_list.csv"), StandardCopyOption.REPLACE_EXISTING);
  }
  ```

  ```php PHP
  $client = new Client();

  $file = $client->beta->userProfiles->eligibilityLists->download(
      eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
  );

  file_put_contents('eligibility_list.csv', $file);
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  file = client.beta.user_profiles.eligibility_lists.download("elst_011CZkZEw1jJdr7oATSiWoB2")

  IO.copy_stream(file, "eligibility_list.csv")
  ```

  ```rust Rust
  let client = Client::from_env()?;

  let lists = client.beta().user_profiles().eligibility_lists();
  let file = lists.download("elst_011CZkZEw1jJdr7oATSiWoB2").await?;

  file.save_to("eligibility_list.csv").await?;
  ```
</CodeGroup>

在使用文件之前，请检查其大小和 SHA-256 哈希值是否与 `size_bytes` 和 `sha256` 一致。如果任一值不一致，请重新下载整个文件。

如果下载返回 404 错误，请重新查找最新版本并使用其 ID。您的组织每分钟最多可下载 5 次。超出此限制时，请求会返回 429 错误，因此请等待 60 秒。

在任一请求中，403 错误都表示凭据缺少[这些请求所需的角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#before-you-begin)。遇到 503 错误后，请重试。

## 匹配您的终端客户

该文件有一个标题行和两列：`legal_name` 和 `domains`。分号分隔公司的各个域名，有些公司没有域名。

在您自己的系统上，将每个终端客户的域名和法定名称与列表进行比较。您可以使用自己的工具，也可以使用客户团队提供的匹配脚本。进行此检查时，您无需向 Anthropic 发送终端客户的名称。

| 结果 | 资格 |
| ----- | ----- |
| 域名匹配。 | 如果列表上的法定名称是与您签订协议的公司，则符合条件。否则，不能通过列表获得资格。 |
| 仅法定名称匹配。 | 在您核实其是与您签订协议的公司后符合条件。 |
| 均不匹配。 | 不能通过列表获得资格。 |

将终端客户与列表进行匹配时，请遵循以下规则：

* 使用公司的主域名。忽略个人电子邮件域名，例如 `gmail.com`。
* 分别检查每个法律实体，包括子公司和政府机构。母公司匹配并不涵盖相关实体，除非 Anthropic 以书面形式确认。
* 为每个终端客户记录列表版本的 ID、日期和结果。您需要该 ID 来[标记每个符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)。

仅匹配并不会开启 ZDR。要向终端客户提供 ZDR，您还需要[将其标记为符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)并[分隔其流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。终端客户无需执行任何操作。

对于不匹配的终端客户，请[应用 Anthropic 以书面形式批准的任何标准](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#if-you-check-without-the-list)。列表会发生变化，因此请[在有新版本时](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#when-theres-a-new-version)再次检查这些客户。

## 分隔符合条件的流量

对于您的条款所涵盖的模型，请将流量分为两组：

* 通过启用了 ZDR 的[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)发送**符合条件的终端客户**的请求。
* 请通过另一个启用了 [30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)的独立工作区发送**不符合条件的终端客户**的请求。

如果符合条件的终端客户向其自己的客户提供 Claude，则只有其内部使用可以获得 ZDR。请通过启用了 30 天保留的工作区发送其其他请求。

分隔这两组的方式取决于平台：

* **Claude API、Claude Platform on AWS 和 Claude Models on Google Cloud (Anthropic managed)：** 为每组使用单独的工作区。
* **Amazon Bedrock：** 为每组使用单独的 AWS 账户，并将每组的账户 ID 发送给您的 Anthropic 客户团队。
* **Claude Models on Google Cloud (Google managed)：** 为每组使用单独的 Google Cloud 项目，并将每组的项目编号发送给您的 Anthropic 客户团队，同时说明每个项目服务于哪一组。
* **Microsoft Foundry：** 为每组使用单独的 Azure 订阅，并将符合条件的终端客户放在[具有 Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/microsoft-foundry-data-handling#legacy-zero-data-retention) 的订阅中。将每组的订阅 ID 发送给您的 Anthropic 客户团队。

请将您自己的使用量放在第三个工作区、账户、项目或订阅中。如果您计划采用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)，请改为对您自己的使用量使用[单独的组织](https://support.claude.com/en/articles/9796807-create-and-manage-workspaces-in-the-claude-console#h_816b6c2559)，这样您只需迁移一次流量。在创建该组织之前，请与您的客户团队一起规划其设置，因为新组织在启动时可能没有 Legacy ZDR。

如果您具有 [Legacy ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)，在 Verification Portal 中接受条款会让您的工作区能够以 ZDR 方式访问您的条款所涵盖的模型。

<Warning>
  访问权限开启后，它将涵盖为您的终端客户提供服务的组织中所有未启用 30 天保留的工作区，包括默认工作区。因此，在将不符合条件的终端客户的请求发送到这些模型之前，请先为其设置工作区。
</Warning>

在任何云平台上，请在接受条款之前联系您的 Anthropic 客户团队，因为他们可能需要先设置访问权限。在他们确认该平台上的 ZDR 已开启之前，请勿依赖它，也不要将符合条件的流量迁移到该平台。

在 Amazon Bedrock、Claude Models on Google Cloud (Google managed) 和 Microsoft Foundry 上，ZDR 可以涵盖整个账户、项目或订阅。它可能在您接受条款后的任何时间开启。如果不符合条件的终端客户已在这些平台上使用这些模型，请在接受条款之前迁移其流量；如果您已经接受，请立即迁移。对于 Anthropic 给出了更晚日期的模型，您可以改为最迟在该日期迁移该模型的流量。在 Amazon Bedrock 上，您可能还需要在接受条款后在 AWS 中选择加入（请参阅[为您的终端客户设置 ZDR](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/offer-zero-data-retention?cloud=aws_bedrock#set-up-zdr)）。

### 将 Google Cloud 项目排除在 ZDR 之外

在 Claude Models on Google Cloud (Google managed) 上，ZDR 可以涵盖与您公司关联的每个项目，包括您或 Anthropic 在您接受条款后关联的项目。ZDR 还可能涉及您的条款未涵盖的模型，而项目在 Google Cloud 中的数据保留设置可能无法阻止这一点。您无法在该平台上撤销 ZDR，您的客户团队也可能无法撤销。

因此，对于不应获得 ZDR 的请求（例如不符合条件的终端客户使用您的条款所涵盖的模型时），请使用新项目。请对其进行设置，使其满足所用模型的 [30 天数据保留要求](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。请您的 Anthropic 客户团队将该项目排除在 ZDR 之外，并且在他们确认之前，请勿[在 Verification Portal 中关联该项目](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles-verification-portal#link-an-aws-account-or-google-cloud-project)。

在接受条款之前，您也可以改为请客户团队将这些请求所用的某个已关联项目排除在 ZDR 之外。这样，整个项目都必须满足相同的保留要求。请等待他们确认后再接受条款。

### 设置工作区

要在 Claude API、Claude Platform on AWS 和 Claude Models on Google Cloud (Anthropic managed) 上设置工作区，请按照以下步骤操作：

<Steps>
  <Step title="创建工作区">
    请组织管理员为每组流量[创建一个工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#create-a-workspace)。不要为任一组使用默认工作区。在 Claude API 上，组织角色允许 API 访问的每个用户都可以使用默认工作区。

    新工作区不会复制其他工作区的设置。在使用之前，请检查其[支出和速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#setting-workspace-limits)；如果您使用仅限美国的推理，还请检查其[数据驻留设置](https://platform.claude.com/docs/zh-CN/manage-claude/data-residency#workspace-level-restrictions)。如果您在门户之外签署了 ZDR 条款，请在通过新工作区发送流量之前咨询您的客户团队。
  </Step>

  <Step title="开启 30 天保留">
    <Warning>
      如果您的 [Business Associate Agreement（业务伙伴协议，BAA）](https://support.claude.com/en/articles/15455031) 仅在您使用 ZDR 时才涵盖"protected health information"（受保护的健康信息），即 PHI，请勿通过保留期为 30 天的工作区发送 PHI。
    </Warning>

    请组织管理员为服务于不符合条件的终端客户的工作区[开启 30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)。

    要将 PHI 与[要求 30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)的模型一起使用，请向您的客户团队咨询单独的 [HIPAA 就绪组织](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)。在他们确认该组织已就绪之前，请勿发送 PHI。
  </Step>

  <Step title="设置工作负载">
    在 Claude API 上，为您的工作负载提供其使用的每个工作区的凭据，例如[服务账户的联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#service-accounts)。在 Claude Models on Google Cloud (Anthropic managed) 和 Claude Platform on AWS 上，则改为[在每个请求中指定其工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#access-on-cloud-platforms)。

    如果某个工作负载服务于多个组，请让它根据您的资格检查结果为每个请求选择工作区。更换工作区的工作负载无法访问其旧工作区中的某些资源，因此请查看[哪些资源的范围限定于工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#api-keys-and-resource-scoping)。
  </Step>

  <Step title="测试每个工作区">
    在 Claude API 上，通过每个工作区发送一个请求。在访问权限开启之前，请使用不[要求数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)的模型。检查 [`anthropic-workspace-id` 响应标头](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#identify-the-workspace-behind-an-api-response)是否与该工作区的 ID 一致。
  </Step>
</Steps>

### 检查访问权限是否已开启

在迁移符合条件的流量之前，请检查您的设置。在 Amazon Bedrock、Claude Models on Google Cloud (Google managed) 和 Microsoft Foundry 上，您的 Anthropic 客户团队会确认访问权限已开启。在其他平台上，请确认保留设置并发送测试请求：

<Steps>
  <Step title="确认保留设置">
    请组织管理员在 Claude Console 中打开[数据保留](https://platform.claude.com/data-controls/retention)页面。如果页面顶部有下拉菜单，请在其中选择每个工作区。

    确认服务于不符合条件的终端客户的工作区使用标准（30 天）数据保留，而符合条件的终端客户所用的工作区不使用标准数据保留。错误的设置不会返回错误。
  </Step>

  <Step title="发送测试请求">
    通过符合条件的终端客户所用的工作区，向您的条款所涵盖的模型发送一个请求。在访问权限开启之前，该请求会返回 `404` 错误或[特定模型的数据保留要求](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)中所述的 `400` 错误。请勿为了消除该错误而在该工作区开启 30 天保留。
  </Step>
</Steps>

如果错误持续存在，或者该工作区使用标准数据保留，请联系您的客户团队。

访问权限开启后，请[标记符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)，然后将其流量迁移到启用了 ZDR 的工作区。在访问权限开启且您已记录终端客户符合条件、已标记这些客户并已迁移其流量之前，请勿告知终端客户 ZDR 已适用。

## 标记每个符合条件的终端客户

要向终端客户提供 ZDR，请在其用户配置文件上将其标记为符合条件。标记仅涵盖您检查过的终端客户，因此请勿将其用户配置文件重复用于任何其他人。

通过标记终端客户，您向 Anthropic 表明您已按照条款要求确认了其资格。如果您的条款要求保留记录，您还向 Anthropic 表明您持有这些记录，且 Anthropic 可能会审计这些记录。

使用 `POST /v1/user_profiles/{id}` [更新用户配置文件](https://platform.claude.com/docs/zh-CN/api/beta/user_profiles/update)。在 `policy_attestations` 中，将 `efs_edc_20261119` 设置为 `{"type": "list", "eligibility_list_id": "elst_..."}`，并使用您所匹配版本的 ID。`policy_attestations` 中的其他键保持不变。

对于满足 Anthropic 以书面形式批准的标准的终端客户，请改为将 `efs_edc_20261119` 设置为 `{"type": "policy"}`。

在示例中，请将两个 ID 都替换为您自己的 ID。在 `anthropic-beta` 标头中，发送 `platform-efs-attestation-2026-11-05` beta，且不发送任何名称以 `user-profiles-` 开头的 beta。在 SDK 和 CLI 中，调用 beta 方法并自行传入 beta：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -H "content-type: application/json" \
    -d '{
      "policy_attestations": {
        "efs_edc_20261119": {
          "type": "list",
          "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2"
        }
      }
    }'
  ```

  ```bash CLI
  ant beta:user-profiles update \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119:
      type: list
      eligibility_list_id: elst_011CZkZEw1jJdr7oATSiWoB2
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      policy_attestations={
          "efs_edc_20261119": {
              "type": "list",
              "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
          },
      },
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.policy_attestations)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.beta.userProfiles.update("uprof_011CZkZCu8hGbp5mYRQgUmz9", {
    policy_attestations: {
      efs_edc_20261119: {
        type: "list",
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.policy_attestations);
  ```

  ```csharp C#
  using Anthropic.Models.Beta.UserProfiles;

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      new()
      {
          PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
          {
              ["efs_edc_20261119"] = new BetaUserProfilePolicyAttestationListMatch(
                  "elst_011CZkZEw1jJdr7oATSiWoB2"
              ),
          },
          Betas = ["platform-efs-attestation-2026-11-05"],
      }
  );

  Console.WriteLine(profile.PolicyAttestations["efs_edc_20261119"]);
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.Update(
  	context.Background(),
  	"uprof_011CZkZCu8hGbp5mYRQgUmz9",
  	anthropic.BetaUserProfileUpdateParams{
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": anthropic.BetaUserProfilePolicyAttestationParamsOfList(
  				"elst_011CZkZEw1jJdr7oATSiWoB2",
  			),
  		},
  		Betas: []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.PolicyAttestations["efs_edc_20261119"].RawJSON())
  ```

  ```java Java
  import com.anthropic.core.JsonValue;
  import com.anthropic.models.beta.userprofiles.UserProfileUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileUpdateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonValue.from(Map.of(
              "type", "list",
              "eligibility_list_id", "elst_011CZkZEw1jJdr7oATSiWoB2")))
          .build();
      var params = UserProfileUpdateParams.builder()
          .policyAttestations(attestations)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().update("uprof_011CZkZCu8hGbp5mYRQgUmz9", params);

      IO.println(profile.policyAttestations());
  }
  ```

  ```php PHP
  use Anthropic\Beta\UserProfiles\BetaUserProfilePolicyAttestationListMatch;

  $client = new Client();

  $profile = $client->beta->userProfiles->update(
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      policyAttestations: [
          'efs_edc_20261119' => BetaUserProfilePolicyAttestationListMatch::with(
              eligibilityListID: 'elst_011CZkZEw1jJdr7oATSiWoB2',
          ),
      ],
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo json_encode($profile->policyAttestations, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.beta.user_profiles.update(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    policy_attestations: {
      efs_edc_20261119: {
        type: :list,
        eligibility_list_id: "elst_011CZkZEw1jJdr7oATSiWoB2"
      }
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  )

  puts profile.policy_attestations
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::{
          AnthropicBeta,
          user_profiles::{BetaUserProfilePolicyAttestationParams, UserProfileUpdateParams},
      },
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let attestation = BetaUserProfilePolicyAttestationParams::list("elst_011CZkZEw1jJdr7oATSiWoB2");
      let params = UserProfileUpdateParams::new("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .policy_attestations([("efs_edc_20261119", attestation)])
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().update(params).await?;

      println!("{:#?}", profile.policy_attestations);
      Ok(())
  }
  ```
</CodeGroup>

响应会在 `policy_attestations` 中显示该标记。要在之后读取该标记，请使用相同的 beta 标头检索用户配置文件。

然后，在此终端客户的每个请求中[发送用户配置文件的 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#attribute-each-request)。

如果更新失败，请检查状态：

| 状态 | 含义 |
| ----- | ----- |
| `400` | 缺少 beta 标头。 |
| `400` | `elst_` ID 不是已发布的版本，或者属于[已停用版本](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#when-theres-a-new-version)。 |
| `400` | 您的组织无权访问该列表。 |
| `400` | 您发送了 `policy` 值，但您的组织必须指定列表版本。 |
| `403` | 凭据缺少[所需角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs)。 |
| `403` | 您的组织无法标记终端客户。请检查与[列表 404 错误](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)相同的事项。 |
| `503` | Anthropic 无法检查您的访问权限。请重试。 |

## 规则和特殊情况

### 如果您没有 Legacy ZDR

要确认您是否具有 Legacy ZDR，请在[数据保留](https://platform.claude.com/data-controls/retention)页面上检查新工作区的设置。如果没有 Legacy ZDR，您的工作区使用标准数据保留，仅接受条款不会改变这一点。在分隔流量之前，请向您的客户团队咨询如何获取 Legacy ZDR。

### 如果您的组织已关联

对于在门户中已关联的组织，请在其中一个位于 Claude API 上的组织中接受一次条款。这将涵盖所有未启用 [HIPAA 就绪](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#hipaa-readiness)且设置为 [**Customer use**](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/setup-console#accept-the-terms-steps) 的已关联组织。对于云平台上的组织，请让您的客户团队检查该设置。

接受条款的人必须是每个已关联组织的管理员，但 Claude Platform on AWS、Claude Models on Google Cloud (Anthropic managed) 或 Microsoft Foundry 上的组织除外。

### 如果您的终端用户无法引导模型或向模型发送提示

终端用户是指您公司以外使用您的产品或服务的人员。如果他们无法引导模型或向模型发送提示，请对您产品中的[每项服务进行分类](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/promptable-offerings#classify-an-offering)。如果您的客户团队确认您只有 non-promptable 服务，则这些服务不需要 Platform Zero Data Retention terms。此外，请向您的客户团队询问此检查对您如何适用、如何分隔流量以及您需要多少个用户配置文件。

### 有新版本时

Anthropic 可能会向列表中添加公司或从中移除公司，每次变更都是一个新版本。要了解是否有新版本，请重复[使用 API 下载列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)中的第一个请求。然后，将 ID 与您持有的 ID 进行比较。当 ID 发生变化时，请下载新文件，并将其用于您尚未标记的终端客户。

Anthropic 也可能会停用某个版本。如果您发送已停用版本的 ID 来标记终端客户，请求会返回 `400` 错误。请将该终端客户与最新版本进行匹配，并使用该版本的 ID 对其进行标记。

新版本或已停用版本不会改变您已做出的标记，因此您无需再次发送标记。如果终端客户在您首次以 ZDR 方式为其提供服务时符合条件，则会一直符合条件，即使其之后不再出现在列表上也是如此。除非 Anthropic 另行通知您，否则此规则始终适用。对于 Claude Opus 5.6，终端客户必须在您于 2027 年 2 月 1 日或之后首次以 ZDR 方式为其提供服务时符合条件。

要结束终端客户的 ZDR，请停止以 ZDR 方式发送其请求。仅当该终端客户未同时[通过您享有 Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules#customers-with-zdr) 时，才[移除其标记](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#remove-a-mark)。

### 如果您要替换用户配置文件

终端客户的用户配置文件不应更改。如果您需要更改，在任何 30 天期间内请勿更改超过一次。在发送新用户配置文件的 ID 之前，请先[标记该新用户配置文件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)。

### 如果您需要移除标记

首先，停止以 ZDR 方式发送该终端客户的请求。移除标记不会为您执行此操作。然后，使用您[标记终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)时所用的相同 beta 更新用户配置文件，并将 `efs_edc_20261119` 设置为 `null`：

<CodeGroup>
  ```bash cURL
  curl https://api.anthropic.com/v1/user_profiles/uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
    -H "anthropic-version: 2026-10-21" \
    -H "anthropic-beta: platform-efs-attestation-2026-11-05" \
    -H "content-type: application/json" \
    -d '{
      "policy_attestations": {
        "efs_edc_20261119": null
      }
    }'
  ```

  ```bash CLI
  ant beta:user-profiles update \
    --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
    --beta platform-efs-attestation-2026-11-05 <<YAML
  policy_attestations:
    efs_edc_20261119: null
  YAML
  ```

  ```python Python
  client = anthropic.Anthropic()

  profile = client.beta.user_profiles.update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      policy_attestations={"efs_edc_20261119": None},
      betas=["platform-efs-attestation-2026-11-05"],
  )

  print(profile.policy_attestations)
  ```

  ```typescript TypeScript
  const client = new Anthropic();

  const profile = await client.beta.userProfiles.update("uprof_011CZkZCu8hGbp5mYRQgUmz9", {
    policy_attestations: { efs_edc_20261119: null },
    betas: ["platform-efs-attestation-2026-11-05"]
  });

  console.log(profile.policy_attestations);
  ```

  ```csharp C#
  using System.Text.Json;
  using Anthropic.Models.Beta.UserProfiles;

  AnthropicClient client = new();

  var profile = await client.Beta.UserProfiles.Update(
      "uprof_011CZkZCu8hGbp5mYRQgUmz9",
      new()
      {
          PolicyAttestations = new Dictionary<string, BetaUserProfilePolicyAttestationParams?>
          {
              ["efs_edc_20261119"] = null,
          },
          Betas = ["platform-efs-attestation-2026-11-05"],
      }
  );

  Console.WriteLine(JsonSerializer.Serialize(profile.PolicyAttestations));
  ```

  ```go Go
  client := anthropic.NewClient()

  profile, err := client.Beta.UserProfiles.Update(
  	context.Background(),
  	"uprof_011CZkZCu8hGbp5mYRQgUmz9",
  	anthropic.BetaUserProfileUpdateParams{
  		PolicyAttestations: map[string]anthropic.BetaUserProfilePolicyAttestationParamsUnion{
  			"efs_edc_20261119": param.NullStruct[anthropic.BetaUserProfilePolicyAttestationParamsUnion](),
  		},
  		Betas: []anthropic.AnthropicBeta{"platform-efs-attestation-2026-11-05"},
  	},
  )
  if err != nil {
  	log.Fatal(err)
  }

  fmt.Println(profile.JSON.PolicyAttestations.Raw())
  ```

  ```java Java
  import com.anthropic.core.JsonNull;
  import com.anthropic.models.beta.userprofiles.UserProfileUpdateParams;

  void main() {
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var attestations = UserProfileUpdateParams.PolicyAttestations.builder()
          .putAdditionalProperty("efs_edc_20261119", JsonNull.of())
          .build();
      var params = UserProfileUpdateParams.builder()
          .policyAttestations(attestations)
          .addBeta("platform-efs-attestation-2026-11-05")
          .build();
      var profile = client.beta().userProfiles().update("uprof_011CZkZCu8hGbp5mYRQgUmz9", params);

      IO.println(profile.policyAttestations());
  }
  ```

  ```php PHP
  $client = new Client();

  $profile = $client->beta->userProfiles->update(
      userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
      policyAttestations: ['efs_edc_20261119' => null],
      betas: ['platform-efs-attestation-2026-11-05'],
  );

  echo json_encode($profile->policyAttestations, JSON_PRETTY_PRINT), PHP_EOL;
  ```

  ```ruby Ruby
  client = Anthropic::Client.new

  profile = client.beta.user_profiles.update(
    "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    policy_attestations: {
      efs_edc_20261119: nil
    },
    betas: ["platform-efs-attestation-2026-11-05"]
  )

  puts profile.policy_attestations
  ```

  ```rust Rust
  use anthropic::{
      Client,
      types::beta::{AnthropicBeta, user_profiles::UserProfileUpdateParams},
  };

  #[tokio::main]
  async fn main() -> anthropic::Result<()> {
      let client = Client::from_env()?;

      let params = UserProfileUpdateParams::new("uprof_011CZkZCu8hGbp5mYRQgUmz9")
          .policy_attestations([("efs_edc_20261119", None)])
          .add_beta(AnthropicBeta::PlatformEfsAttestation2026_11_05);
      let profile = client.beta().user_profiles().update(params).await?;

      println!("{:#?}", profile.policy_attestations);
      Ok(())
  }
  ```
</CodeGroup>

响应中的 `policy_attestations` 将不再显示 `efs_edc_20261119`。
