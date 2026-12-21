---
product: campaign
title: 生成个性化 PDF 文档
description: 了解如何生成个性化的PDF文档
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f4a329e3-70d2-43cd-a04a-0bbd5e3ca390
TQID: 'https://experienceleague.adobe.com/qfSKBHeQUkAYJb-PSeTxYMxGp-WicmITitT9qh8tHBs'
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
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '552'
ht-degree: 4%
---
# 生成个性化 PDF 文档{#generating-personalized-pdf-documents}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何为电子邮件附件生成可变PDF文档、生成动态表格和插入外部图像，以便您可以使用与电子邮件个性化相同的JavaScript功能对文档进行个性化。

>[!ENDSHADEBOX]

## 关于可变PDF文档 {#about-variable-pdf-documents}

Adobe Campaign允许您从LibreOffice或Microsoft Word文档为电子邮件附件生成可变PDF文档。

支持以下扩展：“.docx”、“.doc”和“.odt”。

要个性化您的文档，可以使用与电子邮件个性化相同的JavaScript功能。

您需要激活&#x200B;**[!UICONTROL "The content of the file is personalized and converted to PDF during the delivery of each message"]**&#x200B;选项。 将文件附加到投放电子邮件时，此选项可访问。 有关附加计算文件的详细信息，请参阅[Campaign v8文档](attaching-files.md)。

要通过URL生成动态表或包含图像，您需要遵循特定过程。

## 生成动态表 {#generating-dynamic-tables}

生成动态表的过程如下：

* 创建一个表，使之包含三行以及所需数量的列，然后配置其布局（边框等）。
* 将光标放在表格上并单击&#x200B;**[!UICONTROL Table > Table properties]**&#x200B;菜单。 转到&#x200B;**[!UICONTROL Table]**&#x200B;选项卡并输入以&#x200B;**NlJsTable**&#x200B;开头的名称。
* 在第一行的第一个单元格中，定义一个循环（例如“for”），该循环可对要在表中显示的值进行迭代。
* 在表第二行的每个单元格中，插入返回要显示的值的脚本。
* 关闭表的第三行和最后一行中的循环。

## 插入外部图像 {#inserting-external-images}

>[!IMPORTANT]
>
>8.9.3版包括对外部URL允许列表的更新。 确保在附件中用于外部图像的域已添加到实例的已批准允许列表中，以便资源可以继续加载而不会出现中断。 作为Campaign管理员，使用控制面板添加和管理允许列表的URL。 有关步骤，请参阅[添加 URL 权限](https://experienceleague.adobe.com/zh-hans/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}。

例如，如果您希望使用在收件人字段中输入URL的图像对文档进行个性化，则插入外部图像会很有用。

要实现此目的，您需要配置个性化块，然后在附件中包含对个性化块的调用。

**示例：根据收件人的国家/地区插入个性化徽标**

**步骤1：创建附件：**

* 插入对个性化块的调用： **&lt;%@ include view=&quot;blockname&quot; %>**。
* 将您的内容（无论是否个性化）插入文件正文。

**步骤2：创建个性化块：**

* 转到Adobe Campaign控制台的&#x200B;**[!UICONTROL Resources > Campaign management > Personalization blocks]**&#x200B;菜单。
* 创建新的“我的徽标”个性化块，并将“My_Logo”作为内部名称。
* 单击&#x200B;**[!UICONTROL Advanced parameters...]**&#x200B;链接，然后选中&#x200B;**[!UICONTROL "The content of the block is included in an attachment"]**&#x200B;选项。 这使您可以将个性化块的定义直接复制到OpenOffice文件的内容中。

  ![我的徽标个性化块及其内容类型以及编辑器中的OpenOffice XML定义](assets/s_ncs_pdf_bloc_option.png)

  您需要区分个性化块中的两种类型的声明：

  * 个性化字段的Adobe Campaign代码，其“打开”和“关闭”V形必须替换为转义字符（分别为`&lt;`和`&gt;`）。
  * 整个OpenOffice XML代码将被复制到OpenOffice文档中。

在示例中，个性化块如下所示：

```html
<% if (recipient.country.label == "Germany") { %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_germany.png />
</draw:frame>
<% } else
if (recipient.country.label == "USA")
{ %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_USA.png />
</draw:frame>
<% } %>
```

根据收件人的国家/地区，个性化内容会在链接到投放的文档中可见：
