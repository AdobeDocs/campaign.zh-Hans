---
product: campaign
title: 单元格产品建议
description: 单元格产品建议
feature: Workflows, Targeting Activity, Interaction
role: User
version: Campaign v8, Campaign Classic v7
exl-id: e2216dfd-1ef8-4747-b716-576fd6498fa6
TQID: 'https://experienceleague.adobe.com/rcPG-VXEtEll374z7DpQTQOcZ3MXauiZwPTwByTUSEk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '211'
ht-degree: 5%
---
# 单元格产品建议{#offers-by-cell}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何选择选件空间、使用筛选和限制规则定义子集以及选择交互中每个子集的选件，以便您可以指定呈现给每个区段的选件。

>[!ENDSHADEBOX]

利用&#x200B;**[!UICONTROL Offers by cell]**&#x200B;活动，可将集客群体（例如从查询）分发到多个区段中，并指定要为每个区段呈现的选件。

此活动只能与&#x200B;**交互**&#x200B;一起使用。 在[Campaign互动 — 选件管理](../../v8/interaction/interaction.md)中了解有关选件管理的更多信息。

操作步骤：

1. 在指定目标群体后添加&#x200B;**[!UICONTROL Offers by cell]**&#x200B;活动，然后打开它。
1. 在&#x200B;**[!UICONTROL General]**&#x200B;选项卡中，选择要显示优惠的优惠空间。
1. 在&#x200B;**[!UICONTROL Cells]**&#x200B;选项卡中，使用&#x200B;**[!UICONTROL Add]**&#x200B;按钮指定不同的子集：

   * 使用可用的筛选和限制规则指定子集群体。
   * 接下来，选择要向子集呈现的选件。 可用优惠是在上一步骤中选择的优惠空间上符合条件的优惠。

     ![按单元格显示优惠的子集窗口：筛选和记录限制选项、优惠空间和优惠列表。](assets/int_offer_per_cell1.png)

1. 然后，配置与您选择的渠道对应的投放活动。 请参阅[跨渠道投放](cross-channel-deliveries.md)。
