---
product: campaign
title: 外部信号
description: 了解有关外部信号工作流活动的更多信息
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 45cb95ec-77bf-4bab-895f-b94f6ce660fd
TQID: 'https://experienceleague.adobe.com/w1Sip-iisntO8WLiUhYCqr-9DeiGY1F2eiU2CUSDF7c'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 1%
---
# 外部信号{#external-signal}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用外部信号活动，通过PostEvent调用激活其过渡，并在未收到信号时定义过期事件，以便在工作流中触发一组任务的执行。

>[!ENDSHADEBOX]

**外部信号**&#x200B;活动允许您在工作流中触发对计划的一组任务的执行。

激活“外部信号”任务后，该任务将无限期暂停或直到指定时间段结束。 其过渡由SOAP调用&#x200B;**PostEvent(sessionToken， workflowId， activity， transition， parameters， complete)激活。** **[!UICONTROL complete]**&#x200B;参数允许完成任务，因此不会对后续调用做出反应。

有关PostEvent函数的更多信息，请参阅有关SOAP调用的在线文档。

您可以配置此活动，以便在未收到信号时定义事件。 为此，请编辑该活动并单击&#x200B;**[!UICONTROL Expiration]**&#x200B;选项卡。 单击&#x200B;**[!UICONTROL Insert]**&#x200B;按钮创建和配置事件。

![外部信号过期选项卡列出了三个过期日期，过期详细信息窗口打开](assets/edit_signal.png)

[有效期](define-approvals.md)中详细介绍了有效期的配置。

**延迟**&#x200B;字段允许您以您选择的单位指定到期延迟。 请参阅[等待](wait.md)。

每行表示一种到期类型，并与过渡一致。

![外部信号活动，具有出站过渡到期、到期2、到期3和新](assets/external_sign_diag.png)
