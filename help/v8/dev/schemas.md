---
title: 使用Campaign模式
description: 架构入门
feature: Schema Extension, Configuration, Data Model
role: Developer
level: Intermediate, Experienced
exl-id: 87af72fe-6c84-4d9a-afed-015900890cce
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/6mA-RBg1EohscNSZkxXng-e3ya4ePoAG66meI1zRVwE'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1410'
ht-degree: 5%
---
# 使用架构{#gs-ac-schemas}

>[!BEGINSHADEBOX]

**在此页上：**&#x200B;了解如何标识方案、定义枚举、键、属性和链接以及更新数据库结构，以便您可以定义数据对象如何与基础数据库表绑定。

>[!ENDSHADEBOX]

应用中所承载数据的物理和逻辑结构以 XML 格式进行描述。 它遵循Adobe Campaign特有的语法，称为&#x200B;**架构**。

架构是与数据库表关联的XML文档。 它定义数据结构并描述表的SQL定义：

* 表的名称
* 字段
* 与其他表的链接

它还描述了用于存储数据的XML结构：

* 元素和属性
* 元素层次结构
* 元素和属性类型
* 默认值
* 标签、描述和其他属性。

使用架构可在数据库中定义实体。 每个实体都有一个架构。

Adobe Campaign使用数据架构来：

* 定义应用程序内的数据对象如何与底层数据库表的联系起来。
* 定义 Campaign 应用程序中不同数据对象之间的链接。
* 定义并描述每个对象中包含的个别字段。

要更好地了解Campaign内置表及其交互，请参阅[开始使用Campaign数据模型](datamodel.md)。

>[!CAUTION]
>
>某些内置Campaign架构在云数据库上具有关联的架构。 这些架构由&#x200B;**Xxl**&#x200B;命名空间标识，不得修改或扩展。

## 架构的语法 {#syntax-of-schemas}

架构的根元素为&#x200B;**`<srcschema>`**。 它包含&#x200B;**`<element>`**&#x200B;和&#x200B;**`<attribute>`**&#x200B;子元素。

第一个&#x200B;**`<element>`**&#x200B;子元素与实体的根一致。

```xml
<srcSchema name="recipient" namespace="cus">
  <element name="recipient">  
    <attribute name="lastName"/>
    <attribute name="email"/>
    <element name="location">
      <attribute name="city"/>
   </element>
  </element>
</srcSchema>
```

>[!NOTE]
>
>实体的根元素与架构具有相同的名称。

![架构定义了收件人数据的XML结构；实体是跟随它的特定记录。](assets/schema_and_entity.png)

**`<element>`**&#x200B;标记定义实体元素的名称。 架构的&#x200B;**`<attribute>`**&#x200B;标记定义&#x200B;**`<element>`**&#x200B;标记中已链接到的属性的名称。

## 架构的标识 {#identification-of-a-schema}

数据架构由其名称和命名空间来标识。

命名空间允许您按感兴趣的区域对一组架构进行分组。 例如，**cus**&#x200B;命名空间用于特定于客户的配置（**客户**）。

>[!CAUTION]
>
>作为标准，命名空间的名称必须简洁，并且根据XML命名规则只能包含授权字符。
>
>标识符不能以数字字符开头。

## 保留的命名空间 {#reserved-namespaces}

某些命名空间是保留空间，用于描述Adobe Campaign应用程序操作所需的系统实体。 不得使用下列命名空间&#x200B;**来标识任何大写/小写组合的新架构：**

* **xxl**：保留给云数据库架构
* **xtk**：保留给平台系统数据
* **nl**：保留给应用程序的总体使用
* **nms**：保留给投放（收件人、投放、跟踪等）
* **ncm**：保留给内容管理
* **temp**：保留给临时架构
* **crm**：保留给CRM连接器集成

架构的标识键是使用命名空间和用冒号分隔的名称构建的字符串；例如： **nms:recipient**。

## 创建或扩展Campaign模式 {#create-or-extend-schemas}

