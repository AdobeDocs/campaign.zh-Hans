---
title: 在Adobe Campaign中使用筛选器
description: 了解如何在Campaign中过滤数据和保存过滤器
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 873578f6-6af9-4d0c-8df3-cce320fc6a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ZhEye69T-u--8tgV8ONBX9nRkdJFUSvx8RIKqq0bFsI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2431'
ht-degree: 1%
---
# 使用过滤器{#create-filters}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用预定义过滤器、快速过滤器和高级过滤器，以便您可以快速访问定义的子集、在特定字段上构建自定义过滤器，以及保存高级过滤器并与其他Campaign用户共享。

>[!ENDSHADEBOX]

数据过滤是将数据集缩小到仅符合特定条件的那些记录的过程。 然后，可将此子集用于目标操作（如更新或受众创建）或分析。

浏览Campaign时，数据会显示在列表中。 您可以应用内置筛选器以快速访问定义的子集，如隔离的地址、未定向的收件人或特定年龄范围或创建日期内的记录。

此外，您还可以创建自定义过滤器，保存它们以供将来使用，并与其他Campaign用户共享它们。

**动态应用筛选器**：每当数据更改时，都会自动更新筛选的结果。

>[!NOTE]
>
>用户界面配置设置在设备级别本地定义。 有时可能有必要清理此数据，尤其是在刷新数据时出现问题的情况下。 为此，请使用&#x200B;**[!UICONTROL File > Clear the local cache]**&#x200B;菜单。

Adobe Campaign中提供了以下类型的过滤器：

