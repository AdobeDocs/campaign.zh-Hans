---
product: campaign
title: 列表更新
description: 列表更新
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: abb7f777-0b4a-4bf2-bcb6-32264f340a58
TQID: 'https://experienceleague.adobe.com/jUe51eJ7c3SJn-Lggdn4mmMzpdzsfckpY1FwpbswcxI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
source-wordcount: '573'
ht-degree: 1%
---
# 列表更新{#list-update}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在收件人列表中存储群体，使用计算名称创建列表，然后将其清除或添加到该列表，以便您可以在每次更新时控制列表的内容。

>[!ENDSHADEBOX]

**列表更新**&#x200B;活动将过渡中指定的群体存储在收件人列表中。

![已显式选择列表更新活动编辑器、列表文件夹和保存类型选项。](assets/s_user_segmentation_update_group.png)

可以从现有组的列表中选择该列表。

也可以使用&#x200B;**[!UICONTROL Create the list if necessary (Computed name)]**&#x200B;和&#x200B;**[!UICONTROL Create the list if necessary (Computed Folder and Name)]**&#x200B;选项创建它。 这些选项允许您选择您选择的标签来创建列表，以及稍后在其中保存该列表的文件夹。 通过插入动态字段或脚本，还可以自动生成标签。 标签右侧的弹出菜单中提供了不同的动态字段。

![列表更新活动，如有必要，选择创建列表（计算名称）并创建计算标签脚本。](assets/s_user_segmentation_update_list_calc.png)

如果该列表已存在，则将收件人添加到现有内容，除非您选中&#x200B;**[!UICONTROL Purge the list if it exists (otherwise add to the list)]**&#x200B;选项。 在这种情况下，将在更新之前删除列表的内容。

如果您希望创建或更新的列表使用收件人表以外的表，请选中&#x200B;**[!UICONTROL Create or use a list with its own table]**&#x200B;选项。

要使用该选项，必须在您的Adobe Campaign实例中配置相关的特定表。

通常，将目标保存在列表中会标记工作流的结尾。 因此，默认情况下，**[!UICONTROL List update]**&#x200B;活动没有叫客过渡。 选中&#x200B;**[!UICONTROL Generate an outbound transition]**&#x200B;选项以添加一个。

视频链接的![播放按钮图标。](assets/do-not-localize/how-to-video.png) [在视频中了解如何从资源管理器创建收件人列表](#video)

## 示例：列表更新 {#example--list-update}

在以下示例中，列表更新活动遵循一个查询，该查询针对的是居住在法国的30岁以上的男性。 列表最初将根据查询结果创建。 然后，每次从工作流中启动它时都会更新它。 例如，它可以定期用于针对营销活动的定向促销选件。

1. 在查询后直接添加&#x200B;**[!UICONTROL list update activity]**，然后打开它进行编辑。

   有关在工作流中创建查询的详细信息，请参阅[查询](query.md)。

1. 您可以为活动选择标签。
1. Select的&#x200B;**[!UICONTROL Create the list if necessary (Calculated name)]**&#x200B;选项显示，在执行第一个工作流后将创建列表，然后使用下列执行进行更新。
1. 在要保存列表的文件夹Select。
1. 输入列表的标签。 您可以插入动态字段以从列表中自动生成名称。 在此示例中，列表与查询具有相同的名称，以便轻松识别其内容。
1. 保留选中&#x200B;**[!UICONTROL Purge the list if it exists (otherwise add to the list)]**&#x200B;选项可删除不符合定位条件的收件人，并将新收件人插入到列表中。
1. 同时保持选中&#x200B;**[!UICONTROL Create or use a list with its own table]**&#x200B;选项。
1. 保持取消选中&#x200B;**[!UICONTROL Generate an outbound transition]**&#x200B;选项。
1. 单击&#x200B;**[!UICONTROL Ok]**，然后启动工作流。

   ![列表更新活动集以在“列表”文件夹中创建列表M_WestUS_18-30，并选中清除和重复使用。](assets/s_user_segmentation_update_list_calc_example.png)

   随后将创建或更新匹配的收件人列表。

## 输入参数 {#input-parameters}

* 表名
* 架构

标识要保存在组中的群体。

## 输出参数 {#output-parameters}

* groupId：组标识符。

## 教程视频 {#video}

本视频说明如何从资源管理器创建收件人列表。

>[!VIDEO](https://video.tv.adobe.com/v/27505?captions=chi_hans)

[此处](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=zh-Hans){target="_blank"}提供了其他Campaign操作方法视频。