---
title: 使用Campaign和X (Twitter)
description: 了解如何将Campaign环境与X（以前称为Twitter）集成
role: User, Admin
feature: Social Marketing
level: Beginner, Intermediate
exl-id: 5523217a-b95f-4639-b941-52eb7d5a0203
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/7Vd-T9MF-QnXjdkZJe0m0Z0r5n2HL3uWC3Md2C0lZAU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: c35aa8ae-39a1-5077-a11b-97cb512e4004
    internal-label: Social Marketing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1206'
ht-degree: 2%
---
# 使用Campaign和X (Twitter) {#tw-ac-ovv}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置X开发人员帐户和应用程序、在Campaign中创建Twitter服务以及同步您的X帐户，以便您能够向关注者发布消息和发送私信。

>[!ENDSHADEBOX]

通过&#x200B;**管理社交网络（社交营销）**&#x200B;模块，您可以通过X（以前称为Twitter）与客户交互。 使用此功能可以：

* 在X上发布消息并发送DM — 使用Adobe Campaign Social Marketing发布消息。您还可以向所有关注者发送私信。

* 收集新联系人 — Adobe Campaign Social Marketing还可让您轻松获取新联系人：联系用户并询问他们是否要共享其个人资料信息。 如果他们接受，Adobe Campaign会自动恢复数据，以便您执行定向活动，并在可能的情况下实施跨渠道策略。


