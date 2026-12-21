---
title: 使用Campaign和Adobe Target
description: 了解如何使用Campaign和Adobe Target
feature: Target Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 891a9a87-f3a4-405a-87ed-a7703be90a67
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/d5k2eJVXkyK0buudvJfqokZ5q9dPJhcDyiNcKImz-KE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1285'
ht-degree: 0%
---
# 使用Campaign和Adobe Target

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何从Adobe Target插入动态图像、创建重定向选件和受众以及构建体验定位活动，以便在收件人打开电子邮件时显示内容的动态版本。

>[!ENDSHADEBOX]

连接Campaign和Target以在Adobe Campaign电子邮件投放中包含来自Adobe Target的选件。

此集成可帮助您实施如下用例：当收件人打开通过Adobe Campaign发送的电子邮件时，您可通过调用Adobe Target来显示内容的动态版本。 此动态版本根据创建电子邮件时预先指定的规则进行计算。

>[!NOTE]
>* 该集成仅支持静态图像。 其他类型的内容无法个性化。
>
>* 作为托管Cloud Services用户，[联系Adobe](../start/campaign-faq-comprehensive.md#support)以通过Campaign实施Experience Cloud触发器。

Adobe Target可以使用以下类型的数据：

* Adobe Campaign数据库中的数据
* 在Adobe Target中，仅当使用的数据不受法律限制时，才会链接到访客ID的区段
* Adobe Target数据：用户代理、IP地址、地理本地化数据

## 插入动态内容

在下面的示例中，您将了解如何将Adobe Target中的&#x200B;**动态选件**&#x200B;集成到Adobe Campaign电子邮件中。

我们希望创建一个包含图像且图像会根据收件人所在国家/地区动态更改的消息。 数据随每个mbox请求一起发送，具体取决于访客的IP地址。

在此电子邮件中，我们希望其中一个图像能够根据以下用户体验动态变化：

* 该电子邮件在法国开立。
* 此电子邮件在美国开立。
* 如果这些条件都不适用，则会显示默认图像。

![按受众列出的电子邮件变体：默认显示一架飞机，法国埃菲尔铁塔，美国自由女神像](assets/target_4.png)

需要在Adobe Campaign和Adobe Target中实现以下步骤：

1. [在电子邮件中插入动态选件](#inserting-dynamic-offer)
1. [创建重定向选件](#create-redirect-offers)
1. [创建受众](#audiences-target)
1. [创建体验定位活动](#creating-targeting-activity)
1. [预览和发送消息](#preview-send-email)

### 在电子邮件中插入动态选件 {#inserting-dynamic-offer}

在Adobe Campaign中，定义电子邮件的目标和内容。 您可以从Adobe Target插入动态图像。

为此，请指定默认图像的URL、位置名称以及要传输到Adobe Target的字段。

在Adobe Campaign中，可通过两种方式将动态图像从Target插入到电子邮件中：

* 如果您使用的是数字内容编辑器，请选择现有图像，然后从工具栏中选择&#x200B;**[!UICONTROL Insert]** > **[!UICONTROL Dynamic image served by Adobe Target]**。

  ![在“图像”工具栏菜单中选择了Adobe Target提供的动态图像的数字内容编辑器](assets/target_5.png)

* 如果您使用的是标准编辑器，请将光标放在要插入图像的位置，然后从个性化下拉菜单中选择&#x200B;**[!UICONTROL Include]** > **[!UICONTROL Dynamic image served by Adobe Target...]**。

  ![在个性化菜单中选择包含Adobe Target提供的动态图像的标准编辑器](assets/target_12.png)

然后，您可以定义图像参数：

* **[!UICONTROL Default image]**&#x200B;的URL是在任何条件都不满足时将显示的图像。 您还可以从Assets库中选择图像。
* **[!UICONTROL Target location]**&#x200B;是动态选件位置的名称。 您必须在Adobe Target活动中选择此位置。
* 通过&#x200B;**[!UICONTROL Landing Page]**，您可以将默认图像重定向到默认登陆页面。 此URL仅在最终电子邮件中显示默认图像时适用。 它是可选的。
* **[!UICONTROL Additional decision parameters]**&#x200B;定义Adobe Target区段中定义的字段与Adobe Campaign字段之间的映射。 使用的Adobe Campaign字段必须在rawbox中指定。 在我们的示例中，我们添加了“国家/地区”字段。

如果您在Adobe Target的设置中使用企业权限，请在此字段中添加相应的资产。 请参阅[Adobe Target文档](https://experienceleague.adobe.com/en/docs/target/using/administer/manage-users/enterprise/properties-overview#administer){target="_blank"}以了解有关Target企业权限的更多信息。

![插入由Adobe Target对话框提供的包含默认图像、目标位置、登录页和决策参数的图像](assets/target_13.png)

### 创建重定向选件 {#create-redirect-offers}

在Adobe Target中，您可以创建选件的其他版本。 根据每个用户体验，可以创建重定向选件，您可以指定要显示的图像。

在我们的示例中，我们需要两个重定向选件，第三个选件（默认选件）将在Adobe Campaign中定义。

1. 要在Target Standard中创建新重定向选件，请在&#x200B;**[!UICONTROL Content]**&#x200B;选项卡中单击&#x200B;**[!UICONTROL Code offers]**。

1. 单击 **[!UICONTROL Create]**，然后单击 **[!UICONTROL Redirect Offer]**。

   ![Adobe Target的“选件”选项卡，代码选件，打开“创建”菜单并突出显示“重定向选件”](assets/target_9.png)

1. 输入选件的名称和图像的URL。

   ![Adobe Target创建重定向选件表单，其中“名称”字段设置为“法语”受众，重定向URL字段设置为](assets/target_6.png)

1. 对其余重定向选件执行相同的过程。 有关详细信息，请参阅此[Adobe Target文档](https://experienceleague.adobe.com/docs/target/using/experiences/offers/offer-redirect.html?lang=zh-Hans#experiences){target="_blank"}。

### 创建受众 {#audiences-target}

在Adobe Target中，您需要创建两个受众，对于要交付的不同内容，访问您的选件的用户将分类到该两个受众中。 为每个受众添加规则以定义能够查看选件的人员。

1. 要在Target中创建新受众，请在&#x200B;**[!UICONTROL Audiences]**&#x200B;选项卡中单击&#x200B;**[!UICONTROL Create Audience]**。

   突出显示“创建受众”按钮的![Adobe Target“受众”选项卡](assets/audiences_1.png)

1. 向受众添加名称。

   ![使用“受众名称”字段和“添加规则”按钮的“Adobe Target新建受众”对话框](assets/audiences_2.png)

1. 单击&#x200B;**[!UICONTROL Add a rule]**&#x200B;并选择类别。 规则使用特定标准来定位访客。 您可以通过添加条件或其他类别中创建新规则来优化规则。

1. 对其余受众执行相同的过程。

### 创建体验定位活动 {#creating-targeting-activity}

在Adobe Target中，我们需要创建体验定位活动，定义各种体验，并将它们与相应的选件相关联。

首先，您需要定义受众：

1. 要创建体验定位活动，请从&#x200B;**[!UICONTROL Activities]**&#x200B;选项卡中单击&#x200B;**[!UICONTROL Create Activity]**，然后单击&#x200B;**[!UICONTROL Experience Targeting]**。

   打开“创建活动”菜单并突出显示“体验定位”时，![Adobe Target“活动”选项卡](assets/target_10.png)

1. Select **[!UICONTROL Form]**&#x200B;作为&#x200B;**[!UICONTROL Experience Composer]**。

1. 通过单击&#x200B;**[!UICONTROL Change audience]**&#x200B;按钮选择受众。

   ![在“所有访客”受众菜单中选择了“更改受众”的新活动体验步骤](assets/target_10_2.png)

1. Select受众是在上述步骤中创建的受众。

   ![“选择受众”对话框列出包含所有访客和其他受众的受众库](assets/target_10_3.png)

1. 通过单击&#x200B;**[!UICONTROL Add Experience Targeting]**&#x200B;创建其他体验。

然后，为每个受众添加内容：

1. Select是您在Adobe Campaign中插入动态选件时选择的位置名称。

   在Select位置列表![&#128279;](assets/target_15.png)中选择了v_rawbox位置的体验定位活动

1. 单击下拉按钮并选择&#x200B;**[!UICONTROL Change Redirect Offer]**。

   突出显示更改重定向选件的活动的![内容菜单](assets/target_content.png)

1. Select您之前创建的重定向选件。

   ![Select重定向选件对话框，其中包含选定的法国受众选件和“保存”按钮](assets/target_content_2.png)

1. 对第二个体验执行相同的步骤。

**[!UICONTROL Target]**&#x200B;窗口汇总了您的活动。 如有必要，您可以添加其他体验。

![Target步骤通过添加体验将法国受众列为体验A，将美国受众列为体验B](assets/target_experience.png)

**[!UICONTROL Goal & Settings]**&#x200B;窗口允许您通过设置优先级、目标或持续时间来个性化活动。

**[!UICONTROL Reporting Settings]**&#x200B;部分允许您选择操作并编辑将决定何时实现目标的参数。

![目标量度设置为“转化”的目标和设置步骤，并已查看v6_rawbox的mbox](assets/target_experience_2.png)

## 预览和发送消息 {#preview-send-email}

在Adobe Campaign中，您现在可以预览电子邮件并测试其针对不同收件人的呈现方式。

您会注意到图像会根据创建的不同体验而发生更改。

您现在可以发送包含Target动态选件的电子邮件。

![Marie Dupont的电子邮件预览，显示Adobe Target为法国受众提供的埃菲尔铁塔图像](assets/target_20.png)
