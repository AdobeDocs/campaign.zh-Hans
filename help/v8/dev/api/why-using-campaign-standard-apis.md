---
title: 为何使用Campaign Standard API？
description: 详细了解Campaign Standard API以及为何使用它们。
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: ef045e5d-cd02-44a0-9a1e-d468483a38d9
TQID: 'https://experienceleague.adobe.com/LQcvDU0T852Mq-1DtFQSsQ-Wpg5eQfh5I7--MsfNBqU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 0%
---
# 为何使用Campaign Standard API {#why-using-campaign-standard-apis}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解Campaign Standard API如何让现有系统与Campaign平台集成，以便您可以实时解决实际问题，以及如何将预先设计的API请求导入Postman。

>[!ENDSHADEBOX]

Adobe Campaign Standard提供了API，允许现有系统与Campaign平台集成，实时解决现实世界中的问题。

注册或选择退出页面等公共网站需要连接到后端系统以存储配置文件信息。 像Adobe Campaign这样的后端系统灵活而强大，能够将配置文件数据摄取到其中并对其执行自定义操作。

以下是一些示例：

* 潜在客户在线注册。
* 现有的客户个人资料和营销通信偏好管理。
  <!--* Event based transactional communication triggering – order confirmation, booking Itinerary, password reset, etc.-->
* 甚至放弃电子邮件通信。

注册登陆页面为客户或潜在客户提供了一种注册其姓名和电子邮件地址的方法。 一旦Campaign Standard捕获了用户档案信息和偏好设置，它就可以根据用户的兴趣发送个性化消息。

构建这些规则时使用了以下元素：

1. 带有Campaign API侦听器的注册表单。

   ![替换文本](assets/apis_uc1.png)

1. 要根据复选框执行的自定义操作。 与普通注册流程相比，选择“电子邮件特别优惠”的客户将收到一封包含礼品券的自定义邮件。

   ![替换文本](assets/apis_uc2.png)

1. 用户档案在单击电子邮件中的“Update Details”链接后可能会更改其详细信息。 这将配置文件转到“更新您的配置文件和偏好设置详细信息”页面。 为了执行该操作，会将配置文件详细信息(Pkey)传递到Campaign服务器，并检索和表示配置文件。 用户档案单击“更新”按钮后，信息即更新到系统中（通过PATCH命令）。

   ![替换文本](assets/apis_uc3.png)

提供了一组请求，以帮助您熟悉Campaign Standard API请求。 此收藏集采用JSON格式，提供了代表常见用例的预设计API请求。

以下步骤描述了分步使用案例，介绍如何在Campaign Standard数据库中导入和使用收藏集创建用户档案。

>[!NOTE]
>
>我们的示例使用Postman。 但是，请随意使用您最喜爱的REST客户端。

1. 单击[此处](https://helpx.adobe.com/content/dam/help/en/campaign/kb/working-with-acs-api/_jcr_content/main-pars/download_section/download-1/KB_postman_collection.json.zip)下载JSON收藏集。

1. 打开Postman，然后选择&#x200B;**文件** / **导入**&#x200B;菜单。

1. 将下载的文件拖放到窗口中。 预先设计的API请求显示，可供使用。

   ![替换文本](assets/postman_collection.png)

1. 在Select中&#x200B;**创建配置文件**&#x200B;请求，然后使用您自己的信息(&lt;ORGANIZATION>、&lt;API_KEY>、&lt;ACCESS_TOKEN>)更新POST请求和&#x200B;**Headers**&#x200B;选项卡。 有关详细信息，请参阅[设置API访问](setting-up-api-access.md)。

   ![替换文本](assets/postman_uc1.png)

1. 在&#x200B;**正文**&#x200B;选项卡中填写要添加到新配置文件中的信息，然后单击&#x200B;**发送**&#x200B;按钮以执行请求。

   ![替换文本](assets/postman_uc2.png)

1. 创建对象后，会为其关联一个主键(PKey)。 它可以在请求响应中以及其他属性中可见。

   ![替换文本](assets/postman_uc3.png)

1. 打开您的Campaign Standard实例，然后检查是否创建了配置文件，其中包含有效负载中的所有信息。

   ![替换文本](assets/postman_uc4.png)
