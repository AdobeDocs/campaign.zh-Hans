---
product: campaign
title: 开始和结束
description: 了解有关开始和结束工作流活动的更多信息
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 1de622bc-967b-403b-86e0-2ad32cb432e3
TQID: 'https://experienceleague.adobe.com/Y6nuELN3qjtuXhruC9MgmyqxzptNTJgfZ0XLGleQ3A4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '208'
ht-degree: 2%
---
# 开始和结束{#start-and-end}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用“开始”和“结束”活动标记工作流的开始和结束、中断正在进行的任务以及禁用最后一个过渡以避免不必要的加载。

>[!ENDSHADEBOX]

**[!UICONTROL Start]**&#x200B;和&#x200B;**[!UICONTROL End]**&#x200B;活动允许您以图形方式标记工作流的开始和结束。 这些活动没有功能影响，因此是可选的。

* **[!UICONTROL Start]**

  执行工作流时，会从没有集客过渡的活动和开始类型活动开始。

  ![具有开始活动、投放、审批、投放控制和两个结束活动的工作流，每个审批结果一个。](assets/s_user_segmentation_start_stop.png)

* **[!UICONTROL End]**

  您可以配置&#x200B;**[!UICONTROL End]**&#x200B;活动以中断所有正在进行的任务。 要实现此目的，请双击活动以显示其属性，然后选中相应的选项。

  ![选择了“停止所有正在进行的任务”选项以结束活动属性。](assets/s_user_segmentation_end.png)

  启用结束活动后，将自动删除工作表中的数据。 如果不需要此操作，并且为了避免不必要的加载，您可以选择在最后一个活动输出中禁用过渡。 例如，在投放输出中，如果未计划任何流程，则取消选中相关选项，如下所示：

  ![已清除“生成叫客过渡”选项的投放活动属性。](assets/s_advuser_delivery_option_no_output.png)
