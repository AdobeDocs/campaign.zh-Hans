---
product: campaign
title: 个性化产品建议券
description: 了解如何创建和插入个性化优惠券
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: d5af1f98-42e8-4909-b2e6-be65c50c9874
TQID: 'https://experienceleague.adobe.com/RTn-nTK3YjtekmBU9BcSIK05n0eJX2EImRsJlHAUG48'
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
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1194'
ht-degree: 1%
---
# 个性化产品建议券{#personalized-coupons}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建匿名优惠券和单个优惠券，在电子邮件投放中插入优惠券，以及管理不足的优惠券，以便您能够为收件人提供增强的产品和服务价值。

>[!ENDSHADEBOX]

向投放添加优惠券可增强收件人的产品和服务价值。 您可以使用Campaign优惠券模块创建一组优惠券，并预计将其添加到即将推出的营销优惠中。 当您准备好创建投放时，请分配适用的优惠券。 由于优惠券在特定时段内有效，因此分配的优惠券将唯一链接到其投放消息。 此外，Campaign会确认在发送投放之前有足够的邮件数优惠券。

>[!AVAILABILITY]
>
>优惠券管理在Campaign v8的企业(FFDA)部署上下文中不可用。 请参阅[Campaign v8文档](../architecture/enterprise-deployment.md)以了解详情。

优惠券管理依赖于必须安装的包。 要确认您拥有优惠券管理，请选中&#x200B;**[!UICONTROL Administration > Configuration > Package management > Installed packages.]**

优惠券数据可以使用CSV和XML格式导入和导出。 [了解详情](../start/import.md)。

## 创建优惠券 {#creating-a-coupon}

创建优惠券时，“优惠券管理”模块为您提供了两个选项：

* **匿名**：选定收件人或收件人列表的通用优惠券。
* **个人**：为选定收件人提供的个性化优惠券。

在执行以下步骤之前，请确保您知道要创建的优惠券类型。

1. 在营销活动树中，转到&#x200B;**[!UICONTROL Resources > Campaign management > Coupons]**。

   ![包含资源的营销活动树，已展开营销活动管理并选择了优惠券节点](assets/deliv_coup_01.png)

1. 单击 **[!UICONTROL New]** 按钮。
1. 在&#x200B;**[!UICONTROL Label]**&#x200B;字段中输入优惠券的名称。 已在&#x200B;**[!UICONTROL Coupon code]**&#x200B;中自动输入唯一代码。 您可以保留代码或输入新代码。

   ![优惠券列表和常规选项卡，包含标签、优惠券代码、优惠券类型、开始日期和结束日期字段](assets/deliv_coup_02.png)