* [预定义过滤器](#predefined-filters)
* [快速过滤器](#quick-filters)
* [高级自定义过滤器](#advanced-filters)

## 预定义过滤器{#predefined-filters}

### 功能板中的预定义过滤器

默认情况下，Adobe Campaign会显示操作员有权读取的所有数据库记录。 您可以使用浏览器窗口上半部分中的可用选项筛选此数据。

![突出显示筛选区域的收件人仪表板：文件夹图标、快速搜索字段和排序列表](assets/filter_web_zone.png)

有多种方法可以过滤要显示的数据。 如有必要，这些组件可以一起使用。 浏览以下选项卡以了解有关筛选选项的更多信息。


>[!BEGINTABS]

>[!TAB 按文件夹筛选]

要根据数据的文件夹筛选数据，请单击&#x200B;**[!UICONTROL Folder]**&#x200B;图标，然后选择包含要显示的数据的文件夹。

![文件夹菜单从“配置文件和目标”扩展到“收件人”、“客户端”和“新建”](assets/filter_web_select_folder.png)

仅显示文件夹中的配置文件：

![在“配置文件和目标”>“收件人”>“客户端”>“新建文件夹”中过滤的收件人列表](assets/filter_web_folder_display.png)

使用文件夹选择字段右侧的十字可返回到默认显示模式。

>[!TAB 按状态筛选]

根据显示的信息类型，您可以按状态或按状态应用过滤器。

例如，对于投放，您可以选择仅显示已完成的投放，如下所示：

![投放仪表板状态下拉列表，其中列出全部、正在编辑、已完成和其他状态](assets/filter_delivery.png)

>[!TAB 排序依据]

您可以通过“per folder”筛选字段右侧的下拉列表选择页面上提供的数据的排序顺序。 此字段的内容取决于页面上的数据类型。

例如，您可以按优先级、创建日期或字母顺序对任务进行排序。

![任务仪表板排序下拉列表，标签从A到Z，最新最先，最早先并按优先级排列](assets/order_data_sample.png)

>[!TAB 快速搜索]

使用搜索字段快速访问要查找的项目：输入要显示的项目的标签或内部名称中包含的字符，然后确认对页面上的数据应用自动过滤器。

![通过在搜索字段中输入新闻而过滤的投放仪表板](assets/filter_search.png)

要再次显示所有项目，请单击十字以删除搜索字段的内容。

>[!ENDTABS]

### 资源管理器中的预定义过滤器

每个列表上方的&#x200B;**筛选器**&#x200B;按钮提供了预定义筛选器。

例如，对于用户档案，以下内置过滤器可用：

![收件人列表的“筛选器”下拉菜单显示内置筛选器，例如“已打开”但未单击](assets/built-in-filters.png)

您可以在资源管理器的&#x200B;**[!UICONTROL Profiles and Targets > Pre-defined filters]**&#x200B;节点中访问筛选器详细信息。

>[!NOTE]
>
>对于所有其他数据列表，预定义过滤器存储在&#x200B;**[!UICONTROL Administration > Configuration > Predefined filters]**&#x200B;节点中。

Select用于显示其定义的过滤器。

![资源管理器中的预定义过滤器节点，已选择“已打开”过滤器并显示其过滤器条件](assets/predefined-filter-list.png)

使用最后一个选项卡预览过滤的数据。

![按年龄范围预定义过滤器的预览选项卡，最小年龄25岁，最大年龄45岁，匹配的收件人](assets/built-in-filter-preview.png)


+++  用于用户档案的内置预定义过滤器

<table> 
 <tbody> 
  <tr> 
   <td> <strong>标签</strong><br /> </td> 
   <td> <strong>查询</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> 已打开<br /> </td> 
   <td> 选择已打开投放的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 已打开但未单击<br /> </td> 
   <td> 选择已打开投放但未单击链接的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 不活动的收件人<br /> </td> 
   <td> 选择在X个月内未打开投放的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按设备类型列出的最后一个活动<br /> </td> 
   <td> 选择在过去Z天内使用设备X单击或打开了投放Y的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按设备类型（跟踪）列出上次活动<br /> </td> 
   <td> 选择在过去Z天内使用设备X单击或打开了投放Y的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 未定位的收件人<br /> </td> 
   <td> 选择在X个月内从未通过渠道Y进行定位的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 非常活跃的收件人<br /> </td> 
   <td> 选择在过去Y个月内至少点击过投放X次的收件人。<br /> </td> 
  </tr> 
  <tr> 
 <td> 电子邮件地址<br /> </td> 
    <td> 选择电子邮件地址位于阻止列表上的收件人。<br/> </td>
  </tr> 
  <tr> 
   <td> 隔离的电子邮件地址<br /> </td> 
   <td> 选择其电子邮件地址已被隔离的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 在文件夹<br />中重复的电子邮件地址 </td> 
   <td> 选择其电子邮件地址在文件夹中重复的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 未打开也未单击<br /> </td> 
   <td> 选择尚未打开投放或单击投放的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 新收件人（天）<br /> </td> 
   <td> 选择最近X天创建的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 新收件人（分钟）<br /> </td> 
   <td> 选择最近X分钟创建的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 新收件人（月）<br /> </td> 
   <td> 选择过去X个月中创建的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按订阅<br /> </td> 
   <td> 按订阅选择收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 通过单击特定链接<br /> </td> 
   <td> 选择点击了投放中特定URL的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按投递行为<br /> </td> 
   <td> 根据收件人在收到投放后的行为选择收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按创建日期<br /> </td> 
   <td> 按创建日期选择从X个月（当前日期减去n个月）到Y个月（当前日期减去n个月）的期间的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按列表<br /> </td> 
   <td> 按列表选择收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按点击次数<br /> </td> 
   <td> 选择过去X个月内点击过投放的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按接收的邮件数<br /> </td> 
   <td> 根据收件人收到的邮件数选择收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按打开次数<br /> </td> 
   <td> 选择在X和Y投放之间打开超过Z时间的收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按名称或电子邮件<br /> </td> 
   <td> 根据收件人的姓名或电子邮件选择收件人。<br /> </td> 
  </tr> 
  <tr> 
   <td> 按年龄范围<br /> </td> 
   <td> 根据收件人的年龄选择收件人。<br /> </td> 
  </tr> 
 </tbody> 
</table>

+++

#### 默认筛选器{#default-filters}

每个列表上方的字段允许您对此列表使用&#x200B;**预定义的默认筛选器**。 对于收件人列表，您可以默认根据姓名和电子邮件地址进行筛选。

![在默认的“姓氏”字段中使用Lucas筛选的收件人列表，返回两个用户档案](assets/filter-recipient-name.png)


>[!NOTE]
>
>**%**&#x200B;字符替换任意字符串。 例如，在“电子邮件”字段中输入`%@gmail.com`以显示具有Gmail地址的所有用户档案。 在“姓氏”字段中输入`%@L`以显示其姓氏中带有L的所有用户档案。

要更改收件人列表的默认筛选器，请浏览到&#x200B;**[!UICONTROL Profiles and Targets > Predefined filters]**&#x200B;节点。

对于所有其他类型的数据，通过&#x200B;**[!UICONTROL Administration > Configuration > Predefined filters]**&#x200B;节点配置默认筛选器。

应用以下步骤：

1. Select您希望默认使用的过滤器。
1. 单击&#x200B;**[!UICONTROL Parameters]**&#x200B;选项卡并选择&#x200B;**[!UICONTROL Default filter for the associated document type]**。

   ![预定义筛选器的参数选项卡，所选关联文档类型的默认筛选条件](assets/change-default-filter.png)

1. 为当前默认预定义过滤器取消选中相同选项。
1. 单击&#x200B;**[!UICONTROL Save]**&#x200B;以应用筛选器。
1. 浏览到“收件人”文件夹，然后单击当前筛选器右侧的&#x200B;**[!UICONTROL Remove this filter]**&#x200B;图标：新的默认筛选器可用。
   ![收件人列表，带有订阅默认筛选器及其服务字段下拉列表](assets/updated-default-filter.png)


## 快速过滤器{#quick-filters}

您可以设置和组合&#x200B;**快速筛选器**，以针对特定字段构建自定义筛选器。

添加后，快速过滤器字段会逐个显示在数据列表上方。 它们可以相互独立地删除。

快速过滤器特定于每个运算符，每当运算符清除其客户端控制台的缓存时，都会重新初始化快速过滤器。

如果需要重用某个筛选器，请创建一个&#x200B;**高级筛选器**&#x200B;并保存它。 [了解详情](#advanced-filters)。

要创建&#x200B;**快速筛选器**，请执行以下步骤：

1. 右键单击要过滤的字段并选择&#x200B;**[!UICONTROL Filter on this field]**。

   ![在“语言”字段上右键单击菜单，该字段上的筛选器突出显示](assets/quick-filter-on-this-field.png)

   默认筛选字段显示在列表上方。

   ![语言等于英语过滤器的收件人列表已添加到列表上方](assets/quick-filter-above-list.png)

1. Select过滤器选项。
1. 如果需要，请使用过滤器右侧的灰色图标将其删除。
1. 您可以组合过滤器以优化您的过滤器。

   ![语言和电子邮件快速筛选器组合在列表上方，电子邮件运算符下拉列表打开](assets/add-filter-above-the-list.png)


如果您需要过滤的字段在表单中不可用但在列中，则过滤该列。 要执行此操作，

1. 单击&#x200B;**[!UICONTROL Configure list]**&#x200B;图标。

   ![收件人列表，列表右下角显示“配置列表”图标](assets/configure-list.png)

1. Select要显示的列，例如收件人的年龄，然后单击&#x200B;**确定**。

   ![将带有Age字段的配置对话框添加到输出列](assets/add-age-column.png)

1. 右键单击收件人列表中的&#x200B;**Age**&#x200B;列，然后选择&#x200B;**[!UICONTROL Filter on this column]**。

   ![收件人列表上的右键单击菜单，突出显示此列中的筛选器，显示年龄列](assets/age-filter-on-this-column.png)

   然后，您可以选择年龄筛选选项。 在页面中添加其他筛选器以定义范围。

   ![两个年龄筛选器，大于20且小于30，返回四个收件人](assets/filter-on-age.png)

## 高级筛选条件{#advanced-filters}

在自定义&#x200B;**高级筛选器**&#x200B;中组合复杂条件。 使用这些筛选器创建复杂查询或数据查询组合。 这些过滤器可以保存并与其他Campaign用户共享。

### 创建高级过滤器{#create-adv-filters}

要创建&#x200B;**高级筛选器**，请单击&#x200B;**[!UICONTROL Filters]**&#x200B;按钮并选择&#x200B;**[!UICONTROL Advanced filter...]**。

具有高级筛选器的收件人列表的![筛选器下拉列表在底部](assets/adv-filter.png)突出显示

您还可以右键单击数据列表并选择&#x200B;**[!UICONTROL Advanced filter...]**。

定义筛选条件。 在下面的示例中，您将筛选其帐号不以NL开头的收件人以及居住在巴黎或洛杉矶的收件人。

1. 单击&#x200B;**[!UICONTROL Expression]**&#x200B;列的&#x200B;**[!UICONTROL Edit expression]**&#x200B;图标。

   ![高级筛选器对话框，在表达式列](assets/edit-exp.png)中有编辑表达式图标

1. Select要过滤的字段。
1. Select要从下拉列表中应用的运算符。

   ![高级筛选器对话框，其中的“帐户#表达式”和“运算符”下拉列表打开](assets/select-operator.png)

1. Select应为&#x200B;**[!UICONTROL Value]**&#x200B;列中的值。 您可以合并多个筛选器以优化查询。 要添加筛选条件，请单击&#x200B;**[!UICONTROL Add]**。

   ![帐户#的高级筛选器对话框以NL开头，并添加了一个新的And行](assets/add-an-exp.png)

   >[!NOTE]
   >
   >您可以为表达式分配层次结构，也可以使用工具栏箭头更改查询表达式的顺序。

1. 三个运算符可用于组合表达式：**和**、**或**、**Except**。 单击箭头切换到&#x200B;**或**。

   ![高级筛选器对话框，其中的And、Or和Except运算符列表在第二个城市条件中打开](assets/select-or-operator.png)

1. 单击&#x200B;**[!UICONTROL Ok]**&#x200B;以创建筛选器并将其应用于当前列表。

应用的过滤器显示在列表上方。

![已应用高级过滤器的收件人列表在列表上方显示为蓝色链接](assets/adv-filter-link.png)

要编辑或修改此过滤器，请单击列表上蓝色的“描述”链接。


### 保存高级过滤器{#save-adv-filters}

您可以将高级过滤器另存为[预定义过滤器](#predefined-filters)，以便可以重复使用它并与其他Campaign用户共享。

要保存高级过滤器，请执行以下步骤：

1. 单击筛选器的描述可对其进行编辑。
1. 单击窗口右上角的&#x200B;**[!UICONTROL Save as filter]**&#x200B;图标。

   ![带有右上角另存为筛选器图标的高级筛选器对话框](assets/save-as-filter.png)

1. 输入此筛选器的名称并保存。

   ![具有“Paris - LA新用户”标签和筛选条件的“应用程序筛选器”对话框](assets/application-filter-save.png)

该筛选器已添加到[预定义筛选器](#predefined-filters)。 可以从此节点更新它。

![预定义过滤器节点列出了新的Paris - LA新用户过滤器及其定义](assets/added-to-predefined-filters.png)

>[!NOTE]
>
>您可以为筛选器添加快捷方式，以从键盘激活它。



此外，收件人列表的预定义过滤器中也提供了此过滤器。

![使用新Paris - LA新用户筛选器的收件人列表的“筛选器”下拉列表突出显示](assets/access-to-new-predefined-filter.png)



### 使用过滤器定义区段 {#filter-as-segment}

您可以使用和组合过滤器来创建目标群体区段。

保存后，在&#x200B;**[!UICONTROL User filters]**&#x200B;部分中选择消息的目标群体时，可以使用高级过滤器。

![“目标类型”对话框，在“用户”筛选器下选择了保存的Paris - LA新用户筛选器](assets/adv-filter-target-type.png)


>[!NOTE]
>
>使用&#x200B;**[!UICONTROL Exclude recipients from this segment]**&#x200B;仅定向不符合筛选条件的联系人。


### 使用函数构建高级过滤器{#use-functions-adv-filters}

要执行高级筛选功能，请使用函数来定义筛选器的内容。 高级过滤器编辑器可利用Campaign查询编辑器的所有功能。

了解如何在这些端到端示例中构建高级查询：

* 在[此页面](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=zh-Hans){target="_blank"}中了解如何定位简单的收件人属性。
* 在[此页面](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/query-many-to-many-relationship.html?lang=zh-Hans){target="_blank"}中了解如何筛选过去7天内未联系的收件人。
* 了解如何在[此页面](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/create-a-filter.html?lang=zh-Hans){target="_blank"}中恢复可按活动帐户筛选的运算符列表。
* 在[此页面](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/send-a-birthday-email.html?lang=zh-Hans){target="_blank"}中了解如何构建生日电子邮件受众。


### 预定义过滤器的高级参数 {#param-for-data-filters}

高级参数适用于预定义过滤器。 要访问这些筛选器，请浏览到筛选器的&#x200B;**[!UICONTROL Parameters]**&#x200B;选项卡。

* 要默认显示基于此文档类型的所有列表的筛选器，请选择&#x200B;**[!UICONTROL Default filter for the associated document type]**&#x200B;选项。

  例如，**[!UICONTROL By name or login]**&#x200B;筛选器应用于运算符。 选择此选项后，筛选器将始终显示在所有运算符列表中。

* 要使某个过滤器对所有营销活动操作员都可用，请选择&#x200B;**[!UICONTROL Filter shared with other operators]**&#x200B;选项。

* 要定义表单以选择筛选条件，请选择&#x200B;**[!UICONTROL Use parameter entry form]**&#x200B;选项。 必须在&#x200B;**[!UICONTROL Form]**&#x200B;选项卡中以XML格式输入此表单。 例如，收件人列表中提供的内置预定义过滤器&#x200B;**[!UICONTROL Recipients who have opened]**&#x200B;会显示一个过滤器字段，允许您选择将过滤器应用于的投放。

预定义筛选器的![参数选项卡及其高级参数对话框不限制筛选器选项](assets/predefined-filters-parameters.png)


* **[!UICONTROL Advanced parameters]**&#x200B;链接允许您定义其他设置。

  * 您可以将SQL表与过滤器关联，使其对共享该表的所有编辑器通用。
  * 要防止任何用户覆盖该筛选器，请选择&#x200B;**[!UICONTROL Do not restrict the filter]**&#x200B;选项。 例如，此选项对投放向导中可用的“投放的收件人”和“属于文件夹的投放的收件人”过滤器有效。 这些过滤器不能过载。

