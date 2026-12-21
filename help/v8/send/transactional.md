---
title: Campaign事务性消息传递
description: 事务性消息传递入门
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 06fdb279-3776-433f-8d27-33d016473dee
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/BJSTLxMSilUemXKftd0YVYd5-6oBumTvihQWpeFWEJU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '468'
ht-degree: 0%
---
# 事务性消息传递入门{#send-transactional-messages}

事务性消息（消息中心）是用于管理触发消息的Campaign模块。 这些通知是从信息系统触发的事件生成的，可以是：发票、订单确认、发运确认、密码更改、产品不可用通知、帐户对帐单、网站帐户创建等。

>[!NOTE]
>
>作为Managed Cloud Services用户，[联系Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"}以在您的环境中配置Campaign事务性消息传递。

事务型消息用于发送：

* 通知，例如订单确认或密码重置
* 对客户操作的单个实时响应
* 非促销内容

[Campaign事务性消息设置](../config/transactional-msg-settings.md)中详细介绍了事务性消息设置。

了解[消息中心架构](../architecture/architecture.md#transac-msg-archi)上的事务性消息架构。

## 事务型消息传递工作原理 {#transactional-messaging-operating-principle}

Adobe Campaign事务性消息传递模块集成到一个信息系统中，该信息系统返回要更改为个性化事务性消息的事件。 这些消息可以通过电子邮件、短信或推送通知单独或批量发送。

例如，假设您是一家设有网站的公司，您的客户可以在其中购买产品。

Adobe Campaign允许您向将产品添加到购物车的客户发送通知电子邮件。 当其中某个访客离开您的网站而未完成购买（触发营销活动事件的外部事件）时，会自动向他们发送购物车放弃电子邮件（事务性消息投放）。

要实现该目标，主要步骤详述如下：

1. [创建事件类型](#create-event-types)。
1. [创建并设计消息模板](transactional-template.md#create-message-template)。 在此步骤中，必须将事件链接到消息。
1. [测试邮件](transactional-template.md#test-message-template)。
1. [发布消息模板](transactional-template.md#publish-message-template)。

设计和发布事务性消息模板后，如果触发了相应的事件，则会通过PushEvent和PushEvents [SOAP方法](../send/event-description.md)将相关数据发送到Campaign，并将投放发送到目标收件人。

## 创建事件类型 {#create-event-types}

为确保每个事件都可以更改为个性化消息，您首先需要创建&#x200B;**事件类型**。

在[创建消息模板](#create-message-template)时，您将选择与要发送的消息匹配的事件类型。

>[!CAUTION]
>
>必须先创建事件类型，然后才能在消息模板中使用它们。

要创建将由Adobe Campaign处理的事件类型，请执行以下步骤：

1. 浏览到Campaign资源管理器的&#x200B;**[!UICONTROL Administration > Platform > Enumerations]**&#x200B;文件夹。
1. 从列表中Select **[!UICONTROL Event type]**&#x200B;枚举。
1. 单击&#x200B;**[!UICONTROL Add]**&#x200B;创建枚举值。 这可以是订单确认、密码更改、订单交付更改等。

   在“管理”>“平台”>“枚举”下，![事件类型枚举，带有“添加”和“枚举值”对话框](assets/messagecenter_eventtype_enum_001.png)

   >[!CAUTION]
   >
   >每个事件类型必须匹配&#x200B;**[!UICONTROL Event type]**&#x200B;枚举中的一个值。

1. 创建明细列表值后，注销并重新登录到实例以使创建生效。

>[!NOTE]
>
>了解有关[枚举](../config/enumerations.md)的详细信息。

在下一步中，了解如何[创建和发布事务性消息传递模板](transactional-template.md)。
