---
title: 消息跟踪入门
description: 详细了解Adobe Campaign中的跟踪功能
feature: Monitoring, Email
role: User
level: Beginner
exl-id: f3de901f-519f-42ae-846c-f20c7cb560df
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ICNcjYpWx5Pa-ZqvTcAAAIlQSi5PWwIUxSz7l9dmEKE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 78c7c829db59e45548b707d6674b6362d456f545
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 3%
---
# 消息跟踪入门 {#get-started-tracking}

借助跟踪功能，Adobe Campaign使您能够跟踪发送的消息并检查收件人的行为：打开、单击链接、退订等。

此信息在投放的每个收件人用户档案的&#x200B;**[!UICONTROL Tracking]**&#x200B;选项卡中检索。 此选项卡显示从列表中选择的收件人跟踪和点击的所有URL链接。 这是投放中跟踪的仍存在于投放屏幕中的所有URL的累积。 该列表可以配置，通常包含：点击的URL、点击的日期和时间以及在其中找到URL的文档。

**投放仪表板**&#x200B;也是用于监视投放和发送消息期间潜在问题的关键工具。

下图显示了用户与各种服务器之间的对话阶段。

<img src="assets/tracking-diagram.png" width="70%">

>[!NOTE]
>
>跟踪配置由Adobe为Managed Cloud Services部署执行。

## 消息跟踪 {#message-tracking}

**跟踪的链接**

您可以跟踪邮件是否收到，以及邮件内容中插入的链接是否被点击，以便更好地了解收件人的行为。

[了解有关跟踪链接的更多信息](tracked-links.md)

**URL跟踪**

可通过激活或停用跟踪的URL来配置跟踪选项。

[了解有关URL跟踪选项的更多信息](url-tracking.md)

**跟踪的链接个性化**

利用Campaign跟踪功能，可在电子邮件中添加可个性化并支持跟踪的链接。

[详细了解个性化链接跟踪](personalized-links.md)

**跟踪日志**

发送投放并激活跟踪后，**跟踪**&#x200B;技术工作流会检索跟踪数据。 此数据可在投放的“跟踪”选项卡中找到。

[了解有关跟踪日志的更多信息](tracking-logs.md)

**测试跟踪**

在将消息与跟踪一起发送之前，您可以在镜像页面、电子邮件日志和链接上测试跟踪。

[了解有关测试跟踪的更多信息](testing-tracking.md)

## 跟踪报表 {#tracking-reports}

**跟踪统计数据**

此报表提供了有关打开、点击和交易的统计数据，并允许您跟踪投放对营销的影响。

[了解有关跟踪报表的更多信息](../reporting/delivery-reports.md#tracking-indicators)

**URL 和点击流**

此报表显示投放后访问的页面列表。

[了解有关URL和点击流的更多信息](../reporting/delivery-reports.md#urls-and-click-streams)

**人员和收件人**

通过此示例，更好地了解Adobe Campaign中个人/人员与收件人之间的跟踪差异。

[了解有关目标人员和收件人的更多信息](../reporting/metrics-calculation.md#targeted-persons---recipients)

**跟踪指标**

此报表将组合关键指标，用于跟踪接收投放时的收件人行为，例如打开次数、点进率和点击流。

[了解有关跟踪指标的更多信息](../reporting/delivery-reports.md#tracking-indicators)

**指标计算**

不同的表格会根据投放类型为您提供不同报告中使用的指标列表及其计算公式。

[了解有关指标计算的更多信息](../reporting/metrics-calculation.md)


