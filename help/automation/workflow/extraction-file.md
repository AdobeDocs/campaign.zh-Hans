---
product: campaign
title: 数据提取（文件）
description: 了解有关数据提取（文件）工作流活动的更多信息
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8510e879-2862-491f-bc52-ca8f56105932
TQID: 'https://experienceleague.adobe.com/ZTuore2mgh5eLsp9YNJJ2Gzh2Np3KAPz57E-LEMGZU4'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '450'
ht-degree: 1%
---
# 数据提取（文件）{#extraction-file}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何命名输出文件、选择数据并使用聚合函数添加列，以及添加后处理以压缩或加密文件，以便您可以从外部文件的工作流表中提取数据。

>[!ENDSHADEBOX]

您可以使用&#x200B;**[!UICONTROL Data extraction (file)]**&#x200B;活动从外部文件的工作流表中提取数据。

>[!CAUTION]
>
>此活动必须始终具有包含要提取的数据的集客过渡。

要配置数据提取，请应用以下步骤：

1. 指定输出文件的名称：此名称可以包含变量，这些变量通过字段右侧的个性化按钮插入。
1. 单击&#x200B;**[!UICONTROL Edit the file format...]**&#x200B;以选择要提取的数据。

   ![从“编辑文件格式”链接打开了“提取文件格式”窗口的数据提取（文件）活动。](assets/s_advuser_extract_file_param.png)

   **[!UICONTROL Handle groupings (GROUP BY + HAVING)]**&#x200B;选项添加了一个额外的步骤来筛选聚合的最终结果，例如对给定采购订单类型、已订购超过10次的客户等。

1. 如有必要，可以向输出文件添加新列，例如计算或处理结果。 为此，请单击&#x200B;**[!UICONTROL Add]**&#x200B;图标。

   ![提取文件格式窗口，“输出”列列表右侧突出显示“添加”图标。](assets/s_advuser_extract_file_add_col.png)

   在其他行中，单击&#x200B;**[!UICONTROL Edit expression]**&#x200B;图标以定义新列的内容。

   ![在“创建日期”列上显示“编辑表达式”图标的输出列列表。](assets/s_advuser_extract_file_add_exp.png)

   然后，您将访问选择窗口。 单击&#x200B;**[!UICONTROL Advanced selection]**&#x200B;选择要应用于数据的进程。

   ![用于选择窗口列表收件人字段的字段，其中高级选择按钮突出显示。](assets/s_advuser_extract_file_advanced_selection.png)

   从列表中选择所需的公式。

   ![公式类型窗口，其中对聚合函数选择了Process，并选择了Maximum value选项。](assets/s_advuser_extract_file_agregate_values.png)

您可以定义在数据提取期间执行的后处理，从而允许您压缩或加密文件。 为此，必须在活动的&#x200B;**[!UICONTROL Script]**&#x200B;选项卡中添加所需的命令。

![用于添加后处理命令的数据提取（文件）活动，该活动高亮显示了“脚本”选项卡。](assets/postprocessing_dataextraction.png)

## 集合函数列表 {#list-of-aggregate-functions}

以下是可用集合函数的列表：

* **[!UICONTROL Count]**&#x200B;以计算要聚合的字段的所有非空值，包括（聚合字段的）重复值，

  **[!UICONTROL Distinct]**&#x200B;以计算要聚合的字段的不同值和非null值的总数（在计算之前将排除重复值），

* **[!UICONTROL Sum]**&#x200B;计算数值字段的值的总和，
* **[!UICONTROL Minimum value]**&#x200B;计算字段的最小值（数字或其他），
* **[!UICONTROL Maximum value]**&#x200B;计算字段的最大值（数字或其他），
* **[!UICONTROL Average]**&#x200B;计算数值字段值的平均值。
