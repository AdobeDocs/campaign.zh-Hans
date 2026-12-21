---
product: campaign
title: 创建登陆页面
description: 创建登陆页面
feature: Landing Pages
version: Campaign v8, Campaign Classic v7
exl-id: 71c737c2-b0d6-4ae8-a5df-28a08dff82d7
TQID: 'https://experienceleague.adobe.com/-IwRJsJKykm7pbLwdlXjLa1YP3TuJX2zvbrJGd2zLto'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1082'
ht-degree: 1%
---
# 创建登陆页面{#creating-a-landing-page}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在Adobe Campaign控制台中创建登陆页Web应用程序、加载HTML模板、将表单字段链接到数据库字段和发布内容，以便您可以保存提供的信息。

>[!ENDSHADEBOX]

>[!NOTE]
>
>对于大多数常见用例，请在Campaign Web用户界面中创建登陆页面，您可以在其中轻松设计和发布这些页面。 如本节所述，在客户端控制台中创建的登陆页面提供了更多设置，并涵盖了更高级的用例。
>
>[在Campaign Web用户界面中了解有关登陆页面的更多信息](https://experienceleague.adobe.com/zh-hans/docs/campaign-web/v8/landing-pages/get-started-lp){target="_blank"}



## 关于登陆页面创建 {#about-landing-pages-creation}

此用例展示了如何使用数字编辑器从Adobe Campaign控制台创建登陆页面。

在Adobe Campaign中开始配置登陆页面之前，请确保您具有&#x200B;**一个或多个用于表示HTML页面的模板**。

此用例的主要目的是使用DCE中的函数使登陆页面表单字段与Adobe Campaign中的内部字段相对应。

## 创建登陆页面 {#creating-the-landing-page}

要创建新的登陆页类型Web应用程序，请执行以下步骤：

1. 转到&#x200B;**[!UICONTROL Campaigns]**&#x200B;选项卡并单击&#x200B;**[!UICONTROL Web application]**&#x200B;链接，然后单击&#x200B;**[!UICONTROL Create]**&#x200B;按钮。
1. Select **[!UICONTROL New landing page]**&#x200B;模板并输入标签，然后单击&#x200B;**[!UICONTROL Save]**。

   ![包含新建登陆页模板、标签和Web应用程序文件夹的“新建Web应用程序”对话框](assets/dce_uc1_newlandingpage.png)

1. 单击&#x200B;**[!UICONTROL Edit]**&#x200B;选项卡。
1. 删除&#x200B;**结束**&#x200B;活动。
1. 在&#x200B;**[!UICONTROL Storage]**&#x200B;活动后添加&#x200B;**[!UICONTROL Page]**&#x200B;活动。
1. 编辑&#x200B;**页面2**&#x200B;活动，然后在&#x200B;**[!UICONTROL Properties]**&#x200B;选项卡中取消选中&#x200B;**[!UICONTROL Activate outbound transitions]**&#x200B;选项。

   ![名为“页面2”且“启用出站过渡”已清除的“页面活动属性”选项卡](assets/dce_uc1_transition.png)

1. 保存更改。

然后，您将获得以下排序：

![Web应用程序流：预加载、页面、存储和页面2活动按顺序连接](assets/dce_uc1_edition_activity.png)

>[!NOTE]
>
>有关创建Web应用程序的详细信息，请参阅[创建新的Web应用程序](creating-a-new-web-application.md)。

## 第1步 — 选择和加载模板 {#step-1---selecting-and-loading-templates}

在本节中，我们将了解如何为Web应用程序的每个页面&#x200B;**导入HTML内容**。

模板必须包含：

* **HTML**&#x200B;文件（必需）
* 一个或多个&#x200B;**CSS**&#x200B;文件（可选）
* 一个或多个&#x200B;**图像**（可选）

要在第一页上加载模板，请应用以下步骤：

1. 打开Web应用程序的前&#x200B;**[!UICONTROL Page]**&#x200B;个活动。
1. Select **[!UICONTROL From a file]**&#x200B;以获取您的内容模板。

   ![选择一个内容对话框并列出模板：从文件、联系人、详细点进、点进和客户获取](assets/dce_uc1_selectmodel.png)

1. Select要使用的HTML文件。
1. 单击&#x200B;**打开**&#x200B;开始导入。

   在加载过程中，将显示共享文件列表。 导入系统检查链接到所选HTML的所有文件（CSS、图像等）是否都存在。

   导入完成后，单击&#x200B;**[!UICONTROL Close]**&#x200B;按钮。

   ![正在发布已上传CSS、图像和脚本文件的资源日志，以100%成功消息结尾](assets/dce_uc1_import.png)

   >[!CAUTION]
   >
   >您必须等到收到以下消息后才能关闭： **[!UICONTROL The external resources have been successfully published]** 。

1. 单击&#x200B;**[!UICONTROL Properties]**&#x200B;选项卡。
1. 为每个页面输入&#x200B;**标签**（例如：页面1=收集，页面2=感谢）。

   ![选择标签为“集合”和“启用出站过渡”的“页面活动属性”选项卡](assets/dce_uc1_pagelabel.png)

对Web应用程序中插入的每个页面应用这些步骤。

>[!CAUTION]
>
>**DCE为加载的HTML页面执行JavaScript代码。** HTML模板中可能出现的JavaScript错误，这些错误可能会显示在Adobe Campaign界面中。 这些错误与编辑器无关。 要检查导入的文件中是否没有错误，建议在将文件导入DCE之前，在Web浏览器中测试它们。

## 步骤2 — 配置内容 {#step-2---configuring-the-content}

在本节中，我们将调整导入的内容，并将数据库的字段链接到网页的形式。 以前创建的Web应用程序是：

![预加载、收集、存储和感谢活动的Web应用程序流](assets/dce_uc1_lp_enchainement.png)

### 修改内容 {#modifying-content}

让我们从更改页面的颜色开始。 操作步骤：

1. 打开&#x200B;**[!UICONTROL Collection]**&#x200B;页面。
1. 单击背景。
1. 单击右侧的&#x200B;**背景颜色**。
1. Select一种新的背景颜色。
1. 单击&#x200B;**确定**&#x200B;确认更改。

   ![带有拾色器对话框的页面编辑器更改所选超文本链接按钮的背景颜色](assets/dce_uc1_changecolor.png)

1. 应用这些相同的进程以更改按钮的颜色

   ![包含FirstName、电子邮件、电话和地址字段以及重新录制的SEND IT按钮的结果注册表单页面](assets/dce_uc1_finalcolor.png)

### 链接表单字段 {#linking-form-fields}

为了保存提供的信息，我们将链接页面中的字段和数据库中的字段。

1. Select表单字段。
1. 编辑编辑器右侧的&#x200B;**[!UICONTROL Field]**&#x200B;部分。
1. Select要链接到选定字段的数据库字段。

   ![选择名字的收件人对话框字段，以将输入区域映射到数据库字段](assets/dce_uc1_mapping.png)

1. 对页面上的每个字段重复此过程。

您可以将字段设为必填字段：例如，单击&#x200B;**[!UICONTROL Email]**&#x200B;字段，然后启用&#x200B;**必填字段**&#x200B;选项。

![表单数据部分中“必需”选项设置为“是”的页面编辑器输入区域设置](assets/dce_uc1_fieldmandatory.png)

### 创建指向下一页的链接 {#creating-a-link-to-the-next-page}

此步骤是必需的，因为它将允许Web应用程序确定后续步骤的顺序：将收集的数据保存在数据库中，然后显示下一页（**感谢**&#x200B;页）。

1. Select **[!UICONTROL Collection]**&#x200B;页面的&#x200B;**[!UICONTROL Send it!]**&#x200B;按钮。
1. 单击&#x200B;**[!UICONTROL Action]**&#x200B;下拉菜单。
1. Select **[!UICONTROL Next page]**&#x200B;操作。

   ![打开“操作”下拉菜单并选择下一页的超文本链接设置](assets/dce_uc1_actionbouton.png)

### 插入个性化字段 {#inserting-a-personalization-field}

此步骤允许您个性化感谢页面。 操作步骤：

1. 打开&#x200B;**[!UICONTROL Thank you]**&#x200B;页面。
1. 将光标放在要插入收件人名字的文本区域中。
1. 工具栏的&#x200B;**[!UICONTROL Insert]**&#x200B;菜单中的Select **[!UICONTROL Personalization field]**。
1. Select的名字。

   ![在“插入元素”对话框中选择了Personalization字段和名字字段的情况下插入菜单](assets/dce_uc1_persochamp.png)

个性化字段在编辑器中具有黄色背景。

![感谢您使用以黄色突出显示的名字个性化字段的页面标题](assets/dce_uc1_edit_champperso.png)

## 步骤3 — 发布内容 {#step-3---publishing-content}

内容从Web应用程序仪表板发布。 单击&#x200B;**[!UICONTROL Publish]**&#x200B;按钮以运行它。

![带有“发布”按钮的Web应用程序仪表板，以及必须发布该应用程序的消息](assets/dce_uc1_pub_dashboard.png)

在发布期间，将显示日志。 发布系统分析Web应用程序中的所有内容

![Web应用程序发布日志，以“处理完成”（出现警告）和“关闭”按钮结尾](assets/dce_uc1_pub_dashboard_journal.png)

>[!NOTE]
>
>在发布日志中，警告和错误按活动排序。

该表单现已可用：其URL可在应用程序功能板中访问，并可发送给收件人。
