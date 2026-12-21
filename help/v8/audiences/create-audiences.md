---
title: 在Campaign中创建配置文件受众
description: 了解如何创建列表和构建受众
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 6fbe5616-7b8b-4504-988b-2bbbfd062548
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/FOcEqR6kXaTUyLHSjaxXk2AhErFunD7JNokBzNiOJVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1026'
ht-degree: 10%
---
# 在列表中创建受众 {#create-segments}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建联系人列表、将过滤的联系人转换为列表以及使用工作流创建列表，以便生成一组要在投放操作中定位的静态联系人。

>[!ENDSHADEBOX]

使用Campaign列表创建和组织受众。

列表是一组静态的联系人，在投放操作中可以定位这些联系人，或在导入或其他工作流操作期间对其进行更新。 例如，通过查询从数据库中提取的群体可以存储为列表。

通过&#x200B;**[!UICONTROL Profiles and targets]**&#x200B;选项卡中的&#x200B;**[!UICONTROL Lists]**&#x200B;链接创建和管理列表。 这些列表基于默认的Adobe Campaign配置文件表(nms:recipient)。 [了解详情](../dev/datamodel.md#ootb-profiles)

![在“配置文件和目标”下显示现有列表和“创建”按钮的列表页面](assets/list-dashboard.png)

您可以使用工作流中的&#x200B;**更新列表**&#x200B;活动创建列表。 此活动会将生成的群体存储到列表中。 使用它创建新列表或更新现有列表。 要创建包含内置用户档案表以外的其他类型数据的列表，必须运行工作流。 例如，通过在访客表上使用查询，然后更新列表，您可以创建访客列表。 [了解详情](#create-a-list-wf)。

观看本视频，了解有关Adobe Campaign中列表管理的更多信息。

