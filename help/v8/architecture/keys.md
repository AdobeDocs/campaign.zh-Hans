---
title: Campaign中的密钥管理
description: 密钥管理入门
feature: Configuration, FFDA
role: Developer
level: Intermediate
exl-id: ef06cb6b-1b25-4dbe-8fd0-f880ec9d645b
TQID: 'https://experienceleague.adobe.com/DfuZXr3sXnip35yNPRvZBDZ1BVb6dJFWYA2j90vc7RE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '720'
ht-degree: 2%
---
# 密钥管理和唯一性 {#key-management}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何使用Unicity警报工作流、读取Audit Unicity表并应用投放、更新数据和查询护栏，以降低在企业(FFDA)部署中插入重复密钥的风险。

>[!ENDSHADEBOX]

在[Enterprise (FFDA)部署](enterprise-deployment.md)的上下文中，主键是一个通用唯一标识符(UUID)，它是一个字符串。 要创建此UUID，架构的主元素必须包含设置为&#x200B;**true**&#x200B;的&#x200B;**autouuid**&#x200B;和&#x200B;**autopk**&#x200B;属性。

Adobe Campaign v8使用[!DNL Snowflake]作为核心数据库。 [!DNL Snowflake]数据库的分布式架构不提供机制来确保表中密钥的唯一性：最终用户负责Adobe Campaign数据库中的密钥一致性。

要保持关系数据库的一致性，必须避免键上（尤其是主键上）出现重复项。 主键上的重复导致数据管理工作流活动出现问题，例如&#x200B;**查询**、**协调**、**更新数据**&#x200B;等。 这对于在更新[!DNL Snowflake]表时定义适当的协调条件至关重要。


>[!CAUTION]
>
>重复的密钥不限制为UUID。 对于ID（包括在自定义表中创建的自定义键），可能会发生这种情况。


## Unicity Service{#unicity-service}

Unicity Service是一个Cloud Database Manager组件，可帮助用户保留和监控Cloud Database表中唯一键约束的完整性。 这样，您就可以降低插入重复键值的风险。

由于Cloud Database不强制执行unicity约束，因此Unicity Service在使用Adobe Campaign管理数据时降低了插入重复项的风险。

### 唯一性工作流{#unicity-wf}

Unicity Service附带专用的&#x200B;**[!UICONTROL Unicity alerting]**&#x200B;内置工作流，用于监视唯一性约束并在检测到重复项时发出警报。

此技术工作流可从Campaign Explorer的&#x200B;**[!UICONTROL Administration > Production > Technical workflows > Full FFDA Unicity]**&#x200B;节点中获取。 **不能修改**。

此工作流会检查所有自定义和内置模式以检测重复行。

![唯一性警报(ffdaUnicity)工作流：架构检查、检测到的重复行测试、警报、结束和清理活动](assets/unicity-alerting-wf.png)

如果&#x200B;**[!UICONTROL Unicity alerting]** (ffdaUnicity)工作流检测到一些重复的键，则会将它们添加到特定的&#x200B;**Audit Unicity**&#x200B;表中，该表包括架构名称、键类型、受影响的行数和日期。 您可以从&#x200B;**[!UICONTROL Administration > Audit > Key Unicity]**&#x200B;节点访问重复的键。

![键唯一性列表，具有架构Id、键定义、键类型、重复值、重复计数、创建日期](assets/unicity-table.png)

作为数据库管理员，您可以使用SQL活动删除重复项或联系Adobe客户关怀部门以获取更多指导。

### 警报{#unicity-wf-alerting}

检测到重复的键时，会向&#x200B;**[!UICONTROL Workflow Supervisors]**&#x200B;操作员组发送特定通知。 可以在&#x200B;**[!UICONTROL Unicity alerting]**&#x200B;工作流的&#x200B;**警报**&#x200B;活动中更改此警报的内容和受众。

![&#x200B; Unicity警报中的警报活动，已使用重复的密钥消息分配给工作流主管组](assets/wf-alert-activity.png)


## 附加护栏 {#duplicates-guardrails}

Campaign提供了一组新护栏，以防止在[!DNL Snowflake]数据库中插入重复的键。

>[!NOTE]
>
>从Campaign v8.3开始提供这些护栏。 要检查您的版本，请参阅[Campaign v8兼容性矩阵](../start/compatibility-matrix.md)

### 投放准备 {#remove-duplicates-delivery-preparation}

在投放准备期间，Adobe Campaign会自动从受众中删除任何重复的UUID。 此机制可防止在准备投放时出现任何错误。 作为最终用户，您可以在投放日志中检查此信息：由于存在重复的键，可以从主目标中排除某些收件人。 在这种情况下，将显示以下警告： `Exclusion of duplicates (based on the primary key or targeted records)`。

![传递日志，带有用箭头](assets/exclusion-duplicates-log.png)突出显示的重复项排除行（基于目标记录的主键）

### 更新工作流中的数据 {#duplicates-update-data}

在[Enterprise (FFDA)部署](enterprise-deployment.md)的上下文中，不能选择内部密钥(UUID)作为字段来更新工作流中的数据。

![使用收件人(nms:recipient)的字段选择器更新数据活动，其中不能选择任何内部键字段](assets/update-data-no-internal-key.png)

### 查询包含重复项的架构 {#query-with-duplicates}

当工作流开始在架构上运行查询时，Adobe Campaign会检查[审核唯一性表](#unicity-wf)中是否报告了任何重复记录。 如果是这样，工作流会记录一条警告，因为对重复数据的后续操作可能会影响工作流结果。

![违反了警告唯一性约束的工作流日志。 在架构nms:recipient](assets/query-with-duplicates.png)上找到重复的数据

此检查在下列工作流活动中执行：

* 查询
* 增量查询
* 读取列表


>[!NOTE]
>
>如果您要从其他Campaign版本进行过渡，则必须删除重复项、排除故障和清理数据，以避免影响您的过渡。
