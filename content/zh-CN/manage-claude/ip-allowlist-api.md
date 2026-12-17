---
title: 使用 Admin API 管理 IP 允许列表
url: https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api
description: 从管理您网络的系统中读取和替换您组织的 IP 允许列表。
featureMetadata:
  status: beta
  betaHeader: admin-ip-allowlist-2026-10-22
---

假设您组织的 [IP 允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist)处于开启状态，而您的办公室搬迁到了新的 IP 地址。在有人添加该地址之前，允许列表会阻止来自该地址的请求。借助 Admin API，您自己的系统可以进行这项更改或对列表的任何其他更改，例如删除您不再使用的范围。它们还可以读取列表以进行审计。

该 API 更改的是与 Claude Console 或 claude.ai 中设置页面相同的列表。它无法开启或关闭允许列表。管理允许列表的人员（例如管理员或所有者）需要在设置中执行此操作：请参阅[开启允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist#turn-on-the-allowlist)。

## 开始之前

为您要管理其列表的组织获取凭据。凭据取决于组织的类型。

### Claude Console 组织

如果您在 Claude Console 中拥有个人账户，请先[设置组织](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#availability)。然后，使用任一 [Admin API 凭据](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api#authentication)来读取和替换列表：

* [具有 `org:admin` 范围的访问令牌](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#get-a-token-with-the-org-admin-scope)，本页示例使用此凭据
* [个人密钥或服务账户密钥](https://platform.claude.com/docs/zh-CN/manage-claude/api-keys#key-types)
* [Console Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-console-organization)

如果您使用个人密钥或服务账户密钥，请选择一个不限定于工作区、且其关联账户具有管理员角色的密钥。

### Claude Enterprise 组织

您的主要所有者在 claude.ai 中、在您要管理其列表的组织内[创建 Enterprise Admin API 密钥](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)。该密钥只能访问该组织的列表，并且需要以下范围之一：

| 范围 | 允许的操作 |
| ----- | ----- |
| `read:ip_allowlist` | 读取列表 |
| `write:ip_allowlist` | 读取和替换列表 |
| `read:org_audit` | 读取列表和[其他组织数据](https://platform.claude.com/docs/zh-CN/manage-claude/enterprise-admin-api-key-scopes#across-several-apis) |

## 更新列表

写入会替换整个列表，因此请先读取列表，然后发送您想要的完整列表。如果您要替换正在使用的范围，请改为按照[如果您将流量迁移到新范围](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#if-you-move-traffic-to-a-new-range)中的步骤操作。

每个请求都必须包含 [`anthropic-version` 标头](https://platform.claude.com/docs/zh-CN/api/versioning)和 [beta 标头](https://platform.claude.com/docs/zh-CN/api/beta-headers) `anthropic-beta: admin-ip-allowlist-2026-10-22`。在允许列表开启期间，请从列表中的地址发送请求。IPv4 和 IPv6 各自需要单独的范围。SDK 和 `ant` CLI 会为您发送 beta 标头。它们从 `ANTHROPIC_AUTH_TOKEN` 读取令牌，或从 `ANTHROPIC_API_KEY` 读取密钥。当两者都已设置时，它们会发送密钥，因此如需使用令牌，请取消设置密钥。

<Steps>
  <Step title="读取当前列表">
    发送 `GET /v1/organizations/ip_allowlist`：

    <CodeGroup>
      <CodeGroupItem>
        将 `ANTHROPIC_AUTH_TOKEN` 环境变量设置为您的[访问令牌](https://platform.claude.com/docs/zh-CN/manage-claude/admin-api-keys#get-a-token-with-the-org-admin-scope)。如需使用密钥（例如 Enterprise Admin API 密钥），请在 `x-api-key` 标头中发送它，以代替 `authorization`。

        ```bash cURL
        curl "https://api.anthropic.com/v1/organizations/ip_allowlist" \
          -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
          -H "anthropic-version: 2026-10-21" \
          -H "anthropic-beta: admin-ip-allowlist-2026-10-22"
        ```
      </CodeGroupItem>

      ```bash CLI
      ant beta:organization:ip-allowlist retrieve
      ```

      ```python Python
      client = anthropic.Anthropic()

      allowlist = client.beta.organization.ip_allowlist.retrieve()

      print(f"ranges: {', '.join(allowlist.ip_ranges)}")
      print(f"version: {allowlist.ip_ranges_version}")
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const allowlist = await client.beta.organization.ipAllowlist.retrieve();

      console.log(`ranges: ${allowlist.ip_ranges.join(", ")}`);
      console.log(`version: ${allowlist.ip_ranges_version}`);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var allowlist = await client.Beta.Organization.IPAllowlist.Retrieve();

      Console.WriteLine($"ranges: {string.Join(", ", allowlist.IPRanges)}");
      Console.WriteLine($"version: {allowlist.IPRangesVersion}");
      ```

      ```go Go
      client := anthropic.NewClient()

      allowlist, err := client.Beta.Organization.IPAllowlist.Get(context.Background(), anthropic.BetaOrganizationIPAllowlistGetParams{})
      if err != nil {
      	log.Fatal(err)
      }

      fmt.Printf("ranges: %s\n", strings.Join(allowlist.IPRanges, ", "))
      fmt.Printf("version: %s\n", allowlist.IPRangesVersion)
      ```

      ```java Java
      AnthropicClient client = AnthropicOkHttpClient.fromEnv();

      var allowlist = client.beta().organization().ipAllowlist().retrieve();

      IO.println("ranges: " + String.join(", ", allowlist.ipRanges()));
      IO.println("version: " + allowlist.ipRangesVersion());
      ```

      ```php PHP
      $client = new Client();

      $allowlist = $client->beta->organization->ipAllowlist->retrieve();

      echo 'ranges: ' . implode(', ', $allowlist->ipRanges) . "\n";
      echo "version: {$allowlist->ipRangesVersion}\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      allowlist = client.beta.organization.ip_allowlist.retrieve

      puts "ranges: #{allowlist.ip_ranges.join(", ")}"
      puts "version: #{allowlist.ip_ranges_version}"
      ```

      ```rust Rust
      // cargo add anthropic --features admin
      let client = anthropic::Client::from_env()?;

      let params = IpAllowlistRetrieveParams::new();
      let allowlist = client
          .beta()
          .organization()
          .ip_allowlist()
          .retrieve(params)
          .await?;

      println!("ranges: {}", allowlist.ip_ranges.join(", "));
      println!("version: {}", allowlist.ip_ranges_version);
      ```
    </CodeGroup>

    响应包含范围、标识此列表的版本以及允许列表的状态：

    ```json
    {
      "type": "ip_allowlist",
      "ip_ranges": ["198.51.100.0/24", "203.0.113.0/24"],
      "ip_ranges_version": "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8",
      "enforcement": {
        "type": "enabled",
        "admin_access": { "type": "any_address" }
      }
    }
    ```

    当允许列表开启时，`enforcement.type` 为 `enabled`。当允许列表关闭时，`enforcement` 为 `{ "type": "disabled" }`。在首次写入之前，请使用 `admin_access` 检查您是否有[恢复访问的途径](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#keep-a-way-back-in)。
  </Step>

  <Step title="发送新列表">
    <Warning>
      您遗漏的任何范围都会被删除，因此一个请求就可能阻止您的用户和您的其他系统。
    </Warning>

    API 仅检查列表是否保留了您发送请求所用的地址，并且仅在允许列表开启时进行此检查。您无法重新添加超出[允许列表限制](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#limits)的已删除范围。

    发送 `POST /v1/organizations/ip_allowlist`，其中包含列表应保留的每个范围以及您读取时获得的 `ip_ranges_version`。这两个字段都是必需的。请按照允许列表的[条目格式](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist#entry-format)编写每个范围。此示例保留两个范围并添加一个：

    <CodeGroup>
      ```bash cURL
      curl "https://api.anthropic.com/v1/organizations/ip_allowlist" \
        -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
        -H "anthropic-version: 2026-10-21" \
        -H "anthropic-beta: admin-ip-allowlist-2026-10-22" \
        -H "content-type: application/json" \
        -d '{
          "ip_ranges": ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
          "ip_ranges_version": "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
        }'
      ```

      ```bash CLI
      ant beta:organization:ip-allowlist update \
        --ip-range 198.51.100.0/24 \
        --ip-range 203.0.113.0/24 \
        --ip-range 2001:db8::/48 \
        --ip-ranges-version 09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8
      ```

      ```python Python
      client = anthropic.Anthropic()

      allowlist = client.beta.organization.ip_allowlist.update(
          ip_ranges=["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
          ip_ranges_version="09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8",
      )

      print(f"ranges: {', '.join(allowlist.ip_ranges)}")
      print(f"version: {allowlist.ip_ranges_version}")
      ```

      ```typescript TypeScript
      const client = new Anthropic();

      const allowlist = await client.beta.organization.ipAllowlist.update({
        ip_ranges: ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
        ip_ranges_version: "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
      });

      console.log(`ranges: ${allowlist.ip_ranges.join(", ")}`);
      console.log(`version: ${allowlist.ip_ranges_version}`);
      ```

      ```csharp C#
      AnthropicClient client = new();

      var allowlist = await client.Beta.Organization.IPAllowlist.Update(new()
      {
          IPRanges = ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
          IPRangesVersion = "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
      });

      Console.WriteLine($"ranges: {string.Join(", ", allowlist.IPRanges)}");
      Console.WriteLine($"version: {allowlist.IPRangesVersion}");
      ```

      ```go Go
      client := anthropic.NewClient()

      allowlist, err := client.Beta.Organization.IPAllowlist.Update(context.Background(), anthropic.BetaOrganizationIPAllowlistUpdateParams{
      	IPRanges:        []string{"198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"},
      	IPRangesVersion: "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8",
      })
      if err != nil {
      	log.Fatal(err)
      }

      fmt.Printf("ranges: %s\n", strings.Join(allowlist.IPRanges, ", "))
      fmt.Printf("version: %s\n", allowlist.IPRangesVersion)
      ```

      ```java Java
      import com.anthropic.models.beta.organization.ipallowlist.IpAllowlistUpdateParams;

      void main() {
          AnthropicClient client = AnthropicOkHttpClient.fromEnv();

          var params = IpAllowlistUpdateParams.builder()
              .addIpRange("198.51.100.0/24")
              .addIpRange("203.0.113.0/24")
              .addIpRange("2001:db8::/48")
              .ipRangesVersion("09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8")
              .build();
          var allowlist = client.beta().organization().ipAllowlist().update(params);

          IO.println("ranges: " + String.join(", ", allowlist.ipRanges()));
          IO.println("version: " + allowlist.ipRangesVersion());
      }
      ```

      ```php PHP
      $client = new Client();

      $allowlist = $client->beta->organization->ipAllowlist->update(
          ipRanges: ['198.51.100.0/24', '203.0.113.0/24', '2001:db8::/48'],
          ipRangesVersion: '09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8',
      );

      echo 'ranges: ' . implode(', ', $allowlist->ipRanges) . "\n";
      echo "version: {$allowlist->ipRangesVersion}\n";
      ```

      ```ruby Ruby
      client = Anthropic::Client.new

      allowlist = client.beta.organization.ip_allowlist.update(
        ip_ranges: ["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"],
        ip_ranges_version: "09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8"
      )

      puts "ranges: #{allowlist.ip_ranges.join(", ")}"
      puts "version: #{allowlist.ip_ranges_version}"
      ```

      ```rust Rust
      let client = anthropic::Client::from_env()?;

      let params = IpAllowlistUpdateParams::builder()
          .ip_ranges(["198.51.100.0/24", "203.0.113.0/24", "2001:db8::/48"])
          .ip_ranges_version("09b7842f4c2732d8848f1d4c2fa72b037903aaa8568c48d3db55a3c7bed395a8")
          .build();
      let allowlist = client
          .beta()
          .organization()
          .ip_allowlist()
          .update(params)
          .await?;

      println!("ranges: {}", allowlist.ip_ranges.join(", "));
      println!("version: {}", allowlist.ip_ranges_version);
      ```
    </CodeGroup>

    请求要么保存其全部更改，要么一项都不保存。响应包含按文本排序的新列表及其新版本：

    ```json
    {
      "type": "ip_allowlist",
      "ip_ranges": ["198.51.100.0/24", "2001:db8::/48", "203.0.113.0/24"],
      "ip_ranges_version": "689c039da40902589d41bbc4bfddb1afce63a936dfdc53d9a5243dd68cab4c91",
      "enforcement": {
        "type": "enabled",
        "admin_access": { "type": "any_address" }
      }
    }
    ```

    如果版本不再与存储的列表匹配，并且请求会更改该列表，则请求返回 409 且不保存任何内容。请再次读取列表，将您的更改应用到该列表，然后发送结果。
  </Step>

  <Step title="等待更改生效">
    更改（包括删除）最多可能需要 15 分钟才能作用于您的流量。在 Claude Enterprise 中，某些连接需要更长时间：请参阅[开启允许列表](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist#turn-on-the-allowlist)。请留意您的应用程序是否出现 403 响应，并添加您遗漏的任何地址。
  </Step>
</Steps>

## 保留恢复访问的途径

在允许列表开启期间，`enforcement.admin_access.type` 显示管理允许列表的人员（例如管理员或所有者）可以从何处打开设置页面来修复错误的写入。如需更改此设置，请参阅[避免把自己锁在外面](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist#avoid-locking-yourself-out)。

| 值 | 他们可以从何处打开设置页面 |
| ----- | ----- |
| `any_address` | 从任何地址（前提是该页面对您的组织可用）。在依赖此设置之前，请从列表之外的地址进行测试。 |
| `listed_addresses_only` | 仅从列表中的地址 |

能够替换列表的凭据也可以从仍在列表中的地址修复列表。如果两种方式都不可行，请联系 [Anthropic 支持](https://support.claude.com)。

## 保护写入凭据

能够替换列表的凭据可以将列表扩大到允许所有 IPv4 地址。它还可以阻止允许列表所覆盖的除其自身之外的所有系统，包括 Claude Console 组织中的生产 API 流量。具有 `write:ip_allowlist` 的 Enterprise Admin API 密钥[在其创建者更换角色或离开后仍然有效](https://platform.claude.com/docs/zh-CN/manage-claude/user-management#what-happens-to-an-admin-api-key-when-the-person-who-created-it-leaves)。为降低这些风险，请遵循以下做法：

* **限制持有者：**&#x5C06;密钥存储在密钥管理器中，并在不再使用时将其删除。在 Claude Console 组织中，如果自动化作业所在平台具有身份提供商，则可以使用短期令牌代替存储的密钥：请参阅[使用 Admin API 管理 WIF](https://platform.claude.com/docs/zh-CN/manage-claude/wif-admin-api#workload-ci-and-automation)。在 Claude Enterprise 中，为仅读取列表的工具授予 `read:ip_allowlist`。每个 Console Admin API 密钥都可以替换列表，包括您在使用此 API 之前创建的密钥。
* **在开启允许列表之前审查列表：**&#x5728;允许列表关闭期间，被盗的凭据可以从任何地址更改列表，而当有人开启允许列表时，该列表就会生效。
* **监控更改：**&#x5982;果您[设置了 Compliance API](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-api-access)，其 [Activity Feed](https://platform.claude.com/docs/zh-CN/manage-claude/compliance-activity-feed) 会记录请求添加或删除的每个范围。没有它，Claude Console 组织就没有谁更改了列表的记录。写入也可能阻止读取该动态的系统，因此请在该系统收到 403 时发出警报。

## 规则和特殊情况

### 限制

以下限制适用于列表和您的请求：

| 限制 | 值 |
| ----- | ----- |
| 列表中的范围 | 1,000 |
| 单个请求中添加的范围加上删除的范围 | 450 |
| 您可以添加的最宽范围 | IPv4 为 `/8`，IPv6 为 `/32` |
| 读取 | 每个组织每分钟 300 个请求 |
| 写入 | 每个组织每分钟 60 个请求 |

这些 rate limit（速率限制）独立于其他 Admin API 端点的速率限制。未做任何更改的写入也会计入。已经超出这些限制的范围或列表可以保留。

### 如果您将流量迁移到新范围

在迁移完成之前，请将两个范围都保留在列表中：

1. 添加新范围，并保留旧范围。
2. 等待约 15 分钟，并确认您要迁移的应用和流量可以从新范围正常工作。这些端点会在几秒钟内跟进更改，因此对它们的成功调用并不能作为证明。
3. 迁移流量。
4. 使用来自仍保留在列表中的地址的请求删除旧范围。

### 如果您需要超过 450 项更改

您添加或删除的每个范围都算作一项更改。过程中保存的每个列表都会生效，因此请在每个列表中都保留您自己的地址。

1. 读取列表，并选择最多 450 项朝向目标的更改。先添加范围，再删除被它们替换的范围。
2. 发送包含这些更改的列表。
3. 根据响应重复操作，直到列表与您的目标一致。

已满的列表没有空间同时容纳新旧范围。请先删除未被使用的范围，或将多个范围合并为一个更宽的范围。

### 如果您将列表与自己的副本进行比较

API 会对每个范围进行规范化：

| 您发送的 | 列表保存的 |
| ----- | ----- |
| `203.0.113.5/24` | `203.0.113.0/24` |
| `203.0.113.5` | `203.0.113.5/32` |
| `2001:DB8:0:0::/48` | `2001:db8::/48` |

`ip_ranges_version` 仅取决于范围，因此无论允许列表是开启还是关闭，相同的列表都具有相同的版本。

### 如果请求失败

被拒绝的请求不会保存任何内容。在超时、503 或自动重试之后，较早的尝试可能已被保存。请等待几秒钟并读取列表，然后再重试。如果没有其他内容更改列表，重复已保存的写入不会更改任何内容。

错误遵循 [Claude API 错误](https://platform.claude.com/docs/zh-CN/api/errors)中的格式。代码位于 `error.details.error_code` 中，此处提到的其他字段与其并列位于 `error.details` 中。

| 状态和代码 | 原因和解决方法 |
| ----- | ----- |
| 400 | 请求体、范围、查询参数或 `anthropic-version` 标头无效。请修复消息中指出的字段。 |
| 400 `ip_allowlist_would_lock_out` | 允许列表已开启，而新列表遗漏了您的地址。请添加一个覆盖 `current_ip` 中返回的地址的范围。 |
| 400 `ip_allowlist_cannot_remove_last_range` | 允许列表已开启，而新列表为空。请保留一个范围，或先在设置中关闭允许列表。 |
| 400 `ip_allowlist_duplicate_range` | 两个条目是同一网络。请为 `ip_range` 中返回的网络只保留一个条目。 |
| 400 `ip_allowlist_range_too_broad` | 您添加的范围比[允许的最宽范围](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#limits)更宽。请将 `ip_range` 中返回的范围拆分为更窄的范围。 |
| 400 `ip_allowlist_too_many_ranges` | 列表将超出[列表大小限制](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#limits)。请删除或合并范围。 |
| 400 `ip_allowlist_too_many_changes` | 请求进行的更改过多。请[使用多个请求](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#if-you-need-more-than-450-changes)。 |
| 400 `organization_type_not_supported` | 这些端点不支持该组织的类型，例如不再使用 Claude Enterprise 的组织。请使用来自 Claude Console 或 Claude Enterprise 组织的凭据。 |
| 401 | 凭据缺失或无效、限定于工作区，或者是为父组织创建的而非在其某个组织中创建的。请使用[开始之前](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#before-you-begin)中适用于此组织的凭据。 |
| 403 | Enterprise Admin API 密钥缺少该范围，或关联账户的角色无法管理允许列表。请使用具有相应访问权限的凭据。 |
| 403 `sandbox_egress_restricted` | 请求来自网络访问受限的 Claude 沙盒。请从沙盒外部发送请求。 |
| 403 或 404 | 该组织由云平台管理。这些端点在那里不可用：请参阅[限制](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist#limitations)。 |
| 403 `ip_not_in_allowed_range` | 允许列表已开启，而您的地址不在其中。请从列表中的地址发送请求。如果您刚刚添加了其范围，请稍后重试。 |
| 403 `ip_allowlist_changes_disabled` | Anthropic 设置了此组织的列表，因此您可以读取但不能替换它。请联系 [Anthropic 支持](https://support.claude.com)。 |
| 404 | beta 标头缺失、OAuth 令牌缺少 `org:admin` 范围、凭据与您的组织类型不匹配、账户是个人 Claude Console 账户，或者这些端点对您的组织不可用。请使用[开始之前](https://platform.claude.com/docs/zh-CN/manage-claude/ip-allowlist-api#before-you-begin)中的凭据发送该标头。如果仍然失败，请联系 Anthropic 支持。 |
| 409 `ip_allowlist_version_mismatch` | 版本与存储的列表不匹配。请读取列表，应用您的更改，然后重新发送。 |
| 409 `ip_allowlist_busy` | 该组织的另一项更改正在进行中。请等待几秒钟，然后重新发送请求。 |
| 429 | 您超出了速率限制。请等待 `retry-after` 标头中指定的时间。 |
| 503 | 无法读取或保存列表，或者无法确认保存。请读取列表，然后重试。 |
