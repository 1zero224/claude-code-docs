# 在 Claude Cowork 中安排定期任务

定期任务允许您通过创建自动运行的任务或按需运行的任务，将工作委托给 Claude Cowork。您无需每次都从头开始，只需描述一次任务，Claude 就会按照您的计划处理它——每次都能提供报告、简报和摘要等完成的输出。

## 可用性

定期任务在所有付费计划（Pro、Max、Ultra、Team 和 Enterprise）上可用，在 Claude Cowork 和新的 Claude 体验中均可使用。

Claude Cowork 在桌面上对所有付费计划（Pro、Max、Ultra、Team 和 Enterprise）可用。在网页和移动设备上，它在 Pro、Max、Ultra 和 Team 计划上可用（Team 上为测试版），在 Enterprise 计划上当所有者启用时可用。

新的 Claude 体验结合了聊天和 Cowork，正在向 Pro、Max 和 Ultra 计划推出。在 Team 和 Enterprise 计划上，当**聊天和 Cowork 统一**打开时可用。如果您的消息框不再显示“聊天”和“Cowork”选项，说明您已拥有新体验，本文中的某些步骤可能看起来不同。详细了解**[Claude Cowork 和聊天是一个 Claude](https://support.claude.com/en/articles/16761823)**。

---

## 定期任务的功能

定期任务可以访问与常规 Cowork 任务相同的功能，包括连接的工具、技能和已安装的插件。常见用途包括：

- **每日简报：**总结过去 24 小时内的 Slack 消息、电子邮件或日历事件。

- **周报：**将来自 Google Drive、电子表格或连接工具的数据编译成格式化摘要。

- **定期研究：**定期跟踪主题、竞争对手或行业新闻。

- **文件组织：**定期对指定文件夹中的文件进行排序、清理或处理。

- **团队更新：**从项目管理工具生成状态更新或站会摘要。

## 定期任务的工作原理

创建定期任务时，Claude 会将您的提示保存为任务的说明，并按照您选择的频率运行。任务可以搜索 Slack、查询文件、运行网络研究、生成报告等——使用您在 Cowork 中设置的任何连接器和插件。

定期任务无法使用您在个人财务中链接的账户。详细了解**[在 Claude 中使用个人财务](https://support.claude.com/en/articles/18185620-use-personal-finance-with-claude)**。

每个定期任务都作为其自己的 Cowork 会话运行。您可以在结果准备好时查看它们，就像任何其他任务一样。

如果您将连接器工具设置为“始终询问”，或您的组织要求批准，使用它的定期任务可能会等待您的回答或在没有该工具的情况下完成。当您的组织要求批准工具时，您无法为所有定期运行允许它。详细了解**[让 Claude 在使用连接器工具前始终询问](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork#h_b24dec5b5a)**。

定期任务远程运行，因此即使您的计算机处于睡眠状态或 Claude Desktop 应用已关闭，它们也会按照其频率运行。通过在任何界面的左侧边栏中点击“定期任务”来查看即将进行和过去的运行。如果您看不到它，请转到您的定期任务（**[claude.ai/scheduled-task](https://claude.ai/scheduled-task)**）。

**注意：**定期任务使用内置的计划选项，并与您的连接器和保存到 Claude 账户的文件配合使用。在 Pro、Max 和 Ultra 计划上，以及在启用了云中 Cowork 的 Team 和 Enterprise 计划上，您在计算机上创建的定期任务会自动移至云端。您在 Dispatch 中创建的仍在计算机上的定期任务在 Dispatch 对您的账户关闭时会停止运行。已移至云端的任务会继续运行，因此在再次设置任务之前，请检查您的定期任务。详细了解**[从 Claude Cowork 中的任何位置分配任务](https://support.claude.com/en/articles/13947068)**。

对于 Team 和 Enterprise 组织，管理员通过管理员切换控制 Cowork 访问权限。有关更多详情，请参阅**[在 Team 和 Enterprise 计划上使用 Claude Cowork](https://support.claude.com/en/articles/13455879)**。

---

## 创建定期任务

### 在新的 Claude 体验中

如果您的消息框不显示“聊天”和“Cowork”选项，说明您拥有新的 Claude 体验。从任何对话创建定期任务：

1. 描述任务及其运行频率，例如“每周一上午 9 点，总结我的团队 Slack 频道中上周的消息。”

2. 回答 Claude 提出的关于计划或任务的任何问题。

3. 查看 Claude 提议的任务名称、计划和说明，然后点击“安排”。

### 在 Claude Cowork 中

在 Cowork 中创建定期任务有两种方式：

**使用 Claude 创建**

1. 点击左侧边栏中的“定期任务”进入**定期任务**页面。如果您看不到它，请转到**[claude.ai/scheduled-task](https://claude.ai/scheduled-task)**。

2. 点击右上角的“新任务”，然后选择“使用 Claude 创建”。

3. 这会创建一个新任务，其中预填了要求 Claude 创建定期任务的提示。

4. Claude 可能会在创建定期任务前用**[多选响应](https://support.claude.com/en/articles/13641943-visual-and-interactive-content#h_6bd6fbd2c3)**向您提问。

5. 一旦 Claude 获得所有必要信息，它将输出它正在创建的任务名称、它将遵循的计划以及任务实际执行的操作。

6. 当 Claude 提示时，您可以通过点击“安排”明确确认您想要安排该任务。

7. Claude 将创建并安排您的任务，它将被添加到**定期任务**页面。

**手动设置**

1. 点击左侧边栏中的“定期任务”进入**定期任务**页面。如果您看不到它，请转到**[claude.ai/scheduled-task](https://claude.ai/scheduled-task)**。

2. 点击右上角的“新任务”，然后选择“手动设置”。

3. 在**创建定期任务**模态框中，输入以下信息：

  1. 任务名称

  2. 描述您的任务功能的提示

  3. 批准模式

  4. 任务运行的频率（每小时、每天、每周、工作日或手动）

  5. 您想使用的模型（可选）

  6. Claude 应该在其中工作的文件夹（可选）

    1. **注意：**如果您选择一个文件夹，**需要此计算机**会打开，任务仅在您的计算机处于唤醒状态且 Claude Desktop 打开时运行。**需要此计算机**选项仅提供给启用了计算机访问权限的组织。

4. 点击“保存”将新任务添加到**定期任务**页面。

## 管理您的定期任务

要查看和管理所有定期任务，请点击左侧边栏中的“定期任务”。如果您看不到它，请转到您的定期任务（**[claude.ai/scheduled-task](https://claude.ai/scheduled-task)**）。从这里您可以：

- 查看您创建的所有定期任务

- 查看即将进行和过去的运行

- 点击进入单个任务以手动编辑说明、频率或批准模式（在网页和 Claude Desktop 中，如果您的账户有可选择的模式）

- 暂停定期任务

- 恢复暂停的任务

- 删除定期任务

- 按需运行任务