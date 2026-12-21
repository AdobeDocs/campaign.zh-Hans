---
product: campaign
title: 时间约束
description: 了解有关时间限制工作流活动的更多信息
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 0a922827-456d-425c-be04-d9efbb152c92
TQID: 'https://experienceleague.adobe.com/H5or5WZXA8Nl2OBYo6EkFGAwEguMYDCKs1CqLbzODkk'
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
source-wordcount: '155'
ht-degree: 2%
---
# 时间约束{#time-constraint}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置时间限制活动的时间范围，并选择是否在该时间范围之外重新启动任务，以便推迟或放弃任务的执行。

>[!ENDSHADEBOX]

**时间限制**&#x200B;活动允许您推迟或放弃任务的执行。

输入活动的标签，并指定允许执行工作流任务的时间范围。 工作流将仅在此定义的执行窗口内运行，并在窗口外保持暂停状态。

选择&#x200B;**[!UICONTROL Try again later if outside of execution period]**&#x200B;选项后，您可以在执行时间范围之外重新启动任务。 如果希望工作流操作在暂停后永久放弃，请取消选择此选项。

![时间约束活动具有开始和结束时间，如果检查执行期间之外，则稍后重试。](assets/s_user_scheduled_wait.png)
