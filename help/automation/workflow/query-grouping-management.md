---
product: campaign
title: 使用分组管理进行查询
description: 了解如何使用分组管理执行查询
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 6fc4ef67-5d75-4c8c-8bcc-41e3ed155ca2
TQID: 'https://experienceleague.adobe.com/-OBJg0XeJowHsyunWoCdl6K434cs-p08xMFRKJmz--4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '367'
ht-degree: 2%
---
# 使用分组管理进行查询 {#querying-using-grouping-management}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何打开通用查询编辑器，选择具有主键计数的输出列，并应用“分组依据+ Having”，以便您可以对数据进行分组，并选择已分组的内容。

>[!ENDSHADEBOX]

在本例中，我们希望运行查询以查找在以前的投放期间定向超过30次的所有电子邮件域。

* 需要选择哪个表？

  收件人表(nms:recipient)

* 要在输出列中选择的字段？

  电子邮件域和主键（计数）

* 数据分组？

  基于主键数超过30的电子邮件域。 此操作使用&#x200B;**[!UICONTROL Group by + Having]**&#x200B;选项执行。 **[!UICONTROL Group by + Having]**&#x200B;允许您对数据进行分组（“分组依据”），并选择已分组的内容（“具有”）。

要创建此示例，请应用以下步骤：

1. 打开&#x200B;**[!UICONTROL Generic query editor]**&#x200B;并选择收件人表(**nms:recipient**)。

   ![选择了收件人(nms)的通用查询编辑器的文档类型屏幕。](assets/query_editor_02.png)

1. 在&#x200B;**[!UICONTROL Data to extract]**&#x200B;窗口中，选择&#x200B;**[!UICONTROL Email domain]**&#x200B;和&#x200B;**[!UICONTROL Primary key]**&#x200B;字段。 对&#x200B;**[!UICONTROL Primary key]**&#x200B;字段运行计数。

1. 选中&#x200B;**[!UICONTROL Handle groupings (GROUP BY + HAVING)]**&#x200B;框。

   ![要使用电子邮件域和计数（主键）列提取屏幕的数据，已选中处理分组（分组依据+HAVING）。](assets/query_editor_nveau_29.png)

1. 在&#x200B;**[!UICONTROL Sorting]**&#x200B;窗口中，按降序对电子邮件域进行排序。 为此，请检查&#x200B;**[!UICONTROL Descending sort]**&#x200B;列中的&#x200B;**[!UICONTROL Yes]**。 单击 **[!UICONTROL Next]**。

   ![按电子邮件域排序的屏幕排序，显示排序和降序排序列。](assets/query_editor_nveau_70.png)

1. 在 **[!UICONTROL Data filtering]** 中，选择 **[!UICONTROL Filtering conditions]**。 转到&#x200B;**[!UICONTROL Target elements]**&#x200B;窗口并单击&#x200B;**[!UICONTROL Next]**。
1. 在&#x200B;**[!UICONTROL Data grouping]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Add]**&#x200B;以选择&#x200B;**[!UICONTROL Email domain]**。

   此数据分组窗口仅在选中&#x200B;**[!UICONTROL Handle groupings (GROUP BY + HAVING]**)框时显示。

   ![数据分组屏幕将电子邮件域(@domain)列为GROUP BY子句的组列。](assets/query_editor_blocklist_04.png)

1. 在&#x200B;**[!UICONTROL Grouping condition]**&#x200B;窗口中，指示大于30的主键计数，因为我们希望目标值超过30次的电子邮件域仅作为结果返回。

   勾选&#x200B;**[!UICONTROL Manage groupings (GROUP BY + HAVING)]**&#x200B;框后将显示此窗口：这是筛选分组结果(HAVING)的地方。

   ![HAVING子句的count（主键）大于30的分组条件屏幕。](assets/query_editor_blocklist_05.png)

1. 在&#x200B;**[!UICONTROL Data formatting]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Next]**：此处不需要格式化。
1. 在数据预览窗口中，单击&#x200B;**[!UICONTROL Launch data preview]**：在此处，将返回三个目标发送次数超过30次的不同电子邮件域。

   ![数据预览屏幕在预览启动后返回两个电子邮件域。](assets/query_editor_blocklist_06.png)
