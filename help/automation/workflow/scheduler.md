---
product: campaign
title: 调度程序
description: 了解有关调度程序工作流活动的更多信息
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ed70d2d3-251e-4ee8-84d4-73ad03e8dd35
TQID: 'https://experienceleague.adobe.com/QFp1owJ-ko4nfjjyAyc0pBWsWpMzSmjULhLziXQzWR0'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '509'
ht-degree: 6%
---
# 调度程序 {#scheduler}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何应用调度程序最佳实践，例如限制频率以避免系统性能下降和数据库拥塞，以及配置调度程序活动的激活频率和有效期。

>[!ENDSHADEBOX]

**计划程序**&#x200B;是一个永久性任务，它会在计划指定的时间激活其转换。

**[!UICONTROL Scheduler]** 活动应视为排程开始的时间。 图表中的活动定向规则与 **[!UICONTROL Start]** 活动相同。 此活动不得包含集客过渡。

## 最佳实践 {#best-practices}

**更改计划程序时间后重新启动工作流** — 更改&#x200B;**[!UICONTROL Scheduler]**&#x200B;活动的计划时间时，请务必重新启动工作流。 这可确保在更新的时间执行工作流。 如果不重新启动，工作流将根据旧计划继续执行。

**限制计划程序频率** — 避免计划工作流的运行频率超过每15分钟一次。 频繁地运行这些数据库会降低系统性能，并导致数据库拥塞。

**每个分支使用一个调度程序** — 工作流的每个分支应仅有一个&#x200B;**[!UICONTROL Scheduler]**&#x200B;活动。 有关在工作流中使用活动的最佳实践的更多信息，请参阅[工作流最佳实践页面](workflow-best-practices.md#using-activities)。

**阻止工作流并发执行** — 如果工作流是由调度程序触发的，请注意该工作流的多个实例可能同时运行。 例如，如果调度程序每小时触发一次工作流，但工作流执行需要一个多小时，则您最终可能会遇到重复执行的情况。要避免这种情况，请考虑设置检查以防止多个同时执行。 [了解如何防止同时执行多个工作流](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions)。

**解决延迟的过渡问题** — 如果工作流正在执行长时间运行的任务（如导入），或者wfserver模块已暂时停止，则计划程序触发的过渡可能会延迟。 要缓解此问题，请限制调度程序的激活时间，以确保任务在定义的时间范围内运行。

## 配置调度程序活动 {#configuring-scheduler-activity}

调度程序定义转换的激活调度。 要配置它，请双击图形对象，然后单击&#x200B;**[!UICONTROL Change...]**

带有用于定义执行频率的更改按钮的![调度程序活动对话框](assets/s_user_segmentation_scheduler.png)

通过向导，可定义活动的频率和有效期。 配置步骤如下：

1. Select激活频率，然后单击&#x200B;**[!UICONTROL Next]**。

   ![计划编辑向导，Select频率类型：一天几次、每天、每周、每月、一次](assets/s_user_segmentation_scheduler2.png)

1. 给出激活时间和日期。 此步骤的参数取决于上一步骤中选择的频率。 如果选择每天启动活动多次，则配置选项将如下所示：

   ![计划编辑向导，一天多次：所选小时上的小时选择和工作日的日期选择](assets/s_user_segmentation_scheduler3.png)

1. 定义计划的有效期，或指定执行计划的次数。

   ![计划编辑向导，有效期：永久有效期、有效起始日期和终止日期或最大迭代次数](assets/s_user_segmentation_scheduler4.png)

1. 检查配置并单击&#x200B;**[!UICONTROL Finish]**&#x200B;进行保存。

   ![计划编辑向导，摘要：计划说明和下次启动时间的列表，按“完成”按钮](assets/s_user_segmentation_scheduler5.png)
