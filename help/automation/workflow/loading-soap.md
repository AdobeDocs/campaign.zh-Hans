---
product: campaign
title: 加载 (SOAP)
description: 加载 (SOAP)
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 21c42a36-9a50-49b8-8a07-b041ba8b2026
TQID: 'https://experienceleague.adobe.com/CBO5ddwOwsFclqdXq-ahz6ZMg0fXVc4L8vIruKz17j4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 3%
---
# 加载 (SOAP){#loading-soap}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何使用XML示例或WSDL，查看标识的列，并输入初始化、迭代和最终化脚本，以便在无法通过外部数据库中的FDA直接收集时收集数据。

>[!ENDSHADEBOX]

>[!CAUTION]
>
>仅当您安装了&#x200B;**FDA（联合数据访问）**&#x200B;模块时，**正在加载(SOAP)**&#x200B;活动才可用。 请核实您的许可协议。

如果无法在外部数据库中直接通过FDA收集数据，则除了&#x200B;**数据加载(RDBMS)**&#x200B;活动之外，还会使用&#x200B;**加载(SOAP)**&#x200B;活动。

操作如下：

1. 使用XML示例或WSDL之间的Select。

   以下示例来自消息中心模块的技术工作流。

   ![使用选定的示例XML、结果示例和初始化脚本加载(SOAP)活动。](assets/load_soap_002.png)

1. 对于XML示例，请选择一个示例文件。 对文件进行分析，建立结果实例。

   对于WSDL，输入匹配的访问URL，然后生成骨架代码。 所选服务和呼叫将自动更新并显示。

   ![使用选定的WSDL、访问URL字段和生成骨架代码链接的结果格式。](assets/soap_load_003.png)

1. Select **[!UICONTROL Click here to view and edit analysis results]**&#x200B;以指定每个已识别的列。

   ![文件格式窗口，其中列出了已识别的列，具有所选列的标签、数据类型和内部名称。](assets/soap_load_001.png)

   如果要更新示例，请选择&#x200B;**[!UICONTROL Re-analyze the example]**。

1. 您可以将行号用作标识符和/或指定SOAP调用返回多个元素。
1. 根据功能输入以下选项卡脚本：

   * **[!UICONTROL Initialization]**：建立SOAP连接。
   * **[!UICONTROL Iteration]**：执行对SOAP服务的调用。 此函数的返回必须是一个与示例或WSDL的说明兼容的XML对象。

     此选项卡的代码将由Adobe Campaign循环调用，直到返回空的XML对象。

   * **[!UICONTROL Finalization]**：关闭连接和/或释放在处理期间创建的其他资源。
