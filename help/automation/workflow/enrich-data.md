---
product: campaign
title: 丰富数据
description: 了解有关扩充工作流活动的更多信息
feature: Workflows, Enrichment Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3b3fa15f-b16e-42c8-a2e6-03350aee1903
TQID: 'https://experienceleague.adobe.com/QsJGsTwSeUjWCeXl8rWzlxFHdVl2HN29HA28matqZbs'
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
  - id: a643fca8-db7d-5178-8513-7b8f51dfd239
    internal-label: Enrichment Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1101'
ht-degree: 0%
---
# 丰富数据{#enriching-data}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何定位收件人、将他们的最高竞争得分添加到扩充活动，并按得分拆分他们，以便您可以根据他们的最高得分发送个性化投放。

>[!ENDSHADEBOX]

## 关于扩充数据 {#about-enriching-data}

此用例详细说明了如何在定位工作流中使用&#x200B;**[!UICONTROL Enrichment]**&#x200B;活动。 有关使用&#x200B;**[!UICONTROL Enrichment]**&#x200B;活动的详细信息，请参阅：[扩充](enrichment.md)。

[包含自定义日期字段的电子邮件扩充](email-enrichment-with-custom-date-fields.md)中也提供了有关如何使用自定义日期扩充电子邮件投放的用例。

通过Web应用程序向营销数据库中的联系人发送参加竞赛的邀请。 将在&#x200B;**[!UICONTROL Competition results]**&#x200B;表中恢复竞争结果。 此表链接到联系人表(**[!UICONTROL Recipients]**)。 **[!UICONTROL Competition results]**&#x200B;表包含以下字段：

* 竞争名称(@game)
* 试用号(@trial)
* 分数(@score)

![收件人表链接1-n至竞争结果表，其中包含竞争名称、试用编号和得分字段。](assets/uc1_enrich_1.png)

在&#x200B;**[!UICONTROL Recipients]**&#x200B;表中找到的联系人可以链接到&#x200B;**[!UICONTROL Competition results]**&#x200B;表中的几行。 这两个表之间的关系为1-n类型。 以下是收件人的结果日志示例：

![收件人的“竞赛”选项卡，其中列出了三个竞赛结果行，并带有竞赛名称、试用编号和分数。](assets/uc1_enrich_2.png)

此用例的目的在于向参加过最新竞争的人员（取决于他们的最高得分）发送个性化投放。 得分最高的获奖者获得一等奖，得分第二高的获奖者获得安慰奖，其他所有获奖者都收到一条祝他们下次好运的信息。

为了设置此用例，我们创建了以下定位工作流：

![定位工作流：两个查询馈送交集，然后进行扩充和拆分，从而产生三个投放活动。](assets/uc1_enrich_3.png)

要创建工作流，请应用以下步骤：

1. 已将两个&#x200B;**[!UICONTROL Query]**&#x200B;活动和一个&#x200B;**[!UICONTROL Intersection]**&#x200B;活动添加到上次进入竞争的新订阅者。
1. **[!UICONTROL Enrichment]**&#x200B;活动用于添加存储在&#x200B;**[!UICONTROL Competition results]**&#x200B;表中的数据。 将进行投放个性化的&#x200B;**[!UICONTROL Score]**&#x200B;字段已添加到工作流的工作表中。
1. **[!UICONTROL Split]**&#x200B;类型活动用于根据得分创建收件人子集。
1. 对于每个子集，将添加&#x200B;**[!UICONTROL Delivery]**&#x200B;活动。

## 步骤1：定位 {#step-1--targeting}

第一个查询用于定向最近六个月添加到数据库的收件人。

![查询活动过滤器创建日期(@created)在MonthsAgo(-6)或之后的最近订阅者。](assets/uc1_enrich_4.png)

第二个查询用于定位参加上次竞争的收件人。

![对竞争结果存在查询活动筛选，例如竞争名称等于最弱链接。](assets/uc1_enrich_5.png)

随后将添加&#x200B;**[!UICONTROL Intersection]**&#x200B;类型活动，以定向过去六个月内添加到数据库中的收件人以及上次参加竞争的收件人。

## 步骤2：扩充 {#step-2--enrichment}

在此示例中，了解如何根据&#x200B;**[!UICONTROL Competition results]**&#x200B;表中存储的&#x200B;**[!UICONTROL Score]**&#x200B;字段个性化投放。 此表与收件人表具有1-n类型的关系。 **[!UICONTROL Enrichment]**&#x200B;活动用于将链接到筛选维度的表中的数据添加到工作流的工作表。

1. 在扩充活动的编辑屏幕中，依次选择&#x200B;**[!UICONTROL Add data]**&#x200B;和&#x200B;**[!UICONTROL Data linked to the filtering dimension]**&#x200B;并单击&#x200B;**[!UICONTROL Next]**。

   ![附加数据对话框，其中的“数据”链接到选定的筛选维度选项，“下一步”突出显示。](assets/uc1_enrich_6.png)

