---
title: Campaign v8（控制台） 2026年发行说明
description: 2026 Campaign v8版本的功能和改进列表
feature: Release Notes
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 5f5bb97143689534c5f15c4e02981ee48b7742bc
workflow-type: tm+mt
source-wordcount: '2456'
ht-degree: 10%
---
# 2026 年发行说明 {#2026-rn}

此页面列出了&#x200B;**2026 Campaign v8版本**&#x200B;中的新功能、改进和修复。 有关最新版本，请参阅[此页面](release-notes.md)。

对于任何新实施或升级到现有环境，请安装[最新版本](release-notes.md)。

## 8.9.4版 {#release-8-9-4}

_2026 年 10 月 15 日_

### 改进 {#improvements-8-9-4}

* 现在，可以在用户之间存储和共享Client Console UI主题。 (NEO-96823)

### 修复 {#fixes-8-9-4}

* 修复了以下问题：某些退回反馈消息可能会导致投放状态更新延迟，使受影响的投放卡在“服务提供商已考虑”状态。 (NEO-98183)
* 修复了由于阈值计算错误，投放停滞在长时间启动挂起状态的投放警报可能会错误地触发的问题。 (NEO-93434)
* 修复了发送文本内容投放可能导致中间源服务器进程崩溃的问题。 (NEO-95122)
* 修复了&#x200B;**读取组**&#x200B;工作流活动可以为计算表达式字段生成无效SQL的问题。 (NEO-95233)
* 修复了为FFDA中间源投放生成的投放部分ID可能发生冲突的问题。 (NEO-95777)
* 修复了嵌入式浏览器导航URL中的某些字符可能会导致客户端控制台崩溃的问题。 (NEO-96267)
* 修复了动态报告中短信投放报告不足的问题。 (NEO-96401)
* 修复了针对不使用用户档案映射的Snowflake或FFDA外部文件目标的投放准备可能失败的问题。 (NEO-96507)
* 修复了包含链接到不同FDA源的多个查询的工作流可能会失败的问题。 (NEO-97249)
* 修复了当处理在时间上紧密触发的事件时，近乎实时扩充工作流可能会间歇性地失败并出现SQL错误的问题。 (NEO-97557)
* 修复了内部锁定机制可能进入重试循环并导致服务器 CPU 占用过高的问题。 (NEO-94845)
* 修复了在将种子地址与自定义目标映射一起使用时，投放准备可能会失败并出现SQL错误的问题。 (NEO-94966)
* 修复了将数据加载到Redshift时，FDA工作流可能失败，并出现列溢出错误的问题。 (NEO-96125)
* 修复了 Analytics 外部帐户可能失败并出现“Gone”(410) 错误的问题。 (NEO-99019)
* 修复了部分投放即使对应消息已成功发送，仍可能卡在“个性化待处理”状态的问题。 (NEO-94471)

## 8.9.3版 {#release-8-9-3}

_2026 年 8 月 11 日_

### 安全性改进 {#security-8-9-3}

此版本包括安全修复，可加强Campaign环境的整体安全状况。 作为托管客户，这些修复在升级过程中由Adobe应用，无需您执行任何操作。

### 外部 URL 允许列表更新 {#url-allow-list-update-8-9-3}

此版本包括了对用于投放内容和附件的外部 URL 允许列表的更新。 请确保将您当前引用的所有域添加到实例的已批准允许列表中。

