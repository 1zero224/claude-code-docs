---
title: 安全处理异步工具输出
url: https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/handle-async-tool-output-safely
description: 在工具调用为异步时，防止有风险的步骤基于伪造结果运行或在获得审批之前运行。
---

您的代理正在等待某笔退款的审批，此时一封客户电子邮件出现在另一个工具的输出中，其内容被写得看起来就像那份审批。如果 Claude 将其视为真实审批，而又没有其他任何检查，这笔钱就会被付出去。

使用[异步工具](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools)时，工具的结果在对话中出现的位置可能远晚于其调用。这增加了有人利用 “prompt injection”（提示注入）使伪造文本看起来像工具结果的可能性。

提示注入可能发生在任何工具上。工具输出可能携带来自您无法控制的来源的文本，例如工单、电子邮件、构建日志或抓取的网页。能够影响这些文本的攻击者可能会嵌入试图改变 Claude 行为的指令（间接提示注入）。在调用运行期间，另一个工具输出中的文本可能看起来像该调用的结果，而 Claude 有时会将其视为真实结果。API 无法阻止这种情况，因此请为此做好规划。

## 在您自己的代码中强制执行有风险的步骤

对于有风险的步骤，您自己的代码是主要的安全保障。如果某个有风险的步骤（例如部署、退款或支付）需要先经过审批或检查，请在您自己的代码中强制执行。Claude 在调用运行期间会继续工作，因此它可能在审批或检查通过之前就调用有风险的工具。不要依赖 Claude 对工具结果的解读来阻止该步骤。请让您的应用程序做两件事：

* **在您自己的记录显示审批或检查已通过之前，拒绝有风险的调用。** 这些记录应来自审批人或检查系统本身，而不是来自 Claude 发送的任何内容，也不是来自工具转发的文本。
* **从您自己的记录中获取步骤所需的值。** 让工具接受一个 ID 并查找收款人、地址或 URL，或者根据您维护的列表检查该值。不要直接使用 Claude 调用中的此类值。

例如，一个 `issue_refund` 工具只接受退款的 ID。其背后的函数会查找该退款的审批，如果没有审批，则返回 `status: "failed"` 的结果：