要将字段或其他元素添加到Campaign中的某个核心数据架构(如收件人表(nms:recipient)，您必须扩展该架构。

有关详细信息，请参阅[扩展架构](extend-schema.md)。

要添加Adobe Campaign中不存在的全新类型数据（例如合同表），您可以直接创建自定义架构。

有关详细信息，请参阅[创建新架构](create-schema.md)。

![数据架构创建向导，架构类型步骤，突出显示了“新建表”和“架构扩展”选项。](assets/schemaextension_1.png)


创建或扩展要在其中工作的架构后，最佳做法是按照下面显示的XML内容元素顺序来定义其XML内容元素。

## 明细列表 {#enumerations}

枚举先于架构的主元素之前定义。 它们允许您在列表中显示值，以限制用户对给定字段的选择。

示例：

```xml
<enumeration basetype="byte" name="exTransactionTypeEnum" default="store">
<value label="Website" name="web" value="0"/>
<value label="Call Center" name="phone" value="1"/>
<value label="In Store" name="store" value="2"/>
</enumeration>
```

在定义字段时，您可以使用此枚举，如下所示：

```xml
<attribute desc="Type of Transaction" label="Transaction Type" name="transactionType" 
type="string" enum="exTransactionTypeEnum"/>
```

>[!NOTE]
>
>您还可以使用用户管理的枚举（通常在&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]**&#x200B;下）来指定给定字段的值。 这些实际上是全局枚举，如果您可以在所使用的特定架构之外使用枚举，则最好选择它们。

<!--
## Index {#index} 

In the context of a [FDA Snowflake deployment](../architecture/fda-deployment.md), you need to declare indexes. Indexes are the first elements declared in the main element of the schema. 

They can be unique or not, and reference one or more fields.

Examples:

```
<dbindex name="email" unique="true">
  <keyfield xpath="@email"/>
</dbindex>
```

```
<dbindex name="lastNameAndZip">
  <keyfield xpath="@lastName"/>
  <keyfield xpath="location/@zipCode"/>
</dbindex>
```

The **xpath** attribute points to the field in your schema that you wish to index.

>[!IMPORTANT]
>
>It is important to remember that the SQL query read performance gains provided by indexes also come with a performance hit on writing records. The indexes should therefore be used with precaution.

