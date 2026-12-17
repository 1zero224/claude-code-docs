---
title: 如何让用户登录
url: https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow
description: 添加让用户使用 Claude 登录您的应用程序的代码。
---

<Warning>
  使用 Claude 登录 是一项 Beta Service：即根据您与 Anthropic 签订的协议（例如[商业服务条款](https://www.anthropic.com/legal/commercial-terms)，以及[特定服务条款](https://www.anthropic.com/legal/service-specific-terms)）提供的预发布软件。端点、参数和行为在Beta 测试期间可能会发生变化。它可能不适合用于生产环境。
</Warning>

要[让用户使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude)，每当用户点击您的按钮时，您的后端都要执行以下五个步骤。

<Frame>
  ![步骤 1 到 5 的时序图：使用 PKCE 登录，从点击到关联账户](https://platform.claude.com/docs/zh-CN/images/oauth-apps-sign-in-flow.svg)

  * 参与者
    * 浏览器
    * 您的后端
    * auth.claude.com
  * 步骤（按顺序）
    * 点击登录按钮
      * 从浏览器到您的后端
    * 步骤 1
      * 重定向并附带代码质询
      * 从您的后端回复浏览器
    * 登录 Claude 并批准应用
      * 从浏览器到 auth.claude.com
    * 重定向并附带代码、state 和 iss
      * 从 auth.claude.com 回复浏览器
    * 传递回调
      * 从浏览器到您的后端
    * 步骤 2
      * 您的后端上的注释
      * 检查 state 和 iss
    * 步骤 3
      * 发送代码和代码验证器
      * 从您的后端到 auth.claude.com
    * 返回 ID 令牌
      * 从 auth.claude.com 回复您的后端
    * 步骤 4 和 5
      * 您的后端上的注释
      * 验证 ID 令牌，然后创建或关联账户
</Frame>

## 开始之前

首先，[设置您的登录应用](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup)以获取应用的客户端 ID。

这些示例使用 “client assertion”（客户端断言）进行身份验证：这是由您的身份提供商签发的短期 “JSON Web Token”（JSON Web 令牌），即 JWT。其 `aud` 声明必须是您应用 **Client authentication** 选项卡上的 **Expected audience**。

关于 JWT 在您的平台上从何而来，请参阅[身份提供商](https://platform.claude.com/docs/zh-CN/manage-claude/workload-identity-federation#identity-providers)。将 `CLIENT_ASSERTION_FILE` 环境变量设置为保存该 JWT 的文件路径。

公共客户端没有客户端断言（请参阅[选择客户端类型](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#choose-a-client-type)）。它会省略读取该文件的函数以及 `client_assertion_type` 和 `client_assertion` 字段。使用[客户端密钥](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#use-a-client-secret)的应用则发送 `client_secret` 来代替这些字段。

没有任何 SDK 涵盖 `auth.claude.com`，因此这些示例通过 HTTP 调用它。每种语言的示例都以下面这段代码开头。它包含您应用的客户端 ID 和重定向 URI、一个返回客户端断言的函数，以及所有辅助函数：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    在每个请求中，将客户端 ID 和重定向 URI 替换为您应用的值。将 `YOUR_CLIENT_ASSERTION_JWT` 替换为 JWT。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    `ant` CLI 没有用于 `auth.claude.com` 的命令。请使用 cURL 或您应用程序所用的语言发送请求。
  </CodeGroupItem>

  ```python Python
  # 需要 httpx 和 authlib
  import os
  import secrets
  from pathlib import Path
  from urllib.parse import urlencode

  import httpx
  from authlib.oauth2.rfc7636 import create_s256_code_challenge

  AUTH = "https://auth.claude.com"
  # 注册 OAuth 应用后，从 platform.claude.com 复制。
  CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV"
  REDIRECT_URI = "https://app.example.com/claude/callback"
  JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"


  # auth.claude.com 的客户端断言：来自您身份提供商的 JWT，
  # 因文件会轮换，每次调用都重新读取。其 aud 必须是
  # 应用 Client authentication 选项卡上的预期受众。
  def client_assertion() -> str:
      return Path(os.environ["CLIENT_ASSERTION_FILE"]).read_text().strip()
  ```

  ```typescript TypeScript
  import { createHash, randomBytes, timingSafeEqual } from "node:crypto";
  import { readFile } from "node:fs/promises";

  const AUTH = "https://auth.claude.com";
  // 注册 OAuth 应用后，从 platform.claude.com 复制。
  const CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV";
  const REDIRECT_URI = "https://app.example.com/claude/callback";
  const JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer";

  // auth.claude.com 的客户端断言：来自您身份提供商的 JWT，
  // 因文件会轮换，每次调用时都需重新读取。其 aud 必须是
  // 应用的 Client authentication 选项卡上的预期受众。
  async function clientAssertion() {
    const jwt = await readFile(process.env.CLIENT_ASSERTION_FILE!, "utf8");
    return jwt.trim();
  }

  async function postJson(path: string, body: Record<string, string>) {
    const response = await fetch(`${AUTH}${path}`, {
      method: "POST",
      redirect: "error",
      signal: AbortSignal.timeout(10_000),
      headers: { "content-type": "application/json" },
      body: JSON.stringify(body)
    });
    if (!response.ok) {
      throw new Error(`Request failed: ${response.status} ${await response.text()}`);
    }
    return (await response.json()) as Record<string, unknown>;
  }
  ```

  ```csharp C#
  using System.Buffers.Text;
  using System.Net.Http.Json;
  using System.Security.Cryptography;
  using System.Text;
  using System.Text.Json;

  const string Auth = "https://auth.claude.com";
  // 注册 OAuth 应用后，从 platform.claude.com 复制。
  const string ClientId = "clid_01ABcDeFgHiJkLmNoPqRsTuV";
  const string RedirectUri = "https://app.example.com/claude/callback";
  const string JwtBearer = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer";
  // 切勿将 client assertion（客户端断言）转发到其他地址
  using var http = new HttpClient(new HttpClientHandler { AllowAutoRedirect = false })
  {
      Timeout = TimeSpan.FromSeconds(10),
  };

  // auth.claude.com 的客户端断言：来自您身份提供商的 JWT，
  // 由于该文件会轮换，每次调用时都需重新读取。其 aud 必须为
  // 应用的 Client authentication 选项卡中预期的受众。
  async Task<string> ClientAssertion()
  {
      var file = Environment.GetEnvironmentVariable("CLIENT_ASSERTION_FILE")!;
      return (await File.ReadAllTextAsync(file)).Trim();
  }

  string RandomValue(int size) => Base64Url.EncodeToString(RandomNumberGenerator.GetBytes(size));

  string CodeChallenge(string codeVerifier) =>
      Base64Url.EncodeToString(SHA256.HashData(Encoding.ASCII.GetBytes(codeVerifier)));

  string AuthorizeEndpoint(Dictionary<string, string> query)
  {
      var pairs = query.Select(pair => $"{pair.Key}={Uri.EscapeDataString(pair.Value)}");
      return $"{Auth}/oauth/authorize?{string.Join("&", pairs)}";
  }

  async Task<JsonElement> PostJson(string path, Dictionary<string, string> body)
  {
      using var response = await http.PostAsJsonAsync($"{Auth}{path}", body);
      if (!response.IsSuccessStatusCode)
      {
          var details = await response.Content.ReadAsStringAsync();
          throw new HttpRequestException($"Request failed: {(int)response.StatusCode} {details}");
      }
      return await response.Content.ReadFromJsonAsync<JsonElement>();
  }
  ```

  ```go Go
  import (
  	"bytes"
  	"crypto/rand"
  	"crypto/sha256"
  	"crypto/subtle"
  	"encoding/base64"
  	"encoding/json"
  	"errors"
  	"fmt"
  	"io"
  	"net/http"
  	"net/url"
  	"os"
  	"strings"
  	"time"
  )

  const (
  	auth = "https://auth.claude.com"
  	// 注册 OAuth 应用后，从 platform.claude.com 复制。
  	clientID    = "clid_01ABcDeFgHiJkLmNoPqRsTuV"
  	redirectURI = "https://app.example.com/claude/callback"
  	jwtBearer   = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"
  )

  var httpClient = &http.Client{
  	Timeout: 10 * time.Second,
  	// 每个请求使用新连接，避免断开的连接导致后续登录失败
  	Transport: &http.Transport{Proxy: http.ProxyFromEnvironment, DisableKeepAlives: true},
  	// 切勿将 client assertion 转发到其他地址
  	CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
  }

  // 单次登录的各项值
  type signIn struct{ State, Nonce, CodeVerifier, AuthorizeURL, RequestURI string }

  // auth.claude.com 的 client assertion：来自您身份提供商的 JWT，
  // 因文件会轮换，每次调用时都需重新读取。其 aud 必须是
  // 应用 Client authentication 选项卡上的预期受众。
  func clientAssertion() (string, error) {
  	jwt, err := os.ReadFile(os.Getenv("CLIENT_ASSERTION_FILE"))
  	return strings.TrimSpace(string(jwt)), err
  }

  func codeChallenge(codeVerifier string) string {
  	digest := sha256.Sum256([]byte(codeVerifier))
  	return base64.RawURLEncoding.EncodeToString(digest[:])
  }

  func postJSON(path string, body map[string]string, result any) error {
  	payload, err := json.Marshal(body)
  	if err != nil {
  		return err
  	}
  	response, err := httpClient.Post(auth+path, "application/json", bytes.NewReader(payload))
  	if err != nil {
  		return err
  	}
  	defer response.Body.Close()
  	if response.StatusCode/100 != 2 {
  		details, _ := io.ReadAll(response.Body)
  		return fmt.Errorf("request failed: %d %s", response.StatusCode, details)
  	}
  	return json.NewDecoder(response.Body).Decode(result)
  }
  ```

  ```java Java
  import module java.base;
  import module java.net.http;
  import com.fasterxml.jackson.databind.JsonNode;
  import com.fasterxml.jackson.databind.ObjectMapper; // Jackson comes with the Anthropic SDK

  static final String AUTH = "https://auth.claude.com";
  // 注册 OAuth 应用后，从 platform.claude.com 复制。
  static final String CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV";
  static final String REDIRECT_URI = "https://app.example.com/claude/callback";
  static final String JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer";
  static final Base64.Encoder BASE64_URL = Base64.getUrlEncoder().withoutPadding();
  final ObjectMapper mapper = new ObjectMapper();

  // auth.claude.com 的客户端断言：来自您的身份提供商的 JWT，
  // 由于文件会轮换，每次调用时都重新读取。其 aud 必须是
  // 应用 Client authentication 选项卡上的预期受众。
  String clientAssertion() throws IOException {
      return Files.readString(Path.of(System.getenv("CLIENT_ASSERTION_FILE"))).strip();
  }

  String randomValue(int size) {
      var bytes = new byte[size];
      new SecureRandom().nextBytes(bytes);
      return BASE64_URL.encodeToString(bytes);
  }

  String codeChallenge(String codeVerifier) throws NoSuchAlgorithmException {
      var digest = MessageDigest.getInstance("SHA-256")
          .digest(codeVerifier.getBytes(StandardCharsets.US_ASCII));
      return BASE64_URL.encodeToString(digest);
  }

  String authorizeEndpoint(Map<String, String> query) {
      return query.entrySet().stream()
          .map(pair -> pair.getKey() + "="
              + URLEncoder.encode(pair.getValue(), StandardCharsets.UTF_8))
          .collect(Collectors.joining("&", AUTH + "/oauth/authorize?", ""));
  }

  JsonNode postJson(String path, Map<String, String> body) throws Exception {
      var request = HttpRequest.newBuilder(URI.create(AUTH + path))
          .header("content-type", "application/json")
          .POST(HttpRequest.BodyPublishers.ofString(mapper.writeValueAsString(body)))
          .build();
      // 每个请求使用新连接，避免断开的连接导致后续登录失败
      var http = HttpClient.newHttpClient();
      try {
          var response = http.sendAsync(request, HttpResponse.BodyHandlers.ofString())
              .get(10, TimeUnit.SECONDS); // the limit covers the response body too
          if (response.statusCode() / 100 != 2) {
              throw new IOException("Request failed: " + response.statusCode() + " " + response.body());
          }
          return mapper.readTree(response.body());
      } finally {
          http.shutdownNow();
      }
  }
  ```

  ```php PHP
  const AUTH = 'https://auth.claude.com';
  // 注册 OAuth 应用后，从 platform.claude.com 复制。
  const CLIENT_ID = 'clid_01ABcDeFgHiJkLmNoPqRsTuV';
  const REDIRECT_URI = 'https://app.example.com/claude/callback';
  const JWT_BEARER = 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer';

  // 用于 auth.claude.com 的客户端断言：来自您身份提供商的 JWT，
  // 因文件会轮换，每次调用时都需重新读取。其 aud 必须是
  // 应用的 Client authentication 选项卡上的预期受众。
  function clientAssertion(): string
  {
      $jwt = file_get_contents((string) getenv('CLIENT_ASSERTION_FILE'))
          ?: throw new \RuntimeException('Cannot read the client assertion file');

      return trim($jwt);
  }

  function base64Url(string $bytes): string
  {
      return rtrim(strtr(base64_encode($bytes), '+/', '-_'), '=');
  }

  /** @param array<string, string> $body */
  function postJson(string $path, array $body): mixed
  {
      $context = stream_context_create(['http' => [
          'method' => 'POST',
          'header' => 'content-type: application/json',
          'content' => json_encode($body, JSON_THROW_ON_ERROR),
          'timeout' => 10,
          'follow_location' => 0, // never send the client assertion on to another address
          'ignore_errors' => true, // keep the body of an error response
      ]]);
      $response = file_get_contents(AUTH . $path, context: $context);
      $status = http_get_last_response_headers()[0] ?? '';
      if ($response === false || !preg_match('{^HTTP/\S+ 2}', $status)) {
          throw new \RuntimeException("Request failed: {$status} {$response}");
      }

      return json_decode($response, associative: true, flags: JSON_THROW_ON_ERROR);
  }
  ```

  ```ruby Ruby
  require "digest"
  require "json"
  require "net/http"
  require "openssl"
  require "securerandom"

  AUTH = "https://auth.claude.com"
  # 注册 OAuth 应用后，从 platform.claude.com 复制。
  CLIENT_ID = "clid_01ABcDeFgHiJkLmNoPqRsTuV"
  REDIRECT_URI = "https://app.example.com/claude/callback"
  JWT_BEARER = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"

  # 用于 auth.claude.com 的客户端断言：来自您身份提供商的 JWT，
  # 由于该文件会轮换，每次调用时都需重新读取。其 aud 必须是
  # 应用的 Client authentication 选项卡上的预期受众。
  def client_assertion
    File.read(ENV.fetch("CLIENT_ASSERTION_FILE")).strip
  end

  def code_challenge(code_verifier)
    Digest::SHA256.base64digest(code_verifier).tr("+/", "-_").delete("=")
  end

  def post_json(path, body)
    uri = URI("#{AUTH}#{path}")
    response = Net::HTTP.start(uri.host, uri.port, use_ssl: true, read_timeout: 10) do |http|
      http.post(uri.path, body.to_json, "content-type" => "application/json")
    end
    unless response.is_a?(Net::HTTPSuccess)
      raise "Request failed: #{response.code} #{response.body}"
    end

    JSON.parse(response.body)
  end
  ```
</CodeGroup>

## 步骤 1：将用户引导至 Claude 登录

<Warning>
  如果某个应用会等待登录结果，例如桌面应用、移动应用或 CLI 应用，请[在运行该应用的设备上完成登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#if-an-app-starts-the-sign-in)。否则，其他人可能会以您的用户身份登录。
</Warning>

当您的用户点击您的[Claude 登录按钮](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/buttons#sign-in-with-claude)时，将其浏览器重定向到授权端点 `https://auth.claude.com/oauth/authorize`。用户在那里登录 Claude 并批准您的应用。

首先，您的后端为本次登录创建三个新的随机值，并将它们与用户的浏览器会话一起存储：

* `state`，您将在步骤 2 中检查它。
* `nonce`，您将在步骤 4 中检查它。
* 一个 “Proof Key for Code Exchange”（代码交换证明密钥），即 PKCE 的 code verifier（代码验证器）。您现在发送其 `S256` 哈希值（即 code challenge，代码质询），并在步骤 3 中发送验证器本身。必须使用带 `S256` 的 PKCE。

将这些值与浏览器关联的 Cookie 必须随来自 `auth.claude.com` 的重定向一起到达，因此它需要 `SameSite=Lax`。它可以是一个单独的 Cookie，这样您的主会话 Cookie 就可以保持 `Strict`。

这些示例请求的 scope（作用域）为 `openid email`：即用户的身份和电子邮件地址。批准页面会列出 **Confirm your identity** 和 **Share your email address**。如果还要获取用户的姓名，请添加 `profile`。对于这些作用域，批准页面[不会要求选择组织](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#scopes)。

将您的客户端 ID、重定向 URI、作用域、`state`、`nonce` 和代码质询放入授权 URL 的查询字符串中，并附带 `response_type=code` 和 `code_challenge_method=S256`。代码验证器不放在其中：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    请使用您应用程序的代码构建此 URL。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    请使用您应用程序的代码构建此 URL。
  </CodeGroupItem>

  ```python Python
  def authorization_request() -> dict:
      state = secrets.token_urlsafe(32)
      nonce = secrets.token_urlsafe(32)
      code_verifier = secrets.token_urlsafe(64)
      code_challenge = create_s256_code_challenge(code_verifier)

      query = urlencode(
          {
              "response_type": "code",
              "client_id": CLIENT_ID,
              "redirect_uri": REDIRECT_URI,
              "scope": "openid email",
              "state": state,
              "nonce": nonce,
              "code_challenge": code_challenge,
              "code_challenge_method": "S256",
          }
      )

      return {
          "state": state,
          "nonce": nonce,
          "code_verifier": code_verifier,
          "authorize_url": f"{AUTH}/oauth/authorize?{query}",
      }


  request = authorization_request()  # on each click, store it in the user's session
  redirect_to = request["authorize_url"]  # answer the click with a 302 to this URL
  ```

  ```typescript TypeScript
  // 每次点击时调用此函数，并将结果存储在用户的会话中。
  function authorizationRequest() {
    const state = randomBytes(32).toString("base64url");
    const nonce = randomBytes(32).toString("base64url");
    const codeVerifier = randomBytes(64).toString("base64url");

    const query = new URLSearchParams({
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state,
      nonce,
      code_challenge: createHash("sha256").update(codeVerifier).digest("base64url"),
      code_challenge_method: "S256"
    });

    // 以 302 重定向到 authorizeUrl 来响应点击
    return { state, nonce, codeVerifier, authorizeUrl: `${AUTH}/oauth/authorize?${query}` };
  }
  ```

  ```csharp C#
  // 每次点击时调用此函数，并将结果存储在用户会话中。
  Dictionary<string, string> AuthorizationRequest()
  {
      var state = RandomValue(32);
      var nonce = RandomValue(32);
      var codeVerifier = RandomValue(64);

      var authorizeUrl = AuthorizeEndpoint(
          new()
          {
              ["response_type"] = "code",
              ["client_id"] = ClientId,
              ["redirect_uri"] = RedirectUri,
              ["scope"] = "openid email",
              ["state"] = state,
              ["nonce"] = nonce,
              ["code_challenge"] = CodeChallenge(codeVerifier),
              ["code_challenge_method"] = "S256",
          }
      );

      return new()
      {
          ["state"] = state,
          ["nonce"] = nonce,
          ["code_verifier"] = codeVerifier,
          ["authorize_url"] = authorizeUrl, // answer the click with a 302 to this URL
      };
  }
  ```

  ```go Go
  // 每次点击时调用此函数，并将结果存储在用户会话中。
  func authorizationRequest() signIn {
  	state := rand.Text()
  	nonce := rand.Text()
  	codeVerifier := rand.Text() + rand.Text() // PKCE needs at least 43 characters

  	query := url.Values{
  		"response_type":         {"code"},
  		"client_id":             {clientID},
  		"redirect_uri":          {redirectURI},
  		"scope":                 {"openid email"},
  		"state":                 {state},
  		"nonce":                 {nonce},
  		"code_challenge":        {codeChallenge(codeVerifier)},
  		"code_challenge_method": {"S256"},
  	}

  	return signIn{
  		State:        state,
  		Nonce:        nonce,
  		CodeVerifier: codeVerifier,
  		// 以重定向到此 URL 的 302 响应该点击
  		AuthorizeURL: auth + "/oauth/authorize?" + query.Encode(),
  	}
  }
  ```

  ```java Java
  // 每次点击时调用此函数，并将结果存储在用户会话中。
  Map<String, String> authorizationRequest() throws Exception {
      var state = randomValue(32);
      var nonce = randomValue(32);
      var codeVerifier = randomValue(64);

      var authorizeUrl = authorizeEndpoint(Map.of(
          "response_type", "code",
          "client_id", CLIENT_ID,
          "redirect_uri", REDIRECT_URI,
          "scope", "openid email",
          "state", state,
          "nonce", nonce,
          "code_challenge", codeChallenge(codeVerifier),
          "code_challenge_method", "S256"));

      return Map.of(
          "state", state,
          "nonce", nonce,
          "code_verifier", codeVerifier,
          "authorize_url", authorizeUrl); // answer the click with a 302 to this URL
  }
  ```

  ```php PHP
  /**
   * Call this on each click, and store the result in the user's session.
   *
   * @return array<string, string>
   */
  function authorizationRequest(): array
  {
      $state = base64Url(random_bytes(32));
      $nonce = base64Url(random_bytes(32));
      $codeVerifier = base64Url(random_bytes(64));

      $query = http_build_query([
          'response_type' => 'code',
          'client_id' => CLIENT_ID,
          'redirect_uri' => REDIRECT_URI,
          'scope' => 'openid email',
          'state' => $state,
          'nonce' => $nonce,
          'code_challenge' => base64Url(hash('sha256', $codeVerifier, binary: true)),
          'code_challenge_method' => 'S256',
      ]);

      return [
          'state' => $state,
          'nonce' => $nonce,
          'code_verifier' => $codeVerifier,
          // 以 302 重定向到此 URL 来响应点击
          'authorize_url' => AUTH . "/oauth/authorize?{$query}",
      ];
  }
  ```

  ```ruby Ruby
  # 每次点击时调用此函数，并将结果存储在用户会话中。
  def authorization_request
    state = SecureRandom.urlsafe_base64(32)
    nonce = SecureRandom.urlsafe_base64(32)
    code_verifier = SecureRandom.urlsafe_base64(64)

    query = URI.encode_www_form(
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state:,
      nonce:,
      code_challenge: code_challenge(code_verifier),
      code_challenge_method: "S256"
    )

    # 以 302 重定向到 authorize_url 来响应点击
    {
      "state" => state,
      "nonce" => nonce,
      "code_verifier" => code_verifier,
      "authorize_url" => "#{AUTH}/oauth/authorize?#{query}"
    }
  end
  ```
</CodeGroup>

还有三种情况会改变此步骤：

* **您希望 URL 中的值不经过浏览器：** [发送推送授权请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#pushed-authorization-request)。这会增加一个来自您后端的请求。
* **您以后需要新的 ID 令牌：** [请求刷新令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#refresh-token)。
* **用户已登录您的产品，并正在将 Claude 添加为登录方式：** [从表单开始](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#add-claude-to-an-account)，而不是从链接开始。

## 步骤 2：检查回调

用户批准后，`auth.claude.com` 会将其浏览器重定向到您的重定向 URI，并附带一个一次性代码：

```text wrap
https://app.example.com/claude/callback?code=AUTH_CODE&iss=https%3A%2F%2Fidentity.anthropic.com%2Fusers&state=RANDOM_STATE
```

如果用户拒绝，重定向会携带错误而不是代码：

```text wrap
https://app.example.com/claude/callback?error=access_denied&error_description=the+user+declined+the+request&iss=https%3A%2F%2Fidentity.anthropic.com%2Fusers&state=RANDOM_STATE
```

请检查每一次回调。如果 `state` 或 `iss` 缺失或不匹配，请停止。重定向到错误页面，以免代码留在地址栏中。为确认回调是对您请求的响应，请按顺序执行以下检查：

1. **检查 `state`。** 它必须与您在步骤 1 中存储的值匹配。请从该浏览器自身的会话中读取该值。如果您通过回调的 `state` 来查找该值，转发的链接可能会让您的用户以他人身份登录。
2. **检查 `iss`。** 它指明本次登录的签发者。经过 URL 解码后，它必须恰好是 `https://identity.anthropic.com/users`，即使重定向来自 `auth.claude.com`。
3. **检查 `error`。** 如果存在，请停止并告知用户登录未完成。不要假定用户拒绝了，因为当用户[无法批准该请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors)时，您也会收到 `access_denied`。

如果检查通过且存在 `code`，请立即执行步骤 3：该代码只能使用一次，并在 5 分钟后过期。

## 步骤 3：用代码交换 ID 令牌

将代码、代码验证器和您的客户端断言发送到令牌端点 `https://auth.claude.com/v1/oauth/token`。ID 令牌永远不会经过浏览器。

如果您用此请求替换身份验证库自身的令牌请求，该库可能会跳过安全检查。请先参阅[如果您使用身份验证库](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#authentication-library)。

此示例使用回调的查询参数以及您在步骤 1 中存储的值：

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  # 仅在检查回调的 state、iss 和 error 之后再发送此请求
  curl https://auth.claude.com/v1/oauth/token \
    -H "content-type: application/json" \
    -d @- <<'JSON'
  {
    "grant_type": "authorization_code",
    "code": "AUTH_CODE",
    "code_verifier": "ORIGINAL_CODE_VERIFIER",
    "redirect_uri": "https://app.example.com/claude/callback",
    "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
    "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    "client_assertion": "YOUR_CLIENT_ASSERTION_JWT"
  }
  JSON
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI 没有用于 `auth.claude.com` 的命令。请使用 cURL 或您应用程序所用的语言发送该请求。
  </CodeGroupItem>

  ```python Python
  def handle_callback(stored: dict, params: dict) -> str:
      if not secrets.compare_digest(
          params.get("state", "").encode(), stored["state"].encode()
      ):
          raise ValueError("state does not match")  # redirect to your error page
      if params.get("iss") != "https://identity.anthropic.com/users":
          raise ValueError("iss does not match")  # redirect to your error page
      if "error" in params:  # for example access_denied
          raise PermissionError(params["error"])
      code = params["code"]  # single-use, expires after 5 minutes
      response = httpx.post(
          f"{AUTH}/v1/oauth/token",
          json={
              "grant_type": "authorization_code",
              "code": code,
              "code_verifier": stored["code_verifier"],
              "redirect_uri": REDIRECT_URI,
              "client_id": CLIENT_ID,
              "client_assertion_type": JWT_BEARER,
              "client_assertion": client_assertion(),
          },
      )
      response.raise_for_status()
      # 使用 ID 令牌的声明前，请先验证该令牌
      return response.json()["id_token"]
  ```

  ```typescript TypeScript
  async function handleCallback(
    stored: { state: string; codeVerifier: string },
    params: URLSearchParams
  ) {
    const received = new TextEncoder().encode(params.get("state") ?? "");
    const expected = new TextEncoder().encode(stored.state);
    if (
      !stored.state ||
      received.length !== expected.length ||
      !timingSafeEqual(received, expected)
    ) {
      throw new Error("state does not match"); // redirect to your error page
    }
    if (params.get("iss") !== "https://identity.anthropic.com/users") {
      throw new Error("iss does not match"); // redirect to your error page
    }
    if (params.has("error")) {
      throw new Error(`Sign-in failed: ${params.get("error")}`); // for example access_denied
    }
    const code = params.get("code"); // single-use, expires after 5 minutes
    if (!code) {
      throw new Error("code is missing");
    }

    const response = await postJson("/v1/oauth/token", {
      grant_type: "authorization_code",
      code,
      code_verifier: stored.codeVerifier,
      redirect_uri: REDIRECT_URI,
      client_id: CLIENT_ID,
      client_assertion_type: JWT_BEARER,
      client_assertion: await clientAssertion()
    });
    // 在使用 ID 令牌的声明之前先验证该令牌
    return response.id_token as string;
  }
  ```

  ```csharp C#
  async Task<string> HandleCallback(
      Dictionary<string, string> stored,
      Dictionary<string, string> parameters
  )
  {
      var received = Encoding.UTF8.GetBytes(parameters.GetValueOrDefault("state", ""));
      if (!CryptographicOperations.FixedTimeEquals(received, Encoding.UTF8.GetBytes(stored["state"])))
      {
          // 重定向到您的错误页面
          throw new InvalidOperationException("state does not match");
      }
      if (parameters.GetValueOrDefault("iss") != "https://identity.anthropic.com/users")
      {
          // 重定向到您的错误页面
          throw new InvalidOperationException("iss does not match");
      }
      if (parameters.TryGetValue("error", out var error)) // for example access_denied
      {
          throw new InvalidOperationException($"Sign-in failed: {error}");
      }

      var response = await PostJson(
          "/v1/oauth/token",
          new()
          {
              ["grant_type"] = "authorization_code",
              ["code"] = parameters["code"], // single-use, expires after 5 minutes
              ["code_verifier"] = stored["code_verifier"],
              ["redirect_uri"] = RedirectUri,
              ["client_id"] = ClientId,
              ["client_assertion_type"] = JwtBearer,
              ["client_assertion"] = await ClientAssertion(),
          }
      );
      // 在使用 ID 令牌的声明之前先验证该令牌
      return response.GetProperty("id_token").GetString()!;
  }
  ```

  ```go Go
  func handleCallback(stored signIn, params url.Values) (string, error) {
  	received := []byte(params.Get("state"))
  	if stored.State == "" || subtle.ConstantTimeCompare(received, []byte(stored.State)) != 1 {
  		return "", errors.New("state does not match") // redirect to your error page
  	}
  	if params.Get("iss") != "https://identity.anthropic.com/users" {
  		return "", errors.New("iss does not match") // redirect to your error page
  	}
  	if params.Has("error") { // for example access_denied
  		return "", fmt.Errorf("sign-in failed: %s", params.Get("error"))
  	}
  	code := params.Get("code") // single-use, expires after 5 minutes
  	if code == "" {
  		return "", errors.New("code is missing")
  	}
  	assertion, err := clientAssertion()
  	if err != nil {
  		return "", err
  	}

  	var result struct {
  		IDToken string `json:"id_token"`
  	}
  	err = postJSON("/v1/oauth/token", map[string]string{
  		"grant_type":            "authorization_code",
  		"code":                  code,
  		"code_verifier":         stored.CodeVerifier,
  		"redirect_uri":          redirectURI,
  		"client_id":             clientID,
  		"client_assertion_type": jwtBearer,
  		"client_assertion":      assertion,
  	}, &result)
  	// 使用 ID 令牌的声明前，先验证该令牌
  	return result.IDToken, err
  }
  ```

  ```java Java
  String handleCallback(Map<String, String> stored, Map<String, String> params) throws Exception {
      var received = params.getOrDefault("state", "").getBytes(StandardCharsets.UTF_8);
      if (!MessageDigest.isEqual(received, stored.get("state").getBytes(StandardCharsets.UTF_8))) {
          throw new IllegalStateException("state does not match"); // redirect to your error page
      }
      if (!"https://identity.anthropic.com/users".equals(params.get("iss"))) {
          throw new IllegalStateException("iss does not match"); // redirect to your error page
      }
      if (params.containsKey("error")) { // for example access_denied
          throw new IllegalStateException("Sign-in failed: " + params.get("error"));
      }

      var response = postJson("/v1/oauth/token", Map.of(
          "grant_type", "authorization_code",
          "code", params.get("code"), // single-use, expires after 5 minutes
          "code_verifier", stored.get("code_verifier"),
          "redirect_uri", REDIRECT_URI,
          "client_id", CLIENT_ID,
          "client_assertion_type", JWT_BEARER,
          "client_assertion", clientAssertion()));
      // 使用 ID 令牌的声明前先对其进行验证
      return response.get("id_token").asText();
  }
  ```

  ```php PHP
  /**
   * @param array<string, string> $stored
   * @param array<string, mixed> $params
   */
  function handleCallback(array $stored, array $params): string
  {
      $state = $params['state'] ?? null;
      if (!is_string($state) || !hash_equals($stored['state'], $state)) {
          throw new \RuntimeException('state does not match'); // redirect to your error page
      }
      if (($params['iss'] ?? null) !== 'https://identity.anthropic.com/users') {
          throw new \RuntimeException('iss does not match'); // redirect to your error page
      }
      if (isset($params['error'])) { // for example access_denied
          throw new \RuntimeException('Sign-in failed: ' . json_encode($params['error']));
      }
      $code = $params['code'] ?? null; // single-use, expires after 5 minutes
      if (!is_string($code)) {
          throw new \RuntimeException('code is missing');
      }

      /** @var array{id_token: string} $response */
      $response = postJson('/v1/oauth/token', [
          'grant_type' => 'authorization_code',
          'code' => $code,
          'code_verifier' => $stored['code_verifier'],
          'redirect_uri' => REDIRECT_URI,
          'client_id' => CLIENT_ID,
          'client_assertion_type' => JWT_BEARER,
          'client_assertion' => clientAssertion(),
      ]);

      // 使用 ID 令牌的声明前，先对其进行验证
      return $response['id_token'];
  }
  ```

  ```ruby Ruby
  def handle_callback(stored, params)
    unless OpenSSL.secure_compare(params["state"].to_s, stored.fetch("state"))
      raise "state does not match" # redirect to your error page
    end
    unless params["iss"] == "https://identity.anthropic.com/users"
      raise "iss does not match" # redirect to your error page
    end
    raise "Sign-in failed: #{params["error"]}" if params.key?("error") # for example access_denied

    response = post_json("/v1/oauth/token", {
      grant_type: "authorization_code",
      code: params.fetch("code"), # single-use, expires after 5 minutes
      code_verifier: stored.fetch("code_verifier"),
      redirect_uri: REDIRECT_URI,
      client_id: CLIENT_ID,
      client_assertion_type: JWT_BEARER,
      client_assertion:
    })
    # 在使用 ID 令牌的声明之前先对其进行验证
    response.fetch("id_token")
  end
  ```
</CodeGroup>

响应中包含 ID 令牌。登录不需要 `access_token`：

```json
{
  "access_token": "EXAMPLE_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "id_token": "EXAMPLE_ID_TOKEN",
  "scope": "openid email"
}
```

## 步骤 4：验证 ID 令牌

ID 令牌是一个 JWT：即由 Anthropic 签名的一组关于您用户的事实，称为 claim（声明）。这些示例不涵盖此步骤。请使用 JWT 库验证签名，并向其提供两项内容：

* **密钥：** Anthropic 的公钥位于[发现文档](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#discovery-document-values)中的 `jwks_uri`。
* **签名算法：** 只允许您的应用所使用的算法，而不是发现文档中的所有算法。除非您已将应用切换为 RS256，否则该算法为 ES256。

然后，除非以下所有条件都成立，否则拒绝该 ID 令牌：

* `iss` 为 `https://identity.anthropic.com/users`。
* `aud` 为您的客户端 ID。
* `exp` 是未来的时间。
* `nonce` 与您在步骤 1 中存储的值匹配。

大多数 JWT 库会检查签名和 `exp`。许多库只有在您传入预期值时才会检查 `iss` 和 `aud`，因此请传入这些值。请自行比较 `nonce`。有关所有声明，请参阅 [ID 令牌声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-token-claims)。

如果您的库拒绝该算法，或者您不使用库，请参阅[验证 ID 令牌签名](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-id-token-signatures)。

## 步骤 5：创建或关联用户的账户

通过 ID 令牌的 `sub` 声明查找用户的账户，而不是通过电子邮件地址。每次同一个人登录同一个 OAuth 应用时，`sub` 都保持不变。对于同一个人，每个应用收到的 `sub` 都不同，包括您自己的测试应用和生产应用。

如果某个账户拥有该 `sub`，请为用户启动您自己的会话。

如果该 `sub` 是新的，请检查是否已有账户使用[相同的电子邮件地址](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#compare-email-addresses)，以免您的用户获得第二个账户。此检查需要 `email` 作用域。然后，检查 ID 令牌的 [`email_verified` 声明](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#email-verified)，它要么为 `true`，要么不存在：

* **没有账户使用该地址：** [展示您的隐私政策和您自己的条款](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#sign-in-data)。然后，创建账户。
* **某个账户使用该地址，且 `email_verified` 为 `true`：** 使用该账户。您的用户无需登录该账户。
* **某个账户使用该地址，且 `email_verified` 不存在：** 要求用户登录该账户一次，以证明该账户属于他们，即使浏览器已登录该账户也是如此。如果他们登录的是另一个账户，请不要关联该账户。

<Warning>
  不要仅仅因为浏览器已登录某个账户就将 `sub` 存储到该账户上。请先参阅[如果已登录用户将 Claude 添加到其账户](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#add-claude-to-an-account)。
</Warning>

将 `sub` 存储到新账户或现有账户上。然后，为用户启动您自己的会话。

### 比较电子邮件地址

通过 ID 令牌的 `email` 声明查找账户，忽略大小写。您的数据库可能还会匹配到实际上并不相同的地址，这可能会让您的用户进入他人的账户。请在代码中将每个返回的地址与该声明进行比较：

1. 仅将两个地址中的字母 A 到 Z 转换为小写。不要使用内置的大小写函数，它可能还会更改其他字母。
2. 检查完整的地址是否完全相同。不要删除点号，也不要删除 `+` 之后的任何内容。

如果地址不同，则该账户不拥有您用户的地址。请保持该账户不变。

不要基于地址执行 upsert，也不要让身份验证库通过电子邮件地址关联账户，除非它遵循此步骤中的所有规则。

## 为失去 Claude 访问权限做好准备

为每个账户提供另一种登录方式。Claude Enterprise 组织中的某些人[无法使用 Claude 登录](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#errors)，即使他们之前是以这种方式注册的。

当您的用户删除其 Claude 账户时，Anthropic 不会通知您的应用。此后，他们将无法再使用 Claude 登录。由您决定如何处理他们在您产品中的账户。

## 遵守关于登录数据的条款

根据 [Linked Identity Terms](https://www.anthropic.com/legal/linked-identity-terms) 第 2 节，您必须维护一份涵盖登录数据（例如姓名和电子邮件地址）的隐私政策。在为用户创建账户之前，向其展示该政策以及您自己的条款。在用户在您处的账户关闭后 30 天内或应用户要求，您必须删除登录数据，除非法律要求您保留这些数据。

## 特殊情况

### 如果某个应用会等待登录结果

不要在您的后端接收回调，再将结果发送给等待中的应用（例如通过轮询）。匹配的 `state` 并不能表明是谁批准的。任何人都可以发起一次登录，将其链接发给别人，并在对方批准后以对方的身份登录。

相反，请在发起登录的设备上完成登录：

1. 在应用中执行步骤 1。在应用中创建并存储 `state`、`nonce` 和代码验证器，并在浏览器中打开授权 URL。对于机密客户端，请将这些值放在 URL 中，因为应用并不持有[推送授权请求](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#pushed-authorization-request)所需的客户端断言。
2. 在应用中接收回调，并在应用中检查 `state` 和 `iss`。
3. 在您的客户端类型允许的位置执行步骤 3 到 5。

应用的类型决定重定向 URI：

* **桌面或 CLI 应用：** 可以使用[本地重定向 URI](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#local-redirect-uris)。
* **移动应用：** 可以使用自己的、能打开该应用的 HTTPS 重定向 URI。如果该 URI 反而在浏览器中打开，请让该 URI 上的服务器丢弃代码并重定向到错误页面。

客户端类型决定步骤 3 到 5 在何处运行：

* **公共客户端：** 在应用中执行这些步骤。
* **机密客户端：** 将代码、代码验证器、`nonce` 和重定向 URI 发送到您的后端来执行这些步骤。在响应正文中返回您的会话，而不是作为 Cookie 返回。

如果应用改为打开您自己的登录页面，则该页面必须按照 [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252) 的描述充当该应用的 OAuth 服务器：

1. 应用发送自己的 `state` 和代码质询。
2. 您的页面只向应用传递一个一次性代码，并且只能通过重定向到应用在设备上接收的已注册 URI 来传递。需精确匹配该 URI，本地 URI 的端口除外。如果 HTTPS URI 反而在浏览器中打开，请让其服务器丢弃代码并重定向到错误页面。
3. 应用在返回时检查 `state`，并使用其验证器兑换代码。

以下规则适用于这两种方式：

* 绝不允许任何人将回调的 URL 或回调中的代码粘贴到应用中。
* 如果回调无法到达发起登录的设备（例如聊天机器人的情况），请不要在那里发起登录。
* 如果某个页面通过他人可转发的内容来识别聊天机器人或应用的用户，请不要在该页面上发起登录。例如页面 URL 中的令牌，以及来自聊天机器人或应用的代码。
* 对于通过 SSH 使用的 CLI，请让用户转发本地重定向 URI 的端口。

### 如果已登录用户将 Claude 添加到其账户

有人可能会诱骗您用户的浏览器登录到错误的账户，例如通过电子邮件发送的登录链接。如果您随后将 Claude 关联到该账户，您用户之后的登录都会进入该账户。要允许已登录用户将 Claude 添加为登录方式，请按如下方式更改步骤：

1. 从 `POST` 表单而不是普通链接开始步骤 1。用您的 “cross-site request forgery”（跨站请求伪造），即 CSRF 防护来保护该表单。使用与会话绑定的令牌。
2. 在表单上显示该账户已验证的电子邮件地址，以便用户看到是哪个账户。不要让其他网站在框架中显示该表单。
3. 在表单中放入账户的 ID。表单到达时，仅当该 ID 与登录到此浏览器会话的账户匹配时才继续。将会话的账户 ID 与 `state`、`nonce` 和代码验证器一起存储在您的服务器上。
4. 使用状态码 302 或 303 从表单进行重定向，因为 307 会继续发送表单的内容。如果您的内容安全策略中有 `form-action` 指令，请将 `https://auth.claude.com` 添加到其中。
5. 在步骤 3 之前，检查所存储的账户是否仍是登录到此浏览器会话的账户。如果不是，或者没有人登录，请重定向到错误页面，并且不要交换代码。
6. 在步骤 5 中，跳过电子邮件查找，并将 `sub` 存储到该账户上。如果另一个账户已拥有该 `sub`，请改为显示错误。
7. 在关联账户或显示错误之后，删除您在第 3 项中存储的值，以免任何人重复使用它们。

### 如果您使用身份验证库

如果您用自己的令牌请求替换库的令牌请求，该库可能会跳过步骤 2 和 4 中的检查，包括签名检查。NextAuth.js v4 就是如此。在这种情况下，请自行执行这些检查。在让库关联账户之前，请参阅[比较电子邮件地址](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-flow#compare-email-addresses)。

### 如果您希望这些值不经过浏览器

使用 “pushed authorization request”（推送授权请求），即 PAR 时，您的后端会将这些值连同其客户端断言一起发送到 `auth.claude.com`，并收到一个短期有效的 `request_uri`。之后浏览器只携带您的客户端 ID 和 `request_uri`。[公共客户端](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#public-clients)会省略客户端断言。

<CodeGroup exclude="shell:CLI">
  ```bash cURL
  curl https://auth.claude.com/v1/oauth/par \
    -H "content-type: application/json" \
    -d @- <<'JSON'
  {
    "response_type": "code",
    "client_id": "clid_01ABcDeFgHiJkLmNoPqRsTuV",
    "redirect_uri": "https://app.example.com/claude/callback",
    "scope": "openid email",
    "state": "RANDOM_STATE",
    "nonce": "RANDOM_NONCE",
    "code_challenge": "BASE64URL_SHA256_OF_VERIFIER",
    "code_challenge_method": "S256",
    "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
    "client_assertion": "YOUR_CLIENT_ASSERTION_JWT"
  }
  JSON
  ```

  <CodeGroupItem language="CLI">
    `ant` CLI 没有用于 `auth.claude.com` 的命令。请使用 cURL 或您应用程序所用的语言发送该请求。
  </CodeGroupItem>

  ```python Python
  def push_authorization_request() -> dict:
      state = secrets.token_urlsafe(32)
      nonce = secrets.token_urlsafe(32)
      code_verifier = secrets.token_urlsafe(64)
      code_challenge = create_s256_code_challenge(code_verifier)

      response = httpx.post(
          f"{AUTH}/v1/oauth/par",
          json={
              "response_type": "code",
              "client_id": CLIENT_ID,
              "redirect_uri": REDIRECT_URI,
              "scope": "openid email",
              "state": state,
              "nonce": nonce,
              "code_challenge": code_challenge,
              "code_challenge_method": "S256",
              "client_assertion_type": JWT_BEARER,
              "client_assertion": client_assertion(),
          },
      )
      response.raise_for_status()  # on an error, do not redirect the browser

      return {
          "state": state,
          "nonce": nonce,
          "code_verifier": code_verifier,
          "request_uri": response.json()["request_uri"],  # valid for 600 seconds
      }


  par = push_authorization_request()  # on each click, store it in the user's session
  ```

  ```typescript TypeScript
  // 每次点击时调用此函数，并将结果存储在用户的会话中。
  async function pushAuthorizationRequest() {
    const state = randomBytes(32).toString("base64url");
    const nonce = randomBytes(32).toString("base64url");
    const codeVerifier = randomBytes(64).toString("base64url");

    // 出错时，不要重定向浏览器
    const response = await postJson("/v1/oauth/par", {
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state,
      nonce,
      code_challenge: createHash("sha256").update(codeVerifier).digest("base64url"),
      code_challenge_method: "S256",
      client_assertion_type: JWT_BEARER,
      client_assertion: await clientAssertion()
    });

    // 请求 URI 的有效期为 600 秒
    return { state, nonce, codeVerifier, requestUri: response.request_uri as string };
  }
  ```

  ```csharp C#
  // 每次点击时调用此函数，并将结果存储在用户会话中。
  async Task<Dictionary<string, string>> PushAuthorizationRequest()
  {
      var state = RandomValue(32);
      var nonce = RandomValue(32);
      var codeVerifier = RandomValue(64);

      // 出错时，不要重定向浏览器
      var response = await PostJson(
          "/v1/oauth/par",
          new()
          {
              ["response_type"] = "code",
              ["client_id"] = ClientId,
              ["redirect_uri"] = RedirectUri,
              ["scope"] = "openid email",
              ["state"] = state,
              ["nonce"] = nonce,
              ["code_challenge"] = CodeChallenge(codeVerifier),
              ["code_challenge_method"] = "S256",
              ["client_assertion_type"] = JwtBearer,
              ["client_assertion"] = await ClientAssertion(),
          }
      );

      return new()
      {
          ["state"] = state,
          ["nonce"] = nonce,
          ["code_verifier"] = codeVerifier,
          ["request_uri"] = response.GetProperty("request_uri").GetString()!, // valid for 600 seconds
      };
  }
  ```

  ```go Go
  // 每次点击时调用此函数，并将结果存储在用户会话中。
  func pushAuthorizationRequest() (signIn, error) {
  	state := rand.Text()
  	nonce := rand.Text()
  	codeVerifier := rand.Text() + rand.Text() // PKCE needs at least 43 characters
  	assertion, err := clientAssertion()
  	if err != nil {
  		return signIn{}, err
  	}

  	var result struct {
  		RequestURI string `json:"request_uri"` // valid for 600 seconds
  	}
  	err = postJSON("/v1/oauth/par", map[string]string{
  		"response_type":         "code",
  		"client_id":             clientID,
  		"redirect_uri":          redirectURI,
  		"scope":                 "openid email",
  		"state":                 state,
  		"nonce":                 nonce,
  		"code_challenge":        codeChallenge(codeVerifier),
  		"code_challenge_method": "S256",
  		"client_assertion_type": jwtBearer,
  		"client_assertion":      assertion,
  	}, &result)
  	if err != nil {
  		return signIn{}, err // do not redirect the browser
  	}

  	return signIn{
  		State:        state,
  		Nonce:        nonce,
  		CodeVerifier: codeVerifier,
  		RequestURI:   result.RequestURI,
  	}, nil
  }
  ```

  ```java Java
  // 每次点击时调用此函数，并将结果存储在用户会话中。
  Map<String, String> pushAuthorizationRequest() throws Exception {
      var state = randomValue(32);
      var nonce = randomValue(32);
      var codeVerifier = randomValue(64);

      // 出错时，不要重定向浏览器
      var response = postJson("/v1/oauth/par", Map.of(
          "response_type", "code",
          "client_id", CLIENT_ID,
          "redirect_uri", REDIRECT_URI,
          "scope", "openid email",
          "state", state,
          "nonce", nonce,
          "code_challenge", codeChallenge(codeVerifier),
          "code_challenge_method", "S256",
          "client_assertion_type", JWT_BEARER,
          "client_assertion", clientAssertion()));

      return Map.of(
          "state", state,
          "nonce", nonce,
          "code_verifier", codeVerifier,
          "request_uri", response.get("request_uri").asText()); // valid for 600 seconds
  }
  ```

  ```php PHP
  /**
   * Call this on each click, and store the result in the user's session.
   *
   * @return array<string, string>
   */
  function pushAuthorizationRequest(): array
  {
      $state = base64Url(random_bytes(32));
      $nonce = base64Url(random_bytes(32));
      $codeVerifier = base64Url(random_bytes(64));

      // 出错时，不要重定向浏览器
      /** @var array{request_uri: string} $response */
      $response = postJson('/v1/oauth/par', [
          'response_type' => 'code',
          'client_id' => CLIENT_ID,
          'redirect_uri' => REDIRECT_URI,
          'scope' => 'openid email',
          'state' => $state,
          'nonce' => $nonce,
          'code_challenge' => base64Url(hash('sha256', $codeVerifier, binary: true)),
          'code_challenge_method' => 'S256',
          'client_assertion_type' => JWT_BEARER,
          'client_assertion' => clientAssertion(),
      ]);

      return [
          'state' => $state,
          'nonce' => $nonce,
          'code_verifier' => $codeVerifier,
          'request_uri' => $response['request_uri'], // valid for 600 seconds
      ];
  }
  ```

  ```ruby Ruby
  # 每次点击时调用此函数，并将结果存储在用户会话中。
  def push_authorization_request
    state = SecureRandom.urlsafe_base64(32)
    nonce = SecureRandom.urlsafe_base64(32)
    code_verifier = SecureRandom.urlsafe_base64(64)

    # 出错时，不要重定向浏览器
    response = post_json("/v1/oauth/par", {
      response_type: "code",
      client_id: CLIENT_ID,
      redirect_uri: REDIRECT_URI,
      scope: "openid email",
      state:,
      nonce:,
      code_challenge: code_challenge(code_verifier),
      code_challenge_method: "S256",
      client_assertion_type: JWT_BEARER,
      client_assertion:
    })

    # 请求 URI 的有效期为 600 秒
    {
      "state" => state,
      "nonce" => nonce,
      "code_verifier" => code_verifier,
      "request_uri" => response.fetch("request_uri")
    }
  end
  ```
</CodeGroup>

`auth.claude.com` 以 HTTP 201 响应：

```json
{
  "request_uri": "urn:ietf:params:oauth:request_uri:EXAMPLE",
  "expires_in": 600
}
```

使用客户端 ID 和 `request_uri` 重定向浏览器：

<CodeGroup exclude="shell:cURL, shell:CLI">
  <CodeGroupItem language="cURL">
    请使用您应用程序的代码构建此 URL。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    请使用您应用程序的代码构建此 URL。
  </CodeGroupItem>

  ```python Python
  def authorize_url(par: dict) -> str:
      query = urlencode({"client_id": CLIENT_ID, "request_uri": par["request_uri"]})
      return f"{AUTH}/oauth/authorize?{query}"


  redirect_to = authorize_url(par)  # answer the click with a 302 to this URL
  ```

  ```typescript TypeScript
  // 以 302 重定向到此 URL 来响应点击
  function authorizeUrl(par: { requestUri: string }) {
    const query = new URLSearchParams({ client_id: CLIENT_ID, request_uri: par.requestUri });
    return `${AUTH}/oauth/authorize?${query}`;
  }
  ```

  ```csharp C#
  // 以 302 重定向到此 URL 来响应点击
  string AuthorizeUrl(Dictionary<string, string> par) =>
      AuthorizeEndpoint(new() { ["client_id"] = ClientId, ["request_uri"] = par["request_uri"] });
  ```

  ```go Go
  // 以重定向到此 URL 的 302 响应该点击
  func authorizeURL(par signIn) string {
  	query := url.Values{"client_id": {clientID}, "request_uri": {par.RequestURI}}
  	return auth + "/oauth/authorize?" + query.Encode()
  }
  ```

  ```java Java
  // 以 302 重定向到此 URL 来响应点击
  String authorizeUrl(Map<String, String> par) {
      return authorizeEndpoint(Map.of("client_id", CLIENT_ID, "request_uri", par.get("request_uri")));
  }
  ```

  ```php PHP
  /**
   * Answer the click with a 302 to this URL.
   *
   * @param array<string, string> $par
   */
  function authorizeUrl(array $par): string
  {
      $query = http_build_query(['client_id' => CLIENT_ID, 'request_uri' => $par['request_uri']]);

      return AUTH . "/oauth/authorize?{$query}";
  }
  ```

  ```ruby Ruby
  # 以 302 重定向到此 URL 来响应点击
  def authorize_url(par)
    query = URI.encode_www_form(client_id: CLIENT_ID, request_uri: par.fetch("request_uri"))
    "#{AUTH}/oauth/authorize?#{query}"
  end
  ```
</CodeGroup>

步骤 2 到 4 使用您存储的 `state`、`nonce` 和代码验证器。

### 如果您需要刷新令牌

刷新可以为您的应用提供新的 ID 令牌，而无需将用户送回 Claude。要获取刷新令牌，请按以下步骤操作：

1. 在应用的 **Permissions** 选项卡上，开启 **Offline access**。
2. 在步骤 1 中，将 `offline_access` 添加到 `scope`。批准页面随后会请求用户允许您的应用在无需再次登录的情况下保留此访问权限。
3. 在步骤 3 中，保留响应中新增的 `refresh_token`。在步骤 5 中，将其与用户的 `sub` 一起存储，替换之前的任何刷新令牌。

要使用它，请参阅[刷新规则](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#refresh-rules)和[通过刷新获得的 ID 令牌](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims#id-tokens-from-a-refresh)。该令牌属于一个[登录连接](https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-connections)，您或用户都可以终止该连接。

## 后续步骤

<CardGroup cols={2}>
  <Card title="设置并发布您的登录应用" icon="rocket" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-with-claude-setup#manage-test-users">
    添加测试用户，然后发布应用，让任何 Claude 用户都可以登录
  </Card>

  <Card title="让用户从您的连接器注册" icon="link" href="https://platform.claude.com/docs/zh-CN/manage-claude/oauth-apps/sign-in-from-your-connector">
    在您连接器的授权服务器上运行这些步骤
  </Card>
</CardGroup>