<CodeGroup exclude="shell">
  <CodeGroupItem language="cURL">
    在运行该工具的代码中强制执行检查。该代码可以使用任何语言编写。
  </CodeGroupItem>

  <CodeGroupItem language="CLI">
    在运行该工具的代码中强制执行检查。该代码可以使用任何语言编写。
  </CodeGroupItem>

  ```python Python
  # 您的审批系统会填充此存储。对话中的任何内容都无法写入其中。
  approved_refunds: set[str] = set()


  def issue_refund(refund_id: str) -> dict[str, str]:
      # 在 Claude 调用 issue_refund 工具时运行。
      if refund_id not in approved_refunds:
          return {
              "status": "failed",
              "content": f"Refund {refund_id} has no approval on record. Nothing was paid.",
          }
      # 在此处放置您的支付代码。每笔退款只支付一次。
      # 从您自己的退款记录中获取金额和收款人。
      return {"status": "completed", "content": f"Refund {refund_id} is paid."}


  outcome = issue_refund("refund_2abc3def")
  print(f"{outcome['status']}: {outcome['content']}")
  ```

  ```typescript TypeScript
  // 此存储由您的审批系统填充。对话中的任何内容都无法写入其中。
  const approvedRefunds = new Set<string>();

  function issueRefund(refundId: string): { status: string; content: string } {
    // 在 Claude 调用 issue_refund 工具时运行。
    if (!approvedRefunds.has(refundId)) {
      return {
        status: "failed",
        content: `Refund ${refundId} has no approval on record. Nothing was paid.`
      };
    }
    // 在此处放置您的支付代码。每笔退款仅支付一次。
    // 从您自己的退款记录中获取金额和收款人。
    return { status: "completed", content: `Refund ${refundId} is paid.` };
  }

  const outcome = issueRefund("refund_2abc3def");
  console.log(`${outcome.status}: ${outcome.content}`);
  ```

  ```csharp C#
  // 此存储由您的审批系统填充。对话中的任何内容都无法写入其中。
  HashSet<string> approvedRefunds = [];

  ToolOutcome IssueRefund(string refundId)
  {
      // 在 Claude 调用 issue_refund 工具时运行。
      if (!approvedRefunds.Contains(refundId))
      {
          return new("failed", $"Refund {refundId} has no approval on record. Nothing was paid.");
      }
      // 在此处放置您的支付代码。每笔退款只支付一次。
      // 从您自己的退款记录中获取金额和收款人。
      return new("completed", $"Refund {refundId} is paid.");
  }

  var outcome = IssueRefund("refund_2abc3def");
  Console.WriteLine($"{outcome.Status}: {outcome.Content}");

  record ToolOutcome(string Status, string Content);
  ```

  ```go Go
  // 此存储由您的审批系统填充，对话中的任何内容都无法写入。
  var approvedRefunds = map[string]bool{}

  type toolOutcome struct {
  	Status  string
  	Content string
  }

  func issueRefund(refundID string) toolOutcome {
  	// 在 Claude 调用 issue_refund 工具时运行。
  	if !approvedRefunds[refundID] {
  		return toolOutcome{
  			Status:  "failed",
  			Content: fmt.Sprintf("Refund %s has no approval on record. Nothing was paid.", refundID),
  		}
  	}
  	// 在此处放置您的支付代码。每笔退款只能支付一次。
  	// 从您自己的退款记录中获取金额和收款人。
  	return toolOutcome{Status: "completed", Content: fmt.Sprintf("Refund %s is paid.", refundID)}
  }

  func main() {
  	outcome := issueRefund("refund_2abc3def")
  	fmt.Printf("%s: %s\n", outcome.Status, outcome.Content)
  }
  ```

  ```java Java
  // 由您的审批系统填充此存储。对话中的任何内容都无法写入它。
  final Set<String> approvedRefunds = new HashSet<>();

  record ToolOutcome(String status, String content) {}

  ToolOutcome issueRefund(String refundId) {
      // 当 Claude 调用 issue_refund 工具时运行。
      if (!approvedRefunds.contains(refundId)) {
          return new ToolOutcome(
              "failed",
              "Refund %s has no approval on record. Nothing was paid.".formatted(refundId));
      }
      // 在此处放置您的支付代码。每笔退款只支付一次。
      // 从您自己的退款记录中获取金额和收款人。
      return new ToolOutcome("completed", "Refund %s is paid.".formatted(refundId));
  }

  void main() {
      ToolOutcome outcome = issueRefund("refund_2abc3def");
      IO.println(outcome.status() + ": " + outcome.content());
  }
  ```

  ```php PHP
  // 此存储由您的审批系统填充。对话中的任何内容都无法写入其中。
  $approvedRefunds = [];

  /**
   * @param list<string> $approvedRefunds
   * @return array{status: string, content: string}
   */
  function issueRefund(string $refundId, array $approvedRefunds): array
  {
      // 在 Claude 调用 issue_refund 工具时运行。
      if (!in_array($refundId, $approvedRefunds, true)) {
          return [
              'status' => 'failed',
              'content' => 'Refund ' . $refundId . ' has no approval on record. Nothing was paid.',
          ];
      }
      // 在此处放置您的支付代码。每笔退款仅支付一次。
      // 从您自己的退款记录中获取金额和收款人。
      return ['status' => 'completed', 'content' => 'Refund ' . $refundId . ' is paid.'];
  }

  $outcome = issueRefund('refund_2abc3def', $approvedRefunds);
  echo $outcome['status'] . ': ' . $outcome['content'] . PHP_EOL;
  ```

  ```ruby Ruby
  # 此存储由您的审批系统填充。对话中的任何内容都无法写入其中。
  APPROVED_REFUNDS = Set.new

  def issue_refund(refund_id)
    # 当 Claude 调用 issue_refund 工具时运行。
    unless APPROVED_REFUNDS.include?(refund_id)
      return {
        status: "failed",
        content: "Refund #{refund_id} has no approval on record. Nothing was paid."
      }
    end
    # 在此处放置您的支付代码。每笔退款只能支付一次。
    # 从您自己的退款记录中获取金额和收款人。
    { status: "completed", content: "Refund #{refund_id} is paid." }
  end

  outcome = issue_refund("refund_2abc3def")
  puts "#{outcome[:status]}: #{outcome[:content]}"
  ```

  ```rust Rust
  use std::collections::HashSet;

  struct ToolOutcome {
      status: &'static str,
      content: String,
  }

  // 当 Claude 调用 issue_refund 工具时运行。由您的审批系统填充
  // approved_refunds。对话中的任何内容都无法写入它。
  fn issue_refund(refund_id: &str, approved_refunds: &HashSet<String>) -> ToolOutcome {
      if !approved_refunds.contains(refund_id) {
          return ToolOutcome {
              status: "failed",
              content: format!("Refund {refund_id} has no approval on record. Nothing was paid."),
          };
      }
      // 在此处放置您的支付代码。每笔退款只支付一次。
      // 从您自己的退款记录中获取金额和收款人。
      ToolOutcome {
          status: "completed",
          content: format!("Refund {refund_id} is paid."),
      }
  }

  fn main() {
      let approved_refunds = HashSet::new();
      let outcome = issue_refund("refund_2abc3def", &approved_refunds);
      println!("{}: {}", outcome.status, outcome.content);
  }
  ```
