---
product: campaign
title: 添加明细列表类型计算字段
description: 了解如何添加明细列表类型计算字段
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 4fe2ae81-faa6-4777-a332-70c451bca75b
TQID: 'https://experienceleague.adobe.com/SC-bh-Ms6cMAg0YV14vjf0wA-Ijw-D4MY-s4kqWXZiQ'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 0%
---
# 添加明细列表类型计算字段 {#adding-an-enumeration-type-calculated-field}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何将Enumerations类型计算字段添加到查询中并处理带有警告或错误的缺少的枚举值，以使查询结果更易于读取。

>[!ENDSHADEBOX]

在此处，我们要创建具有&#x200B;**[!UICONTROL Enumerations]**&#x200B;类型计算字段的查询。 此字段将在数据预览窗口中生成附加列。 此列将指定作为每个收件人（0、1和2）的结果返回的数值。 将为新列中的每个值指定性别：如果值等于“0”，则“1”为“男性”、“2”为“女性”或“未指示”。

* 需要选择哪个表？

  收件人表(nms:recipient)

* 要在输出列中选择的字段？

  姓氏，名字，性别

* 将基于哪些标准筛选信息？

  收件人语言

应用以下步骤：

1. 打开[通用查询编辑器](../../v8/start/query-editor.md)并选择收件人表(**[!UICONTROL nms:recipient]**)。
1. 在&#x200B;**[!UICONTROL Data to extract]**&#x200B;窗口中，选择&#x200B;**[!UICONTROL Last name]**、**[!UICONTROL First name]**&#x200B;和&#x200B;**[!UICONTROL Gender]**。

   ![要提取的数据，其在“输出列”列表中具有“姓氏”、“名字”和“性别”。](assets/query_editor_nveau_73.png)

1. 在&#x200B;**[!UICONTROL Sorting]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Next]**：此示例不需要排序。
1. 在 **[!UICONTROL Data filtering]** 中，选择 **[!UICONTROL Filtering conditions]**。
1. 在&#x200B;**[!UICONTROL Target element]**&#x200B;窗口中，设置筛选条件以收集讲英语的收件人。

   ![筛选条件语言(@language)等于EN的目标元素窗口。](assets/query_editor_nveau_74.png)

1. 在&#x200B;**[!UICONTROL Data formatting]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Add a calculated field]**。

   ![突出显示添加计算字段按钮的数据格式窗口。](assets/query_editor_nveau_75.png)

1. 转到&#x200B;**[!UICONTROL Export calculated field definition]**&#x200B;窗口的&#x200B;**[!UICONTROL Type]**&#x200B;窗口并选择&#x200B;**[!UICONTROL Enumerations]**。

   定义新计算字段必须引用的列。 为此，请在&#x200B;**[!UICONTROL Source column]**&#x200B;字段的下拉菜单中选择&#x200B;**[!UICONTROL Gender]**&#x200B;列：目标值将与&#x200B;**[!UICONTROL Gender]**&#x200B;列一致。

   ![计算字段定义，其中Type设置为Enumerations，Source列设置为Gender。](assets/query_editor_nveau_76.png)

   定义&#x200B;**Source**&#x200B;和&#x200B;**目标**&#x200B;值：目标值使查询结果更易于读取。 此查询应返回收件人性别，结果将为0、1或2。

   对于要输入的每个“source-destination”行，单击&#x200B;**[!UICONTROL List of enumeration values]**&#x200B;中的&#x200B;**[!UICONTROL Add]**：

   * 在&#x200B;**[!UICONTROL Source]**&#x200B;列中，在新行中输入每个性别的源值(0,1，2)。
   * 在&#x200B;**[!UICONTROL Destination]**&#x200B;列中，输入以下值：行“0”为“未指示”，行“1”为“男性”，行“2”为“女性”。

   Select **[!UICONTROL Keep the source value]**&#x200B;函数。

   单击&#x200B;**[!UICONTROL OK]**&#x200B;以批准计算字段。

   ![将源0、1和2映射到Not indicated， Male and Female的枚举值；保持选择源值。](assets/query_editor_nveau_77.png)

1. 在&#x200B;**[!UICONTROL Data formatting]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Next]**。
1. 在预览窗口中，**[!UICONTROL start the preview of the data]**。

   附加列定义了0、1和2的性别：

   * 0表示“未指示”
   * 1表示“男性”
   * 2表示“女”

   ![包含性别和性别规范列的数据预览，例如1包含男性，0包含未指明的。](assets/query_editor_nveau_78.png)

   例如，如果您未在&#x200B;**[!UICONTROL List of enumeration values]**&#x200B;中输入性别“2”，并且选择了&#x200B;**[!UICONTROL In other cases]**&#x200B;字段的&#x200B;**[!UICONTROL Generate a warning and continue]**&#x200B;函数，您将获得一个警告日志。 此日志指示尚未输入性别“2”（女性）。 它显示在数据预览窗口的&#x200B;**[!UICONTROL Logs generated during export]**&#x200B;字段中。

   ![列@gender.](assets/query_editor_nveau_79.png)不存在带有标志性性别2行且日志枚举值2的数据预览

   再举一个例子，说明没有输入枚举值“2”。 Select **[!UICONTROL Generate an error and reject the line]**&#x200B;功能：所有性别“2”收件人将在行中引发异常和其他信息（名字和姓氏等） 将不会导出。 数据预览窗口的&#x200B;**[!UICONTROL Logs generated during export]**&#x200B;字段中将显示错误日志。 此日志指示未输入枚举值“2”。

   ![拒绝的性别2行上带有错误图标的数据预览，并且日志枚举值2不存在。](assets/query_editor_nveau_80.png)
