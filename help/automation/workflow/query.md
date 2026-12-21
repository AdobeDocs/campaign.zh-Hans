---
product: campaign
title: 查询
description: 了解有关查询工作流活动的更多信息
feature: Workflows, Targeting Activity, Query Editor
role: User, Developer
exl-id: 717e4f7c-3a8e-4930-9a06-b7412d6e1675
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/52OZPf93IeD62Vo1-G68JRoM9aeIK1Qgbw885s9eHnI'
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
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1954'
ht-degree: 1%
---
# 查询{#query}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何构建一个查询来选择一个目标，向其中添加数据并应用联接和索引的最佳实践，以便您可以限制数据库的工作量并改善用户体验。

>[!ENDSHADEBOX]

## 创建查询 {#creating-a-query}

通过查询，您可以根据条件选择目标。 您可以将区段代码关联到查询结果并在其中插入附加数据。
了解如何通过[查询收件人表](querying-recipient-table.md)中的用例构建查询。 另请参阅有关[查询编辑器](../../v8/start/query-editor.md)的部分。

![包含“编辑查询”、“添加数据”、“编辑其他数据和结果标签”和“段代码”字段的“查询活动”对话框。](assets/query-activity.png){width="70%" align="center" zoomable="yes"}

>[!NOTE]
>
>Adobe Campaign Web用户界面提供了一个功能强大的查询建模器，可简化根据各种条件筛选数据库以选择特定目标的过程，从而使您能够更轻松地创建和管理查询。 要了解有关Web UI查询建模器的更多信息，请参阅[Adobe Campaign Web UI文档](https://experienceleague.adobe.com/zh-hans/docs/campaign-web/v8/query-database/query-modeler-overview){target=_blank}。

**[!UICONTROL Edit query...]**&#x200B;链接允许您按以下方式定义群体的定位类型、限制和选择标准：

1. Select定位和过滤维度。 默认情况下，目标是从收件人中选择的。 限制过滤器的列表与用于投放定位的筛选器相同。

   定向维度与我们将处理的元素类型（例如，操作定向的群体）一致。

   通过筛选维度，可以收集这些元素，例如与目标人员相关的信息（合同、完全和最终结算等）。

   有关详细信息，请参阅[定位和筛选维度](targeting-workflows.md#targeting-and-filtering-dimensions)。

   ![定位和筛选维度步骤，将收件人作为定位维度，将收件人作为筛选维度。](assets/targeting-filtering-dimensions.png){width="70%" align="center" zoomable="yes"}

   查询可以基于来自集客过渡的数据，如有必要，可在选择定位和筛选维度时选择&#x200B;**[!UICONTROL Temporary schema]**。

   ![选定了“临时架构”选项且已选定架构查询A的定位和筛选维度步骤。](assets/query_temporary_table.png){width="70%" align="center" zoomable="yes"}

1. 使用向导定义群体。 要输入的字段可以因目标类型而异。 您可以使用&#x200B;**[!UICONTROL Preview]**&#x200B;选项卡预览符合当前条件的目标群体。

   ![查询筛选器步骤，其中包含已选为标准的文件夹、投放和信息服务，以及“预览”选项卡。](assets/query-sample.png){width="70%" align="center" zoomable="yes"}

1. 如果您已在步骤1中选择&#x200B;**[!UICONTROL Filtering conditions]**&#x200B;或使用&#x200B;**[!UICONTROL Filters]** > **[!UICONTROL Advanced filter...]**&#x200B;选项，则以后必须手动添加筛选条件。

   您还可以通过选中相应的框来添加数据分组条件。 要实现此目的，筛选维度必须与查询的定向维度不同。 有关分组的详细信息，请参阅此[部分](query-grouping-management.md)。

   您还可以使用[表达式生成器](../../v8/start/filter-conditions.md#using-and--or--except)并将它与逻辑选项AND、OR和EXCEPT组合来添加更多标准。

   如果您希望稍后重复使用过滤器，请保存该过滤器。

## 添加数据 {#adding-data}

通过附加列，可收集有关定向群体的其他信息，如合同编号、新闻稿订阅或来源。 此数据可以存储在Adobe Campaign数据库或外部数据库中。

**[!UICONTROL Add data...]**&#x200B;链接允许您选择要收集的附加数据。

![查询活动对话框，突出显示了“补充信息”部分中的“添加数据”链接。](assets/wf_add_data_link.png){width="70%" align="center" zoomable="yes"}

首先，选择要添加的数据类型：

![附加数据向导，其选项数据链接到筛选维度、外部数据和优惠建议。](assets/wf_add_data_1st_option.png){width="70%" align="center" zoomable="yes"}

* Select **[!UICONTROL Data linked to the filtering dimension]**&#x200B;以选择Adobe Campaign数据库中的数据。
* Select **[!UICONTROL External data]**&#x200B;以从外部数据库添加数据。 仅当您购买了&#x200B;**联合数据访问**&#x200B;选项时，此选项才可用。 有关详细信息，请参阅[访问外部数据库(FDA)](accessing-an-external-database-fda.md)。
* Select **[!UICONTROL An offer proposition]**&#x200B;选项以添加一组列，用于存储优惠引擎生成的最佳建议。 此选项仅在您已购买&#x200B;**交互**&#x200B;模块时才可用。

如果平台上未安装可选模块，则不会显示此阶段。 你将被直接带往下一个阶段。

要从Adobe Campaign数据库添加数据，请执行以下操作：

1. Select您要添加的数据类型。 这可以是属于筛选维度的数据或存储在链接表中的数据。

   ![Select字段，用于添加包含所选筛选维度的数据和链接到筛选维度的数据的步骤。](assets/query_add_columns.png){width="70%" align="center" zoomable="yes"}

1. 如果数据属于查询的过滤维度，则只需在可用字段列表中选择该数据，即可在输出列中显示该数据。

   ![要添加步骤的数据，将收件人字段列为可用字段和所选的输出列，包括公司。](assets/wf_add_data_field_selection.png){width="70%" align="center" zoomable="yes"}

   您可以添加：

   * 根据从目标群体或聚合（上个月内的待定购买次数、收据平均金额等）中获得的数据计算的字段。 例如，转到[Select数据](targeting-workflows.md)。
   * 使用输出列列表右侧的&#x200B;**[!UICONTROL Add]**&#x200B;按钮创建的新字段。

     您还可以添加信息集合，例如合同列表、最近5次投放等。收藏集与字段一致，这些字段可以为同一用户档案具有多个值（1-N关系）。 有关详细信息，请参阅[编辑其他数据](targeting-workflows.md#edit-additional-data)。

要添加链接到目标群体的信息集合，请执行以下操作：

1. 在向导的第一步，选择&#x200B;**[!UICONTROL Data linked to the filtering dimension]**&#x200B;选项：
1. Select包含要收集信息的表，然后单击&#x200B;**[!UICONTROL Next]**。

   ![要添加步骤的Select字段，其中数据链接到选定的筛选维度以及链接表的树。](assets/wf_add_data_linked_table.png){width="70%" align="center" zoomable="yes"}

1. 如有必要，请在&#x200B;**[!UICONTROL Data collected]**&#x200B;字段中选择一个值，以指定要保留的集合的元素数。 默认情况下，将恢复集合中的所有行，然后根据在以下步骤中指定的条件进行筛选。

   * 如果集合的单个元素与此集合的过滤条件一致，请在&#x200B;**[!UICONTROL Data collected]**&#x200B;字段中选择&#x200B;**[!UICONTROL Single row]**。

     >[!IMPORTANT]
     >
     >此模式会优化由于集合元素上的直接连接而生成的SQL查询。
     >
     >如果不满足初始条件，则结果可能有缺陷（缺少线或线重叠）。

   * 如果选择恢复多行(**[!UICONTROL Limit the line count]**)，则可以指定要收集的行数。
   * 如果收集的列包含聚合，例如声明的失败次数、网站上的平均支出等等，则可以使用&#x200B;**[!UICONTROL Aggregates]**&#x200B;值。

   打开数据收集列表的![常规参数步骤：所有行，限制行数，聚合，合并。](assets/query_add_collection_param.png){width="70%" align="center" zoomable="yes"}

1. 指定集合的子选择。

   ![条件标签的集合的筛选步骤包含给定日期之后的优惠和创建日期。](assets/query_add_columns_collection_filter.png){width="70%" align="center" zoomable="yes"}

1. 如果已选择&#x200B;**[!UICONTROL Limit the line count]**&#x200B;选项，请定义所收集数据的过滤顺序。 一旦收集的行数超过您指定的要保留的行数，则筛选顺序允许您指定要保留的行。

## 示例：基于简单收件人属性定向 {#example--targeting-on-simple-recipient-attributes}

在以下示例中，查询试图识别居住在法国的18至30岁的男子。 例如，此查询将用于旨在使其成为排他选件的工作流中。

>[!NOTE]
>
>在[查询收件人表](querying-recipient-table.md)中提供了其他查询示例。

1. 命名您的查询，然后选择&#x200B;**[!UICONTROL Edit query...]**&#x200B;链接。
1. 可用筛选器类型列表中的Select **[!UICONTROL Filtering conditions]**。
1. 为建议的目标输入不同的标准。 此处使用AND选项组合标准。 要包含在选择中，收件人必须满足以下四个条件：

   * 标题为“先生”的收件人（也可以使用&#x200B;**性别**&#x200B;字段并选择&#x200B;**男性**&#x200B;作为值找到）。
   * 年龄在30岁以下的收件人。
   * 18岁以上的收件人。
   * 居住在法国的收件人。

   ![性别等于男性、年龄从18岁到30岁、美国地区等于西部的查询筛选器。](assets/query_example.png){width="70%" align="center" zoomable="yes"}

   您可以查看与您的条件组合匹配的SQL：

   ![根据有关性别、年龄和地区的筛选条件生成的本机SQL查询。](assets/query_example_sql.png){width="70%" align="center" zoomable="yes"}

1. 您可以通过预览在相关选项卡中与您的查询匹配的收件人，来检查您的标准是否正确：

   ![查询的“预览”选项卡，其中列出三个匹配的收件人，计数为3。](assets/query_example_preview.png){width="70%" align="center" zoomable="yes"}

1. 保存您的筛选器，以便日后通过单击&#x200B;**[!UICONTROL Finish]** > **[!UICONTROL OK]**&#x200B;再次使用这些筛选器。
1. 通过向工作流中添加其他活动来继续编辑工作流。 启动查询并完成上一个查询步骤后，将显示找到的收件人数量。 您可以使用鼠标弹出菜单显示更多详细信息（右键单击过渡> **[!UICONTROL Display the target...]**）。

   ![带有标记为3的叫客过渡的工作流查询活动 — 显示找到的收件人数量的结果。](assets/query_example_result.png){width="70%" align="center" zoomable="yes"}

## 输出参数 {#output-parameters}

* 表名
* 架构
* recCount

这组三个值标识查询所定向的群体。 **[!UICONTROL tableName]**&#x200B;是记录目标标识符的表的名称，**[!UICONTROL schema]**&#x200B;是群体的架构（通常为nms:recipient），**[!UICONTROL recCount]**&#x200B;是表中的元素数。

此值是工作表的模式。 此参数对于具有&#x200B;**[!UICONTROL tableName]**&#x200B;和&#x200B;**[!UICONTROL schema]**&#x200B;的所有过渡都有效。

## 优化查询 {#optimizing-queries}

以下部分提供了优化在Adobe Campaign上运行的查询的最佳实践，以限制数据库上的工作负载并改善用户体验。

### 联接和索引 {#joins-and-indexes}

* 高效的查询依赖于索引。
* 对所有连接使用索引。
* 在架构上定义链接将确定连接条件。 链接表的主键上应有一个唯一索引，并且联接应位于此字段上。
* 通过在数字字段而不是字符串字段上定义键来执行联接。
* 避免执行外连接。 只要有可能，请使用Zero ID记录实现外部连接功能。
* 对连接使用正确的数据类型。

  确保`where`子句与字段的类型相同。

  常见的错误是： `iBlacklist='3'`，其中`iBlacklist`是数字字段，`3`表示文本值。

  确保您知道查询的执行计划。 避免进行完整的表扫描，特别是对于每分钟运行的实时查询或近乎实时的查询。

### 功能 {#functions}

* 请注意类似`Lower(...)`的功能。 当使用Lower函数时，不使用Index。
* 仔细检查使用“like”指令或“upper”或“lower”指令的查询。 将“Upper”应用于用户输入，而不是数据库字段。

### 过滤维度 {#filtering-dimensions}

使用查询的筛选维度，而不是使用“存在方式”运算符。

![存在使用收件人投放日志(broadLog)的筛选条件，例如，内部名称等于投放。](assets/optimize-queries-filtering.png){width="70%" align="center" zoomable="yes"}

在查询中，过滤器中的“存在”条件无效。 它们等同于SQL中的子查询：

`select iRecipientId from nmsRecipient where iRecipientId IN (select iRecipientId from nmsBroadLog where (...))`

最佳实践是改用查询的筛选维度：

![将筛选维度设置为收件人投放日志的维度收件人作为目标。](assets/optimize-queries-filtering2.png){width="70%" align="center" zoomable="yes"}

SQL中过滤维度的等效项是内部联接：

`select iRecipientId from nmsRecipient INNER JOIN nmsBroadLog ON (...)`

有关筛选维度的详细信息，请参阅[构建工作流](build-a-workflow.md)。

### 架构 {#architecture}

* 构建开发平台，其卷、参数和架构与生产平台相似。
* 对开发和生产环境使用相同的值。 请尽量使用相同的方式：

  * 操作系统，
  * 版本，
  * 数据，
  * 应用程序，
  * 卷。

  >[!NOTE]
  >
  >在开发环境中工作的功能可能无法在数据可能不同的生产环境中工作。 尝试识别主要差异以预测风险并准备解决方案。

* 进行与目标卷匹配的配置。 大型卷需要特定的配置。 适用于100,000个收件人的配置可能无法适用于10,000,000个收件人。

  考虑系统启用后的扩展方式。 不能因为某事物具有小规模运作而认为它适合大件作品。 应该使用与生产卷类似的卷进行测试。 您还应该评估在高峰时间、高峰日以及在整个项目周期内卷更改（调用的次数、数据库的大小）的影响。
