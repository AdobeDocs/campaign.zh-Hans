---
title: 将邮件副本发送到密件抄送地址
description: 了解如何在Adobe Campaign中激活电子邮件密送
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 35702b81-1984-4a62-8f00-c2bc32ab2b42
TQID: 'https://experienceleague.adobe.com/gBiPYIxSPqG0ks8b680AjfJK4eY1uCovk61e3ORbKug'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 1%
---
# 将邮件副本发送到密件抄送地址 {#bcc}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在投放模板上启用电子邮件密件抄送并遵循护栏，以便您可以在密件抄送地址中保留已发送电子邮件的副本，外部系统可以在该地址处理并存档这些电子邮件。

>[!ENDSHADEBOX]

<!--
>[!NOTE]
>
>This capability is available starting Campaign v8.3. To check your version, refer to [this section](../start/compatibility-matrix.md#how-to-check-your-campaign-version-and-buildversion)
-->

## 关于电子邮件密送 {#gs-bcc}

您可以配置Adobe Campaign以保留从您的平台发送的电子邮件副本。 此选项允许您将邮件发送到专用的密件抄送（密件抄送）电子邮件地址，可从此处使用外部系统处理和存档邮件。

>[!CAUTION]
>
>出于隐私原因，密件抄送电子邮件必须由能够安全存储个人身份信息(PII)的归档系统处理。

Adobe Campaign本身不会管理存档文件。 然后，对应于所发送电子邮件的.eml文件可以传送到远程服务器，如SMTP电子邮件服务器。

存档目标是您选择的密件抄送电子邮件地址，该地址对投放收件人保持不可见。 定义密件抄送电子邮件地址后，必须在[投放模板](create-templates.md)级别启用专用选项。

>[!NOTE]
>
>作为Managed Cloud Services用户，[联系Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"}以传达要用于归档的密件抄送电子邮件地址。

## 启用电子邮件密送 {#enable-bcc}

要为特定[投放模板](create-templates.md)启用密件抄送，请执行以下步骤：

1. 在Campaign资源管理器中，浏览到投放模板文件夹。 默认情况下，投放模板存储在&#x200B;**[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**&#x200B;文件夹中。
1. 编辑要通过密送更新的投放模板。
1. 单击 **[!UICONTROL Properties]** 按钮。
1. 在&#x200B;**[!UICONTROL Delivery]**&#x200B;选项卡中，选中&#x200B;**[!UICONTROL Email BCC with Enhanced MTA]**&#x200B;选项。

   ![电子邮件密件抄送功能增强Momentum选项突出显示的投放属性“投放”选项卡](assets/email-bcc.png)

1. 单击 **[!UICONTROL Ok]** 确认。

基于此模板的每个投放的所有已发送消息的副本将发送到为您的平台配置的电子邮件密件抄送地址。

## 护栏和建议 {#recommendations-bcc}

将电子邮件密送与Adobe Campaign结合使用时，以下护栏和推荐适用：

* 您只能使用一个密件抄送电子邮件地址。

* 确保密件抄送地址有足够的接收容量来存档发送的所有电子邮件。

* 电子邮件密件抄送<!--with Enhanced MTA-->在发送给收件人之前会发送给密件抄送电子邮件地址，这可能导致密件抄送邮件被发送，即使原始投放可能已退回。 有关退回的详细信息，请参阅[了解投放失败](delivery-failures.md)。

* 发送到密件抄送地址的电子邮件不应被打开和点进，因为发送分析的&#x200B;**[!UICONTROL Total opens]**&#x200B;和&#x200B;**[!UICONTROL Clicks]**&#x200B;中考虑了这些活动，可能会导致计算错误。

<!--Only successfully sent emails are taken in account, bounces are not.-->
