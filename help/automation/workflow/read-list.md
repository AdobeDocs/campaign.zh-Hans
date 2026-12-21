---
product: campaign
title: 读取列表
description: 了解有关读取列表工作流活动的更多信息
feature: Workflows, Targeting Activity
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 91c87f8f-bdd2-4ca1-94c2-ec9e7affc1a0
TQID: 'https://experienceleague.adobe.com/J-3G1xfCNkBVkmO0WqjHtstOGq5LE8ymd2oa8f-VSSE'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 0%
---
# 读取列表{#read-list}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用读取列表活动，将数据从列表复制到工作流工作表中，过滤该列表并从投放目标中排除电子邮件地址，以便在整个工作流中使用该数据。

>[!ENDSHADEBOX]

在工作流中处理的数据可以来自事先准备或结构化数据的列表（在之前分段或文件上传之后）。

**[!UICONTROL Read list]**&#x200B;活动允许您从工作流工作表中的列表复制数据，如来自查询的数据。 然后，即可在整个工作流中访问它。

要处理的列表可以根据&#x200B;**[!UICONTROL Read list]**&#x200B;活动中选定的选项和定义的参数，通过脚本显式指定、计算或动态本地化。

![在Source筛选下，读取明确选定了“指定”的列表活动、选定的列表以及“编辑查询”链接](assets/list_edit_select_option_01.png)

如果未显式指定该列表，则必须提供一个列表以用作模板来查找其结构。

![读取名称由选定脚本计算且列表下拉列表打开的](assets/s_advuser_list_template_select.png)列表活动

配置列表选择后，您可以使用&#x200B;**[!UICONTROL Edit query]**&#x200B;选项添加过滤器，以便为下一个工作流保留群体的一部分。

![对所选列表应用了价格编辑查询筛选器的读取列表活动不为空](assets/wf_readlist_1.png)

>[!CAUTION]
>
>要在读取列表活动中创建过滤器，相关列表必须是“文件”类型。

可以通过主页的&#x200B;**[!UICONTROL Profiles and Targets > Lists]**&#x200B;链接直接在Adobe Campaign中创建列表。 还可以在使用&#x200B;**[!UICONTROL List update]**&#x200B;活动的工作流中创建它们。

**示例：排除发送地址列表**

以下示例允许您使用要从电子邮件投放目标中排除的电子邮件地址列表。

![包含读取列表和新的联系人文件查询的工作流已加入排除项，然后是投放和等待3天](assets/s_advuser_list_read_sample_1.png)

**新联系人**&#x200B;文件夹中包含的用户档案必须由投放操作定向。 要从目标中排除的电子邮件地址存储在外部列表中。 在我们的示例中，只有电子邮件地址上的信息才需要被排除。

1. **新联系人**&#x200B;文件夹选择查询必须允许您加载所选用户档案的电子邮件地址，以便与列表中的信息保持一致。

   ![在“补充信息”下添加了“电子邮件”字段的新联系人查询活动](assets/s_advuser_list_read_sample_0.png)

1. 此处，该列表存储在&#x200B;**列表**&#x200B;文件夹中，并计算其标签。

   ![使用List文件夹和黑名单文件的计算标签读取列表活动](assets/s_advuser_list_read_sample_2.png)

1. 要从主目标中排除外部列表的电子邮件地址，必须配置排除活动并指定&#x200B;**新联系人**&#x200B;文件夹包含要保留的数据。 将从目标中删除此集与排除活动中任何其他集客集的联合数据。

   ![新联系人文件设置为主集且排除规则表为“排除”的活动](assets/s_advuser_list_read_sample_3.png)

   排除规则在编辑工具的中心部分中配置。 单击&#x200B;**[!UICONTROL Add]**&#x200B;按钮以定义要应用的排除类型。

   您可以根据活动的传入过渡数量定义多个排除项。

1. 在&#x200B;**[!UICONTROL Exclusion set]**&#x200B;字段中，选择&#x200B;**[!UICONTROL Read list]**&#x200B;活动：将从主集中排除此活动中的数据。

   在本例中，我们在连接上有一个排除项：列表中包含的数据将通过包含电子邮件地址的字段与主集的数据进行协调。 要配置加入，请在&#x200B;**[!UICONTROL Change dimension]**&#x200B;字段中选择&#x200B;**[!UICONTROL Joins]**。

   ![异常定义，将“读取”列表作为排除集，并将“连接”选项作为更改维度](assets/s_advuser_list_read_sample_4.png)

1. 然后，选择与两组中的电子邮件地址对应的字段（Source和目标）。 随后将链接各列，并从目标中排除其电子邮件地址位于导入地址列表中的收件人。
