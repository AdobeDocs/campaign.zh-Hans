---
product: campaign
title: 创建过滤器
description: 了解如何为自定义表创建过滤器
feature: Profiles, Custom Resources
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 6fad3dac-9af0-4796-adcf-d1de4b255aca
TQID: 'https://experienceleague.adobe.com/o8D1KiuODDNW87aki7q7ZaRU0vNITegmsMRCJ08YUzo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 3%
---
# 创建过滤器{#creating-filters}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何为新收件人表创建预定义过滤器，以便该过滤器在目标选择窗口中可用，且具有与收件人的区段相同的功能。

>[!ENDSHADEBOX]

就像随Adobe Campaign提供的内置收件人表一样，新的收件人表可能会接收一批预定义过滤器。

这些过滤器将在目标选择窗口中提供，且具有与收件人区段相同的功能（使用参数输入表单、文件夹等）。

1. 转到&#x200B;**[!UICONTROL Administration > Configuration > Predefined filters]**&#x200B;节点。
1. 创建新筛选器。
1. 输入筛选器的&#x200B;**[!UICONTROL Label]**，然后在&#x200B;**[!UICONTROL Document type]**&#x200B;字段中选择与外部收件人表匹配的架构。
1. 根据架构的字段创建您的&#x200B;**[!UICONTROL filtering conditions]**。
1. 保存过滤器。
