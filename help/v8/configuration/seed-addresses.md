---
product: campaign
title: 种子地址
description: 种子地址
role: Developer
feature: Seed Address
version: Campaign v8, Campaign Classic v7
level: Intermediate, Experienced
exl-id: a16103bf-0498-4f59-ad96-8bfdeea26577
TQID: 'https://experienceleague.adobe.com/xEP-TmMNJ0On70jE2PdjywSXeXw5oF0LVeCDiA7nKB8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: f852274f-9e3d-5d58-ae48-3ec2fd81baf0
    internal-label: Seed Address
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '350'
ht-degree: 5%
---
# 种子地址{#seed-addresses}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何扩展nms:seedMember架构并修改seedMember表单，以便在种子地址中引用自定义收件人表的字段。

>[!ENDSHADEBOX]

如果收件人表是自定义表，则需要其他配置。 必须扩展&#x200B;**[!UICONTROL nms:seedMember]**&#x200B;架构。 向种子地址添加了一个附加选项卡，用于定义适当的字段，如下所示：

![](assets/s_ncs_user_seedlist_new_tab.png)

有关使用种子地址的详细信息，请参阅[此部分](../audiences/test-profiles.md)。

## 实施 {#implementation}

现成可用的&#x200B;**nms:seedMember**&#x200B;架构和链接表单经过扩展，可用于客户配置，以引用所有必需的字段。 架构定义包含详细说明其配置模式的注释。

收件人表扩展模式的定义：

```
<srcSchema label="Person" name="person" namespace="cus">
  <element autopk="true" label="Person" name="person">
      <attribute label="LastName" name="lastname" type="string"/>
      <attribute label="FirstName" name="firstname" type="string"/>
    <element label="Address" name="address">
      <attribute label="Email" name="addrEnv" type="string"/>
    </element>
    <attribute label="Code Offer" name="codeOffer" type="string"/>
  </element>
</srcSchema>
```

应用以下步骤：

1. 创建&#x200B;**nms:seedMember**&#x200B;架构的扩展。 有关详细信息，请参阅[扩展架构](../dev/extend-schema.md)。
1. 在此新扩展中，使用以下参数在&#x200B;**[!UICONTROL seedMember]**&#x200B;的根添加新元素：

   ```
   name="custom_customNamespace_customSchema"
   ```

   此元素必须包含导出营销活动所需的字段。 这些字段应与外部架构中对应的字段具有相同的名称。 例如，如果架构为&#x200B;**[!UICONTROL cus:person]**，则应按如下方式扩展&#x200B;**[!UICONTROL nms:seedMember]**&#x200B;架构：

   ```
     <srcSchema extendedSchema="nms:seedMember" label="Seed addresses" labelSingular="Seed address" name="seedMember" namespace="cus">
     <element name="common">
       <element name="custom_cus_person">
         <attribute name="lastname" template="cus:person:person/@lastname"/>
         <attribute name="firstname" template="cus:person:person/@firstname"/>
         <attribute name="email" sqlname="myEmailField" template="cus:person:person/address/@addrEnv" xml="false"/>
       </element>
     </element>
     <element name="seedMember">
      <element aggregate="cus:seedMember:common"/>
     </element>
   </srcSchema>
   ```

   >[!NOTE]
   >
   >**nms:seedMember**&#x200B;架构的扩展必须符合Adobe Campaign中营销活动和投放的结构。

   >[!IMPORTANT]
   >
   >
   >    
   >    
   >    * 在扩展期间，必须为“email”字段指定&#x200B;**SQL名称(@sqlname)**。 SQL名称必须与为收件人架构保留的“sEmail”不同。
   >    * 必须使用扩展&#x200B;**nms:seedMember**&#x200B;时创建的架构更新数据库结构。
   >    * 在&#x200B;**nms:seedMember**&#x200B;扩展中，包含电子邮件地址的字段必须将&#x200B;**name=&quot;email&quot;**&#x200B;作为属性。 SQL名称必须与已用于收件人架构的“sEmail”不同。 此属性必须立即在&#x200B;**`<element name="custom_cus_person" />`**&#x200B;元素下声明。
   >    
   >

1. 相应地修改&#x200B;**[!UICONTROL seedMember]**&#x200B;表单以在&#x200B;**[!UICONTROL Seed addresses]**&#x200B;窗口中定义新的“内部收件人”选项卡。 有关详细信息，请参见[此页面](../dev/forms.md)。

   ```
   <container colcount="2" label="Internal recipient" name="internal"
                xpath="custom_cus_person">
       <input colspan="2" editable="true" nolabel="true" type="treeEdit">
         <container label="Recipient (cus:person)">
           <input xpath="@last name"/>
           <input xpath="@first name"/>
           <input xpath="@email"/>
         </container>
       </input>
     </container>
   ```

如果未输入种子地址的所有属性，则Adobe Campaign会自动替换用户档案：在个性化过程中，将使用现有用户档案中的数据自动输入这些属性。
