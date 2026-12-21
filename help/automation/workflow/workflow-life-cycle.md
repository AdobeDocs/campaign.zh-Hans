---
product: campaign
title: 工作流生命周期
description: 了解有关工作流生命周期的更多信息
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 4356b90c-9d7c-49ef-88cd-716b2ccdb7f0
TQID: 'https://experienceleague.adobe.com/lrXuOzmsLhy3AfYLPzKfLd1-IVfB5r9xZZqoMdihYus'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 1%
---
# 工作流生命周期 {#workflow-life-cycle}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解“正在编辑”、“已开始”和“已完成”状态的含义以及如何读取工作流显示，以便识别哪些活动已执行以及哪些活动正在进行。

>[!ENDSHADEBOX]

工作流周期有三个主要步骤。

* **正在编辑**

  这是初始设计阶段：创建新工作流时，其状态为“正在编辑”。 该工作流尚未由服务器处理，可以修改而不会产生风险。

* **已启动**

  完成初始设计阶段后，即可启动工作流。 在此阶段中，实例由服务器处理，各个任务将执行。 仍可以使用某些预防措施来修改工作流。

* **已完成**

  当不再有任何正在进行的任务或操作员已显式停止实例时，工作流为“已完成”。

例如，在下面的工作流中闪烁&#x200B;**批准**&#x200B;活动时，列出了&#x200B;**开始**&#x200B;和&#x200B;**投放**&#x200B;活动。

![工作流中概述了“开始”和“交付”活动并运行了“审批”活动，然后是“交付控制”和“结束”](assets/new-workflow-6.png)

这意味着前两个活动已成功执行，并且正在审批，即已创建但尚未完成。

在&#x200B;**投放**&#x200B;活动之后的过渡上方显示的字符&#x200B;**574 -Ok**&#x200B;意味着投放准备已针对574位收件人，并且操作已成功完成。 此信息在执行过渡时添加到过渡中，由处理数据的活动计算。

工作流已启动，正在等待属于&#x200B;**审批**&#x200B;活动中指定的组的操作员做出决定。 将通知属于该组且拥有电子邮件地址或手机号码的操作员。

有关如何监视工作流的详细信息，请参阅[监视工作流执行](monitor-workflow-execution.md)。
