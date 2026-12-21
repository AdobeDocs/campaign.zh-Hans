---
title: 使用 Campaign 和 SFDC
description: 了解如何使用Campaign和Salesforce.com
feature: Salesforce Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 1e20f3b9-d1fc-411c-810b-6271360286f9
TQID: 'https://experienceleague.adobe.com/N50ecfMFC641fveGfyxx4W9XvZgWPgddrdpj9KrCHBY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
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
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 2%
---
# 使用 Campaign 和 SFDC{#crm-sfdc}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建Salesforce外部帐户、选择要同步的表以及同步枚举，以便您可以将Salesforce数据导入和导出到Adobe Campaign。

>[!ENDSHADEBOX]

了解如何配置Campaign CRM连接器以将Campaign v8连接到&#x200B;**Salesforce.com**。

完成配置后，通过专用工作流活动在系统之间执行数据同步。 [了解详情](crm-data-sync.md)。

>[!NOTE]
>
>Campaign [兼容性矩阵](../start/compatibility-matrix.md)中详细介绍了支持的SFDC版本。

请按照以下步骤配置专用外部帐户，以将Salesforce数据导入和导出到Adobe Campaign。

## 创建连接{#new-sfdc-external-account}

首先，您必须创建Salesforce外部帐户。

1. 浏览Campaign资源管理器的&#x200B;**[!UICONTROL Administration > Platform > External accounts]**&#x200B;节点并创建外部帐户。
1. **类型**&#x200B;部分中的Select **[!UICONTROL Salesforce.com]**&#x200B;外部帐户。
1. 输入设置以启用连接。

   ![包含帐户、密码、安全令牌和API版本字段的Salesforce CRM外部帐户](assets/sfdc-external-account.png)

   要将Salesforce CRM外部帐户配置为与Adobe Campaign配合使用，您需要提供以下详细信息：

   * 在&#x200B;**[!UICONTROL Account]**&#x200B;字段中输入您的Salesforce登录名。
   * 输入您的Salesforce密码。
   * 您可以忽略&#x200B;**[!UICONTROL Client identifier]**&#x200B;字段。
   * 复制/粘贴您的Salesforce **[!UICONTROL Security token]**
   * Select您的&#x200B;**[!UICONTROL API version]**。 Campaign [兼容性矩阵](../start/compatibility-matrix.md)中列出了支持的SFDC API版本。

1. 使用&#x200B;**启用**&#x200B;选项Select以在Campaign中激活帐户。

>[!NOTE]
>
>要批准设置，您需要注销并重新登录到Adobe Campaign客户端控制台。

## 要同步的Select表{#sfdc-create-tables}

您现在可以配置要同步的表。

1. 单击&#x200B;**[!UICONTROL Salesforce CRM configuration wizard...]**。
1. Select要同步的表，并启动该过程。
1. 在&#x200B;**[!UICONTROL Administration > Configuration > Data schemas]**&#x200B;节点中检查Adobe Campaign中生成的架构。

   在Campaign中导入的&#x200B;**Salesforce**&#x200B;架构示例：

   ![在salesforce上过滤的数据架构列表显示导入的Salesforce CRM源架构](assets/sfdc-schemas.png)

## 同步枚举{#sfdc-enum-sync}

创建架构后，您可以自动将枚举从Salesforce同步到Adobe Campaign。

1. 从&#x200B;**[!UICONTROL Synchronizing enumerations...]**&#x200B;链接打开助手。
1. Select与Salesforce枚举匹配的Adobe Campaign枚举。
您可以将Adobe Campaign枚举的所有值替换为CRM的值：要实现此目的，请在&#x200B;**[!UICONTROL Replace]**&#x200B;列中选择&#x200B;**[!UICONTROL Yes]**。

   ![同步枚举对话框使用“替换”列将CRM枚举映射到Campaign枚举](assets/sfdc-enum.png)

1. 单击&#x200B;**[!UICONTROL Next]**，然后单击&#x200B;**[!UICONTROL Start]**&#x200B;以开始导入枚举。

1. 浏览&#x200B;**[!UICONTROL Administration > Platform > Enumerations]**&#x200B;节点以检查导入的值。 在[Campaign界面设置](../config/ui-settings.md)中了解有关枚举的更多信息。

Adobe Campaign和Salesforce.com现已连接。 您可以设置两个系统之间的数据同步。

要在Adobe Campaign数据和SFDC之间同步数据，请创建工作流并使用&#x200B;**[!UICONTROL CRM connector]**&#x200B;活动。

在此页面[&#128279;](crm-data-sync.md)中了解有关数据同步的更多信息。

在此页面[&#128279;](../config/enumerations.md)中了解有关Campaign 中枚举管理的更多信息。
