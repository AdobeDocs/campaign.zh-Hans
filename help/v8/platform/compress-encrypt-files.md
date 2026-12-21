---
product: campaign
title: 压缩和加密文件
description: 了解如何压缩和加密导出的文件，以及解压缩和解密Campaign工作流中的导入文件
feature: Data Management, Encryption
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4596638c-d75a-4e07-a2d8-5befcaad3430
TQID: 'https://experienceleague.adobe.com/mnkVYu3ibG6yFi1Zd5q1b1-CnzdheG8xvmM8q92-8vQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d0dbac2b-cbd2-42b3-956e-60af02966728
    internal-label: Encryption
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1281'
ht-degree: 7%
---

# 压缩和加密文件 {#compress-and-encrypt-files}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在导出之前压缩或加密文件，在导入之前解压缩或解密文件，以便您可以将数据导出到加密文件中的SFTP服务器，并导入在外部系统中加密的数据。

>[!ENDSHADEBOX]

Adobe Campaign允许您导出压缩或加密文件，并导入压缩或加密文件。 导出文件时对文件应用后处理，或者在加载文件之前进行预处理。

## 先决条件 {#prerequisites}

要压缩、解压缩、加密或解密文件，请执行以下操作：

1. 使用[控制面板](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hans){target="_blank"}管理您的GPG密钥：

   * 要&#x200B;**加密**&#x200B;导出的数据，请为实例安装GPG密钥对。 [了解详情](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hans#encrypting-data){target="_blank"}
   * 要&#x200B;**解密**&#x200B;导入的数据，请生成公钥/私钥对。 [了解详情](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hans#decrypting-data){target="_blank"}

   >[!NOTE]
   >
   >控制面板仅供管理员用户访问。 [此页面](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=zh-Hans#discover-control-panel){target="_blank"}详细介绍了授予用户管理员访问权限的步骤。 [了解有关控制面板的更多信息](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html?lang=zh-Hans){target="_blank"}。

1. 请联系[Adobe客户关怀](https://helpx.adobe.com/cn/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"}，以便在服务器上安装必要的实用程序（例如GPG或GZIP）。

## 导出前压缩或加密文件 {#zipping-or-encrypting-a-file}

Adobe Campaign允许您导出压缩或加密文件。 在通过&#x200B;**[!UICONTROL Data extraction (file)]**&#x200B;活动定义导出时，您可以将后处理定义为zip或加密文件。

然后，您可以在活动的&#x200B;**[!UICONTROL Script]**&#x200B;选项卡或&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动中使用命令或代码。 以下用例中将显示一个示例。

**相关主题：**

* [导入前解压缩或解密文件](#unzipping-or-decrypting-a-file-before-processing)
* [数据提取（文件）活动](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=zh-Hans){target="_blank"}

### 用例：使用安装在控制面板上的密钥加密和导出数据 {#use-case-gpg-encrypt}

在此使用案例中，我们将构建一个工作流，以便使用安装在控制面板上的密钥加密和导出数据。

![](assets/how-to-video.png) [通过观看视频了解此功能](#video-encrypt)

执行此用例的步骤如下：

1. 使用GPG实用程序生成GPG密钥对（公共/私有），然后将公共密钥安装到控制面板上。 [控制面板文档](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hans#encrypting-data)中提供了详细步骤。

1. 在Campaign中，构建一个工作流以导出数据，并使用已通过控制面板安装的私钥进行加密。 为此，我们将构建一个工作流，如下所示：

   ![](assets/gpg-workflow-encrypt.png)

   * **[!UICONTROL Query]**&#x200B;活动：在本例中，我们要执行查询以定向要导出的数据库中的数据。
   * **[!UICONTROL Data extraction (file)]**&#x200B;活动：将数据提取到文件中。
   * **[!UICONTROL JavaScript code]**&#x200B;活动：加密要提取的数据。
   * **[!UICONTROL File transfer]**&#x200B;活动：将数据发送到外部源（在此示例中为SFTP服务器）。

1. 配置&#x200B;**[!UICONTROL Query]**&#x200B;活动以定位数据库中的所需数据。 请参阅[Campaign v8文档](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=zh-Hans){target="_blank"}。

1. 打开&#x200B;**[!UICONTROL Data extraction (file)]**&#x200B;活动，然后根据需要进行配置。 有关如何配置活动的全局概念，请参阅[Campaign v8文档](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=zh-Hans){target="_blank"}。

   ![](assets/gpg-data-extraction.png)

1. 打开&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动，然后复制并粘贴以下命令以加密要提取的数据。

   >[!IMPORTANT]
   >
   >请确保将命令中的&#x200B;**指纹**&#x200B;值替换为控制面板上安装的公钥的指纹。

   ```
   var cmd='gpg ';
   cmd += ' --trust-model always';
   cmd += ' --batch --yes';
   cmd += ' --recipient fingerprint';
   cmd += ' --encrypt --output ' + vars.filename + '.gpg ' + vars.filename;
   execCommand(cmd,true);
   vars.filename=vars.filename + '.gpg'
   ```

   ![](assets/gpg-script.png)

1. 打开&#x200B;**[!UICONTROL File transfer]**&#x200B;活动，然后指定要将文件发送到的SFTP服务器。 有关如何配置活动的全局概念，请参阅[Campaign v8文档](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=zh-Hans){target="_blank"}。

   ![](assets/gpg-file-transfer.png)

1. 您现在可以运行工作流。 执行查询后，查询的数据目标将导出到SFTP服务器中，并转换为加密的.gpg文件。

### 教程视频 {#video-encrypt}

本视频说明如何使用GPG密钥加密数据。

>[!VIDEO](https://video.tv.adobe.com/v/41331?captions=chi_hans&quality=12)

## 导入前解压缩或解密文件 {#unzipping-or-decrypting-a-file-before-processing}

Adobe Campaign允许您导入压缩或加密文件。 在[数据加载（文件）](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=zh-Hans){target="_blank"})活动中读取这些文件之前，您可以定义一个预处理来解压缩或解密文件。

>[!IMPORTANT]
>
>不能解压缩大于4Gb的压缩文件。

然后，您可以在工作流中使用所需的预处理命令：

1. 在您的工作流中添加和配置&#x200B;**[!UICONTROL File transfer]**&#x200B;活动。
1. 添加&#x200B;**[!UICONTROL Data loading (file)]**&#x200B;活动并定义文件格式。
1. 勾选 **[!UICONTROL Pre-process the file]** 选项。
1. Select要应用的预处理命令。
1. 添加其他活动以管理来自文件的数据。
1. 保存并执行工作流。

以下用例中将显示一个示例。

**相关主题：**

* [数据加载（文件）活动](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=zh-Hans){target="_blank"}。
* [导出前压缩或加密文件](#zipping-or-encrypting-a-file)

### 用例：导入使用控制面板生成的密钥加密的数据 {#use-case-gpg-decrypt}

在此使用案例中，我们将构建一个工作流，以使用在控制面板中生成的密钥导入已在外部系统中加密的数据。

![](assets/how-to-video.png) [通过观看视频了解此功能](#video-decrypt)

执行此用例的步骤如下：

1. 使用控制面板生成密钥对（公共/私有）。 [控制面板文档](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hans#decrypting-data)中提供了详细步骤。

   * 公共密钥将与外部系统共享，外部系统将使用它来加密要发送到Campaign的数据。
   * Campaign将使用私钥对传入的加密数据进行解密。

   ![](assets/gpg_generate.png)

1. 在外部系统中，使用从控制面板下载的公共密钥加密要导入Campaign的数据。

1. 在Campaign中，构建一个工作流以导入加密数据，并使用已通过控制面板安装的私钥对其进行解密。 为此，我们将构建一个工作流，如下所示：

   ![](assets/gpg_import_workflow.png)

   * **[!UICONTROL File transfer]**&#x200B;活动：将文件从外部源传输到Campaign。 在本例中，我们要从SFTP服务器传输文件。
   * **[!UICONTROL Data loading (file)]**&#x200B;活动：将数据从文件加载到数据库中，并使用控制面板中生成的私钥将其解密。

1. 打开&#x200B;**[!UICONTROL File transfer]**&#x200B;活动，然后指定要从中导入加密的.gpg文件的外部帐户。

   ![](assets/gpg_key_transfer.png)

   有关如何配置活动的全局概念，请参阅[Campaign v8文档](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=zh-Hans){target="_blank"}。


1. 打开&#x200B;**[!UICONTROL Data loading (file)]**&#x200B;活动，然后根据需要进行配置。 有关如何配置活动的全局概念，请参阅[Campaign v8文档](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=zh-Hans){target="_blank"}。

   为活动添加预处理阶段，以便解密传入数据。 为此，请选择&#x200B;**[!UICONTROL Pre-process the file]**&#x200B;选项，然后从&#x200B;**[!UICONTROL Command]**&#x200B;下拉列表中选择&#x200B;**[!UICONTROL Decrypt]**：

   ![](assets/gpg_load.png)

   >[!NOTE]
   >
   >如果需要对可用命令进行更改，您可以联系[Adobe客户关怀](https://helpx.adobe.com/cn/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html)以调整preProcessCommand设置。

1. 单击&#x200B;**[!UICONTROL OK]**&#x200B;以确认活动配置。

1. 您现在可以运行工作流。 执行后，您可以在工作流日志中签入是否已执行解密，以及是否已导入文件中的数据。

   ![](assets/gpg_run.png)

### 教程视频 {#video-decrypt}

本视频说明如何使用GPG密钥解密数据。

>[!VIDEO](https://video.tv.adobe.com/v/41362?captions=chi_hans&quality=12)