For more on indexes, refer to the [Indexed fields](database-mapping.md#indexed-fields) section.

-->

## 键 {#keys}

每个表必须至少有一个键，通常使用设置为&#x200B;**true**&#x200B;的&#x200B;**autopk**&#x200B;属性在架构的主元素中自动建立该键。

此外，在[企业(FFDA)部署](../architecture/enterprise-deployment.md)的上下文中，使用&#x200B;**@autouuid**&#x200B;并将其设置为&#x200B;**true**。

也可使用&#x200B;**internal**&#x200B;属性定义主键。

示例：

```xml
<key name="householdId" internal="true">
  <keyfield xpath="@householdId"/>
</key>
```

在此示例中，我们指定自己的“householdId”主键，而不是让&#x200B;**@autopk**&#x200B;或&#x200B;**@autouuid**&#x200B;属性创建一个名为“id”的默认主键。

>[!CAUTION]
>
>创建新架构或在架构扩展期间，您需要为整个架构保留相同的主键序列值(@pkSequence)。

了解有关[Campaign数据库映射](database-mapping.md)中密钥的更多信息。

## 属性（字段） {#attributes--fields-}

属性允许您定义组成数据对象的字段。 您可以使用架构版工具栏中的&#x200B;**[!UICONTROL Insert]**&#x200B;按钮，将空属性模板拖放到光标所在的XML中。 请参阅[在Campaign](create-schema.md)中创建新架构以了解详情。

![打开“插入”菜单编辑架构步骤以添加String、Boolean、Integer或Date等属性。](assets/schemaextension_2.png)

[Campaign Classic v7文档](https://experienceleague.adobe.com/docs/campaign-classic/using/configuring-campaign-classic/schema-reference/elements-attributes/attribute.html?lang=zh-Hans#content-model){target="_blank"}的`<attribute>`元素部分中提供了属性的完整列表。 以下是一些更常用的属性： **@advanced**、**@dataPolicy**、**@default**、**@desc**、**@enum**、**@expr**、**@label**、**@length**、**@name**、**@notNull**、**@required**、**@ref**、**@xml**、**@type**。

有关每个属性的更多信息，请参阅[Campaign Classic v7文档](https://experienceleague.adobe.com/docs/campaign-classic/using/configuring-campaign-classic/schema-reference/elements-attributes/schema-introduction.html?lang=zh-Hans#configuring-campaign-classic){target="_blank"}中的属性说明。

### 示例 {#examples}

定义默认值的示例：

```xml
<attribute name="transactionDate" label="Transaction Date" type="datetime" default="GetDate()"/>
```

将公共属性用作标记为必填字段的模板的示例：

```xml
<attribute name="mobile" label="Mobile" template="nms:common:phone" required="true" />
```

使用&#x200B;**@advanced**&#x200B;属性隐藏的计算字段示例：

```xml
<attribute name="domain" label="Email domain" desc="Domain of recipient email address" expr="GetEmailDomain([@email])" advanced="true" />
```

XML字段的示例也存储在SQL字段中，该字段具有&#x200B;**@dataPolicy**&#x200B;属性。

```xml
<attribute name="secondaryEmail" label="Secondary email address" length="100" xml="true" sql="true" dataPolicy="email" />
```

>[!CAUTION]
>
>尽管大多数属性根据1-1基数与数据库的物理字段相关联，但XML字段或计算字段并非如此。\
>XML字段存储在表的备注字段(“mData”)中。\
>但是，计算字段是在每次启动查询时动态创建的，因此它仅存在于应用层中。

## 链接 {#links}

链接是架构主元素的最后几个元素之一。 它们定义实例中所有不同的架构如何相互关联。

在包含链接到的表的&#x200B;**外键**&#x200B;的架构中声明链接。

基数有三种类型：1-1、1-N和N-N。默认使用1-N类型。

### 示例 {#examples-1}

收件人表（现成模式）和自定义事务表之间的1-N链接示例：

```xml
<element label="Recipient" name="lnkRecipient" revLink="lnkTransactions" target="nms:recipient" type="link"/>
```

自定义模式“Car”（位于“cus”命名空间中）和收件人表之间的1-1链接示例：

```xml
<element label="Car" name="lnkCar" revCardinality="single" revLink="recipient" target="cus:car" type="link"/>
```

收件人表和地址表之间的外部联接示例，该表基于电子邮件地址而不是主键：

```xml
<element name="emailInfo" label="Email Info" revLink="recipient" target="nms:address" type="link" externalJoin="true">
  <join xpath-dst="@address" xpath-src="@email"/>
</element>
```

此处，“xpath-dst”对应于目标架构中的主键，“xpath-src”对应于源架构中的外键。

## 审核记录 {#audit-trail}

架构底部可能想要包含一个有用元素，即跟踪元素（审核跟踪）。

使用下面的示例包含与创建日期、创建数据的用户、日期和表格中所有数据的上次修改的作者相关的字段：

```xml
<element aggregate="xtk:common:auditTrail" name="auditTrail"/>
```

## 更新数据库结构 {#updating-the-database-structure}

完成并保存更改后，任何可能影响SQL结构的更改都需要应用到数据库。 为此，请使用数据库更新助手。

![工具，控制台中的“高级”菜单，已选择“更新”数据库结构以应用架构更改。](assets/schemaextension_3.png)

有关详细信息，请参阅[更新数据库结构](update-database-structure.md)。

>[!NOTE]
>
>当修改不会影响数据库结构时，只需重新生成模式即可。 为此，请选择要更新的架构，右键单击并选择&#x200B;**[!UICONTROL Actions > Regenerate selected schemas...]**。
