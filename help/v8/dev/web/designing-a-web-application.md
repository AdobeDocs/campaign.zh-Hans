---
product: campaign
title: 设计 Web 应用程序
description: 设计 Web 应用程序
feature: Web Apps
version: Campaign v8, Campaign Classic v7
exl-id: dcdf6afc-321e-4027-a350-fff6bbf22e71
TQID: 'https://experienceleague.adobe.com/8HdoOgOBgZgI3-Kxnn-I0kW5zyTSBfUtM0IoLGBvHag'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '379'
ht-degree: 3%
---
# 设计 Web 应用程序{#designing-a-web-application}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何使用“预览”子选项卡检查Web应用程序设计期间的错误、插入图表和表，以及识别概述类型和编辑表单类型Web应用程序。

>[!ENDSHADEBOX]

根据与[Web窗体](about-web-forms.md)相同的原则创建和管理Web应用程序。

>[!CAUTION]
>
>使用&#x200B;**[!UICONTROL Preview]**&#x200B;子选项卡检查Web应用程序设计期间的错误。 请注意，用于预览Web应用程序的配置文件测试需要位于&#x200B;**[!UICONTROL Web application agent]**&#x200B;运算符中包含&#x200B;**[!UICONTROL Access rights]**&#x200B;的文件夹中。 </br>在发布Web应用程序之前，更改不会向最终用户公开。

## 在Web应用程序中插入图表 {#inserting-charts-in-a-web-application}

可以在Web应用程序中包含图表。 要执行此操作，请使用任务栏中的图表下拉列表选择要插入的图表类型。

![页面编辑器工具栏图表下拉列表，其中列出了直方图、饼图、雷达、区域、曲线和Funnel。](assets/s_ncs_admin_webapps_bar_graph.png)

您还可以选择&#x200B;**[!UICONTROL Add a chart]**&#x200B;菜单。

![包含添加图表子菜单的页面上下文菜单，其中列出了直方图、饼图、雷达、区域、曲线和Funnel。](assets/s_ncs_admin_webapps_graph.png)

## 在Web应用程序中插入表 {#inserting-tables-in-a-web-application}

要添加表，请使用任务栏中的表下拉列表选择要使用的表类型。

![页面编辑器工具栏表下拉列表，列出透视表、具有组的列表和分发。](assets/s_ncs_admin_webapps_bar_table.png)

您还可以在下拉菜单中选择表类型。

![包含添加表子菜单的页面上下文菜单，该子菜单列出透视表、包含组的列表和分发。](assets/s_ncs_admin_webapps_table.png)

## 概览类型的Web应用程序 {#overview-type-web-applications}

Adobe Campaign界面使用许多Web应用程序来访问、管理收件人、投放、营销活动、库存等，并与之交互。

在界面中，它们以仅包含一个页面的功能板的形式显示。

现成的Web应用程序存储在&#x200B;**[!UICONTROL Administration > Configuration > Web applications]**&#x200B;节点中。

## 编辑表单类型的Web应用程序 {#edit-forms-type-web-applications}

外联网的编辑表单Web应用程序具有以下特征：

* 预载盒

  在大多数情况下，必须预加载要显示的数据。 由于访问这些表单的用户是经过识别的（通过访问控制），因此预加载不一定是加密的。

* 保存框
* 添加页面

  尽管“概述”类型的Web应用程序都具有单个页面，但编辑表单可以根据特定条件（测试、选择、连接的操作员的配置文件等）提供一系列页面。

