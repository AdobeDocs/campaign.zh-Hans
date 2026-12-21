---
product: campaign
title: 差集
description: 了解有关排除工作流活动的更多信息
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8ea831e2-8e6e-4ef0-ac05-f27ebf89ccb9
TQID: 'https://experienceleague.adobe.com/N3G0NbmUjk9fbgjKW957QneAHZ7Oy12seBK-AfO6puM'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# 差集{#exclusion}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何配置排除活动、选择主收件人集并生成补码，以便在提取一个或多个其他目标后可以从主目标创建目标。

>[!ENDSHADEBOX]

**排除项**&#x200B;类型活动基于从中提取一个或多个其他目标的主目标创建目标。

要配置此活动，请输入其标签并选择主收件人集：通过主集中的群体，可构建结果。 将排除由主集和至少一个进入活动共享的用户档案。

![具有主集、排除规则、结果标签和生成补码选项的排除活动。](assets/s_user_segmentation_exclu.png)

>[!NOTE]
>
>有关配置和使用排除活动的详细信息，请参阅[排除群体（排除项）](targeting-workflows.md#exclude-a-population--exclusion-)。

如果要利用剩余群体，请选中&#x200B;**[!UICONTROL Generate complement]**&#x200B;选项。 补数将包含主传入群体减去传出群体。 然后，将向该活动添加一个额外的输出转换，如下所示：

![包含两个叫客过渡且标记为“结果”和“补充”的排除活动。](assets/s_user_segmentation_exclu_compl.png)

## 排除项示例 {#exclusion-examples}

以下示例试图编制18至30岁之间的收件者名单，但不包括巴黎居民。

1. 在两次查询后插入并打开&#x200B;**[!UICONTROL Exclusion]** -type活动。 第一个查询针对居住在巴黎的收件人。 第二个查询面向18至30岁的人。
1. 输入主集。 此处主集是&#x200B;**18-30年前的**&#x200B;查询。 将从最终结果中排除与第二个集合相关的元素。
1. 如果要利用排除后保留的数据，请选中&#x200B;**[!UICONTROL Generate complement]**&#x200B;选项。 在本例中，补充人口为18至30岁的巴黎居民。
1. 批准排除配置，然后为结果插入更新列表活动。 如有必要，您还可以向补码插入其他列表更新。
1. 执行工作流。 在本例中，结果由18到30岁的收件人组成，但居住在巴黎的人被排除在外，并被发送至补充数据。

   ![工作流程，其中18-30和位于巴黎的查询馈送包含结果的排除项，并补充每个排除项以转到列表更新。](assets/exclusion_example.png)

## 输入参数 {#input-parameters}

* 表名
* 架构

每个入站事件必须指定由这些参数定义的目标。

## 输出参数 {#output-parameters}

* 表名
* 架构
* recCount

这组三个值可标识排除项导致的目标。 **[!UICONTROL tableName]**&#x200B;是记录目标标识符的表的名称，**[!UICONTROL schema]**&#x200B;是群体的架构（通常为nms:recipient），**[!UICONTROL recCount]**&#x200B;是表中的元素数。

与补充关联的转换具有相同的参数。
