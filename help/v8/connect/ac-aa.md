---
title: 使用Campaign和Adobe Analytics
description: 了解如何集成Campaign和Analytics
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1873'
ht-degree: 43%
---
# 使用Campaign和Adobe Analytics {#ac-aa}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在Adobe Analytics中创建报表包、转化变量、成功事件和分类集，然后配置您的Campaign外部帐户，以便向Adobe Analytics发送电子邮件促销活动指标和属性。

>[!ENDSHADEBOX]

您可以配置Adobe Analytics以集成Campaign和Analytics。

此集成允许Adobe Campaign和Adobe Analytics通过&#x200B;**Web Analytics连接器**&#x200B;加载项进行交互。 此集成将Adobe Campaign投放的电子邮件营销活动的指标和属性发送到Adobe Analytics。

>[!NOTE]
>
>作为托管云服务用户，[联系Adobe](../start/campaign-faq-comprehensive.md#support)以将Campaign与[!DNL Adobe CX Enterprise]服务和解决方案连接。 必须通过专用软件包在您的环境中安装Web Analytics连接器加载项。

使用 Adobe Analytics Connector，Adobe Campaign 可以对互联网受众进行评测（网站分析）。 利用Web分析工具，Adobe Campaign可将指标和营销活动属性转发到Analytics。

每个工具的操作周边如下所示：

* **Adobe Analytics**&#x200B;标记通过Adobe Campaign启动的电子邮件营销活动

* **Adobe Campaign**&#x200B;将指标和营销活动属性发送到连接器，连接器再将它们转发到网站分析工具


>[!CAUTION]
>
>Adobe Analytics Connector 与事务性消息传递（消息中心）不兼容。

要设置Campaign-Analytics连接，必须执行以下操作：

1. [在 Adobe Analytics 中创建报表包](#report-suite-analytics)
1. [配置转化变量和成功事件](#configure-conversion-success)
1. [创建分类集](#create-classification-set)
1. [在Adobe Campaign中配置外部帐户](#external-account-ac)

## 创建Analytics报表包 {#report-suite-analytics}

要在[!DNL Adobe Analytics]中创建您的&#x200B;**[!UICONTROL Report suite]**，请执行以下步骤：

1. 在 [!DNL Adobe Analytics] 中，选择 **[!UICONTROL Admin tab]**，然后单击 **[!UICONTROL All admin]**。

   ![Adobe Analytics管理员菜单，所有管理员均突出显示](assets/analytics_connnector_1.png)

1. 单击 **[!UICONTROL Report suites]**。

   在Adobe Analytics中使用![突出显示报表包链接的“管理员”页面](assets/analytics_connnector_2.png)

1. 在 **[!UICONTROL Report suite manager]** 页面中，依次单击 **[!UICONTROL Create new]** 和 **[!UICONTROL Report suite]**。

   有关创建&#x200B;**[!UICONTROL Report suite]**&#x200B;的详细过程，请参阅[Adobe Analytics文档](https://experienceleague.adobe.com/zh-hans/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}。

   ![打开了“创建新菜单”并显示“报表包”选项的“报表包管理器”](assets/analytics_connnector_3.png)

1. 选择模板。

1. 使用以下信息配置新报表包：

   * **[!UICONTROL Report Suite ID]**
   * **[!UICONTROL Site Title]**
   * **[!UICONTROL Time Zone]**
   * **[!UICONTROL Go Live Date]**
   * **[!UICONTROL Estimated Page Views Per Day]**

   ![使用ID、网站标题、时区、上线日期和页面查看次数配置您的新报表包表单](assets/analytics_connnector_4.png)

1. 配置后，单击 **[!UICONTROL Create report suite]**。

## 配置转化变量和成功事件 {#configure-conversion-success}

创建 **[!UICONTROL Report suite]** 后，您需要按如下方式配置 **[!UICONTROL Conversion variables]** 和 **[!UICONTROL Success events]**：

1. 选择您之前配置的 **[!UICONTROL Report suite]**。

1. 在 **[!UICONTROL Edit settings]** 按钮中，选择 **[!UICONTROL Conversion]** > **[!UICONTROL Conversion variables]**。

   ![突出显示了“转化”>“转化变量”的“编辑设置”菜单](assets/analytics_connnector_5.png)

1. 单击 **[!UICONTROL Add new]** 以创建评测电子邮件营销活动影响所需的标识符，即内部营销活动名称 (cid) 和 iNmsBroadlog (bid) 表 ID。

   要了解如何编辑&#x200B;**[!UICONTROL Conversion variables]**，请参阅此[Adobe Analytics文档](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=zh-Hans#admin-tools){target="_blank"}。

   ![具有名为Campaign ID的eVar 5和名为Broadlog ID的eVar 6的转化变量列表](assets/analytics_connnector_6.png)

1. 完成后单击 **[!UICONTROL Save]**。

1. 然后，要创建 **[!UICONTROL Success events]**，请在 **[!UICONTROL Edit settings]** 按钮中选择 **[!UICONTROL Conversion]** > **[!UICONTROL Success events]**。

   ![突出显示了“转化”>“成功事件”的“编辑设置”菜单](assets/analytics_connnector_7.png)

1. 单击 **[!UICONTROL Add new]** 以配置以下 **[!UICONTROL Success events]**：

   * **[!UICONTROL Clicked]**
   * **[!UICONTROL Opened]**
   * **[!UICONTROL Person clicks]**
   * **[!UICONTROL Processed]**
   * **[!UICONTROL Scheduled]**
   * **[!UICONTROL Sent]**
   * **[!UICONTROL Total bounces]**
   * **[!UICONTROL Unique Clicks]**
   * **[!UICONTROL Unique Opens]**
   * **[!UICONTROL Unsubscribed]**

   要了解如何配置&#x200B;**[!UICONTROL Success events]**，请参阅此[Adobe Analytics文档](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=zh-Hans)

   ![启用了事件7至16的自定义成功事件列表：“已单击”、“已打开”、“已发送”、“已取消订阅”](assets/analytics_connnector_8.png)

1. 完成后单击 **[!UICONTROL Save]**。

## 创建分类集 {#create-classification-set}

迁移到Adobe Analytics 2.0 API后，在Campaign中配置外部帐户之前，您还需要在Adobe Analytics中创建&#x200B;**[!UICONTROL Classification set]**。 此分类集将您刚刚创建的转化变量（内部营销活动名称）链接到报表包，以便当您在下一步中配置外部帐户时，Campaign可以自动发现并使用它。

要创建分类集，请执行以下操作：

1. 从[!DNL Adobe Analytics]顶部菜单栏中选择&#x200B;**[!UICONTROL Components]** > **[!UICONTROL Classification sets]**，然后单击&#x200B;**[!UICONTROL New]**。

   突出显示分类集的![Adobe Analytics组件菜单](assets/analytics_connnector_16.png)

1. 在&#x200B;**[!UICONTROL Add New Classification Set]**&#x200B;对话框中：

   ![添加新的分类集对话框，其中包含名称、主要类型、通知和报告包订阅](assets/analytics_connnector_17.png)

   * 输入分类集的&#x200B;**[!UICONTROL Name]**。
   * 将&#x200B;**[!UICONTROL Type]**&#x200B;设置为&#x200B;**[!UICONTROL Primary]**。
   * 在&#x200B;**[!UICONTROL Job notifications]**&#x200B;中，选择分类集作业成功或失败时应通知的人员，并提供相应的电子邮件地址。
   * 在&#x200B;**[!UICONTROL Subscriptions]**&#x200B;中，选择您的报表包以及您在上一步中为内部营销活动名称创建的转化变量。

1. 单击 **[!UICONTROL Save]**。

有关分类集的详细信息，请参阅[Adobe Analytics文档](https://experienceleague.adobe.com/zh-hans/docs/analytics/components/classifications/sets/create-set){target="_blank"}。

配置报表包、转化变量、成功事件和分类集后，您需要在Adobe Campaign中配置&#x200B;**[!UICONTROL External accounts]**。

## 配置Campaign外部帐户 {#external-account-ac}

现在，您需要在 Adobe Campaign 中配置 **[!UICONTROL Web Analytics]** 外部帐户，以启用两种解决方案之间的同步。

请注意，如果在配置外部帐户时，您的 **[!UICONTROL Report suite]**、**[!UICONTROL Conversion variables]** 或 **[!UICONTROL Success events]** 不可见，这意味着您在与用户关联的 **[!UICONTROL Product profile]** 中缺少对此新创建组件的权限。

有关此内容的更多信息，请参阅 [Adobe Analytics 的产品配置文件](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=zh-Hans#product-profile-admins){target="_blank"}页面。

1. 浏览到Adobe Campaign资源管理器树的&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External accounts]**&#x200B;文件夹，然后单击&#x200B;**[!UICONTROL New]**。

   在Campaign Explorer中显示![外部帐户列表，并显示“新建”按钮](assets/analytics_connnector_9.png)

1. 使用下拉列表从 **[!UICONTROL Integration]** 下拉列表中选择 **[!UICONTROL Web Analytics]** 类型和 **[!UICONTROL Adobe Analytics]**。

   ![具有Web Analytics类型和Adobe Analytics集成的新外部帐户，配置链接](assets/analytics_connnector_10.png)

1. 单击 **[!UICONTROL Integration]** 下拉列表旁边的 **[!UICONTROL Configure]**。

1. 从 **[!UICONTROL Configure Analytics integration]** 窗口中，将外部帐户映射到之前创建的报表包，并提供以下信息：

   * **[!UICONTROL E-Mail]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics Company]**
   * **[!UICONTROL Report Suite]**


1. 在 **[!UICONTROL eVars]** 类别中，映射在 [!DNL Adobe Analytics] 中配置的两个 **[!UICONTROL Conversion variables]**。

   >[!NOTE]
   >
   >营销活动ID和Broadlog ID字段是通过JavaScript在登陆页面上或通过处理规则收集的。 [了解有关处理规则的更多信息](https://experienceleague.adobe.com/zh-hans/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![配置与Adobe Analytics选项卡映射报表包、eVar和成功事件的集成](assets/analytics_connnector_11.png)

1. 在 **[!UICONTROL Events]** 类别中，映射在 [!DNL Adobe Analytics] 中配置的十个 **[!UICONTROL Success events]**。

1. 完成后单击 **[!UICONTROL Submit]**。 Adobe Campaign 将在映射的 Analytics **[!UICONTROL Report Suite]** 中创建 **[!UICONTROL Data source]**、**[!UICONTROL Calculated metrics]**、**[!UICONTROL Remarketing segments]** 和 **[!UICONTROL Classifications]**。

   在 [!DNL Adobe Analytics] 和 Adobe Campaign 之间完成同步后，您可以关闭此窗口。

1. 可以从 **[!UICONTROL Configure Analytics integration]** 窗口的 **[!UICONTROL Data Settings]** 选项卡中查看设置。

   使用 **[!UICONTROL Sync]** 按钮，[!DNL Adobe Campaign] 将会同步在 [!DNL Adobe Analytics] 中完成的名称变更。 如果组件在 [!DNL Adobe Analytics] 中被删除，则将在 [!DNL Adobe Campaign] 中删除该组件，或显示&#x200B;**未找到**&#x200B;消息。

   ![“数据设置”选项卡列出了集成eVar、事件和分类，带有“同步”按钮](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > 您无法在此版本的Campaign v8中添加或删除区段。

1. 在 **[!UICONTROL External account]** 中，单击 **[!UICONTROL Enrich the formula...]** 链接以更改 URL 计算公式，以指定网站分析工具集成信息（活动 ID）以及必须跟踪其活动的网站域名。

   ![外部帐户，突出显示了“扩充公式”链接](assets/analytics_connnector_13.png)

1. 指明网站的域名。

   ![使用域字段](assets/analytics_connnector_14.png)扩充跟踪URL对话框的计算公式

1. 单击 **[!UICONTROL Next]** 并确保域名已保存。

   ![包含Overload the formula选项和跟踪脚本的计算公式编辑器](assets/analytics_connnector_15.png)

1. 如有必要，您可以让计算公式过载运行。 要实现此目的，请勾选方框并直接在窗口中编辑公式。

   >[!IMPORTANT]
   >
   >此配置模式为专家用户而设：公式中的任何错误都可能导致电子邮件投放停止。

1. **[!UICONTROL Advanced]** 选项卡可让您配置或修改更多技术设置。

   * **[!UICONTROL Lifespan]**：允许您指定延迟（以天为单位），在此之后，技术工作流会在Adobe Campaign中恢复Web事件。 默认值：180 天。
   * **[!UICONTROL Persistence]**：可让您指定将所有网站事件（例如购买）归因到再营销活动的时段。 默认值：7天。

>[!NOTE]
>
>如果您使用多个受众衡量工具，则在创建外部帐户时，可以在 **[!UICONTROL Partners]** 下拉列表中选择 **[!UICONTROL Other]**。 您只能在投放属性中引用一个外部帐户：因此，您需要通过添加 Adobe 以及使用的所有其他衡量工具预期的参数来调整跟踪 URL 的公式。

## 网站分析流程的技术工作流 {#technical-workflows-of-web-analytics-processes}

Adobe Campaign和Adobe Analytics之间的数据交换由作为后台任务运行的技术工作流处理。

此工作流可在Campaign Explorer树的&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL Web analytics process]**&#x200B;文件夹下使用。

![Web Analytics处理技术工作流，包括信号、增量计算和指示器发送步骤](assets/webanalytics_workflows.png)

**[!UICONTROL Sending of indicators and campaign attributes]**&#x200B;工作流允许您使用Adobe Analytics Connector通过Adobe Campaign将电子邮件营销活动指标发送到[!DNL CX Enterprise]。 此工作流在每天凌晨 4 点触发，可能需要 24 小时才能将数据发送到 Analytics。

请注意，切勿重新启动此工作流，否则它将重新发送所有先前数据，可能会影响 Analytics 结果的准确性。

所涉指标包括：

* **[!UICONTROL Messages to deliver]** (@toDeliver)
* **[!UICONTROL Processed]** (@processed)
* **[!UICONTROL Success]** (@success)
* **[!UICONTROL Total count of opens]** (@totalRecipientOpen)
* **[!UICONTROL Recipients who have opened]** (@recipientOpen)
* **[!UICONTROL Total number of recipients who clicked]** (@totalRecipientClick)
* **[!UICONTROL People who clicked]** (@personClick)
* **[!UICONTROL Number of distinct clicks]** (@recipientClick)
* **[!UICONTROL Opt-Out]** (@optOut)
* **[!UICONTROL Errors]** (@error)

>[!NOTE]
>
>发送的数据是基于上次快照的delta，可能会导致量度数据中出现负值。

发送的属性如下所示：

* **[!UICONTROL Internal name]** (@internalName)
* **[!UICONTROL Label]** (@label)
* **[!UICONTROL Label]** (operation/@label)：仅当安装了 **Campaign** 软件包时
* **[!UICONTROL Nature]** (operation/@nature)：仅当安装了 **Campaign** 软件包时
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Contact date]** (scheduling/@contactDate)

## 跟踪投放 {#tracking-deliveries-in-adobe-campaign}

为了让[!DNL CX Enterprise]能够在Adobe Campaign发送投放后跟踪网站上的活动，您需要在投放属性中引用匹配的连接器。 要执行此操作，请应用以下步骤：

1. 打开要跟踪的营销活动的投放。

   ![活动工作流中的电子邮件投放，带有指向投放属性按钮的箭头](assets/webanalytics_delivery_properties_003.png)

1. 打开投放属性。
1. 转到 **[!UICONTROL Web Analytics]** 选项卡，然后选择之前创建的外部帐户。 请参阅[在Adobe Campaign中配置外部帐户](#external-account-ac)。

   ![传递属性Web Analytics选项卡，其中Web Analytics帐户列表显示Adobe Analytics集成](assets/webanalytics_delivery_properties_002.png)

1. 您现在可以发送投放，并在 Adobe Analytics 中访问其报表。


## 创建再营销活动 {#create-a-re-marketing-campaign}

要准备再营销活动，只需创建用于再营销类型的营销活动的投放模板即可。 然后，配置再营销活动并将其链接到区段。 每个区段必须具有不同的再营销活动。

在 Adobe Campaign 恢复区段，完成对初始营销活动目标人群的行为分析后，将自动启动再营销活动。 对于购物车放弃或查看产品但未购买的情况，会向相关收件人发送投放内容，以便他们的网站浏览完成购买。

Adobe Campaign提供了个性化的投放模板，您可以使用这些模板或基于这些模板来准备营销活动。

1. 在 **[!UICONTROL Explorer]** 中，转到 Adobe Campaign 树的 **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]** 文件夹。
1. 复制 **[!UICONTROL Email delivery (re-marketing)]** 模板或 Adobe Campaign 提供的再营销模板示例。
1. 根据您的需求对模板进行个性化并保存。
1. 创建新营销活动，并从下拉列表中选择 **[!UICONTROL Re-marketing campaign]** 模板。
1. 单击 **[!UICONTROL Configure...]** 链接以指定链接到该营销活动的区段和投放模板。
1. Select Analytics外部帐户[&#128279;](#external-account-ac)和相关区段。
1. 选择要用于此再营销活动的投放模板，然后单击 **[!UICONTROL Finish]** 以关闭窗口。
1. 单击 **[!UICONTROL OK]** 以关闭营销活动窗口。

可通过全局报告页面访问 **[!UICONTROL Re-marketing efficiency]** 报告。 它可以让您查看在 Adobe Campaign 再营销活动后，已转化联系人数（即已购买商品）与购物车放弃数的关系。 转化率在每周、每月或自Adobe Campaign与Adobe Analytics之间开始同步后进行计算。

**相关主题**

* [Campaign - Experience Cloud Triggers集成](ac-triggers.md)
