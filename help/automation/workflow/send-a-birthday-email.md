---
product: campaign
title: 发送生日电子邮件
description: 了解如何使用工作流发送生日电子邮件
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: c3a80871-e045-454c-b1ca-8f484d2e14e1
TQID: 'https://experienceleague.adobe.com/K6fvJssifUJoE7PYvXlHwmGU6oNQztCvCqAKUYNdomE'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1074'
ht-degree: 1%
---
# 发送生日电子邮件{#sending-a-birthday-email}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何识别其生日为当前日期的收件人（包括2月29日出生的收件人）并创建定期投放，以便在收件人的生日当天向其发送电子邮件。

>[!ENDSHADEBOX]

此用例介绍了如何计划在收件人生日当天向其列表发送定期电子邮件。

为了设置此用例，我们创建了以下定位工作流：

![生日工作流：调度程序，查询，3月1日测试，具有闰年查询的分支，并集，然后传递。](assets/birthday-workflow_usecase_1.png)

此（每日运行）工作流会选择其生日为当前日期的所有收件人。

为此，请创建一个营销活动并添加[营销活动工作流](campaign-workflows.md)。

然后按照下面详述的步骤操作。

## 识别其生日为的收件人 {#identifying-recipients-whose-birthday-it-is}

在配置&#x200B;**[!UICONTROL Scheduler]**&#x200B;活动以便工作流每天开始后，识别其出生日期等于当前日期的所有收件人。

要执行此操作，请应用以下步骤：

1. 将&#x200B;**[!UICONTROL Query]**&#x200B;活动拖放到工作流中并双击该活动。
1. 单击&#x200B;**编辑查询**&#x200B;链接并选择&#x200B;**[!UICONTROL Filtering conditions]**。

   ![选定了收件人并突出显示筛选条件的“定位和筛选”维度窗口。](assets/s_ncs_user_create_exp_exple00.png)

1. 单击&#x200B;**[!UICONTROL Expression]**&#x200B;列的第一个单元格并单击&#x200B;**[!UICONTROL Edit expression]**&#x200B;打开表达式编辑器。

   ![筛选条件编辑器，其表达式单元格为空，并显示“编辑表达式”按钮。](assets/s_ncs_user_create_exp_exple.png)

1. 单击&#x200B;**[!UICONTROL Advanced selection]**&#x200B;以选择筛选模式。

   ![用于选择窗口列出收件人字段的字段，高级选择按钮突出显示。](assets/s_ncs_user_create_exp_exple_a.png)

1. Select **[!UICONTROL Edit the formula using an expression]**&#x200B;并单击&#x200B;**[!UICONTROL Next]**&#x200B;以显示表达式编辑器。
1. 在函数列表中，双击&#x200B;**[!UICONTROL Day]**，可通过&#x200B;**[!UICONTROL Date]**&#x200B;节点访问它。 此函数返回数字，该数字表示与作为参数传递的日期对应的日期。

   ![编辑表达式窗口，在编辑区域中选择Day()，在函数列表中选择Day函数。](assets/s_ncs_user_create_exp_exple01.png)

1. 在可用字段列表中，双击&#x200B;**[!UICONTROL Birth date]**。 然后，该编辑器的上半部分会显示以下公式：

   ```
   Day(@birthDate)
   ```

   单击 **[!UICONTROL Finish]** 确认。

1. 在查询编辑器中，在&#x200B;**[!UICONTROL Operator]**&#x200B;列的第一个单元格中选择&#x200B;**[!UICONTROL equal to]**。

   ![筛选以出生日期为表达式的条件，并且“运算符”下拉列表打开时等于选定值。](assets/s_ncs_user_create_exp_exple02.png)

1. 接下来，单击第二列(**[!UICONTROL Value]**)的第一个单元格，然后单击&#x200B;**[!UICONTROL Edit expression]**&#x200B;以打开表达式编辑器。
1. 在函数列表中，双击&#x200B;**[!UICONTROL Day]**，可通过&#x200B;**[!UICONTROL Date]**&#x200B;节点访问它。
1. 双击&#x200B;**[!UICONTROL GetDate]**&#x200B;函数以检索当前日期。

   ![编辑表达式窗口，其中显示Day(GetDate())，并在函数列表中突出显示Day和GetDate函数。](assets/s_ncs_user_create_exp_exple04.png)

   该编辑器的上半部分显示以下公式：

   ```
   Day(GetDate())
   ```

   单击 **[!UICONTROL Finish]** 确认。

1. 重复此过程以检索对应于当前月份的出生月份。 为此，请单击&#x200B;**[!UICONTROL Add]**&#x200B;按钮并重复步骤3至10，将&#x200B;**[!UICONTROL Day]**&#x200B;替换为&#x200B;**[!UICONTROL Month]**。

   完整的查询如下所示：

   ![完成查询：出生日期等于当前日期的日期，出生日期等于当前日期的月份。](assets/s_ncs_user_create_exp_exple03.png)

将&#x200B;**[!UICONTROL Query]**&#x200B;活动的结果链接到&#x200B;**[!UICONTROL Email delivery]**&#x200B;活动，以向生日当天您的所有收件人的列表发送电子邮件。

