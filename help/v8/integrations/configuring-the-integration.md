---
product: campaign
title: 配置Adobe Experience Manager集成
description: 了解如何配置Campaign-AEM集成
feature: Experience Manager Integration
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
exl-id: 54ee88b2-e646-4fb9-abec-957f0096f15f
TQID: 'https://experienceleague.adobe.com/9IREhm2ZwMGCGIMbTQYOpSA4PiLxoJOVPQty4WreUWY'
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
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 4%
---
# 配置Campaign-AEM集成{#configuring-the-integration}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何安装AEM集成包、配置外部帐户和筛选AEM资源，以便您可以检索专门设计用于Adobe Campaign的Experience Manager内容。

>[!ENDSHADEBOX]

## Adobe Campaign中的配置步骤 {#configuring-in-adobe-campaign}

要同时使用这两种解决方案，必须将其配置为相互连接。

执行以下步骤，在Adobe Campaign中启动配置：

1. [在Adobe Campaign中安装AEM集成包](#install-the-aem-integration-package-in-adobe-campaign)
1. [配置外部帐户](#configure-the-external-account)
1. [配置AEM资源筛选](#configure-aem-resources-filtering)

用于高级配置，例如管理个性化字段和块。 请参阅Adobe Experience Manager [文档](https://helpx.adobe.com/cn/experience-manager/6-5/sites/administering/using/campaignonpremise.html)。

### 在Adobe Campaign中安装AEM集成包 {#install-the-aem-integration-package-in-adobe-campaign}

您首先需要安装&#x200B;**[!UICONTROL AEM integration]**&#x200B;包。

1. 从您的Adobe Campaign实例中，从上方工具栏中选择&#x200B;**[!UICONTROL Tools]**。
1. 选择 **[!UICONTROL Tools > Advanced > Import package...]**。

   ![](assets/aem_config_1.png)

1. 选择 **[!UICONTROL Install a standard package]**。
1. 选中&#x200B;**[!UICONTROL AEM integration]**，然后单击&#x200B;**[!UICONTROL Next]**&#x200B;按钮。

   ![](assets/aem_config_2.png)

1. 在下一个窗口中，单击&#x200B;**[!UICONTROL Start]**&#x200B;按钮开始安装包。 安装完成后，请关闭该窗口。

### 为AEM运算符配置安全区域 {#configure-the-security-zone-for-aem-operator}

**[!UICONTROL AEM integration]**&#x200B;程序包在Campaign中设置了&#x200B;**[!UICONTROL aemserver]**&#x200B;运算符。 此运算符用于将Adobe Experience Manager服务器连接到Adobe Campaign。

您需要为此操作员配置一个安全区域，以通过Adobe Experience Manager连接到Adobe Campaign。

联系[Adobe客户关怀](https://helpx.adobe.com/cn/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html)团队以配置安全区域，并允许Adobe Experience Manager使用登录名和密码连接到Adobe Campaign。 我们建议创建一个专用于AEM的安全区域。

### 配置外部帐户 {#configure-the-external-account}

**[!UICONTROL AEM integration]**&#x200B;包已为Adobe Experience Cloud创建外部帐户。 您现在需要将其配置为与您的Adobe Experience Manager实例连接。

要配置AEM外部帐户，请执行以下步骤：

1. 单击 **[!UICONTROL Explorer]** 按钮。

   ![](assets/aem_config_3.png)

1. 选择 **[!UICONTROL Administration > Platform > External accounts]**。
1. 从&#x200B;**[!UICONTROL External account]**&#x200B;列表中选择&#x200B;**[!UICONTROL AEM instance]**。
1. 输入AEM创作实例的参数：

   * **[!UICONTROL Server]**
   * **[!UICONTROL Account]**
   * **[!UICONTROL Password]**

   >[!NOTE]
   >
   >确保您的&#x200B;**[!UICONTROL Server]**&#x200B;地址不以尾随斜杠结尾。

   ![](assets/aem_config_4.png)

1. 选中&#x200B;**[!UICONTROL Enabled]**&#x200B;框。
1. 单击 **[!UICONTROL Save]** 按钮。

### 配置AEM资源筛选 {#configure-aem-resources-filtering}

**AEMResourceTypeFilter**&#x200B;选项用于筛选可在Adobe Campaign中使用的Experience Manager资源类型。 这允许Adobe Campaign检索专门设计为仅在Adobe Campaign中使用的Experience Manager内容。

检查是否已配置&#x200B;**[!UICONTROL AEMResourceTypeFilter]**&#x200B;选项：

1. 单击 **[!UICONTROL Explorer]** 按钮。
1. 选择 **[!UICONTROL Administration > Platform > Options]**。
1. 从&#x200B;**[!UICONTROL Options]**&#x200B;列表中选择&#x200B;**[!UICONTROL AEMResourceTypeFilter]**。
1. 在&#x200B;**[!UICONTROL Value (text)]**&#x200B;字段中，路径应如下所示：

   ```
   mcm/campaign/components/newsletter,mcm/campaign/components/campaign_newsletterpage,mcm/neolane/components/newsletter
   ```

   或者，在某些情况下：

   ```
   mcm/campaign/components/newsletter
   ```

   ![](assets/aem_config_5.png)

## Adobe Experience Manager中的配置步骤 {#configuring-in-adobe-experience-manager}

执行以下步骤，在Adobe Experience Manager中启动配置：

1. 将&#x200B;**replication**&#x200B;配置为从AEM创作实例复制到AEM发布实例。

   要了解如何配置复制，请参阅Adobe Experience Manager [文档](https://helpx.adobe.com/cn/experience-manager/6-5/sites/deploying/using/replication.html)。

1. 通过配置专用的&#x200B;**Adobe Experience Manager**&#x200B;将Cloud Service连接到Adobe Campaign。

   要了解如何通过Cloud Service连接两个解决方案，请参阅Adobe Experience Manager [文档](https://helpx.adobe.com/cn/experience-manager/6-5/sites/administering/using/campaignonpremise.html#ConfiguringAdobeExperienceManager) 。

1. 配置&#x200B;**外部化器服务**。

   要了解如何配置它，请参阅Adobe Experience Manager [文档](https://helpx.adobe.com/cn/experience-manager/6-5/sites/developing/using/externalizer.html)。
