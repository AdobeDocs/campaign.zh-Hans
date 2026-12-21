---
product: campaign
title: 扩展示例
description: 扩展示例
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: advanced-parameters
exl-id: d4acf99b-cef4-48f7-b4cd-c032ec12592f
TQID: 'https://experienceleague.adobe.com/TQZaYrJop03HAw47XPFqgmoxb073iC-xztTp-f-5dEk'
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
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '228'
ht-degree: 2%
---
# 扩展示例{#extension-example}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用新属性扩展nms:interaction架构，在资格标准中使用它们，并在SOAP调用中引用它们，以便您可以扩充优惠的资格标准。

>[!ENDSHADEBOX]

对于入站联系人（呼叫中心或网站），可使用一组资格规则向给定联系人建议最相关的选件。 要扩充优惠的资格标准，请扩展&#x200B;**nms:interaction**&#x200B;架构。

* 要添加新交互上下文，请扩展&#x200B;**nms:interaction**&#x200B;架构并在该架构中创建所需数量的&#x200B;**attribute**&#x200B;元素。

  在以下示例中，添加的标准是国家/地区代码和上次访问的页面。

  ![添加了具有国家/地区代码和上次访问页面属性的交互数据架构。](assets/s_ncs_configuration_offer_schemas.png)

* 然后，您可以在定义资格标准定义时使用之前创建的属性。

  在以下示例中，我们可以创建资格标准，以根据用户所在的国家/地区或他们查看的上一个网页来显示选件。

  ![合格查询编辑器，其国家/地区代码和上次访问页面交互字段均可选作条件。](assets/s_ncs_configuration_offer_context.png)

* 配置SOAP调用时，插入&#x200B;**上下文** XML元素以引用在交互架构中添加的上下文信息。 有关详细信息，请参阅[通过SOAP集成（服务器端）](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/offers/inbound/interaction-integration){target="_blank"}（Campaign v8文档）。
