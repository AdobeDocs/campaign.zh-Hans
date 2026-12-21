---
product: campaign
title: 管理优惠演示
description: 管理优惠演示
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: managing-an-offer-catalog
exl-id: 6158ffaa-cb08-4f77-82b8-b3e5e1bf7fd7
TQID: 'https://experienceleague.adobe.com/IhxfOIyBotVBe0e1tulwq73uI6uw6Es9rBXxwSnrric'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1238'
ht-degree: 0%
---
# 管理优惠演示{#managing-offer-presentation}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建和引用优惠呈现规则，并将其应用程序条件、句点和建议设置为计数，以便您可以根据已提出的建议历史记录排除优惠。

>[!ENDSHADEBOX]

## 推荐规则概述 {#presentation-rules-overview}

通过交互，您可以使用表示规则控制优惠建议的流程。 这些特定于交互的规则是类型规则。 它们允许您根据已对收件人作出的建议历史记录排除优惠。 它们会在环境中引用。

## 创建和引用优惠呈现规则 {#creating-and-referencing-an-offer-presentation-rule}

1. 转到&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Campaign management]** > **[!UICONTROL Typology management]** > **[!UICONTROL Typology rules]**&#x200B;节点。
1. 创建分类规则并选择&#x200B;**[!UICONTROL Offer presentation]**&#x200B;类型。

   ![具有新规则表单的类型规则节点，以及显示优惠呈现的规则类型列表](assets/offer_typology_001.png)

1. 指定应用规则的渠道。

   ![突出显示所有渠道的分类规则的渠道列表](assets/offer_typology_002.png)

1. 配置规则的应用条件。 有关详细信息，请参阅[演示规则设置](#presentation-rule-settings)。
1. 转到&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Campaign execution]** > **[!UICONTROL Typology management]** > **[!UICONTROL Typologies]**&#x200B;节点并创建将分组所有&#x200B;**[!UICONTROL Offer presentation]**&#x200B;类型规则的分类。

   ![已选择优惠类型且显示其“常规”选项卡的“类型”节点](assets/offer_typology_003.png)

1. 创建分类后，将光标放在分类规则上，并将它们分组到刚刚创建的分类。

   使用“添加类型”对话框列出所选优惠类型的![规则的“类型”选项卡](assets/offer_typology_004.png)

1. 在选件环境中，使用下拉列表引用分类。

   环境的![资格选项卡 — 访客选件环境，包含选件的选件呈现类型列表](assets/offer_typology_005.png)

## 推荐规则设置 {#presentation-rule-settings}

### 申请条件 {#application-criteria-}

**[!UICONTROL General]**&#x200B;选项卡中可用的应用程序条件允许您指定演示文稿规则将应用于的选件。 要实现此目的，您需要创建查询并选择相关选件，如下所述。

1. 在分类规则中，单击&#x200B;**[!UICONTROL Edit the rule application conditions...]**&#x200B;链接以创建查询。

   ![使用“编辑规则应用条件”链接突出显示的分类规则的“常规”选项卡](assets/offer_typology_006.png)

1. 在查询窗口中，您可以对要应用分类规则的选件应用过滤器。

   例如，您可以选择选件类别。

   ![查询与选件树中所选选选件类别相同的类别](assets/offer_typology_008.png)

### 优惠维度 {#offer-dimensions}

在&#x200B;**[!UICONTROL Offer presentation]**&#x200B;选项卡中，必须为演示文稿规则指定与环境中配置的维度相同的维度。

**[!UICONTROL Targeting dimension]**&#x200B;与将接收优惠建议的收件人表（默认为： `nms:recipients`）重合。 **[!UICONTROL Storage dimension]**&#x200B;与包含链接到定向维度的建议历史记录的表一致（默认情况下： `nms:propositionRcp`）。

![选件演示选项卡，其中的“定位”维度和存储维度字段突出显示](assets/offer_typology_009.png)

