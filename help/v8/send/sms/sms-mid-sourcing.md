---
title: 中间源基础设施中的SMS
description: 了解如何在中间源基础设施中配置短信投放
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: b5eb9eaa-0ca8-478c-9ed5-e5006e9b5609
TQID: 'https://experienceleague.adobe.com/JMj3tFG6i-bWXlEGyvFzlNpAj4fZoqZC4mdej5N3Qcw'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# 中间源基础设施中的SMS {#sms-mid}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建SMS运算符、SMS外部帐户和SMPP外部帐户，并配置引用外部帐户的投放模板以简化中间源基础架构中的发送过程。

>[!ENDSHADEBOX]

使用中间源基础设施发送SMS投放需要：

1. 中间服务器上的短信操作员。 [在此处了解如何创建它](#sms-operator-mid)
1. 营销服务器上的短信外部帐户，它将使用之前创建的运算符。 [在此处了解如何创建它](#sms-external-account)
1. 中间服务器上的SMPP外部帐户，指定渠道和中间源投放模式。 [在此处了解如何创建它](#smpp-external-account-mid)
1. 引用外部帐户以简化发送过程的投放模板。 [在此处了解如何创建它](#sms-delivery-template)

## 在中间服务器上创建短信运算符 {#sms-operator-mid}

首先，您需要在中间服务器上创建一个SMS运算符，该运算符将由Marketing服务器上的短信外部帐户使用。

要创建短信运算符，请执行以下步骤：

1. 在&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Access management]** > **[!UICONTROL Operators]**&#x200B;中，单击&#x200B;**[!UICONTROL New]**&#x200B;并在打开的新窗口中填写表单。

   * **[!UICONTROL Name (login)]**&#x200B;和&#x200B;**[!UICONTROL Label]**&#x200B;是必需的。
   * 密码不是强制性的，但出于安全考虑，强烈建议使用密码。

   请注意，名称（登录）稍后用于在中间服务器中命名您的SMPP外部帐户。

   ![中间服务器上新增短信操作员表单，其名称为（登录名）、密码和标签，权限为“添加”按钮](assets/smsoperator_mid.png){zoomable="yes"}

1. 在&#x200B;**[!UICONTROL Groups and named rights]**&#x200B;部分中，单击&#x200B;**[!UICONTROL Add]**&#x200B;按钮。
在打开的新窗口中，从&#x200B;**[!UICONTROL Folder]**&#x200B;列表中选择&#x200B;**[!UICONTROL Named rights]**，然后在右侧列表中选择&#x200B;**[!UICONTROL ADMINISTRATION]**。

1. 单击&#x200B;**[!UICONTROL Ok]**&#x200B;按钮。

   ![使用ADMINISTRATION named rights selected](assets/smsoperator_rights.png){zoomable="yes"}添加组或命名权限对话框

1. 单击&#x200B;**[!UICONTROL Save]**&#x200B;按钮以完成短信操作员的创建。

   添加了![SMS操作员表单，其中的“管理”权限已添加，“保存”按钮已突出显示](assets/smsoperator_save.png){zoomable="yes"}

您现在可以在运算符列表中看到它。

![操作员列表显示新的中间短信操作员(smsOperator)](assets/smsoperator_list.png){zoomable="yes"}

## 在营销服务器上创建短信外部帐户 {#sms-external-account}

在中间基础架构中，您需要在营销服务器上创建短信外部帐户，如下所示

>[!IMPORTANT]
>
>对多个外部SMS帐户使用相同的帐户和密码可能会导致帐户之间的冲突和重叠。 在[SMS疑难解答页面](smpp-connection.md#sms-troubleshooting)上了解详情。

1. 在&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**&#x200B;中，单击&#x200B;**[!UICONTROL New]**&#x200B;图标

   在“管理”>“平台”中列出了![外部帐户，并突出显示了新图标](assets/sms_extaccount.png){zoomable="yes"}

1. 设置外部帐户的&#x200B;**[!UICONTROL Label]**&#x200B;和&#x200B;**[!UICONTROL Internal name]**。 将帐户类型定义为&#x200B;**[!UICONTROL Routing]**，选中&#x200B;**[!UICONTROL Enabled]**&#x200B;框，为渠道选择&#x200B;**[!UICONTROL Mobile (SMS)]**，为投放模式选择&#x200B;**[!UICONTROL Mid-sourcing]**。

   ![外部帐户“常规”选项卡：路由类型、已启用、移动(SMS)渠道和中间源投放模式](assets/mid_smsextaccount.png){zoomable="yes"}

1. 在&#x200B;**[!UICONTROL Mid-sourcing]**&#x200B;选项卡中，使用中间源服务器URL和之前在中间服务器上创建的SMS运算符填写表单。

   单击&#x200B;**[!UICONTROL Test the connection]**&#x200B;按钮确认连接。

   ![包含服务器URL、SMS操作员帐户、密码和测试连接按钮的中间源选项卡](assets/midtab_smsextaccount.png){zoomable="yes"}

1. 单击 **[!UICONTROL Save]**。

## 在中间服务器上创建SMPP外部帐户 {#smpp-external-account-mid}

>[!IMPORTANT]
>
>对多个外部SMS帐户使用相同的帐户和密码可能会导致帐户之间的冲突和重叠。 请参阅[短信疑难解答页面](smpp-connection.md#sms-troubleshooting)。

目标现在是在中间服务器上建立SMPP外部帐户。

为此请执行以下操作步骤：

1. 在中间服务器的&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**&#x200B;中，单击&#x200B;**[!UICONTROL New]**&#x200B;图标

1. 设置外部帐户的&#x200B;**[!UICONTROL Label]**&#x200B;和&#x200B;**[!UICONTROL Internal name]**。

   >[!WARNING]
   >
   >分配内部名称时，请确保遵循指定的命名约定： `SMS Operator Name_Internal Name of the Marketing SMS external account`。
   >

   将帐户类型定义为&#x200B;**[!UICONTROL Routing]**，选中&#x200B;**[!UICONTROL Enabled]**&#x200B;框，为渠道选择&#x200B;**[!UICONTROL Mobile (SMS)]**，为投放模式选择&#x200B;**[!UICONTROL Bulk delivery]**。
   ![中间服务器外部帐户“常规”选项卡：路由类型、已启用、移动(SMS)渠道和批量投放模式](assets/mid_extaccount.png){zoomable="yes"}

1. 在&#x200B;**[!UICONTROL Mobile]**&#x200B;选项卡中，将&#x200B;**[!UICONTROL Extended generic SMPP]**&#x200B;保留在&#x200B;**[!UICONTROL Connector]**&#x200B;下拉列表中。

   默认情况下，**[!UICONTROL Send messages through a dedicated process]**&#x200B;框处于选中状态。

   ![带有扩展通用SMPP连接器的Mobile选项卡，并通过已检查的专用进程发送消息](assets/sms_extaccount_connector.png){zoomable="yes"}

   要设置连接，您需要填写此表单的选项卡。 有关详细信息，[了解有关SMPP外部帐户的更多信息](smpp-external-account.md#smpp-connection-settings)。

## 配置投放模板 {#sms-delivery-template}

为了便于创建短信投放，请创建引用了所有设置的短信投放模板。

在营销服务器上的&#x200B;**[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**&#x200B;中，右键单击现有的Mobile投放模板，然后选择&#x200B;**[!UICONTROL Duplicate]**。

![在移动（短信）模板的上下文菜单中选择重复项的“投放模板”列表](assets/sms_template_duplicate.png){zoomable="yes"}

更改模板的&#x200B;**[!UICONTROL Label]**&#x200B;和&#x200B;**[!UICONTROL Internal name]**&#x200B;以轻松识别它，然后单击&#x200B;**[!UICONTROL Properties]**&#x200B;按钮。

![具有“标签”和“内部名称”字段以及“属性”按钮突出显示的重复投放模板](assets/sms_template_name.png){zoomable="yes"}

在&#x200B;**[!UICONTROL General]**&#x200B;选项卡的&#x200B;**[!UICONTROL Routing]**&#x200B;中，选择您的SMPP外部帐户。

![路由字段设置为SMPP外部帐户的“传递属性”“常规”选项卡](assets/mid_template.png){zoomable="yes"}

在&#x200B;**[!UICONTROL SMS]**&#x200B;选项卡中，可以向模板添加可选参数。

![包含常规参数和可选SMPP参数(TLV)的投放属性SMS选项卡](assets/sms_template_properties.png){zoomable="yes"}

[了解有关此短信选项卡配置的更多信息](sms-delivery-settings.md)。
