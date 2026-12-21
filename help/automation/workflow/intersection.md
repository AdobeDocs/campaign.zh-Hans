---
product: campaign
title: 交集
description: 交集
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 12777107-5ccc-4f19-9dcd-8f6cade3ee98
TQID: 'https://experienceleague.adobe.com/YZ8ONYG9SwzsTKbVi7RwDkv2BIBq45DfMchcFAVr3Gw'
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
source-wordcount: '482'
ht-degree: 7%
---
# 交集{#intersection}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何配置交叉点活动、生成剩余群体的补码以及从多个查询的结果中创建一个列表，以便您可以提取所有集客活动结果共有的群体。

>[!ENDSHADEBOX]

**交叉点**&#x200B;类型的活动从接收目标的交叉点创建目标。

交集允许您仅提取所有入站活动结果共有的群体。 创建目标时收到所有结果：因此，必须先完成所有先前的活动，然后才能执行交集。 要配置此活动，需要输入其标签以及有关结果的选项。

![协调设置为仅键、结果标签和生成补码选项的交集活动](assets/s_user_segmentation_inter.png)

有关配置和使用交叉点活动的详细信息，请参阅[提取联合数据（交叉点）](targeting-workflows.md#extract-joint-data--intersection-)。

如果要处理剩余群体，请选中&#x200B;**[!UICONTROL Generate complement]**&#x200B;选项。 补集将包含所有集客活动减去交集的结果的并集。 然后，将向活动添加其他叫客过渡，如下所示：

![具有两个叫客过渡的交叉点活动，结果和补码](assets/s_user_segmentation_inter_compl.png)

## 交集示例 {#intersection-example}

在以下示例中，交集的目的是计算三个简单查询共有的收件人以创建列表。

1. 在三个简单查询之后，插入&#x200B;**[!UICONTROL Intersection]** -type活动。

   在本例中，查询分别针对男性、居住在巴黎的收件人以及18至30岁的收件人。

1. 配置交集。 为此，请选择&#x200B;**[!UICONTROL Keys only]**&#x200B;协调方法，因为从查询生成的群体包含一致的数据。
1. 如果您已输入查询的其他数据，则可以通过选中相关框来选择仅保留由收件人共享的数据。
1. 如果要使用其余数据（与查询相关，但不与它们的交集相关），请选中&#x200B;**[!UICONTROL Generate complement]**&#x200B;框。
1. 在交叉点结果后添加列表更新活动。 如果您也希望使用此项，您还可以将列表更新添加到补充中。
1. 执行工作流。 在此，两个收件人同时应用于所有三个输入的查询。 补码由五个收件人组成，他们只应用于三个查询中的一个或两个。

   交集结果将发送到第一个列表更新。 如果您已选择使用补充，它也会发送给第二次列表更新。

   ![三个查询馈送其结果和补码转至两个列表更新活动的交集](assets/intersection_example.png)

## 输入参数 {#input-parameters}

* 表名
* 架构

每个入站事件必须指定由这些参数定义的目标。

## 输出参数 {#output-parameters}

* 表名
* 架构
* recCount

这组三个值标识从交叉点生成的目标。 **[!UICONTROL tableName]**&#x200B;是记录目标标识符的表的名称，**[!UICONTROL schema]**&#x200B;是群体的架构（通常为&#x200B;**[!UICONTROL nms:recipient]**），**[!UICONTROL recCount]**&#x200B;是表中的元素数。
