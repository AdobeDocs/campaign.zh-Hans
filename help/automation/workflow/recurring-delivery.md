---
product: campaign
title: 定期投放
description: 了解有关定期投放工作流活动的更多信息
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 27308b0d-cbfc-4bc6-9061-d771ceac95fd
TQID: 'https://experienceleague.adobe.com/EuZFMSHKtsfYexPt3-HS0RJHnmxCQX-Pf8qUy-DlBu0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '333'
ht-degree: 9%
---
# 定期投放{#recurring-delivery}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何从投放模板配置循环投放活动，了解每次执行时都会创建一个新的投放实例，并取消活动或停止工作流以避免进一步创建实例。

>[!ENDSHADEBOX]

**[!UICONTROL Recurring delivery]**&#x200B;活动允许您配置特定于营销活动的投放模板发生次数。

视频链接的![播放按钮图标。](assets/do-not-localize/how-to-video.png) [在视频中发现此功能](#recurring-delivery-video)

此活动只能通过营销策划中的&#x200B;**[!UICONTROL Targeting and workflows]**&#x200B;选项卡进行。

操作步骤：

1. Select活动将基于的投放模板。

   ![传递窗口，其传递模板下拉列表已打开，且已选择电子邮件传递（邮件）。](assets/recurring_delivery_001.png)

1. 配置投放模板。

此活动的配置过程与根据可用选项创建投放模板的过程类似。

有关正在使用的此活动的示例，请参阅此[部分](send-a-birthday-email.md#creating-a-recurring-delivery-in-a-targeting-workflow)。

## 如何设置循环投放

每次执行&#x200B;**循环投放**&#x200B;时，都会创建一个新的投放实例。 例如，如果工作流计划每周运行一次，那么一年后将产生 52 次投放。 这也意味着广义日志和跟踪日志将按每个投放实例进行分隔。

![循环投放](assets/delivery_recurring.jpg)

如果要停止运行定期投放，则应完全取消活动或停止执行活动的工作流。 从Campaign仪表板停止投放仅停止投放发生：每次执行工作流时，将继续创建定期投放的下一个实例。

>[!NOTE]
>
>无法从&#x200B;**[!UICONTROL Recurring delivery]**&#x200B;类型活动发送验证。
> 
>要通过营销活动工作流直接创建投放，请使用预配置的渠道特定活动（例如&#x200B;**[!UICONTROL Email delivery]**）。

## 教程视频(#recurring-delivery-video)

此视频介绍如何配置循环投放和调度程序活动。

>[!VIDEO](https://video.tv.adobe.com/v/27510?captions=chi_hans&quality=12)

[此处](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=zh-Hans){target="_blank"}提供了其他Campaign操作方法视频。
