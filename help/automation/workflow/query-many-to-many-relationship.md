---
product: campaign
title: 使用多对多关系进行查询
description: 了解如何使用多对多关系执行查询
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: c320054d-7f67-4b12-aaa7-785945bf0c18
TQID: 'https://experienceleague.adobe.com/BnWR5Pz41h-CeMuyGKXKBmhRHGcuSShWerJpOWAN7W0'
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
source-wordcount: '583'
ht-degree: 0%
---
# 使用多对多关系进行查询 {#querying-using-a-many-to-many-relationship}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何筛选集合元素（使用does not exist作为运算符）、将名称切换为大写并添加计算字段，以便在定义的时间段提取不含跟踪日志的用户档案。

>[!ENDSHADEBOX]

在本例中，我们要恢复过去7天内未联系的收件人。 此查询涉及所有投放。

此示例还说明如何配置与选择收集要素（或橙色节点）相关的过滤器。 收藏集元素在&#x200B;**[!UICONTROL Field to select]**&#x200B;窗口中可用。

* 需要选择哪个表？

  收件人表(**nms:recipient**)

* 要为输出列选择的字段

  主键、姓氏、名字和电子邮件

* 根据过滤信息的标准

  基于今天之前7天的收件人投放日志

应用以下步骤：

1. 打开通用查询编辑器并选择收件人表&#x200B;**[!UICONTROL (nms:recipient)]**。
1. 在&#x200B;**[!UICONTROL Data to extract]**&#x200B;窗口中，选择&#x200B;**[!UICONTROL Primary key]**、**[!UICONTROL First name]**、**[!UICONTROL Last name]**&#x200B;和&#x200B;**[!UICONTROL Email]**。

   ![要提取窗口的数据，其中主键、名字、姓氏和电子邮件列为输出列](assets/query_editor_nveau_33.png)

1. 在排序窗口中，按字母顺序对名称排序。

   ![对“姓氏”列的“排序”选项设置为“是”的窗口进行排序](assets/query_editor_nveau_34.png)

1. 在&#x200B;**[!UICONTROL Data filtering]**&#x200B;窗口中，选择&#x200B;**[!UICONTROL Filtering conditions]**。
1. 在&#x200B;**[!UICONTROL Target element]**&#x200B;窗口中，用于提取过去7天没有跟踪日志的用户档案的过滤条件包括两个步骤。 您需要选择的元素是多对多链接。

   * 首先，为前&#x200B;**[!UICONTROL Value]**&#x200B;列选择&#x200B;**[!UICONTROL Recipient delivery logs (broadlog)]**&#x200B;收藏集元素（橙色节点）。

     ![用于选择窗口且已选择收件人投放日志(broadLog)集合元素的字段](assets/query_editor_nveau_67.png)

     选择&#x200B;**[!UICONTROL do not exist as]**&#x200B;运算符。 无需在此行中选择第二个值。

   * 第二过滤条件的内容取决于第一过滤条件。 此处，**[!UICONTROL Event date]**&#x200B;字段直接在&#x200B;**[!UICONTROL Recipient delivery logs]**&#x200B;表中提供，因为存在指向此表的链接。

     ![用于选择列出收件人投放日志字段的窗口的字段，其中事件日期(@eventDate)突出显示](assets/query_editor_nveau_36.png)

     Select **[!UICONTROL Event date]**&#x200B;带&#x200B;**[!UICONTROL greater than or equal to]**&#x200B;运算符。 Select **[!UICONTROL DaysAgo (7)]**&#x200B;值。 为此，请单击&#x200B;**[!UICONTROL Value]**&#x200B;字段中的&#x200B;**[!UICONTROL Edit expression]**。 在&#x200B;**[!UICONTROL Formula type]**&#x200B;窗口中，选择&#x200B;**[!UICONTROL Process on dates]**&#x200B;和&#x200B;**[!UICONTROL Current date minus n days]**，并提供“7”作为值。

     ![公式类型窗口，其处理日期为当前日期减去n天设置为7](assets/query_editor_nveau_37.png)

     筛选器条件已配置。

     带有过滤器的![目标元素窗口：不存在投放日志，例如事件日期在](assets/query_editor_nveau_38.png)之前7天或之后

1. 在&#x200B;**[!UICONTROL Data formatting]**&#x200B;窗口中，将姓氏切换为大写。 单击&#x200B;**[!UICONTROL Transformation]**&#x200B;列中的&#x200B;**[!UICONTROL Last name]**&#x200B;行，然后在下拉菜单中选择&#x200B;**[!UICONTROL Switch to upper case]**。

   ![带有“姓氏的转换”列表的数据格式窗口，“切换到大写”选项突出显示](assets/query_editor_nveau_39.png)

1. 使用&#x200B;**[!UICONTROL Add a calculated field]**&#x200B;函数在数据预览窗口中插入列。

   在本例中，添加一个计算字段，将收件人的名字和姓氏添加到单列中。 单击&#x200B;**[!UICONTROL Add a calculated field]**&#x200B;函数。 在&#x200B;**[!UICONTROL Export calculated field definition]**&#x200B;窗口中，输入标签和内部名称，然后选择&#x200B;**[!UICONTROL JavaScript Expression]**&#x200B;类型。 然后输入以下表达式：

   ```
   var rep = source._firstName+" - "+source._lastName
   return rep
   ```

   带有连接两个字段的脚本的“名字 — 姓氏”列的![JavaScript表达式编辑器](assets/query_editor_nveau_40.png)

   单击 **[!UICONTROL OK]**。 已配置&#x200B;**[!UICONTROL Data formatting]**&#x200B;窗口。

   有关添加计算字段的更多信息，请参阅此章节。

1. 结果显示在&#x200B;**[!UICONTROL Data preview]**&#x200B;窗口中。 过去7天内未联系的收件人按字母顺序显示。 名称以大写显示，并且已创建具有名字和姓氏的列。

   ![数据预览窗口列出了已添加“名字 — 姓氏”列的收件人](assets/query_editor_nveau_41.png)
