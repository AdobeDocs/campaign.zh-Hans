---
product: campaign
title: 跟踪 Web 应用程序访问
description: 跟踪 Web 应用程序访问
feature: Web Apps, Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 07bd36ce-c701-4998-974f-81fd4fac22a0
TQID: 'https://experienceleague.adobe.com/TtUrQKKVdMc4ZttsgFG9ly8hTCdqCnb3bMm2Tn3E6ww'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 3%
---
# 跟踪 Web 应用程序访问{#tracking-a-web-application}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用跟踪标记跟踪访问、识别流量源以及在使用数字内容编辑器设计的页面中插入标记，以便您可以定义多个导航路径并评估其成功与否。

>[!ENDSHADEBOX]

Adobe Campaign允许您通过插入跟踪标记来跟踪和测量Web应用程序页面上的访问次数。 此功能可用于所有Web应用程序类型（表单、网页等）。

因此，您可以定义多个导航路径并评估其成功与否。 然后，恢复的数据便可在每个应用程序的报表中使用。

此版本中的主要改进如下：

* 可以在同一页面上插入多个跟踪标记，以便简化导航路径定义（例如购买、订阅、返回等）。
* 在Web应用程序仪表板中查看不同页面的导航路径和跟踪标记。

  ![Web应用程序仪表板，带有跟踪标记部分，列出了转化路径和每个页面上的跟踪标记阶段](assets/trackers_1.png)

* 生成完整的跟踪报表。

  ![跟踪标记分析报表包含总访问次数、独特访客数、转化率、跳出率和访问图表](assets/trackers_5.png)

  主要指标如下：

  * **转化率**：显示导航路径所有步骤的人数。
  * **跳出率**：仅显示第一步的人数
  * **转换funnel**：每一步的丢失率。

  此外，**扇区**&#x200B;类型图表根据源显示群体。

## 识别流量源 {#identifying-the-traffic-source}

在访问Web应用程序时，可以使用两种不同的模式来识别访客的来源：

1. 发送特定投放以授予对Web应用程序页面的访问权限：在这种情况下，流量源为此投放，
1. 将Web应用程序关联到专用流量源：在这种情况下，它必须是外部“流量源”类型的投放。 可以从Web应用程序属性或目标映射中选择它。

   ![Web应用程序属性的高级参数对话框，流量源字段设置为Web投放](assets/trackers_6.png)

为了识别Web应用程序中的流量源，Adobe Campaign会依次查找以下信息：

1. 源投放标识符（如果存在）(nlId Cookie)，
1. Web应用程序属性中定义的外部投放的标识符（如果存在），
1. 目标映射中定义的外部投放的标识符（如果存在）。

>[!NOTE]
>
>只有在安装Campaign时已在部署向导中激活该选项的情况下，匿名跟踪才可用。

## 使用数字内容编辑器(DCE)设计的Web应用程序 {#web-applications-designed-with-digital-content-editor--dce-}

使用HTML内容编辑器 — **数字内容编辑器(DCE)**&#x200B;创建Web应用程序时 — 将从编辑器的&#x200B;**[!UICONTROL Properties]**&#x200B;选项卡插入跟踪标记。 有关数字内容编辑器(DCE)的更多信息，请参阅[Campaign HTML编辑器入门](about-campaign-html-editor.md)。

![DCE页面属性选项卡，其中为跟踪标记分配了目标，例如订阅、转化或更新](assets/trackers_2.png)

使用Web界面时，必须从页面属性插入跟踪标记。

![页面对话框的属性，跟踪标记选项卡，列出每个标记及其暂存和目标操作](assets/trackers_3.png)

通过&#x200B;**[!UICONTROL Display blocks]**&#x200B;图标，可查看为页面定义的跟踪标记数量。

![在Web编辑器中显示块图标，工具提示指示页面中的2个跟踪标记](assets/trackers_4.png)