## 包括2月29日出生的收件人（可选） {#including-recipients-born-on-february-29th--optional-}

如果您希望包含所有在2月29日出生的收件人，则此用例将介绍如何计划向生日收件人的列表发送定期电子邮件 — 无论是否为闰年。

此用例的主要实施步骤包括：

* 选择收件人
* 选择是否为闰年
* 选择2月29日出生的任何收件人

为了设置此用例，我们创建了以下定位工作流：



如果当前年份&#x200B;**不是闰年**，并且工作流在3月1日运行，我们需要选择昨天（2月29日）生日的所有收件人，并将他们添加到收件人列表中。 在任何其他情况下，均无需执行其他操作。

### 步骤1：Select收件人 {#step-1--selecting-the-recipients}

在配置&#x200B;**[!UICONTROL Scheduler]**&#x200B;活动以便工作流每天启动后，识别其周年是当天的所有收件人。

>[!NOTE]
>
>如果当前年份是闰年，则所有在2月29日出生的收件人都会自动包含在内。

![查询名为“月+日”的活动筛选器等于当前日期，将月和日出生日期与今天匹配。](assets/birthday-workflow_usecase_2.png)

选择其生日对应于当前日期的收件人将显示在[确定其生日是](#identifying-recipients-whose-birthday-it-is)部分的收件人中。

### 步骤2：Select是否为闰年 {#step-2--select-whether-or-not-it-is-a-leap-year}

**[!UICONTROL Test]**&#x200B;活动允许您检查是否为闰年，以及当前日期是否为3月1日。

如果测试得到验证（该年不是闰年 — 没有2月29日 — 并且当前日期确实是3月1日），则启用&#x200B;**[!UICONTROL True]**&#x200B;过渡，并将在2月29日出生的收件人添加到3月1日投放。 否则，将启用&#x200B;**[!UICONTROL False]**&#x200B;过渡，并且只有生于当前日期的收件人才会收到投放。

将下面的代码复制并粘贴到&#x200B;**[!UICONTROL Advanced]**&#x200B;选项卡的&#x200B;**[!UICONTROL Initialization script]**&#x200B;部分中。

```
function isLeapYear(iYear)
{
    if(iYear/4 == Math.floor(iYear/4))
    {
        if(iYear/100 != Math.floor(iYear/100))
        {
            // Divisible by 4 only -> Leap Year
            return 1;
        }
        else
        {
            if(iYear/400 == Math.floor(iYear/400))
            {
                // Divisible by 4, 100 and 400 -> Leap year
                return 1;
            }
        }
    }
    // all others: no leap year
    return 0;
}

// Return today's date and time
var currentTime = new Date()
// returns the month (from 0 to 11)
var month = currentTime.getMonth() + 1
// returns the day of the month (from 1 to 31)
var day = currentTime.getDate()
// returns the year (four digits)
var year = currentTime.getFullYear()

// is current year a leap year?
vars.currentIsALeapYear = isLeapYear(year);

// is current date the first of march?
if(month == 3 && day == 1) {
  // today is 1st of march
vars.firstOfMarch = 1;
}
```

![使用定义isLeapYear函数的初始化脚本的测试活动的“高级”选项卡。](assets/birthday-workflow_usecase_3.png)

在&#x200B;**[!UICONTROL Conditional forks]**&#x200B;部分中添加以下条件：

```
vars.currentIsALeapYear == 0 && vars.firstOfMarch == 1
```

![测试选项卡3月1日而不是闰年，条件为True vars.currentIsALeapYear == 0 &amp;&amp; vars.firstOfMarch == 1.](assets/birthday-workflow_usecase_4.png)

### 步骤3：Select任何在2月29日出生的收件人 {#step-3--select-any-recipients-born-on-february-29th}

创建&#x200B;**[!UICONTROL Fork]**&#x200B;活动并将其中一个叫客过渡链接到&#x200B;**[!UICONTROL Query]**&#x200B;活动。

在此查询中，选择出生日期为2月29日的所有收件人。

![查询选择2月29日出生的收件人：出生日期等于2的月份和出生日期等于29的日期。](assets/birthday-workflow_usecase_5.png)

将结果与&#x200B;**[!UICONTROL Union]**&#x200B;活动合并。

将两个&#x200B;**[!UICONTROL Test]**&#x200B;活动分支的结果链接到&#x200B;**[!UICONTROL Email delivery]**&#x200B;活动，以向生日当天的所有收件人的列表发送电子邮件，甚至向在非闰年2月29日出生的人发送电子邮件。

## 创建循环投放 {#creating-a-recurring-delivery-in-a-targeting-workflow}

基于要发送的生日电子邮件模板添加&#x200B;**定期投放**&#x200B;活动。

>[!CAUTION]
>
>对于要执行的工作流，必须启动与Campaign包相关的技术工作流。 有关详细信息，请参阅[技术工作流列表](technical-workflows.md)部分。
>
>如果为营销活动启用了批准步骤，则仅在确认了这些步骤后才会发送投放。 有关更多信息，请参阅一节。

![生日工作流：调度程序，查询，3月1日测试，具有闰年查询的分支，并集，然后传递。](assets/birthday-workflow_usecase_1.png)
