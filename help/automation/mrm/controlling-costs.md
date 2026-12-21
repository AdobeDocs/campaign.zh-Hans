---
product: campaign
title: 控制成本
description: 了解如何控制成本
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 51f3add9-a083-4db1-84a6-3aaaeec0465c
TQID: 'https://experienceleague.adobe.com/OQtmoiTmvFeWbYfLNpjuk5FZLb2Si-mPBbMNMWnDGoo'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '3088'
ht-degree: 0%
---
# 控制成本{#controlling-costs}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建预算、添加费用类别以及了解如何提交、计算和收取成本，以便您能够从同一视图中监控分配、保留、提交和支出的金额。

>[!ENDSHADEBOX]

通过Adobe Campaign，您可以控制计划营销成本、承诺营销成本和已开票营销成本，并使用营销资源管理模块按类别细分这些成本。

为营销活动的各个流程承诺的成本将记入营销部门预先定义的预算。 这些金额可以划分为多个类别，以使信息更易读取，并提供营销投资的更详细报告。

预算的管理和跟踪集中存储在Adobe Campaign树的专用节点中。 通过此视图，您可以监控从同一视图为所有预算分配、保留、承诺和支出的金额。

Campaign Management树的![预算节点，其中eMarketing预算显示金额和费用类别。](assets/s_ncs_user_budget_node_02.png)

必须应用以下步骤才能使用MRM实施预算管理：

