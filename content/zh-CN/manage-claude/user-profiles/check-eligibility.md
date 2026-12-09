---
title: 检查哪些终端客户符合条件
url: https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility
description: 根据书面标准或资格列表，了解哪些终端客户满足 Anthropic 的零数据保留资格标准。
---

在您向客户（“终端客户”）提供零数据保留（ZDR）之前，请检查其中哪些客户符合条件。如果终端客户满足 Anthropic 的资格标准，则该客户符合条件。此检查适用于[某些模型](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。在此检查所涵盖的模型上，您必须对不符合条件的终端客户使用标准数据保留。

首先，根据 Anthropic 的标准检查您的终端客户。一种检查方法是使用 Anthropic 的资格列表，您在自己的系统上与该列表进行匹配。然后，[将符合条件的流量与其他流量分隔开](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。在创建用户配置文件后，您还需要标记符合条件的终端客户。

## 开始之前

您需要以下内容：

* **已接受的条款：** 只有在您接受涵盖终端客户流量的条款后，才能获取该列表。您之前接受的条款可能不算数。请在 [Verification Portal](https://portal.anthropic.com) 中查找当前条款。如果您在那里看不到这些条款，请咨询您的客户团队。
* **终端客户列表：** 包括每家公司的法定名称和主域名。
* **要标记终端客户，需为每个客户创建一个用户配置文件：** 请参阅[创建用户配置文件并归属请求](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests)。
* **凭据：** 在您自己的机器上，使用 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)。对于工作负载，使用具有 `workspace:developer` 范围的[工作负载身份联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#set-up-federation)。该凭据需要[开发者角色或更高角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#which-role-a-credential-needs)。

## 对照标准进行检查

本节适用于其资格标准已获得 Anthropic 书面批准的平台。如果您没有已批准的标准，请使用列表：请参阅[获取列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-the-list)。

将您的标准应用于每个终端客户。记录标准、日期和结果。在[标记这些终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)时，请使用 `policy` 值。对于不满足这些标准的终端客户，也请[获取列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-the-list)并进行检查。

列表上的终端客户符合条件。如果终端客户既不满足 Anthropic 以书面形式批准的标准，也不在列表上，请将其视为不符合条件。

## 获取列表

在您接受条款后，[使用 API 下载每个版本](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)。如果您无法使用 API，您的客户团队可以将列表以文件形式发送给您。同时请向他们索取版本的 ID。

Anthropic 以一系列版本的形式发布该列表。每个版本都是一个完整的 CSV 文件，并有自己的 ID，以 `elst_` 开头。根据您与 Anthropic 签订的协议，该列表是保密的：仅将其用于检查资格，并仅与您组织内为完成此项工作而需要查看该列表的人员共享。

### 使用 API 下载列表

列表请求仅适用于 Claude API。在云平台上，请从您在 Claude API 上的组织发送这些请求。如果您没有这样的组织，请向您的客户团队索取该文件。

每个版本下载一次即可，无需为每个终端客户各下载一次。

两个请求都需要 `platform-efs-attestation-2026-11-05` beta，您在标记终端客户时也会发送该 beta。对于这两个请求，SDK 和 CLI 会为您发送该 beta。

首先，查找最新版本。在 `policy` 中发送 `efs_edc_20261119`，即该列表所属的 Anthropic 策略的名称。标记终端客户时，您也使用相同的名称：

<CodeGroup>
  <CodeGroupItem>
    本页中的 cURL 示例从 [CLI 登录](https://platform.claude.com/docs/zh-CN/cli-sdks-libraries/cli/authentication)获取访问令牌。工作负载则发送其[联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#authenticate-from-your-workload)，密钥持有者在 `x-api-key` 标头中发送开发者 API 密钥。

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

然后，使用响应中的 `id` 下载该版本的文件：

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
</CodeGroup>

在使用文件之前，请检查其大小和 SHA-256 哈希值是否与 `size_bytes` 和 `sha256` 一致。如果任一值不一致，请重新下载整个文件。

将版本的 ID 与您的结果一起存储。在[标记终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)时，您需要指定该 ID。

如果下载返回 404 错误，请重新查找最新版本并使用其 ID。您的组织每分钟最多可下载 5 次。超出此限制时，请求会返回 429 错误，因此请等待 60 秒。

在任一请求中，403 错误都表示凭据缺少[这些请求所需的角色](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#before-you-begin)。遇到 503 错误后，请重试。

## 匹配您的终端客户

该文件有一个标题行和两列：`legal_name` 和 `domains`。分号分隔公司的各个域名，有些公司没有域名。

在您自己的系统上，将每个终端客户的域名和法定名称与列表进行比较。您可以使用自己的工具，也可以使用客户团队提供的匹配脚本。进行此检查时，您无需向 Anthropic 发送终端客户的名称。

| 结果 | 资格 |
| ----- | ----- |
| 域名匹配。 | 如果列表上的法定名称是与您签订协议的公司，则符合条件。否则，不能通过列表获得资格。 |
| 仅法定名称匹配。 | 在您核实是同一家公司后符合条件。 |
| 均不匹配。 | 不能通过列表获得资格。 |

匹配终端客户时，请遵循以下规则：

* 使用公司的主域名。忽略个人电子邮件域名，例如 `gmail.com`。
* 分别检查每个法律实体，包括子公司和政府机构。母公司匹配并不涵盖相关实体，除非 Anthropic 以书面形式确认。
* 为每个终端客户记录列表版本、日期和结果。

仅匹配并不会开启 ZDR。要向终端客户提供 ZDR，您还需要[将其标记为符合条件](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)并[分隔其流量](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。终端客户无需执行任何操作。

对于不匹配的终端客户，请[应用 Anthropic 以书面形式批准的任何标准](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#if-you-check-without-the-list)。Anthropic 可能会从列表中移除公司，因此另请参阅[有新版本时](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#when-theres-a-new-version)。

## 分隔符合条件的流量

对于您的条款所涵盖的模型，请通过启用了 ZDR 的[工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces)发送符合条件的终端客户的请求。通过另一个启用了 [30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)的独立工作区发送不符合条件的终端客户的请求。

在 Verification Portal 中接受条款会为您的工作区开启访问权限。访问权限开启后，它将涵盖为您的终端客户提供服务的组织中所有未启用 30 天保留的工作区，包括默认工作区。因此，在将不符合条件的终端客户的请求发送到这些模型之前，请先为其设置工作区。

您为此创建的工作区不会复制您其他工作区的设置。在通过该工作区发送请求之前，如果您使用仅限美国的推理，请检查其[数据驻留设置](https://platform.claude.com/docs/zh-CN/manage-claude/data-residency#workspace-level-restrictions)。另请检查其[支出和速率限制](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#setting-workspace-limits)。

在何处分隔这两组取决于您的平台：

* **Claude API、Claude Platform on AWS 和 Claude Models on Google Cloud (Anthropic managed)：** 为每组使用单独的工作区。
* **Amazon Bedrock：** 请咨询您的客户团队。
* **Claude Models on Google Cloud (Google managed)：** 请咨询您的客户团队。
* **Microsoft Foundry：** 请咨询您的客户团队。

如果您自己的使用量与终端客户流量位于同一组织中，请通过第三个工作区发送。如果您计划采用 [Enterprise Frontier Safeguards](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-frontier-safeguards/overview)，请改为对您自己的使用量使用单独的组织。这样，您只需迁移一次流量。

要设置工作区，请按以下步骤操作：

<Steps>
  <Step title="创建工作区">
    请组织管理员为每组流量[创建一个工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#create-a-workspace)。不要为任一组使用默认工作区，因为它始终遵循组织的数据保留设置。
  </Step>

  <Step title="开启 30 天保留">
    此步骤仅适用于具有[旧版 ZDR 安排](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#zero-data-retention-zdr-scope)的组织。在其他组织中，工作区使用标准数据保留，接受条款不会改变这一点。请联系您的客户团队以获取 ZDR，然后返回此步骤。如果您不确定适用哪种情况，请在 Claude Console 的[数据保留](https://platform.claude.com/data-controls/retention)页面上检查新工作区的设置。

    请组织管理员为服务于不符合条件的终端客户的工作区[开启 30 天保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)。
  </Step>

  <Step title="设置您的工作负载">
    在 Claude API 上，为您的工作负载提供其发送请求所用的每个工作区的凭据。使用[服务账户的联合令牌](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#service-accounts)或[开发者 API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#scope)。在 Claude Models on Google Cloud (Anthropic managed) 和 Claude Platform on AWS 上，则改为[在每个请求中指定其工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#access-on-cloud-platforms)。

    如果某个工作负载服务于多个组，请让它根据您的资格检查结果为每个请求选择工作区。迁移到新工作区的工作负载无法访问其旧工作区中的某些资源，因此请查看[哪些资源的范围限定于工作区](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#api-keys-and-resource-scoping)。
  </Step>

  <Step title="测试每个工作区">
    在 Claude API 上，通过每个工作区发送一个请求。在访问权限开启之前，请使用不[要求数据保留](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)的模型。检查 [`anthropic-workspace-id` 响应标头](https://platform.claude.com/docs/zh-CN/manage-claude/workspaces#identify-the-workspace-behind-an-api-response)是否与该工作区的 ID 一致。
  </Step>
</Steps>

### 检查访问权限是否已开启

在迁移符合条件的流量之前，请检查您的设置：

1. 请组织管理员在 Claude Console 中打开[数据保留](https://platform.claude.com/data-controls/retention)页面。如果页面顶部有下拉菜单，请在其中选择每个工作区。
2. 确认服务于不符合条件的终端客户的工作区使用标准数据保留，而符合条件的终端客户所用的工作区不使用标准数据保留。错误的设置不会返回错误。
3. 通过符合条件的终端客户所用的工作区，向您的条款所涵盖的模型发送一个请求。在访问权限开启之前，该请求会[返回 `400` 错误](https://platform.claude.com/docs/zh-CN/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)。

请勿为了消除该错误而在该工作区开启 30 天保留。如果错误持续存在，或者该工作区使用标准数据保留，请联系您的客户团队。在 Amazon Bedrock、Claude Models on Google Cloud (Google managed) 和 Microsoft Foundry 上，请咨询您的客户团队如何检查。

访问权限开启后，将符合条件的流量迁移到符合条件的终端客户所用的工作区。在访问权限开启且您已记录该客户符合条件、已标记该客户并已迁移其流量之前，请勿告知终端客户 ZDR 已适用。

## 标记每个符合条件的终端客户

要向终端客户提供 ZDR，请在其用户配置文件上将其标记为符合条件。标记仅涵盖您检查过的终端客户，因此请勿重复使用用户配置文件。标记不会迁移流量，因此您仍需要[单独的工作区](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#separate-eligible-traffic)。

通过标记终端客户，您向 Anthropic 表明您已按照条款要求确认了其资格。您还向 Anthropic 表明您持有条款所要求的记录。Anthropic 可能会审计这些记录。在您[移除标记](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#remove-a-mark)之前，请停止以 ZDR 方式发送该终端客户的请求。

使用 `POST /v1/user_profiles/{id}` 更新用户配置文件。在 `policy_attestations` 中，将 `efs_edc_20261119` 设置为 `{"type": "list", "eligibility_list_id": "elst_..."}`，并使用您所匹配版本的 ID。`policy_attestations` 中的其他键保持不变。

对于满足 Anthropic 以书面形式批准的标准的终端客户，请改为将 `efs_edc_20261119` 设置为 `{"type": "policy"}`。

请使用您自己的用户配置文件 ID 替换示例中的 ID。如果您发送 `list` 值，还请使用您自己的版本 ID。在 `anthropic-beta` 标头中，发送 `platform-efs-attestation-2026-11-05` beta，且不发送任何名称以 `user-profiles-` 开头的 beta。在 SDK 和 CLI 中，调用 beta 方法并自行传入 beta：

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
</CodeGroup>

响应会在 `policy_attestations` 中显示该标记。要在之后读取该标记，请使用相同的 beta 标头检索用户配置文件。如果更新失败，请检查状态：

| 状态 | 含义 |
| ----- | ----- |
| `400` | 缺少 beta 标头、ID 不是已发布的版本，或您的组织无权访问该列表。或者，您发送了 `policy` 值，但您的组织必须指定列表版本。测试组织也会收到 `400`。 |
| `403` | 凭据缺少所需角色，或您的组织无法标记终端客户。对于第二种情况，请检查与[列表 404 错误](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)相同的事项。 |
| `503` | Anthropic 无法检查您的访问权限。请重试。 |

然后，在此终端客户的每个请求中[发送用户配置文件的 ID](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/attribute-requests#attribute-each-request)。

## 规则和特殊情况

### 如果您的终端用户无法向模型发送提示

终端用户是指您公司以外使用您的产品或服务的人员。如果您的终端用户无法向模型发送提示，请向您的客户团队询问此检查对您如何适用，以及如何分隔该流量。

### 有新版本时

Anthropic 可能会向列表中添加公司或从中移除公司，每次变更都是一个新版本。要了解是否有新版本，请重复[使用 API 下载列表](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#download-with-the-api)中的第一个请求。然后，将 ID 与您持有的 ID 进行比较。当 ID 发生变化时，请下载新文件。

当您获得新版本时，请重新匹配您的终端客户。如果您之前匹配的终端客户不在新版本上，请咨询您的客户团队。

您之前的标记在您移除之前会一直保留。对于仍在列表上的终端客户，您无需再次发送标记。如果某个终端客户不再符合条件，请[移除其标记](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#remove-a-mark)。

### 如果您需要移除标记

首先，停止以 ZDR 方式发送该终端客户的请求。移除标记不会为您执行此操作。然后，发送[标记每个符合条件的终端客户](https://platform.claude.com/docs/zh-CN/manage-claude/user-profiles/check-eligibility#mark-each-eligible-end-customer)中的更新，并将 `efs_edc_20261119` 设置为 `null`。
