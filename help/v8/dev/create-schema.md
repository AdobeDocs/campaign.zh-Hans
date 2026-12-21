---
title: 在Campaign中创建新架构
description: 了解如何在营销活动中创建新架构
feature: Schema Extension, Configuration
role: Developer
level: Intermediate, Experienced
exl-id: 796af848-b537-4b8d-a601-fe0628a1fc83
TQID: 'https://experienceleague.adobe.com/Dg-EjmzC6bY4nnsIWmEe-XE4xdWxukCbIfNBxXooGVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '557'
ht-degree: 0%
---
# 创建新架构 {#create-new-schema}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何打开“数据架构”节点，在“编辑”、“预览”和“文档”选项卡中查看架构，并为新表创建架构，以便通过更新数据库结构生成相应的表。

>[!ENDSHADEBOX]

要编辑、创建和配置架构，请单击Adobe Campaign客户端控制台的&#x200B;**[!UICONTROL Administration > Configuration > Data schemas]**&#x200B;节点。

>[!NOTE]
>
>内置数据架构只能由Adobe Campaign控制台的管理员删除。

![浏览器树，其中的“管理”、“配置”和“数据架构”节点突出显示。](assets/schema_navtree.png)

**[!UICONTROL Edit]**&#x200B;选项卡显示架构的XML内容：

![Source架构编辑器，“编辑”选项卡，显示“名称”和“标签”字段以及架构XML内容。](assets/schema_edition.png)

>[!NOTE]
>
>通过“名称”编辑控件，可输入由名称和命名空间组成的架构键。 架构的根元素的“名称”和“命名空间”属性会在架构的XML编辑区域中自动更新。 请注意，某些命名空间仅是内部命名空间。 [了解详情](schemas.md#reserved-namespaces)

**[!UICONTROL Preview]**&#x200B;选项卡自动生成扩展架构：

![Source架构编辑器，“预览”选项卡，显示生成的扩展架构XML。](assets/schema_edition2.png)

>[!NOTE]
>
>保存源架构后，将自动启动扩展架构的生成。

如果需要检查架构的完整结构，可以使用&#x200B;**[!UICONTROL Preview]**&#x200B;选项卡。 如果架构已扩展，则随后您将能够可视化其所有扩展。 作为补充，**[!UICONTROL Documentation]**&#x200B;选项卡显示所有架构属性和元素及其属性（SQL字段、类型/长度、标签、说明）。 **[!UICONTROL Documentation]**&#x200B;选项卡仅适用于生成的架构。

## 用例：创建合同表 {#example--creating-a-contract-table}

在以下示例中，您为数据库中的&#x200B;**合同**&#x200B;创建新表。 此表允许您存储每个合同的持有者和共同持有者的名字和姓氏以及电子邮件地址。

为此，您需要创建表的模式并更新数据库结构以生成相应的表。 下面列出了详细步骤。

1. 编辑Adobe Campaign树的&#x200B;**[!UICONTROL Administration > Configuration > Data schemas]**&#x200B;节点，然后单击&#x200B;**[!UICONTROL New]**。
1. 选择&#x200B;**[!UICONTROL Create a new table in the data template]**&#x200B;选项并单击&#x200B;**[!UICONTROL Next]** 。

   ![数据架构向导的架构类型页，其中选定了“在数据模板中创建新表”。](assets/create_new_schema.png)

1. 指定表的名称和命名空间。

   ![已填写命名空间cus、名称协定、标签、标签（单数）和说明的架构参数页。](assets/create_new_param.png)

   >[!NOTE]
   >
   >默认情况下，用户创建的架构存储在“cus”命名空间中。 有关详细信息，请参阅[架构标识](extend-schema.md)。

1. 创建表的内容。 我们建议使用专用助手以确保不缺少设置。 为此，请单击&#x200B;**[!UICONTROL Insert]**&#x200B;按钮并选择要添加的设置类型。

   ![在“插入”菜单打开的情况下编辑架构页，显示诸如String和Integer之类的属性类型。](assets/create_new_content.png)

1. 定义合同表的设置。

   作为最佳实践，可通过添加`dataSource="nms:extAccount:ffda"`属性在云数据库中创建表。 默认情况下，创建新表时会添加此属性。

   ```xml
   <srcSchema created="YYYY-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" lastModified="YYYY-MM-DD HH:MM:SS.TZ"
           mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

   添加合同枚举的类型。

   ```xml
   <srcSchema created="AA-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png" label="Contracts" labelSingular="Contract" AA-MM-DD HH:MM:SS.TZ"mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <enumeration basetype="byte" name="typeContract">
         <value label="Home" name="home" value="0"/>
         <value label="Car" name="car" value="1"/>
         <value label="Health" name="health" value="2"/>
         <value label="Pension fund" name="pension fund" value="2"/>
      </enumeration>
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

1. 保存架构并单击&#x200B;**[!UICONTROL Structure]**&#x200B;选项卡以生成结构：

   ![合同架构的结构选项卡列出所有者、共同所有者、合同编号和订阅日期属性。](assets/configuration_structure.png)

1. 更新数据库结构以创建将链接架构的表。 有关详细信息，请参阅[更新数据库结构](update-database-structure.md)。
