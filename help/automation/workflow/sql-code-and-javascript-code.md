---
product: campaign
title: SQL 代码和 JavaScript 代码
description: 了解有关SQL和JavaScript代码工作流活动的更多信息
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: 8c385847-a320-4cd9-9048-2bf9daf2ee07
TQID: 'https://experienceleague.adobe.com/J1oZUE7vCyJvodf0-09QoG24gWY9P9sSgqsH7rXibgk'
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 7%
---
# SQL 代码和 JavaScript 代码{#sql-code-and-javascript-code}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何运行SQL脚本、遵循出错时的最佳实践以在执行自定义SQL时保持工作流顺利运行，以及以可更改的执行延迟运行JavaScript代码。

>[!ENDSHADEBOX]

## SQL 代码 {#sql-code}

**[!UICONTROL SQL code]**&#x200B;活动执行SQL脚本。 脚本是JST模板。

![SQL代码活动对话框，带有标签字段、SQL脚本编辑器和进程错误选项](assets/sql_code.png)

* **[!UICONTROL Script]**

  编辑器的中心区域包含要执行的脚本。 此脚本是一个JST模板，因此可以根据工作流上下文进行配置。

* **[!UICONTROL Processing errors]**

  请参阅[处理错误](monitor-workflow-execution.md#processing-errors)。

### 重要说明 {#important-notes}

从8.9.1开始，**[!UICONTROL SQL code]**&#x200B;和&#x200B;**[!UICONTROL SQL Data Management]**&#x200B;工作流活动已得到改进，以更好地保护PostgreSQL数据库，并在从Campaign执行自定义SQL时保持工作流平稳运行。 以下是出现错误时应遵循的一些最佳实践。

选项位于&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**&#x200B;下。 出现错误时，可以使用两种解决方案：

**解决方案1**

将`XtkSecurity_FeatureFlag_SqlSensitive`设置为`0`。 该功能已停用。

**解决方案2**

修改`XtkSecurity_SqlSensitive_Methods`。 您可以将`<method name="TRUNCATE" action="block"/>`更改为`<method name="TRUNCATE" action="warn"/>`

为了保护数据库的完整性，缺省情况下还阻止其他方法，如VACUUM FULL、REINDEX、CREATE INDEX、DROP INDEX。 如果您希望将警报设置为警告而不是阻止，请务必谨慎。 这些方法在运行时可能会严重影响数据库性能。

## JavaScript代码和高级JavaScript代码 {#javascript-code}

**[!UICONTROL JavaScript code]**&#x200B;和&#x200B;**[!UICONTROL Advanced JavaScript code]**&#x200B;活动在工作流上下文中执行JavaScript脚本。 有关脚本的更多信息，请参阅以下章节：

* [JavaScript 脚本和模板](javascript-scripts-and-templates.md)
* [工作流中的 JavaScript 代码示例](javascript-in-workflows.md)

### 执行延迟 {#exec-delay}

从20.2版本开始，向&#x200B;**[!UICONTROL JavaScript code]**&#x200B;和&#x200B;**[!UICONTROL Advanced JavaScript code]**&#x200B;活动添加了执行延迟。 默认情况下，执行阶段不能超过 1 小时。 在此延迟后，进程将中止，并显示一条错误消息，活动执行将失败。

您可在这些活动中可用的&#x200B;**[!UICONTROL Stop execution after]**&#x200B;字段中更改此延迟。

要忽略此限制，您需要将该值设置为&#x200B;**0**。

### JavaScript 代码 {#js-code-desc}

![JavaScript代码活动对话框，带有标签、停止执行后和脚本字段，以及进程错误选项](assets/javascript_code.png)

* **[!UICONTROL Script]**：编辑器的中心区域包含要执行的脚本。

* **[!UICONTROL Process errors]**：请参阅[处理错误](monitor-workflow-execution.md#processing-errors)。

### 高级 JavaScript 代码 {#adv-js-code-desc}

![包含“首次调用”和“下次调用”脚本编辑器以及“确定”过渡的高级JavaScript代码活动](assets/advanced_javascript_code.png)

* **[!UICONTROL First call]**：编辑器的第一个区域包含要在第一次调用期间执行的脚本。
* **[!UICONTROL Next calls]**：编辑器的第二个区域包含要在下次调用期间执行的脚本。
* **[!UICONTROL Transitions]**：您可以定义多个活动输出过渡。
* **[!UICONTROL Schedule]**： **[!UICONTROL Schedule]**&#x200B;选项卡允许您计划何时触发活动。

高级JavaScript是一项持续性的任务，如果未标记为已完成，则会定期召回。 要终止任务并防止将来出现调用，您必须使用&#x200B;**[!UICONTROL Next calls]**&#x200B;部分中的&#x200B;**task.setCompleted()**&#x200B;方法：

```
task.postEvent(task.transitionByName("ok")); // to transition to Ok branch
task.setCompleted();

return 0;
```
