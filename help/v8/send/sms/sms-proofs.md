---
title: 短信发送校样
description: 了解如何发送短信投放验证
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: d2ec4d92-7f00-47c8-98e6-0613d6387de0
TQID: 'https://experienceleague.adobe.com/mAVky406-MXlkv76bqxfmolzhemVCUYKhQF1ESceRdE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 1%
---
# 发送短信投放的证明 {#sms-proof}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何发送包含特定验证目标、地址替换或种子地址的短信投放验证，并运行分析以确保您的内容在发送给受众之前获得批准。

>[!ENDSHADEBOX]

Adobe强烈建议您设置投放验证周期。 在将内容发送给受众之前，请确保内容已获批准。

您可以发送短信投放的验证来验证它：

1. 单击&#x200B;**[!UICONTROL Send a proof]**&#x200B;按钮，将打开一个窗口

   ![使用定位模式列表发送验证对话框：特定验证目标、地址替换、种子地址或两者](assets/proof_targeting.png){zoomable="yes"}

   您可使用多种模式来发送验证：

   * **[!UICONTROL Definition of a specific proof target]**：允许您使用过滤器查询数据库中的地址作为验证目标
   * **[!UICONTROL Substitution of the address]**：允许您输入测试地址，并使用目标收件人数据验证内容。 可以手动输入替代地址，也可以从下拉列表中选择替代地址。 关联的[枚举](../../config/enumerations.md)是&#x200B;**[!UICONTROL Substitution address (rcpAddress)]**。
     默认情况下，会随机执行替换，但您可以通过&#x200B;**[!UICONTROL Detail]**&#x200B;图标从主目标中选择特定收件人。
   * **[!UICONTROL Seed addresses]**：允许您访问种子地址作为验证目标。 这些地址可以从文件导入或手动输入。
   * **[!UICONTROL Specific target and Seed addresses]**：允许您合并来自收件人的种子地址和地址。

1. 选择您的&#x200B;**[!UICONTROL Targeting mode]**&#x200B;后，根据它添加您的证明地址

   在以下示例中，我们选择&#x200B;**[!UICONTROL Definition of a specific proof target]**&#x200B;并添加收件人：

   ![在特定验证目标模式的定义中发送验证对话框，添加了一个收件人并显示“分析”按钮](assets/proof_recipient.png){zoomable="yes"}

1. 单击 **[!UICONTROL Analyze]** 按钮。
Adobe Campaign将在验证验证发送之前执行所有控制。 在分析结束时，**[!UICONTROL Confirm delivery]**&#x200B;按钮将可点击。

   ![分析后发送验证对话框：准备完成，1条要发送的消息，分析日志，并确认投放按钮](assets/proof_analyze.png){zoomable="yes"}

1. 要发送短信投放的证明，请单击&#x200B;**[!UICONTROL Confirm delivery]**&#x200B;按钮。

如果在此阶段一切正常，则您可以继续并[将您的短信投放发送给受众](sms-audience.md)。
