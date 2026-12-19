# Claude Motion 入门指南

Claude Motion 将您的内容转化为短动画，例如全员大会的讲解视频、董事会演示的动画图表，或客户入职的产品演练。本指南涵盖创建动画、编辑动画以及导出或分享动画的内容。

Claude Motion 适用于 Team 和 Enterprise 计划。在 Team 计划上默认启用。在 Enterprise 计划上，从 2027 年 1 月 6 日起默认启用，包括具有 **Artifacts** 功能的自定义角色用户。对于具有 HIPAA 就绪配置、组织范围内零数据保留 (ZDR) 或客户管理的加密密钥 (CMEK) 的组织，默认不启用。如果所有者在 2027 年 1 月 6 日之前在 **[Organization settings > Artifacts](https://claude.ai/admin-settings/artifacts)** 中启用或禁用了它，或在关于此更改的通知中选择了 “保持禁用”，该设置将保持不变。

## Claude Motion 的工作原理

动画是由 Motion 模板创建的工件。Claude 根据您的提示将其构建为代码，该代码为其中的文本、图表、形状和图像设置动画，并像短视频一样播放。

Claude Motion 不使用视频生成模型，因此不会创建逼真的素材或人物。由于每个动画都是代码，您可以更改一个细节（如单词、数字或时序），其余部分保持不变。

您创建的每个动画都保存在 **Artifacts** 标签中。详细了解 **[工件及其使用方法](https://support.claude.com/en/articles/17153992)**。

## 创建动画

### 从聊天中创建

在任何聊天中向 Claude 请求动画。例如：

- “将本季度报告转化为 30 秒的全员大会讲解视频。”

- “制作我们的定价计划对比动画，用于销售启动会。”

- “为新客户制作一个简短的设置步骤演练。”

您也可以在消息框中选择 “Output”，然后选择 “Motion”。

### 从 Artifacts 标签创建

1. 转到 **Artifacts** 标签。

2. 选择 Motion 模板。

3. 描述您想要的动画。

### 获得更好效果的提示

说明谁将观看、在哪里播放以及大致时长。附加您希望 Claude 使用的报告、数据或图像，以便动画由您自己的内容构建。

## 编辑您的动画

- **询问 Claude：**在聊天中请求更改，例如 “减慢第二个场景” 或 “将 Q3 数字改为 18%。”

- **直接编辑：**在编辑器中自己调整动画。

## 音乐和声音

Claude 可以为动画添加背景音乐和音效。它们由代码合成，不使用样本、循环或第三方录音。Claude Motion 不提供许可的音频轨道，您也无法上传音频文件。

如果您添加或录制的视频有声音，动画会保留该声音。仅添加您有权使用的视频。如果添加的视频有音乐，编辑器会标记它，以便您可以将其静音。

Claude 也可以为动画配音。语音是 AI 生成的。导出的视频包含语音，但欧盟和欧洲经济区除外。在韩国，导出的视频还会显示 “AI 生成的语音” 标签。您使用 “Send to” 分享的视频不包含语音。如果将省略语音，Motion 会在您导出或发送前告知您。

要省略音乐和音效，请询问 Claude 或将动画导出为 GIF。导出后，您可以在视频编辑器中添加自己的音轨。

## 添加您自己的视频或照片

您需要对动画具有编辑权限。您可以在网络、Claude Desktop 和 Claude for iOS 中添加视频。

1. 在动画下方的工具栏中点击 “Add video or photo”，然后点击 “Video”。您也可以将文件拖到动画上。

2. 选择您想要的部分。

3. 点击 “Add”。

视频成为一个场景并保留其声音。您可以在时间线上修剪或分割它。在那里修剪会隐藏其余部分，但不会删除它。要添加照片，请改为点击 “Image”。JPEG、PNG 和其他常见格式都可以使用。

要添加字幕，请在 “What's said” 下输入文字，或使用 SRT 或 VTT 文件。要稍后添加，请在时间线上选择 **Captions** 行，然后点击 “Type captions” 或 “Caption with Claude”。Claude 会转录所说的内容，请检查文字。“Caption with Claude” 适用于您可以编辑且不是公开的组织动画。它不适用于具有 HIPAA 就绪配置、客户管理的加密密钥 (CMEK)、零数据保留 (ZDR) 或 K-12 条款的组织。

您可以使用 MP4、MOV 和 WebM 文件，具体取决于您的浏览器。您可以从每个视频添加最多 60 秒，向动画添加最多 12 个视频，动画可以长达 5 分钟。仅上传您选择的部分，作为较小的副本。任何可以打开动画的人都可以看到视频，因此仅添加您有权使用的视频。要从动画中删除视频，请选择其场景并点击 “Remove video”。

Claude 可以修剪、添加字幕和排列您的视频。它的设计目的是不改变真人的外观或声音，除了去除背景噪音。

## 录制您的屏幕、摄像头和麦克风

您需要对动画具有编辑权限。

1. 点击 “Add video or photo”，然后选择 “Record video”。

2. 选择您的屏幕、摄像头或两者，可以有或没有麦克风。要模糊您身后的内容，请在录制前在 **Camera** 下打开 **Background blur**。

3. 点击 “Record”。

4. 停止时，观看录制并点击 “Add to artifact”。

录制成为一个场景。屏幕和摄像头都打开时，您的脸会显示在一个圆形或方形中，您可以移动、调整大小或隐藏。录制可以填充动画中剩余的时间，最长 5 分钟。

要自己为动画配音，请点击播放按钮旁的麦克风（“Record voiceover”）。动画在您说话时播放。完成后点击 “Stop recording”。要从脚本中阅读，请在工具栏的 **More** 菜单中点击 “Write script” 或要求 Claude 编写一个，然后点击 “Record yourself”。您的声音包含在导出中。

**重要提示：**任何可以打开动画的人都可以看到录制，因此请获得您录制的任何人的许可。隐藏您的脸不会将其从保存的视频中删除。要从动画中删除录制，请选择其场景并点击 “Remove recording”。

您可以在 Chrome、Edge、Firefox 和 Safari 中录制。在 Claude Desktop 中，您可以录制摄像头和麦克风，但不能录制屏幕。Claude Mobile 中不提供录制功能。它也不适用于具有 HIPAA 就绪配置、CMEK、ZDR 或 K-12 条款的组织，或 Claude for Government。

字幕会自动添加。要跳过它们，请在添加录制前关闭 “Add captions”。

## 导出和分享

要下载动画，请点击 “Share”，转到 “Export”，然后选择 MP4 或 GIF。您可以导出整个动画或一个场景。对于具有透明背景的动画，您也可以选择 MOV。动画默认为私密。要分享一个，请打开它并点击 “Share”。详细了解 **[分享工件](https://support.claude.com/en/articles/9547008)**。

## 使用情况

Claude Motion 计入您的计划使用限制，就像您与 Claude 的其他工作一样。更长或更复杂的动画比典型消息使用更多的限制。详细了解 **[使用情况和长度限制如何工作](https://support.claude.com/en/articles/11647753)**。

## 为您的组织启用 Claude Motion

本部分适用于 Team 和 Enterprise 计划上的所有者和主要所有者。

所有者在 **[Organization settings > Artifacts](https://claude.ai/admin-settings/artifacts)** 中启用或禁用 Claude Motion。在 Team 计划上默认启用，对于大多数 Enterprise 组织从 2027 年 1 月 6 日起默认启用，包括具有 **Artifacts** 功能的自定义角色用户。在 Enterprise 计划上，所有者也可以使用自定义角色将其限制为特定组。详细了解 **[Team 和 Enterprise 计划的 Artifacts 管理员指南](https://support.claude.com/en/articles/16994751)**。