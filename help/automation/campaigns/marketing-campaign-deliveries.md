---
product: campaign
title: 营销活动投放
description: 了解有关营销活动投放的更多信息
feature: Campaigns, Resource Management, Cross Channel Orchestration
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 1d9638cb-0fc9-4d04-a9c5-bcab8f4ebe95
TQID: 'https://experienceleague.adobe.com/2qo8UUeTbMxMJse13-8HOB0dJXoSk0AKpNJamGTaqxs'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '894'
ht-degree: 0%
---
# 营销活动投放 {#marketing-campaign-deliveries}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何向营销活动添加投放、启动电子邮件或移动投放，以及启动直邮投放，以便在获得批准后发送它们。

>[!ENDSHADEBOX]

在营销策划中编排跨渠道投放：通过个性化的电子邮件、短信、推送通知和应用程序内消息，简化与Adobe Campaign的通信。 您可以使用视频、表情符号或GIF等富媒体，并直接集成它们。

可通过活动功能板、活动工作流或直接通过投放概述创建投放。 从营销活动创建投放后，这些投放将链接到此营销活动，并在营销活动级别合并。

## 创建投放 {#create-deliveries}

您可以通过两种方式将投放添加到营销活动：

* 通过营销活动仪表板中的&#x200B;**[!UICONTROL Add a delivery]**&#x200B;链接。

  ![包含“添加投放”链接和用于选择模板和标签的新投放窗口的Campaign仪表板。](assets/campaign_op_add_delivery.png)

  保存后，投放即会添加到活动仪表板。

* 通过添加投放，在营销活动工作流的&#x200B;**[!UICONTROL Targeting and workflows]**&#x200B;选项卡中。

  ![使用“投放”面板和以投放活动结尾的工作流的“定位和工作流”选项卡。](assets/campaign-wf-delivery.png)

  启动工作流后，投放即会添加到活动仪表板。

在此页面[&#128279;](marketing-campaign-approval.md)中了解如何设置和执行投放审批流程。

## 开始投放 {#start-a-delivery}

获得所有批准后，可以发送投放。 投放执行过程取决于渠道。

* 有关电子邮件或移动渠道投放，请参阅[开始电子邮件或移动投放](#start-an-online-delivery)

* 对于直邮投放，请参阅[开始直邮投放](#start-an-offline-delivery)

### 开始电子邮件或移动投放 {#start-an-online-delivery}

在批准所有审批请求后，投放状态将更改为&#x200B;**[!UICONTROL Pending confirmation]**&#x200B;并可以启动。 可以开始投放的审阅人会收到投放已准备就绪可供开始的通知。

![带有“确认投放”按钮的投放摘要，当所有审批都获得批准且状态为“待处理”时显示。](assets/confirm-delivery.png)

该信息也会显示在促销活动信息板上。 **[!UICONTROL Confirm delivery]**&#x200B;链接允许您开始投放。

![在等待确认的投放上具有确认投放链接的Campaign仪表板。](assets/confirm-delivery-from-dashboard.png)

确认投放仅限于管理员，以及投放或营销活动属性中明确提及的操作员或操作员组。 如果未设计运算符，则管理员和活动所有者可以批准。

![投放属性“审批”选项卡显示每次审批和投放开始的审阅者。](assets/select-delivery-reviewers.png)

但是，您还可以允许活动所有者确认发送，即使已在投放或活动属性中定义特定审阅人也是如此。 为此，请以管理员身份创建&#x200B;**NmsCampaign_Activate_OwnerConfirmation**&#x200B;选项并将其设置为&#x200B;**1**。 这些选项是从Campaign资源管理器的&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**&#x200B;文件夹中进行管理的。


### 开始直邮投放 {#start-an-offline-delivery}

获得所有审批后，投放状态将更改为&#x200B;**[!UICONTROL Pending extraction]**。 提取文件是通过专用的[技术工作流](../workflow/technical-workflows.md)创建的，在默认配置中，当直邮投放挂起提取时，将自动启动该工作流。 当流程正在进行时，它将显示在仪表板中，并可通过其链接进行编辑。

成功执行提取工作流后，必须批准提取文件（前提是在投放设置中选择了提取文件批准）。 [了解详情](marketing-campaign-approval.md#approve-an-extraction-file)。

请按照以下步骤验证内容并将文件发送给提供商：

1. 提取文件获得批准后，即可生成路由器通知电子邮件的证明。 此电子邮件基于投放模板构建。 它必须被批准。

   仅当在高级促销活动参数的&#x200B;**[!UICONTROL Approvals]**&#x200B;选项卡中启用了&#x200B;**[!UICONTROL Enable the sending and validation of proofs (Direct mail)]**&#x200B;选项时，此步骤才可用。

   ![验证窗口，带有启用发送和验证所选校样（直邮）和校样组。](assets/enable-proof-validation.png)

1. 单击&#x200B;**[!UICONTROL Send a proof]**&#x200B;按钮以创建校样。

   必须预先定义验证目标。

   您可以创建所需数量的验证。 可通过投放详细信息的&#x200B;**[!UICONTROL Direct mail...]**&#x200B;链接访问这些内容。

1. 投放状态更改为&#x200B;**[!UICONTROL To submit]**。 单击&#x200B;**[!UICONTROL Submit proofs]**&#x200B;按钮开始审批流程。

1. 投放状态更改为&#x200B;**[!UICONTROL Proof to validate]**，并且有一个按钮允许您接受或拒绝审批。

   您可以接受或拒绝此批准，或返回提取步骤。

1. 验证获批后，提取文件将发送到路由器并完成投放。

### 预算和成本计算 {#compute-costs-and-stocks}

文件提取将启动两个流程：预算计算和库存计算。 更新预算条目。

* 通过&#x200B;**[!UICONTROL Budget]**&#x200B;选项卡，您可以管理营销活动的预算。 成本条目的总数显示在营销活动主选项卡及其所属项目的&#x200B;**[!UICONTROL Calculated cost]**&#x200B;字段中。 这些金额还反映在营销活动预算中。

  ![显示相关预算、计算成本和每次投放的成本行列表的“营销活动预算”选项卡。](assets/campaign-budget-tab.png)

  最终将根据路由器提供的信息计算实际成本。 只有实际发送的消息才会被计费。

* 库存在树的&#x200B;**[!UICONTROL Administration > Campaign management > Stocks]**&#x200B;节点中定义。

  Campaign浏览器中的![库存节点，带有销售传单库存仪表板及其库存行。](assets/campaign-stocks.png)

  **[!UICONTROL Administration > Campaign management > Service providers]**&#x200B;节点中的成本结构。

  Campaign资源管理器中的![服务提供程序节点，带有Blue Print提供程序及其服务列表。](assets/campaign-service-providers.png)

  库存行在库存区中可见。 要定义初始坯件，请打开坯件线。 每次进行交货时，库存都会减少。 您可以定义警报级别和通知。


  >[!NOTE]
  >
  >在本节[&#128279;](providers-stocks-and-budgets.md)中了解有关预算的更多信息。
