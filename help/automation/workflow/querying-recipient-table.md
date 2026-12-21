---
product: campaign
title: 查询收件人表
description: 了解如何查询收件人表
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 7f859ce9-7ab8-46e1-8bd6-43aaffe30da2
TQID: 'https://experienceleague.adobe.com/puAVnnwm21KiCWWCR5ZaexXnqysPINAkWAlcnR-gr1g'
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
source-wordcount: '564'
ht-degree: 2%
---
# 查询收件人表 {#querying-recipient-table}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何在通用查询编辑器中选择输出列、对结果进行排序、组合筛选条件和预览查询结果，以便您可以恢复满足多个条件的收件人。

>[!ENDSHADEBOX]

在本例中，我们要恢复其电子邮件域为“orange.co.uk”且不在伦敦居住的收件人的姓名和电子邮件。

* 我们应该选择哪个表？

  收件人表(nms:recipient)

* 要选为输出列的字段

  电子邮件、姓名、城市和帐号

* 收件人的过滤条件是什么？

  城市和电子邮件域

* 是否已配置排序？

  是，基于&#x200B;**[!UICONTROL Account number]**&#x200B;和&#x200B;**[!UICONTROL Last name]**

要创建此示例，请应用以下步骤：

1. 单击&#x200B;**[!UICONTROL Tools > Generic query editor...]**&#x200B;并选择&#x200B;**收件人** (**nms:recipient**)表。 然后单击 **[!UICONTROL Next]**。
1. 选择： **[!UICONTROL Last name]**、**[!UICONTROL First name]**、**[!UICONTROL Email]**、**[!UICONTROL City]**&#x200B;和&#x200B;**[!UICONTROL Account number]**。 这些字段已添加到&#x200B;**[!UICONTROL Output columns]**。 然后单击 **[!UICONTROL Next]**。

   ![要使用输出列中的电子邮件、姓氏、名字、城市和帐户编号字段提取步骤的数据](assets/query_editor_03.png)

1. 对列进行排序，以按正确的顺序显示它们。 在这里，我们要按降序对帐号进行排序，并按字母顺序对名称进行排序。 然后单击 **[!UICONTROL Next]**。

   ![对步骤进行排序，帐户#按降序排序，姓氏按升序排序](assets/query_editor_04.png)

1. 在&#x200B;**[!UICONTROL Data filtering]**&#x200B;窗口中，优化您的搜索：选择&#x200B;**[!UICONTROL Filtering conditions]**&#x200B;并单击&#x200B;**[!UICONTROL Next]**。
1. **[!UICONTROL Target element]**&#x200B;窗口允许您输入筛选器设置。

   定义以下筛选条件：电子邮件域等于“orange.co.uk”的收件人。 为此，请在&#x200B;**[!UICONTROL Expression]**&#x200B;列中选择&#x200B;**电子邮件域(@email)**，在&#x200B;**[!UICONTROL Operator]**&#x200B;列中选择&#x200B;**等于**，并在&#x200B;**[!UICONTROL Value]**&#x200B;列中输入“orange.co.uk”。

   ![筛选电子邮件域(@domain)等于orange.co.uk和查询摘要的目标元素步骤](assets/query_editor_05.png)

1. 如果需要，请单击&#x200B;**[!UICONTROL Distribution of values]**&#x200B;按钮以查看基于潜在客户电子邮件域的分发。 对于数据库中的每个电子邮件域，都有一个百分比可用。 在应用过滤器之前，将显示“orange.co.uk”以外的域。

   查询的摘要显示在窗口底部： **电子邮件域等于“orange.co.uk”**。

1. 单击&#x200B;**[!UICONTROL Preview]**&#x200B;了解查询结果：只显示“orange.co.uk”电子邮件域。

   ![目标元素“预览”选项卡仅列出具有orange.co.uk电子邮件地址的收件人](assets/query_editor_nveau_17.png)

1. 现在，我们将更改查询以查找不住在伦敦的联系人。

   **[!UICONTROL Expression]**&#x200B;列中的Select **[!UICONTROL City (location/@city)]**，**[!UICONTROL different from]**&#x200B;作为运算符，并在&#x200B;**[!UICONTROL Value]**&#x200B;列中输入&#x200B;**[!UICONTROL London]**。

   将City (location/@city)不等于London的条件添加到筛选器中的![Target元素步骤](assets/query_editor_08.png)

1. 这会将您转到&#x200B;**[!UICONTROL Data formatting]**&#x200B;窗口。 检查列顺序。 将“City”列向上移动到“Account number”列下。

   取消选中“名字”列以将其从列表中删除。

   ![数据格式化步骤，列顺序和名字列未选中](assets/query_editor_nveau_15.png)

1. 在&#x200B;**[!UICONTROL Data preview]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Start the preview of the data]**。 此函数计算查询的结果。

   **[!UICONTROL Column results]**&#x200B;选项卡以列显示查询结果。

   结果会显示所有具有“orange.co.uk”电子邮件域的收件人，这些收件人不在伦敦居住。 “名字”列未显示，因为它在上一阶段中未被选中。 帐号按降序排序。

   ![使用“列结果”选项卡预览数据，其中显示查询结果的帐号、城市、电子邮件和姓氏](assets/query_editor_nveau_12.png)

   **[!UICONTROL XML result]**&#x200B;选项卡以XML格式显示结果。

   ![使用XML结果选项卡的数据预览，将查询结果显示为收件人XML元素](assets/query_editor_nveau_13.png)

   **[!UICONTROL Generated SQL queries]**&#x200B;选项卡以SQL格式显示查询结果。

   ![数据预览，其中“生成的SQL查询”选项卡显示查询的SELECT语句](assets/query_editor_nveau_14.png)