>[!NOTE]
>
>作为Managed Cloud Services用户，[联系Adobe](../start/campaign-faq-comprehensive.md#support)以将Campaign与X连接。必须通过专用包在您的环境中安装&#x200B;**管理社交网络（社交营销）**&#x200B;加载项，并且必须配置Twitter外部帐户。


要将Adobe Campaign配置为将推文发布到您的X帐户，请为这些帐户委派对Adobe Campaign的写入权限。 为此，您必须：

1. 创建X帐户并注册开发人员帐户。 [了解详情](#dev-account)
1. （可选）创建一个测试X帐户来发送校样。 [了解详情](#tw-test-account)
1. 创建一个X应用程序（每个X帐户一个应用程序）。 [了解详情](#create-an-app-on-twitter)
1. 为&#x200B;**[!UICONTROL Twitter]**&#x200B;创建新服务（每个X帐户一个服务）。 [了解详情](#create-tw-service)
1. 将您的X帐户与Campaign同步。 [了解详情](#synchro-tw-accounts)

## X开发人员帐户 {#dev-account}

若要开始使用此集成，您必须注册[X开发人员帐户](https://developer.twitter.com){target="_blank"}。

Campaign使用1.1版本的X API。 要使用它，您需要通过开发人员门户申请提升的访问权限。 在此页面[&#128279;](https://developer.twitter.com/en/portal/products/elevated){target="_blank"}中了解有关X提升的访问权限的更多信息。

## 在X上创建应用程序 {#create-an-app-on-twitter}

获得提升的访问权限批准后，创建一个X应用程序以使Adobe Campaign能够在您的X帐户上创建帖子。 为此请执行以下操作步骤：

1. 登录到您的X帐户。
1. 连接到[X开发人员门户](https://developer.twitter.com/en/apps){target="_blank"}。
1. Select **创建应用程序**。
1. 让X助手引导您完成该过程。
1. 要允许Adobe Campaign在您的帐户上创建帖子，请在应用程序的“用户身份验证设置”部分中编辑&#x200B;**应用程序权限**。 Select **读取、写入和直接消息**。

   ![已选择“读/写”和“直接”消息的应用权限](assets/tw-permissions.png)

1. 在&#x200B;**应用程序类型**&#x200B;部分中，选择&#x200B;**Web应用程序、自动应用程序或机器人**。 您可以将&#x200B;**回调URL**&#x200B;字段留空，并保存您的配置。

   ![选择作为机密客户端的Web应用、自动应用或机器人的应用类型](assets/tw-app-type.png)

1. 返回应用程序仪表板，选择应用程序并浏览到&#x200B;**密钥和令牌**&#x200B;选项卡。 在&#x200B;**访问令牌和密码**&#x200B;下，如果未提及&#x200B;**读取、写入和直接消息**&#x200B;权限，则必须重新生成应用的令牌和密码。 请注意，创建时必须保存所有密钥和令牌。 您将需要他们来配置您的Campaign Twitter服务。

   ![身份验证令牌显示使用读取、写入和直接消息权限创建的访问令牌和密码](assets/tw-permissions-check.png)


>[!NOTE]
>
>每个X帐户需要一个应用程序。 因此，您必须创建另一个测试应用程序以将验证发送到测试帐户。
>

## 在Campaign中创建Twitter服务 {#create-tw-service}

要将Campaign实例与X帐户关联，请创建&#x200B;**Twitter**&#x200B;服务并委派Campaign的写入权限。

>[!CAUTION]
>
>为每个X帐户创建一个&#x200B;**Twitter**&#x200B;服务。 因此，您必须创建另一个测试服务以向您的[测试帐户](#tw-test-account)发送验证。
>
>每个&#x200B;**Twitter**&#x200B;服务还必须由Adobe在您的中间源(MID)实例上创建。 请联系您的Adobe代表以配置您的环境。
>

要输入设置，您必须同时访问Adobe Campaign客户端控制台和X应用程序权限。

1. 在&#x200B;**Adobe Campaign**&#x200B;中，浏览到&#x200B;**[!UICONTROL Profiles and targets]**&#x200B;选项卡，然后选择&#x200B;**[!UICONTROL Services and Subscriptions]**&#x200B;链接
1. 创建新服务。
1. Select **[!UICONTROL Twitter]**&#x200B;类型。
1. 输入服务的标签和内部名称。

   >[!CAUTION]
   >
   >服务的&#x200B;**[!UICONTROL Internal name]**&#x200B;必须与您的X帐户完全相同。
   >

1. 默认情况下，关注者保存在&#x200B;**[!UICONTROL Visitors]**&#x200B;文件夹中。 您可以从&#x200B;**[!UICONTROL Visitor folder]**&#x200B;字段中选择其他位置。 [了解详情](../send/twitter.md#direct-tw-messages)

   ![服务新优惠可用表单，带有标签、类型电子邮件、访客文件夹和OAuth使用者及访问令牌字段](assets/tw-service-in-ac.png)

   >[!NOTE]
   >
   >默认启用&#x200B;**[!UICONTROL Synchronize subscriptions]**&#x200B;选项：此选项会自动恢复您的X关注者列表，以便您可以[向他们发送私信](../send/twitter.md#direct-tw-messages)。 同步由[专门的技术工作流](#synchro-tw-accounts)执行。

1. 从X应用中，复制&#x200B;**API密钥**&#x200B;和&#x200B;**[API密钥密钥]**&#x200B;字段的内容，并将其粘贴到Campaign **Twitter**&#x200B;服务的&#x200B;**[!UICONTROL Consumer key]**&#x200B;和&#x200B;**[!UICONTROL Consumer secret]**&#x200B;字段中。

1. 从您的X应用中，复制&#x200B;**访问令牌**&#x200B;和&#x200B;**访问令牌密码**&#x200B;字段的内容，并将其粘贴到Campaign **Twitter**&#x200B;服务的&#x200B;**[!UICONTROL Access token]**&#x200B;和&#x200B;**[!UICONTROL Access token secret]**&#x200B;字段中。

1. 在Campaign客户端控制台中，单击&#x200B;**[!UICONTROL Save]**。 您现在已向Adobe Campaign委派了写入权限。

要检查您的设置，您可以：

* 编辑您刚刚创建的&#x200B;**Twitter**&#x200B;服务。
* 浏览&#x200B;**[!UICONTROL Twitter page]**&#x200B;选项卡：应显示您的Twitter帐户。
  在Adobe Campaign控制台中，此服务的![Twitter页面选项卡显示链接的Jane Marge帐户](assets/tw-page.png)

## 同步您的X帐户 {#synchro-tw-accounts}

Campaign和X之间的同步通过专门的技术工作流进行管理。 这些工作流存储在&#x200B;**[!UICONTROL Administration > Production > Technical workflows > Managing social networks]**&#x200B;文件夹中。

它们默认将停止：当您开始使用&#x200B;**社交营销**&#x200B;模块时，必须手动启动它们。

**[!UICONTROL Synchronization of Twitter accounts]**&#x200B;技术工作流在Adobe Campaign中同步X帐户。 此工作流可恢复X关注者的列表，以便您可以向他们发送私信。 [了解详情](../send/twitter.md#direct-tw-messages)

默认情况下，此工作流于每星期四早上7:30触发。 在实施此集成时，您可以随时使用&#x200B;**[!UICONTROL Execute pending task(s) now]**&#x200B;选项启动工作流。  您还可以编辑调度程序以更改工作流触发频率。 请参阅[配置调度程序活动](../../automation/workflow/scheduler.md#configuring-scheduler-activity)以了解详情。

>[!CAUTION]
>
>要恢复X订阅者的列表，必须选中&#x200B;**[!UICONTROL Twitter account synchronization]**&#x200B;选项以查找链接到帐户的服务。 [了解详情](#create-tw-service)

跟随者存储在特定表中：访客表。 要显示X关注者列表，请浏览到&#x200B;**[!UICONTROL Profiles and Targets > Visitors]**。

对于每个关注者，Adobe Campaign都会存储以下信息：

* **[!UICONTROL Origin]**： Twitter
* **[!UICONTROL External ID]**：用户标识符
* **[!UICONTROL Username]**：用户的帐户名
* **[!UICONTROL Full name]**：用户的名称
* **[!UICONTROL Number of friends]**：关注者数
* **[!UICONTROL Checked]**：此字段指示用户是否具有已验证的Twitter帐户

完成此配置后，您可以在X帐户上创建帖子，并向关注者发送私信。 [了解详情](../send/twitter.md)

## 在X上创建测试帐户 {#tw-test-account}

除X帐户外，还创建可用于发送[Tweet校样](../send/twitter.md)的私有X帐户。 为此请执行以下操作步骤：

1. 创建新的X帐户。
1. 访问帐户&#x200B;**设置**。
1. 浏览到&#x200B;**隐私和安全**&#x200B;和&#x200B;**受众和标记**，并选中&#x200B;**保护您的帖子**&#x200B;选项。 您的帖子和其他帐户信息仅对关注您的用户可见。

![X设置受众、媒体和标记页面，已选中“保护您的帖子”选项](assets/do-not-localize/social_tw_test_page.png)

如上所述，配置您的X应用程序和Campaign服务以使其与此测试帐户配合使用。