1. 选择&#x200B;**[!UICONTROL Start date]**&#x200B;和&#x200B;**[!UICONTROL End date]**&#x200B;以设置优惠券的有效期限。
1. 在&#x200B;**[!UICONTROL Coupon type]**&#x200B;中，选择“匿名”或“个人”。

   **[!UICONTROL Anonymous coupons]** ：匿名优惠券对所有收件人都相同。 确认在&#x200B;**优惠券类型**&#x200B;菜单中选择匿名，然后单击&#x200B;**保存**&#x200B;以生成优惠券。

   **[!UICONTROL Individual coupons]** ：可使用附加优惠券代码进一步个性化单个优惠券。 例如，为体育器材商店的销售创建单个优惠券。 然而，获奖者名单很长，而且他们对一项体育运动没有同样的热情。 您可以根据运动（例如，足球、足球、棒球等）为各个优惠券添加代码名称 并将每个代码发送给适用的收件人。

   1. 选择“个人”时，左下方将显示一个新选项卡“优惠券”。 转到&#x200B;**[!UICONTROL Coupons]**&#x200B;选项卡并单击&#x200B;**[!UICONTROL Add]**。
   1. 在弹出窗口提示时，为各个优惠券输入唯一代码。
   1. 单击&#x200B;**[!UICONTROL Save]**&#x200B;以生成优惠券。

   有关“优惠券”选项卡的更多详细信息，请参阅[配置单个优惠券](#configuring-individual-coupons)。

   >[!NOTE]
   >
   >可以批量导入单个优惠券。 有关导入和导出的详细信息，请参阅[用户档案入门](../start/import.md)。

### 配置单个优惠券 {#configuring-individual-coupons}

优惠券的![优惠券选项卡，其中列出了各个优惠券代码，每个代码均具有“可用”状态](assets/deliv_coup_03.png)

“优惠券”选项卡仅适用于“个人优惠券”。 将优惠券与投放关联后，“优惠券”选项卡会提供以下详细信息：

* **[!UICONTROL Status]** ：优惠券可用性。
* **[!UICONTROL Redeemed on]** ：兑换优惠券的日期。
* **[!UICONTROL Channel]** ：用于发送优惠券的渠道。
* **[!UICONTROL Address]** ：收件人的电子邮件地址。

**[!UICONTROL status]**、**[!UICONTROL channel]**&#x200B;和&#x200B;**[!UICONTROL address]**&#x200B;的值已自动完成。 但是，Campaign不会恢复&#x200B;**[!UICONTROL redeemed on]**&#x200B;的值。 可以通过导入包含优惠券兑换详细信息的文件来完成这些操作。

## 在电子邮件投放中插入优惠券 {#inserting-a-coupon-into-an-email-delivery}

在下面的示例中，从主页创建投放。 有关如何创建投放的详细说明，请参阅[使用Adobe Campaign发送电子邮件](email.md)。
1. 转到&#x200B;**[!UICONTROL Campaigns]**&#x200B;并选择&#x200B;**[!UICONTROL Deliveries]**。
1. 单击 **[!UICONTROL Create]**。

   “营销活动”选项卡上的![投放列表，其中突出显示“创建”按钮](assets/deliv_coup_04.png)

1. 在&#x200B;**[!UICONTROL Label]**&#x200B;中输入名称并单击&#x200B;**[!UICONTROL Continue]**。
1. 单击&#x200B;**[!UICONTROL To]**&#x200B;添加收件人。
1. 单击&#x200B;**[!UICONTROL Add]**&#x200B;以选择投放的收件人。 选择收件人后，单击&#x200B;**[!UICONTROL Ok]**&#x200B;以返回投放。

   在“主目标”选项卡上突出显示“添加”按钮的![Select目标对话框](assets/deliv_coup_05.png)

1. 输入主题并向消息中添加内容。

   ![包含优惠券电子邮件主题和HTML内容的投放编辑器](assets/deliv_coup_06.png)

1. 在工具栏中，单击&#x200B;**[!UICONTROL Properties]**&#x200B;并选择&#x200B;**[!UICONTROL Advanced]**&#x200B;选项卡。
1. 单击&#x200B;**[!UICONTROL Coupon management]**&#x200B;的文件夹图标。

   ![已突出显示“优惠券管理”中“优惠券”字段旁边的文件夹图标的“传递属性”的“高级”选项卡](assets/deliv_coup_07.png)

1. 选择优惠券并单击&#x200B;**[!UICONTROL Ok]**。 再次单击&#x200B;**[!UICONTROL Ok]**。

   ![优惠券选择对话框列出已选择足球优惠券的优惠券文档](assets/deliv_coup_08.png)

1. 单击消息以选择要放置优惠券的位置。

   ![将光标放在将插入优惠券代码位置的HTML内容编辑器](assets/deliv_coup_09.png)

1. 单击个性化图标，根据优惠券类型选择以下选项之一：

   * 匿名优惠券： **[!UICONTROL Coupon > Coupon code]**

     ![Personalization菜单，已选择优惠券，然后选择优惠券代码，用于匿名优惠券](assets/deliv_coup_10.png)

   * 单个优惠券： **[!UICONTROL Coupon value > Coupon code]**

     ![Personalization菜单，为单个优惠券选择优惠券值，然后选择优惠券代码](assets/deliv_coup_11.png)

     优惠券将作为代码插入消息中，而不是插入您分配的名称中。 该代码在Campaign ootb数据模型中使用。

   ![包含插入的优惠券代码脚本couponValue.couponCode的电子邮件内容突出显示](assets/deliv_coup_12.png)

1. 运行测试以确认您分配给优惠券的名称。 转到&#x200B;**[!UICONTROL Preview]**&#x200B;选项卡并单击&#x200B;**[!UICONTROL Test personalization]**。 选择测试的收件人。

   ![打开“测试个性化”菜单并突出显示“收件人”选项的“预览”选项卡](assets/deliv_coup_13.png)

   测试后，优惠券应显示为分配的名称而不是代码。

   ![邮件正文中显示优惠券代码为Trynow的电子邮件预览](assets/deliv_coup_14.png)

1. 在工具栏中，单击&#x200B;**[!UICONTROL Send]** （左上方）并选择发送投放的方式。

   ![使用“尽快投放”选项和“分析”按钮，发送到主要投放目标对话框](assets/deliv_coup_15.png)

1. 单击 **[!UICONTROL Analyze]**。 如果分析日志确认所有收件人有足够的赠券，请单击&#x200B;**[!UICONTROL Confirm delivery]**&#x200B;发送该赠券。

   ![投放分析日志显示2张已回收的优惠券，且“确认投放”按钮可用](assets/deliv_coup_16.png)

>[!NOTE]
>
>有关如何管理投放不足的优惠券的说明，请参阅[管理不足的优惠券](#managing-insufficient-coupons)。

要确认投放是否成功，请执行以下操作：

1. 转到&#x200B;**[!UICONTROL Explorer > Resources > Campaign management > Coupons]**。
1. 单击&#x200B;**[!UICONTROL Deliveries]**&#x200B;选项卡。

   优惠券的![投放选项卡，其中列出了使用它的投放及其状态和消息计数](assets/deliv_coup_17.png)

   成功投放的状态显示为&#x200B;**[!UICONTROL Finished]**。

>[!NOTE]
>
>默认情况下，优惠券管理模块使用&#x200B;**nms:recipient**&#x200B;表。 [了解详情](../dev/datamodel.md#ootb-profiles)。
>
>在此页面[&#128279;](../dev/custom-recipient.md)中了解如何使用自定义收件人表。

## 管理优惠券不足 {#managing-insufficient-coupons}

如果优惠券少于消息，则投放分析停止。 在这种情况下，您可以导入更多优惠券或限制消息数量。 如果要限制消息数量，请按照下面的说明操作。

1. 转到电子邮件投放窗口。
1. 单击 **[!UICONTROL To]**。
1. 在&#x200B;**[!UICONTROL Select target]**&#x200B;中，转到&#x200B;**[!UICONTROL Exclusions]**&#x200B;选项卡。

   ![突出显示了“排除项”选项卡的Select target对话框，以及排除项设置的“编辑”链接](assets/deliv_coup_18.png)

1. 在排除设置部分，单击&#x200B;**[!UICONTROL Edit]**。
1. 输入要在&#x200B;**[!UICONTROL Limit delivery to...messages]**&#x200B;中发送的邮件数，然后单击&#x200B;**[!UICONTROL Ok]**。 您可以发送投放。

   ![排除设置对话框，将“限制投放到”字段设置为20条突出显示的消息](assets/deliv_coup_19.png)

>[!NOTE]
>
>在管理有限数量的优惠券时，可通过投放工作流根据您的条件拆分投放。 如果要向选定的群体发送优惠券而不限制目标，则这是一个很好的选项。