1. 然后选择&#x200B;**[!UICONTROL Data linked to the filtering dimension]**&#x200B;选项，选择&#x200B;**[!UICONTROL Competition results]**&#x200B;表并单击&#x200B;**[!UICONTROL Next]**。

   ![Select字段，用于添加在链接到筛选维度的数据下选择竞争结果链接的屏幕。](assets/uc1_enrich_7.png)

1. 输入ID和标签，然后在&#x200B;**[!UICONTROL Data collected]**&#x200B;字段中选择&#x200B;**[!UICONTROL Limit the line count]**&#x200B;选项。 在&#x200B;**[!UICONTROL Lines to retrieve]**&#x200B;字段中，选择“1”作为值。 对于每个收件人，扩充活动将向&#x200B;**[!UICONTROL Competition results]**&#x200B;工作表中的工作流工作表添加一行。 单击 **[!UICONTROL Next]**。

   ![常规参数屏幕，“收集的数据”设置为“限制行数”，要检索的行数设置为1。](assets/uc1_enrich_8.png)

1. 在本例中，我们希望恢复收件人的最高得分，但仅针对最后的竞争对手。 为此，请将筛选器添加到&#x200B;**[!UICONTROL Competition name]**&#x200B;字段，以排除与先前比赛相关的所有行。 单击 **[!UICONTROL Next]**。

   ![筛选条件竞争名称(@game)等于最弱链接的屏幕。](assets/uc1_enrich_9.png)

1. 转到&#x200B;**[!UICONTROL Sort]**&#x200B;屏幕并单击&#x200B;**[!UICONTROL Add]**&#x200B;按钮，选择&#x200B;**[!UICONTROL Score]**&#x200B;字段并选中&#x200B;**[!UICONTROL descending]**&#x200B;列中的方框以按降序对&#x200B;**[!UICONTROL Score]**&#x200B;字段的项目进行排序。 对于每个收件人，扩充活动会添加与上一个游戏最高分匹配的行。 单击 **[!UICONTROL Next]**。

   ![在添加得分字段的屏幕上进行排序，并选中降序以保持最高分。](assets/uc1_enrich_10.png)

1. 在&#x200B;**[!UICONTROL Data to add]**&#x200B;窗口中，双击&#x200B;**[!UICONTROL Score]**&#x200B;字段。 对于每个收件人，扩充活动将仅添加&#x200B;**[!UICONTROL Score]**&#x200B;字段。 单击 **[!UICONTROL Finish]**。

   ![要添加屏幕的数据，其中在“输出”列中仅显示“得分(@score)”字段并突出显示“完成”。](assets/uc1_enrich_11.png)

右键单击扩充活动的集客过渡并选择&#x200B;**[!UICONTROL Display the target]**。 该工作表包含以下数据：

![查看人口窗口打开，显示目标，列出主键和目标维度，没有得分。](assets/uc1_enrich_13.png)

链接的架构为：

![入站群体的“架构”选项卡仅显示与主键和定向维度的交集。](assets/uc1_enrich_15.png)

在扩充活动的叫客过渡上续订此操作。 我们可以看到与收件人得分关联的数据已添加。 已恢复每个收件人的最高分数。

![在扩充后查看群体窗口，其中列出具有每个收件人最高分数的得分列。](assets/uc1_enrich_12.png)

匹配模式也已扩充。

![已添加分数字段的扩充群体的“架构”选项卡，显示竞争结果。](assets/uc1_enrich_14.png)

## 步骤3：拆分和交付 {#step-3--split-and-delivery}

要根据收件人的得分对其进行排序，请在扩充后添加&#x200B;**[!UICONTROL Split]**&#x200B;活动。

![将具有三个叫客过渡的活动拆分为排名第1、第2的投放活动，然后重试。](assets/uc1_enrich_18.png)

1. 第一个（**入选者**）子集已定义为包含得分最高的收件人。 为此，请定义记录数量的限制，对得分应用降序排序，并将记录数量限制为1。

   ![将子集入选者拆分为一个记录，按得分（其他数据/竞争结果）降序排序。](assets/uc1_enrich_16.png)

1. 第二个（**第二位**）子集包含得分第二高的收件人。 配置与第一个子集的配置相同。

   ![拆分子集第二个位置，配置方式为入选者：按得分降序排序，限制为1。](assets/uc1_enrich_17.png)

1. 第三个（**个失败者**）子集包含所有其他收件人。 转到&#x200B;**[!UICONTROL General]**&#x200B;选项卡并选中&#x200B;**[!UICONTROL Generate complement]**&#x200B;框以定位未获得两个最高分的所有收件人。

   ![拆分“常规”选项卡，选中“生成补码”并选中标记为“失败者”的补码。](assets/uc1_enrich_19.png)

1. 为每个子集添加一个&#x200B;**[!UICONTROL Delivery]**&#x200B;类型活动，并为每个子集使用不同的投放模板。

   ![根据模板第1位投放(DM41)创建的投放活动第1位。](assets/uc1_enrich_20.png)
