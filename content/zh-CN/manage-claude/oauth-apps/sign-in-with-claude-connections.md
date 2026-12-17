---
title: 登录连接
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-connections
description: 查找用户与您应用的关联、取消用户关联，以及处理已结束的关联。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

“Sign-in connection”（登录连接）是您的应用与用户 Claude 账户之间持久关联的记录。在用户[使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude)后，它使您的应用无需再次登录即可获取新的 ID 令牌。您或用户可以通过取消应用关联来结束它。

## 登录连接何时会影响您

在以下情况下，登录连接很重要：

* 您为用户存储 “refresh token”（刷新令牌）
* 您需要帮助询问您的应用是否已关联到其账户的用户
* 您需要结束应用对某个用户的访问权限，例如在令牌泄露之后
* 之前正常工作的刷新出现了错误

如果您只在登录时需要用户的详细信息，请参阅[如何让用户登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow)。如果某个组织为计费关联了您的应用，请参阅[管理已关联的客户](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/linked-billing/manage-customers)。

## 登录连接的工作原理

假设用户登录并批准了 [offline access](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#refresh-token)（离线访问），这使您的应用能够保持其访问权限。Anthropic 会创建一个连接，该次登录以及之后每次刷新所获得的令牌都属于该连接。未获得离线访问权限的登录不会创建连接。

本页面介绍仅请求[登录范围](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes)的登录。该连接属于用户，而不属于组织，并且每个用户与您的应用之间最多只有一个登录连接。之后的登录按如下方式处理：

* **具有离线访问权限：** 连接保留其 ID 并采用新的作用域。该次登录会[结束先前的令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#refresh-rules)，因此请仅存储用户最新的刷新令牌。
* **不具有离线访问权限：** 连接及其令牌不会改变。

## 查看登录连接

拥有 Admin 角色时，从 Claude Console 中的 [OAuth apps](https://platform.claude.com/customers/oauth-apps) 页面打开您的应用。有两个选项卡会显示连接：

* **Overview：** **Linked customers** 部分列出所有类型的活跃连接。登录连接的类型为 `individual`，其所在行不会显示用户名称。
* **User events：** 过去 28 天内的每次登录如果有 **Connection ID**，都会显示出来。使用 `openid` 作用域时，**Identity** 会显示用户 [ID 令牌声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims)中的 `sub`。

## 取消用户关联

<Warning>
  取消关联无法撤销。要重新关联，用户必须登录并批准离线访问，这会创建一个新连接。
</Warning>

无论由谁取消关联，用户的令牌都会发生以下变化：

| 令牌 | 连接结束后 |
| ----- | ----- |
| 刷新令牌 | 立即失效 |
| 访问令牌 | 在几分钟内失效 |
| ID 令牌 | 在过期前保持有效，过期时间为签发后 10 分钟 |

取消关联不会封禁用户，也不会更改其 `sub`。要阻止用户再次登录，请在您的应用中封禁该 `sub`。

### 从您的应用中

将用户最新的刷新令牌作为 `token` 发送到撤销端点。请包含您的客户端 ID 和客户端身份验证。要提供客户端断言或使用其他类型的客户端，请参阅"如何让用户登录"中的[开始之前](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#code-snippet-initialization)。

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://auth.claude.com/v1/oauth/revoke \
    -H "content-type: application/json" \
    -d @- <<'JSON'
  {
    "token": "YOUR_USERS_REFRESH_TOKEN",
    "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
    "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    "client_assertion": "YOUR_CLIENT_ASSERTION_JWT"
  }
  JSON
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI 没有针对 `auth.claude.com` 的命令。请使用 cURL 或您应用程序的语言发送请求。
  </CodeGroupItem>

  ```python Python
  # 需要 httpx
  import os
  from pathlib import Path

  import httpx

  assertion_file = Path(os.environ["CLIENT_ASSERTION_FILE"])

  response = httpx.post(
      "https://auth.claude.com/v1/oauth/revoke",
      json={
          "token": os.environ["USER_REFRESH_TOKEN"],
          "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
          "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
          "client_assertion": assertion_file.read_text().strip(),
      },
      timeout=10,
  )
  if not response.is_success:
      # 仅报告错误代码，以免响应正文进入日志
      try:
          error = response.json().get("error")
      except ValueError:
          error = None
      code = error if isinstance(error, str) else ""
      raise RuntimeError(f"Revoke failed: {response.status_code} {code}")

  print(response.json()["revoked_connection_ids"])
  ```

  ```typescript TypeScript
  import { readFile } from "node:fs/promises";

  const jwt = await readFile(process.env.CLIENT_ASSERTION_FILE!, "utf8");

  const response = await fetch("https://auth.claude.com/v1/oauth/revoke", {
    method: "POST",
    redirect: "error",
    signal: AbortSignal.timeout(10_000),
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      token: process.env.USER_REFRESH_TOKEN,
      client_id: "clid_01ABcDeFgHiJkLmNoPqRsTuV",
      client_assertion_type: "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
      client_assertion: jwt.trim()
    })
  });
  if (!response.ok) {
    // 仅报告错误代码，以免响应正文进入日志
    const { error }: { error?: unknown } = await response
      .text()
      .then((body) => JSON.parse(body))
      .catch(() => ({}));
    const code = typeof error === "string" ? error : "";
    throw new Error(`Revoke failed: ${response.status} ${code}`);
  }

  const result: { revoked_connection_ids: string[] } = JSON.parse(await response.text());
  console.log(result.revoked_connection_ids);
  ```

  ```csharp C#
  using System.Net.Http.Json;
  using System.Text.Json;

  var assertionFile = Environment.GetEnvironmentVariable("CLIENT_ASSERTION_FILE")!;
  var jwt = await File.ReadAllTextAsync(assertionFile);

  // 切勿将 client assertion 转发到其他地址
  using var http = new HttpClient(new HttpClientHandler { AllowAutoRedirect = false })
  {
      Timeout = TimeSpan.FromSeconds(10),
  };
  using var response = await http.PostAsJsonAsync(
      "https://auth.claude.com/v1/oauth/revoke",
      new Dictionary<string, string>
      {
          ["token"] = Environment.GetEnvironmentVariable("USER_REFRESH_TOKEN")!,
          ["client_id"] = "clid_01ABcDeFgHiJkLmNoPqRsTuV",
          ["client_assertion_type"] = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
          ["client_assertion"] = jwt.Trim(),
      }
  );
  if (!response.IsSuccessStatusCode)
  {
      // 仅报告错误代码，避免响应正文进入日志
      string? code = null;
      try
      {
          code = (await response.Content.ReadFromJsonAsync<Refusal>())?.Error;
      }
      catch (JsonException) { }
      throw new HttpRequestException($"Revoke failed: {(int)response.StatusCode} {code}");
  }

  var result = await response.Content.ReadFromJsonAsync<JsonElement>();
  Console.WriteLine(result.GetProperty("revoked_connection_ids"));

  record Refusal(string? Error);
  ```

  ```go Go
  import (
  	"bytes"
  	"encoding/json"
  	"fmt"
  	"log"
  	"net/http"
  	"os"
  	"strings"
  	"time"
  )

  func main() {
  	jwt, err := os.ReadFile(os.Getenv("CLIENT_ASSERTION_FILE"))
  	if err != nil {
  		log.Fatal(err)
  	}

  	body, err := json.Marshal(map[string]string{
  		"token":                 os.Getenv("USER_REFRESH_TOKEN"),
  		"client_id":             "clid_01ABcDeFgHiJkLmNoPqRsTuV",
  		"client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
  		"client_assertion":      strings.TrimSpace(string(jwt)),
  	})
  	if err != nil {
  		log.Fatal(err)
  	}

  	httpClient := &http.Client{
  		Timeout: 10 * time.Second,
  		// 切勿将 client assertion 转发到其他地址
  		CheckRedirect: func(*http.Request, []*http.Request) error {
  			return http.ErrUseLastResponse
  		},
  	}
  	endpoint := "https://auth.claude.com/v1/oauth/revoke"
  	response, err := httpClient.Post(endpoint, "application/json", bytes.NewReader(body))
  	if err != nil {
  		log.Fatal(err)
  	}
  	defer response.Body.Close()
  	if response.StatusCode/100 != 2 {
  		// 仅报告错误代码，避免响应体进入日志
  		var refusal struct{ Error string }
  		_ = json.NewDecoder(response.Body).Decode(&refusal)
  		log.Fatalf("revoke failed: %d %s", response.StatusCode, refusal.Error)
  	}

  	var result struct {
  		RevokedConnectionIDs []string `json:"revoked_connection_ids"`
  	}
  	if err := json.NewDecoder(response.Body).Decode(&result); err != nil {
  		log.Fatal(err)
  	}
  	fmt.Println(result.RevokedConnectionIDs)
  }
  ```

  ```java Java
  import module java.base;
  import module java.net.http;
  import com.fasterxml.jackson.databind.ObjectMapper; // Needs Jackson

  void main() throws Exception {
      var jwt = Files.readString(Path.of(System.getenv("CLIENT_ASSERTION_FILE")));

      var mapper = new ObjectMapper();
      var body = mapper.createObjectNode()
          .put("token", System.getenv("USER_REFRESH_TOKEN"))
          .put("client_id", "clid_01ABcDeFgHiJkLmNoPqRsTuV")
          .put("client_assertion_type", "urn:ietf:params:oauth:client-assertion-type:jwt-bearer")
          .put("client_assertion", jwt.strip());

      var request = HttpRequest.newBuilder(URI.create("https://auth.claude.com/v1/oauth/revoke"))
          .header("content-type", "application/json")
          .timeout(Duration.ofSeconds(10))
          .POST(HttpRequest.BodyPublishers.ofString(body.toString()))
          .build();
      var response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
      if (response.statusCode() / 100 != 2) {
          // 仅报告错误代码，以避免响应正文写入日志
          String code;
          try {
              code = mapper.readTree(response.body()).path("error").asText();
          } catch (IOException notJson) {
              code = "";
          }
          throw new IOException("Revoke failed: " + response.statusCode() + " " + code);
      }

      IO.println(mapper.readTree(response.body()).get("revoked_connection_ids"));
  }
  ```

  ```php PHP
  $jwt = file_get_contents((string) getenv('CLIENT_ASSERTION_FILE'))
      ?: throw new \RuntimeException("Can't read the client assertion file");

  $body = json_encode([
      'token' => getenv('USER_REFRESH_TOKEN'),
      'client_id' => 'clid_01ABcDeFgHiJkLmNoPqRsTuV',
      'client_assertion_type' => 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer',
      'client_assertion' => trim($jwt),
  ], JSON_THROW_ON_ERROR);

  $context = stream_context_create(['http' => [
      'method' => 'POST',
      'header' => 'content-type: application/json',
      'content' => $body,
      'timeout' => 10,
      'follow_location' => 0, // never send the client assertion on to another address
      'ignore_errors' => true, // keep the body of an error response
  ]]);
  $response = file_get_contents('https://auth.claude.com/v1/oauth/revoke', context: $context);
  $status = http_get_last_response_headers()[0] ?? '';
  if ($response === false || !preg_match('{^HTTP/\S+ 2}', $status)) {
      // 仅报告错误代码，以免响应正文被写入日志
      $refusal = json_decode((string) $response, associative: true);
      $error = is_array($refusal) ? ($refusal['error'] ?? null) : null;
      $code = is_string($error) ? $error : '';
      throw new \RuntimeException("Revoke failed: {$status} {$code}");
  }

  /** @var array{revoked_connection_ids: list<string>} $result */
  $result = json_decode($response, associative: true, flags: JSON_THROW_ON_ERROR);
  echo json_encode($result['revoked_connection_ids']), PHP_EOL;
  ```

  ```ruby Ruby
  require "json"
  require "net/http"

  jwt = File.read(ENV.fetch("CLIENT_ASSERTION_FILE"))

  body = {
    token: ENV.fetch("USER_REFRESH_TOKEN"),
    client_id: "clid_01ABcDeFgHiJkLmNoPqRsTuV",
    client_assertion_type: "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    client_assertion: jwt.strip
  }
  response = Net::HTTP.start("auth.claude.com", 443, use_ssl: true, read_timeout: 10) do |http|
    http.post("/v1/oauth/revoke", body.to_json, "content-type" => "application/json")
  end
  unless response.is_a?(Net::HTTPSuccess)
    # 仅报告错误代码，以免响应正文被写入日志
    error = begin
      JSON.parse(response.body)["error"]
    rescue JSON::ParserError
      nil
    end
    raise "Revoke failed: #{response.code} #{error if error.is_a?(String)}"
  end

  puts(JSON.parse(response.body).fetch("revoked_connection_ids").to_json)
  ```

  ```rust Rust
  // cargo add reqwest --features json
  use std::{env, time::Duration};

  use anyhow::bail;
  use serde_json::{Value, json};
  use tokio::fs;

  let assertion = fs::read_to_string(env::var("CLIENT_ASSERTION_FILE")?).await?;

  let request = json!({
      "token": env::var("USER_REFRESH_TOKEN")?,
      "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
      "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
      "client_assertion": assertion.trim(),
  });
  let http = reqwest::Client::builder()
      .redirect(reqwest::redirect::Policy::none())
      .build()?;
  let response = http
      .post("https://auth.claude.com/v1/oauth/revoke")
      .json(&request)
      .timeout(Duration::from_secs(10))
      .send()
      .await?;
  let status = response.status();
  if !status.is_success() {
      // 仅报告错误代码，以免响应体写入日志
      let refusal: Value = response.json().await.unwrap_or_default();
      let code = refusal["error"].as_str().unwrap_or_default();
      bail!("Revoke failed: {status} {code}");
  }

  let body: Value = response.json().await?;
  println!("{}", body["revoked_connection_ids"]);
  ```
</CodeGroup>

响应会列出已结束的连接：

```json
{
  "revoked_connection_ids": ["ocon_01HV9Z"]
}
```

空列表表示该请求未取消任何关联。连接可能已经结束，或者令牌可能不符合[登录撤销规则](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#revocation)。如果关联可能仍处于活跃状态，请[在 Console 中取消关联](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-connections#unlink-in-the-console)，或让用户[在 claude.ai 上取消关联](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-connections#unlink-on-claude-ai)。

### 在 Console 中

要按连接 ID 取消用户关联，请按以下步骤操作：

1. 在 **User events** 选项卡上，找到用户的 `sub` 并复制其最近的 **Connection ID**。
2. 在 **Overview** 选项卡上，找到包含该 ID 的行。
3. 从该行的菜单中选择 **Unlink** 并确认。

如果找不到该 ID，请让用户在 claude.ai 上取消关联。

### 在 claude.ai 上

用户可以在 **Settings > Account** 中的 **External apps you signed in to with Claude** 下取消与您应用的关联。

## 处理已结束的登录连接

当刷新返回 `invalid_grant` 时，请将用户视为已登出，并引导其使用离线访问重新登录。如果您的应用在每台设备上分别保存令牌，请让用户自行发起该登录，因为它会结束用户在其他设备上的令牌。连接结束时，Anthropic 不会通知您的应用。

用户可能已取消与您应用的关联，或在 claude.ai 上点击了 **Log out of all devices**。已过期或已被替换的刷新令牌也会返回相同的错误。有关其他刷新错误，请参阅[登录错误](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors)。

## 参考

<CardGroup cols={2}>
  <Card title="登录范围、令牌和声明" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims">
    刷新规则、撤销和登录错误
  </Card>

  <Card title="OAuth 端点和参数" icon="book" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/endpoints-and-parameters">
    令牌有效期、客户端身份验证和撤销错误
  </Card>
</CardGroup>
