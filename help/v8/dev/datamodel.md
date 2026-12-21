---
title: 开始使用 Campaign 数据模型
description: 开始使用 Campaign 数据模型并利用来自您的来源的数据以使您的通信和营销输出受益。
feature: Data Model
role: Developer
level: Beginner
exl-id: 200b60f1-04ae-4c3e-892f-3dd2bd22b896
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/pUzg-KbbYOXppAjG0nQe9T16Co61ipNXywTjNaV76bU'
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
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '754'
ht-degree: 5%
---
# 开始使用 Campaign 数据模型 {#gs-ac-datamodel}

Adobe Campaign 提供了预定义的数据模型。 本节提供了有关Adobe Campaign数据模型的内置表及其交互的一些详细信息。 Adobe Campaign依赖于包含链接在一起的表的云数据库。

Adobe Campaign数据模型的基本结构可描述如下：

* **收件人表**：数据模型依赖于主表，该主表默认为收件人表(**nmsRecipient**)。 此表存储了所有营销用户档案。 在[内置配置文件表](#ootb-profiles)中了解有关收件人表的详细信息。

* **投放表**：此表为每个投放操作存储一个记录。 通常为投放表(**NmsDelivery**)。 此表中的记录表示投放操作或投放模板。 它包含执行投放所需的所有参数，如目标、内容等。每个记录都会更新多次，以反映投放进度。

* **日志表**：这些表存储与活动执行相关的所有日志。

  * 投放日志是跨所有渠道发送给收件人或设备的所有消息。 主投放日志表(**NmsBroadLogRcp**)包含所有收件人的投放日志。
  * **nmsBroadlog**&#x200B;表是系统中最大的表。 它为每条发送的消息存储一条记录，这些记录会被插入、更新以跟踪投放状态，并在历史记录被清除时删除。
  * 主跟踪日志表(**NmsTrackingLogRcp**)存储所有收件人的跟踪日志。 跟踪日志是指收件人的反应，例如电子邮件打开次数和点击次数。 每个反应对应于一个跟踪日志。

  投放日志和跟踪日志会在特定时段后删除，该特定时段在Adobe Campaign中指定并可进行修改。 因此，强烈建议定期导出日志。

* **技术表**：收集用于应用进程的技术数据，包括操作员和用户权限(**xtkGroup**)、用户会话(**xtkSessionInfo**)、资源管理器树中的文件夹(**XtkFolder**)、工作流(**xtkWorkflow**)等。

>[!NOTE]
>
>要访问每个表的说明，请浏览到&#x200B;**管理>配置>数据架构**，从列表中选择资源，然后单击&#x200B;**文档**&#x200B;选项卡。

开始使用Adobe Campaign时，您需要评估默认数据模型，以检查哪个表最适合存储营销数据。

您可以将默认收件人表与现成字段一起使用，如[内置配置文件表](#ootb-profiles)中所述。 如果需要，您可以使用两种机制来扩展它：

* [使用新字段扩展现有表](extend-schema.md)。 例如，您可以向收件人表添加新的“忠诚度”字段。
* [创建一个新表](create-schema.md)，例如“Purchase”表，该表列出数据库的每个用户档案进行的所有购买，并将其链接到收件人表。

在[数据模型最佳实践](datamodel-best-practices.md)中探索使用Campaign数据模型的最佳实践。

## 内置配置文件表 {#ootb-profiles}

Adobe Campaign中的内置收件人表(nmsrecipient)为构建数据模型提供了一个良好的起点。 它具有许多可以轻松扩展的预定义字段和表链接。 当您主要定位收件人时，这项功能尤其有用，因为它适合以收件人为中心的简单数据模型。

使用标准收件人表的好处包括：

* 开箱即用地使用关键功能，如订阅、种子列表等
* 提供具有以收件人为中心的数据模型的营销数据库
* 更快的实施
* 支持人员和合作伙伴可轻松维护

可以扩展收件人表，但不能减少表中的字段或链接数。

了解如何在[扩展Campaign架构](extend-schema.md)中扩展现有架构。

在[Campaign Classic v7文档](https://experienceleague.adobe.com/docs/campaign-classic/using/configuring-campaign-classic/editing-schemas/examples-of-schemas-edition.html?lang=zh-Hans#extending-a-table){target="_blank"}中发现内置收件人表扩展的示例

您还可以使用其他收件人表以更好地满足您的业务或功能要求。 此方法具有限制，在[更改您的默认收件人表](custom-recipient.md)中进行了说明。

## Campaign表和云数据库

为了更好地了解Campaign v8中的表管理，请注意，在[企业(FFDA)部署](../architecture/enterprise-deployment.md)的上下文中，表在Campaign和其Snowflake云数据库之间复制。

了解有关[数据复制](../architecture/replication.md)中的复制策略和机制的更多信息。

**相关主题**

了解如何在[中导入用户档案开始使用用户档案](../start/import.md)
在[中了解有关Campaign受众的更多信息](../start/audiences.md)在Campaign中处理受众
