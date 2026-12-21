---
title: 使用目标映射
description: 了解如何使用和创建目标映射
feature: Audiences, Profiles
role: User, Developer
level: Beginner, Intermediate
exl-id: 5256fc15-1878-4064-9c75-7876a3826b83
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ArJJi775HkzlpPOu-SoKg8UTcYTperTC1ySmXrHHpJg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '484'
ht-degree: 4%
---
# 使用目标映射{#gs-target-mappings}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何查看内置的目标映射并创建自定义目标映射，以便在自定义收件人表或其他筛选维度上定位投放。

>[!ENDSHADEBOX]

默认情况下，电子邮件和短信投放模板以&#x200B;**[!UICONTROL Recipients]**&#x200B;为目标。 因此，它们的目标映射使用&#x200B;**nms:recipient**&#x200B;表的字段。

对于推送通知，默认目标映射为链接到收件人表的&#x200B;**订阅者应用程序(nms:appSubscriptionRcp)**。

您可以为投放使用其他目标映射，或创建新的目标映射。

## 内置目标映射 {#ootb-mappings}

Adobe Campaign附带以下内置目标映射：

| 名称 | 使用至 | 架构 |
|---|---|---|
| 收件人 | 投放到收件人（内置收件人表） | nms:recipient |
| 访客 | 向通过反向链接（病毒式营销）收集用户档案的访客投放，例如。 | nms:visitor |
| 订阅 | 发送给订阅了新闻稿等信息服务的收件人 | nms:subscription |
| 访客订阅 | 向订阅了信息服务的访客投放 | nms:visitorSub |
| 运算符 | 交付给Adobe Campaign操作员 | nms:operator |
| 外部文件 | 通过包含投放所需所有信息的文件投放 | 无链接架构，未输入目标 |
| 订阅者应用程序 | 投放到订阅了应用程序的收件人 | nms:appSubscriptionRcp |


## 创建一个目标映射 {#new-mapping}

您还可以创建目标映射。 例如，在下列情况下，您可能需要添加自定义目标映射：

* 您使用自定义收件人表，
* 您可以配置一个过滤维度，它与“目标映射”屏幕上的内置定向维度不同。

在[更改您的默认收件人表](../dev/custom-recipient.md)中了解有关自定义收件人表的详细信息。

Adobe Campaign目标映射创建向导可帮助您创建使用自定义目标映射所需的所有架构。

1. 从Adobe Campaign资源管理器浏览到&#x200B;**[!UICONTROL Administration]** `>` **[!UICONTROL Campaign Management]** `>` **[!UICONTROL Target mappings]**。

1. 创建新的目标映射，并选择自定义架构作为定向维度。

   ![Select的“新建目标映射”向导的定位维度步骤，其中包含“标签客户端”和“定位维度合同”。](assets/new-target-mapping.png)


1. 指示存储用户档案信息的字段：姓氏、名字、电子邮件、地址等。

   ![编辑地址表单步骤，其中每个投放地址字段（如电子邮件）都链接到新维度的字段。](assets/wf_new_mapping_define_join.png)

1. 指定用于信息存储的参数，包括扩展架构的后缀，以便轻松识别它们。

   ![存储步骤，包含用于存储排除项和消息的命名空间、扩展架构的后缀和排除项选项。](assets/wf_new_mapping_define_names.png)

   您可以选择是存储排除项(**excludelog**)、包含消息(**broadlog**)还是存储在单独的表中。

   您还可以选择是否管理此投放映射(**trackinglog**)的跟踪。

1. 然后，选择要考虑的扩展。 扩展类型取决于您的Campaign设置和加载项。

   在优惠引擎下选择了“为建议生成存储架构”选项的![扩展步骤。](assets/wf_new_mapping_define_extensions.png)

   单击&#x200B;**[!UICONTROL Save]**&#x200B;按钮以启动投放映射创建：根据所选参数自动创建所有链接表。
