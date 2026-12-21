---
product: campaign
title: 加载投放内容
description: 加载投放内容
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 08febcbc-1703-4d36-89e1-32c903618084
TQID: 'https://experienceleague.adobe.com/iTopl-qZwqJdSMV-ZiJ3ymveNdCsAb8IR-SXQmt9VhI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '414'
ht-degree: 2%
---
# 加载投放内容{#loading-delivery-content}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何定义外部帐户、从S3、FTP或SFTP服务器下载HTML文件，以及使用交付活动脚本加载该文件，以便您可以轻松将此内容加载到Adobe Campaign交付中。

>[!ENDSHADEBOX]

如果您的交付内容位于Amazon S3、FTP或SFTP服务器上的HTML文件中，则可以轻松地将此内容加载到Adobe Campaign交付中。

操作步骤：

1. 如果您尚未定义Adobe Campaign与托管内容文件的(S) FTP服务器之间的连接，请在&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**&#x200B;中创建新的S3、FTP或SFTP外部帐户。 在此外部帐户中指定用于建立与S3或(S) FTP服务器连接的地址和凭据。

   以下是S3外部帐户的示例：

   ![已填写类型为AWS S3、服务器、AWS访问密钥ID和秘密访问密钥字段的外部帐户创建表单](assets/delivery_loadcontent_filetransfertexamples3.png)

1. 创建新工作流，例如从&#x200B;**[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]**。
1. 将&#x200B;**[!UICONTROL File transfer]**&#x200B;活动添加到您的工作流中，并通过指定进行配置

   * 用于连接到S3或(S) FTP服务器的外部帐户。
   * S3或(S) FTP服务器上的文件路径。

   ![使用外部帐户和指向HTML文件的服务器文件夹路径，将文件传输活动设置为文件下载](assets/delivery_loadcontent_filetransfertexample.png)

1. 添加&#x200B;**[!UICONTROL Delivery]**&#x200B;活动并将其连接到&#x200B;**[!UICONTROL File transfer]**&#x200B;活动的叫客过渡。 按如下方式配置：

   * 投放：根据您的需求，可以是系统中已创建的特定投放，也可以是基于现有模板的新投放。
   * 收件人：在此示例中，将视为在投放本身中指定了目标。
   * 内容：即使在上一个活动中导入了内容，请选择&#x200B;**[!UICONTROL Specified in the delivery]**。 由于内容是从位于远程服务器上的文件直接导入的，因此工作流处理内容时没有标识符，并且无法将其识别为来自入站事件。
   * 要执行的操作： Select **[!UICONTROL Save]**&#x200B;用于保存投放，并在执行工作流后能够从&#x200B;**[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**&#x200B;访问它。

   ![具有来自模板的新投放的投放活动，内容在投放和操作“保存”中指定](assets/delivery_loadcontent_activityexample.png)

1. 在&#x200B;**[!UICONTROL Delivery]**&#x200B;活动的&#x200B;**[!UICONTROL Script]**&#x200B;选项卡中，添加以下命令以加载投放中导入文件的内容：

   ```
   delivery.content.html.source=loadFile(vars.filename)
   ```

   使用命令delivery.content.html.source=loadFile(vars.filename)![&#128279;](assets/delivery_loadcontent_script.png)的投放活动的脚本选项卡

1. 保存并执行工作流。 在&#x200B;**[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**&#x200B;下创建了包含已加载内容的新投放。