>[!VIDEO](https://video.tv.adobe.com/v/3426466?captions=chi_hans&quality=12)


## 创建联系人列表 {#create-a-list-of-contacts}

要创建联系人列表，请执行以下步骤：

1. 单击&#x200B;**[!UICONTROL Create]**&#x200B;按钮并选择&#x200B;**[!UICONTROL New list]**。

   ![使用“新建列表”选项在“列表”页面上创建菜单](assets/new-list.png)

1. 在列表创建窗口的&#x200B;**[!UICONTROL Edit]**&#x200B;选项卡中输入信息。

   ![列表创建窗口的编辑选项卡，包含标签、内部名称、列表类型、架构和文件夹字段](assets/list-details.png)

   * 在&#x200B;**[!UICONTROL Label]**&#x200B;字段中输入列表名称，并根据需要更改内部名称。
   * 添加此列表的描述。
   * 可指定失效日期：达到此日期后，会清空并自动删除此列表。


1. 在&#x200B;**[!UICONTROL Content]**&#x200B;选项卡中，单击&#x200B;**[!UICONTROL Add]**&#x200B;以选择属于该列表的用户档案。

   ![使用从数据集文件夹中选择的多个收件人将收件人添加到列表对话框](assets/add-profiles-to-a-list.png)

   您可以使用&#x200B;**[!UICONTROL Create]**&#x200B;图标创建新配置文件并将其直接从此窗口添加到列表中。 该用户档案也会被添加到数据库中。

1. 单击&#x200B;**[!UICONTROL Save]**&#x200B;保存列表。 然后系统会将其添加到列表概要中。


## 将过滤的联系人转换为列表 {#convert-data-to-a-list}

您可以选择配置文件并将它们添加到列表中。 要执行此操作，请按照以下步骤进行：

1. 在Campaign Explorer中，选择用户档案并右键单击。

   可以筛选这些配置文件以满足特定条件。

1. 选择 **[!UICONTROL Actions > Associate selection with a list...]**。

   ![具有“将选定内容与列表关联”选项的“操作”菜单（针对选定的收件人）](assets/add-selection-to-a-list.png)

1. Select现有列表或创建新列表，然后单击&#x200B;**[!UICONTROL Next]**。

   ![已选定列表且“下一步”按钮为“收件人和列表向导”的“Select”列表步骤](assets/select-the-list.png)

1. 单击 **[!UICONTROL Start]** 按钮。

   ![使用“重新创建列表”选项和“开始”按钮在向导的列表步骤中记录](assets/record-a-list.png)

使用&#x200B;**[!UICONTROL Recreate the list]**&#x200B;选项Select以从列表中删除现有内容并优化列表的创建（无需查询即可验证用户档案是否已链接到列表）。

如果取消选中&#x200B;**[!UICONTROL No trace of this job is saved in the database]**&#x200B;选项，则可以选择（或创建）执行文件夹，其中将存储链接到此进程的信息。

通过窗口的上半部分，您可以监视执行情况。 使用&#x200B;**[!UICONTROL Stop]**&#x200B;按钮可停止该进程。 已处理的联系人将会链接到列表。

执行完成后，访问&#x200B;**[!UICONTROL Profiles and Targets > Lists]**&#x200B;菜单并选择列表： **[!UICONTROL Content]**&#x200B;选项卡显示链接到此列表的用户档案。


## 使用工作流创建列表  {#create-a-list-wf}

您可以使用&#x200B;**[!UICONTROL List update]**&#x200B;活动创建列表或向收件人列表添加群体。

在以下示例中，您将创建一个25到40之间的所有收件人的列表。

1. Select **[!UICONTROL Profiles and targets]**&#x200B;和&#x200B;**[!UICONTROL Targeting workflows]**，然后从&#x200B;**[!UICONTROL Create]**&#x200B;按钮创建新工作流。
1. 输入此工作流的标签，例如“25-40位联系人”，添加说明，然后单击&#x200B;**[!UICONTROL Next]**。

   ![定位工作流中新增了为25-40个联系人填写了标签和说明的工作流对话框](assets/targeting-wf-sample.png)

1. 插入&#x200B;**[!UICONTROL Query]**&#x200B;活动以定义目标群体，并编辑查询。

   ![具有编辑查询链接的查询活动以及具有过滤条件的定位和过滤维度步骤](assets/targeting-wf-edit-query.png)

1. 定义筛选条件，如下所示：

   年龄大于或等于25岁且小于或等于40岁的查询的![筛选步骤](assets/targeting-wf-age-filter.png)

   在[本节](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=zh-Hans){target="_blank"}中了解如何在工作流中创建查询。

1. 为此查询添加标签并保存更改。
1. 添加&#x200B;**[!UICONTROL List update]**&#x200B;活动并进行编辑。

   ![使用列表创建和文件夹选项以及“确定”按钮，列出工作流中的更新活动设置](assets/list-update-activity.png)

1. 输入活动的标签。
1. Select的&#x200B;**[!UICONTROL Create the list if necessary (Computed name)]**&#x200B;选项显示，在执行第一个工作流后将创建列表，然后使用下列执行进行更新。
1. Select文件夹，并为列表输入标签。
1. Select **[!UICONTROL Database of the targeting dimension]**&#x200B;以存储表。
1. 保留选中&#x200B;**[!UICONTROL Purge the list if it exists (otherwise add to the list)]**&#x200B;选项可删除不符合定位条件的收件人，并将新收件人插入到列表中。
1. 同时保持选中&#x200B;**[!UICONTROL Create or use a list with its own table]**&#x200B;选项。
1. 保持取消选中&#x200B;**[!UICONTROL Generate an outbound transition]**&#x200B;选项。
1. 单击&#x200B;**[!UICONTROL Ok]**，然后保存工作流。
1. 启动工作流。

   随后将创建匹配的收件人列表。 您可以从主页的&#x200B;**[!UICONTROL Lists]**&#x200B;条目访问此列表。

   ![列表页面，在顶部显示从“列表”条目访问的新25-40位联系人列表](assets/access-new-list.png)

   您可以通过向工作流添加调度程序使此工作流重复出现。 [了解详情](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/flow-control-activities/scheduler.html?lang=zh-Hans){target="_blank"}。

## 从列表中删除配置文件 {#remove-a-profile-from-a-list}

要从列表中删除配置文件，请编辑该列表，在&#x200B;**[!UICONTROL Content]**&#x200B;选项卡中选择该配置文件，然后单击&#x200B;**[!UICONTROL Delete]**&#x200B;图标。

## 删除配置文件列表 {#delete-a-list-of-profiles}

要删除列表，请从Campaign Explorer中浏览到该列表，选择它并右键单击。 选择&#x200B;**[!UICONTROL Delete]**。 警告消息会要求您确认此删除操作。

>[!NOTE]
>
>删除列表时，该列表上的用户档案不受影响，但会更新其用户档案中的数据。
