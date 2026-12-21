---
title: 投放状态
description: 了解有关投放仪表板上可用的状态的更多信息
feature: Monitoring, Deliverability
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 90f2b7b2-db9e-42aa-aef2-e90aee5d208e
TQID: 'https://experienceleague.adobe.com/raVVeGP6V9mukXOtwg84UsZWpPpQsP3v9jpluSpQ6ZY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '606'
ht-degree: 4%
---
# 投放状态 {#delivery-statuses}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何读取投放状态，并找出投放仍然处于“待处理”状态的原因，以便您可以监测发送是否成功。

>[!ENDSHADEBOX]

发送投放后，投放仪表板会显示一个状态，允许您监测发送是否成功。 可能的状态详见下节。

![状态字段突出显示的投放仪表板摘要，显示已完成和完成日期](assets/delivery-status.png)

有关您可以遇到的不同投放失败以及如何解决这些失败的更多详细信息，请参阅[了解投放失败](delivery-failures.md)。

**相关主题：**

* [发送和监控电子邮件](send.md)
* [了解投放失败](delivery-failures.md)
* [可投放性入门](about-deliverability.md)

## 投放状态列表 {#list-delivery-statuses}

<table> 
 <thead> 
  <tr> 
   <th> 状态<br /> </th> 
   <th> 定义和解决方案<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> 已发送<br /> </td> 
   <td> 传递正确发送到消息提供程序（但收件人不一定收到它）。<br /> </td> 
  </tr> 
  <tr> 
   <td> 已忽略<br /> </td> 
   <td> 由于收件人地址错误，该投放未发送给收件人。 它或者被阻止列表、隔离、未提供或者重复。<br /> </td> 
  </tr> 
  <tr> 
   <td> 失败<br /> </td> 
   <td> 例如，由于地址无效或收件箱已满，投放无法到达收件人。 它还可能链接到个性化块的问题，因为它们可能会在架构与投放映射不匹配时生成错误。 请参阅<a href="delivery-failures.md" target="_blank">了解投放失败</a><br /> </td> 
  </tr>
  <tr> 
   <td> 挂起<br /> </td> 
   <td> 投放已准备好发送，将由投放服务器(MTA)处理。 查看<a href="#pending-status" target="_blank">待处理状态</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> 不适用<br /> </td> 
   <td> 服务器(MTA)已考虑该投放，但未处理。<br /> </td> 
  </tr>  
  <tr> 
   <td> 投放已取消<br /> </td> 
   <td> 操作员已取消投放。<br /> </td> 
  </tr> 
  <tr> 
   <td> 服务提供商<br />已考虑 </td> 
   <td> 对于SMS投放，SMS服务提供商已收到投放。<br /> 对于电子邮件投放，消息已成功从Campaign中继到MTA（邮件传输代理）。</td> 
  </tr> 
  <tr> 
   <td> 已在移动设备<br />上收到 </td> 
   <td> 收件人在其移动设备上收到了SMS。<br /> </td> 
  </tr>
  <tr> 
   <td> 已发送给服务提供商<br /> </td> 
   <td> 投放已发送到SMS服务提供商，但尚未收到。<br />
   </td> 
  </tr> 
  <tr> 
   <td> 已准备<br /> </td> 
   <td> 仅用于外部连接器（如移动渠道）的中间状态。 它遵循“挂起”状态，是确定以下状态的外部连接器。<br /> </td> 
  </tr> 
 </tbody> 
</table>

要了解如何优化Adobe Campaign电子邮件的可投放性，请参阅[Campaign中的可投放性入门](about-deliverability.md)。 有关投放能力的更深入探讨，请参阅[Adobe投放能力最佳实践指南](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/introduction.html?lang=zh-Hans)。

## 待处理状态 {#pending-status}

确认投放后，您可以看到投放状态为&#x200B;**[!UICONTROL Pending]**。 此状态表示执行进程正在等待某些资源的可用性。

**[!UICONTROL Pending]**&#x200B;状态可能首先意味着您的投放已计划并处于待处理状态，直到给定日期为止。 有关更多信息，请参阅[计划投放发送](configure-and-send.md#schedule-delivery-sending)部分。

如果未发送您的投放且其状态仍为&#x200B;**[!UICONTROL Pending]**，则可能是以下原因所致：

* **同时运行的营销活动过多**

  在&#x200B;**[!UICONTROL NmsOperation_LimitConcurrency]**&#x200B;选项中定义了同时营销活动的限制。 默认值为 10。

  作为Managed Cloud Services用户，您可以根据需要使用Adobe调整此限制。 请参阅[Campaign Classic v7文档](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=zh-Hans){target="_blank"}以了解有关选项的更多信息。

* **资源可用性问题**

  MTA（邮件传输代理）在处理您的投放之前可能正在等待资源变为可用。

>[!NOTE]
>
>作为Campaign v8 Managed Cloud Services用户，MTA基础架构由Adobe进行监控和管理。 如果您遇到与待处理投放有关的持续问题，请联系Adobe客户关怀团队。

**相关主题：**

* [发送和监控电子邮件](send.md#email-monitoring)
* [了解投放失败](delivery-failures.md)
* [监控Campaign环境](../start/monitor.md#monitor-deliveries)
