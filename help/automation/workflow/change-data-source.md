---
title: 更改数据源
description: 了解有关更改数据源活动的更多信息
feature: Workflows, Data Management, Federated Data Access
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ca7eca9d-9112-4ea1-9a0c-a24cf6a978e6
TQID: 'https://experienceleague.adobe.com/jpyolWAkavJVJeUJzIP9-vHt17Z20oGKZ6sG99ahQE0'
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
  - id: ee3dfd63-9a21-4961-9f24-ea3385284a21
    internal-label: Federated Data Access
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 2%
---
# 更改数据源 {#change-data-source}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何将工作表移动到默认的Campaign本地数据库并切换回云数据库，以便更灵活地管理不同数据源的数据。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL Change data source]**&#x200B;活动更改[工作流工作表](use-workflow-data.md#work-table)的数据源。 此活动为跨不同数据源(如联合数据访问(FDA)、Campaign云数据库(FFDA)和Campaign本地数据库)管理数据提供了更大的灵活性。

工作流&#x200B;**[!UICONTROL Working table]**&#x200B;用于处理与工作流活动共享数据。

默认情况下，**[!UICONTROL Working table]**&#x200B;是在与需要查询的数据源相同的数据库中创建的。
例如，在查询存储在云数据库上的&#x200B;**[!UICONTROL Recipients]**&#x200B;表时，工作流会在同一云数据库上创建&#x200B;**[!UICONTROL Working table]**。

使用&#x200B;**[!UICONTROL Change Data Source]**&#x200B;活动为您的&#x200B;**[!UICONTROL Working table]**&#x200B;使用其他数据源。

请注意，在使用&#x200B;**[!UICONTROL Change Data Source]**&#x200B;活动时，您需要切换回云数据库以继续执行工作流。

>[!IMPORTANT]
>
>请注意，不应将&#x200B;**[!UICONTROL Change Dimension]**&#x200B;和&#x200B;**[!UICONTROL Change Data source]**&#x200B;活动添加到一行中。 如果需要连续使用这两个活动，请确保在它们之间包含&#x200B;**[!UICONTROL Enrichement]**&#x200B;活动。 这可以确保正确执行并防止潜在的冲突或错误。

>[!NOTE]
>
>**更改数据Source**&#x200B;活动每次执行最多可处理100万个记录。 如果您需要提高此限制，请联系您的Adobe代表。

要使用&#x200B;**[!UICONTROL Change Data Source]**&#x200B;活动，您必须：

1. 创建工作流.

1. 使用&#x200B;**[!UICONTROL Query]**&#x200B;活动查询目标收件人。

   有关&#x200B;**[!UICONTROL Query]**&#x200B;活动的详细信息，请参阅此[页面](query.md#creating-a-query)。

1. 添加&#x200B;**[!UICONTROL Change data source]**&#x200B;活动。

   ![包含启动和查询的工作流，以及调色板中高亮显示的更改数据Source活动](assets/change-data-source.png)

1. 编辑您的&#x200B;**[!UICONTROL Change data source]**&#x200B;活动以选择&#x200B;**[!UICONTROL Default data source]**。

   随后，包含查询结果的工作表将移至默认的Campaign本地数据库。

   ![选择“默认数据源”选项更改数据Source活动](assets/change-data-source_2.png)

1. 添加&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动以对工作表执行单一操作。

   有关&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动的详细信息，请参阅[JavaScript代码和高级JavaScript代码](sql-code-and-javascript-code.md#javascript-code)。

1. 添加另一个&#x200B;**[!UICONTROL Change data source]**&#x200B;活动以切换回云数据库。

1. 编辑此活动并选择&#x200B;**[!UICONTROL Active FDA external account]**&#x200B;以及相应的&#x200B;**[!UICONTROL External database]**&#x200B;外部帐户。

   ![在列表中选择了Active FDA外部帐户并在列表中突出显示Snowflake的情况下更改数据Source活动](assets/change-data-source_3.png)

1. 您现在可以启动工作流。
