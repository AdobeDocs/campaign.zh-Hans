---
title: 使用Campaign交互环境
description: 了解如何为Campaign交互创建环境
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 31f38870-1781-4185-9022-d4fd6a31c94a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/SQgbIgxLE5Ef10i6wI07XBeEgBsTpxpMrFIMjgv5Lwo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '516'
ht-degree: 1%
---
# 使用环境{#work-with-environments}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解Design和Live环境的工作方式，以及如何创建匿名交互的环境，以便根据联系人是否识别，向联系人提供不同的选件。

>[!ENDSHADEBOX]

## 实时和设计环境{#live-design-environments}

交互操作有两种类型的选件环境：

* **[!UICONTROL Design]**&#x200B;选件环境，其中包含正在编辑且可更改的选件。 这些选件尚未经过批准周期，不会发送给联系人。
* **[!UICONTROL Live]**&#x200B;优惠环境包含向联系人呈现的已批准优惠。 此环境中的选件处于只读状态。

![包含设计和实时优惠环境的资源管理器树，每个环境都包含优惠空间和管理文件夹。](assets/offer_environments_overview_001.png)

每个&#x200B;**[!UICONTROL Design]**&#x200B;环境都链接到&#x200B;**[!UICONTROL Live]**&#x200B;环境。 选件完成后，其内容和资格规则需要经过批准周期。 此周期完成后，相关选件将自动部署到&#x200B;**[!UICONTROL Live]**&#x200B;环境。 从现在开始，它将可供交付。

默认情况下，Campaign附带一个&#x200B;**[!UICONTROL Design]**&#x200B;环境和与其关联的&#x200B;**[!UICONTROL Live]**&#x200B;环境。 两个环境都已预配置为以[内置的收件人表](../dev/datamodel.md#ootb-profiles)为目标。

>[!NOTE]
>
>要定位收件人表，您需要使用目标映射助手创建环境。 [了解详情](#creating-an-offer-environment)。

![设计环境的“常规”选项卡，其设计类型及其“链接的实时环境”字段突出显示。](assets/offer_environments_overview_002.png)

投放经理只能查看&#x200B;**[!UICONTROL Live]**&#x200B;环境并利用选件进行投放。 优惠经理可以查看和使用&#x200B;**[!UICONTROL Design]**&#x200B;环境，还可以查看&#x200B;**[!UICONTROL Live]**&#x200B;环境。 [了解详情](interaction-operators.md)

## 为匿名交互创建环境{#create-an-offer-environment}

默认情况下，Campaign附带内置环境以定向收件人表（已识别的选件）。 要定位其他表（例如访问您网站进行入站交互的匿名用户档案），您需要更新配置。

按照下面的步骤进行操作：

1. 浏览到&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Campaign management]** > **[!UICONTROL Target mappings]**，右键单击要使用的目标映射并选择&#x200B;**[!UICONTROL Actions]** > **[!UICONTROL Modify the options of the targeting dimension]**。

   ![使用“操作”菜单的“目标映射”列表和修改所选目标维度的选项。](assets/offer_env_anonymous_001.png)

1. 单击&#x200B;**[!UICONTROL Next]**，选择&#x200B;**[!UICONTROL Generate a storage schema for propositions]**&#x200B;选项，然后单击&#x200B;**[!UICONTROL Save]**。

   使用为所选建议生成存储架构的向导的![扩展步骤。](assets/offer_env_anonymous_002.png)

   >[!NOTE]
   >
   >如果选项已选中，请取消选中该选项，然后重新选中。

1. Adobe Campaign使用之前启用的目标映射中的定位信息创建两个环境 — **[!UICONTROL Design]**&#x200B;和&#x200B;**[!UICONTROL Live]**。 环境已预先配置了定位信息。

如果已激活&#x200B;**[!UICONTROL Visitor]**&#x200B;映射，则会在环境的&#x200B;**[!UICONTROL General]**&#x200B;选项卡中自动选中&#x200B;**[!UICONTROL Environment dedicated to incoming anonymous interactions]**&#x200B;框。

此选项允许您激活特定于匿名交互的功能，尤其是在配置环境优惠空间时。 您还可以配置相应的选项，以便从“已识别”环境切换到“匿名”环境。

例如，您可以将收件人环境选件空间（已识别的联系人）链接到与访客环境（未识别的联系人）匹配的选件空间。 这样，根据此联系人是否识别，将向联系人提供不同的选件。 有关详细信息，请参阅[创建优惠空间](interaction-offer-spaces.md)。

![访客设计和实时环境，并选中了专用于传入匿名交互的选项。](assets/offer_env_anonymous_003.png)

>[!NOTE]
>
>有关入站渠道上的匿名交互的详细信息，请参阅[匿名交互](anonymous-interactions.md)。
