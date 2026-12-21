---
product: campaign
title: Campaign工作流热图
description: 使用Workflow HeatMap监控工作流
feature: Workflows, Heatmap
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: aeb35076-2f0d-456d-8562-be69e7e902eb
TQID: 'https://experienceleague.adobe.com/7-PYfeX9J1RnXdjB4eTOBjZT2GMaYz6t3oi8o-ABoV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ee25c34b-ea50-427b-9369-ba0a160f7d70
    internal-label: HeatMap
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1345'
ht-degree: 2%
---
# 工作流热图 {#workflow-heatmap}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何以Campaign管理员的身份自定义和解释Workflow HeatMap，以便您可以监控实例上的负载、相应地规划工作流并查找可能会降低活动速度的最长工作流。

>[!ENDSHADEBOX]

Campaign Workflow HeatMap以颜色编码的图形形式表示当前运行的所有工作流。 它仅适用于&#x200B;**Campaign管理员**。

## 工作流热图入门 {#about-the-workflow-heatmap}

Workflow HeatMap提供了并发工作流数的快速概览，从而使Adobe Campaign平台管理员能够监控实例的负载并相应地计划工作流。

更准确地说，它可以帮助平台管理员：

* 查看和了解并发工作流
* 按持续时间筛选工作流，以查看哪些工作流可能遇到问题
* 按持续时间筛选活动，以查看哪些活动可能会遇到问题
* 轻松查找个别工作流和所有相关活动（及持续时间）
* 按工作流类型筛选：[技术工作流](technical-workflows.md)或[营销活动工作流](campaign-workflows.md)
* 查找要分析的特定工作流

>[!NOTE]
>
>除了&#x200B;**工作流热图**&#x200B;之外，您还可以创建工作流，以便监视一组工作流的状态并向主管发送定期消息。 有关详细信息，请参阅[专用部分](workflow-supervision.md)。

使用工作流热图需要很好地了解以下概念：[工作流](about-workflows.md)、[活动](activities.md)和[工作流最佳实践](workflow-best-practices.md)。

## 自定义工作流热图 {#using-the-heatmap}

>[!NOTE]
>
>如果工作流热图中未显示任何数据，请单击&#x200B;**[!UICONTROL Load data]**&#x200B;按钮。

1. 转到&#x200B;**[!UICONTROL Monitoring]**&#x200B;并单击&#x200B;**[!UICONTROL Workflow HeatMap]**&#x200B;链接以显示&#x200B;**[!UICONTROL Campaign Workflow HeatMap]**&#x200B;页面。

   ![选定了Workflow HeatMap链接的“监控”选项卡，打开Campaign Workflow HeatMap网格。](assets/wkf_monitoring_path.png)

1. 单击日历以选择日期。

   默认情况下，该页面显示当天的工作流活动。 您可以更改并选择过去的任何一天。

   >[!NOTE]
   > 
   >默认情况下，工作流热图时区是为当前管理员用户定义的时区。 例如，如果您与正在处理的营销用户不在同一区域，则可能需要更改此设置。

1. 单击 **[!UICONTROL Filters]** 按钮。

   ![带有“帮助和加载数据”旁边高亮显示的过滤器按钮的营销活动工作流热图页面。](assets/wkf_monitoring_filters.png)

1. 使用滑块设置从0秒到1小时的最短持续时间。 这使您能够仅搜索运行时间超过特定秒数或分钟数的工作流。

   ![HeatMap过滤器面板的最小持续时间滑块设置为30分钟，位于“工作流”和“工作流类型”字段上方。](assets/wkf_monitoring_filters_duration.png)

1. 您还可以从&#x200B;**[!UICONTROL Workflows]**&#x200B;下拉列表中选择特定的工作流。

   ![HeatMap筛选器中的“工作流”下拉列表显示了所有、数据库清理、预测和其他工作流。](assets/wkf_monitoring_filters_workflows.png)

   >[!NOTE]
   >
   >已应用&#x200B;**[!UICONTROL Min duration]**&#x200B;筛选器。 如果找不到特定工作流，请将最短持续时间重置为0，以便所有工作流都显示在列表中。

