---
title: 与Adobe Experience Platform共享和同步受众和配置文件属性
description: 了解如何将Adobe Experience Platform受众和配置文件属性与Campaign同步
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 21cf5611-ccaa-4e83-8891-a1a2353515aa
TQID: 'https://experienceleague.adobe.com/sQgS-ig3-OfCLseGyqsbismNI-qqy1E2io6P17HZsUU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 0%
---
# 与Adobe Experience Platform共享和同步受众 {#gs-ac-aep}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将Adobe Experience Platform受众发送到Campaign、将投放和跟踪日志发送回Adobe Experience Platform以供分析以及同步配置文件属性，以便定期更新它们。

>[!ENDSHADEBOX]

Adobe Campaign Managed Cloud Service目标和Source连接器允许Adobe Campaign与Adobe Experience Platform之间的无缝集成。 通过此集成，您可以：

* 将Adobe Experience Platform受众发送到Adobe Campaign，并将投放和跟踪日志发回到Adobe Experience Platform以进行分析，
* 将Adobe Experience Platform配置文件属性引入Adobe Campaign并实施同步流程，以便定期更新这些属性。

## 将Adobe Experience Platform受众发送到Campaign {#audiences}

将Adobe Experience Platform受众发送到Adobe Campaign并发送回投放和跟踪日志的主要步骤如下：

* 使用Adobe Campaign Managed Cloud Services **目标连接**&#x200B;将Experience Platform区段发送到Adobe Campaign：

  1. 访问Adobe Experience Platform目标目录并创建新的&#x200B;**[!UICONTROL Adobe Campaign Managed Cloud Services]**&#x200B;连接。
  1. 提供要使用的Campaign实例的详细信息，并选择&#x200B;**[!UICONTROL Audience sync]**&#x200B;作为同步类型。

     ![在Experience Platform中配置新的目标页面，并将Select同步类型设置为“受众”同步](assets/aep-audience-sync.png){width="800" align="center"}

  1. Select要发送到Adobe Campaign的区段。
  1. 在受众中配置要导出的属性。
  1. 配置流后，即可将所选受众激活到Adobe Campaign中。

     ![Adobe Campaign Audiences文件夹的AEP控制台列表，显示同步的区段和受众详细信息](assets/aep-destination.png){width="800" align="center"}

  有关如何配置目标的详细信息，请参阅[Adobe Campaign Managed Cloud Services连接文档](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}

* 使用Adobe Campaign Managed Cloud Services **Source连接**&#x200B;将Adobe Campaign投放和跟踪日志发送到Adobe Experience Platform：

  为此，请配置新的Adobe Campaign Managed Cloud Services **Source连接**&#x200B;以将Campaign事件摄取到Adobe Experience Platform。 提供要使用的Campaign实例和架构的详细信息，选择应在其中摄取数据的数据集，然后配置要检索的字段。 [了解如何创建Adobe Campaign Managed Cloud Services源连接](https://www.adobe.com/go/sources-campaign-ui-en)

  ![包含已摄取的记录、批次和成功状态的Adobe Campaign跟踪日志数据集活动页面](assets/aep-logs.png){width="800" align="center"}

## 在Adobe Experience Platform和Adobe Campaign之间同步配置文件属性 {#profile}

通过将Adobe Campaign与Adobe Experience Platform连接，您可以引入其他配置文件属性，这些属性与Adobe Experience Platform上的配置文件相关联并设置了同步流程，以便在Adobe Campaign数据库中更新。

例如，假设您捕获Adobe Experience Platform中的“选择启用”和“选择禁用”值。 通过此连接，您可以将这些值引入Adobe Campaign并实施同步过程，以便定期更新它们。

>[!NOTE]
>
>配置文件属性同步适用于Adobe Campaign数据库中已存在的配置文件。

将Adobe Experience Platform配置文件属性与Adobe Campaign同步的主要步骤如下：

1. 访问Adobe Experience Platform目标目录并创建新的&#x200B;**[!UICONTROL Adobe Campaign Managed Cloud Services]**&#x200B;连接。
1. 提供要使用的Campaign实例的详细信息，并选择&#x200B;**[!UICONTROL Profile sync (Update only)]**&#x200B;作为同步类型。

   ![在Experience Platform中配置新的目标页面，并将Select同步类型设置为配置文件同步（仅更新）](assets/aep-profile-sync.png){width="800" align="center"}

1. Select定向用户档案的区段将更新到Adobe Campaign数据库中。
1. 配置要更新到Adobe Campaign中的配置文件属性。
1. 配置流后，选定的配置文件属性将与Adobe Campaign同步，并针对目标中配置的区段定向的所有配置文件进行更新。

有关如何配置目标的详细信息，请参阅[Adobe Campaign Managed Cloud Services连接文档](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}