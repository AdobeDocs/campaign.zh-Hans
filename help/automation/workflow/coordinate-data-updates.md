---
product: campaign
title: 协调数据更新
description: 协调数据更新
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9faf7ee7-07c1-415b-b234-a945994792c7
TQID: 'https://experienceleague.adobe.com/DmafsXGIr-CWPruj9mDR-XmcnWHeMk75-Sm-70-aCk4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 3%
---
# 协调数据更新{#coordinating-data-updates}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用调度程序、测试活动和实例变量构建工作流，以便在执行其他更新操作之前检查更新进程是否已结束。

>[!ENDSHADEBOX]

此用例详细说明了如何创建工作流，以便您在使用多个工作流执行时管理伴随的更新。

目的是检查更新过程是否已在执行另一个更新操作之前结束。 为此，我们将设置一个实例变量，并让工作流测试实例是否正在运行，以决定是否继续执行工作流并执行更新。

![工作流：调度程序，是否正在运行？ 测试结束日期为“是”或“查询、更新数据和结束2”的结束日期为“否”](assets/uc_dataupdate_wkf.png)

此工作流由以下部分组成：

* **调度程序**&#x200B;活动，在特定频率上执行工作流。
* **测试**&#x200B;活动，用于检查工作流是否已执行。
* 如果工作流尚未执行，**查询**&#x200B;和&#x200B;**更新数据**&#x200B;活动，随后是&#x200B;**结束**&#x200B;活动，该活动将工作流实例变量重新初始化为false。
* **End**&#x200B;活动（如果工作流已在执行）。

要构建工作流，请执行以下步骤：

1. 添加&#x200B;**调度程序**&#x200B;活动，然后根据需要配置其频率。
1. 添加&#x200B;**Test**&#x200B;活动以检查工作流是否已执行，然后如下所示对其进行配置。

   >[!NOTE]
   >
   >“isRunning”是我们为本示例选择的实例变量名称。 这不是内置变量。

   ![正在运行？ 测试活动，其条件为instance.vars.isRunning，默认分支标记为No.](assets/uc_dataupdate_test.png)

1. 将&#x200B;**End**&#x200B;活动添加到&#x200B;**No**&#x200B;分支。 这样，如果工作流已经在执行，则不会执行任何操作。
1. 将所需的活动添加到&#x200B;**是**&#x200B;分支。 在我们的示例中，**查询**&#x200B;和&#x200B;**更新数据**&#x200B;活动。
1. 打开第一个活动，然后在&#x200B;**[!UICONTROL Advanced]**&#x200B;选项卡中添加&#x200B;**instance.vars.isRunning = true**&#x200B;命令。 这样，实例变量将设置为正在运行。

   ![具有初始化脚本实例.vars.isRunning = true的查询活动的“高级”选项卡。](assets/uc_dataupdate_query.png)

1. 在&#x200B;**[!UICONTROL Yes]**&#x200B;分支的末尾添加&#x200B;**End**&#x200B;活动，然后在&#x200B;**[!UICONTROL Advanced]**&#x200B;选项卡中添加&#x200B;**instance.vars.isRunning = false**&#x200B;命令。

   这样，只要正在执行工作流，就不会执行任何操作。

   使用初始化脚本实例.vars.isRunning = false的End 2活动的![高级选项卡。](assets/uc_dataupdate_end.png)

**相关主题：**

* [防止同时执行多个操作](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions)
* [更新数据活动](update-data.md)
