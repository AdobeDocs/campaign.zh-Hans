---
product: campaign
title: 跳转（开始点和结束点）
description: 跳转（开始点和结束点）
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: b96ebf8c-9846-44c3-bd9b-9d617e389b1c
TQID: 'https://experienceleague.adobe.com/-EMtfOTZ2xklfuPoQ9ORXe8YVOFTxYF197vrw3zT4D4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '187'
ht-degree: 9%
---
# 跳转（开始点和结束点）{#jump-start-point-and-end-point}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何对起点和终点跳转进行配对，并按数字标识它们，以便提高复杂图的可读性，尤其是具有交叉过渡的图表。

>[!ENDSHADEBOX]

**[!UICONTROL Jump]** — 类型的图形对象用于提高复杂图的可读性，尤其是具有交叉过渡的图。

跳跃是没有箭头的过渡。

它们从一个活动转到另一个活动，如以下示例所示：

![开始点跳转的工作流将较长的过渡替换为两个结束点跳转，从而提供合并和重复数据删除。](assets/s_user_segmentation_jump_sample.png)

对于每个“起点”类型的过渡，必须定位“终点”类型的过渡。

可在同一工作流中插入多个起点和终点跳转。 它们由必须在参数中输入的数字标识：

![跳转（起点）活动，标签字段和跳转编号字段设置为1。](assets/s_user_segmentation_jump_in.png)

为了提高图的可读性，您可以更改与跳转关联的图像以显示相关编号。 查看[更改活动图像](change-activity-images.md)。