1. 您也可以在&#x200B;**[!UICONTROL Workflow type]**&#x200B;上筛选：

   * **[!UICONTROL Technical]**：只显示[内置的技术工作流](technical-workflows.md)和[数据管理工作流](targeting-workflows.md#data-management)。
   * **[!UICONTROL Marketing]**：仅显示链接到营销活动（称为[营销活动工作流](campaign-workflows.md)）的工作流。

1. 要按名称搜索特定工作流，您还可以使用&#x200B;**[!UICONTROL Workflow name filter]**&#x200B;字段。

1. 如果在这段时间内编辑了一些工作流，请单击&#x200B;**[!UICONTROL Reload data]**&#x200B;按钮以刷新网格中显示的数据。

## 解释工作流热图 {#reading-the-heatmap}

Campaign Workflow HeatMap是从左上到右下自然可读的网格，允许查找颜色编码范围从绿色到红色的“热区”。

* 较暗的红细胞对应于同时运行大量工作流的期间。
* 灰色单元格对应于没有工作流运行时的期间。

要了解如何应用颜色代码以及如何在HeatMap中导航，请单击&#x200B;**[!UICONTROL Help]**&#x200B;按钮。

![HeatMap帮助面板列出了键盘控件和颜色图例，从1工作流绿色到50工作流红色。](assets/wkf_monitoring_legend.png)

每一行表示一天中的一小时，每个单元格表示该小时中的5分钟。

该网格显示在这些5分钟时段中的每一个时段内同时运行的所有工作流。

在下面的示例中，在早上8点到早上8:05点之间，有三个工作流正在运行（无论其各自的持续时间如何）：

![突出显示了08h行、00m列单元格的HeatMap网格，显示凌晨8点到上午8:05之间运行的三个工作流。](assets/wkf_monitoring_ex_8am.png)

1. 单击彩色单元格以显示此期间运行的所有并发工作流的详细信息。

   ![选择了08h单元格的热图，并且有一个表列出了具有活动和持续时间的三个并发工作流。](assets/wkf_monitoring_details.png)

   对于每个工作流，将列出它包含的所有活动及其持续时间。

1. 单击工作流ID或名称，直接打开工作流。
1. 要返回&#x200B;**[!UICONTROL Campaign Workflow HeatMap]**&#x200B;视图，请单击&#x200B;**[!UICONTROL Home]**&#x200B;按钮。

## 用例：使用热图执行操作 {#use-cases--using-the-heatmap-to-take-actions}

在以下两种主要情况下，Campaign Workflow HeatMap可能会很有用。

### 减少并发工作流数量 {#reducing-the-number-of-concurrent-workflows}

作为Campaign管理员，工作流HeatMap可以帮助您了解实例的负载并在适当的时候规划现有或新工作流。

1. 从&#x200B;**[!UICONTROL Campaign Workflow HeatMap]**&#x200B;视图中，单击&#x200B;**[!UICONTROL Filters]**&#x200B;按钮。
1. 将持续时间设置为几秒或几分钟。
1. 通过增加持续时间过滤器，排除无关紧要的最短工作流。

   ![持续时间滑块最小设置为3分钟（189秒）的HeatMap过滤器，以排除最短的工作流。](assets/wkf_monitoring_short_duration.png)

1. 浏览结果以了解实例上的负载并采取适当的操作：

   * 如果您遇到性能问题，并且在网格中显示一个或多个红单元格，请考虑更改多个工作流的开始时间。 要求营销用户将手动工作流从繁忙（“热点”）时段移动到更多可用时段。 这应该会保持一天中活动的稳定水平。
   * 要避免出现峰值并防止实例过载，请在规划新工作流之前查看热图并选择最佳时间。 考虑与网格中灰色或绿色单元格对应的时隙以启动新工作流。

### 查找长时间运行的影响性能的工作流 {#finding-long-running-workflows-that-impact-performance}

作为Campaign管理员，Workflow HeatMap可帮助您找到最长的工作流，这些工作流可能会降低活动的速度。

1. 从&#x200B;**[!UICONTROL Campaign Workflow HeatMap]**&#x200B;视图中，单击&#x200B;**[!UICONTROL Filters]**&#x200B;按钮。
1. 将持续时间设置为1小时。

   ![持续时间最小滑块设置为最大1小时（3600秒）的HeatMap过滤器。](assets/wkf_monitoring_long_duration.png)

1. 通过减少&#x200B;**[!UICONTROL Min duration]**&#x200B;筛选器包含更多结果。
1. 浏览结果以找出最长的工作流，这些工作流可能会对服务器和数据库资源（CPU、RAM、网络、IOPS等）产生更大的影响。
1. 采取适当措施：

   * 建议营销用户拆分最长的工作流，以减少处理时间。
   * 开始更深入地分析特定工作流和特定活动（例如JavaScript、导入、导出等），以隔离问题并更轻松地解决问题。

## 使用HeatMap改进工作流规划 {#example--using-the-heatmap-to-improve-workflow-planning}

以下示例显示了使用Adobe Campaign Workflow HeatMap时，如何提高规划效率以及如何提高性能。

在这种情况下，许多用户抱怨工作流性能。 您需要检查哪些因素会降低活动的速度，以及如何解决问题。

1. 转到&#x200B;**[!UICONTROL Monitoring]**&#x200B;并单击&#x200B;**[!UICONTROL Workflows]**&#x200B;链接以显示&#x200B;**[!UICONTROL Campaign Workflow HeatMap]**&#x200B;页面。
1. 将&#x200B;**[!UICONTROL Min duration]**&#x200B;筛选器设置为5分钟。
1. 将&#x200B;**[!UICONTROL Workflow type]**&#x200B;筛选器设置为&#x200B;**[!UICONTROL Marketing]**。
1. 在HeatMap网格中，观察以下内容：

   ![HeatMap网格，无持续时间过滤器，10小时行中峰值为50个工作流，14小时后有几个单元格。](assets/wkf_monitoring_without.png)

   * 上午10点，50个持久的（超过5分钟）营销活动工作流正在运行。
   * 其中大多数具有挂起状态（默认情况下，并发限制设置为20）。
   * 挂起的工作流需要每天手动重新启动。
   * 性能低。

1. 与其让五十个工作流从上午10点开始，不如在一天中的其余时间平均分配工作流的开始时间。
1. 返回&#x200B;**[!UICONTROL Campaign Workflow HeatMap]**&#x200B;页面并单击&#x200B;**[!UICONTROL Reload data]**&#x200B;按钮。
1. 现在，请注意以下事项：

   ![应用了持续时间过滤器的热图网格，显示不同的分布，峰值减少到18个工作流。](assets/wkf_monitoring_with.png)

   * 上午10点，只有18个持久的活动工作流仍在运行。
   * 没有更多工作流处于待处理状态（并发限制仍设置为20）。
   * 工作流的开始时间平均分布在一天当中。
   * 没有更多用户抱怨性能问题。
