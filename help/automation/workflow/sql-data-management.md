---
product: campaign
title: SQL 数据管理
description: 了解有关SQL数据管理工作流活动的更多信息
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: a1e08d57-0387-4802-b447-f6d9ad87072a
TQID: 'https://experienceleague.adobe.com/aQKYDkFnBDT-N-fFTRg8ggvxfjKOKBgE9dcuuh7L28k'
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 2%
---
# SQL 数据管理{#sql-data-management}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何检查先决条件、配置SQL数据管理活动并使用脚本示例，以便您可以编写自己的SQL脚本来创建和填充工作表。

>[!ENDSHADEBOX]

**SQL数据管理**&#x200B;活动允许您编写自己的SQL脚本来创建和填充工作表。

## 先决条件 {#prerequisites}

在配置活动之前，请确保满足以下先决条件：

* 该活动仅适用于远程数据源。
* 出站模式必须存在于数据库中并链接到FDA数据库。

## 重要说明 {#important-notes}

从8.9.1开始，**[!UICONTROL SQL code]**&#x200B;和&#x200B;**[!UICONTROL SQL Data Management]**&#x200B;工作流活动已得到改进，以更好地保护PostgreSQL数据库，并在从Campaign执行自定义SQL时保持工作流平稳运行。

如果出现错误，可以使用两种解决方案：

* 解决方案1 — `XtkSecurity_FeatureFlag_SqlSensitive`
* 解决方案2 — `XtkSecurity_SqlSensitive_Methods`

有关更多详细信息和最佳实践，请参阅[SQL代码](sql-code-and-javascript-code.md#important-notes)。

## 配置SQL数据管理活动 {#configuring-the-sql-data-management-activity}

1. 指定活动&#x200B;**[!UICONTROL Label]**。
1. Select要使用的&#x200B;**[!UICONTROL External account]**，然后选择链接到此外部帐户的&#x200B;**[!UICONTROL Outbound schema]**。

   >[!CAUTION]
   >
   >出站架构是固定的，无法编辑。

1. 添加SQL脚本。

   >[!CAUTION]
   >
   >SQL脚本编写者负责确保SQL脚本正常工作及其引用（字段名称等） 符合出站模式。

   如果要加载现有SQL代码，请选择&#x200B;**[!UICONTROL The SQL script is contained in an entity stored in the database]**&#x200B;选项。 必须在&#x200B;**[!UICONTROL Administration]** / **[!UICONTROL Configuration]** / **[!UICONTROL SQL scripts]**&#x200B;菜单中创建和存储SQL脚本。

   否则，请在专用区域中键入或复制粘贴您的SQL脚本。

   ![SQL数据管理活动，具有出站架构接收者和使用传入转换表名称的SQL脚本](assets/sql_datamanagement.png)

   利用活动，可在脚本中使用以下变量：

   * **activity.tableName**：出站工作表的SQL名称。
   * **task.incomingTransitionByName(&#39;name&#39;)。tableName**：传入过渡所承载要使用的工作表的SQL名称（过渡由其名称标识）。

     >[!NOTE]
     >
     >(“name”)值对应于过渡属性中的&#x200B;**[!UICONTROL Name]**&#x200B;字段。

1. 如果SQL脚本已包含用于创建出站工作表的命令，请取消选择&#x200B;**[!UICONTROL Automatically create work table]**&#x200B;选项。 否则，工作流执行后将自动创建工作表。
1. 单击&#x200B;**[!UICONTROL Ok]**&#x200B;以确认活动配置。

现已配置该活动。 工作流中可以随时执行该操作。

>[!CAUTION]
>
>执行活动后，叫客过渡记录计数仅为指示性的。 它可能会根据SQL脚本的复杂性级别而有所不同。
>  
>如果活动重新启动，则将从头开始执行整个脚本，而不管其执行状态如何。

## SQL脚本示例 {#sql-script-samples}

>[!NOTE]
>
>本节中的脚本示例旨在在PostgreSQL下执行。

下面的脚本允许您创建工作表并将数据插入此同一工作表中：

```
CREATE UNLOGGED TABLE <%= activity.tableName %> (
  iRecipientId INTEGER DEFAULT 0,
  sFirstName VARCHAR(100),
  sMiddleName VARCHAR(100),
  sLastName VARCHAR(100),
  sEmail VARCHAR(100)
);

INSERT INTO <%= activity.tableName %>
SELECT iRecipientId, sFirstName, sMiddleName, sLastName, sEmail
FROM nmsRecipient
GROUP BY iRecipientId, sFirstName, sMiddleName, sLastName, sEmail;
```

下面的脚本允许您执行CTAS操作(CREATE TABLE AS SELECT)并创建工作表索引：

```
CREATE TABLE <%= activity.tableName %>
AS SELECT iRecipientId, sEmail, sFirstName, sLastName, sMiddleName
FROM nmsRecipient
WHERE sEmail IS NOT NULL
GROUP BY iRecipientId, sEmail, sFirstName, sLastName, sMiddleName;

CREATE INDEX ON <%= activity.tableName %> (sEmail);

ANALYZE <%= activity.tableName %> (sEmail);
```

下面的脚本允许您合并两个工作表：

```
CREATE TABLE <%= activity.tableName %>
AS SELECT i1.sFirstName, i1.sLastName, i2.sEmail
FROM <%= task.incomingTransitionByName('input1').tableName %> i1
JOIN <%= task.incomingTransitionByName('input2').tableName %> i2 ON (i1.id = i2.id)
```
