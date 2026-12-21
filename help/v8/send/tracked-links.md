---
title: 配置跟踪的链接
description: 了解如何在投放中配置跟踪链接
feature: Monitoring
role: User, Developer
level: Beginner
exl-id: ed88e1d6-c0d5-4a85-9f3e-be670f4bcc10
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VeDV3OsmWKOlAGNhUiDb5uDmjX0lXWa1RnA3KHm6F-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '654'
ht-degree: 5%
---
# 配置跟踪的链接 {#how-to-configure-tracked-links}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何显示URL、设置每个链接的跟踪模式和类别，以及如何用分隔符将URL括起来，以便您可以跟踪收件人行为并避免链接损坏。

>[!ENDSHADEBOX]

对于每次投放，您可以跟踪邮件是否收到，以及邮件内容中插入的链接是否被点击。 这样即可在目标投放行动实施后，跟踪收件人的行为。

>[!NOTE]
>
>电子邮件内容中包含个性化的链接需要跟踪特定语法。 了解如何在电子邮件中添加可个性化并支持在[跟踪个性化链接](personalized-links.md)中跟踪的链接。

默认启用消息跟踪。 要个性化URL的跟踪方式，请执行以下步骤：

1. 在消息内容下方的投放助理的下部Select **[!UICONTROL Display URLs]**&#x200B;选项。

   ![尚未选择内容下方具有“显示URL”选项的HTML内容投放](assets/s_ncs_user_email_del_display_urls.png)

   从跟踪的URL列表中选择URL时，交付内容中将高亮显示该URL — 镜像页面中的链接和默认提供的退订链接除外。

   ![跟踪的URL列表，其中具有在投放内容中突出显示的选定URL及其匹配链接](assets/s_ncs_user_email_del_show_urls.png)

1. 对于消息的每个URL，选择是否激活跟踪。

   >[!IMPORTANT]
   >
   >当链接的URL用作标签时，建议停用跟踪以避免因网络钓鱼而被拒绝的风险。
   >
   >例如，如果将www.adobe.com URL插入到消息中并在其上激活跟踪，则超文本链接的内容将被修改为https://nlt.adobe.net/r/?id=xxxxxx。 这意味着收件人消息客户端可能会将其视为欺诈行为。

1. 如果需要，请更改跟踪标签，双击该标签并输入一个新标签。

   >[!NOTE]
   >
   >可修改跟踪的URL和标签的标签以简化跟踪投放时信息的读取。 计算点击计数时，会将两个具有相同名称的URL或两个标签添加到一起。

1. 如果需要，请更改跟踪模式，在&#x200B;**[!UICONTROL Tracking]**&#x200B;列中选择与目标链接匹配的新模式，如下所示：

   ![跟踪列下拉列表，其中列出了URL从“已启用”页面到“镜像”页面的跟踪模式](assets/s_ncs_user_select_tracking_mode.png)

   对于每个单独的URL，您可以将跟踪模式设置为以下值之一：

   * **[!UICONTROL Enabled]**：在此URL上激活跟踪。
   * **[!UICONTROL Not tracked]**：停用此URL上的跟踪。
   * **[!UICONTROL Always enabled]**：始终激活此URL的跟踪。 保存此信息，以便下次如果URL再次出现在将来的消息内容中，则会自动激活其跟踪。
   * **[!UICONTROL Never tracked]**：从不激活此URL的跟踪。 保存此信息，以便下次如果URL再次出现在将来的消息中，其跟踪将自动停用。
   * **[!UICONTROL Opt-out]**：将此URL视为选择退出或退订URL。
   * **[!UICONTROL Mirror page]**：将此URL视为镜像页面URL。

1. 此外，您还可以在&#x200B;**[!UICONTROL Category]**&#x200B;列的下拉列表中选择每个跟踪URL的类别。 这些类别可以显示在报表中，例如在&#x200B;**[!UICONTROL URLs and click streams]**&#x200B;报表中（请参阅[URL和点击流](../reporting/delivery-reports.md#urls-and-click-streams)）。 类别在特定枚举中定义： **[!UICONTROL urlCategory]**。 了解有关如何使用[管理枚举](../config/enumerations.md)中的枚举的详细信息。

## URL分隔符的最佳实践 {#url-delimiters}

我们强烈建议您在应用跟踪公式之前，将URL用分隔符包含在&#x200B;**[!UICONTROL Text content]**&#x200B;选项卡中。 Adobe Campaign会使用您在此选项卡中输入的URL分隔符来标识字符串中的URL。 您可以使用以下分隔符对：

* 圆括号( )
* 括号[ ]
* 大括号{ }

在此示例中，URL https://www.adobe.com/cn后跟一个分号。 收件人电子邮件客户端可能会将分号解释为URL的一部分。 因此，链接可能会断开。 要避免出现此问题，您可以通过以下方式之一以分隔符括住URL：

* (https://www.adobe.com/cn)；
* [https://www.adobe.com/cn]；
* {https://www.adobe.com/cn}；