1. 定义预算。 [了解详情](#creating-a-budget)。

1. 定义成本计算方法：为服务提供商定义成本结构。 [了解详情](../campaigns/providers-stocks-and-budgets.md)。

1. 定义活动成本（投放/任务）：投放和任务产生的成本为活动模板单独或全局输入。 [了解详情](../campaigns/marketing-campaign-deliveries.md#compute-costs-and-stocks)。

1. 合并：根据任务、投放和营销活动的进度状态，计算成本并将其传递到相应的预算。 当营销活动创建足够高级时，营销活动预算的进度状态可以更改为&#x200B;**[!UICONTROL Specified]**。 然后，将自动输入项目的计算成本以及营销策划上计算的成本。 [了解详情](#cost-commitment--calculation-and-charging)。

## 创建预算 {#creating-a-budget}

要创建预算，请执行以下步骤：

1. 浏览到Campaign资源管理器的&#x200B;**[!UICONTROL Campaign management > Budgets]**&#x200B;文件夹。
1. 单击&#x200B;**[!UICONTROL New]**&#x200B;图标，命名并保存预算。
1. 输入初始金额：在相关字段中指明分配金额。 其它金额会自动输入。 [了解详情](#calculating-amounts)。
1. 通过输入起始日期和终止日期来定义有效期。 此信息仅供参考。
1. 创建费用类别，将营销活动、任务等分配给此预算的成本链接到这些费用类别。 [了解详情](#expense-categories)。

![具有标签、计划、分配金额和设计、资源和数据支出类别的新预算表单。](assets/s_ncs_user_budget_create_and_save.png)

>[!NOTE]
>
>您可以选择相关预算。 有关详细信息，请参阅[将预算链接到另一个](#linking-a-budget-to-another)。
>

### 计算金额 {#calculating-amounts}

每个预算由初始金额定义，在计划或执行活动或交付或任务后，初始金额将从与其相关的各种活动、交付或任务的成本中减少。 金额（计划、预留、承付款、支出或开票）的状态取决于成本类型以及活动、交货或任务中定义的承付款水平。

>[!NOTE]
>
>为类别输入的金额必须与&#x200B;**[!UICONTROL Allocated]**&#x200B;字段中定义的预算信封匹配。

对于营销活动，可以根据承诺级别，计划、承诺或预留成本供未来操作使用。

![承诺级别列表打开的“促销活动预算”部分，显示“已计划”、“已保留”和“已提交”。](assets/s_user_cost_op_engaged.png)

>[!CAUTION]
>
>创建营销活动时，**[!UICONTROL Budget]**&#x200B;中的进度状态必须设置为&#x200B;**[!UICONTROL Defined]**，才能在执行时将成本考虑在内。 如果状态为&#x200B;**[!UICONTROL Being edited]**，则不会合并成本。
>   
>选项&#x200B;**[!UICONTROL Commitment level]**&#x200B;表示在将成本计入预算之前对未来成本的预测。 根据活动、任务或投放的进度，您可以决定分配更高或更低的承诺级别(1)。 计划中，按2。 保留，3。 已提交)。

例如，一个Web营销活动的预计计划成本为45,000欧元。

![预计临时成本为45,000的Campaign Budget部分，在计划级别计入Web预算。](assets/s_user_edit_budget_node_impact_0.png)

对于营销活动，当预算创建状态设置为&#x200B;**[!UICONTROL Defined]**&#x200B;时，营销活动的实际成本（或者，如果没有，则计算成本）将转入预算总数中。

![流程状态字段设置为“已定义”的“促销活动预算”部分，以便在执行时合并成本。](assets/s_user_budget_in_op_a.png)

根据营销活动预算的承诺级别，将在&#x200B;**[!UICONTROL Planned]**、**[!UICONTROL Reserved]**&#x200B;或&#x200B;**[!UICONTROL Committed]**&#x200B;字段中输入金额。

可以修改承诺级别：

* 在&#x200B;**营销活动**&#x200B;级别的&#x200B;**[!UICONTROL Budget]**&#x200B;窗口中，在&#x200B;**[!UICONTROL Edit]**&#x200B;选项卡中找到。 这是配置预算、成本和支出的位置。
* 在&#x200B;**任务**&#x200B;级别的&#x200B;**[!UICONTROL Expenses and revenues]**&#x200B;窗口中。

![承诺级别列表打开的“促销活动预算”节，在“费用”选项卡的上方列出费用行。](assets/s_user_op_engagement_level_costs.png)

当预算为&#x200B;**[!UICONTROL Reserved]**&#x200B;时，将自动为计费预算执行更新。

![预算表单，其中预留金额在促销活动承诺级别设置为“预留”后显示45,000。](assets/s_user_edit_budget_node_impact_2.png)

在任务层上的过程是相同的。

![承诺级别列表打开的“任务费用和收入”窗口，其中显示“已计划”、“已保留”和“已提交”。](assets/s_user_edit_budget_node_impact_task.png)

当支出产生发票且发票已付时，其金额随后输入到&#x200B;**[!UICONTROL Invoiced]**&#x200B;字段中。

### 费用类别 {#expense-categories}

这些金额可以分为若干费用类别，以提高数据的可读性，并更详细地报告营销投资。 费用类别是在预算创建期间通过树的&#x200B;**[!UICONTROL Budgets]**&#x200B;节点定义的。

要添加类别，请单击窗口下半部分的&#x200B;**[!UICONTROL Add]**&#x200B;按钮。

![带有设计、打印和Web类别费用类别列表的“添加”按钮的预算表单。](assets/s_user_budget_category.png)

您可以从现有类别中选择类别，或通过在字段中直接输入它来定义新类别。 当您确认输入时，可通过确认消息将此类别添加到现有类别列表，并在必要时将其与自然关联。 此信息将用于预算报告。

### 将预算链接到另一个预算 {#linking-a-budget-to-another}

您可以将预算链接到主预算。 为此，请在辅助预算的&#x200B;**[!UICONTROL related budget]**&#x200B;字段中选择主预算。

![相关预算字段设置为主电子营销预算的](assets/budget_link.png)辅助预算表单

将向主预算添加一个附加选项卡，以显示相关预算的列表。

![主预算，已添加“预算”选项卡，列出其链接的预算。](assets/budget_link_new_tab.png)

此信息会转移到预算报表中。

## 添加费用行 {#adding-expense-lines}

费用行会自动添加到预算中。 它们是在投放分析期间以及任务完成时创建的。

![使用“详细信息”按钮的“预算支出”选项卡，通过拆分其活动、投放和成本类别来打开支出行。](assets/s_ncs_user_budget_line_edit.png)

对于每个活动、投放或任务，生成的成本将分组到计入预算的支出行中。 这些费用行根据相关服务提供商的成本行创建，并通过关联的成本结构计算。

因此，每个费用行都包含以下信息：

* 活动以及与之相关的投放或任务
* 根据成本结构或估计临时成本计算的金额
* 相关投放或任务的实际成本
* 相应的发票行（仅限MRM）
* 按成本类别计算的成本列表（如果存在成本结构）

在上述示例中，编辑的费用行包含为&#x200B;**忠诚度春季套餐**&#x200B;营销活动的&#x200B;**新卡片**&#x200B;投放计算的成本。 编辑投放时，**[!UICONTROL Direct Mail]**&#x200B;选项卡允许您查看费用行的计算方式。

此投放的成本计算基于为相关服务提供商选择的成本类别：

![链接到“直邮”选项卡列出服务提供商成本类别的投放的费用行。](assets/s_user_edit_del_supplier_costs.png)

根据所选成本类别，应用相应的成本结构以计算成本行。 在本例中，对于相关的服务提供商，成本结构如下：

![服务成本结构选项卡，带有图形 — 01成本结构详细信息：直邮渠道，每封邮件，线性。](assets/s_user_edit_node_supplier_costs.png)

>[!NOTE]
>
>在[创建服务提供商及其成本类别](../campaigns/providers-stocks-and-budgets.md#create-a-service-provider-and-its-cost-categories)中显示了成本类别和结构

## 成本承诺、计算及计费 {#cost-commitment--calculation-and-charging}

可以为投放和任务提交成本。 根据与其相关的过程的进度，更新成本的状态。

### 成本计算流程 {#cost-calculation-process}

成本分为三类：

1. 估计临时费用

   估计临时费用是活动进程的估计费用。 只要正在编辑，输入的数额就不会合并。 输入的金额必须具有&#x200B;**[!UICONTROL Specified]**&#x200B;状态才能在计算中考虑在内。

   此金额是手动输入的，可划分为多个费用类别。 若要计算成本，请单击&#x200B;**[!UICONTROL Breakdown...]**&#x200B;链接，然后单击&#x200B;**[!UICONTROL Add]**&#x200B;按钮以定义新金额。

   ![从估计临时成本细分链接编辑成本细分窗口，按类别拆分成本。](assets/s_user_edit_budget_tab_ventil.png)

   您可以将每个成本与类别关联，以便以后可以在相关预算和预算报表中查看按费用类别列出的成本细分。

1. 计算成本

   计算出的成本取决于相关的元素（活动、投放、任务等） 及其状态（正在编辑、正在进行、已完成）。 在任何情况下，如果指定了实际成本，则计算成本将使用此金额。

   如果未提供实际成本，则应用以下规则：

   * 对于正在编辑的营销活动，计算成本是营销活动的预计临时成本，如果未定义此成本，则计算成本将是营销活动的所有临时成本和任务的总和。 如果营销活动结束，则营销活动的计算成本将是所有计算成本的总和。
   * 就尚未分析之交付而言，计算成本为估计临时成本。 如果已执行分析，则计算成本将是根据服务提供成本结构和定向收件人数量计算的所有成本的总和。
   * 对于正在进行的任务，计算成本使用估计的临时成本。 如果任务已完成，则计算成本将是根据服务提供商成本结构计算的所有成本与已完成天数的总和。
   * 对于营销计划（与项目群一样），计算成本是为营销活动计算的成本总和。 如并无指明该等成本，则计算成本将采用估计临时成本。

   >[!NOTE]
   >
   >**[!UICONTROL Breakdown]**&#x200B;链接允许您查看计算的详细信息和上次成本计算日期。

1. 实际成本

   实际成本是手动输入的，如有必要，可将其划分为不同的费用类别。

### 计算和计费 {#calculation-and-charging}

成本通过成本结构进行计算，并计入相关营销活动、投放或任务中选择的预算。

可以通过预算审批对承诺给营销活动的金额执行检查。 可以在营销活动中创建其他检查点样式任务，以设置其他批准。 查看[任务类型](creating-and-managing-tasks.md#types-of-task)。

### 示例 {#example}

我们将创建一项营销活动，其中包含：

* 使用服务提供商的成本结构的直邮投放
* 具有固定成本的任务
* 具有每日成本的任务

#### 第1步 — 创建预算 {#step-1---creating-the-budget}

1. 通过&#x200B;**[!UICONTROL Campaign management > Budgets]**&#x200B;节点创建新预算。

1. 在&#x200B;**[!UICONTROL Amounts]**&#x200B;部分的&#x200B;**[!UICONTROL Allocated]**&#x200B;字段中定义10,000欧元的预算。 在窗口的下半部分添加两个费用类别：

![分配了10,000个预算表单和两个费用类别（第一个类别和第二个类别）。](assets/s_user_cost_mgmt_sample_1.png)

#### 第2步 — 配置服务提供商并定义成本结构 {#step-2---configuring-the-service-provider-and-defining-the-cost-structures}

1. 从&#x200B;**[!UICONTROL Administration > Campaigns]**&#x200B;节点创建具有成本结构的服务提供程序和服务模板。 有关详情，请参阅[创建服务提供商及其成本类别](../campaigns/providers-stocks-and-budgets.md#create-a-service-provider-and-its-cost-categories)。

   对于直邮投放，创建成本类别&#x200B;**[!UICONTROL Envelopes]** （类型114x229和162x229）、**[!UICONTROL Postage]**&#x200B;和&#x200B;**[!UICONTROL Print]** （类型A3和A4）。 然后，创建以下成本结构：

   ![成本结构信封 — 114x229，邮费 — Standard和打印 — A4：直邮，每封邮件，线性金额。](assets/s_user_cost_mgmt_sample_2.png)

1. 添加固定成本（在成本类别中），其计算是固定的，且金额为空（在相应的成本结构中），并且将为每次投放单独指定。

   ![成本结构固定成本 — 使用直邮渠道进行设计，固定计算且金额为空。](assets/s_user_cost_mgmt_sample_5.png)

   对于任务，创建以下两个成本类别：

   * **[!UICONTROL Room reservation]** （小房间和大房间），具有&#x200B;**固定**&#x200B;成本结构，金额分别为300欧元和500欧元：

   ![成本结构房间预订 — 对于固定计算且金额为500的任务渠道而言较大。](assets/s_user_cost_mgmt_sample_6.png)

   * **[!UICONTROL Creation]** （**内容模板**&#x200B;类型），**每日**&#x200B;成本结构为300欧元：

   ![成本结构设计 — 每日计算量为300的任务渠道的内容模板。](assets/s_user_cost_mgmt_sample_7.png)

#### 步骤3 — 计入营销活动中的预算 {#step-3---charging-the-budget-in-the-campaign}

1. 创建活动并选择在步骤1中创建的预算。

   >[!NOTE]
   >
   >默认情况下，为项目群选择的预算将应用于项目群中的所有营销策划。

   ![费用列表打开的“促销活动预算”部分，显示特殊操作、电子营销和培养计划。](assets/s_user_cost_mgmt_sample_4.png)

1. 指定预计临时成本，并细分：

   ![在“编辑成本”窗口中按第一类别和第二类别细分的估计临时成本3,000。](assets/s_user_cost_mgmt_sample_9.png)

1. 单击&#x200B;**[!UICONTROL Ok]**，然后单击&#x200B;**[!UICONTROL Save]**&#x200B;以确认此信息。 然后，使用估计的临时成本更新活动的计算成本。

#### 步骤4 — 创建直邮投放 {#step-4---creating-the-direct-mail-delivery}

1. 为市场活动创建工作流，并定位查询活动以选择目标（警告，必须指定收件人邮政地址）。

1. 创建直邮投放并选择在步骤2中创建的服务提供商：自动显示成本类别。

1. 覆盖信封的成本并添加固定成本。 同时选择与这些成本相关的类别。

   ![工作流中具有服务提供商成本类别的目录投放，包括560的固定成本。](assets/s_user_cost_mgmt_sample_3.png)

   >[!NOTE]
   >
   >如果未使用其中一个成本类别，则不会生成任何费用。

1. 启动您刚刚创建的工作流，以启动分析并计算成本。

   ![选定了“开始”按钮的定位工作流工具栏，用于运行分析和计算成本。](assets/s_user_cost_mgmt_sample_10.png)

1. 如果已为此活动启用预算审批，则从仪表板审批预算。 您可以检查成本类别的审批。

   ![包含批准预算的传递审批菜单打开包含成本分摊和预算批准的传递操作对话框。](assets/s_user_cost_mgmt_sample_10b.png)

有关投放的费用行已添加到营销活动的&#x200B;**[!UICONTROL Edit > Budget]**&#x200B;选项卡中。 编辑它以查看计算的详细信息。

![使用“详细信息”按钮打开投放费用行及其成本拆分的“营销活动预算费用”选项卡。](assets/s_user_cost_mgmt_sample_11.png)

为投放计算的成本将更新为以下信息：

![成本结构计算成本为22,844的交货费用和收入窗口。](assets/s_user_cost_mgmt_sample_12.png)

在编辑已计算的成本时，您可以检查成本细分以及成本计算的状态和日期。

#### 步骤5 — 创建任务 {#step-5---creating-tasks}

对于此营销活动，我们将添加成本结构为[且创建时间较早](#step-2---configuring-the-service-provider-and-defining-the-cost-structures)的两个任务。

为此，请在营销活动信息板中单击&#x200B;**[!UICONTROL Add a task]**&#x200B;按钮。 命名任务并单击&#x200B;**[!UICONTROL Save]**。

1. 然后将任务添加到任务列表中。 必须编辑它才能进行配置。

1. 在&#x200B;**[!UICONTROL Properties]**&#x200B;选项卡中，选择服务和相应的成本类别：

   ![打开了“房间预订成本”类别类型列表的“任务属性”窗口，其中显示了“大”、“Medium”和“小”。](assets/s_user_cost_mgmt_sample_14.png)

1. 接下来，单击任务的&#x200B;**[!UICONTROL Expenses and revenue]**&#x200B;图标并指定预计临时成本。

   ![任务费用和收入窗口，估计临时费用为5,500，已计入特别操作。](assets/s_user_cost_mgmt_sample_15.png)

   当保存任务后，计算成本将随为估计临时成本输入的值一起指定。

   任务完成后（状态&#x200B;**[!UICONTROL Finished]** ），计算出的成本将自动更新为大房间成本，如其成本结构中所输入。 在细分中，此成本也会显示在此类别中。

1. 接下来，根据相同的过程创建第二个任务；计划时间超过五天，并与之前创建的成本结构相关。

   ![第二个任务内容创建，其“任务属性”窗口显示成本类别类型列表已打开。](assets/s_user_cost_mgmt_sample_16.png)

   当任务完成后，计算成本将使用相关成本结构的值指定，即在本例中为1500欧元（5天x 300欧元）：

   ![在“费用和收入”窗口中完成了计算成本为1,500的内容创建任务。](assets/s_user_cost_mgmt_sample_17.png)

#### 步骤6 — 更新营销活动预算状态 {#step-6---update-the-campaign-budget-status}

配置营销活动后，可以通过将其设置为&#x200B;**[!UICONTROL Specified]**&#x200B;来更新其状态。 然后，活动的计算成本将指示投放的计算成本与活动的任务的总和：

![流程状态列表打开的“促销活动预算”部分：“正在编辑”、“已定义和已执行”，位于成本行上方。](assets/s_user_cost_mgmt_sample_18.png)

#### 预算审批 {#budget-approval}

激活审批后，可通过特殊链接从营销活动仪表板审批预算。 在启动定向工作流且需要批准直邮投放时，会显示此链接。

![提交审批菜单中的审批预算选项，在提交时打开操作，并带有接受、拒绝和预算审批。](assets/s_user_cost_mgmt_sample_19.png)

然后，您可以单击链接以授予或拒绝审批，或者如果已经为此营销活动激活了通知，则使用通知电子邮件中的链接。

当预算获得批准且交付完成时，成本将通过特殊的技术工作流自动上传。

## 订单和发票 {#orders-and-invoices}

在MRM环境中，您可以向服务提供商保存订单并开具发票。 可以通过Adobe Campaign界面管理这些订单和发票的整个生命周期。

### 订单创建 {#order-creation}

要保存服务提供商的新订单，请单击树的&#x200B;**[!UICONTROL MRM > Orders]**&#x200B;节点，然后单击&#x200B;**[!UICONTROL New]**&#x200B;按钮。

指定订单编号、相关的服务提供商以及订单的总金额。

MRM下的![订单节点，其中包含订单列表以及显示编号、服务提供商和金额的订单表单。](assets/s_user_cost_create_order.png)

### 发放和跟踪发票 {#issuing-and-tracking-invoices}

对于每个服务提供商，您可以保存发票，并定义其状态和计费的预算。

在Adobe Campaign树的&#x200B;**[!UICONTROL MRM > Invoices]**&#x200B;节点中创建并存储发票。

MRM下的![发票节点，其发票表单显示编号、服务提供商、预算、金额和状态。](assets/s_user_cost_create_invoice.png)

发票由发票行组成，发票行的合计允许自动计算金额。 这些行是从&#x200B;**[!UICONTROL Invoice lines]**&#x200B;选项卡手动创建的。 它们可以与订单相关联，以将信息上传到订单。

![使用“添加”按钮的“发票行”选项卡，打开带有订单、金额和已结算选项的发票行表单。](assets/s_user_cost_invoice_add_line.png)

每个服务提供商的发票都显示在配置文件的&#x200B;**[!UICONTROL Invoices]**&#x200B;选项卡中：

![具有“发票”选项卡的服务提供商节点，其中列出了所选服务提供商的发票。](assets/s_ncs_user_invoice_from_supplier.png)

**[!UICONTROL Details]**&#x200B;选项卡允许您显示发票的内容。

单击&#x200B;**[!UICONTROL Add]**&#x200B;以创建新发票。
