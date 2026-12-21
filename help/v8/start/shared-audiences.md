---
title: 使用 Adobe Experience Cloud 解决方案共享受众
description: 了解如何使用 Adobe Experience Cloud 解决方案共享受众
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '346'
ht-degree: 40%
---
# 与[!DNL Adobe CX Enterprise]解决方案共享受众{#shared-audiences}


>[!CAUTION]
>
>要与Adobe CX Enterprise解决方案共享受众，您需要实施Adobe Identity Management System (IMS)。 [了解有关连接到Adobe ID的更多信息](connect.md)。

通过Adobe Campaign，您可以与Adobe CX Enterprise服务共享受众和区段。 提供了两个选项：

* **选项1：Adobe Experience Platform源和目标。** 将Adobe Experience Platform区段数据发送到Adobe Campaign。 要实施此集成，您需要将Real-Time Customer Data Platform (RTCDP)连接到Campaign。 [在本节中了解详情](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=zh-Hans){target="_blank"}
* **选项2：Adobe People核心服务或Adobe Audience Manager。** 将&#x200B;**Adobe Campaign**&#x200B;与&#x200B;**People核心服务**&#x200B;或Adobe Audience Manager集成。 然后，您将能够：

  * 从其他[!DNL CX Enterprise]解决方案导入共享受众/区段到Adobe Campaign。 可通过 Adobe Campaign 中的列表导入受众。
  * 以[!DNL CX Enterprise]共享受众的形式导出列表。 这些受众可在您使用的其他[!DNL CX Enterprise]解决方案中使用。 在工作流中完成定位后，可使用专门的 **[!UICONTROL Update shared audience]** 活动导出受众。

此集成支持两种类型的 Adobe Experience Cloud ID：

* **访客 ID**：此类标识符可协调 Adobe Experience Cloud 访客与 Adobe Campaign 收件人。
* **声明的 ID**：此类型的标识符会使所有类型的数据与 Adobe Campaign 数据库中的元素相协调。 它在 Adobe Campaign 中表示为预定义的合并关键项。

  >[!NOTE]
  >
  > 声明的 ID 数据源现在还可以与 People 核心服务集成一起使用。
  >
  >如果您使用People核心服务集成，并且想要添加Audience Manager集成，则需要Adobe Audience Manager顾问的帮助，以避免在Adobe Audience Manager上下文中转换为使用此声明的ID数据源时收集的所有ID同步丢失。

请参阅：

[Adobe Audience Manager文档](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html?lang=zh-Hans){target="_blank"}

[Adobe Experience Cloud中央界面组件指南](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html?lang=zh_Hans){target="_blank"}