作为 Campaign 管理员，使用控制面板将当前在投放中使用的外部 URL 添加到允许列表，并对今后的任何新外部 URL 遵循相同的流程。 请在 2026 年 9 月 5 日之前完成此活动，以避免对相关投放造成影响。 有关步骤，请参阅[添加 URL 权限](https://experienceleague.adobe.com/zh-hans/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}。

### Adobe Analytics连接器已升级到Analytics 2.0 API {#analytics-2-0-8-9-3}

Adobe Analytics 1.4 API [即将结束生命周期](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol){target="_blank"}，因此，作为此版本的一部分，[Web Analytics连接器](../connect/ac-aa.md)已升级到Analytics 2.0 API。 作为托管客户，Adobe会为您处理此迁移 — 您无需进行配置。

+++ 详细了解Analytics 2.0升级

[Web Analytics连接器](../connect/ac-aa.md)将您的营销活动指标和分类数据发送到Adobe Analytics，支持再营销流程，并用于配置新的报表包。 升级确实会重新导入为连接器（**[!UICONTROL webAnalyticsSendMetrics]**&#x200B;和&#x200B;**[!UICONTROL webAnalyticsGetWebEvents]**）提供支持的内置技术工作流，并更新内置Analytics JavaScript文件，因此，如果您自定义了这些工作流或内置引用这些文件的自定义工作流，请在升级后重新应用并调整该自定义设置，因为它否则将被覆盖或中断。 作为最佳实践，请避免直接修改内置工作流 — 请改为在单独的自定义工作流中构建您的自定义项，以免将来升级时覆盖它。 升级完成后，验证您依赖的Adobe Analytics用例（量度导出、分类导出和再营销，如果适用），以确认数据按预期持续流动。

+++

## 8.9.2版 {#release-8-9-2}

>[!CAUTION]
>
> 必须升级客户端控制台。 在[此页面](../start/connect.md#upgrade-ac-console)中了解如何升级您的客户端控制台。

_2026年5月3日_

### 安全性改进 {#security-8-9-2}

* 为了保持最佳的安全性、稳定性和合规性，所有实例都已升级到Debian 13和PostgreSQL 17。

### 修复 {#fixes-8-9-2}

>[!NOTE]
>
> 下面列出的修复程序已在后续的8.9.2内部版本中逐步推出。 导航到&#x200B;**[!UICONTROL Help > About...]** [菜单](upgrades.md#version)以检查您是否拥有最新的8.9.2 (11d1c68)内部版本。 有关更多信息，请与 Adobe 代表联系。

* 修复了由于数据类型转换问题而导致事务性事件中的事件日期设置不正确，从而导致动态报告中的日期不正确的问题。 (NEO-93923)
* 修复了标题和正文字段为空时，Android和iOS静默推送通知在投放准备期间失败的问题。 (NEO-93739)
* 修复了由于协调密钥不正确而导致无法为Android应用程序注册令牌捕获语言字段的问题。 (NEO-93100)
* 修复了在使用压力规则应用自定义分类规则时投放准备失败的问题。 (NEO-94457)
* 修复了客户端控制台可能遇到HTTP请求处理失败的问题。 (NEO-94071)
* 默认情况下，现在禁用FDA监控，以防止连接日志插入错误。 (NEO-94841)
* 修复了用于优惠兑换的交互SOAP调用可能失败，并出现命名空间解析错误的问题。 (NEO-94787)
* 修复了长度为1的字符串字段可能导致PostgreSQL 17上的工作流临时表出现SQL错误的问题。 (NEO-94487)
* 修复了客户端控制台和Web UI中的&#x200B;**显示镜像页面**&#x200B;选项可能返回“错误镜像页面”错误的问题。 (NEO-93303)
* 修复了在FFDA部署中安装多变量包后，现成&#x200B;**跟踪**&#x200B;技术工作流可能失败的问题。 (NEO-94972)
* 修复了投放准备在投放模板使用引用当前投放的权重公式时无法向目标添加任何收件人的问题。 (NEO-94892)
* 修复了在升级后，使用两个连续1-N链接中的连接进行工作流增强可能会失败并出现SQL错误的问题。 (NEO-94893)
* 修复了电子邮件管道中可能导致随时间推移过度内存消耗的问题。 (NEO-95088)
* 修复了在使用种子或验证地址时，冲突的电子邮件类型规则可能错误地从投放目标中排除非重复收件人的问题。 (NEO-95026)
* 修复了在升级后，现成的&#x200B;**优惠通知**&#x200B;技术工作流可能失败的问题。 (NEO-95064)
* 多变量包安装过程已得到改进，以防止在版本升级期间跟踪工作流失败。 (NEO-95018)
* 修复了可能导致服务器反复崩溃并导致实例中断的问题。 (NEO-95304)
* 修复了跟踪和镜像页面链接可能无法加载投放的问题。 (NEO-95239)
* 修复了在登录到受IMS单点登录保护的Campaign Web应用程序时可能导致重定向循环的问题。 (NEO-95188)
* 修复了在保存投放后，投放提取文件中缺少投放创建日期的问题。 (NEO-95010)
* 修复了批量生成的子工作流可能停留在&#x200B;**正在编辑**&#x200B;状态，从而减少事务性工作流容量的问题。 (NEO-95131)
* 修复了&#x200B;**读取列表**&#x200B;活动可能会使用工作流生成的列表结构覆盖预定义列表模板，从而导致下游工作流失败的问题。 (NEO-95103)
* 修复了推送通知反馈处理可能会导致服务器在处理大量投放时崩溃的问题。 (NEO-95150)
* 修复了在架构资源管理器中打开`xtk:workflow`架构上的&#x200B;**Data**&#x200B;选项卡可能会触发错误消息的问题。 (NEO-94923)
* 修复了&#x200B;**扩充**&#x200B;活动无法再从上游&#x200B;**子工作流**&#x200B;活动中检索输出属性，从而导致工作流失败的问题。 (NEO-95151)
* 修复了跟踪数据摄取问题，该问题可能会阻止投放状态更新并阻止下游消息处理。 (NEO-94666)
* 修复了与优惠建议相关的某些客户端控制台操作可能触发对Snowflake数据库的长时间运行查询，从而导致锁定和速度缓慢的问题。 (NEO-92936)
* 修复了无法在Snowflake外部帐户上配置用于存储加密密钥的自定义选项的问题。 (NEO-93302)

## 8.9.1版 {#release-8-9-1}

_2026 年 1 月 27 日_

>[!CAUTION]
>
> 必须升级客户端控制台。 在[此页面](../start/connect.md#upgrade-ac-console)中了解如何升级您的客户端控制台。

### 安全性改进 {#security-8-9-1}

* Snowflake外部帐户现在支持OAuth2身份验证，为联合数据访问连接提供现代且安全的身份验证方法。 (NEO-87013) [Snowflake外部帐户](../config/external-accounts.md#snowflake-external-accounts)
* Databricks外部帐户现在支持通过服务主体（非交互式客户端凭据流）进行OAuth2身份验证，为联合数据访问连接提供安全的身份验证方法。 交互式OAuth2身份验证将在未来版本中提供。 (NEO-87422) [数据库外部帐户](../config/external-accounts.md#databricks-external-accounts)
* 通过限制对授权目录的操作、防止未经授权的访问和潜在的远程代码执行，修复了工作流文件访问漏洞。 (NEO-88460)
* 向工作流JavaScript代码活动添加了FTP URL列入允许列表控制，将出站FTP连接限制为仅访问授权的地址。 (NEO-89083)
* 修复了可能导致应用程序拒绝服务的安全问题。 (NEO-89984)

### 新增功能 {#new-8-9-1}

**新SMS发送连接器**&#x200B;现在可供所有客户使用(GA)。 请参阅[详细文档](../send/sms/sms.md)。

此版本附带了一组可在Campaign Web用户界面中使用的功能：

* [多语言投放功能（GA）](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/multilingual.html?lang=zh-Hans){target="_blank"}
* [事务性消息中的用户档案扩充(GA)](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/transactional-messages/profile-enrichment.html?lang=zh-Hans){target="_blank"}
* [Adobe Experience Manager实时和语言副本](https://experienceleague.adobe.com/docs/campaign-web/v8/integrations/aem-multilingual.html?lang=zh-Hans){target="_blank"}
* [内容试验 - A/B 测试](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/email/ab-testing.html?lang=zh-Hans){target="_blank"}
* [连续投放活动](https://experienceleague.adobe.com/docs/campaign-web/v8/wf/design-workflows/continuous-delivery.html?lang=zh-Hans){target="_blank"}
* [活动审批管理](https://experienceleague.adobe.com/docs/campaign-web/v8/campaigns/campaign-approvals.html?lang=zh-Hans){target="_blank"}

请参阅Campaign Web UI [发行说明](https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=zh-hans){target="_blank"}

### 其他变更 {#changes-8-9-1}

* 通过在高内存条件下实施自动工作流节流，以及针对非关键进程的智能工作流重新启动功能和内存护栏，改进了容器内存管理。 (NEO-89041)
* 在Campaign工作流中添加了对非对称加密和解密功能的支持。 (NEO-80257)
* 增强了FFDA部署中大型数据上传的复制代理性能和内存恢复能力。 (NEO-88430)
* **[!UICONTROL SQL code]**&#x200B;和&#x200B;**[!UICONTROL SQL Data Management]**&#x200B;工作流活动已得到改进，以更好地保护PostgreSQL数据库，并在从Campaign执行自定义SQL时保持工作流平稳运行。 有关更多信息和最佳实践，请参阅[SQL数据管理](../../automation/workflow/sql-data-management.md#important-notes)和[SQL代码](../../automation/workflow/sql-code-and-javascript-code.md#important-notes)。 (NEO-86540)

### 修复 {#fixes-8-9-1}

* 修复了在sysFilter更改后无法更新数据库结构的问题。 (NEO-93306)
* 修复了迁移后动态报表数据缺失的问题。 (NEO-92962)
* 修复了投放状态未正确更新的问题。 (NEO-92908)
* 修复了与数据库FDA使用目录限制相关的问题。 (NEO-92900)
* 修复了可能导致Outlook Windows桌面版中出现HTML布局错误的问题。 (NEO-92611)
* 修复了升级后在中间实例上复制投放主键的数据完整性问题。 (NEO-92424)
* 修复了在投放的“跟踪和图像”对话框中无法禁用链接的问题。 (NEO-92381)
* 修复了nms.subscription.RecipientSubscribe()函数不适用于批量订阅的问题。 (NEO-92308)
* 修复了在升级后由于缺少投放部分而导致投放失败的问题。 (NEO-92278)
* 修复了跟踪工作流中重复状态错误和SQL语法错误导致跟踪指标无法更新的问题。 (NEO-92239)
* 修复了在使用dbEnum字段时通过工作流创建的列表中缺少枚举字段标签或这些标签显示不正确的问题。 (NEO-91158)
* 修复了RT发布/取消发布对话框未关闭并冻结的问题。 (NEO-91038)
* 修复了收件人出现“Taken taken by the Service Provider”（服务提供商已考虑）状态的问题。 (NEO-90927)
* 修复了选择退出链接缺少（取消）订阅源的问题。 (NEO-90714)
* 修复了添加优惠券失败投放准备的问题。 (NEO-90547)
* 修复了“Audit”（审核）选项卡中未准确显示“Insert Reject Count”（插入拒绝计数）的问题。 (NEO-90318)
* 修复了下载的热点击报表的PDF损坏的问题。 (NEO-89954)
* 解决了升级后发生的SSL错误，该错误会导致读取错误时出现意外EOF。 (NEO-89108)
* 修复了在升级后无法在数据架构中查询数据的问题。 (NEO-88663)
* 修复了在PostgreSQL 15中连接“char”字段时发生的错误。 (NEO-88028)
* 修复了在保存或复制模板时投放模板变量的顺序发生更改的问题。 (NEO-87845)
* 修复了创建新的数据库架构导致Web界面崩溃的问题。 (NEO-87816)
* 修复了补充集的段代码在重复数据删除活动中无法正确工作的问题。 (NEO-87711)
* 添加了一个不需要X11依赖关系的安装包选项。 (NEO-87471)
* 修复了无法在动态报告中使用区段代码的问题。 (NEO-87276)
* 修复了工作流在更新数据活动中卡住的问题。 (NEO-87252)
* 修复了BigQuery使用错误时区的问题。 (NEO-86622)
* 修复了在评估“mcSynch_mcExec1/jsReplicateUrl”脚本时发生的JavaScript错误。 (NEO-86553)
* 修复了由于标识符计算方法不正确而导致在eventHisto表中出现重复事件的问题。 (NEO-86544)
* 修复了复制时未为iOS推送显示高级选项卡的问题。 (NEO-86231)
* 修复了复制引用表工作流在复制nms:delivery架构时失败的问题。 (NEO-85884)
* 修复了在发送投放时，错误日志中显示与MXIP地址对应的Null域错误的问题。 (NEO-85238)
* 修复了在对选项进行更改后技术投放模板未刷新的问题。 (NEO-84149)
* 修复了现成计费工作流中的错误。 (NEO-83624)
* 修复了仅根据目标记录的主键排除重复项的问题。 (NEO-82910)
* 修复了Campaign Web UI报表中的差异，在这些报表中，跟踪统计信息显示的值与客户端控制台显示的值不同。 (NEO-82339)
* 修复了即使不应在更新数据活动中更新记录，上次修改日期也发生更改的问题。 (NEO-82002)
* 修复了在列表中添加新属性导致工作流读取列表失败的问题。 (NEO-80258)
* 修复了跟踪指标报表对非重复打开显示不正确值的问题。 (NEO-79466)
