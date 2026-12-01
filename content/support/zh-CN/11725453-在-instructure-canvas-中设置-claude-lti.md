# 在 Instructure Canvas 中设置 Claude LTI

本文提供了有关如何在 Canvas LMS 中启用 Claude LTI 集成的信息。这些步骤适用于 Claude for Education 管理员和学习管理系统 (LMS) 管理员。

## 在 Canvas 中创建 Claude LTI 开发者密钥

1. 在 Canvas 中，以管理员身份登录并导航到 **Admin -> Developer Keys**。

2. 点击 “+ Developer Key” 然后点击 “+ LTI Key”。

3. 输入以下内容：

  1. **Key Name:** Claude LTI

  2. **Description:** 为 Canvas LTI 1.3 应用输入简短描述

  3. **Redirect URIs:** <https://claude.ai/lti/launch>

  4. **Title:** Claude LTI

  5. **Target Link URI:** <https://claude.ai/lti/launch>

  6. **OpenID Connect Initiation Url:** <https://claude.ai/api/lti/login>

  7. **JWK method:** <https://claude.ai/api/lti/keys>

4. 在 **Additional Settings** 下，将 Privacy Level 切换为 **Public**。

5. 在 **Placements** 下，我们建议删除默认选项并添加 “Course Navigation” 和 “Assignment Edit” 作为选项。

6. 点击 “Save”。

7. 将状态切换为 **On**。

## 将 Claude LTI 安装为应用

1. 在 Canvas 中，转到 Admin -> Settings -> Apps。

2. 点击 “View App Configurations” 然后选择 “+ App”。

3. 选择 **Configuration Type** “By Client ID”。

4. 输入为开发者密钥生成的客户端 ID（来自“在 Canvas 中创建 Claude LTI 开发者密钥”中的第 6 步）。

5. 点击 “Install” 并刷新课程页面。

![](https://downloads.intercomcdn.com/i/o/lupk8zyo/1611422430/c8e0875feac1f2c7cb033be74fc9/AD_4nXfLU_bui3EXcCjQ0qm70HD97neqjGayKeDer_t76utlci8gZSUjYRhw6ZSOlDdqSEcwXBzd_shAh7pQEJ-8OoE0O21DM5coOgxmO_WD5hlwiuwtS2iYXcTavhIRyQT5zKFWvfn3NA?expires=1796191200&amp;signature=2d01cac213704143ff082622d19c4e755533de03dc2c32d57597295ba3dd0557&amp;req=dSYmF818n4VcWfMW3nq%2BgYPmtaeXgcQCatZcp%2FHT0s9GA9JTQAEIIjfpdk9Z%0ABmjwCwLaxlu%2FU37I%2FUBKdEoITPw%3D%0A)

## 在 Claude for Education 组织设置中启用 Claude LTI 集成

1. 在 Claude for Education 中，以管理员身份登录。

2. 导航到 **[Organization settings > Connectors](https://claude.ai/admin-settings/connectors)**。

3. 找到 **Canvas** 并点击 “Enable”。

4. 在弹出的设置模态框中，输入所需信息以启用集成

  1. **Canvas Domain**

  2. **Client ID**（在 Canvas Admin -> Developer Keys 中找到）

  3. **Deployment ID**（在 Canvas Admin -> Settings -> Apps -> View App Configurations -> Claude LTI Settings Button -> Deployment ID 中找到）

5. 点击 “Save Changes”。集成现在应显示为已启用。

## 问题

如果您对 Claude for Education 计划账户或 Claude LTI 有任何疑问，我们建议您联系您所在大学的管理员。