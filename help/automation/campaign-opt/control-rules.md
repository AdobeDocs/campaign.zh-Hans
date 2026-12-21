---
product: campaign
title: 配置控制规则
description: 了解如何配置控制规则
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 79e442ea-f856-41bf-b065-25cb2ad2c65b
TQID: 'https://experienceleague.adobe.com/xluD-4nygREOMWZyFT6OrenJvfvFVWTVf7i6-ZoYfTI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 1%
---
# 控制规则{#control-rules}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用现成规则执行常规检查、创建控制规则并在SQL中输入控制公式，以便您能够保证消息在投放之前的有效性和质量。

>[!ENDSHADEBOX]

利用控制规则，您可以保证消息在投放前的有效性和质量：字符显示、短信大小、地址格式等。

通过一组现成的规则，可执行常规检查。 这些检查（在界面中以粗体显示）包括：

* **[!UICONTROL Object approval]** （电子邮件）：检查发件人对象和地址是否不包含可能导致某些邮件代理出现问题的特殊字符。
* **[!UICONTROL URL label approval]** （电子邮件）：检查每个跟踪URL是否都有标签。
* **[!UICONTROL URL approval]** （电子邮件）：检查跟踪URL（存在“&amp;”字符）。
* **[!UICONTROL Message size approval]** （移动设备）：检查SMS消息的大小。
* **[!UICONTROL Validity period check]** （电子邮件）：检查投放的有效期是否足以发送所有邮件。
* **[!UICONTROL Proof size check]** （所有渠道）：如果验证目标群体超过100个收件人，则生成错误消息。
* **[!UICONTROL Wave scheduling check]** （电子邮件）：如果投放被细分为多个阶段，则检查是否计划在有效期结束前开始最后一波投放。
* **[!UICONTROL Unsubscription link approval]** （电子邮件）：检查每个内容（HTML和文本）中是否存在至少一个退订（选择退出）URL。

## 创建控制规则 {#create-a-control-rule}

可以创建新的控制规则以满足您的需求。 为此，请创建一个&#x200B;**[!UICONTROL Control]**&#x200B;分类规则，并在&#x200B;**[!UICONTROL Code]**&#x200B;选项卡的SQL中输入控制公式。

**示例：**

在以下示例中，我们将创建一个规则，以防止将短信选件发送给100个以上的收件人。 此规则将链接到活动类型，然后链接到相关选件可用的短信投放。

应用以下步骤：

1. 创建&#x200B;**[!UICONTROL Control]**&#x200B;分类规则。 Select **[!UICONTROL Warning]**&#x200B;警报级别。

   ![类型规则创建对话框，“常规”选项卡：控制规则类型，短信渠道，突出显示警告的级别下拉列表。](assets/campaign_opt_create_control_01.png)

1. 在&#x200B;**[!UICONTROL Code]**&#x200B;选项卡中，输入脚本以应用所需的阈值，如下所示：

   ![类型规则“代码”选项卡，该选项卡带有在投放目标超过100个联系人时记录警告的脚本。](assets/campaign_opt_create_control_02.png)

   如果投放目标超过100个联系人，此脚本将触发警告：

   ```
   if( delivery.FCP == false && delivery.properties.toDeliver > 100 ) { logWarning("Significant number of SMS to deliver (" + delivery.properties.toDeliver + "). Please make sure the target is correct.") return false; } return true
   ```

1. 将此规则链接到活动分类，并在相关短信投放中引用该分类。

   ![投放属性，“类型”选项卡：“类型”下拉列表列出了可用类型中的移动设备（最多100个）。](assets/campaign_opt_create_control_03.png)

1. 在投放分析期间，会应用规则并创建警告（如果适用）。

   ![投放分析日志显示规则+100条消息检测到问题的警告；确认投放可用。](assets/campaign_opt_create_control_04.png)

   但是，投放仍然可以发送。

   如果提高警报级别，则会阻止开始投放。

   ![类型规则“常规”选项卡，“级别”下拉菜单处于打开状态，且选择了“错误”而不是“警告”。](assets/campaign_opt_create_control_05.png)

   分析结束时，**[!UICONTROL Confirm delivery]**&#x200B;按钮将不可用。

   ![投放分析日志因错误而结束，并且禁用了“确认投放”按钮。](assets/campaign_opt_create_control_06.png)
