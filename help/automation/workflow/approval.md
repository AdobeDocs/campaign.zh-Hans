---
product: campaign
title: 审批
description: 审批
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9e57d21c-ce16-448d-97f1-8c6844acb37b
TQID: 'https://experienceleague.adobe.com/wmqV-ZCTwYaGQHTxIZ3iZpv9cTR4TrGDtXuV-YfF1Io'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '646'
ht-degree: 0%
---
# 审批{#approval}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何向操作员分配批准任务、自定义他们收到的消息以及定义可能的答案，以便让工作流在等待回复时执行其他任务。

>[!ENDSHADEBOX]

**审批**&#x200B;任务需要操作员的参与。 操作员被分配了一项任务，可以通过电子邮件、使用电子邮件中链接的网页或通过控制台进行响应。

## 任务分派 {#task-assignment}

默认情况下，审批分配给一组操作员。 此组代表一个角色，如“新闻稿内容组”或“新闻稿目标组”。 组中的每个操作员都可以回答，但只考虑第一个回复（在多次批准的情况下除外）。

如有必要，您可以将审批任务分配给单个操作员或由过滤器定义的一组操作员。

* 要选择单个运算符，请在&#x200B;**[!UICONTROL Assignment type]**&#x200B;字段中选择&#x200B;**[!UICONTROL Operator]**&#x200B;值，然后在&#x200B;**[!UICONTROL Assignee]**&#x200B;字段的下拉列表中选择相关运算符。

  ![分配类型列表已打开且运算符突出显示的审批活动](assets/s_advuser_validation_box_assign.png)

  >[!CAUTION]
  >
  >只有选定的操作员才有权批准任务。

* 您可以定义用于筛选批准操作员的查询。 为此，请在&#x200B;**[!UICONTROL Assignment type]**&#x200B;字段中选择&#x200B;**[!UICONTROL Filter]**&#x200B;值，然后单击&#x200B;**[!UICONTROL Advanced parameters...]**&#x200B;链接以定义筛选条件，如以下示例所示：

  ![审批活动设置为“筛选”，且在“部门”等于值的高级参数筛选条件下](assets/s_advuser_validation_box_filter.png)

在单个批准的情况下，对应于操作员选择的过渡被激活并且任务已完成：其他操作员无法回复。

在多次审批的情况下，将启用与每个操作员的选择对应的过渡。 当组的所有操作员都回复了任务或任务过期时，任务即完成。

此活动不会阻止处理，工作流在等待回复时可以执行其他任务。

操作员可以从客户端控制台批准分配给该操作员的任务。 具有管理员权限的操作员可以查看和删除分配给任何操作员的任务，但不能回复这些任务。

修改活动的标题或消息正文不会影响当前任务，但另一方面，修改可能的选项会直接影响当前任务，这会自动继承新的选项列表。

可从&#x200B;**[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]**&#x200B;节点访问&#x200B;**审批**&#x200B;类型任务：操作员可以直接通过此视图访问审批表单。

![待审批列表，带有任务审批窗口，显示消息，选择“是”或“否”和“审批”按钮](assets/s_advuser_validation_from_console.png)

## 属性 {#properties}

可在发送给审阅人的消息中使用自定义变量。 它们可以插入到消息标题或正文中。

![具有个性化菜单的审批活动，用于将活动和事件变量插入标题字段](assets/edit_validation.png)

此&#x200B;**[!UICONTROL Title]**&#x200B;字段包含邮件的标题：这是已发送电子邮件的主题。 标题和消息正文都是JavaScript模板，因此可以包含根据工作流上下文计算的值。

该编辑器下半部分允许您定义可能的答案列表。 每个答案都有一个对应的过渡。 名称是内部标识符，标签是将显示在选项列表中的文本。

单击&#x200B;**[!UICONTROL Advanced parameters...]**&#x200B;链接以选择要用于通知操作员的投放模板。 默认模板（内部名称为“notifyAssignee”）采用标题和消息，并添加指向用于应答的网页的链接。

可以修改此模板以个性化邮件布局，但最好制作副本。 不得修改定位机制（外部文件、目标映射），因为通知需要它才能正确运行。

在[定义审批](define-approvals.md)中显示了一个审批示例。

## 输出参数 {#output-parameters}

* **[!UICONTROL response]**

  与响应相关的评论

* **[!UICONTROL responseOperator]**

  响应的操作员的标识符。 此字段是数值，而是&#x200B;**[!UICONTROL String]**&#x200B;字段。
