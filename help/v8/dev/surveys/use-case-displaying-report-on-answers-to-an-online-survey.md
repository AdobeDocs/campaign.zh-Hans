---
product: campaign
title: 用例：显示在线调查的答案报告
description: 用例：显示在线调查的答案报告
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 1%
---
# 用例：显示在线调查的答案报告{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建在列表中收集调查答案的工作流、从列表中构建多维数据集以及创建包含数据透视表的报表，以便查看答案的细分。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>调查不适用于[Campaign FFDA部署](../../architecture/enterprise-deployment.md)。



可以使用专门的报告收集和分析Adobe Campaign调查的答案。

在以下示例中，我们希望收集在线调查的回答并将其显示在数据透视表中。

应用以下步骤：

1. 创建工作流以恢复调查答案并将其存储在列表中。
1. 使用列表中的数据创建多维数据集。
1. 使用数据透视表创建报表并查看答案的细分。

在开始使用此用例之前，您需要有权访问调查以及可分析的一组答案。

>[!NOTE]
>
>仅当您获得&#x200B;**调查管理器**&#x200B;选项时，才能实施此用例。 请核实您的许可协议。

## 步骤1 — 创建数据收集和存储工作流 {#step-1---creating-the-data-collection-and-storage-workflow}

要收集调查的答案，请应用以下步骤：

1. 创建工作流并放置&#x200B;**[!UICONTROL Answers to a survey]**&#x200B;活动。 有关使用此活动的详细信息，请参阅[使用收集的数据](publish-track-and-use-collected-data.md#using-the-collected-data)。
1. 编辑活动并选择要分析其答案的调查。
1. 启用&#x200B;**[!UICONTROL Select all the answer data]**&#x200B;选项以收集所有信息。

   ![在线调查工作流程中的调查回复活动，已选定调查并启用了Select所有回复数据。](assets/reporting_usecase_1_01.png)

1. Select要提取的列（在这种情况下，选择所有已存档字段）。 这些是包含答案的字段。

   ![用于选择要添加到输出列的已存档字段的Select额外列对话框。](assets/reporting_usecase_1_02.png)

1. 配置应答收集框后，放置&#x200B;**[!UICONTROL List update]**&#x200B;类型活动以保存数据。

   ![具有调查响应活动的工作流，该活动通过结果过渡链接到列表更新活动。](assets/reporting_usecase_1_04.png)

   在此活动中，指定要更新的列表并取消选中&#x200B;**[!UICONTROL Purge and re-use the list if it exists (otherwise add to the list)]**&#x200B;选项：将答案添加到现有表中。 此选项将允许您引用多维数据集中的列表。 每次更新都不会重新生成链接到列表的架构，这保证了使用此列表的多维数据集的完整性。

   ![使用“清除”来更新列表对话框，如果存在该列表选项，则重复使用该列表，这样会将答案添加到列表中。](assets/reporting_usecase_1_03.png)

1. 启动工作流以确认其配置。

   ![在线调查工作流程图及调查回复已连接到列表更新，准备开始。](assets/reporting_usecase_1_05.png)

   将创建指定的列表，该列表包含调查答案的架构。

1. 添加调度程序以自动每日收集答案并更新列表。

   中详细介绍了&#x200B;**[!UICONTROL List update]**&#x200B;和&#x200B;**[!UICONTROL Scheduler]**&#x200B;活动。

## 步骤2 — 创建多维数据集、其度量及其指示器 {#step-2---creating-the-cube--its-measures-and-its-indicators}

然后，可以创建立方并配置其度量：它们将用于创建将在报告中显示的指示器。 有关创建和配置多维数据集的详细信息，请参阅[多维数据集入门](../../reporting/gs-cubes.md)。

在本例中，多维数据集基于先前创建的工作流馈送的列表中的数据。

![Cube对话框回答联机调查使用选定列表和WEB代表列表作为事实列表。](assets/reporting_usecase_2_01.png)

定义要在报告中显示的维度和度量。 在这里，我们要显示合同日期和被申请人的国家/地区。

![包含“国家/地区”和“部门”的“多维数据集维度”选项卡，以及包含“已答复”、2016合同和2017合同的“度量”选项卡。](assets/reporting_usecase_2_02.png)

**[!UICONTROL Preview]**&#x200B;选项卡允许您控制报告的呈现。

## 第3步 — 创建报表并配置表中的数据布局 {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

然后，您可以基于此多维数据集创建报告，并处理数据和信息。

![使用“在线调查答案”多维数据集模板和“创建”按钮创建新报告页面。](assets/reporting_usecase_3_01.png)

根据您的需求调整信息以显示。

![按国家/地区列出的2016年和2017年在线调查报告表，行中包含“国家/地区”维度。](assets/reporting_usecase_3_02.png)
