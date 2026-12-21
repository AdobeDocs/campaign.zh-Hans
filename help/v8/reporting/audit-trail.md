---
product: campaign
title: 审核记录
description: 了解如何使用Campaign审核记录监控实例
feature: Audit Trail, Monitoring, Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 6a937575-42d4-4dc5-8168-43c25bb2cde6
TQID: 'https://experienceleague.adobe.com/0a5LrtW8EomSlw-mLwLTplBpEPovWLC-sXFdoSQYhV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 1%
---
# 审核记录{#audit-trail}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何访问审核跟踪，检查对实体所做的最后修改，并为特定活动启用或禁用该修改以节省数据库空间。

>[!ENDSHADEBOX]

Adobe Campaign中的&#x200B;**[!UICONTROL Audit trail]**&#x200B;功能提供了对实例中的重要实体进行的所有修改的粒度记录，通常是对实例的顺利操作产生显着影响的修改。 作为实时日志，它可以捕获操作和事件发生的详细列表。

>[!NOTE]
>
>Adobe Campaign不会审核在用户权限、模板、个性化或营销活动中所做的更改。\
>审核记录只能由实例的管理员管理。

+++ 了解有关审核记录可用实体的更多信息

* **架构审核跟踪**：允许您浏览对架构所做的更改，并识别进行这些修改的人员和时间。

  有关架构的详细信息，请参阅此[页面](../dev/schemas.md)。

* **工作流审核跟踪**&#x200B;跟踪与您的工作流相关的所有操作，包括：

  * 开始
  * 暂停
  * 停止
  * 重新启动
  * 清除，等于清除操作历史记录
  * 模拟哪些项等于在模拟模式下启动操作
  * 唤醒等于操作立即执行待处理任务
  * 无条件停止

  有关工作流的详细信息，请参阅此[页面](../../automation/workflow/about-workflows.md)。

  有关如何监视工作流的详细信息，请参阅[专用部分](../../automation/workflow/monitor-workflow-execution.md)。

* **选项审核记录**&#x200B;允许您检查活动和对选项所做的最后修改。

  有关选项的更多信息，请参阅此[页面](https://experienceleague.adobe.com/zh-hans/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options)。

* **投放审核跟踪**&#x200B;允许您检查投放的活动和上次所做的修改。

  有关投放的详细信息，请参阅此[页面](../start/create-message.md)。

* **外部帐户**&#x200B;允许您检查对外部帐户所做的修改，这些修改由技术工作流或活动工作流等技术流程使用。

  有关外部帐户的更多信息，请参阅此[页面](../config/external-accounts.md)。

* **投放映射**&#x200B;允许您监视活动以及最近对投放映射所做的修改。

  有关投放映射的详细信息，请参阅此[页面](../audiences/target-mappings.md)。

* **Web应用程序**&#x200B;允许您检查Campaign V8中对Web窗体所做的修改，该窗体用于创建具有输入和选择字段的页面，并且可能包含来自数据库的数据。

  有关Web应用程序的详细信息，请参阅此[页面](../dev/webapps.md)。

* **选件**&#x200B;允许您检查活动和对选件所做的最后修改。

  有关选件的详细信息，请参阅此[页面](../interaction/interaction.md)。

* 通过&#x200B;**操作员**，您可以监视操作员的活动和最近所做的修改。

  有关运算符的详细信息，请参阅此[页面](../interaction/interaction-operators.md)。

+++

## 访问审核记录 {#accessing-audit-trail}

要访问实例的&#x200B;**[!UICONTROL Audit trail]**，请执行以下操作：

1. 访问实例的&#x200B;**[!UICONTROL Explorer]**&#x200B;菜单。

1. 在&#x200B;**[!UICONTROL Administration]**&#x200B;菜单下，选择&#x200B;**[!UICONTROL Audit]**，然后选择&#x200B;**[!UICONTROL Audit Trail]**。

   已选择“管理”、“审核”、“审核记录”和审核实体列表的![资源管理器树](assets/audit-trail-1.png)

1. 此时将打开&#x200B;**[!UICONTROL Audit trail]**&#x200B;窗口，其中包含您的实体列表。 Adobe Campaign将审核其他实体的创建、编辑和删除操作。

   Select其中一个实体，用于了解有关上次修改的更多信息。

1. **[!UICONTROL Audit entity]**&#x200B;窗口为您提供有关所选实体的更多详细信息，例如：

   * **[!UICONTROL Type]**：工作流、选项、投放或架构。
   * **[!UICONTROL Entity]**：活动的内部名称。
   * **[!UICONTROL Modified by]**：上次修改此实体的人员的用户名。
   * **[!UICONTROL Action]**：对此实体执行的最后一个操作，已创建、已修改或已删除。
   * **[!UICONTROL Modification date]**：对此实体执行的上次操作的日期。

   ![显示类型、实体、修改者、操作和修改日期的审核实体详细信息](assets/audit-trail-2.png)

>[!NOTE]
>
>默认情况下，**[!UICONTROL Audit logs]**&#x200B;的保留期设置为180天。 可以在部署向导中修改此值。

## 启用/禁用审核跟踪 {#enable-disable-audit-trail}

例如，如果您想在数据库上节省一些空间，则可以轻松地为特定活动激活或停用审核跟踪。

为实现此操作，请执行以下步骤：

1. 访问实例的&#x200B;**[!UICONTROL Explorer]**&#x200B;菜单。

1. 在&#x200B;**[!UICONTROL Administration]**&#x200B;菜单下，选择&#x200B;**[!UICONTROL Platform]**，然后选择&#x200B;**[!UICONTROL Options]**。

1. 根据要激活/取消激活的实体，Select提供以下选项之一：

   * 对于工作流： **[!UICONTROL XtkAudit_Workflows]**
   * 对于架构： **[!UICONTROL XtkAudit_DataSchema]**
   * 选项： **[!UICONTROL XtkAudit_Option]**
   * 对于投放： **[!UICONTROL XtkAudit_Delivery]**
   * 对于外部帐户： **[!UICONTROL XtkAudit_ExtAccount]**
   * 对于投放映射： **[!UICONTROL XtkAudit_DeliveryMapping]**
   * 对于Web应用程序： **[!UICONTROL XtkAudit_WebApp]**
   * 选件： **[!UICONTROL XtkAudit_Offer]**
   * 对于运算符： **[!UICONTROL XtkAudit_Operator]**
   * 对于每个实体： **[!UICONTROL XtkAudit_Enable_All]**

   在“管理”下的![选项列表，Platform在XtkAudit_上进行了筛选，并且选择了XtkAudit_Delivery选项](assets/audit-trail-3.png)

1. 如果要启用该实体，请将&#x200B;**[!UICONTROL Value]**&#x200B;更改为1；如果要禁用该实体，请将其更改为0。

   值为（整数）字段设置为1的![XtkAudit_Delivery选项启用审核跟踪](assets/audit-trail-4.png)

1. 单击 **[!UICONTROL Save]**。
