---
product: campaign
title: 向操作员发送个性化提醒
description: 了解如何向运营商发送个性化提醒
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '508'
ht-degree: 1%
---
# 向操作员发送个性化提醒{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将查询群体保存到实例变量中，测试群体计数，并设置警报活动，以便在发送给操作员的警报中包含目标群体的字段。

>[!ENDSHADEBOX]

在本例中，我们希望向操作员发送警报，该警报将包含打开了新闻稿但未单击新闻稿所包含链接的用户档案名称。

用户档案的名字和姓氏字段链接到&#x200B;**[!UICONTROL Recipients]**&#x200B;定向维度，而&#x200B;**[!UICONTROL Alert]**&#x200B;活动链接到&#x200B;**[!UICONTROL Operator]**&#x200B;定向维度。 因此，两个定向维度之间没有可用的字段来执行协调，检索名字和姓氏字段并在警报活动中显示它们。

该过程将构建一个工作流，如下所示：

1. 使用&#x200B;**[!UICONTROL Query]**&#x200B;活动来定位数据。
1. 将&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动添加到工作流中，以将查询的填充保存到实例变量。
1. 使用&#x200B;**[!UICONTROL Test]**&#x200B;活动检查群体计数。
1. 根据&#x200B;**[!UICONTROL Test]**&#x200B;活动结果，使用&#x200B;**[!UICONTROL Alert]**&#x200B;活动向操作员发送警报。

![包含查询、JavaScript代码和测试活动的工作流；True分支导致Alert活动，False到End 2。](assets/uc_operator_1.png)

## 将群体保存到实例变量 {#saving-the-population-to-the-instance-variable}

将以下代码添加到&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动中。

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

确保Javascript代码与您的工作流信息相对应：

* **[!UICONTROL queryDef schema]**&#x200B;标记应该与查询活动中使用的定向维度的名称相对应。
* **[!UICONTROL node expr]**&#x200B;标记应该与要检索的字段的名称相对应。

![包含queryDef架构temp :query以及高亮显示的target firstName和lastName节点的JavaScript代码脚本。](assets/uc_operator_3.png)

要检索这些信息，请执行以下步骤：

1. 右键单击&#x200B;**[!UICONTROL Query]**&#x200B;活动中的叫客过渡，然后选择&#x200B;**[!UICONTROL Display the target]**。

   ![右键单击显示选定目标的查询活动出站过渡的菜单。](assets/uc_operator_4.png)

1. 右键单击列表，然后选择&#x200B;**[!UICONTROL Configure list]**。

   ![打开了右键单击菜单并选定“配置”列表的目标列表的记录。](assets/uc_operator_5.png)

1. 查询定向维度和字段名称显示在列表中。

   ![配置列表列选项卡，显示高亮显示的查询临时根元素:query及其定向维度字段。](assets/uc_operator_6.png)

## 测试群体计数 {#testing-the-population-count}

将以下代码添加到&#x200B;**[!UICONTROL Test]**&#x200B;活动中以检查目标群体是否至少包含1个配置文件。

```
var.recCount>0
```

![使用条件vars.recCount>0和默认的False分支测试具有True条件分支的活动。](assets/uc_operator_7.png)

## 设置警报 {#setting-up-the-alert}

现在，群体已使用所需字段添加到实例变量中，您可以将这些信息添加到&#x200B;**[!UICONTROL Alert]**&#x200B;活动中。

为此，请将以下代码添加到&#x200B;**[!UICONTROL Source]**&#x200B;选项卡中：

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>**[!UICONTROL <%= item.target.recipient.@fieldName %>]**&#x200B;命令允许您添加通过&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活动保存到实例变量的字段之一。\
>您可以根据需要添加任意数量的字段，但前提是这些字段已插入JavaScript代码中。

![将警报活动分配给操作员，其消息循环显示已保存的项目以列出名字和姓氏。](assets/uc_operator_8.png)
