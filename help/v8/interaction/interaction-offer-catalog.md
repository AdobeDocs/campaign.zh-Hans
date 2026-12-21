---
title: Campaign交互优惠目录
description: 了解如何创建优惠目录
feature: Interaction, Offers
role: Developer
level: Beginner
exl-id: 911096e2-0307-46a8-873c-ee2248b8e3e8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/mEif2EAPpb8XtjHY-eWxEfnRS-zdx5ezYI1Td9JPbG0'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '500'
ht-degree: 1%
---
# 创建产品建议目录

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建具有资格日期的优惠类别并添加备用类别，以便在没有更高权重的优惠时，收件人将至少收到来自此类别的优惠。

>[!ENDSHADEBOX]

作为&#x200B;**优惠经理**，您负责创建优惠目录。

优惠目录与单个预先存在的环境相关联。 此目录中的选件只能与此同一环境中指定的空间关联。

在创建选件之前，必须先指定一个[环境](interaction-env.md)，该环境包含一组选件的所有特征（资格、目标限制、呈现规则），这些特征将按类别排序，并且包含其空间列表。

## 创建产品建议类别{#creating-offer-categories}

选件会按类别/子类别进行整理。 类别是在&#x200B;**[!UICONTROL Design]**&#x200B;环境中创建的，并在其包含的选件获得批准后自动部署在&#x200B;**[!UICONTROL Live]**&#x200B;环境中（即，使其可用）。 **[!UICONTROL Design]**&#x200B;环境包含接收所有选件的默认类别。 可以创建子类别以将层次结构添加到目录选件。

对于每个类别，您可以定义&#x200B;**资格日期**，该日期是类别中包含的优惠可以展示给其目标的时间段。 您还可以调整类别的权重，以优先考虑优惠演示。

要创建新类别，请执行以下步骤：

1. 浏览到&#x200B;**[!UICONTROL Offer catalog]**&#x200B;文件夹。

   ![浏览器树，在“优惠 — 设计和环境 — 收件人”下选择了优惠目录文件夹](assets/offer_cat_create_001.png)

1. 右键单击并从下拉列表中选择&#x200B;**[!UICONTROL Create a new "Offer category" folder]**。

   ![优惠目录上的上下文菜单，其中的“新建优惠类别”文件夹选项突出显示](assets/offer_cat_create_002.png)

1. 重新命名类别。 您稍后可以使用&#x200B;**[!UICONTROL General]**&#x200B;选项卡编辑标签。

   ![名为Neobank的新类别文件夹 — 优惠目录树中的个人银行业务，可重命名](assets/offer_cat_create_003.png)

   >[!NOTE]
   >
   >重复这些步骤以创建所需数量的类别。

   此后，您可以根据需要执行以下操作：

   * 从&#x200B;**[!UICONTROL Eligibility]**&#x200B;选项卡分配资格日期。

     ![包含“开始日期”和“结束日期”字段、日历打开和目标筛选器的“编辑查询”链接的资格选项卡](assets/offer_cat_create_004.png)

   * **[!UICONTROL Edit query]**&#x200B;以将筛选器应用到优惠目标。

   * 资格规则概述。 要查看其内容，请单击&#x200B;**[!UICONTROL Schedule and eligibility rules of the offer]**&#x200B;链接。

## 添加后备类别

为确保所有接受者都收到优惠建议，可以在建议中系统地添加一个或多种优惠类别。

这些后备优惠必须具有低（但非空）权重，以便只有在没有更高权重优惠符合条件时才会考虑它们。

此外，不得对这些优惠应用演示规则，以确保始终将优惠包含在推荐中。 这意味着，在建议期间，如果没有可用的较高权重优惠，则收件人将至少从此类别收到一个优惠。

要在建议中包含后备类别，请执行以下步骤：

1. 浏览到优惠目录。
1. 单击&#x200B;**[!UICONTROL Eligibility]**&#x200B;选项卡并选择&#x200B;**[!UICONTROL Always include this category in the recommendations]**&#x200B;选项。
1. 单击 **[!UICONTROL Save]**。

   ![类别资格选项卡，“始终”将此类别包含在所选推荐中](assets/offer_cat_default_001.png)
