---
product: campaign
title: 配置投放
description: 了解如何通过专用用例执行A/B测试
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
exl-id: 809de30b-7d08-40de-bf3e-dc80d62eae80
TQID: 'https://experienceleague.adobe.com/7fr4R6dly8-CJh9XYRpAwus1-AUJaz496LOPrWebt0k'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '283'
ht-degree: 0%
---
# ab测试：在工作流中配置投放 {#step-4--configuring-the-deliveries-in-the-workflow}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将拆分活动链接到群体A和B的电子邮件投放，选择其模板，并配置一个5天等待活动，以便您能够了解投放A和B的结果。

>[!ENDSHADEBOX]

创建[群体](a-b-testing-uc-population-samples.md)后，即可配置投放。 在此使用案例中，前两个投放使您能够向群体A和B发送不同的内容。第三个投放是回退投放：将发送给不属于A或B的收件人。其内容将由脚本计算，并将与A或B相同，具体取决于哪个脚本的打开率最高。 我们需要为第三次投放配置等待期，以便了解投放A和B的结果。这就是第三个投放包含&#x200B;**[!UICONTROL Wait]**&#x200B;活动的原因。

1. 转到&#x200B;**[!UICONTROL Split]**&#x200B;活动，并将定向为群体A的过渡链接到工作流中已存在的某个电子邮件投放。

   ![](assets/use_case_abtesting_createdeliveries_001.png)

1. 双击投放以将其打开。
1. 使用下拉列表，为投放A选择模板。

   ![](assets/use_case_abtesting_createdeliveries_003.png)

1. 单击&#x200B;**[!UICONTROL Continue]**&#x200B;查看投放，然后保存它。

   ![](assets/use_case_abtesting_createdeliveries_002.png)

1. 将定向到群体B的&#x200B;**[!UICONTROL Split]**&#x200B;活动的过渡链接到第二个电子邮件投放。

   ![](assets/use_case_abtesting_createdeliveries_004.png)

1. 打开投放并在投放B中选择模板，然后保存投放。

   ![](assets/use_case_abtesting_createdeliveries_005.png)

1. 将定向到剩余群体的过渡链接到&#x200B;**[!UICONTROL Wait]**&#x200B;活动。

   ![](assets/use_case_abtesting_createdeliveries_006.png)

1. 打开&#x200B;**[!UICONTROL Wait]**&#x200B;活动并配置5天的等待期。

   ![](assets/use_case_abtesting_createdeliveries_007.png)

1. 将&#x200B;**[!UICONTROL Wait]**&#x200B;活动链接到&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动。

   ![](assets/use_case_abtesting_createdeliveries_008.png)

您现在可以创建脚本。 [了解详情](a-b-testing-uc-script.md)。
