---
title: 扩展Campaign模式
description: 了解如何扩展Campaign模式
feature: Schema Extension, Data Model
role: Developer
level: Intermediate, Experienced
exl-id: e4dcb228-0683-437a-88cd-bd7ed33da921
TQID: 'https://experienceleague.adobe.com/KxMO1S6yuFZUJAUIeSaF-J-s-SBLoODGWcOxImPONg0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---
# 扩展模式{#extend-schemas}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何创建扩展模式、更新数据库结构和调整输入表单，以便您可以自定义Campaign数据模型以满足实施的需求。

>[!ENDSHADEBOX]

作为技术用户，您可以自定义Campaign数据模型以满足实施的需求：将元素添加到现有架构、修改架构中的元素或删除元素。

自定义Campaign数据模型的关键步骤包括：

1. 创建扩展架构
1. 更新Campaign数据库
1. 调整输入表单

>[!CAUTION]
>不得直接修改内置架构。 如果您需要调整内置模式，则必须对其进行扩展。

要更好地了解Campaign内置表及其交互，请参阅[开始使用Campaign数据模型](datamodel.md)。 在[在Campaign](create-schema.md)中创建新架构时，另请参阅建议。

要扩展架构，请执行以下步骤：

1. 在资源管理器中导航到&#x200B;**[!UICONTROL Administration > Configuration > Data schemas]**&#x200B;文件夹。
1. 单击“**新建**”按钮并选择&#x200B;**[!UICONTROL Extend the data in a table using an extension schema]**。

   ![架构类型步骤，使用选定的扩展架构扩展表中的数据](assets/extend-schema-option.png)

1. 标识要扩展的内置模式并将其选定。

   ![已根据收件人筛选Source架构选择对话框，已选择收件人(nms)](assets/extend-schema-select.png)

   按照惯例，将扩展模式命名为与内置模式相同的名称，并使用自定义命名空间。  请注意，某些命名空间仅是内部命名空间。 [了解详情](schemas.md#reserved-namespaces)

   具有命名空间cus、名称收件人和标签收件人的扩展架构的![架构参数步骤](assets/extend-schema-validate.png)

1. 在架构编辑器中，使用上下文菜单添加所需的元素并保存。

   ![在Attribute上打开“插入”菜单的架构编辑器，列出字符串、布尔值、整数、日期和其他类型](assets/extend-schema-edit.png)

   在以下示例中，我们添加了&#x200B;**MembershipYear**&#x200B;属性，为姓氏设置了长度限制（此限制将覆盖默认长度限制），并从内置架构中删除了出生日期。

   ![扩展架构XML添加MembershipYear、50个字符的lastName长度并删除birthDate](assets/extend-schema-sample.png)

   ```xml
   <srcSchema created="YYYY-MM-DD" desc="Recipient table" extendedSchema="nms:recipient"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient" lastModified="YYYY-MM-DD"
           mappingType="sql" name="recipient" namespace="cus" xtkschema="xtk:srcSchema">
    <element desc="Recipient table" img="nms:recipient.png" label="Recipients" labelSingular="Recipient" name="recipient">
       <attribute label="Member since" name="MembershipYear" type="long"/>
       <attribute length="50" name="lastName"/>
       <attribute _operation="delete" name="birthDate"/>
   </element>
   </srcSchema>
   ```

1. 断开连接并重新连接到Campaign，以检查&#x200B;**[!UICONTROL Structure]**&#x200B;选项卡中的架构结构更新。

   cus:recipient架构列表字段的![结构选项卡，包括自字段](assets/extend-schema-structure.png)以来的新成员

1. 更新数据库结构以应用更改。 [了解详情](update-database-structure.md)

1. 在数据库中实施更改后，您可以调整收件人输入表单以使更改可见。 [了解详情](forms.md)
