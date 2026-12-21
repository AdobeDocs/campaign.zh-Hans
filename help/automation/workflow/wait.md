---
product: campaign
title: 等待
description: 了解有关等待工作流活动的更多信息
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: a9bcb214-5c87-4b26-804a-22b868905022
TQID: 'https://experienceleague.adobe.com/pCmFiYzA61DTXdDZCO14diygPbfuvZkXIbKVgbtXmQQ'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '241'
ht-degree: 0%
---
# 等待{#wait}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将“等待”活动延迟设置为几秒到几个月，并以您选择的单位输入持续时间，而不会阻止其他任务的执行。

>[!ENDSHADEBOX]

**等待**&#x200B;活动在几秒到几个月之间的任何时间延迟后激活其过渡。 等待任务不会阻止执行其他任务；当此任务处于挂起状态时，工作流可以并行执行任务。

您可以使用编辑器输入标签和等待时间，如以下示例所示：

![标签为Wait 90s且持续时间为1分钟30s的Wait活动编辑器。](assets/edit_wait.png)

在&#x200B;**[!UICONTROL Duration]**&#x200B;字段中，该值可以按您选择的单位表示：（根据操作员的区域设置）：

* 如果未指定区域设置：**s**&#x200B;代表秒数，**m**&#x200B;代表分钟数，**h**&#x200B;代表小时数，**d**&#x200B;代表天数，**y**&#x200B;代表年数。 审批时，该值将自动转换为最易读的单位。

  默认单位为天(**d**)。

* 例如，如果将区域设置设置为“Français”，则&#x200B;**s**&#x200B;表示秒，**mn**&#x200B;表示分钟，**h**&#x200B;表示小时，**j**&#x200B;表示天，**m**&#x200B;表示月，**a**&#x200B;表示年。 在批准时，该值将自动转换为最可读的单位，如上例中的&#x200B;**90s**&#x200B;转换为&#x200B;**1mn 30s**。

  默认单位为天(**d**)。
