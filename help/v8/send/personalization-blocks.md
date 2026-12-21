---
title: 使用个性化块
description: 了解如何在消息内容中使用内置个性化块
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 214ad693-d456-47ec-a9c8-199ba23c3d9c
TQID: 'https://experienceleague.adobe.com/741rGWSBuFksbOfXbuszEXq56DOI-Pfg8tEiHQLhQf8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '718'
ht-degree: 15%
---
# 使用个性化块{#personalization-blocks}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何插入内置个性化块并创建自定义块，以便向投放添加具有特定渲染的动态内容。

>[!ENDSHADEBOX]

个性化块是动态内容，其中包含您可以插入到投放中的特定渲染。 例如，您可以添加徽标、问候语消息或指向镜像页面的链接。

要访问个性化的内容块，请浏览到资源管理器的&#x200B;**[!UICONTROL Resources > Campaign Management > Personalization blocks]**&#x200B;节点。 内置个性化块在[内置个性化块](#ootb-personalization-blocks)中列出。

您还可以定义新块以优化投放个性化。 [了解详情](#create-custom-personalization-blocks)。

## 插入个性化块 {#insert-personalization-blocks}

要在消息中插入个性化块，请执行以下步骤：

1. 在投放向导的内容编辑器中，单击个性化图标并选择&#x200B;**[!UICONTROL Include]**&#x200B;菜单。
1. 从列表中Select个性化块，或单击&#x200B;**[!UICONTROL Other...]**&#x200B;菜单访问完整列表。

   ![在个性化菜单中包含子菜单，该菜单列出块（如镜像页面的链接），末尾是“其他……”](assets/perso-content-block.png)

1. 个性化块随后将作为脚本插入。 当生成个性化时，它自动适应收件人用户档案。
1. 浏览到&#x200B;**[!UICONTROL Preview]**&#x200B;选项卡并选择收件人以查看特定收件人的此块的内容。

您可以在投放内容中包含个性化块的源代码。 要执行此操作，请在选择&#x200B;**[!UICONTROL Include the HTML source code of the block]**&#x200B;时将其选定。

## 内置个性化块 {#ootb-personalization-blocks}

内置个性化块包括：

* **[!UICONTROL Enabled by Adobe Campaign]**：插入“由Adobe Campaign启用”徽标。
* **[!UICONTROL Formatting function for proper nouns]**：生成&#x200B;**[!UICONTROL toSmartCase]** Javascript函数，该函数将每个单词的第一个字母更改为大写。
* **[!UICONTROL Greetings]**：插入问候语，其中包含收件人的全名，后跟逗号。 示例：“Hello John Doe,”。
* **[!UICONTROL Insert logo]**：插入在实例设置中定义的徽标。
* **[!UICONTROL Link to mirror page]**：插入指向[镜像页面](mirror-page.md)的链接。 默认格式为：“如果您无法正确查看此邮件，请单击此处”。
* **[!UICONTROL Mirror page URL]**：插入镜像页面URL，使投放设计器能够检查链接。
* **[!UICONTROL Offer acceptance URL in unitary mode]**：插入一个URL，以便能够将选件设置为&#x200B;**[!UICONTROL Accepted]**。 （如果启用了交互模块，则此块可用）
* **[!UICONTROL Registration confirmation]**：插入链接以确认订阅。
* **[!UICONTROL Registration link]**：插入订阅链接。 在实例设置中定义此链接。 默认内容为：“单击此处以注册”。
* **[!UICONTROL Registration link (with referrer)]**：插入订阅链接，以便识别访客和投放。 在实例设置中定义此链接。
* **[!UICONTROL Registration page URL]**：插入订阅URL
* **[!UICONTROL Style of content emails]**&#x200B;和&#x200B;**[!UICONTROL Notification style]**：生成使用预定义的HTML样式设置电子邮件格式的代码。
* **[!UICONTROL Unsubscription link]**：插入链接以取消订阅所有投放（订阅）。 默认关联内容为：“您之所以收到这封邮件，是因为您一直与&#x200B;***您的组织名称***&#x200B;或关联公司有联系。 要不再接收来自&#x200B;***您的组织名称***&#x200B;的邮件，请单击此处。”

## 创建自定义个性化块 {#create-custom-personalization-blocks}

>[!IMPORTANT]
>
>8.9.3版包括对外部URL允许列表的更新。 如果自定义个性化块引用外部URL（例如，外部托管的图像），请确保将域添加到实例的已批准允许列表，以便资源可以持续加载而不会出现中断。 作为Campaign管理员，使用控制面板添加和管理允许列表的URL。 有关步骤，请参阅[添加 URL 权限](https://experienceleague.adobe.com/zh-hans/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}。

您可以定义要从个性化图标插入的新个性化内容块。

要创建个性化块，请执行以下步骤：

1. 浏览到Campaign资源管理器的&#x200B;**[!UICONTROL Resources > Campaign Management > Personalization blocks]**&#x200B;文件夹。
1. 在内置块列表上方，单击&#x200B;**[!UICONTROL New]**。

   ![个性化阻止在Campaign资源管理器中的“新建”按钮上使用箭头列出](assets/perso-new-block.png)

1. 填写个性化块的设置：

   ![新的个性化块表单，带有选择退出链接的标签、内部名称、内容类型和脚本内容](assets/perso-custom-block.png)

   * 输入块的标签。 此标签显示在个性化字段插入窗口中。
   * Select a **投放**&#x200B;内容类型。
   * 启用&#x200B;**[!UICONTROL Visible in the customization menus]**&#x200B;选项，以便通过个性化字段插入图标访问此块。
   * 如有必要，请启用&#x200B;**[!UICONTROL The content of the personalization block depends upon the format]**&#x200B;选项，为HTML和文本电子邮件定义两个不同的块。
   * 输入内容（在HTML、文本、JavaScript等） 个性化块的，然后单击&#x200B;**[!UICONTROL Save]**。

保存后，投放编辑器中即可使用新的个性化块。

## 教程视频 {#personalization-blocks-video}

请在以下视频中了解如何创建动态内容块以及如何使用动态内容块将电子邮件投放内容个性化。

>[!VIDEO](https://video.tv.adobe.com/v/3449016?captions=chi_hans&quality=12)