>[!NOTE]
>
>您也可以使用非标准表。 如果要使用特定的定向维度，则需要使用目标映射创建表以及专用环境。 有关更多信息，请参阅[创建选件环境](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/offers/interaction-settings/interaction-env#create-an-offer-environment){target="_blank"}（Campaign v8文档）。

### 期间 {#period}

这是一个从优惠展示日期开始的滑动时段。 它规定了优惠建议有效性的时间限制。 该规则不适用于在此期限之后提出的优惠建议。

期间从建议日期之前的&#x200B;**n**&#x200B;天开始，并在建议日期之后的&#x200B;**n**&#x200B;天结束，其中&#x200B;**n**&#x200B;对应于在&#x200B;**[!UICONTROL Period considered]**&#x200B;字段中输入的数字：

* 对于入站空间，建议日期是优惠展示日期。
* 对于出站空间，建议日期是投放联系日期（例如，在定位工作流中输入的投放日期）。

使用箭头可更改天数或直接输入句点（例如，“2d 6h”）。

![包含Sliding period， Period consided field highlighted的优惠呈现选项卡](assets/offer_typology_010.png)

### 建议的数量 {#number-of-propositions}

可以在排除/排除相关优惠之前设置可以提出的最大数量的建议。

使用箭头可更改优惠建议的数量。

![建议最大数量的“优惠演示”选项卡，“数量”字段突出显示](assets/offer_typology_011.png)

## 定义建议和收件人 {#defining-propositions-and-recipients}

通过&#x200B;**[!UICONTROL Propositions to count]**&#x200B;部分，您可以指定收件人和建议，如果&#x200B;**[!UICONTROL General]**&#x200B;选项卡中定义的优惠在建议历史记录中出现特定次数，则会导致排除这些优惠。

### 筛选建议 {#filtering-propositions}

您可以选择筛选条件，以根据渠道、相关优惠或之前分配的建议状态排除建议。

![仅在同一渠道上计入节的建议，优惠和建议状态筛选器突出显示](assets/offer_typology_014.png)

这些标准代表了呈现规则最常见的应用。 要使用其他条件，您可以使用&#x200B;**[!UICONTROL Limit propositions...]**&#x200B;链接创建查询。 有关详细信息，请参阅[创建对命题的查询](#creating-a-query-on-propositions)部分。

* **渠道筛选器**

  **[!UICONTROL On the same channel only]** ：用于排除在&#x200B;**[!UICONTROL General]**&#x200B;选项卡中指定的渠道上的优惠建议。

  例如，在&#x200B;**[!UICONTROL General]**&#x200B;选项卡中为规则指定的渠道是电子邮件。 如果到目前为止，规则适用的优惠仅在Web渠道中提供，则交互引擎可以在电子邮件投放中提供这些优惠。 但是，一旦通过电子邮件显示优惠，交互引擎将选择其他渠道来显示优惠。

  >[!NOTE]
  >
  >我们谈论的是频道，而不是空间。 如果规则必须排除Web渠道上的选件，则原本要显示在网站上的选件（例如，在横幅和页面正文中）不能显示在网站上（如果之前已显示选件）。
  >
  >对于涉及优惠呈现的工作流，只有在&#x200B;**[!UICONTROL All channels]**&#x200B;上配置了规则时，才会正确考虑这些规则。

* **筛选选件**

  此筛选器允许您将要计数的选件建议限制为一组特定的选件。

  **[!UICONTROL All offers]** ：默认值。 没有过滤器应用于选件。

  **[!UICONTROL Offer being presented]** ：如果已提供在&#x200B;**[!UICONTROL General]**&#x200B;选项卡中指定的选件，则会排除该选件。

  **[!UICONTROL Offers from the same category]** ：如果已提供来自同一类别的优惠，则会排除该优惠。

  **[!UICONTROL The offers which the rule applies to]** ：在&#x200B;**[!UICONTROL General]**&#x200B;选项卡中定义多个优惠时，此优惠集中的每个优惠建议都将被考虑在内，如果达到建议阈值，则以排除所有优惠结束。

  例如，在&#x200B;**[!UICONTROL General]**&#x200B;选项卡中定义了选件2、3和5。 建议的最大数量设置为2。 如果选件2和5均呈现一次，则计算出的建议数量将为2。 因此，我们永远不会提供选件3。

* **根据建议状态进行筛选**

  此筛选器允许您选择要在建议历史记录中考虑的优惠建议的最频繁状态。

  **[!UICONTROL Regardless of the proposition status]** ：默认值。 没有过滤器应用于建议状态。

  **[!UICONTROL Accepted or rejected propositions]** ：用于排除之前已接受或拒绝的优惠。

  **[!UICONTROL Accepted propositions]** ：用于排除之前已接受的优惠。

  **[!UICONTROL Rejected propositions]** ：用于排除之前显示的、已被拒绝的优惠。

### 定义收件人 {#defining-recipients}

要指定收件人，请单击&#x200B;**[!UICONTROL Edit the query from the targeting dimension...]**&#x200B;链接并选择规则涉及的收件人。

![编辑筛选查询向导选择文件夹中包含的收件人作为定向维度查询](assets/offer_typology_012.png)

### 创建建议查询 {#creating-a-query-on-propositions}

要指定通过查询计算的建议，请单击&#x200B;**[!UICONTROL Limit propositions...]**&#x200B;链接并指定要考虑的条件。

在以下示例中，两个演示之后要计数的建议是&#x200B;**呼叫中心**&#x200B;空间的&#x200B;**特殊优惠**&#x200B;类别中的建议，其权重低于&#x200B;**20**。

![将建议查询的权重、优惠空间以及权重限制在20以下以便建议计数](assets/offer_typology_013.png)
