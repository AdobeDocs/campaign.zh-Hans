---
title: 更改您的默认收件人表
description: 了解如何使用自定义收件人表
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 2%
---
# 使用自定义收件人表格{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解何时使用自定义收件人表，以便避免向Campaign数据库发送任何更新流、如何配置实例，以及应用哪些建议和限制。

>[!ENDSHADEBOX]

Adobe Campaign附带内置配置文件表： **nmsRecipient**。 此表有许多可以轻松扩展的预定义字段和表。 在[内置配置文件表](datamodel.md#ootb-profiles)中了解有关此表的详细信息。

内置的表扩展提供了灵活性，但它不允许删除某些未使用的字段或链接。 因此，当数据模型与Campaign内置的收件人表结构存在很大差异，或者您拥有大量用户档案时，使用自定义收件人表可能是一个不错的选择。  但是，此方法在实施时需要遵循一定的预防措施。

通过使用自定义（或外部）收件人表，Campaign可以将外部数据库中的数据作为一组用户档案进行投放处理。 它允许您：

* 避免与Campaign数据库之间的任何更新流：可以通过托管此表的数据库引擎直接更新该表的数据。
* 保留在现有数据库上操作的进程不变。
* 使用具有非标准结构的用户档案数据库，并使用单个实例将用户档案传递到以各种结构保存在各种表中的用户档案。
* 更新Campaign数据库时，请避免进行任何更改或维护。
* 当不需要内置收件人的大部分字段或数据库模型未以收件人为中心时，请避免使用内置的收件人表。 使用大量用户档案，具有少量字段的表也更为有效。

要了解本节中介绍的材料，需要很好地了解屏幕和模式设计的原则。

## 配置实例 {#configure-custom-recipient}

以下页面描述了在Campaign中映射表的要点、适用于基于任何表运行投放的配置，以及如何为用户提供与内置收件人表一样实用的查询界面：

* [架构特性](../configuration/schema-characteristics.md)
* [目标映射](../configuration/target-mapping.md)
* [配置接口](../configuration/configuring-the-interface.md)
* [种子地址](../configuration/seed-addresses.md)
* [创建过滤器](../configuration/creating-filters.md)
* [使用工作流创建用户档案列表](../configuration/creating-a-profile-list-with-a-workflow.md)
* [管理工作流](../configuration/managing-workflows.md)
* [管理报告](../configuration/managing-reports.md)

## 建议和限制 {#recommendations-and-limitations}

使用自定义收件人表具有以下限制：

* Campaign不支持链接到同一broadlog和/或trackinglog架构的多个收件人架构（也称为定位架构）。 否则，这可能会导致以后数据协调出现异常。

  下图详细说明每个自定义收件人模式所需的关系结构：

  ![](assets/custom_recipient_limitation.png)

  我们建议：

  * 将&#x200B;**[!UICONTROL nms:BroadLogRcp]**&#x200B;和&#x200B;**[!UICONTROL nms:TrackingLogRcp]**&#x200B;架构专用于现成的&#x200B;**[!UICONTROL nms:Recipientschema]**。 这两个日志表不应链接到任何其他自定义收件人表。
  * 为每个新的自定义收件人模式定义专用的自定义broadlog和trackinglog模式。 这可以在设置目标映射时自动完成。 请参阅[目标映射](../configuration/target-mapping.md)。

* 您无法使用产品中提供的标准&#x200B;**[!UICONTROL Services and Subscriptions]**。 因此，在[此部分](../start/subscriptions.md)中详细描述的整个操作不适用。

* 与&#x200B;**[!UICONTROL visitor]**&#x200B;表的链接不起作用。 要使用&#x200B;**[!UICONTROL Social Marketing]**&#x200B;模块，必须配置存储步骤以引用正确的表。 同样，当您使用反向链接功能时，必须调整标准的初始消息传输模板。

* 您不能在列表中手动添加用户档案。 因此，如果没有其他配置，[此部分](../audiences/create-audiences.md)中详述的过程将不适用。

  >[!NOTE]
  >
  >您仍然可以使用工作流创建收件人列表。 请参阅[使用工作流](../configuration/creating-a-profile-list-with-a-workflow.md)创建配置文件列表。

此外，检查不同的现成配置中使用的默认值：根据您使用的功能，必须执行若干调整。 例如：

* 必须重新开发某些标准报告，特别是&#x200B;**交互**&#x200B;和&#x200B;**移动设备应用程序**&#x200B;提供的报告。 请参阅[管理报表](../configuration/managing-reports.md)。
* 某些工作流活动的默认配置引用了标准收件人表(**[!UICONTROL nms:recipient]**)。 在使用外部收件人表时更改这些配置。 请参阅[管理工作流](../configuration/managing-workflows.md)。
* 必须调整标准&#x200B;**[!UICONTROL Unsubscription link]**&#x200B;个性化块。
* 必须修改标准投放模板的目标映射。
* V4表单与外部收件人表不兼容：您必须使用Web应用程序。