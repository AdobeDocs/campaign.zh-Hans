---
product: campaign
title: 营销活动资产、文档和投放概要
description: 了解有关营销活动文档和投放概要的更多信息
feature: Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 352f6cd5-777d-413d-af79-6f53444b336f
TQID: 'https://experienceleague.adobe.com/snshYvtbT3wG1N5-A4VHjl1bylxlXObi-97yVwuKAXk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '917'
ht-degree: 0%
---
# 管理资源和文档 {#manage-assets-documents}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将文档与营销活动关联并创建直邮的投放概要，以便对文档和促销优惠券等元素进行分组，并将它们附加到投放中。

>[!ENDSHADEBOX]

您可以将各种文档与营销活动关联：报表、照片、网页、图表等。这些文档可以是任何格式。

在营销策划中，您还可以参考其他项目，如促销优惠券、与特定品牌或商店相关的特殊优惠等。当这些元素包含在大纲中时，它们可以与直邮投放相关联。 [了解详情](#associating-and-structuring-resources-linked-via-a-delivery-outline)。


>[!CAUTION]
>
>此功能专为小型资产和文档而设计。

<!--
>[!NOTE]
>
>If you are using Campaign Marketing Resource Management module, you can also manage a library of marketing resources that are available for several users for collaborative work. [Learn more](../../mrm/using/managing-marketing-resources.md).
-->

## 添加文档 {#add-documents}

文档可以在营销活动级别（上下文文档）或项目群级别（常规文档）关联。

对于营销活动，**[!UICONTROL Documents]**&#x200B;选项卡包含：

* 内容所需的所有文档（模板、图像等）的列表 Adobe Campaign操作员通过适当权限可本地下载的广告文件、
* 包含路由器信息的文档（如果有）。

这些文档通过&#x200B;**[!UICONTROL Edit > Documents]**&#x200B;选项卡链接到项目或营销策划。

![促销活动编辑选项卡，文档子选项卡：附加文档列表包含添加、删除和详细信息按钮。](assets/op_add_document.png)

您还可以通过功能板中的专用链接将文档添加到营销活动。

![包含“添加文档”链接和“营销文档”对话框的营销活动信息板，用于上传文件。](assets/add_a_document_in_op.png)

单击&#x200B;**[!UICONTROL Detail...]**&#x200B;图标可查看文件内容并添加信息：

![文档对话框从详细信息中打开：标签、版本、性质、上传的文件链接和描述。](assets/add_document_details.png)

在仪表板中，与营销活动关联的文档分组到&#x200B;**[!UICONTROL Document(s)]**&#x200B;部分，如以下示例所示：

![Campaign信息板，其文档部分突出显示附加到营销活动的文档。](assets/edit_documents.png)

也可以从此视图编辑和修改它们。

## 使用投放概要 {#delivery-outlines}

投放概要是结构化的元素集（文档、商店、促销优惠券等） 由公司创建，并用于特定营销活动。 它在直邮投放的上下文中使用。

这些元素在投放概要中进行分组，每个投放概要都将与投放关联；在发送到&#x200B;**服务提供商**&#x200B;的提取文件中将引用这些元素，以便将其附加到投放。 例如，您可以创建一个投放概要，其中引用单位及其使用的营销小册子。

对于营销活动，利用投放概要，可根据特定条件构建要与投放关联的外部元素：相关单位、授予的促销优惠、本地活动邀请等。

>[!CAUTION]
>
>投放大纲仅限于直邮营销活动。

### 创建投放概要 {#create-an-outline}

要创建投放概要，请单击相关营销活动&#x200B;**[!UICONTROL Edit > Documents]**&#x200B;选项卡中的&#x200B;**[!UICONTROL Delivery outlines]**&#x200B;子选项卡。

![包含“添加投放概要”链接的“营销活动编辑”选项卡，“文档”，“投放概要”子选项卡。](assets/add-a-delivery-outline.png)


>[!NOTE]
>
>如果您看不到此选项卡，则此功能不适用于此营销活动，或者在您的实例中未启用直邮投放。 请参阅[营销活动模板配置](marketing-campaign-templates.md#campaign-templates)或您的许可协议。

接下来，单击&#x200B;**[!UICONTROL Add a delivery outline]**&#x200B;并为该营销活动创建大纲的层次结构：

1. 右键单击树的根并选择&#x200B;**[!UICONTROL New > Delivery outlines]**。
1. 右键单击刚刚创建的大纲，然后选择&#x200B;**[!UICONTROL New > Item]**&#x200B;或&#x200B;**[!UICONTROL New > Personalization fields]**。

![使用右键单击菜单的投放概要树：“新建”>“项目”、“个性化字段”或“选件”。](assets/del-outline-add-new-item.png)

大纲可以包含项目、个性化字段和选件：

* 项目可以是物理文档，例如，此处引用和描述的文档，将附加到投放。
* 通过个性化字段，您可以创建与投放而不是收件人相关的个性化元素。 因此，可以创建值以用于特定目标的投放（欢迎优惠、折扣等） 它们在Adobe Campaign中创建，并通过&#x200B;**[!UICONTROL Import personalization fields...]**&#x200B;链接导入大纲。

  ![Select从“导入个性化字段”中打开的个性化字段对话框列表包（Gold和Premium）。](assets/del-outline-perso-field.png)

  也可以通过单击列表区域右侧的&#x200B;**[!UICONTROL Add]**&#x200B;图标，直接在大纲中创建它们。

  ![投放大纲中的个性化字段列表，已输入值，列表右侧显示添加图标。](assets/add-del-outline-button.png)


### Select大纲 {#select-an-outline}

对于每次投放，您可以从为提取大纲保留的节中选择要关联的大纲，如以下示例所示：

使用Select进行投放的![直邮选项卡a投放概要对话框，其中列出单元B、单元C和单元A。](assets/select-delivery-outline.png)

然后，所选轮廓将显示在窗口的下部。 可使用字段右侧的图标编辑或使用下拉列表更改它：

投放的![直邮选项卡，其投放概要字段高亮显示单元C。](assets/delivery-outline-selected.png)

投放的&#x200B;**[!UICONTROL Summary]**&#x200B;选项卡也显示以下信息：

![带有指向投放概要值（单位C.](assets/delivery-outline-in-dashboard.png)）的箭头的投放摘要选项卡

### 提取结果 {#extraction-result}

在提取并发送到服务提供商的文件中，大纲的名称以及适当时其特征（成本、描述等） 根据与服务提供商关联的导出模板中的信息添加到内容。

在以下示例中，与投放关联的大纲的标签、预计成本和描述将添加到提取文件中。

![要提取导出模板中标签（投放/投放大纲）输出列突出显示的步骤的数据。](assets/campaign-export-template.png)

导出模型必须与为相关投放选择的服务提供商关联。 请参阅[此部分](providers-stocks-and-budgets.md#create-service-providers-and-their-cost-structures)。
