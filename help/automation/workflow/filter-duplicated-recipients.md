---
product: campaign
title: 筛选重复的收件人
description: 了解如何筛选重复的收件人
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: cfa1f45c-e1ac-4055-996c-6e8d041889bb
TQID: 'https://experienceleague.adobe.com/jwnm0saAGOFD4FjCniKHBm6xDd8H2QggSy3UvrMAb-E'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '245'
ht-degree: 2%
---
# 筛选重复的收件人 {#filtering-duplicated-recipients}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用存在（如运算符）查询收件人投放日志，并将每个投放的一个条件与AND相结合，以便您可以恢复投放中出现两次或更多次的收件人。

>[!ENDSHADEBOX]

在本例中，我们要筛选在投放中出现两次或更多次的收件人，以恢复重复的用户档案。

要创建此示例，请应用以下步骤：

1. 在工作流中拖放&#x200B;**[!UICONTROL Query]**&#x200B;活动并打开该活动。
1. 单击&#x200B;**[!UICONTROL Edit query]**&#x200B;并将目标和筛选维度设置为&#x200B;**[!UICONTROL Recipients]**。

   ![选择收件人的查询活动的定位和筛选维度步骤，筛选条件突出显示。](assets/query_recipients_1.png)

1. 定义以下筛选条件，以定向投放日志中存在的收件人。 在&#x200B;**表达式**&#x200B;列中选择&#x200B;**收件人投放日志(broadlog)**，在&#x200B;**运算符**&#x200B;列中选择&#x200B;**存在，如**。

   ![筛选条件为收件人投放日志(broadLog)且存在运算符的步骤，例如。](assets/query_recipients_2.png)

1. 定义以下筛选条件以定向投放。 在表达式列中选择&#x200B;**[!UICONTROL Internal name]**，在运算符列中选择&#x200B;**[!UICONTROL equal to]**。
1. 在值列中，添加目标投放的内部名称。

   ![针对投放的内部名称筛选条件，等同于summer_delivery_sales值，位于下，例如。](assets/query_recipients_3.png)

1. 使用&#x200B;**[!UICONTROL AND]**&#x200B;运算符，重复相同的操作以定位其他投放。

   ![存在两个条件，例如由And连接的条件，目标为summer_delivery_sales和summer_delivery_new_collection。](assets/query_recipients_4.png)

叫客过渡包含投放中定向的重复收件人。
