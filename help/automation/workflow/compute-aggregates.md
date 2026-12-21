---
product: campaign
title: 执行聚合计算
description: 了解如何在查询中执行聚合计算
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 00e564b5-3c8e-45d4-b240-c872a8b8ccb6
TQID: 'https://experienceleague.adobe.com/ubtfw1irqKiD8mrRqD2L3UI-kGwhdBiSmBTjIfp-4NE'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '317'
ht-degree: 0%
---
# 执行聚合计算 {#performing-aggregate-computing}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在要提取的数据中定义计数和分组、按条件筛选数据并预览结果，以便根据字段（如性别）对收件人进行计数。

>[!ENDSHADEBOX]

在本例中，我们要根据性别统计居住在伦敦的接收人数。

* 需要选择哪个表？

  收件人表(**nms:recipient**)

* 应在输出列中选择哪些字段？

  主键（计数）和性别

* 信息过滤基于什么条件？

  基于居住在伦敦的收件人

要创建此示例，请应用以下步骤：

1. 在&#x200B;**[!UICONTROL Data to extract]**&#x200B;中，定义主键的计数（如上一个示例所示）。 在输出列中添加字段&#x200B;**[!UICONTROL Gender]**。 检查&#x200B;**[!UICONTROL Gender]**&#x200B;列中的&#x200B;**[!UICONTROL Group]**&#x200B;选项。 这样，收件人将按性别分组。

   ![要通过count（主键）和Gender列提取的数据，Gender的Group设置为Yes。](assets/query_editor_nveau_27.png)

1. 在&#x200B;**[!UICONTROL Sorting]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Next]**：此处不需要排序。
1. 配置数据筛选。 在此，您希望将选择限制为居住在伦敦的联系人。

   ![目标元素筛选器：城市（位置/@city）等于伦敦，查询摘要突出显示。](assets/query_editor_22.png)

   >[!NOTE]
   >
   >值区分大小写。 如果在条件中输入“London”值时没有使用大写字母，并且收件人列表包含带大写字母的“London”一词，则查询将失败。

1. 在&#x200B;**[!UICONTROL Data formatting]**&#x200B;窗口中，单击&#x200B;**[!UICONTROL Next]**：此示例不需要格式化。
1. 在预览窗口中，单击&#x200B;**[!UICONTROL Launch data preview]**。

   每种按性别排序都有三个单独的值：女性为&#x200B;**2**，男性为&#x200B;**1**，性别未知时为&#x200B;**0**。 在本例中，名单上有10名妇女、16名男子和2名性别不明的妇女。

   ![数据预览显示性别值2、1和0的计数10、16和2。](assets/query_editor_agregat_04.png)
