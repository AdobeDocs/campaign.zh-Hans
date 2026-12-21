---
title: 使用Campaign和Adobe Experience Cloud触发器
description: 了解如何使用Campaign和Adobe Experience Cloud触发器
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 6%
---
# 使用Campaign和Experience Cloud触发器

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何查看触发器体系结构和先决条件，然后创建OAuth项目，在Adobe Campaign中添加其凭据并配置管道，以便您能够在用户操作后不久运行营销操作。

>[!ENDSHADEBOX]

>[!NOTE]
>
>作为托管Cloud Services用户，[联系Adobe](../start/campaign-faq-comprehensive.md#support)以通过Campaign实施Experience Cloud触发器。 此功能并非作为产品的一部分现成可用。

您可以使用Experience Cloud Triggers通过管道在Adobe Campaign和Adobe Analytics之间连接数据。 管道从您的网站检索用户的操作或触发器。 放弃购物车就是一个触发器示例。 在Adobe Campaign中处理触发器，以近乎实时地发送电子邮件。

触发器根据用户的操作，在短时间内运行营销操作。 典型响应时间不到一小时。 由于配置很少且没有第三方参与，因此触发器允许更敏捷的集成。 此外，它们还支持高流量而不影响营销活动的性能：例如，集成每小时可以处理一百万个触发器。

了解如何[创建Experience Cloud触发器](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=zh-Hans){target="_blank"}，识别、定义并监视关键客户行为。

## 触发器架构 {#triggers-architecture}

管道化进程始终在Adobe Campaign Marketing Server上运行。 它连接到管道，检索事件，并立即处理它们。

![](assets/triggers_2.png)

管道化进程使用身份验证服务登录到Adobe CX Enterprise并发送私钥。 身份验证服务返回一个令牌。 令牌用于在检索事件时进行身份验证。

## 先决条件 {#adobe-io-prerequisites}

在开始此实施之前，请检查您是否拥有：

* 有效的&#x200B;**组织标识符**：组织ID是Adobe CX Enterprise中的唯一标识符，例如用于访客ID服务和IMS单点登录(SSO)。 [了解详情](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=zh-Hans){target="_blank"}
* 您组织的&#x200B;**开发人员访问权限**。 组织的系统管理员需要遵循此页面[&#128279;](https://helpx.adobe.com/cn/enterprise/using/manage-developers.html){target="_blank"}中详细的的&#x200B;**将开发人员添加到单个产品配置文件**&#x200B;过程，以便为与触发器关联的Adobe Analytics产品的`Analytics - {tenantID}`产品配置文件提供开发人员访问权限。

## 实施步骤 {#implement}

要实施Campaign和Experience Cloud触发器，请创建一个OAuth项目，在Adobe Campaign中添加其凭据，并配置管道。 [配置管道](../integrations/configuring-pipeline.md)中详细介绍了配置步骤。
