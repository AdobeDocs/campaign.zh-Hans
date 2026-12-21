---
product: campaign
title: 模拟范围
description: 模拟范围
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: simulating-offers
exl-id: 4f6b3de2-3fdf-441d-925d-476e20e75c6f
TQID: 'https://experienceleague.adobe.com/mZ618bV3lzbXS09MXBXJxM5RizvMWl6lEgw0Bwb2bGI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '301'
ht-degree: 1%
---
# 模拟范围{#simulation-scope}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在“范围”选项卡中设置强制设置，并在“计算”选项卡中添加报告轴，以便增强模拟分析。

>[!ENDSHADEBOX]

## 范围的定义 {#definition-of-the-scope}

打开&#x200B;**[!UICONTROL Scope]**&#x200B;选项卡以选择您的设置。

以下项目为必备项：

* 环境或选件类别。
* 优惠空间。
* 联系日期。 在联系日期不符合条件的优惠不会考虑在内。
* 目标人群。

  如果您没有在目标上配置过滤器，则将考虑整个收件人表。

* 每个目标要模拟的建议数。

  收件人将收到这么多建议。 例如，如果您输入5，则每个收件人将收到最多5个优惠建议。

  ![包含联系日期、建议数和文件夹最佳旅行者目标查询的“模拟范围”选项卡](assets/offer_simulation_009.png)

要优化模拟要考虑的优惠，您可以添加一个或多个主题（在类别中预先指定）。

您还可以选择对所有选件或仅在线选件进行模拟。 某些筛选器允许您根据需要更改选择。

>[!NOTE]
>
>必须指定联系日期。 这使交互引擎可以对所选环境或类别中的优惠进行排序。 如果未配置日期，则模拟将引发错误。

## 添加报告轴 {#adding-reporting-axes}

您可以通过&#x200B;**[!UICONTROL Calculations]**&#x200B;选项卡在目标上添加报告轴或选件本身来增强模拟分析。

为此，请单击&#x200B;**[!UICONTROL Add]**&#x200B;按钮并选择相应的字段。 轴将用于计算模拟，并显示在分析报告中。 有关详细信息，请参阅[模拟跟踪](simulation-tracking.md)。

![计算选项卡，Select表达式对话框选择结束日期以添加优惠报表轴](assets/offer_simulation_011.png)
