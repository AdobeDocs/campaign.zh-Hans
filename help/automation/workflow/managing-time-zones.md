---
product: campaign
title: 管理时区
description: 管理时区
feature: Workflows, Configuration
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: 04b7638d-55dd-4317-b605-5d618ef014ba
TQID: 'https://experienceleague.adobe.com/M8aAiSm2KJdcKX0VuqX4NCIecbOm6u6B7xCvgs4bW-c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '320'
ht-degree: 3%
---
# 管理时区{#managing-time-zones}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何选择计划活动的时区并覆盖特定活动（如数据导入）的时区，以便您可以将日期链接到其正确的时区。

>[!ENDSHADEBOX]

Adobe Campaign允许您管理同一实例所涉及的不同国家/地区之间的时间延迟。 应用的配置是在实例创建期间配置的。

在工作流中，您可以调整活动执行计划，并将特定时区链接到活动或整个工作流。 此配置在导入文件时或投放计划的框架内可能很有用。

## 执行计划 {#execution-scheduling}

您可以使用调度程序来调度任务的执行（请参阅[调度程序](scheduler.md)）。 您还可以使用提供此功能的活动中提供的计划选项。 这些活动提供&#x200B;**[!UICONTROL Schedule]**&#x200B;选项卡： **[!UICONTROL File collector]**、**[!UICONTROL File transfer]**、**[!UICONTROL Web download]**、**[!UICONTROL Email reception]**&#x200B;和&#x200B;**[!UICONTROL SMS]**&#x200B;等。

对于所有计划任务（即具有计划选项的所有活动），您可以选择要应用的时区。 通过相关活动的&#x200B;**[!UICONTROL Advanced]**&#x200B;选项卡选择时区：

![计划程序高级选项卡，打开时区下拉列表，列出默认、服务器、操作员和数据库时区。](assets/wf-timezone-in-a-box.png)

可能的值包括：

* 服务器时区

  使用Adobe Campaign应用程序服务器的时区。

* 用户时区

  使用执行工作流的Adobe Campaign运算符的时区。

* 数据库时区

  使用所用数据库服务器的时区。

* 特定时区

  使用所选时区。

如果选择&#x200B;**[!UICONTROL By default]**&#x200B;值，则会应用工作流的时区，否则，将应用应用程序服务器的时区。

## 将时区链接到活动 {#linking-a-time-zone-to-an-activity}

工作流活动的&#x200B;**[!UICONTROL Advanced]**&#x200B;选项卡允许您选择其时区。 尽管大多数时候，工作流的时区已经足够，但是对于特定活动（例如数据导入），可能有必要现在反复地让时区过载以便将日期链接到其正确的时区。
