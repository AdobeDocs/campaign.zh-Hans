---
title: 更新数据库结构
description: 更新数据库结构
feature: Configuration
role: Developer
level: Intermediate, Experienced
exl-id: fc64f3ca-67f1-47b7-b154-9c9dd044192c
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/1UBvvvkN-05BqOe4aOMpYFtKEMp0Yf-q9ECtbtmHzb0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 0%
---
# 更新数据库结构 {#updating-the-database-structure}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何启动数据库更新向导，查看SQL更新脚本，然后启动更新，以便您可以应用对架构所做的修改。

>[!ENDSHADEBOX]

要应用对架构所做的修改，请启动数据库更新向导。 可以通过&#x200B;**[!UICONTROL Tools > Advanced > Update database structure]**&#x200B;访问此助手。 它检查数据库的物理结构是否与其逻辑描述匹配，并执行SQL更新脚本。

![数据库更新向导：使用“下一步”按钮启动自动发现进程的“更新参数”页](assets/schema_update.png)

数据库中的模块将自动填充和激活。

![数据库更新向导“编辑表”页列出表，CusContracts表设置为同步](assets/schema_update_select2.png)

按照以下步骤操作并查看数据库更新SQL脚本：

![数据库更新向导：使用CusContracts的SQL CREATE TABLE脚本更新脚本页](assets/schema_update2.png)

>[!NOTE]
>
>此代码位于编辑字段中，可以修改以删除或添加SQL代码。

接下来，启动数据库更新：

![数据库更新向导：启动数据库更新页，日志显示更新已在100%](assets/schema_update3.png)完成
