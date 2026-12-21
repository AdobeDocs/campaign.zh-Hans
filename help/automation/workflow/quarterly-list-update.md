---
product: campaign
title: 使用增量查询每季度更新列表
description: 在此使用案例中，增量查询用于自动更新收件人列表。
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: eedc796a-865f-47a8-8807-5980546b8adf
TQID: 'https://experienceleague.adobe.com/0C-z3NZX9SMcI4Zl2dxUKwf4l3welUfwGQijq3H5K6A'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '326'
ht-degree: 4%
---
# 使用增量查询每季度更新列表 {#quarterly-list-update}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置增量查询的历史记录、计划其定期执行以及更新列表，以便您能够空出收件人的资格频率。

>[!ENDSHADEBOX]

在以下示例中，[增量查询](incremental-query.md)用于自动更新收件人列表。 这些收件人作为季节性营销活动的一部分进行定位。

由于这些促销活动在每个季初启动以提供相关的体育活动，因此这些列表每季度更新一次。 但是，此营销活动只能每9个月定位此处的收件人一次。 这样，您就可以安排收件人的资格频度，并在这些年中针对不同的季节提供活动。

![具有增量查询活动的工作流，通过其“结果”过渡链接到“列表”更新活动](assets/incremental_query_example.png)

1. 将增量查询和列表更新活动添加到新工作流中。
1. 按照[创建查询](query.md#creating-a-query)中指定的方式配置活动的&#x200B;**[!UICONTROL Incremental query]**&#x200B;选项卡。
1. 在&#x200B;**[!UICONTROL Scheduling & History]**&#x200B;选项卡Select，然后指定270天的历史记录。 已定向的收件人在270天（即大约9个月）内将不再被定向。

   然后单击&#x200B;**[!UICONTROL Change...]**&#x200B;按钮。

1. 若要确保在每季开始之前更新列表，请选择&#x200B;**[!UICONTROL Monthly]**。
1. 在下一个屏幕上，选择3月、6月、9月和12月。 选择每月的20日，然后选择要启动工作流的时间。
1. 接下来，选择查询的有效期。 例如，如果希望此活动永久处于活动状态，请选择&#x200B;**[!UICONTROL Permanent validity]**。

1. 在批准增量查询后，按照[列表更新](list-update.md)中的说明配置列表更新活动。

因此，该工作流将在每个季节开始之前自动启动。 列表将更新为符合条件的新收件人以接收优惠。
