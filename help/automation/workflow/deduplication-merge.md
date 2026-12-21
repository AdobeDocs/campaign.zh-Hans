---
title: 使用外部重复数据删除活动的合并功能
description: 了解如何使用重复数据删除活动的合并功能
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ee201cfd-a351-41d8-a5ad-2f2e538dc643
TQID: 'https://experienceleague.adobe.com/kGX1fF3yFVneX-HV67BJtS-h2v-HNhG9cXHH7wRw2Tw'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '785'
ht-degree: 9%
---
# 使用外部重复数据删除活动的合并功能 {#deduplication-merge}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何激活合并功能、配置要合并的字段的规则以及查看合并记录，以便定义要合并到单个结果数据记录中的一组字段。

>[!ENDSHADEBOX]

## 关于此用例 {#about-this-use-case}

此用例描述了如何在&#x200B;**[!UICONTROL Deduplication]**&#x200B;活动中使用&#x200B;**[!UICONTROL Merge]**&#x200B;功能。

有关此功能的详细信息，请参阅[将字段合并为单个数据记录](deduplication.md#merging-fields-into-single-record)。

**[!UICONTROL Deduplication]**&#x200B;活动用于从数据集中删除重复行。 在此使用案例中，根据Email字段重复了以下显示的数据。

| 上次修改日期 | 名字 | 姓氏 | 电子邮件 | 手机 | 电话 |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | 罗伯特 | 提斯纳 | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | 鲍比 | 提斯纳 | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | 鲍勃 |  | bob@mycompany.com | | 888-888-8888 |

利用重复数据删除活动的&#x200B;**[!UICONTROL Merge]**&#x200B;功能，您可以为重复数据删除配置一组规则，以定义要合并到单个结果数据记录中的一组字段。 例如，如果有一组重复记录，则可以选择保留最早的电话号码或最近的名称。

## 激活合并功能 {#activating-merge}


要启用合并功能，您首先需要配置&#x200B;**[!UICONTROL Deduplication]**&#x200B;活动。 为此，请执行以下步骤：

1. 打开活动，然后单击&#x200B;**[编辑配置]**&#x200B;链接。

1. Select要用于重复数据删除的协调字段，然后单击&#x200B;**[!UICONTROL Next]**。 在本例中，我们要根据电子邮件字段删除重复项。

   ![已选择收件人且已选择电子邮件协调字段的重复数据删除目标维度窗口。](assets/uc_merge_edit.png)

1. 单击&#x200B;**[!UICONTROL Advanced parameters]**&#x200B;链接，然后激活&#x200B;**[!UICONTROL Merge records]**&#x200B;和&#x200B;**[!UICONTROL Use several record merging criteria]**&#x200B;选项。

   ![带有合并记录和使用多个记录合并条件选项的“重复数据删除参数”对话框已选中。](assets/uc_merge_advanced_parameters.png)

1. **[!UICONTROL Merge]**&#x200B;选项卡已添加到&#x200B;**[!UICONTROL Deduplication]**&#x200B;配置屏幕中。 我们将使用此选项卡指定在执行重复数据删除时要合并的数据。

## 配置要合并的字段 {#configuring-rules}

以下是我们要用于将数据合并到单个记录的规则：

* 保留最新名称（名字和姓氏字段），
* 保留最新的手机，
* 保留最旧的电话号码，
* 组中的所有字段都必须不为null才符合最终记录的条件。

要配置这些规则，请执行以下步骤：

1. 打开&#x200B;**[!UICONTROL Merge]**&#x200B;选项卡，然后单击&#x200B;**[!UICONTROL Add]**&#x200B;按钮。

   ![重复数据删除活动的“合并”选项卡，在合并数据的空列表上方使用“添加”按钮。](assets/uc_merge_add.png)

1. 指定要合并的字段组的标识符和标签。

   ![要合并的Select数据的标识符和标签步骤，其中输入了标识符名称和标签名称。](assets/uc_merge_identifier.png)

1. 指明选择要考虑的记录的条件。

   ![用于选择要合并的记录的筛选步骤（条件为“名字”不为空和“姓氏”不为空）。](assets/uc_merge_filter.png)

1. 对上次修改日期进行排序，以便选择最近名称。

   ![按降序排序修改日期的步骤以选择最近的记录。](assets/uc_merge_sort.png)

1. Select要合并的字段。 在本例中，我们希望保留名字和姓氏字段。

   ![选择名字和姓氏作为输出列的要保留的字段。](assets/uc_merge_keep.png)

1. 这些字段将添加到要合并的数据集，并且新元素将添加到工作流架构。

   重复这些步骤以配置手机和电话字段。

   ![合并选项卡列出了合并的组名称、手机和电话及其别名和启用条件。](assets/dedup8.png)

   ![架构选项卡，其中显示了通过移动节点、名称节点和电话节点生成的重复数据删除数据结构。](assets/dedup9.png)

## 结果 {#results}

配置这些规则后，将在&#x200B;**[!UICONTROL Deduplication]**&#x200B;活动结束时收到以下数据。

| 修改日期 | 名字 | 姓氏 | 电子邮件 | 手机 | 电话 |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | 罗伯特 | 提斯纳 | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | 鲍比 | 提斯纳 | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | 鲍勃 |  | bob@mycompany.com | | 888-888-8888 |

根据之前配置的规则，从这三条记录中合并结果。 经过比较，得出使用最新姓名、手机以及原始电话号码的结论。

| 名字 | 姓氏 | 电子邮件 | 手机 | 电话 |
|------------|-----------|-------|--------------|------|
| 鲍比 | 提斯纳 | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

>[!NOTE]
>
> 请注意，已合并的名字是“Bobby”，因为我们已经配置了由名字和姓氏字段组成的“Name”规则。
>
>因此，无法考虑“Bob”（最近的名字），因为其关联的姓氏字段为空。 最新的名字和姓氏组合被合并到最终记录中。
