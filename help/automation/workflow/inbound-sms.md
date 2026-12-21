---
product: campaign
title: 入站短信
description: 了解有关入站短信工作流活动的更多信息
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2c12c45b-4429-4e60-bc96-ff70a95d4c9e
TQID: 'https://experienceleague.adobe.com/ZZcWkqyokq5qWLAHGLW7TNJimNc5a9MUEQkSr0fgKgc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '180'
ht-degree: 3%
---
# 入站短信{#inbound-sms}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何为SMS路由选择外部帐户并设置脚本、计划和过期选项卡，以便您可以从外部帐户下载和处理文本消息。

>[!ENDSHADEBOX]

**入站SMS**&#x200B;活动允许您从外部帐户下载和处理短信。

## 属性 {#properties}

![包含外部帐户字段、要处理链接的筛选消息和脚本区域的入站SMS活动。](assets/sms_rec_edit.png)

**入站SMS**&#x200B;活动的第一个选项卡允许您输入SMS消息的路由参数，并输入接收每条消息时要执行的脚本。 第二个选项卡用于为活动分配计划，第三个选项卡用于定义活动的到期条件。

1. **[!UICONTROL SMS routing]**： Select用于短信恢复的外部帐户。 通过树的&#x200B;**[!UICONTROL Administration > Platform > External accounts]**&#x200B;节点配置外部帐户。 [了解详情](../../v8/config/external-accounts.md)
1. **[!UICONTROL Script]**
1. **[!UICONTROL Schedule]**

   ![入站SMS计划选项卡，计划执行已选中，一旦收到SMS则停止计划。](assets/sms_rec_edit_2.png)

1. **[!UICONTROL Expiration]**

[入站电子邮件](inbound-emails.md)中详细介绍了&#x200B;**[!UICONTROL Script]**、**[!UICONTROL Schedule]**&#x200B;和&#x200B;**[!UICONTROL Expiry]**&#x200B;选项卡。
