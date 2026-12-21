---
product: campaign
title: 配置人群样本
description: 了解如何通过专用用例执行A/B测试
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 1ca01cab-734a-4299-b112-04eec51222fb
TQID: 'https://experienceleague.adobe.com/HWbHtS5F-je1GiNdr25dD17W-MpJ-K3xp-T8kKC-c10'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '214'
ht-degree: 7%
---
# AB测试：配置群体示例 {#step-2--configuring-population-samples}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何配置查询和拆分活动，使用随机采样创建群体A和B，并生成剩余群体，以便您只定向每个投放的部分群体。

>[!ENDSHADEBOX]

## 配置查询活动 {#configuring-the-query-activity}

* 双击&#x200B;**[!UICONTROL Query]**&#x200B;活动。

  ![](assets/use_case_abtesting_createrecipients_001.png)

* 单击&#x200B;**[!UICONTROL Edit query]**&#x200B;链接并选择要定位的收件人。

  ![](assets/use_case_abtesting_createrecipients_002.png)

* 将&#x200B;**[!UICONTROL Query]**&#x200B;活动链接到&#x200B;**[!UICONTROL Split]**&#x200B;活动。

  ![](assets/use_case_abtesting_createrecipients_003.png)

## 配置拆分活动 {#configuring-the-split-activity}

利用此活动，可创建多个群体：接收投放A的群体、接收投放B的群体和其余群体。 通过使用随机选择，您可以只定向每次投放的部分群体。

1. 创建群体A：

   * 双击&#x200B;**[!UICONTROL Split]**&#x200B;活动。

     ![](assets/use_case_abtesting_createrecipients_004.png)

   * 在现有选项卡中，将标签更改为群体A。

     ![](assets/use_case_abtesting_createrecipients_005.png)

   * 选择 **[!UICONTROL Limit the selected records]** 选项。

     ![](assets/use_case_abtesting_createrecipients_006.png)

   * 单击&#x200B;**[!UICONTROL Edit]**&#x200B;链接，选择&#x200B;**[!UICONTROL Activate random sampling]**，然后单击&#x200B;**[!UICONTROL Next]**。

     ![](assets/use_case_abtesting_createrecipients_007.png)

   * 将阈值设置为10%，然后单击&#x200B;**[!UICONTROL Finish]**。

     ![](assets/use_case_abtesting_createrecipients_008.png)

1. 创建群体B：

   * 单击&#x200B;**[!UICONTROL Add]**&#x200B;为群体B创建新选项卡。

     ![](assets/use_case_abtesting_createrecipients_009.png)

   * 与之前一样，将人口限制为10%。

     ![](assets/use_case_abtesting_createrecipients_010.png)

1. 创建剩余群体：

   * 转到 **[!UICONTROL General]** 选项卡。

     ![](assets/use_case_abtesting_createrecipients_011.png)

   * 选择 **[!UICONTROL Generate complement]**。

     ![](assets/use_case_abtesting_createrecipients_012.png)

   * 更改标签以指定此群体既不包括A也不包括B，然后单击&#x200B;**[!UICONTROL OK]**&#x200B;以关闭活动。

     ![](assets/use_case_abtesting_createrecipients_013.png)

您现在可以创建这两个投放模板。 [了解详情](a-b-testing-uc-delivery-templates.md))。
