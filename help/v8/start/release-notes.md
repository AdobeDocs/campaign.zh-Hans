---
title: Campaign v8 发行说明
description: 最新 Campaign v8 版本
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0e565f6ff87e1b345e6a171422fb18a47814c31d
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# 最新版本 {#latest-release}

此页面列出了 Campaign v8（控制台）**最新版本**&#x200B;中的新增功能、改进和修复。 要详细了解 Campaign 版本和升级，请参阅[此页面](upgrades.md)。 其他版本列于本文档的先前版本部分。

## 8.10.1版 {#release-8-10-1}

>[!NOTE]
>
>8.10.1版是一个有限发布(LA)版本。

_2026年11月26日_

### 功能 {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **链接架构读取筛选**：架构级别的读取限制现在也适用于通过链接架构访问的数据，包括工作流查询和扩充。 以前，这些过滤器仅在受保护架构是主查询维度时应用。 默认情况下，此功能处于禁用状态。 要在实例上启用它，请使用值1创建&#x200B;**FeatureFlag_XtkQuery_ApplySysFilterOnLinks**&#x200B;选项。 (NEO-86385)

### 改进 {#improvements-8-10-1}

* Amazon S3上传的内存使用量已减少。 多部分上载数据现在直接从磁盘流式处理，而不是在内存中缓冲，从而防止内存使用量随着导出文件的大小而增加。 (NEO-96666)
* 活动执行已得到改进。 已启动、重试、暂停或取消的连续投放不再计为正在运行的作业，从而避免在营销活动执行过程中出现不必要的延迟。 (NEO-98699)

### 修复 {#fixes-8-10-1}

* 修复了“热门点击”报表中针对包含小数HTML字符引用的链接缺少叠加图的问题。 实际的点击跟踪和计数不受影响。 (NEO-95898)
