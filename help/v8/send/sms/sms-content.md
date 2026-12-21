---
title: 定义短信内容并使其个性化
description: 了解如何定义和个性化短信投放内容
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 71d9376c-86e8-41ec-92dc-863455d40c7a
TQID: 'https://experienceleague.adobe.com/N4C8Rkg-Kl-82FCZAvJ12KofuRObW170ySJaCHgW5wM'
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '362'
ht-degree: 1%
---
# 定义短信的内容 {#sms-content}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何输入短信文本、插入个性化字段，以及通过选择收件人预览消息，以便您检查个性化设置。

>[!ENDSHADEBOX]

配置短信投放的内容：

1. 在&#x200B;**[!UICONTROL Text content]**&#x200B;选项卡中输入消息的内容。

   ![输入了消息文本的短信投放的文本内容选项卡](assets/sms_content.png){zoomable="yes"}

1. 您可以通过插入个性化字段（例如添加名字）或插入预定义的个性化块（例如添加问候语）来对消息进行个性化设置。 单击个性化按钮以添加以下内容：

   在短信文本内容中打开![Personalization菜单，收件人子菜单显示名字和其他字段](assets/sms_perso.png){zoomable="yes"}

   例如，在单击&#x200B;**[!UICONTROL Recipient]** > **[!UICONTROL First name]**&#x200B;后，短信内容将更新为个性化字段，如下所示：

   ![在消息中插入名字个性化字段的短信文本内容](assets/sms_perso_recipient.png){zoomable="yes"}

   在[开始使用个性化](../personalize.md)中了解有关Adobe Campaign中个性化的更多信息。

1. 您可以从&#x200B;**[!UICONTROL Preview]**&#x200B;选项卡预览投放内容。 要检查您的个性化设置，请单击&#x200B;**[!UICONTROL Test personalization]**&#x200B;下拉列表，然后选择收件人。

   ![SMS的“预览”选项卡，其中的“测试个性化”下拉菜单打开以选择收件人](assets/sms_preview.png){zoomable="yes"}

   您可以通过个性化检查短信预览：

   ![SMS预览，名字被收件人值替换，显示为文本并在电话模型上显示](assets/sms_preview_phone.png){zoomable="yes"}

>[!NOTE]
>
>* 如果使用Latin-1 (ISO-8859-1)代码页，SMS消息长度限制为160个字符。 如果消息使用Unicode编写，则不能超过70个字符。 某些特殊字符可能会影响消息长度。 有关消息长度的详细信息，请参阅[短信字符音译](smpp-external-account.md#smpp-channel-settings)部分。
>
>* 当存在个性化字段或条件内容字段时，消息的大小因收件人而异。 进行个性化时必须评估消息的长度。
>
>*启动分析时，将检查消息长度，并在发生溢出时显示警告。

创建投放内容后，您可以[选择受众](sms-audience.md)。
