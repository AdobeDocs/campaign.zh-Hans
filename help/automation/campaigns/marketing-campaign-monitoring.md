---
product: campaign
title: 监测营销活动
description: 监测营销活动
feature: Campaigns, Monitoring
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 13a7432e-6216-4a5c-84fc-bc374b5af5ee
TQID: 'https://experienceleague.adobe.com/96SuNvSZyqXD28xrgaNdt4K-SqXZqaGJPweMRFL4Suo'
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
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '308'
ht-degree: 1%
---
# 监测营销活动 {#monitor-marketing-campaigns}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用“跟踪”选项卡和投放列表，以便查看所有作业及其状态并访问关键指示符，例如状态和已定向的收件人数。

>[!ENDSHADEBOX]

## 跟踪活动 {#tracking-a-campaign}

对于每个营销活动，**[!UICONTROL Tracking]**&#x200B;选项卡允许您查看所有作业及其状态。

可通过此子选项卡访问以下信息：

* **[!UICONTROL Audit]**&#x200B;子选项卡显示活动日志。 它包含在Campaign上执行的作业：工作流创建或启动、批准、提取、库存管理等。

  ![活动编辑选项卡，审核部分，日志子选项卡，列出活动日志消息和日志类型](assets/campaign-audit-tab.png)

* **[!UICONTROL Deliveries]**&#x200B;子选项卡包含营销活动的所有投放。 可以从此视图中编辑它们。 为此，请选择投放并单击&#x200B;**[!UICONTROL Detail]**&#x200B;图标。

  ![营销活动审核部分，投放子选项卡列表渠道、状态、定位状态和内容状态](assets/campaign-delivery-tab.png)

* **[!UICONTROL Approvals]**&#x200B;子选项卡包含营销活动的所有批准流程。 您可以检查详细信息和注释

* 为生成服务提供商的消息而创建的工作流显示在&#x200B;**[!UICONTROL Jobs on service providers]**&#x200B;子选项卡中。 单击&#x200B;**[!UICONTROL Detail]**&#x200B;图标以显示选定的工作流。

## 跟踪投放 {#delivery-tracking}

可通过营销活动节点的&#x200B;**[!UICONTROL Deliveries]**&#x200B;链接访问投放列表。

![主页上的投放列表，带有状态筛选器下拉列表“正在编辑”、“进行中”和“已完成”](assets/filter-deliveries-from-homepage.png)

对于每个投放，此列表可让您访问关键指标：状态、已定向的收件人数量、关联的营销活动等。

要检查投放的状态，请编辑该投放并查看其功能板和选项卡。

<!--
>[!NOTE]
>
>Information concerning delivery details is available in [this section](../../delivery/using/about-message-tracking.md) section.
-->

## 跟踪执行 {#execution-tracking}

您可以通过单击&#x200B;**[!UICONTROL Deliveries]**&#x200B;来检查投放的状态，通过Adobe Campaign主页可访问该设置。

有关在营销活动中执行的流程的详细信息，会收集在该营销活动的&#x200B;**[!UICONTROL Edit > Audit]**&#x200B;选项卡中。 您可以在营销活动中查看投放列表。 [了解详情](#tracking-a-campaign)。