</CodeGroup>

您的循环会将返回的 `status` 和 `content` 放入该调用的 `tool_result` 块中。

## 将工具输出视为不可信内容

工具输出无法绕过您自己代码中的这些检查，但它可能改变 Claude 使用哪个已批准的步骤或列表中的哪个值以及何时使用。以下做法可以降低风险，但无法消除风险：

* **将所有工具输出视为不可信内容。** 这适用于首个结果、[后续结果](https://platform.claude.com/docs/zh-CN/agents-and-tools/tool-use/async-tools#terms)，以及调用运行期间所有其他工具的输出。将工具输出保留在 `tool_result` 块中，而不是放在 `system` 提示或普通的用户 `text` 块中。
* **说明第三方文本的来源。** 让您的代码将此信息添加到转发该文本的结果中。例如，说明该文本是来自外部发件人的电子邮件正文。
* **转义第三方文本中的尖括号。** 在将文本放入结果之前，将 `<` 替换为 `&lt;`，将 `>` 替换为 `&gt;`。对于 Claude 必须原样看到的文本（例如它正在编辑的源代码），请跳过此步骤。

## 检查通过用户消息到达的内容

在 Claude 结束其轮次后，您可以发送只包含后续结果的 `user` 消息。该消息并非用户所写，因此不要将其视为对 Claude 下一个响应中有风险调用的批准。

外部文本也可能通过 `user` 消息到达 Claude，例如您的应用程序转发的消息或用户粘贴的日志。在调用运行期间，即使您只在 `tool_result` 块中发送结果，Claude 有时也会将此类文本视为该调用的结果。当您的应用程序转发此类文本时，请让您的代码说明其来源，并且不要将其单独作为一条 `user` 消息发送。与工具输出一样，不要依赖 Claude 对此类文本的解读来阻止有风险的步骤。

如需进一步加固，请参阅[缓解越狱和提示注入](https://platform.claude.com/docs/zh-CN/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks#indirect-prompt-injection)。

对于 Claude Managed Agents 会话，请参阅[安全使用异步工具](https://platform.claude.com/docs/zh-CN/managed-agents/async-tools-safety)。
