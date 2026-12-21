---
product: campaign
title: 创建“推荐朋友”调查
description: 了解创建“推荐朋友”表单的步骤
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: bd94c41a-813a-4ddb-a2bd-c3deab022482
TQID: 'https://experienceleague.adobe.com/n0qp8Q0p18fMbRYxAOu5Qj-0TCf8YgL5vF71F-ZGjbM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '862'
ht-degree: 0%
---
# 用例：创建引用窗体{#use-case-creating-a-refer-a-friend-form}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建包含反向链接块的Web窗体，在脚本中将反向链接链接到被推荐人，并向被推荐人发送消息，以便收件人可以通过电子邮件地址引用朋友。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>调查不适用于[Campaign FFDA部署](../../architecture/enterprise-deployment.md)。



在本例中，我们希望向数据库中的收件人提供一个竞争对手。 在Web窗体中，有一个部分用于输入答案，另一个部分用于通过输入朋友的电子邮件地址来介绍朋友。

![包含识别区域、包含随机问题的测验区域以及邀请朋友的邀请区域的竞赛表](assets/s_ncs_admin_survey_viral_sample_0.png)

使用前面描述的过程创建识别块和竞争块。

要配置和创建反向链接块，请应用以下步骤：

1. 创建竞争Web表单，其中包含各种问题和用于输入朋友联系信息的字段，如下所示：

   ![包含识别、游戏和推荐部分的竞争表单结构（包含好友联系字段）](assets/s_ncs_admin_survey_viral_sample_2.png)

   **您的消息**&#x200B;字段允许您为被推荐人输入消息。 反向链接还必须输入其&#x200B;**姓氏**、**名字**&#x200B;和&#x200B;**电子邮件**。

   在字段中输入的信息存储在称为访客表的特定表中。

   >[!NOTE]
   >
   >只要收件人未表示同意，您就不能将它们与收件人一起存储在数据库中。 它们将临时存储在为病毒式营销活动设计的&#x200B;**访客**&#x200B;表(**nms:visitor**)中。 由于&#x200B;**清理**&#x200B;操作，将定期清除此表。
   >
   >在本例中，我们要定位收件人，以建议他们参加其反向链接所推荐的竞争。 但是，在本邮件中，我们还希望向他们提供我们的一个信息服务的订购。 如果它们订阅，则它们可以存储在数据库中。

   ![表单结构在“推荐朋友”部分具有姓氏字段](assets/s_ncs_admin_survey_viral_sample_5.png)

   与被推荐人相关的字段内容将在用户档案创建脚本和发送给他们的消息中使用。

1. 首先，创建脚本以将反向链接链接到被推荐人。

   它包含以下说明：

   ![已打开被引用者信息脚本框的表单图表，正在设置访客ID、转发URL和反向链接字段](assets/s_ncs_admin_survey_viral_sample_4.png)

   ```javascript
   ctx.recipient.visitor.@id = xtk.session.GetNewIds(1)
   ctx.recipient.visitor.@forwardUrl = "APP5"
   ctx.recipient.visitor.@referrerEmail = ctx.recipient.@email
   ctx.recipient.visitor.@referrerFirstName = ctx.recipient.@firstName
   ctx.recipient.visitor.@referrerLastName = ctx.recipient.@lastName
   ```

   在页面标识块中输入的姓氏、名字和电子邮件地址被标识为反向链接姓氏、名字和电子邮件地址。 这些字段将重新插入到发送给裁判的消息正文中。

   APP5值与Web窗体的内部名称匹配：利用此信息，可了解被推荐人的来源，即将访客链接到基于其创建的Web窗体。

1. 利用存储框，您可以收集信息并将其存储在数据库中。

   带有在协调选项中选择的访客元素的![存储框对话框用于存储被推荐人](assets/s_ncs_admin_survey_viral_sample_4b.png)

1. 然后，创建链接到在步骤1中创建的信息服务的投放模板。 它将在信息服务的&#x200B;**[!UICONTROL Choose scenario]**&#x200B;字段中选择。

   用于创建反向链接选件消息的投放模板包含以下信息：

   ![邀请朋友传递模板，该模板包含使用个性化字段的主题和HTML内容](assets/s_ncs_admin_survey_viral_sample_7.png)

   此模板具有以下特性：

   * 将访客表Select为目标映射。

     ![Select目标对话框，其中包含已选为投放目标映射的访客(nms:visitor)](assets/s_ncs_admin_survey_viral_sample_7b.png)

   * 被推荐人的联系信息以及有关反向链接的信息均取自访客表。 可使用个性化按钮插入内容。

     投放内容中的![Personalization菜单，访客子菜单列出姓氏、名字、电子邮件和反向链接字段](assets/s_ncs_admin_survey_viral_sample_7a.png)

   * 此模板包含竞争表格和订阅链接的链接，供被推荐人订阅新闻稿。

     通过个性化块插入订阅链接。 默认情况下，它允许您订阅用户档案到&#x200B;**新闻稿**&#x200B;服务。 可以根据您的需求更改此个性化块，例如，为收件人订阅其他服务。

   * 内部名称（此处为“referrer”）将在消息投放脚本中使用，如下所示。

   >[!NOTE]
   >
   >有关投放模板的详细信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=zh-Hans){target="_blank"}。

1. 创建用于投放订阅消息的第二个脚本。

   ![脚本框被推荐人存储和消息发送，其代码将推荐电子邮件通知排入被推荐人队列](assets/s_ncs_admin_survey_viral_sample_7c.png)

   ```javascript
   // Updtate visitor to have a link to the referrer recipient
   ctx.recipient.visitor.@referrerId = ctx.recipient.@id
   ctx.recipient.visitor.@xtkschema = "nms:visitor"
   ctx.recipient.visitor.@_operation = "update" 
   ctx.recipient.visitor.@_key = "@id" 
   xtk.session.Write(ctx.recipient.visitor)
   
   // Send email to friend
   nms.delivery.QueueNotification("referrer",
   <delivery>
   <targets>
     <deliveryTarget>
       <targetPart type='query' exclusion='false' ignoreDeleteStatus='false'>
         <where>
           <condition expr={'@id IN ('+ ctx.recipient.visitor.@id +')' }/>
         </where>
       </targetPart>
      </deliveryTarget>
     </targets>
    </delivery>)
   ```

1. 发布竞争表单并向初始目标的收件人发送邀请。 当其中一个邀请朋友时，将创建基于&#x200B;**反向链接选件**&#x200B;模板的投放。

   ![已完成的测验页面，其中包含“邀请朋友”部分，且“投放”列表显示该投放正在进行中](assets/s_ncs_admin_survey_viral_sample_8.png)

   被推荐人已添加到&#x200B;**[!UICONTROL Administration > Visitors node]**&#x200B;中的访客文件夹：

   ![访客文件夹列出了被推荐人，访客的“常规”选项卡显示姓名、电子邮件和反向链接](assets/s_ncs_admin_survey_viral_sample_9.png)

   其个人资料包含其反向链接输入的信息。 它基于在表单脚本中输入的配置进行存储。 如果他们决定订阅新闻稿，将保存在收件人表中。
